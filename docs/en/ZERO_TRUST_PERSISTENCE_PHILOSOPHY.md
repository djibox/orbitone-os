> **Language:** [Français](../ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) | **English**

# OrbitOne OS — Zero-Trust Persistence & Storage Philosophy

> **Guiding Principle:** No filesystem path carries implicit trust. Every storage zone enforces an explicit cryptographic boundary, a deterministic persistence contract (disk vs. RAM), and a kernel-enforced execution policy (`NoExec` / `RO` / `RW`) inside the `#![no_std]` kernel.

---

## 1. Why Rethink Persistence? (Lessons from Linux, macOS, Windows & HarmonyOS)

OrbitOne OS was designed by studying the structural failures and strengths of the four major operating systems:

| OS | Strengths Adopted | Mistakes / Weaknesses Avoided in OrbitOne |
| :--- | :--- | :--- |
| **Linux** | Clean POSIX hierarchy, virtual `/proc` & `/sys`, namespace/overlay isolation. | **Avoided:** mutable `/usr` and `/etc` without a signed base; silent `tmpfs` vs. disk confusion; lack of native A/B rollback; opaque DAC + POSIX ACL + SELinux matrices where `root` bypasses boundaries. |
| **macOS** | **APFS Signed System Volume (SSV)**: read-only system volume cryptographically verified from boot. | **Avoided:** hidden *firmlinks* and opaque **TCC** SQLite databases that break even `root`; unbounded local snapshots consuming disk space. |
| **Windows** | Enterprise directory tooling (Kerberos/LDAP/SMB3) and volume encryption (BitLocker). | **Avoided:** monolithic **Registry** hives (`SAM`/`SYSTEM`) prone to corruption; drive-letter (`C:\`) vs. UNC (`\\server\share`) & case confusion; unpredictable NTFS ACL inheritance; insecure guest/SMBv1 fallbacks. |
| **HarmonyOS** | **EROFS (RO system) + F2FS (RW userdata)**: clean split between deterministic OS image and mutable data. | **Avoided (HMDFS):** merging remote peers' filesystems into the local root namespace blurs trust boundaries. OrbitOne confines network/peer shares under `/mnt/net/<peer>` with `noexec` and `peer_auth` leases. |

---

## 2. The 5 Zero-Trust Storage Zones of OrbitOne OS

```mermaid
flowchart TB
    VFS["Single Canonical VFS (src/storage/fs.rs + pathing.rs)"] --> Z1["Zone 1: Immutable Signed Base\n(/bin, /usr, /boot, /lib, Root A/B RO)"]
    VFS --> Z2["Zone 2: Atomic A/B Encrypted Config\n(/etc, .auth_state, keys — HMAC-SHA256 + AEAD)"]
    VFS --> Z3["Zone 3: Encrypted User & Service Data\n(/home, /srv, /opt, /var — ChaCha20-Poly1305 + WAL)"]
    VFS --> Z4["Zone 4: Ephemeral Volatile RAM\n(/tmp, /var/run, /dev/shm — Never persisted)"]
    VFS --> Z5["Zone 5: Sandbox & Network Overlay\n(/mnt/sandbox/*, /mnt/net/<peer> — NoExec)"]
```

| Zone | Paths / Backing | Cryptographic & Integrity Guarantees | Access & Execution Policy |
| :--- | :--- | :--- | :--- |
| **Zone 1 — Immutable Base** | `/bin`, `/usr`, `/boot`, `/lib`, GPT Root A/B (`ext2`) | **Strict Read-Only**, Ed25519-verified manifests; atomic A/B slot switching. | **RO** for all tasks (including runtime `root`); execution allowed only from signed base. |
| **Zone 2 — Atomic A/B Config** | `/etc`, `/home/root/.auth_state`, SSH/Ed25519 keys | `disk_store::save_ab` / `load_ab` (`SuperblockV2`, monotonic `seq_num` anti-rollback, **`FLAG_SEALED_HMAC`** HMAC-SHA256); **fail-closed** on tamper. | `Write-Through` (`sync_auth_now()`) for auth/accounts; **NoExec**; protected by `is_protected_system_path` and `CAP_SYS_ADMIN`. |
| **Zone 3 — Encrypted Data** | `/home/*`, `/srv/*` (`/srv/public`), `/opt`, `/usr/local`, `/var/lib`, `/var/log` | `EncryptedBlockDevice` (**ChaCha20-Poly1305 AEAD** with LBA AAD & anti-reuse write epochs) + CRC32 **WAL (`WAL1`)**. | **RW** bounded by UID/GID + `PersistQuota`; **NoExec** by default. |
| **Zone 4 — Volatile RAM** | `/tmp`, `/var/run`, `/dev/shm` | `tmpfs::TmpStore` RAM-only (`KernelQuota` 32 KiB). **Excluded** from `fs::get_dynamic_entries()` — never written to disk. | **RW**, **NoExec**, **NoSuid**, wiped on poweroff. |
| **Zone 5 — Overlay & Network** | `/mnt/sandbox/*`, `/mnt/net/<peer>` | `overlayfs::OverlayManager` (`noexec_upper = true`, `.wh.*` whiteouts) + `peer_auth` LAN approval. | **NoExec** enforced in `sys_execve()`; `CAP_* = 0` for `SandboxedApp` / `ForeignSandboxed`. |

---

## 3. Persistence Matrix by Use Case

| Use Case | Zone 1 (Base) | Zone 2 (A/B Config) | Zone 3 (Data) | Zone 4 (`/tmp`) | Zone 5 (Overlay / Net) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Live ISO** *(diskless or USB)* | RO ISO/initrd | RAM by default (**zero writes** to foreign OS disks via `has_foreign_os_partitions`), or dedicated USB `0xDB` partition. | RAM (`PERSIST`) unless dedicated USB partition is unlocked. | Volatile RAM, cleared on reboot. | RAM `upperdir`, `noexec_upper = true`. |
| **Workstation (`Glass`)** | Dual A/B GPT Ext2 (`Slot A/B`), RO | Atomic A/B + **HMAC-SHA256**; immediate `sync_auth_now()`. | Encrypted `Data` partition (`16,384`-iter KDF, no hardcoded passphrase) + WAL. | Strictly RAM (excluded from snapshots). | Per-app `OrbitSandbox`, `noexec_upper` enforced at `execve`. |
| **Server (`Server` / PDC)** | Dual A/B GPT Ext2, strict RO | Atomic A/B + **HMAC-SHA256** + **fail-closed** (blocks overwrite on tamper). | AEAD `Data` volume + WAL + `flush_data_disk()` (supports `MOUNTED_EXT2` `/mnt`). Persistent `/srv/public`. | Volatile RAM under strict quota. | Containers & SMB/NFS shares under `PEER_AUTH` (`share peer allow`), `NoExec`. |
| **Embedded / SBC (RPi4, Auto, IoT)** | Dual A/B RO with automatic boot rollback | Atomic A/B + HMAC (wear-bounded). | Optional or disabled for stateless appliances. | RAM-only (zero SD/Flash wear). | RO base + tiny RAM `upperdir` `noexec`. |

---

## 4. Verified Technical Guarantees in the Codebase

1. **Strict `/tmp` vs `PERSIST` isolation** ([fs.rs](../../src/storage/fs.rs), [tmpfs.rs](../../src/storage/tmpfs.rs)):
   - `get_dynamic_entries()` no longer serializes `TMP`: `/tmp` remains 100% volatile.
   - `TmpStore::write` checks `self.accepts_path(path)`, enabling legitimate writes under `/etc/`, `/srv/`, `/var/`, `/opt/`, `/usr/local/` while keeping `/etc/passwd`, `/etc/shadow`, `/etc/roles`, `/etc/sudoers`, `/etc/fstab`, and `/var/log/auth.log` protected.
2. **A/B Integrity & Fail-Closed Recovery** ([persistence.rs](../../src/storage/persistence.rs)):
   - `sync_now()` and `restore_from_disk()` seal A/B superblocks with `derive_ab_hmac_key` (`FLAG_SEALED_HMAC`).
   - On integrity failure (`AuthTagMismatch` / `ChecksumMismatch`), `PERSISTENCE_READY` remains `false` (**fail-closed**).
3. **Nonce-Safe Storage Cryptography** ([cryptfs.rs](../../src/storage/cryptfs.rs), [installer.rs](../../src/commands/installer.rs)):
   - `seal_sector_aead_with_epoch` / `derive_nonce_with_epoch` bind `(LBA, write_epoch)` into both nonce and AAD.
   - The installer derives the volume passphrase via HMAC-SHA256 and `ORBCRYPT_DEFAULT_ITERS` (`16,384`), eliminating the hardcoded passphrase.
4. **`NoExec` Enforcement in `sys_execve`** ([syscall.rs](../../src/kernel/syscall.rs)):
   - Explicitly rejects (`ERR_PERMISSION`) execution from `/tmp/`, `/var/run/`, `/media/`, `/srv/`, `/mnt/net/`, and `overlayfs` `upperdir` (`!overlayfs::can_exec_path`).
5. **Serializable WAL (`WAL1`)** ([journal.rs](../../src/storage/journal.rs)):
   - `Journal::serialize_wal()` and `Journal::restore_wal()` frame transactions with `WAL1` magic and CRC32 verification.
6. **Dynamic `StoragePolicy::for_profile(SystemProfile)`** ([persistence.rs](../../src/storage/persistence.rs)):
   - Adapts `sync_interval_ms`, `coalesce_window_ms`, `flash_wear_leveling`, `max_snapshot_bytes`, and `nvram_fallback` across all 6 profiles (`Glass` `5s`, `Server` `3s` with `nvram_fallback = false`, `EmbeddedSbc` `30s` + wear-leveling, `Mobile` `15s` + wear-leveling, `Tv` `60s` + wear-leveling, `Automotive` `10s` + wear-leveling), while keeping **universal invariants** (`write_through_auth`, `require_hmac_seal`, `fail_closed_on_corrupt`, `allow_foreign_disk_write = false`).
   - `save_profile_to_vfs()` ([domains.rs](../../src/domains.rs)) triggers `sync_auth_now()` for immediate `/etc/profile.conf` durability.
