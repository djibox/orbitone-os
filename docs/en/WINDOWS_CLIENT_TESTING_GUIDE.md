> **Language:** [Français](../WINDOWS_CLIENT_TESTING_GUIDE.md) | **English**

# OrbitOne OS — Windows 10 / 11 Client Testing & PDC Domain Join Guide

This interoperability procedure requires a lab network. Record the exact Windows build, client policies, denials, transferred files and digests. Keep workstation security protections in place.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

> **Target Audience**: Systems administrators, network engineers, and field testers.
> **Objective**: Step-by-step validation of interoperability between a **Windows 10 / 11** client and an **OrbitOne OS** server: **SMB2** file shares, **Zero-Trust `httpd`** web hosting, and joining the native **Primary Domain Controller (PDC)** (`Kerberos 88`, `LDAPv3 389`, `DCE/RPC 135/IPC$`, `SMB2 445`).

---

## 1. Testbed Architecture

```mermaid
flowchart LR
    WIN["Windows 10/11 Client\nPowerShell / Explorer"] -->|"TCP/UDP 53 (DNS)\nTCP 445 (SMB2)\nTCP/UDP 88 (Kerberos)\nTCP 389 (LDAPv3)\nTCP 135 (DCE/RPC)\nTCP 8080 (HTTP)"| ZT["Zero-Trust LAN Filter\n(PEER_AUTH)\nshare peer allow"]
    ZT -->|"Approved (rw)"| ORBIT["OrbitOne OS Server\n(profile server)\nDC01 / CORP.ORBITONE.LOCAL"]
    ZT -->|"Unapproved"| DENY["Rejected / Quarantined\n403 / Access Denied"]
```

> [!IMPORTANT]
> By default, OrbitOne OS's **Zero-Trust LAN** policy blocks any unapproved client host. You must explicitly authorize the Windows host IP via `share peer allow` before running tests.

---

## 2. Preparing the OrbitOne OS Server

### 2.1 Declarative Configuration (`/etc/services.conf`)

Edit `/etc/services.conf` to enable the internal DNS resolver, the **Samba PDC** role, and `httpd`:

```ini
[dns]
nameserver = 1.1.1.1
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53

[samba]
enabled = true
workgroup = CORP
netbios_name = DC01
server_string = OrbitOne Enterprise PDC
domain_role = pdc
realm = CORP.ORBITONE.LOCAL

[samba.share.public]
path = /srv/public
read_only = false
guest_ok = true
comment = Windows 10/11 test share

[httpd]
enabled = true
port = 8080
tls_enabled = true
tls_port = 8443
```

### 2.2 Activation, Provisioning & Zero-Trust Approval

Run the following commands in the OrbitOne shell (`root` session):

```sh
# 1. Switch to Server profile and create directories
profile server
mkdir -p /srv/public /var/www

# 2. Validate and hot-apply configuration
config check
config apply
config status

# 3. Provision a domain user and the Windows computer account
share pdc adduser alice 'PassAlice!2026'
share pdc addpc WIN11-PC01$ 'Secret!2026'
share pdc status

# 4. Generate the Zero-Trust admin token for httpd (/api/* and /_orbit/dashboard)
httpd token generate
httpd

# 5. Approve the Windows client in Zero-Trust LAN (replace <WINDOWS_IP>)
share peer allow <WINDOWS_IP> rw
share peer list
```

---

## 3. Preparing the Windows 10 / 11 Workstation

Open **PowerShell as Administrator** on the Windows host (connected to the same physical LAN, QEMU/KVM bridge, or Host-Only network):

### 3.1 DNS Resolution & Naming
Point the Windows NIC DNS to OrbitOne's IP address:

```powershell
# Replace "Ethernet" with your adapter name (Get-NetAdapter)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "<ORBITONE_IP>"
```

*(Optional fallback if testing without local DNS)*: add to `C:\Windows\System32\drivers\etc\hosts`:
```text
<ORBITONE_IP>   DC01 DC01.corp.orbitone.local corp.orbitone.local
```

### 3.2 Time Synchronization (Mandatory for Kerberos)
Kerberos rejects tickets if clock skew exceeds **5 minutes**:

```powershell
w32tm /config /manualpeerlist:<ORBITONE_IP> /syncfromflags:manual /update
w32tm /resync
```

---

## 4. Step-by-Step Test Suite (PowerShell)

### Test 1 — Verify PDC & HTTP Ports
```powershell
445, 389, 88, 135, 8080 | ForEach-Object {
    Test-NetConnection -ComputerName "<ORBITONE_IP>" -Port $_
}
```
Expected result: `TcpTestSucceeded : True` for every port.

### Test 2 — Mount and Write to SMB2 Share
```powershell
net use Z: \\<ORBITONE_IP>\public
"OrbitOne SMB2 Test" | Out-File -FilePath Z:\hello_orbitone.txt -Encoding utf8
Get-Content Z:\hello_orbitone.txt
```
*(Or via Windows File Explorer: `\\<ORBITONE_IP>\public`.)*

### Test 3 — Zero-Trust `httpd` Web Server
1. **Public site (`/`)**: open `http://<ORBITONE_IP>:8080/` in Edge/Chrome.
   - If `/var/www/index.html` exists, your site is served.
   - Otherwise, OrbitOne returns a neutral `404 Not Found` (zero OS fingerprinting).
2. **Protected admin routes (`/api/status` and `/_orbit/dashboard`)**:
   ```powershell
   # Without token -> must return 401 Unauthorized
   Invoke-WebRequest -Uri "http://<ORBITONE_IP>:8080/api/status"

   # With the token from `httpd token show` -> 200 OK JSON
   Invoke-RestMethod -Uri "http://<ORBITONE_IP>:8080/api/status" `
     -Headers @{ Authorization = "Bearer <YOUR_TOKEN>" }
   ```

### Test 4 — Join the OrbitOne PDC Domain
```powershell
Add-Computer -DomainName "corp.orbitone.local" -Credential "CORP\administrator"
```
*(Or via GUI: **Settings → System → About → Domain or workgroup**.)*

---

## 5. Live Monitoring & Troubleshooting on OrbitOne

During Windows tests, monitor counters and live traffic on OrbitOne:

```sh
share pdc status      # Displays KDC (88), LDAPv3 (389), and DCE/RPC (135/IPC$) counters
share peer list       # Verifies Zero-Trust approval for the Windows host
ss                    # Lists active sockets
tcpdump -i eth0       # Captures ARP, DNS, SMB2, Kerberos, LDAP, and RPC frames
```

### Quick Troubleshooting Matrix

| Windows Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `403 Forbidden` / SMB access denied | Windows IP not approved in Zero-Trust LAN | `share peer allow <WINDOWS_IP> rw` |
| `401 Unauthorized` on `/api/*` or `/_orbit/dashboard` | Missing or invalid admin token | Run `httpd token show` and pass `Authorization: Bearer ...` |
| `KRB_AP_ERR_SKEW` / Kerberos failure | Clock skew (> 5 min) | Run `w32tm /resync` on Windows and `ntp status` on OrbitOne |
| Domain not found during `Add-Computer` | Windows DNS not pointing to OrbitOne | Verify `Set-DnsClientServerAddress` and `named status` |
| Specific Windows build rejects an RPC/LDAP opcode | DCE/RPC opnum or AD attribute variance | Capture traffic (`tcpdump -i eth0` or Wireshark) to identify the exact opnum |

> [!TIP]
> **Cross-OS SMB2 Compatibility (Windows 10/11, macOS Finder, Linux `cifs-utils`):** OrbitOne natively handles `SMB1 -> SMB2` Negotiate upgrade (`0x02FF`), FIFO session eviction up to `64` sessions (`MAX_SESSIONS = 64`), and returns `SessionFlags = 0x0000` (authenticated session) whenever `SecurityBufferLength > 0` (`0x0001` Guest otherwise).
