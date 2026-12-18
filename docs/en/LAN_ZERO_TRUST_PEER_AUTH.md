> **Language:** [Français](../LAN_ZERO_TRUST_PEER_AUTH.md) | **English**

# OrbitOne — Zero-Trust Authorization of External OSes on the Local Network (LAN)

## 1. The Principle in Brief

By default, **OrbitOne enforces a strict Zero-Trust policy on the local area network (LAN)**:

- **On loopback (`127.x.x.x`)**: internal communication on the machine is allowed.
- **From any external machine on the LAN** (**Windows**, **Linux**, **macOS**, **external OrbitOne**, or **unknown**): **all data sharing is blocked by default** until the OrbitOne machine administrator (`UID 0`) gives explicit authorization. (No automatic bypass based on the announced OS is accepted.)

This protection applies to all built-in network sharing protocols:
- **HTTP / WebDAV** (TCP ports `80` and `8080`)
- **SMB2** — Windows/macOS/Linux file sharing (TCP port `445`)
- **NFSv3** — UNIX/Linux file sharing (UDP and TCP ports `2049`)

---

## 2. How It Works, Step by Step

```mermaid
sequenceDiagram
    participant Client as External Machine (Windows / Linux / macOS)
    participant Net as OrbitOne net_dispatch
    participant Auth as OrbitOne peer_auth (UID 0)
    participant Admin as OrbitOne Administrator

    Client->>Net: Share request (HTTP/WebDAV, SMB2, or NFSv3)
    Net->>Auth: check_lan_peer_access(ip, mac, os, protocol, write?)
    alt Peer not yet authorized
        Auth-->>Net: Denied + added to queue (pending)
        Net-->>Client: HTTP 403 Forbidden / SMB2 STATUS_ACCESS_DENIED
        Admin->>Auth: share peer list
        Admin->>Auth: share peer allow <ip> [ro|rw|full] [ttl_s]
        Client->>Net: New share request
        Net->>Auth: check_lan_peer_access(...)
        Auth-->>Net: Allowed (valid IP + MAC + Scope + TTL)
        Net-->>Client: HTTP 200 OK / SMB2 or NFSv3 response
    end
```

### Step 1 — An external machine attempts to access OrbitOne
A **Windows**, **Linux**, or **macOS** workstation on the same local network attempts to read or write a file on OrbitOne (for example via WebDAV on port `80`, SMB2 on port `445`, or NFSv3 on port `2049`).

### Step 2 — OrbitOne immediately blocks the request and logs the attempt
The network dispatcher ([net_dispatch.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/net_dispatch.rs)) queries the control module ([peer_auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/peer_auth.rs)):
- If the peer is not authorized, the request is **immediately rejected**:
  - **HTTP / WebDAV**: `403 Forbidden` response (`OrbitOne Zero-Trust LAN: Admin authorization required`).
  - **SMB2**: `STATUS_ACCESS_DENIED` (`0xC000_0022`) response.
  - **NFSv3**: request dropped/blocked.
- OrbitOne records the **IP** address, **MAC** address, **detected OS**, and **requested protocol** in a queue (`pending`), ready for administrator approval.

### Step 3 — The administrator (`UID 0`) reviews and decides
On the OrbitOne machine, the administrator runs:

```sh
share peer list
```

They see the list of machines awaiting approval as well as the rules already active. They can then:

1. **Allow read-only access** (recommended for a simple transfer or browsing):
   ```sh
   share peer allow 10.0.2.2 ro
   ```
2. **Allow read/write access** (to share and modify files):
   ```sh
   share peer allow 10.0.2.2 rw
   ```
3. **Allow temporarily** (for example, for **10 minutes = 600 seconds**):
   ```sh
   share peer allow 10.0.2.2 rw 600
   ```
4. **Explicitly block** a suspicious machine:
   ```sh
   share peer deny 10.0.2.2
   ```
5. **Revoke at any time** an existing authorization:
   ```sh
   share peer revoke 10.0.2.2
   ```

> [!IMPORTANT]
> Only the administrator account (**`UID 0`**) can allow, deny, or revoke a network peer. Any attempt by a standard user is rejected.

### Step 4 — Data exchange can begin
Once the administrator has approved the peer, the remote machine can access the authorized shares according to the chosen level (`ro`, `rw`, `full`) and for the specified duration (`ttl_s`). When the timeout expires, access is automatically removed.

---

## 3. Full Step-by-Step Process: Cable / Wi-Fi Connection & Zero-Trust LAN

When a user plugs in an Ethernet cable or connects to Wi-Fi after booting from a USB drive or hard disk, OrbitOne automatically runs the following chain without ever compromising the Zero-Trust model:

1. **Step 1 — Hardware control (`OrbitGuard` / `devices`)**:
   - Known integrated PCI interfaces (`e1000`/`e1000e`, `rtl8169`) and Wi-Fi adapters are initialized at boot.
   - If an external USB adapter is hot-plugged, it remains subject to `OrbitGuard` (`devices`) Zero-Trust governance.
2. **Step 2 — Automatic link detection (`Link Up` / Wi-Fi) in [main.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/main.rs)**:
   - As soon as `e1000::is_link_up()` transitions from `false` to `true`, the kernel automatically initiates a DHCP request (`net::begin_dhcp` + `send_dhcp_discover`) if no lease is active.
   - Likewise, any Wi-Fi connection state change (`arch::wifi::current_connection()`) is detected in the main loop.
3. **Step 3 — Automatic update of configuration files (no plaintext secrets)**:
   - Whenever an IP/gateway/DNS changes or an Ethernet/Wi-Fi link changes state, the kernel calls `net::persist_network_config_files()` ([net.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net.rs#L223)):
     - `/etc/network.conf`: active interface (`eth0` or `wlan0`), mode (`dhcp`/`static`), IP, netmask, gateway, DNS.
     - `/etc/resolv.conf`: active DNS server.
     - `/etc/wifi.conf`: interface, state (`connected`/`disconnected`), SSID, and IP — **no Wi-Fi password/PSK is ever written in plaintext**.
   - Writing marks the persistent store as dirty (`PERSIST_DIRTY`), and `persistence::sync_if_dirty()` automatically saves these files to the USB drive or hard disk every 3 seconds.
4. **Step 4 — Strict Zero-Trust enforcement on the new network**:
   - **Having an IP address on the network grants no trust to other machines.**
   - Even after obtaining a DHCP lease or connecting to Wi-Fi, every remote machine (Windows, Linux, macOS, or another OrbitOne) remains blocked by default (`403 Forbidden` / `STATUS_ACCESS_DENIED`) until explicitly approved by the administrator (`UID 0`) via `share peer allow <ip> [ro|rw|full] [ttl_s]`.

---

## 4. Access Levels (Scopes)

| Level (`scope`) | CLI Argument | Read | Write (`PUT`, `POST`, `DELETE`, `MKCOL`, etc.) | Typical Use |
| :--- | :--- | :---: | :---: | :--- |
| `PeerScope::ReadOnly` | `ro` | Yes | No | Viewing or downloading files |
| `PeerScope::ReadWrite` | `rw` *(default)* | Yes | Yes | Collaboration / uploading files to a share |
| `PeerScope::Full` | `full` | Yes | Yes | Administration or full synchronization |

---

## 5. Built-in Security Guarantees

- **Principle of least privilege (`UID 0` required)**: `admin_authorize_peer`, `admin_deny_peer`, and `admin_revoke_peer` verify the caller's identity (`crate::auth::AUTH.lock().current_uid() == 0`).
- **IP + MAC binding (anti-spoofing)**: when a pending peer is authorized, its MAC address is bound to the rule. Another machine attempting to spoof the same IP with a different MAC remains blocked.
- **Automatic expiration (TTL)**: temporary rules (`expires_at_tick`) are automatically purged before each access check.
- **Memory exhaustion protection (DoS)**: internal tables are strictly bounded (`MAX_PEERS = 64` rules, `MAX_PENDING = 32` pending requests, `MAX_AUDIT_LOG = 128` audit events).
- **Traceability**: every authorization, denial, block, or revocation is recorded in the internal audit log (`audit_log`).

---

## 6. Technical References

- Zero-Trust authorization module: [peer_auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/security/peer_auth.rs)
- Network frame filtering (HTTP/WebDAV, SMB2, NFSv3, SSH-2 port 22, cleartext FTP port 21 blocked, Kerberos, LDAP, DCE-RPC): [net_dispatch.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net_dispatch.rs)
- Network persistence & DHCP: [net.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net.rs) and [main.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/main.rs)
- `share peer` / `peers` administration commands: [share.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/share.rs)

> [!NOTE]
> **SSH-2 (port 22) & FTP (port 21):** Any unapproved incoming SSH attempt is rejected immediately (`TCP RST+ACK`) with a single console `[PEER-AUTH][ALERTE]` notification (approvable via `peers allow <ip> rw`). Cleartext FTP (port 21) triggers the same audit alert and remains permanently blocked (`530 FTP cleartext disabled`) under Zero-Trust policy.
