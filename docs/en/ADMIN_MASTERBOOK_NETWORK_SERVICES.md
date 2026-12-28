> **Language:** [Français](../ADMIN_MASTERBOOK_SERVICES_RESEAUX.md) | **English**

# OrbitOne OS — Systems & Network Administrator MasterBook

In a lab network run `config check` and `service status --json`. A missing executable under `/sbin` causes startup failure. The supervisor can restart a terminated service three times. Only `/bin/init` is eligible for automatic privileged launch. Check a real request from another machine separately.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

> **Target Audience**: Systems administrators, network engineers, infrastructure architects, and DevSecOps teams.
> **Objective**: Master end-to-end installation, deployment, declarative configuration, Zero-Trust hardening, and troubleshooting for all OrbitOne OS network services (`DNS`, `DHCP`, `Samba/SMB2` up to `Primary Domain Controller (PDC / AD DC)`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`).

---

## Table of Contents

1. [Server Architecture Foundations & Declarative Model](#1-server-architecture-foundations--declarative-model)
2. [Installation, Server Profile & Network Persistence](#2-installation-server-profile--network-persistence)
3. [DNS Service (`[dns]`) — Local Resolution & Recursive Cache](#3-dns-service-dns--local-resolution--recursive-cache)
4. [DHCP Service (`[dhcp]`) — IPv4 Client & Server](#4-dhcp-service-dhcp--ipv4-client--server)
5. [Samba & SMB2 (`[samba]`) — From Secure Shares to Primary Domain Controller (PDC)](#5-samba--smb2-samba--from-secure-shares-to-primary-domain-controller-pdc)
6. [HTTP / HTTPS Service (`[httpd]`) — Web Server & TLS](#6-http--https-service-httpd--web-server--tls)
7. [SSH Service (`[sshd]`) — Secure Remote Administration](#7-ssh-service-sshd--secure-remote-administration)
8. [NTP Service (`[ntpd]`) — Critical Time Synchronization](#8-ntp-service-ntpd--critical-time-synchronization)
9. [NFSv3 Service (`[nfsd]`) — High-Performance POSIX Exports](#9-nfsv3-service-nfsd--high-performance-posix-exports)
10. [Zero-Trust LAN Security (`share peer`), OrbitGuard & Diagnostics](#10-zero-trust-lan-security-share-peer-orbitguard--diagnostics)
11. [Complete Lab Infrastructure Template (`/etc/services.conf`)](#11-complete-lab-infrastructure-template-etcservicesconf)

---

## 1. Server Architecture Foundations & Declarative Model

Unlike traditional UNIX/Linux systems where each daemon enforces its own format and file path (`/etc/named.conf`, `/etc/dhcp/dhcpd.conf`, `/etc/samba/smb.conf`, `/etc/ssh/sshd_config`, `/etc/exports`, `/etc/ntp.conf`), OrbitOne OS centralizes all **7 major network services** into a single atomic file:

- **Master file**: `/etc/services.conf`
- **Supervision**: `InitSupervisor` (`PID 1`) + Ring 3 isolation
- **Per-service fault isolation**: if one service contains a syntax or logic error (for example, an inverted DHCP range `pool_start > pool_end`), **only that service is isolated**. The other 6 services start or reload normally.

### Administration Lifecycle (`config`)

```text
  Edit /etc/services.conf
               │
               ▼
         config check        ──► Syntax & semantic validation without prod impact
               │
               ▼
         config apply        ──► Atomic hot-reload + X/7 healthy report
               │
               ▼
         config status       ──► Real-time status of all 7 services (--json supported)
               │
               ▼
         config test         ──► In-memory kernel integration self-test suite
```

Essential commands:

```sh
config cat            # Display current /etc/services.conf contents
config check          # Validate configuration before applying
config apply          # Hot-reload without rebooting
config status         # Summary view (alias: services status)
config test           # Run built-in kernel validation self-tests
config reset          # Restore healthy default configuration
```

---

## 2. Installation, Server Profile & Network Persistence

### 2.1 Switching to Server Profile

OrbitOne OS runs a **single unified kernel** shared between desktop (`Glass`) and server (`Server`) modes. On dedicated servers (rack, VM, or network gateway), enable the `Server` profile to save framebuffer memory and dedicate CPU resources to network services:

```sh
profile server        # Switch to Server profile (persisted in /etc/profile.conf)
profile status        # Verify active profile
```

### 2.2 Disk / USB Persistence & Zero-Trust Network Auto-Persistence

When OrbitOne OS is installed on disk (`NVMe`/`AHCI`) or persistent USB:
1. **Initial password change**: secures administrator access and enables direct login on subsequent reboots.
2. **Plugging an Ethernet cable or connecting to Wi-Fi**:
   - IPv4/interface settings are automatically persisted in `/etc/network.conf` and `/etc/wifi.conf`.
   - LAN peer approvals (`share peer`) are persisted in `/etc/peers.conf`.
   - **Zero-Trust** remains enforced by default: no network share is exposed for write access without explicit administrator approval.

---

## 3. DNS Service (`[dns]`) — Local Resolution & Recursive Cache

OrbitOne DNS manages both client-side resolution (to upstream resolvers) and, when `server_enabled = true`, a local DNS server/proxy on UDP `53`.

### 3.1 Exact `[dns]` Directives

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `nameserver` | IPv4 (`1.1.1.1`) | Primary upstream DNS server |
| `fallback` | IPv4 (optional, e.g. `8.8.8.8`) | Secondary fallback DNS server |
| `local_zone` | String (`orbitone.local`) | Local DNS domain (alias accepted: `domain`) |
| `cache_ttl` | u32 integer (`300`) | DNS cache TTL in seconds |
| `server_enabled` | Boolean (`false` / `true`) | Enable local DNS daemon (`named`) |
| `server_port` | u16 port (`53`) | Local DNS server listening port |
| `auto_ptr` | Boolean (`true`) | Automatically generates reverse `PTR` records (`*.in-addr.arpa`) for every `A` `record` |
| `record` | `<name> <ipv4> [ttl]` (repeatable) | Adds a forward `A` host record (alias: `host`); short names are auto-qualified with `local_zone` |
| `ptr` | `<ip\|in-addr.arpa> <name> [ttl]` (repeatable) | Explicit reverse-zone `PTR` override (accepts direct IPv4 without manual octet reversal) |

### 3.2 Internal DNS Server Example (Forward & Reverse Zones)

```ini
[dns]
nameserver = 10.0.0.2
fallback = 1.1.1.1
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53
auto_ptr = true
record = nas 192.168.10.20 600
record = app.corp.orbitone.local 192.168.10.30 1200
ptr = 192.168.10.30 custom-app.corp.orbitone.local 900
```

### 3.3 DNS Verification, Live Management & Diagnostics

```sh
config check
config apply
nslookup corp.orbitone.local
named status          # DNS daemon statistics
named zone            # List forward (A) and reverse (PTR) zone records
named add srv1 192.168.10.40 3600   # Add A + auto PTR
named ptr 192.168.10.50 gw2         # Add explicit PTR
named test            # RFC 1035 self-test (forward A + reverse PTR)
```

---

## 4. DHCP Service (`[dhcp]`) — IPv4 Client & Server

The `[dhcp]` module operates either as a **client** (automatic lease acquisition on `eth0`), as a **server** (IPv4 address allocation for LAN hosts), or disabled (`off`).

### 4.1 Exact `[dhcp]` Directives

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `mode` | `client` \| `server` \| `off` | DHCP service operating mode |
| `interface` | String (`eth0`) | Network interface bound to the service |
| `server_ip` | IPv4 | DHCP server IP address (in `server` mode) |
| `netmask` | IPv4 (`255.255.255.0`) | Subnet mask distributed to clients |
| `gateway` | IPv4 | Default gateway distributed to clients |
| `dns_server` | IPv4 | DNS server distributed to clients |
| `pool_start` | IPv4 | First address in the allocation pool |
| `pool_end` | IPv4 | Last address in the allocation pool |
| `lease_time` | Integer (`86400`) | Lease duration in seconds (24h default) |

> [!WARNING]
> `config check` automatically rejects inconsistent configurations such as `pool_start > pool_end` while isolating only `[dhcp]`.

### 4.2 Enterprise DHCP Server Example

```ini
[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.100
pool_end = 192.168.10.200
lease_time = 86400
```

### 4.3 DHCP Inspection

```sh
dhcp status           # Active DHCP client/service status
dhcpd leases          # Table of active distributed IPv4 leases
```

---

## 5. Samba & SMB2 (`[samba]`) — From Secure Shares to Primary Domain Controller (PDC)

This section covers two complementary levels:
1. The built-in SMB2 service requires interoperability testing on an isolated network.
2. **Samba Primary Domain Controller (PDC / Active Directory DC) MasterClass** for administrators managing a full enterprise domain.

> [!IMPORTANT]
> **Native OrbitOne OS PDC Network Daemons**: When `[samba]` is configured with `domain_role = pdc` and `realm = <REALM>`, OrbitOne OS natively activates the following daemons under **Zero-Trust LAN (`PEER_AUTH`)** control:
> - **MS-SMB2 (TCP `445`)**: file server compatible with Windows 10/11, macOS Finder (`SMB1 -> SMB2` `0x02FF`, dynamic `SessionFlags`, FIFO `64`-session eviction), and Linux (`mount.cifs` / `smbclient`) + directory provisioning (`Administrator` RID `500`, user/computer RIDs `1000+`).
> - **SSH-2 (TCP `22`) & FTP (TCP `21` blocked)**: `PeerAuth` gates incoming SSH (`TCP RST+ACK` + console alert until approved) and permanently blocks cleartext FTP (`530 FTP cleartext disabled`).
> - **Kerberos v5 KDC (UDP/TCP `88`)**: `AS-REQ`/`AS-REP` (`krbtgt` TGT), `TGS-REQ`/`TGS-REP` (ChaCha20-Poly1305 sealed service tickets), and `KRB-ERROR`.
> - **LDAPv3 (TCP `389`)**: `BindRequest`, Active Directory `RootDSE` (`defaultNamingContext`, `supportedLDAPVersion=3`, `supportedSASLMechanisms=GSS-SPNEGO, GSSAPI`), and directory search.
> - **DCE/RPC 5.0 (TCP `135` / `IPC$`)**: `EPM`, `SAMR` (`SamrCreateUser2InDomain`), `NETLOGON` (`NetrGetDCName`, `NetrServerAuthenticate3`, `NetrLogonSamLogonEx`), and `LSARPC`.
>
> **PDC CLI Management:**
> ```sh
> share pdc status                          # Domain status & KDC / LDAP / DCE-RPC counters
> share pdc adduser alice 'PassAlice!2026'  # Provision a domain user account
> share pdc addpc WIN11-PC01$ 'Secret!2026' # Provision a computer account
> ```
> See also the **[Windows 10/11 Client Testing & PDC Domain Join Guide](WINDOWS_CLIENT_TESTING_GUIDE.md)** for end-to-end PowerShell, SMB2, `httpd`, and domain-join validation steps.

---

### 5.1 Native Samba / SMB2 Configuration on OrbitOne OS

#### `[samba]` Directives (alias `[smb]`)

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `enabled` | Boolean (`true`/`false`) | Enable or disable SMB2 server (TCP `445`) |
| `workgroup` | String (`WORKGROUP`) | Workgroup or NetBIOS domain name |
| `netbios_name` | String (`ORBITONE`) | NetBIOS host name on the network |
| `server_string` | String | Description broadcast to Windows/macOS/Linux clients |
| `domain_role` | `workgroup` \| `member` \| `pdc` | Samba domain role (alias: `role`, also accepts `dc`/`ad_dc`) |
| `realm` | String (e.g. `CORP.ORBITONE.LOCAL`) | Kerberos/DNS realm (required when `domain_role = pdc`) |

#### Share Directives `[samba.share.<name>]` (alias `[share.<name>]`)

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `path` | VFS Path | Exported directory (e.g. `/srv/samba/public`) |
| `read_only` | Boolean (`false`) | `true` = read-only, `false` = read/write (alias `readonly`) |
| `guest_ok` | Boolean (`true`) | Allow guest access (alias `public`) |
| `comment` | String | Share description label |

#### Complete OrbitOne OS Example

```ini
[samba]
enabled = true
workgroup = CORP
netbios_name = ORBIT-FS01
server_string = OrbitOne Enterprise File Server

[samba.share.public]
path = /srv/public
read_only = true
guest_ok = true
comment = Public company documents

[samba.share.projects]
path = /srv/projects
read_only = false
guest_ok = false
comment = Collaborative engineering workspace
```

Validation and inspection:

```sh
mkdir -p /srv/public /srv/projects
config check
config apply
share list
```

---

### 5.2 MasterClass: Configuring Samba as a Primary Domain Controller (PDC / AD DC)

A **Primary Domain Controller (PDC)** centralizes user authentication, machine accounts, security policies, and shares across an entire domain (e.g. `CORP.LOCAL`).

#### A. Evolution: NT4 PDC vs Active Directory DC (Samba 4+)

| Criterion | Samba NT4 PDC (legacy) | Samba 4+ Active Directory DC (recommended) |
| :--- | :--- | :--- |
| **Authentication protocol** | NTLM / Netlogon RPC | **Kerberos v5** + NTLMv2 |
| **Directory** | Local `tdbsam` / OpenLDAP | **Integrated LDAPv3** (LDB) AD-compatible |
| **DNS** | WINS / NetBIOS | **Dynamic DNS with SRV records** |
| **Group Policies** | `NTConfig.pol` | **GPOs (Group Policy Objects) in `SYSVOL`** |
| **Windows 10/11 support** | Deprecated (requires registry hacks) | **Verify per client** |

#### B. The 5 FSMO Roles of a Domain Controller

When deploying the first PDC (AD DC), it holds all **5 FSMO** (*Flexible Single Master Operations*) roles by default:
1. **Schema Master**: governs directory object classes and attributes.
2. **Domain Naming Master**: controls adding or removing domains in the forest.
3. **RID Master**: allocates unique `RID` pools to DCs so accounts and groups are created without collisions.
4. **PDC Emulator**: authoritative reference for password changes, account lockouts, and domain-wide `NTP` time sync.
5. **Infrastructure Master**: updates cross-domain object references.

#### C. Mandatory Network Prerequisites Before PDC Promotion

1. **Static IP mandatory** on the PDC (never use a dynamic DHCP lease on a domain controller).
2. **Strict NTP time synchronization**: Kerberos rejects tickets if clock skew exceeds **5 minutes (300 s)** between client and PDC.
3. **Authoritative DNS for the domain zone**: clients must resolve the domain via the PDC (or a DNS server forwarding the AD zone to the PDC).

Critical DNS SRV records for `corp.orbitone.local`:

```text
_ldap._tcp.corp.orbitone.local.        SRV  0 100 389  dc01.corp.orbitone.local.
_kerberos._tcp.corp.orbitone.local.    SRV  0 100 88   dc01.corp.orbitone.local.
_kerberos._udp.corp.orbitone.local.    SRV  0 100 88   dc01.corp.orbitone.local.
_kpasswd._tcp.corp.orbitone.local.     SRV  0 100 464  dc01.corp.orbitone.local.
_gc._tcp.corp.orbitone.local.          SRV  0 100 3268 dc01.corp.orbitone.local.
```

#### D. Full Samba AD DC Deployment Procedure (Linux/Samba 4 Reference)

##### Step 1 — Clean existing Samba config and provision the domain

```sh
# Backup / clean initial config
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak

# Provision the Primary Domain Controller
samba-tool domain provision \
  --use-rfc2307 \
  --realm=CORP.ORBITONE.LOCAL \
  --domain=CORP \
  --server-role=dc \
  --dns-backend=SAMBA_INTERNAL \
  --adminpass='StrongAdminPass!2026'
```

##### Step 2 — Configure Kerberos (`/etc/krb5.conf`)

```ini
[libdefaults]
    default_realm = CORP.ORBITONE.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = true
```

##### Step 3 — Hardened `/etc/samba/smb.conf` for a PDC / AD DC

```ini
[global]
    netbios name = DC01
    realm = CORP.ORBITONE.LOCAL
    server role = active directory domain controller
    workgroup = CORP
    dns forwarder = 1.1.1.1

    # Modern security hardening
    server min protocol = SMB2_10
    client min protocol = SMB2_10
    smb encrypt = desired
    ntlm auth = disabled
    ldap server require strong auth = yes

[netlogon]
    path = /var/lib/samba/sysvol/corp.orbitone.local/scripts
    read only = No

[sysvol]
    path = /var/lib/samba/sysvol
    read only = No
```

##### Step 4 — Start and Validate the PDC

```sh
systemctl unmask samba-ad-dc
systemctl enable --now samba-ad-dc

# Verify Kerberos, LDAP, DNS and SMB
kinit administrator@CORP.ORBITONE.LOCAL
klist
smbclient -L localhost -N
host -t SRV _ldap._tcp.corp.orbitone.local
host -t SRV _kerberos._tcp.corp.orbitone.local
samba-tool fsmo show
```

##### Step 5 — Create Users, Groups & Join Member Hosts

```sh
# Create a domain group and user
samba-tool group add Engineers
samba-tool user create alice 'PassAlice!2026' --given-name=Alice --surname=Martin
samba-tool group addmembers Engineers alice

# Configure an OrbitOne OS file server as a member of the workgroup/domain
# In OrbitOne OS /etc/services.conf:
#   [samba]
#   enabled = true
#   workgroup = CORP
#   netbios_name = ORBIT-FS01
```

---

## 6. HTTP / HTTPS Service (`[httpd]`) — Web Server & TLS

The `[httpd]` service provides a built-in web server capable of listening on plain HTTP (default `8080`) and HTTPS/TLS (default `8443`).

### 6.1 Exact `[httpd]` Directives (alias `[http]`)

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `enabled` | Boolean (`true`/`false`) | Enable or disable web server |
| `port` | u16 port (`8080`) | HTTP port |
| `tls_enabled` | Boolean (`true`/`false`) | Enable HTTPS/TLS listener |
| `tls_port` | u16 port (`8443`) | HTTPS/TLS port |

### 6.2 Configuration Example

```ini
[httpd]
enabled = true
port = 80
tls_enabled = true
tls_port = 443
```

> [!TIP]
> **Zero-Trust Web Hosting (`/var/www`):** `httpd` is disabled by default (`enabled = false`). When enabled, `/` and `/index.html` serve `/var/www/index.html` exclusively (or return a neutral `404` if no site is deployed). The internal system dashboard (`/_orbit/dashboard`) and `/api/*` routes are **protected by default (`401 Unauthorized`)** and require an admin token (`Authorization: Bearer <token>` or `X-Orbit-Token: <token>`). Standard MIME types (`.html`, `.css`, `.js`, `.json`, `.svg`, `.png`, `.ico`, `.woff2`) and defensive headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: no-referrer`) are applied automatically.

### 6.3 Deploying Your HTML Website and Managing the Admin Token

```sh
mkdir -p /var/www
# Place your /var/www/index.html (and .css/.js/.png assets under /var/www/)
config check
config apply
httpd token generate   # Generate and persist /etc/httpd.token (0600)
httpd
```

Zero-Trust admin token management (`root` required):
```sh
httpd token show               # Show active token
httpd token generate           # Generate a 128-bit random token
httpd token set <secret12+>    # Set a custom token (>= 12 characters)
httpd token clear              # Revoke token and remove /etc/httpd.token
```

---

## 7. SSH Service (`[sshd]`) — Secure Remote Administration

The `[sshd]` service exposes encrypted remote shell access on TCP port `22` (or a custom port).

### 7.1 Exact `[sshd]` Directives (alias `[ssh]`)

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `enabled` | Boolean (`true`/`false`) | Enable or disable SSH daemon |
| `port` | u16 port (`22`) | SSH TCP listening port |

### 7.2 Example & Administrator Hardening

```ini
[sshd]
enabled = true
port = 2222
```

Best practices:
- Changing the default port (`2222` instead of `22`) on exposed servers drastically reduces automated scanner noise.
- Always run `config check` before `config apply` so remote access is never lost during reconfiguration.

---

## 8. NTP Service (`[ntpd]`) — Critical Time Synchronization

An accurate system clock is essential for TLS certificate validation, audit log consistency, and Kerberos authentication in a PDC domain.

### 8.1 Exact `[ntpd]` Directives (alias `[ntp]`)

| INI Key | Type / Default | Description |
| :--- | :--- | :--- |
| `enabled` | Boolean (`true`/`false`) | Enable or disable NTP client/service |
| `upstream` | IPv4 | Upstream NTP server (alias accepted: `server`) |
| `poll_interval` | u8 integer (`6`) | Polling interval exponent (`2^n` seconds, e.g. `6` = 64s) |

### 8.2 Example & Verification

```ini
[ntpd]
enabled = true
upstream = 192.168.10.1
poll_interval = 6
```

```sh
ntp status            # Verify NTP synchronization status
```

---

## 9. NFSv3 Service (`[nfsd]`) — High-Performance POSIX Exports

The `[nfsd]` service exports VFS directory trees to UNIX/Linux/OrbitOne systems over port `2049`.

### 9.1 Exact `[nfsd]` (alias `[nfs]`) and `[nfsd.export.<name>]` Directives

| Section | INI Key | Type / Default | Description |
| :--- | :--- | :--- | :--- |
| `[nfsd]` | `enabled` | Boolean (`false`/`true`) | Enable or disable NFS daemon |
| `[nfsd]` | `port` | u16 port (`2049`) | NFS listening port |
| `[nfsd.export.<name>]` | `path` | VFS Path | Exported directory (section alias: `[nfs.export.<name>]`) |
| `[nfsd.export.<name>]` | `read_only` | Boolean (`false`) | `true` = read-only, `false` = read/write (alias `readonly`) |

### 9.2 NFS Configuration Example

```ini
[nfsd]
enabled = true
port = 2049

[nfsd.export.backups]
path = /srv/backups
read_only = false

[nfsd.export.isos]
path = /srv/isos
read_only = true
```

---

## 10. Zero-Trust LAN Security (`share peer`), OrbitGuard & Diagnostics

### 10.1 Zero-Trust LAN Access Control for Network Shares

On OrbitOne OS, enabling `[samba]` or `[nfsd]` never blindly exposes data for write access: every LAN client host is governed by the **Zero-Trust LAN (`PEER_AUTH`)** policy.

```sh
share peer list                       # List pending peers and active rules
share peer allow 192.168.10.50 ro     # Allow read-only access
share peer allow 192.168.10.51 rw 3600 # Allow read/write access for 1 hour
share peer allow 192.168.10.10 full   # Full access (admin)
share peer deny 192.168.10.99         # Explicitly block a host
share peer revoke 192.168.10.51       # Immediately revoke an authorization
```

For full persistence and approval workflow details, see [LAN_ZERO_TRUST_PEER_AUTH.md](LAN_ZERO_TRUST_PEER_AUTH.md).

### 10.2 Hardware & Device Protection (`OrbitGuard`)

```sh
devices               # List detected devices and their trust status
```

### 10.3 Administrator Troubleshooting Toolkit

| Need | OrbitOne Command | Purpose |
| :--- | :--- | :--- |
| Status of all 7 services | `config status` | Check which services are healthy (`X/7`) or isolated |
| Pre-flight validation | `config check` | Pinpoint exact line and key of any INI error |
| Open sockets | `ss` or `netstat` | Verify listeners on ports `22`, `53`, `67`, `80`, `443`, `445`, `2049` |
| Connectivity & routing | `ping <ip>` / `route` | Verify gateway and peer reachability |
| Packet capture | `tcpdump -i eth0` | Inspect ARP, DHCP, DNS, or SMB2 frames |
| Kernel health | `health` / `dmesg` | Inspect hardware alerts, memory, and `InitSupervisor` |

---

## 11. Complete Lab Infrastructure Template (`/etc/services.conf`)

Below is a experimental `/etc/services.conf` for an all-in-one OrbitOne OS infrastructure server (internal DNS/DHCP gateway + SMB2 & NFS file server + HTTPS web + SSH + NTP):

```ini
# ====================================================================
# OrbitOne OS - Lab Infrastructure Configuration
# ====================================================================

[dns]
nameserver = 1.1.1.1
fallback = 9.9.9.9
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53

[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.100
pool_end = 192.168.10.220
lease_time = 86400

[samba]
enabled = true
workgroup = CORP
netbios_name = ORBIT-SRV01
server_string = OrbitOne Enterprise Server

[samba.share.public]
path = /srv/public
read_only = true
guest_ok = true
comment = Public read-only resources

[samba.share.team]
path = /srv/team
read_only = false
guest_ok = false
comment = Zero-Trust collaborative workspace

[httpd]
enabled = true
port = 8080
tls_enabled = true
tls_port = 8443

[sshd]
enabled = true
port = 22

[ntpd]
enabled = true
upstream = 216.239.35.0
poll_interval = 6

[nfsd]
enabled = true
port = 2049

[nfsd.export.backups]
path = /srv/backups
read_only = false
```

Deploy in 3 commands:

```sh
config check
config apply
config status
```

---

## 12. Non-Destructive System Maintenance (`install update` & `install upgrade`)

To maintain a production OrbitOne server without ever reformatting or overwriting `/etc/services.conf`, `/home`, `/var`, or the `Data` partition:

- **Corrective system patches (`install update`)**:
  ```sh
  install update 0                  # Dry-run simulation by default
  install update 0 --confirm        # Updates ESP (BOOTX64.EFI, KERNEL.ELF + .BAK) and /etc/os-release
  ```
  *Never touches `/etc/services.conf`, user accounts, or data.*

- **Major kernel + service upgrades (`install upgrade`)**:
  ```sh
  install upgrade 0                 # Dry-run A/B + preview of additive services.conf merge
  install upgrade 0 --confirm       # Deploys to passive slot (A↔B), backs up services.conf.bak, additive merge + updates ORBITONE.CFG/LIMINE.CFG
  ```
  *Preserves 100% of your existing `/etc/services.conf` values (only injects new default keys after validation) and keeps the previous slot intact for `install slot rollback`.*

---

## 13. Zero-Trust & Network Hardening (December 2026 Audit)

Network daemons and the protocol stack enforce strict Zero-Trust controls by default:

- **SSH (`sshd`, port 22)**: strict state machine (`KeysEstablished` → `Authenticated` → `ChannelOpen`), password verification via `AUTH_MANAGER::authenticate()` with **`faillock`** enforcement, TCP sequence tracking (`client_next_seq` / `server_seq`), random ISN, and `line_buf` capped at 4096 bytes.
- **SMB2 (`smb2`, port 445)**: stateful `Smb2Session` tracking, non-NTLMSSP blobs rejected with `STATUS_LOGON_FAILURE`, valid `NtChallengeResponse` (≥ 24 bytes) required for non-guest accounts, and `guest` sessions restricted to `IPC$` or explicit `guest_ok` shares in read-only mode.
- **HTTP / WebDAV (`httpd`, ports 80/8080/443)**: admin token (`X-Orbit-Token` or `Authorization: Bearer`) **required** for `POST`, `PUT`, `MKCOL`, `DELETE`, and `PROPFIND` in addition to `/_orbit/dashboard` and `/api/*`, with HTML/JSON escaping on admin views.
- **NFSv3 (`nfsd`, port 2049)**: `/etc` is **no longer** exported by default (only `/tmp/share` read-only is exposed), preventing remote reads of `/etc/httpd.token` or `/etc/orbit_peers.conf`.
- **`peer_auth` & `sudoers`**: martian source IPs (`127.0.0.0/8`, `0.0.0.0`) dropped on physical NICs, `ReadOnly` scope enforced on `OrbitOne` peers as well, and `/etc/sudoers` strictly evaluated for non-root roles.
- **Protocol stability**: zero-panic guards for empty DHCP option 53 (`dhcpd`) and DNS responses exceeding 512 bytes (`TC=1` truncation in `dns_server`).
