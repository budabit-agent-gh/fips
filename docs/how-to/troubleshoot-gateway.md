# Troubleshoot `fips-gateway`

Diagnostic recipes for `fips-gateway`. For gateway design and
deployment, see [../design/fips-gateway.md](../design/fips-gateway.md)
and [deploy-gateway.md](deploy-gateway.md).

## "No gateway section in configuration"

The `fips-gateway` binary loads the same config file as the daemon.
If it cannot find a `gateway:` section, point it at the right file
explicitly:

```sh
fips-gateway --config /etc/fips/fips.yaml
```

Also confirm the section is present and `enabled: true`:

```sh
grep -A1 '^gateway:' /etc/fips/fips.yaml
```

## DNS queries fail

Symptom: LAN clients get SERVFAIL or no response when querying
`.fips` names; or the gateway log shows DNS upstream timeouts.

**Step 1.** Verify the daemon resolver is running and reachable from
the gateway host:

```sh
dig @127.0.0.1 -p 5354 hostname.fips AAAA
```

If this returns no answer or fails, the FIPS daemon's DNS resolver is
not running or not enabled. Check the daemon config has
`dns.enabled: true` (this is the default).

**Step 2.** Verify the gateway is listening on its DNS port:

```sh
ss -tunlp | grep -E ':53\b'
```

If nothing is listening on the configured `dns.listen` address, the
gateway either failed to start or is bound to a different address.
Check the gateway log: `journalctl -u fips-gateway -e`.

**Step 3.** Verify the LAN client can reach the gateway's DNS port:

```sh
# from the LAN client
dig @<gateway-lan-addr> hostname.fips AAAA
```

If this hangs, the LAN-side firewall is blocking DNS, or the route
to the gateway is missing.

## Ping works but TCP does not

Symptom: `ping6 <virtual-ip>` succeeds from a LAN client, but TCP
connections (SSH, HTTP) hang or time out.

This usually means the masquerade rule is missing or misconfigured.
Inspect the gateway's nftables table:

```sh
sudo nft list table inet fips_gateway
```

Verify the `postrouting` chain contains a masquerade rule matching
`oifname "fips0"`. Without masquerade, the mesh peer sees a source
address (from the virtual pool) it cannot route replies to, and
return packets are black-holed.

If the rule is missing, restart the gateway — the table is rebuilt
atomically on every mapping change and on startup.

## Connection timeout

Symptom: any traffic to a virtual pool address times out, including
ping.

**Step 1.** Verify IPv6 forwarding is enabled on the gateway host:

```sh
sysctl net.ipv6.conf.all.forwarding
# Expect: net.ipv6.conf.all.forwarding = 1
```

If 0, enable it (see
[deploy-gateway.md](deploy-gateway.md#kernel-sysctls) for persistent
setup).

**Step 2.** Verify the pool route exists:

```sh
ip -6 route show table local | grep <pool-cidr>
```

If the route is missing, the kernel does not recognize pool addresses
as locally-owned and drops the packets before NAT can process them.
The gateway adds this route at startup; if it's missing, check the
gateway log for startup errors.

**Step 3.** Verify the destination mesh address actually exists in
the FIPS daemon's identity cache:

```sh
fipsctl show identity-cache | grep <fd00-mesh-addr>
```

If the entry is missing, the DNS-side mapping never primed the
identity cache, which means the daemon resolver did not actually
resolve the `.fips` name. Re-test the DNS path:

```sh
dig @127.0.0.1 -p 5354 hostname.fips AAAA
```

## Virtual IP unreachable from client

Symptom: client cannot reach the virtual IP at all (no ping, no
ARP/ND response).

**Step 1.** Verify the client has a route to the pool via the
gateway:

```sh
# from the LAN client
ip -6 route get <virtual-ip>
```

The output should show the gateway as the next-hop. If it shows
something else (or "unreachable"), fix the LAN-side route — see
[deploy-gateway.md](deploy-gateway.md#route-to-the-virtual-ip-pool).

**Step 2.** On the gateway, verify proxy NDP entries exist for
allocated virtual IPs:

```sh
ip -6 neigh show proxy
```

If proxy NDP entries are missing, the gateway cannot answer Neighbor
Solicitation requests for virtual IPs on the LAN, so clients cannot
resolve the link-layer address and packets never leave the client's
NIC.

The gateway adds these entries when a mapping is created (i.e., when
a `.fips` DNS query allocates a virtual IP). If they're absent,
trigger a DNS query first:

```sh
dig @<gateway-lan-addr> hostname.fips AAAA
```

Then re-check `ip -6 neigh show proxy`.

**Step 3.** Verify `proxy_ndp` is enabled in the kernel:

```sh
sysctl net.ipv6.conf.all.proxy_ndp
# Expect: net.ipv6.conf.all.proxy_ndp = 1
```

If 0, enable it (see
[deploy-gateway.md](deploy-gateway.md#kernel-sysctls)).

## Port 53 conflict

Symptom: gateway fails to start with "address already in use" on
port 53.

Another DNS server (systemd-resolved, dnsmasq, BIND) is bound to
port 53. Identify it:

```sh
sudo ss -tulnp | grep ':53'
```

Two options:

**Option A: use an alternate listen address.** Pick a port that
doesn't conflict and update the gateway config:

```yaml
gateway:
  dns:
    listen: "192.168.1.1:5353"
```

Then either configure LAN clients to query the alternate port
directly, or run a forwarding stub on port 53 that delegates `.fips`
queries to the gateway.

**Option B: relocate the conflicting resolver.** Move the existing
DNS server to a different port (or disable it if not needed) and let
the gateway bind 53. Practical for systemd-resolved (set
`DNSStubListener=no`) but rarely worth it for production resolvers.

## See also

- [../design/fips-gateway.md](../design/fips-gateway.md) — gateway
  design, NAT pipeline, virtual IP pool lifecycle, security
  considerations
- [deploy-gateway.md](deploy-gateway.md) — gateway-host and
  LAN-client setup
- [../reference/configuration.md](../reference/configuration.md) —
  full `gateway.*` configuration block
