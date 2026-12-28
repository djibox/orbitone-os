> [Manuals](_index.md) · Protect · **Public alpha** · [Français](../LAN_ZERO_TRUST_PEER_AUTH.md)

# OrbitOne OS — Approving a local network peer

Seeing a network or wireless device grants no share access. Verify the Ethernet link and confirm peer identity through an independent channel before granting access.

**1.3.0-alpha.1** · Use an isolated lab with an identified test machine and synthetic data. A DHCP lease or an address on the same subnet grants no sharing privileges. Check [test coverage](QUALIFICATION_ORBITONE.md) and [service configuration](services-configuration-guide.md).

## 1. Observe denial before granting access

Record `iptables -L INPUT` and `share peer list` on OrbitOne. Make one request from the client to the selected service. A firewall rejection before peer checks can leave the pending queue empty. Limit any exception to the test client and port.

| Service | Possible result for an unapproved peer |
| --- | --- |
| HTTP or WebDAV on TCP 80 or 8080 | HTTP 403 |
| SMB2 on TCP 445 | Access denied |
| NFSv3 on 2049 | No response |
| SSH-2 diagnostic on TCP 10022 | Connection refused or interrupted |

Silence can also indicate a routing error or stopped service. Inspect the pending request with `share peer list`. Verify client identity and address independently. Treat the reported operating system as a hint.

## 2. Grant limited access

In a local root session, replace `192.168.10.20` with the verified IPv4 address of the pending client. This example requests five minutes of read-only access.

```text
share peer allow 192.168.10.20 ro 300
share peer list
```

Always specify the scope and duration in seconds. An unrecognized or omitted scope can grant `rw`. An invalid or omitted duration can leave a rule without expiration. Reserve `rw` and `full` for tests that require them.

Peer approval can affect several services. Enforce read-only access on shares and exports too. Check account permissions, read a synthetic file and verify write refusal. Approval from a pending request binds the observed MAC address to the IPv4 address. The SSH diagnostic requires that binding. It closes before key exchange and offers no remote access.

## 3. Revoke and verify

Run `share peer revoke 192.168.10.20`, inspect `share peer list` again and make a fresh client request. To explicitly block a machine, use `share peer deny 192.168.10.20`. Close client sessions, remove the temporary firewall rule and review permissions after changing networks. Start with Ethernet. Physical Wi-Fi still needs qualification.
