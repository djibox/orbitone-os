> **Language:** [Français](../UBUNTU_MIGRATION_GUIDE.md) | **English**

# Ubuntu / Linux → OrbitOne OS Migration Guide (Zero-Trust)

This guide defines the official Zero-Trust procedure to migrate an **Ubuntu / Linux** workstation or server to **OrbitOne OS** without data loss or privilege leakage.

---

## 1. Prerequisites & Current Boundaries

- **Networking**: Use **wired Ethernet** (Intel `e1000`/`I219`/`I225`/`I226` or Realtek `rtl8169`/`RTL8125`). Hardware Wi-Fi is currently PCI-detection only.
- **Filesystems**: OrbitOne formats its root partition as **Ext2** + **FAT32 ESP** on **GPT**. `Ext4`, `Btrfs`, `XFS`, `LVM2`, and `LUKS` readers are not implemented yet.
- **Overwrite Guard**: `gpt::detect_foreign_os` now detects **Linux / Ubuntu (GPT & MBR)**, LVM, and LUKS partitions and blocks accidental overwrites unless `--force` is passed.

---

## 2. Phase 0 — Off-Host Backup & Target Disk

1. Back up `/home`, `/etc`, `/var`, and LUKS headers (`cryptsetup luksHeaderBackup`) to external storage.
2. Install OrbitOne OS on a **dedicated second drive** (or test VM/host) so your Ubuntu installation stays intact for instant rollback.

---

## 3. Phase 1 — Installation & Zero-Trust Hardening

1. Install onto the dedicated drive (`install target <idx> --confirm`) and validate via `install verify <idx>` (supports NVMe, AHCI, and ATA).
2. Set the `root` password immediately (`>= 12` chars, PBKDF2-HMAC-SHA256) and keep `guest` locked (`!`).
3. The host firewall now starts **fail-closed (`INPUT = Drop`)** with loopback (`lo`) allowed: explicitly permit only required service ports.
4. Re-create human accounts (`UID >= 1000`) under `/home/<user>` — **never copy Ubuntu `/etc/shadow` hashes or host SSH/TLS private keys**.

---

## 4. Phase 2 — Migrating Data, Services & Linux Tools

On your Ubuntu host, run `userland/tools/orbit_migrate.py`:

```bash
# 1. Translate sshd_config / smb.conf / exports into /etc/services.conf
python3 userland/tools/orbit_migrate.py convert-services --out services.conf

# 2. Bundle safe dotfiles (.gitconfig, .bashrc, .ssh/authorized_keys)
python3 userland/tools/orbit_migrate.py export-dotfiles --out dotfiles.opk

# 3. Audit Linux binaries for OrbitSandbox readiness
python3 userland/tools/orbit_migrate.py audit-bin /usr/local/bin/my_tool
```

- Temporarily authorize your Ubuntu host in `PEER_AUTH` (`ttl_ticks`) to transfer `/home` files over `SSH/SFTP`, `SMB2/3`, `NFSv3`, or `DSoftBus`.
- Run compatible Linux `ELF64` binaries (static or `musl`) inside OrbitOne via:
  ```
  run-linux /apps/my_tool [args...]
  ```
  They execute confined under **`ForeignSandboxed`** (`TASK_CAPS = 0`, UID `60000`, strict `W^X`, and `io_max_bps` disk throttling).
