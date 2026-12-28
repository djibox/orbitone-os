> [Manuals](_index.md) · Administer · **Public alpha** · [Français](../services-configuration-guide.md)

# Configuring OrbitOne OS network services

**1.3.0-alpha.1** · Use a disposable VM with one client on an isolated network. The six examples below are configuration fragments. Merge one at a time into a complete copy of `/etc/services.conf`. Missing sections revert to their defaults.

[Administration guide](ADMIN_MASTERBOOK_NETWORK_SERVICES.md) · [Test coverage](QUALIFICATION_ORBITONE.md)

## Validate before applying

1. From the local console, record `config status --json` and `config cat`. Keep a copy of the original file before making any changes.
2. Prepare `/tmp/lab.conf` and run `config check /tmp/lab.conf`. Resolve every diagnostic before proceeding.
3. As root, run `config apply /tmp/lab.conf`. Compare `config status --json` and `service status --json`, then check the service from another machine. Applying a temporary file changes the in-memory configuration.
4. Reapply the original file to roll back. To keep your changes, save the validated configuration separately to `/etc/services.conf` on persistent storage and check it again after reboot.

Loading treats seven sections independently. An invalid section keeps its last valid settings on reload or uses factory defaults at boot. The applied section count includes disabled services. **`config reset` overwrites the saved file.**

## 1. Ethernet client

After accepting the license, check `dhcp status`. As root, `dhcp discover` requests a lease and `dhcp renew` attempts renewal. `dhcp release` clears the local lease. Verify the server state separately.

```ini
[dhcp]
mode = client
interface = eth0

[samba]
enabled = false
```

## 2. Local DNS

Adapt addresses to the lab. Check `named status --json` and `named zones`, then query the server from the client. The manual UDP 10053 diagnostic runs independently of this UDP 53 DNS server.

```ini
[dns]
local_zone = orbitone.test
server_enabled = true
server_port = 53
cache_ttl = 300
auto_ptr = true
record = storage 192.168.10.2 600
```

## 3. Experimental DHCP server

**Keep all other DHCP servers off this segment.** Confirm `192.168.10.1` is free and run `net config 192.168.10.1/24` as root before applying. The address and mask must match `eth0`. Verify the advertised gateway and DNS server. The pool varies only in the last octet and excludes reserved addresses, the server and the gateway.

```ini
[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.50
pool_end = 192.168.10.200
lease_time = 43200
```

Compare `dhcpd status --json` and `dhcpd leases` before and after a direct Ethernet client requests a lease. Leases live in memory. DHCP relays are unsupported. Run `dhcpd stop` and restore the original file before reconnecting the machine.

## 4. Read-only SMB2 share

Use only synthetic files in `/tmp/share`. Check [peer permissions](LAN_ZERO_TRUST_PEER_AUTH.md) and account permissions. Shares default to read-only with guest access disabled. Even an allowed guest remains read-only. Reloading SMB closes open sessions and files.

```ini
[samba]
enabled = true
netbios_name = ORBIT-LAB
workgroup = WORKGROUP

[samba.share.public]
path = /tmp/share
read_only = true
guest_ok = false
```

## 5. Embedded HTTP server

Use only synthetic public files in `/var/www`. Check `httpd status --json` and request `/` from an approved peer. Never send tokens over this plaintext connection. The TCP 18080 diagnostic responds separately to `GET /health`.

```ini
[httpd]
enabled = true
port = 8080
tls_enabled = false
```

## 6. Disabled services

Keep `enabled = false` in `[sshd]` or its alias `[ssh]`. Enabling the section is rejected and the legacy `port` setting opens no listener. On x86-64, only the manual SSH-2 identification diagnostic uses TCP 10022. It provides no remote access.

```ini
[sshd]
enabled = false

[ntpd]
enabled = false

[nfsd]
enabled = false
```

Inspect `ntpd status --json`, `nfsd status --json` and `sshd status --json`. Verify denial from a second machine and retain a redacted record of the result.
