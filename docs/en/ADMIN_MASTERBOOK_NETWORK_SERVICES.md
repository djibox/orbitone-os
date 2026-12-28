> [Manuals](_index.md) · Administer · **Public alpha** · [Français](../ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)

# OrbitOne OS network administration guide

A controller listed by `hardware qa` can still lack a link. Check the Ethernet interface, address and route before testing a service. The [Wi-Fi survey and Bluetooth LE discovery under development](GLASS_B1_B2_P3.md) do not establish IP connectivity.

**Version 1.3.0-alpha.1 · x86-64**. Use an isolated segment, a local console and a test client. Network tests for this alpha used virtual machines. Windows domain interoperability and sustained workloads on physical hardware still need qualification.

[Service configuration](services-configuration-guide.md) · [Peer permissions](LAN_ZERO_TRUST_PEER_AUTH.md) · [Windows tests](WINDOWS_CLIENT_TESTING_GUIDE.md) · [Results](QUALIFICATION_ORBITONE.md)

## Prepare a session

1. On a disposable Server VM, check `profile status`, `ifconfig`, `route` and `dhcp status`. Use Ethernet. Physical Wi-Fi association still needs qualification.
2. Record `config status --json`, `service status --json`, `ss` and `iptables -L INPUT`. Keep the default deny policy. Back up `/etc/services.conf` before editing it.
3. Test one service at a time with synthetic data. Use a local root session to change services and firewall rules. Compare configuration, process state, network listeners and the response seen by the client.
4. Check initial denial, an authorized exchange and denial after revocation. A TCP connection alone does not establish authentication or file transfer.

## Embedded services

| Section | Checks | What to verify |
| --- | --- | --- |
| `[dns]` | `named status --json` and `named zones` | The resolver and local server have separate roles. Query an A record over UDP 53 and verify the address and TTL. |
| `[dhcp]` | `dhcp status` and `dhcpd leases` | One role per interface. The experimental server needs a static address on `eth0` and a segment without another DHCP server. |
| `[samba]` | `share list --json` and `share peer list` | SMB2 uses TCP 445. Start with `read_only = true` and `guest_ok = false`. Reloading closes sessions. |
| `[httpd]` | `httpd status --json` and `httpd test` | On TCP 8080, `/` serves static files. Routes under `/api/` and the `/_orbit/dashboard` page require a token. Never send secrets over plaintext HTTP. |
| `[sshd]` | `sshd status --json` | Keep `enabled = false`. TCP 22 remains closed. |
| `[ntpd]` | `ntpd status --json` and `ntpd peers` | Check the `upstream` address. `poll_interval` is an exponent from 4 to 17. The value 6 means 64 seconds. |
| `[nfsd]` | `nfsd status --json` and `nfsd exports --json` | NFSv3 starts disabled. Verify the read-only `/tmp/share` export. Never share a system directory. |

Experimental directory and domain features do not guarantee Active Directory enrollment. Root can use `share pdc status` to inspect local counters. Keep production accounts out of these tests.

## Manual x86-64 diagnostics

These three processes operate independently of the embedded service sections. As root, run `service start <name>`, check `service status --json` and test from the client. Finish with `service stop <name>`. Restarts are manual.

| Name | Port | Expected observation |
| --- | --- | --- |
| `dns` | UDP 10053 | An A query for `orbitone.test.` returns the current IPv4 address with a 30-second TTL. No recursion, forwarding or TCP. |
| `httpd` | TCP 18080 | `GET /health` with a Host header returns HTTP 200 and `ok` followed by a newline. This endpoint has no authentication or TLS. |
| `sshd` | TCP 10022 | The server exchanges SSH-2 identification strings and closes before key exchange. Remote login, shell and SFTP are unavailable. |

### Restrict access to the test client

This HTTP example uses server `10.0.2.15` and a single client `10.0.2.2` on a private Ethernet link. Check the INPUT policy and adapt both addresses before adding a temporary rule.

```text
iptables -L INPUT
iptables -A INPUT -i eth0 -p tcp -s 10.0.2.2/32 -d 10.0.2.15/32 --dport 18080 -j ACCEPT
```

For SSH, `sshd test` checks the local image without starting the process. Inspect `running` and `listening` in `sshd status --json`. The diagnostic also requires valid approval bound to the peer's IPv4 and MAC addresses. Verify the pending request before approving it.

## Close the lab

Stop the diagnostic, revoke peer approval and run `iptables -L INPUT` again. Remove only the added rule using `iptables -D INPUT <position>` with its current one-based number. Restore the saved configuration. Verify denial after reboot and retain the results without tokens or personal identifiers.
