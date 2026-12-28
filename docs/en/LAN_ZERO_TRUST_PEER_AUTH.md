> **Language:** [Français](../LAN_ZERO_TRUST_PEER_AUTH.md) | **English**

# OrbitOne — Zero-Trust Authorization of External OSes on the Local Network (LAN)

Use an isolated network. Peer detection, local checks and an authorized transfer are separate observations. Test denial, then an authorized exchange from another machine. Revoke access and verify denial again.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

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
The network dispatcher queries the control module:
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

## 3. Link changes

Check the interface and its IP address after each reconnect. A DHCP lease does not grant access to shares. Test on wired Ethernet first. Physical Wi-Fi remains unqualified.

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
