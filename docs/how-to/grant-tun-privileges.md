# Grant TUN Device Privileges to the FIPS Daemon

The FIPS IPv6 adapter creates a TUN device (`fips0` by default) so
that unmodified IPv6 applications can route through the mesh. TUN
device creation requires `CAP_NET_ADMIN` on Linux. For the design
context (why the adapter needs a TUN, how the adapter integrates with
the kernel routing table), see
[../design/fips-ipv6-adapter.md](../design/fips-ipv6-adapter.md).

This guide covers the three operator options for granting the
required privilege, with their respective trade-offs.

## Option 1: Run the daemon as root

The simplest option: run `fips` as root. The systemd unit shipped in
the Debian package does this by default.

**Trade-off:** the daemon has full root authority, including outside
its actual network needs. Acceptable for single-purpose hosts; less
desirable for shared hosts.

No additional setup needed if you use the packaged systemd unit.

## Option 2: Set `cap_net_admin+ep` on the binary

File capabilities let the binary acquire `CAP_NET_ADMIN` at exec
time without running as root. Useful when you want to run the daemon
as an unprivileged user.

```sh
sudo setcap cap_net_admin+ep /usr/bin/fips
```

Verify:

```sh
getcap /usr/bin/fips
# /usr/bin/fips cap_net_admin=ep
```

The daemon can now create TUN devices when run by any user.

**Trade-off:**

- The capability is attached to the binary file. **Re-applying the
  capability after every package upgrade is required**, because
  package upgrades replace the binary file and lose the cap. A
  postinst snippet or a systemd `ExecStartPre` line can automate
  this.
- File capabilities are stripped when the binary is copied across
  most filesystems and when it is downloaded via web tooling. If you
  build from source and install manually, remember to re-`setcap`
  after each rebuild.
- `LD_LIBRARY_PATH` and similar environment-driven loader controls
  are stripped at exec time when file capabilities are present; this
  is normally what you want, but development workflows that rely on
  custom library paths may be surprised.

## Option 3: Pre-create a persistent TUN device

Create the TUN device out-of-band as root and hand it to the FIPS
daemon. The daemon then opens the existing device rather than
creating a new one, so it doesn't need `CAP_NET_ADMIN` itself.

```sh
# As root, once at boot (or via systemd-tmpfiles, networkd, etc.)
sudo ip tuntap add dev fips0 mode tun user fips group fips
sudo ip link set dev fips0 up
```

Substitute the actual user and group the FIPS daemon runs as.

The daemon configuration (`tun.name: fips0`) then opens the existing
device.

**Trade-off:**

- The TUN device must be re-created on every boot (it is not
  persistent across reboots by default). A systemd unit, an
  `/etc/systemd/network/` file, or an `/etc/network/interfaces`
  hook handles this.
- The device's IPv6 address still needs to be configured by the FIPS
  daemon, which requires the daemon to be able to invoke the netlink
  call. Depending on the kernel and capability state, this may still
  require `CAP_NET_ADMIN` at runtime even when the TUN device
  itself was pre-created. Verify in your environment before relying
  on this option exclusively.
- This approach is most useful for development and for sandboxed
  deployments (containers without `CAP_NET_ADMIN`) where you want
  the device created externally.

## Which option to use

| Situation | Recommended option |
| --------- | ------------------ |
| Stock package install, single-purpose host | Option 1 (root) |
| Hardened deployment, daemon as unprivileged user | Option 2 (`setcap`) |
| Container without `CAP_NET_ADMIN` | Option 3 (pre-created device) |
| Development | Option 1 or Option 2 |

## See also

- [../design/fips-ipv6-adapter.md](../design/fips-ipv6-adapter.md) —
  IPv6 adapter design, TUN interface architecture
- [../reference/configuration.md](../reference/configuration.md) —
  `tun.*` configuration block
