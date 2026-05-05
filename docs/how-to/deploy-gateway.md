# Deploy `fips-gateway` (LAN-to-Mesh Bridging)

`fips-gateway` is a sidecar binary that lets unmodified LAN hosts
reach FIPS mesh destinations through DNS proxy + virtual-IP NAT, with
no FIPS software on the LAN client side. For the gateway design (NAT
pipeline, virtual IP pool lifecycle, DNS resolution flow), see
[../design/fips-gateway.md](../design/fips-gateway.md). For the full
`gateway.*` configuration block, see
[../reference/configuration.md](../reference/configuration.md).

This guide covers gateway-host setup and LAN-client setup.

## Gateway host setup

The host running `fips-gateway` must satisfy the following:

### FIPS daemon prerequisites

- The FIPS daemon (`fips`) must be running on the same host with the
  TUN adapter enabled (`fips0` interface present) and the DNS
  resolver enabled (default port 5354).
- The daemon's DNS resolver must be reachable from `fips-gateway` —
  by default that is `127.0.0.1:5354`.

### Kernel sysctls

```sh
sudo sysctl -w net.ipv6.conf.all.forwarding=1
sudo sysctl -w net.ipv6.conf.all.proxy_ndp=1
```

`forwarding` lets the host route IPv6 packets between the LAN
interface and `fips0`. `proxy_ndp` lets the gateway answer Neighbor
Solicitation requests for virtual-pool addresses so LAN clients can
resolve their link-layer addresses.

Persist via a drop-in:

```sh
sudo tee /etc/sysctl.d/60-fips-gateway.conf <<'EOF'
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.all.proxy_ndp = 1
EOF
sudo sysctl --system
```

### Capability

`fips-gateway` requires `CAP_NET_ADMIN` to manage its nftables
table (`inet fips_gateway`) and proxy-NDP entries. Either run as
root (the systemd unit shipped with the package does this) or set
the file capability:

```sh
sudo setcap cap_net_admin+ep /usr/bin/fips-gateway
```

### Pool route

At startup `fips-gateway` adds `local <pool-cidr> dev lo` to the
local routing table. This tells the kernel to accept packets
destined for pool addresses as locally-owned, enabling the NAT
processing path. The route is cleaned up on shutdown.

You do not have to install this route manually — `fips-gateway`
manages it. But if you see "destination unreachable" errors for
pool addresses on the gateway host itself, verify the route is
present:

```sh
ip -6 route show table local | grep <pool-cidr>
```

### Configuration

In `/etc/fips/fips.yaml`, populate the `gateway` block with at
minimum `pool` and `lan_interface`:

```yaml
gateway:
  enabled: true
  pool: "fd01::/112"
  lan_interface: "enp3s0"
  dns:
    listen: "[::]:53"
    upstream: "127.0.0.1:5354"
    ttl: 60
```

Pick a pool CIDR that does **not** overlap with any address space
already in use on the LAN or in the mesh (`fd00::/8` is the FIPS
mesh address space; pick a different `fdXX::/N` for the gateway
pool). The `/112` size gives 65536 virtual IPs, which is the gateway
cap regardless of CIDR width.

Start the gateway:

```sh
sudo systemctl enable --now fips-gateway
```

## LAN client setup

LAN clients need no FIPS software. They require two things:

### Route to the virtual IP pool

Each client must route the gateway's pool CIDR to the gateway's
LAN-side IPv6 address. Three options:

- **Per-host static route** (simplest for testing):

  ```sh
  sudo ip -6 route add fd01::/112 via fe80::<gateway-link-local>%<iface>
  ```

  Or if the gateway has a stable global LAN address:

  ```sh
  sudo ip -6 route add fd01::/112 via <gateway-lan-addr>
  ```

- **Via the LAN router**: configure the router to advertise the pool
  route to all clients (depends on router OS — typically a static
  route entry).

- **Via DHCPv6 / RA**: advertise the route via Router Advertisement
  Route Information option (RFC 4191), if the LAN's RA daemon
  supports it.

### DNS resolution for `.fips`

LAN clients need their DNS resolver to forward `.fips` queries to
the gateway's DNS listener. Two patterns:

- **LAN-wide DNS forwarder**: configure the LAN's main DNS server
  (Pi-hole, Unbound, dnsmasq) to forward `.fips` to the gateway. For
  Unbound:

  ```text
  forward-zone:
      name: "fips."
      forward-addr: <gateway-lan-addr>@53
  ```

- **Per-host resolver**: point individual clients at the gateway as
  their DNS server. **Caveat**: the gateway returns `REFUSED` for
  any non-`.fips` query, so clients must have a fallback resolver
  configured (or you must run a local stub forwarder that delegates
  only `.fips` to the gateway).

### Verify

From a LAN client:

```sh
dig @<gateway-lan-addr> hostname.fips AAAA
# Expect an AAAA from the pool CIDR

ping6 hostname.fips
# Should succeed via the gateway
```

If either step fails, see
[troubleshoot-gateway.md](troubleshoot-gateway.md).

## See also

- [../design/fips-gateway.md](../design/fips-gateway.md) — gateway
  design, NAT pipeline, virtual IP pool lifecycle
- [../reference/configuration.md](../reference/configuration.md) —
  full `gateway.*` configuration block
- [troubleshoot-gateway.md](troubleshoot-gateway.md) — diagnostic
  recipes
