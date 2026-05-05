# Deploy a Tor Onion Service for FIPS

The Tor transport's `directory` mode lets a FIPS node accept inbound
peer connections through a Tor onion service. Tor manages the onion
key and persistence via `HiddenServiceDir`; FIPS reads the resulting
`.onion` hostname and binds a local TCP listener that the Tor daemon
forwards inbound connections to. This mode enables Tor's `Sandbox 1`
(seccomp-bpf hardening) because no control-port interaction is
required for onion-service management.

For the Tor transport's design and the bridge-node pattern (running
Tor and UDP simultaneously), see
[../design/fips-transport-layer.md](../design/fips-transport-layer.md).
For the full `transports.tor.*` config knob inventory, see
[../reference/configuration.md](../reference/configuration.md).

## Prerequisites

- Tor daemon installed and running (Debian/Ubuntu: `apt install tor`)
- FIPS daemon configured and able to start
- Operator access to `/etc/tor/torrc` (or a drop-in under
  `/etc/tor/torrc.d/`)

## Step 1: Configure Tor's HiddenServiceDir

Add the following to `/etc/tor/torrc`:

```text
HiddenServiceDir /var/lib/tor/fips
HiddenServicePort 8443 127.0.0.1:8444
```

`HiddenServiceDir` tells Tor where to store the onion service's
private key and `hostname` file. `HiddenServicePort` declares that
inbound TCP traffic to port 8443 of the onion address should be
forwarded to `127.0.0.1:8444` on the local host — that is where FIPS
will bind its listener.

The external port (`8443` here) is what peers will connect to over
Tor; the internal target (`127.0.0.1:8444`) is purely local and is
not directly reachable from the network.

If your Tor daemon also has `Sandbox 1` enabled (recommended), the
sandbox is compatible with `HiddenServiceDir` but **incompatible**
with control-port-driven onion service creation — `directory` mode is
required for the sandbox.

## Step 2: Reload Tor and read the onion hostname

```sh
sudo systemctl reload tor@default     # or `tor` on systems without instance support
```

After Tor processes the new config, the hostname file appears:

```sh
sudo cat /var/lib/tor/fips/hostname
# xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.onion
```

Tor regenerates the onion key only on first run (or if you remove
`HiddenServiceDir`). The `hostname` value is stable across daemon
restarts as long as `HiddenServiceDir` is preserved.

## Step 3: Verify HiddenServiceDir permissions

The directory must be readable only by the Tor user (Tor refuses to
start otherwise):

```sh
ls -la /var/lib/tor/fips
# drwx------ debian-tor debian-tor ...
```

If you need the FIPS daemon to read the `hostname` file (the typical
case), either run FIPS as a user that can read it, or create a
group-readable copy that the FIPS daemon user can read. The simplest
arrangement is to make the FIPS daemon read `hostname` once at
startup before dropping privileges, but the actual deployment varies
by packaging.

## Step 4: Configure the FIPS Tor transport

In `/etc/fips/fips.yaml`, configure `transports.tor` with `mode:
directory`:

```yaml
transports:
  tor:
    mode: directory
    socks5_addr: "127.0.0.1:9050"
    connect_timeout_ms: 120000
    mtu: 1400
    directory_service:
      hostname_file: "/var/lib/tor/fips/hostname"
      bind_addr: "127.0.0.1:8444"
```

The `bind_addr` must match the *target* of the `HiddenServicePort`
directive in `torrc`. The `hostname_file` path must match
`HiddenServiceDir` plus `/hostname`.

The `socks5_addr` is the Tor SOCKS5 proxy used for *outbound*
connections to other onion services or clearnet endpoints (separate
from inbound onion service handling).

## Step 5: Reload the FIPS daemon

```sh
sudo systemctl reload-or-restart fips
```

At startup the daemon reads the `.onion` hostname from
`hostname_file`, binds `127.0.0.1:8444`, and announces the onion
endpoint internally. From this point inbound connections to
`<your-onion>.onion:8443` arrive at FIPS over Tor.

## Step 6: Verify

Check that the FIPS daemon log shows the onion endpoint at startup:

```sh
sudo journalctl -u fips -e | grep -i 'onion\|directory'
```

You should see a line indicating the onion address FIPS will accept
inbound connections on, and that the local bind on `127.0.0.1:8444`
succeeded.

From another node configured with the Tor transport in `socks5` or
`directory` mode, attempt to dial:

```sh
fipsctl connect tor:<your-onion>.onion:8443
```

A successful `fipsctl show peers` afterwards on the inbound side
shows the new peer with `transport=tor`.

## Optional: advertise the onion endpoint via Nostr discovery

If `node.discovery.nostr.enabled: true`, set
`transports.tor.advertise_on_nostr: true` so the onion endpoint
appears in this node's published advert. See
[enable-nostr-discovery.md](enable-nostr-discovery.md) Scenario 2.

## Troubleshooting

- **Tor refuses to start with `Sandbox 1` and onion-service errors.**
  `Sandbox 1` requires `directory` mode and forbids creating onion
  services through the control port. Verify your `torrc` uses
  `HiddenServiceDir` (this guide), not `ADD_ONION` via control port.
- **FIPS daemon fails to bind `127.0.0.1:8444`.** Another process is
  already bound to that port. Either stop the conflicting process or
  pick a different port and update both `torrc`'s
  `HiddenServicePort` target and `fips.yaml`'s `bind_addr` to match.
- **Onion hostname is empty or missing.** Check `journalctl -u tor`
  for permission errors on `HiddenServiceDir`. The directory must be
  owned by the Tor user with mode `0700`.
- **FIPS daemon cannot read `hostname_file`.** File is owned by the
  Tor user and not readable by the FIPS daemon user. Adjust
  permissions, or copy the hostname into a path the FIPS user can
  read.

## See also

- [../design/fips-transport-layer.md](../design/fips-transport-layer.md)
  — Tor transport design, three modes (`socks5`, `control_port`,
  `directory`), bridge-node pattern
- [../reference/configuration.md](../reference/configuration.md) —
  full `transports.tor.*` configuration knob table
- [enable-nostr-discovery.md](enable-nostr-discovery.md) — Scenario 2
  for advertising the onion endpoint to peers via Nostr
