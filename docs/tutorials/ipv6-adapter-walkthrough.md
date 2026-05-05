# IPv6 Adapter Walkthrough

You have completed [join-the-test-mesh](join-the-test-mesh.md).
Your daemon is peered with `test-us01` and you can ping mesh
nodes by `.fips` name. This tutorial walks the plumbing that
makes that possible: what happens between the moment your shell
types `ssh user@<peer>.fips` and the moment a TCP SYN arrives at
sshd on the far side. Each step is something you can observe
with the running daemon from the previous tutorial.

By the end you will be comfortable reading `fipstop` output and
you will know which design doc to consult when something looks
off.

> **Prerequisites.** The daemon from
> [join-the-test-mesh.md](join-the-test-mesh.md) is running and
> peered with at least one test-mesh node, and your host's local
> resolver is forwarding `.fips` queries to the daemon's DNS
> responder (the system fips-dns.service drop-in does this
> automatically on systemd hosts).

## The path we're tracing

```text
shell  ──ssh──>  libc resolver  ──.fips──>  fips DNS  ──AAAA──>  fd97:...:B
                                                                    │
                                                                    ▼
                                                          kernel IPv6 stack
                                                                    │
                                                                    ▼
                                                                fipsA0 (TUN)
                                                                    │
                                                                    ▼
                                                              fips daemon A
                                                          (FSP session setup,
                                                           FMP forwarding)
                                                                    │
                                                              UDP/loopback
                                                                    ▼
                                                              fips daemon B
                                                                    │
                                                                    ▼
                                                                fipsB0 (TUN)
                                                                    │
                                                                    ▼
                                                          kernel IPv6 stack
                                                                    │
                                                                    ▼
                                                                  sshd
```

## Step 1: Watch the DNS resolution

Pick one of the npubs from the previous tutorial and ask node A's
DNS responder to resolve it directly:

```sh
dig @127.0.0.1 -p 5354 $(cat node-b/fips.pub).fips AAAA
```

You should see one AAAA record returning a `fd97:...` address — the
prefix is the FIPS ULA range (`fd00::/8`, with `fd97:...` covering
the address space derived from npubs). Ask the same query for node
A's own pub:

```sh
dig @127.0.0.1 -p 5354 $(cat node-a/fips.pub).fips AAAA
```

A different `fd97:...` address comes back. The mapping
`npub → fd00::/8 address` is deterministic — the responder hashes
the public key into 16 bytes, prepends the prefix, and returns the
result. There is no shared registry; the address space is
self-allocating from the public-key namespace.

If the request had been for an unknown name, the responder would
have returned `NXDOMAIN`. If the request had been for any non-`.fips`
suffix, it would have returned `REFUSED` — the responder is
intentionally a stub for this single zone, not a recursive resolver.

The full DNS integration is documented in
[../design/fips-ipv6-adapter.md](../design/fips-ipv6-adapter.md).

## Step 2: Watch the session being created

Open `fipstop` against node A's control socket:

```sh
fipstop
```

Press `Tab` until you reach the **Sessions** tab. With nothing yet
exchanged between A and B at the session layer, the table is empty
or has stale rows from earlier exchanges.

Now, in another terminal, kick off a TCP connection from A to B:

```sh
ssh -o ConnectTimeout=5 user@$(cat node-b/fips.pub).fips
```

(It is fine if the SSH attempt fails authentication or if no sshd
is listening on the far side — what we want to observe is the
session machinery firing, not a successful login.)

In `fipstop`'s Sessions tab you should see a new row appear with:

- `state` cycling from `initiating` to `awaiting_msg3` to
  `established` (the three FSP handshake states).
- `display_name` set to the `alias` you gave node B in node A's
  `peers` block.
- A non-zero `last_activity_ms`.

Once `established`, the session row stays put until idle-timeout
expires. The traffic counters and MMP metrics tick as data flows.

> **Watch for.** Some intermediate states may be too fast to
> screenshot at the default `fipstop` refresh rate of 2 s. Run with
> `fipstop -r 1` for a faster refresh during the exercise.

## Step 3: Watch the per-session metrics

Switch to the **Performance** tab. Each established session has a
session-layer MMP entry showing:

- `srtt_ms` — smoothed end-to-end round-trip time. On a loopback
  setup this should be small (single-digit ms or less).
- `loss_rate` — fraction of in-flight payloads inferred lost from
  counter gaps. On loopback this stays at 0.
- `path_mtu` — the end-to-end MTU the session-layer MMP currently
  believes is in force. This starts at the IPv6 floor and climbs as
  PathMtuNotification echoes arrive.
- `etx` and `goodput_bps` — derived metrics; useful as
  steady-state indicators.

The same metrics are available without the TUI:

```sh
fipsctl show sessions | jq '.sessions[] | {display_name, state, mmp}'
```

What these numbers mean is documented in
[../design/fips-mmp.md](../design/fips-mmp.md). Briefly: SRTT is
RFC 6298-style with α = 1/8; loss is bidirectional, inferred from
counter gaps in MMP reports; path MTU is end-to-end-echoed with
hysteresis on increase.

## Step 4: Watch the link below the session

Switch to the **Peers** tab. Each authenticated peer has its own
link-layer MMP block, distinct from the session-layer one above.
The link-layer metrics measure a single hop (here, A↔B over UDP
loopback), independent of any session that traverses it.

Compare the link-layer SRTT to the session-layer SRTT for any
session whose first hop is the peer you are looking at. On a
two-node mesh the two should be roughly the same — there is only
one hop to differ on.

In a multi-hop mesh they would differ: link-layer SRTT measures the
direct neighbour, session-layer SRTT measures the full end-to-end
path.

## Step 5: Read the relevant design docs

You have now seen the moving parts. To go from "I can read these
metrics" to "I understand why each one moves the way it does":

- [../design/fips-ipv6-adapter.md](../design/fips-ipv6-adapter.md)
  — DNS responder, identity cache, TUN reader/writer, IPv6 header
  compression, MTU enforcement at the TUN boundary.
- [../design/fips-session-layer.md](../design/fips-session-layer.md)
  — FSP session lifecycle: msg1 / msg2 / msg3, the rekey state
  machine, the drain window for old sessions during cutover.
- [../design/fips-mmp.md](../design/fips-mmp.md) — both link-layer
  and session-layer MMP: report format, SRTT estimation,
  loss/jitter/ETX computation, the trend indicators.
- [../design/fips-mtu.md](../design/fips-mtu.md) — what `path_mtu`
  in `show sessions` means: the proactive forward-path field, the
  reactive `MtuExceeded` mechanism, the hysteresis on increase.
- [../design/fips-architecture.md](../design/fips-architecture.md) —
  the two-layer encryption model: link-layer Noise IK over each
  hop, end-to-end Noise XK over the session.

## What you've learned

- A `.fips` name resolves through a daemon-local stub responder.
  The mapping from npub to `fd00::/8` address is deterministic and
  needs no registry.
- The kernel IPv6 stack treats the TUN adapter as an ordinary
  interface; packets to `fd00::/8` go out via that route. The daemon
  reads them off the TUN, looks up an FSP session for the
  destination (creating one if needed), and forwards them.
- The session layer (FSP) and the link layer (FMP) each maintain
  their own MMP metrics. Session-layer metrics measure the path
  end-to-end; link-layer metrics measure a single hop.
- `fipstop` exposes both views in real time. `fipsctl show sessions`,
  `fipsctl show peers`, and `fipsctl show transports` cover the same
  ground programmatically.

When something looks off in production, the `fipsctl show *` queries
are usually the first stop; the relevant design doc tells you what
the numbers mean and what they should do.
