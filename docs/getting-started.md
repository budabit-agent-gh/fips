# Getting Started with FIPS

FIPS — the Free Internetworking Peering System — is a self-organising
encrypted mesh network built on Nostr identities. Nodes authenticate
each other by Nostr public key, exchange traffic over whatever
transports are available between them (UDP, TCP, Tor, Bluetooth,
Ethernet), and present an IPv6 adapter so unmodified applications can
reach mesh peers as ordinary `.fips` hostnames.

There is no central server. Any node can run; any pair of running
nodes can mesh.

## What you'll need

- A Linux, macOS, or Windows host. Linux is the most exercised
  platform; macOS and Windows packages are available.
- For a from-source build: Rust 1.85+ (edition 2024).
- Or, for a pre-built binary: the appropriate package from the
  [Releases page](../README.md#installation) — Debian/Ubuntu `.deb`,
  Arch `fips` AUR package, OpenWrt `.ipk`, macOS `.pkg`, or Windows
  `.zip`.

## Install

### From source

```sh
git clone <repository-url> fips
cd fips
cargo install --path .
```

The binaries land in `~/.cargo/bin/`: `fips` (daemon), `fipsctl`
(control-socket client), `fipstop` (live-status TUI), and on Linux
`fips-gateway` (the LAN-to-mesh sidecar).

### From a package

The packaged builds set up the daemon, install systemd / launchd /
Windows-service unit files, drop a default `fips.yaml`, and create the
`fips` system group. See the project [README](../README.md#installation)
for per-distribution instructions.

## Try it

Walk through the [first-mesh tutorial](tutorials/first-mesh.md) to
bring up two daemons on one machine, watch them peer, and reach one
node from the other by `.fips` hostname.

## Where to go next

Documentation is organised into four sections, each with a different
job. Pick the one that matches what you want to do.

### [Tutorials](tutorials/)

Step-by-step lessons that take you from zero to a working setup.
Read these end-to-end. Start with
[first-mesh](tutorials/first-mesh.md) and follow with
[ipv6-adapter-walkthrough](tutorials/ipv6-adapter-walkthrough.md) to
understand what each piece does.

### [How-To Guides](how-to/)

Task-oriented recipes for operators with a specific goal: enable a
firewall, deploy the LAN gateway, set up Bluetooth peering,
diagnose an MTU problem, configure persistent identity. Each guide
takes the shortest correct path from "I want to do X" to "X is done".

### [Reference](reference/)

Lookup material consulted on demand: wire formats, configuration
keys, command-line flags, control-socket commands. Austere by
design; no guidance on when to use a feature.

### [Design](design/)

Architectural and protocol-level explanations: the mesh layer, the
session layer, the spanning tree, Bloom-filter discovery, the
unified MTU model, the IPv6 adapter. Read these to understand *why*
FIPS makes the choices it does.

The design section's
[fips-concepts.md](design/fips-concepts.md) is a good entry point if
you want the mental model before touching any commands.
