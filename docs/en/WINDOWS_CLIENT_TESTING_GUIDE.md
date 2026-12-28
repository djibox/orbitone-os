> [Manuals](_index.md) · Administer · **Public alpha** · [Français](../WINDOWS_CLIENT_TESTING_GUIDE.md)

# OrbitOne OS — Testing from Windows 10 or 11

**1.3.0-alpha.1** · Use this procedure to record results on a Windows lab machine. Domain enrollment and full SMB interoperability still need qualification. Keep production machines, real accounts and sensitive data out of the test.

[Configuration](services-configuration-guide.md) · [Peer access](LAN_ZERO_TRUST_PEER_AUTH.md) · [Results and limits](QUALIFICATION_ORBITONE.md)

## Preparation

1. Connect an OrbitOne Server VM and a Windows client to an isolated Ethernet segment. Record the Windows build, security policies and both IPv4 addresses. The examples assume server `192.168.10.2` and client `192.168.10.20`.
2. On OrbitOne, inspect `profile status`, `ifconfig` and `iptables -L INPUT`. Prepare the read-only public share and embedded HTTP examples in the configuration guide. Create a synthetic `/tmp/share/lecture.txt` file and a test page at `/var/www/index.html`.
3. Check `config status --json`, `share list --json`, `httpd status --json` and `share peer list`. Restrict temporary firewall rules to the Windows client and the ports being tested.
4. Keep workstation signing and authentication requirements enabled. Leave guest access disabled.

## Tests from Windows

Before approving the peer, request `http://192.168.10.2:8080/` in the browser. Record denial and check the pending request on OrbitOne. After verifying the client, run `share peer allow 192.168.10.20 ro 300` as root.

| Test | What to record |
| --- | --- |
| Public page | Reload without cache. Compare the text against the test file. A 404 response can mean the file is missing. |
| Administration | Request `/api/status` without a token. Verify denial. Never send tokens over plaintext HTTP. |
| Share | Open `\\192.168.10.2\public` in Explorer with an authorized test account. If reading succeeds, compare the contents of `lecture.txt` and check that creating an empty file is denied. |
| Compatibility | If Windows policy rejects the session, record the exact message and stop that test. Keep SMB1 disabled and retain workstation protections. |

## End the session

Close client connections. Run `share peer revoke 192.168.10.20` and verify denial on a fresh request. Restore the initial configuration and firewall rules. Record HTTP, SMB and revocation results separately. A reachable port does not validate domain enrollment.
