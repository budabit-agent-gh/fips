# How-To Guides

Task-oriented, step-by-step recipes for operators with a specific
goal in mind. Each guide assumes the reader already knows what FIPS
is and wants to get a particular thing done — enable a feature,
deploy a component, troubleshoot a class of problem.

How-to guides do not teach concepts (that is the role of design/)
and do not enumerate options (that is the role of reference/). They
take the reader along the shortest correct path from "I want to do
X" to "X is done".

## Available Guides

| Guide | Goal |
| ----- | ---- |
| [enable-mesh-firewall.md](enable-mesh-firewall.md) | Activate the default-deny nftables baseline on `fips0` |
| [enable-nostr-discovery.md](enable-nostr-discovery.md) | Turn on Nostr-mediated discovery (5 scenarios) |
| [deploy-tor-onion.md](deploy-tor-onion.md) | Run a Tor onion service for inbound FIPS connections |
| [tune-udp-buffers.md](tune-udp-buffers.md) | Set host sysctls so FIPS UDP sockets don't get clamped |
| [grant-tun-privileges.md](grant-tun-privileges.md) | Three options for giving the daemon `CAP_NET_ADMIN` |
| [deploy-gateway.md](deploy-gateway.md) | Set up `fips-gateway` for LAN-to-mesh bridging |
| [troubleshoot-gateway.md](troubleshoot-gateway.md) | Diagnostic recipes for gateway issues |

Additional guides will land alongside the next round of doc work:
persistent identity, Bluetooth peer setup, and MTU diagnosis.
