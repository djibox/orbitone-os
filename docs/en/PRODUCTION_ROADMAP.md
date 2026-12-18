> **Language:** [Français](../PRODUCTION_ROADMAP.md) | **English**

# Production Roadmap — OrbitOne OS (TRL 4–5 → TRL 7–8)

**Goal:** Advance OrbitOne OS from *Advanced Alpha / Pre-Beta* (kernel, Zero-Trust, and network stack already verified under QEMU) to a **daily-driver and production-ready OS on physical PC hardware**.

---

## Phase Overview

| Phase | Target | Primary Objective | Target TRL |
|---|---|---|---|
| **P1** | Storage & Dual-Boot | Real disk `CryptFS` AEAD, non-destructive GPT Dual-Boot, `Ext4` (RO) reader | **IMPLEMENTED (TRL 6)** |
| **P2** | Apps & OrbitGlass | Persistent `.opk` v2 (`tar.gz`/`.deb`) decoder, `musl` sysroot, `wl_seat` Wayland | **IMPLEMENTED (TRL 6–7)** |
| **P3** | Laptop Hardware | Real hardware Wi-Fi (`iwlwifi` DMA + WPA2-PSK), UEFI/ACPI bare-metal QA | **IMPLEMENTED (TRL 7)** |
| **P4** | Domain & Beta | Real Windows 10/11 domain join, soak tests, security audit & Beta release | **IMPLEMENTED (`v1.3-beta`, TRL 7–8)** |

---

## Phase P1 — Production Storage: `CryptFS` AEAD, Dual-Boot & `Ext4`

### P1.1 — Full Disk Encryption (End-to-End `CryptFS`)
- **Target files:** [src/storage/cryptfs.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/storage/cryptfs.rs), [src/commands/installer.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/installer.rs), [src/storage/ext2.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/storage/ext2.rs)
- **Deliverables:**
  1. Define an on-disk encrypted volume header (`ORBCRYPT` v1) storing a 16-byte random salt, `PBKDF2-HMAC-SHA256` parameters, and an AEAD-wrapped master key.
  2. Wire `seal_sector_aead` / `open_sector_aead` (ChaCha20-Poly1305 with LBA AAD) directly into `PartitionSlice` underneath `Ext2Fs`.
  3. Eliminate reliance on `DEFAULT_MASTER_KEY` for `--encrypt` installations.
- **Acceptance criteria:**
  - Mounting an `--encrypt` volume fails without the correct passphrase.
  - Flipping any bit in an encrypted sector triggers a Poly1305 authentication failure.

### P1.2 — Non-Destructive GPT Dual-Boot
- **Target files:** [src/storage/gpt.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/storage/gpt.rs), [src/commands/installer.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/installer.rs)
- **Deliverables:**
  1. Parse existing GPT entries and allocate OrbitOne in unallocated free space without touching existing Ubuntu/Windows partitions.
  2. Append the OrbitOne GPT entry and update primary/backup GPT CRC32 headers.
  3. Install `/EFI/ORBITONE/BOOTX64.EFI` and `/EFI/ORBITONE/KERNEL.ELF` onto the existing FAT32 ESP **without reformatting it**, and emit a GRUB2 `40_orbitone` menuentry snippet.
- **Acceptance criteria:**
  - E2E test on a GPT disk image with a pre-existing Linux partition confirms the Linux partition remains byte-for-byte intact while OrbitOne boots from the shared ESP.

### P1.3 — `Ext4` Reader (Read-Only)
- **Target files:** `src/storage/ext4.rs` (new), [src/storage/fs.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/storage/fs.rs)
- **Deliverables:**
  1. Support `Ext4` superblocks, 64-bit block group descriptors, and extent trees (`EXT4_EXTENTS_FL`).
  2. Allow read-only mounting (`mount -t ext4 -o ro`) of an Ubuntu `/home` partition for direct local data import.

---

## Phase P2 — Application Ecosystem: Persistent `.opk` v2, `musl` Sysroot & Wayland

### P2.1 — `#![no_std]` Extractors & Persistent `noexec` OverlayFS
- **Target files:** [src/devtools/ingest.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/devtools/ingest.rs), [src/devtools/pkg.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/devtools/pkg.rs), [src/storage/overlayfs.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/storage/overlayfs.rs)
- **Deliverables:**
  1. Implement `#![no_std]` `tar` + `deflate`/`gzip` (and `ar` for `.deb`) decoders with strict anti-traversal and symlink-escape checks.
  2. Persist Ed25519-verified `.opk` v2 bundles into `/apps/<id>/<ver>` and `/runtimes/<id>/<ver>` on Ext2.
  3. Enforce `noexec` at runtime on `ForeignSandboxed` OverlayFS `upperdir`s.

### P2.2 — `orbit-sysroot-musl-x86_64.opk` Sysroot Pack
- **Target files:** `userland/`, [src/arch/x86_64/user.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/arch/x86_64/user.rs)
- **Deliverables:**
  1. Package `/lib/ld-musl-x86_64.so.1`, `libc.so`, and `libwayland-client.so` into a signed runtime pack.
  2. Add a QEMU E2E check executing a dynamically linked `musl` `ET_DYN` Linux binary via `PT_INTERP` + `auxv` + `syscall`/`sysret`.

### P2.3 — Interactive Wayland in OrbitGlass
- **Target files:** [src/gui/wayland.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/gui/wayland.rs), [src/gui/desktop.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/gui/desktop.rs), [src/gui/premium.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/gui/premium.rs)
- **Deliverables:**
  1. Wire `xdg_wm_base` / `xdg_surface` / `xdg_toplevel` to auto-open `AppType::WaylandSurface` windows (`[SBX]` badge) on first `commit`.
  2. Forward keyboard and mouse events (`wl_seat::keyboard` / `wl_seat::pointer`) to the focused Wayland client.

---

## Phase P3 — Laptop Hardware: Real Wi-Fi & Bare-Metal UEFI/ACPI QA

### P3.1 — Hardware Wi-Fi Driver (`iwlwifi` / WPA2-PSK)
- **Target files:** [src/arch/x86_64/wifi.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/arch/x86_64/wifi.rs), [src/network/net_dispatch.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net_dispatch.rs)
- **Deliverables:**
  1. Upload real microcode firmware from `/lib/firmware` to Intel PCIe controllers (`AX200`/`AX210`/`AX211`).
  2. Implement 802.11 DMA TX/RX rings, real beacon scanning, and a live WPA2-PSK 4-Way Handshake (removing simulated scan/connect when hardware is present).

### P3.2 — Bare-Metal UEFI / ACPI Qualification
- **Deliverables:**
  1. Validate strict OVMF UEFI boot (no CSM), followed by 2–3 physical Intel/AMD machines.
  2. Verify NVMe, USB xHCI (HID + `OrbitGuard`), Ethernet (`I219`/`I225`/`RTL8125`), and ACPI `S5` poweroff / `RESET_REG` reboot.

---

## Phase P4 — Real-World Network QA, Security Audit & Beta (TRL 7–8)

1. **Live Multi-OS Interop:**
   - Join a real Windows 10/11 client to the OrbitOne domain (`Kerberos` + `LDAPv3` + `DCE/RPC` + `SMB3`).
   - Mount an OrbitOne `NFSv3` export from a real Ubuntu host and test `DSoftBus`/CoAP continuity.
2. **Soak Tests & Final Security Audit:**
   - 24h+ continuous load testing without memory leaks or kernel panics.
   - Full audit of `PEER_AUTH`, `Drop` firewall defaults, `W^X`, and `OrbitSandbox`.
3. **Deliverable:** Release bootable **OrbitOne OS v1.3-beta** (UEFI ISO/USB image).
