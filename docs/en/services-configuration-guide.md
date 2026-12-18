> **Language:** [Français](../services-configuration-guide.md) | **English**

# OrbitOne Network Services Administration & Configuration Premium Guide
## DNS, DHCP & Samba (SMB2/3): Declarative Architecture, Validation & Operations

---

> **Level:** System Administrator & Kernel Network Engineer  
> **Status:** Official Reference Documentation — OrbitOne OS v1.0.0 LTS  
> **Components:** `/etc/services.conf` · `config` command (`services`, `netconf`) · VFS Kernel Engine  
> **New (7 services + Samba PDC):** See the **[Systems & Network Administrator MasterBook](../ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)** for the full up-to-date reference (`DNS`, `DHCP`, `Samba / PDC`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`, Zero-Trust LAN & `OrbitGuard`).

---

## Table of Contents

1. [Philosophy & Architectural Superiority over Linux and macOS](#1-philosophy--architectural-superiority-over-linux-and-macos)
2. [Kernel Architecture, Fault Isolation & Declarative State Machine](#2-kernel-architecture-fault-isolation--declarative-state-machine)
3. [Exhaustive Specification of `/etc/services.conf`](#3-exhaustive-specification-of-etcservicesconf)
   - [3.1 `[dns]` Section: Resolver, TTL Cache & RFC 1035 Server](#31-dns-section-resolver-ttl-cache--rfc-1035-server)
   - [3.2 `[dhcp]` Section: DORA Client & RFC 2131/2132 Allocation Server](#32-dhcp-section-dora-client--rfc-21312132-allocation-server)
   - [3.3 `[samba]` Section: SMB2/3 File Server & Dynamic Shares](#33-samba-section-smb23-file-server--dynamic-shares)
4. [Operational Manual for the `config` Shell Command](#4-operational-manual-for-the-config-shell-command)
5. [Ready-to-Use Recipes & Deployment Profiles](#5-ready-to-use-recipes--deployment-profiles)
   - [Profile A: Complete Infrastructure Gateway (SMB / Datacenter)](#profile-a-complete-infrastructure-gateway-smb--datacenter)
   - [Profile B: Thin Client Node / Workstation](#profile-b-thin-client-node--workstation)
   - [Profile C: High-Integrity NAS / File Server (RO/RW Shares)](#profile-c-high-integrity-nas--file-server-rorw-shares)
   - [Profile D: Private DNS Resolver & Enterprise DNS Cache](#profile-d-private-dns-resolver--enterprise-dns-cache)
6. [Troubleshooting Matrix, Diagnostics & Associated Telemetry](#6-troubleshooting-matrix-diagnostics--associated-telemetry)
7. [Comparison Table: OrbitOne vs Linux vs macOS](#7-comparison-table-orbitone-vs-linux-vs-macos)

---

## 1. Philosophy & Architectural Superiority over Linux and macOS

On traditional operating systems, managing network infrastructure services suffers from considerable historical technical debt:

- **The Linux deadlock:** Chaotic scattering of configuration files (`/etc/resolv.conf`, `/etc/systemd/resolved.conf`, `/etc/named.conf`, `/etc/bind/named.conf.local`, `/etc/dhcp/dhcpd.conf`, `/etc/samba/smb.conf`). A simple typo in `smb.conf` or `dhcpd.conf` is either ignored at boot or causes the service to crash abruptly in production.
- **The macOS opacity:** Scattered across `launchd`, `/usr/libexec` scripts, binary plist files, the `scutil` / `SystemConfiguration` database, and proprietary daemons (`bootpd`) without unified command-line validation.

### The 5 Founding Pillars of OrbitOne

```
┌────────────────────────────────────────────────────────────────────────────┐
│                          ORBITONE SERVICES ENGINE                          │
├────────────────────────────────────────────────────────────────────────────┤
│ 1. Single Declarative Point   │ One single INI file: /etc/services.conf    │
│ 2. Strict Typed Validation    │ Preventive diagnostics (X/7 healthy services)│
│ 3. Per-Service Fault Isolation│ 1 faulty service NEVER blocks the other 6  │
│ 4. Atomic Reload              │ Zero-downtime hot-reload (config apply)    │
│ 5. Built-in Self-Test         │ End-to-end in-memory validation (test)     │
└────────────────────────────────────────────────────────────────────────────┘
```

1. **Single Source of Truth (`/etc/services.conf`):** A clean INI-format declarative configuration brings together all 7 network services (`[dns]`, `[dhcp]`, `[samba]`, `[httpd]`, `[sshd]`, `[ntpd]`, `[nfsd]`) with zero fragmentation.
2. **Preventive Strict Typed Validation (`config check`):** The `#![no_std]` parser verifies the validity of every IPv4 octet (0–255), netmask/gateway consistency, pool range validity, ports, and VFS paths, and reports the health score (`X/7 valid services`).
3. **Per-Service Fault Isolation:** Both at kernel boot (`src/init.rs`) and during `config apply`, **an error on a misconfigured service never prevents the other properly configured services from starting or updating**. Only the faulty service is isolated and kept on its last known healthy configuration, while its errors are reported in `config status`.
4. **Atomic Hot Reload (`config apply`):** Safe concurrent mutation protected by a kernel `SpinLock`. UDP sockets and SMB sessions continue responding without rebooting the machine.
5. **Embedded Autonomous Self-Test (`config test`):** An in-memory simulation suite testing RFC 1035 decompression, DHCP DORA exchange, and SMB2 tree negotiation without generating stray packets on the physical network.

---

## 2. Kernel Architecture, Fault Isolation & Declarative State Machine

The following diagram details the lifecycle of a network configuration and the **Per-Service Fault Isolation** mechanism in OrbitOne:

```mermaid
flowchart TD
    A["File Edit\n(/etc/services.conf)"] --> B["Per-Domain Tolerant Parsing\n(ServicesConfig::parse_tolerant)"]
    B -->|7/7 Healthy Services| C["Full Application\n(7/7 Services Started / Updated)"]
    B -->|1 Faulty Service + 6 Healthy| ISO["Per-Service Fault Isolation\n(apply_isolated_from_str)"]
    ISO --> OK6["✔ The 6 Healthy Services\napply and start normally"]
    ISO --> KEEP1["🛡 The Faulty Service is Isolated\n(Kept on last healthy config + Alert in config status)"]
    C & OK6 --> TEST["End-to-End Self-Test\n(config test)"]
```

At kernel boot (`src/init.rs`), `/etc/services.conf` is loaded via `load_and_apply_isolated_from_vfs()`. Even if an administrator introduced an error in `[dhcp]` or `[ntpd]` before rebooting, all other properly configured services (`[dns]`, `[samba]`, `[sshd]`, `[httpd]`, `[nfsd]`) start with their custom settings with zero collateral impact.

---

## 3. Exhaustive Specification of `/etc/services.conf`

The `/etc/services.conf` file is structured into three clearly identified sections: `[dns]`, `[dhcp]`, and `[samba]`.

### 3.1 `[dns]` Section: Resolver, TTL Cache & RFC 1035 Server

This section governs the IP stack's client resolver and the built-in recursive/authoritative DNS server.

| Key | Type | Example | Description & Rules |
| :--- | :--- | :--- | :--- |
| `nameserver` | IPv4 | `1.1.1.1` | IP address of the primary upstream DNS server. |
| `fallback` | IPv4 | `8.8.8.8` | IP address of the fallback upstream resolver (`secondary` accepted, or `none`). |
| `local_zone` | String | `orbitone.local` | Local zone domain (alias: `domain`) for short-name qualification. |
| `cache_ttl` | Integer (s) | `300` | Default time-to-live for DNS entries in the memory cache. |
| `server_enabled` | Boolean | `true` | Enables the local UDP port 53 DNS server daemon (`named`). |
| `server_port` | Integer | `53` | Server UDP listening port (default 53). |
| `auto_ptr` | Boolean | `true` | Automatically generates reverse `PTR` (`*.in-addr.arpa`) for every `A` `record`. |
| `record` | `<name> <ip> [ttl]` | `nas 192.168.1.50 600` | Local Type A record (repeatable, alias: `host`). |
| `ptr` | `<ip\|arpa> <name> [ttl]` | `192.168.1.50 nas` | Explicit `PTR` record (no manual octet reversal required). |

#### DNS Example (Unified Forward & Reverse Zones):
```ini
[dns]
nameserver = 1.1.1.1
fallback = 9.9.9.9
local_zone = orbitone.lan
server_enabled = true
server_port = 53
cache_ttl = 600
auto_ptr = true
record = gateway 192.168.1.1 86400
record = nas 192.168.1.50 600
record = cluster.orbitone.lan 192.168.1.100 600
ptr = 192.168.1.100 vip-cluster.orbitone.lan 600
```

---

### 3.2 `[dhcp]` Section: DORA Client & RFC 2131/2132 Allocation Server

This section configures either the DHCP client to automatically acquire IP parameters on the network, or the DHCP server to distribute leases to client machines.

| Key | Type | Example | Description & Rules |
| :--- | :--- | :--- | :--- |
| `client_enabled` | Boolean | `false` | Enables the DHCP client on the interface (mutually exclusive with server). |
| `server_enabled` | Boolean | `true` | Enables the local DHCP server daemon (listens on UDP 67). |
| `interface` | String | `eth0` | Target network interface (`eth0`, `lo`, `wlan0`). |
| `server_ip` | IPv4 | `192.168.1.1` | Static IP address of the DHCP server on this subnet. |
| `netmask` | IPv4 | `255.255.255.0`| Subnet mask broadcast to clients (RFC 2132 Option 1). |
| `gateway` | IPv4 | `192.168.1.1` | Advertised default gateway (RFC 2132 Option 3). |
| `dns_server` | IPv4 | `192.168.1.1` | Advertised DNS server in leases (RFC 2132 Option 6). |
| `pool_start` | IPv4 | `192.168.1.100`| Start of the allocatable IPv4 address range. |
| `pool_end` | IPv4 | `192.168.1.200`| End of the allocatable IPv4 address range. |
| `lease_time_secs`| Integer (s) | `86400` | DHCP lease validity duration (RFC 2132 Option 51, 24h default). |

> [!IMPORTANT]
> OrbitOne automatically checks that `pool_start` is strictly less than or equal to `pool_end`, and that both belong to the same subnet as `server_ip` under the configured netmask.

---

### 3.3 `[samba]` Section: SMB2/3 File Server & Dynamic Shares

The native SMB2/3 daemon (`src/smb2.rs`) exposes any VFS mount point or directory to Windows, macOS, and Linux clients.

| Key | Type | Example | Description & Rules |
| :--- | :--- | :--- | :--- |
| `enabled` | Boolean | `true` | Enables the SMB2 file server (TCP port 445). |
| `server_name` | String | `ORBIT-STORE` | NetBIOS / SMB server name advertised on the network. |
| `workgroup` | String | `WORKGROUP` | SMB workgroup. |
| `max_connections`| Integer | `32` | Strict limit of simultaneous sessions (DoS protection). |
| `guest_ok` | Boolean | `true` | Allows anonymous connections (without a password). |
| `share.<name>` | VFS Format | `/tmp,rw` | Share definition: `<vfs_path>,[ro\|rw]`. |

#### Share Security Rules:
- `ro` (*Read-Only*): Modification operations (`SMB2_WRITE`, `SMB2_CREATE` with write access, deletion) are blocked at the protocol level with return code `STATUS_ACCESS_DENIED`.
- `rw` (*Read-Write*): Full access subject to VFS user permissions.
- Multiple shares can point to distinct nodes (`/tmp`, `/disk`, `/mnt`).

```ini
[samba]
enabled = true
server_name = ORBIT-STORAGE
workgroup = ORBITGROUP
max_connections = 16
guest_ok = true

share.public = /tmp,rw
share.firmware = /disk,ro
share.backups = /mnt,rw
```

---

## 4. Operational Manual for the `config` Shell Command

The `config` command (with its aliases `services` and `netconf`) is the single control center for the operator.

### 4.1 Global Syntax
```bash
config [status [-f|-e] [--json] | cat | check [file] | apply [file] | reset | test]
```

### 4.2 Subcommands in Detail

#### 1. `config status [-f|-e] [--json]`
Displays real-time telemetry of the three subsystems:
- **French mode (`-f`) / English mode (`-e`):**
  ```text
  === Configuration des Services OrbitOne ===
  [DNS]
    DNS Primaire    : 1.1.1.1
    DNS Secondaire  : 8.8.8.8
    Domaine         : local
    Serveur DNS Actif : OUI (port 53)
    Enregistrements : 3 definis
  [DHCP]
    Client DHCP     : NON
    Serveur DHCP    : OUI
    Interface       : eth0
    Plage IP        : 192.168.1.100 -> 192.168.1.200
    Passerelle      : 192.168.1.1
  [Samba / SMB]
    Samba Actif     : OUI
    Nom Serveur     : ORBITONE-SRV
    Groupe          : WORKGROUP
    Partages        : 2 configures
  ```
- **JSON mode (`--json`):** Returns the complete state in standard JSON format for telemetry or REST API integration.

#### 2. `config cat`
Displays the raw text content of the active `/etc/services.conf` file in the VFS.

#### 3. `config check [file]`
Performs exhaustive syntactic and semantic validation without applying changes:
```bash
config check /etc/services.conf
# Output on success:
# [services_conf] SUCCESS: validation passed without errors (file: /etc/services.conf).
```
On error:
```text
# [services_conf] ERROR at line 14 key 'pool_end': invalid IPv4 format '192.168.1.300'
```

#### 4. `config apply [file]` / `config reload` (with Per-Service Fault Isolation)
Validates each section independently and immediately applies all valid services to kernel structures:
- **If 7/7 services are valid**: All services are updated instantaneously.
- **If 1 service has an error (e.g., `[dhcp]`) and the other 6 are valid**: OrbitOne **applies and starts the 6 healthy services** (`dns`, `samba`, `httpd`, `sshd`, `ntpd`, `nfsd`) and **isolates only the faulty service** (`dhcp`), which retains its last healthy configuration with zero interruption.
  ```text
  ⚠ Application résiliente avec isolation par service (6/7 services appliqués, 1/7 isolé(s)) :
    ✔ Services démarrés/mis à jour : ["dns", "samba", "httpd", "sshd", "ntpd", "nfsd"]
    🛡 Services isolés (maintenus sur leur dernière config saine) : ["dhcp"]
      - [Section 'dhcp', clé 'pool_end'] La plage d'adresses DHCP est invalide...
  ```

#### 5. `config reset`
Restores the recommended factory configuration (Cloudflare/Google DNS, server disabled, DHCP client enabled, Samba disabled).

#### 6. `config test`
Triggers the in-memory unit and integration self-test:
- RFC 1035 compliance test on DNS.
- 4-phase DORA cycle test on DHCP.
- SMB2 session and tree test.
```text
[services_conf] running in-memory self-test...
[services_conf] DNS parser & record lookup: OK
[services_conf] DHCP subnet range validation: OK
[services_conf] Samba shares & permissions: OK
[services_conf] ALL TESTS PASSED SUCCESSFULLY.
```

---

## 5. Ready-to-Use Recipes & Deployment Profiles

### Profile A: Complete Infrastructure Gateway (SMB / Datacenter)
*This profile turns OrbitOne into an infrastructure server distributing IP addresses, resolving local names, and sharing storage volumes.*

```ini
[dns]
primary = 1.1.1.1
secondary = 8.8.8.8
domain = corp.local
timeout_ms = 2000
server_enabled = true
listen_port = 53
cache_ttl = 300
record.router.corp.local = 192.168.10.1
record.storage.corp.local = 192.168.10.2
record.printer.corp.local = 192.168.10.25

[dhcp]
client_enabled = false
server_enabled = true
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.50
pool_end = 192.168.10.200
lease_time_secs = 43200

[samba]
enabled = true
server_name = CORP-STORAGE
workgroup = WORKGROUP
max_connections = 32
guest_ok = true
share.common = /tmp,rw
share.data = /disk,rw
```

---

### Profile B: Thin Client Node / Workstation
*This profile configures OrbitOne to connect to an existing router (DHCP client) without exposing unnecessary listening daemons.*

```ini
[dns]
primary = 1.1.1.1
secondary = 8.8.8.8
domain = local
timeout_ms = 2000
server_enabled = false

[dhcp]
client_enabled = true
server_enabled = false
interface = eth0

[samba]
enabled = false
```

---

### Profile C: High-Integrity NAS / File Server (RO/RW Shares)
*This profile focuses on securely serving data over the network with strict read-only permissions to protect system archives.*

```ini
[dns]
primary = 9.9.9.9
secondary = 149.112.112.112
domain = storage.lan
server_enabled = false

[dhcp]
client_enabled = false
server_enabled = false

[samba]
enabled = true
server_name = ORBIT-VAULT
workgroup = CORP
max_connections = 64
guest_ok = true

# System archive: STRICTLY READ-ONLY
share.archives = /disk,ro
# User temporary dropzone: READ AND WRITE
share.dropzone = /tmp,rw
# Persistent backup volume: READ AND WRITE
share.backups = /mnt,rw
```

---

### Profile D: Private DNS Resolver & Enterprise DNS Cache
*This profile configures OrbitOne as a high-performance recursive DNS proxy to speed up queries across a fleet of machines and inject local FQDNs.*

```ini
[dns]
primary = 1.1.1.1
secondary = 1.0.0.1
domain = internal.lan
timeout_ms = 1000
server_enabled = true
listen_port = 53
cache_ttl = 3600

record.srv-app1.internal.lan = 10.0.0.10
record.srv-app2.internal.lan = 10.0.0.11
record.db.internal.lan = 10.0.0.20
record.git.internal.lan = 10.0.0.30

[dhcp]
client_enabled = false
server_enabled = false

[samba]
enabled = false
```

---

## 6. Troubleshooting Matrix, Diagnostics & Associated Telemetry

### 6.1 Common Errors & Resolutions Matrix

| Symptom / Diagnostic | Probable Root Cause | OrbitOne Resolution |
| :--- | :--- | :--- |
| `ERROR at line X: invalid IPv4 format` | An octet exceeds 255 or non-numeric characters are present. | Fix the IP in `/etc/services.conf`, then re-run `config check`. |
| `ERROR: pool_start > pool_end` | The DHCP pool end is lower than the start. | Check `pool_start` and `pool_end` addresses (e.g., `.100` to `.200`). |
| `ERROR: DHCP client and server both enabled` | Logical conflict: both modes enabled simultaneously. | Set `client_enabled = false` or `server_enabled = false`. |
| `Share path does not exist` | The VFS mount point (`/mnt`, etc.) is not yet attached. | Check mounts with `mount` or create the directory with `mkdir`. |
| SMB clients cannot write | The share is configured with the `ro` attribute. | Replace `ro` with `rw` in `share.<name> = <path>,rw`, then `config apply`. |
| DNS queries time out | `primary`/`secondary` servers unreachable or wrong gateway. | Check connectivity with `ping <dns_ip>` and `route`. |

### 6.2 Complementary Inspection Commands

To go beyond `config status`, OrbitOne provides specialized commands:

- **Direct DNS resolution:**
  ```bash
  nslookup mon-domaine.local
  named status        # Displays statistics for the UDP 53 DNS daemon
  named records       # Lists all loaded local A records
  ```
- **DHCP inspection:**
  ```bash
  dhcpd leases        # Views all IPv4 leases distributed to clients
  dhcp status         # Displays the machine's active client lease status
  ```
- **Samba & Shares inspection:**
  ```bash
  share list          # Table of active VFS shares with their permissions
  ```
- **Low-level network monitoring:**
  ```bash
  netstat             # Table of open TCP and UDP sockets (ports 53, 67, 445)
  tcpdump -i eth0     # Real-time Ethernet traffic capture
  cat /proc/net/udp   # Raw kernel UDP socket counters
  ```

---

## 7. Comparison Table: OrbitOne vs Linux vs macOS

| Engineering Criterion | OrbitOne OS | Traditional Linux | Apple macOS |
| :--- | :--- | :--- | :--- |
| **Configuration point** | **Single file `/etc/services.conf`** | Scattered (`resolv.conf`, `named.conf`, `dhcpd.conf`, `smb.conf`) | Scattered (`launchd`, `scutil`, plist, `bootpd`) |
| **Preventive validation** | **Native (`config check`) with line, key, and `X/7 healthy services` score** | Heterogeneous (`named-checkconf`, `testparm`, often missing) | Non-existent in standard CLI |
| **Error on 1 service** | **Per-Service Fault Isolation: the other 6 services start normally** | `systemd` failure cascade or refusal to start | Silent failure in `launchd` |
| **Hot reload** | **Atomic with zero downtime (`config apply`)** | Restarting multiple daemons (`systemctl restart ...`) | Restarting services via `launchctl` |
| **In-memory self-test** | **Built into the kernel (`config test`)** | Requires external simulators or third-party scripts | No built-in self-test tool |
| **Memory safety** | **Rust `#![no_std]` zero-panic** | C daemons (BIND9, ISC-DHCP, Samba) prone to memory vulnerabilities | Proprietary C/Objective-C/C++ |
| **Status interface** | **Unified (`config status [-f\|-e] [--json]`)** | Heterogeneous commands (`rndc`, `dhcp-lease-list`, `smbstatus`) | GUI tools or undocumented commands |
| **Dynamic shares** | **`ro`/`rw` attributes verified at VFS level** | Complex directives (`writeable`, `read only`, POSIX ACLs) | Finder GUI or complex Samba share setup |

---

<div align="center">

*Official OrbitOne OS Documentation — High-Performance Networking Guide v1.0.0 LTS*

</div>
