# Transport Statistics Reference

Per-transport statistics counter inventories. Counters are exposed
through the daemon control socket (`fipsctl show transports`) and the
`fipstop` operator UI. For the transport-layer design (services
provided to FMP, transport categories, the trait surface, connection
model), see
[../design/fips-transport-layer.md](../design/fips-transport-layer.md).

The Tor counter table below is canonical. The UDP, TCP, and Ethernet
tables are flagged as **needs source extraction** — the counter sets
exist in the transport implementations but have not yet been
extracted into prose. They are listed here as placeholders so this
file is the unambiguous lookup target rather than splitting per-doc.

## Tor

| Counter | Description |
| ------- | ----------- |
| `packets_sent` / `bytes_sent` | Successful sends |
| `packets_recv` / `bytes_recv` | Successful receives |
| `send_errors` / `recv_errors` | Send/receive failures |
| `connections_established` | Successful SOCKS5 connections |
| `connect_timeouts` | Connection timeout count |
| `connect_refused` | Connection refused count |
| `socks5_errors` | SOCKS5 protocol errors |
| `mtu_exceeded` | Packets rejected for MTU violation |
| `connections_accepted` | Accepted inbound connections via onion service |
| `connections_rejected` | Rejected inbound connections (limit exceeded) |
| `control_errors` | Tor control port errors |

## UDP

The UDP transport tracks send/receive packet and byte counters,
send/receive errors, and the kernel `SO_RXQ_OVFL` drop counter that
feeds ECN congestion detection. The full counter inventory is in the
UDP transport implementation; an exhaustive prose table is pending
extraction.

> **Source extraction needed.** This table is intentionally a
> placeholder; do not infer counter names that are not listed in the
> Tor table above.

## TCP

The TCP transport tracks per-connection statistics including
send/receive byte and packet counters, send/receive errors,
connection establishment counts, connect timeouts, accepted/rejected
inbound connections, and reconnection events. The full counter
inventory is in the TCP transport implementation; an exhaustive prose
table is pending extraction.

> **Source extraction needed.** Same caveat as the UDP entry.

## Ethernet

The Ethernet (raw `AF_PACKET`) transport tracks send/receive packet
and byte counters, send/receive errors, beacons sent, beacons
received, and per-MAC peer discovery counts. The full counter
inventory is in the Ethernet transport implementation; an exhaustive
prose table is pending extraction.

> **Source extraction needed.** Same caveat as the UDP entry.

## See also

- [../design/fips-transport-layer.md](../design/fips-transport-layer.md)
  — transport-layer design, trait surface, per-transport sections
- [configuration.md](configuration.md) — `transports.*` configuration
  blocks
- [../how-to/tune-udp-buffers.md](../how-to/tune-udp-buffers.md) —
  host-side `net.core.rmem_max` / `net.core.wmem_max` setup for UDP
- [../how-to/deploy-tor-onion.md](../how-to/deploy-tor-onion.md) —
  Tor `directory` mode operator setup
