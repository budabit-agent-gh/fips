# Your First FIPS Mesh

In this tutorial you will bring up two FIPS daemons on a single Linux
machine, peer them over UDP on the loopback interface, and reach one
node from the other by `.fips` hostname. By the end you will have
seen the full request flow — DNS resolution, FSP session setup,
forwarded packets — for a real mesh of two nodes you can poke at.

The whole exercise should take about 20 minutes. If you have already
read [getting-started.md](../getting-started.md) and have `fips`,
`fipsctl`, and `fipstop` installed, you have everything you need.

## What you'll build

```text
   ┌────────────────────┐         UDP/IPv4         ┌────────────────────┐
   │    fips daemon A   │  127.0.0.1:2121 ── 2122  │    fips daemon B   │
   │  npub1...A         │ ──────────────────────── │  npub1...B         │
   │  fips0  fd97:...:A │                          │  fips0  fd97:...:B │
   │  DNS  127.0.0.1:5354│                         │  DNS  127.0.0.1:5355│
   └────────────────────┘                          └────────────────────┘
```

Two daemons, two persistent identities, two TUN adapters, two DNS
responders, one UDP-over-loopback link between them. Each daemon runs
in its own terminal.

> **Note on TUN privileges.** The daemon needs `CAP_NET_ADMIN` to
> create the TUN adapter. You can run each daemon under `sudo`, or
> grant the binary the capability once with `sudo setcap
> cap_net_admin+ep $(which fips)`. Both approaches work for this
> tutorial; pick whichever you prefer. See
> [../how-to/grant-tun-privileges.md](../how-to/grant-tun-privileges.md)
> for the full options.

## Step 1: Pick a working directory

```sh
mkdir -p ~/fips-tutorial && cd ~/fips-tutorial
```

Everything in the tutorial — config files, key files, generated
identities — lives in this directory. There is nothing system-wide.

## Step 2: Generate two persistent identities

Each daemon needs a stable Nostr keypair. The simplest way is to let
`fipsctl keygen` do it.

```sh
mkdir -p node-a node-b
fipsctl keygen --dir ./node-a
fipsctl keygen --dir ./node-b
```

`keygen` writes `fips.key` (mode 0600) and `fips.pub` (mode 0644)
into each directory and prints the new npub on stderr. Print them
again so you can paste them into the configs:

```sh
cat node-a/fips.pub
cat node-b/fips.pub
```

You should see two lines that start with `npub1...`. Keep this
window open; you will substitute these values into the config files
in the next step.

## Step 3: Write the two configs

Create `node-a/fips.yaml`. Replace `<NODE_B_NPUB>` with the npub you
just printed for node B (the **other** node — A peers with B, so A's
config references B).

```yaml
# node-a/fips.yaml
node:
  identity:
    persistent: true
  control:
    socket_path: ./node-a/control.sock

tun:
  enabled: true
  name: fipsA0
  mtu: 1280

dns:
  enabled: true
  bind_addr: "127.0.0.1"
  port: 5354

transports:
  udp:
    bind_addr: "127.0.0.1:2121"

peers:
  - npub: "<NODE_B_NPUB>"
    alias: "node-b"
    addresses:
      - transport: udp
        addr: "127.0.0.1:2122"
    connect_policy: auto_connect
```

And `node-b/fips.yaml` — note the swapped ports, swapped TUN name,
and B-references-A in the peers block:

```yaml
# node-b/fips.yaml
node:
  identity:
    persistent: true
  control:
    socket_path: ./node-b/control.sock

tun:
  enabled: true
  name: fipsB0
  mtu: 1280

dns:
  enabled: true
  bind_addr: "127.0.0.1"
  port: 5355

transports:
  udp:
    bind_addr: "127.0.0.1:2122"

peers:
  - npub: "<NODE_A_NPUB>"
    alias: "node-a"
    addresses:
      - transport: udp
        addr: "127.0.0.1:2121"
    connect_policy: auto_connect
```

Why the explicit `node.control.socket_path`? Both daemons would
otherwise try to bind the same default socket path. `sudo`
typically does not propagate `XDG_RUNTIME_DIR` from your user to
root, so both processes fall through to `/run/fips/control.sock`
and the second daemon's bind fails. Pinning each daemon to a
working-directory-local path side-steps the collision and keeps
the tutorial self-contained.

## Step 4: Start the daemons

In one terminal:

```sh
cd ~/fips-tutorial
sudo fips -c ./node-a/fips.yaml
```

In a second terminal:

```sh
cd ~/fips-tutorial
sudo fips -c ./node-b/fips.yaml
```

Within the first second or two of startup, expect to see lines
mentioning each of the following (the actual lines carry an ISO
timestamp and a `fips:` target prefix that have been omitted here):

- `FIPS <version> starting`
- `Loaded config file path=./node-a/fips.yaml`
- `Loaded persistent identity from key file path=./node-a/fips.key`
- A `Node created:` block listing the daemon's npub, node_addr
  (hex), and IPv6 address (`fd97:…`)
- `Control socket listening path=./node-a/control.sock`
- `FIPS running`

> **Watch for.** Within a few seconds of both daemons being up, each
> side should log handshake activity (Noise IK link handshake, peer
> authenticated) and an MMP entry mentioning the new peer. The exact
> log line wording may vary — what matters is that each side mentions
> the other's npub. Flag the precise message format if you start
> automating against it.

If both daemons came up cleanly, leave them running.

## Step 5: Inspect the mesh

In a third terminal, query node A's daemon. Because the configs
in Step 3 pinned each daemon to its own control socket, every
`fipsctl` invocation needs the matching `-s` flag:

```sh
sudo fipsctl -s ./node-a/control.sock show peers
```

Expect a `peers` array with one entry whose `npub` matches node B's
public key. Useful fields to skim:

- `connectivity` — should be active / authenticated.
- `transport_addr` — `127.0.0.1:2122`.
- `transport_type` — `udp`.
- `mmp.srtt_ms` — present once the first MMP report has been
  exchanged.

Then check the transport view:

```sh
sudo fipsctl -s ./node-a/control.sock show transports
```

The single UDP transport should be in a running state with `mtu`
around 1472 and a non-zero local_addr.

`fipstop` shows the same data live:

```sh
sudo fipstop -s ./node-a/control.sock
```

Press `Tab` to cycle through the panels. The Peers tab shows the
authenticated peer; Transports shows the UDP listener; Performance
shows the MMP metrics ticking.

To inspect node B instead, swap the socket path:

```sh
sudo fipsctl -s ./node-b/control.sock show peers
```

> Why `sudo` on `fipsctl`? The control sockets were created by
> the daemons running under `sudo`, with mode `0770 root:fips`.
> Either invoke `fipsctl`/`fipstop` under `sudo` (as shown), or
> add your user to the `fips` group and re-login. The `sudo`
> route is the simplest for a single-machine tutorial.

## Step 6: Reach across the mesh

Both daemons are running their own DNS responder. Node A's resolver
listens on `127.0.0.1:5354`; node B's on `127.0.0.1:5355`. Either
will resolve `<npub>.fips` to the corresponding `fd97:...` address.

From your shell, query node A's DNS for node B's address:

```sh
dig @127.0.0.1 -p 5354 $(cat node-b/fips.pub).fips AAAA +short
```

You should see one `fd97:...` line — that's node B's mesh address.

Now ping it across the mesh:

```sh
ping6 -c 4 $(dig @127.0.0.1 -p 5354 $(cat node-b/fips.pub).fips AAAA +short)
```

Expect four replies. The first packet may take longer than subsequent
ones — that round trip includes destination discovery, FSP session
establishment, and the proactive path-MTU probe.

To use the `.fips` name directly without `dig`, configure your local
resolver to forward `.fips` to `127.0.0.1:5354`. The mechanics depend
on your distro (systemd-resolved drop-in, dnsmasq stanza, raw
`/etc/resolv.conf` edit). Once that is in place:

```sh
ping6 -c 4 $(cat node-b/fips.pub).fips
ssh user@$(cat node-b/fips.pub).fips    # if node B has sshd listening on its TUN
```

## Step 7: Tear down

`Ctrl-C` each daemon. The TUN adapters disappear, the UDP sockets
close, the control sockets are removed.

The persistent key files in `node-a/` and `node-b/` survive the
shutdown — restarting either daemon with the same config will re-use
the same identity. To wipe the identities entirely:

```sh
rm -rf node-a node-b
```

## What you've learned

You now have hands-on experience with the FIPS data plane:

- **Identity** is a Nostr keypair held in `fips.key` / `fips.pub`.
  The npub deterministically maps to an `fd00::/8` mesh address.
- **A daemon** binds one or more transport instances (here, UDP),
  authenticates peers over those transports, and exposes the mesh
  through a TUN adapter and a `.fips` DNS responder.
- **Two daemons peer** by referencing each other's npub in their
  `peers` block. After one round of Noise IK plus MMP exchange they
  are an active mesh of two nodes.
- **Reaching a peer** by name uses the local resolver to convert the
  `.fips` hostname to the peer's mesh IPv6 address, then sends IPv6
  packets through the TUN, where the daemon picks them up and
  forwards them as session-encrypted FSP datagrams.

For "what just happened, in detail":

- [../design/fips-architecture.md](../design/fips-architecture.md) —
  the protocol stack and the two-layer encryption model.
- [../design/fips-mesh-layer.md](../design/fips-mesh-layer.md) —
  Noise IK, link encryption, hop-by-hop forwarding.
- [../design/fips-session-layer.md](../design/fips-session-layer.md)
  — end-to-end Noise XK, session lifecycle.
- [../design/fips-ipv6-adapter.md](../design/fips-ipv6-adapter.md) —
  TUN, DNS, MTU enforcement.

When you are ready to peek under the hood for a specific request:

- [ipv6-adapter-walkthrough.md](ipv6-adapter-walkthrough.md) — trace
  one `ssh` from the TUN packet through the session setup back to
  the application.
