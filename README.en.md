> **Language:** [Français](README.md) | **English**

# OrbitOne OS

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**OrbitOne v1.3.0-beta — Next-Generation Bare-Metal Kernel in Rust `no_std`**
*POSIX Reflex Compatibility • OrbitSense Smart Completion (`Tab`) • `Oweb` Zero-Trust Browser • UEFI GOP & Font Zoom (`Ctrl++`/`Ctrl+-`) • Obsidian Glass Desktop*

---

[![Rust Edition](https://img.shields.io/badge/Rust-2024_%23!%5Bno__std%5D-DEA584.svg?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/Version-v1.3.0--beta-00bcd4.svg?style=for-the-badge)](CHANGELOG.en.md)
[![Unit Tests](https://img.shields.io/badge/Unit_Tests-799_Passed_(100%25)-4caf50.svg?style=for-the-badge)](scripts/test_lib_unit.sh)
[![Coverage Assertions](https://img.shields.io/badge/Coverage-787_Tests-7c4dff.svg?style=for-the-badge)](scripts/test_host_coverage.sh)
[![E2E Harness](https://img.shields.io/badge/E2E_QEMU-regression_in_CI-informational.svg?style=for-the-badge)](.github/workflows/ci.yml)
[![Shell Commands](https://img.shields.io/badge/Shell_Commands-208_Builtins-ff9800.svg?style=for-the-badge)](docs/reference/command-reference.md)
[![POSIX Syscalls](https://img.shields.io/badge/POSIX_Syscalls-84_Primitives-e91e63.svg?style=for-the-badge)](docs/MASTER_BOOK.md)
[![User Guide](https://img.shields.io/badge/User_Guide-Start_in_15_min-00e676.svg?style=for-the-badge)](docs/USER_GUIDE.md)
[![OrbitOne vs Linux/Mac](https://img.shields.io/badge/Comparison-OrbitOne_vs_Linux_%2F_macOS-00e5ff.svg?style=for-the-badge)](docs/ORBITONE_VS_LINUX_MAC.md)

</div>

---

## Table of Contents & Quick Navigation

- [Architecture & Overview](#architecture--overview)
- [Core Pillars](#core-pillars)
- [Why OrbitOne? (Comparison vs Linux, macOS & Windows 11)](#why-orbitone-comparison-vs-linux-macos--windows-11)
- [Quick Start (2 Minutes)](#quick-start-2-minutes)
- [Shell Catalog & Key Features](#shell-catalog--key-features)
- [Major Subsystems](#major-subsystems)
  - [1. Virtualization & Lightweight Containers (`container`, `overlayfs`)](#1-virtualization--lightweight-containers)
  - [2. VirtIO-GPU 2D Hardware Acceleration (`gpu`)](#2-virtio-gpu-2d-hardware-acceleration)
  - [3. Embedded HTTP/1.1 Web Server & Console Browser (`httpd`, `web`)](#3-embedded-http11-web-server--console-browser)
  - [4. Resilient Ext2 Storage, WAL Journal & fsck (`fsck`, `journal`)](#4-resilient-ext2-storage-wal-journal--fsck)
  - [5. ChaCha20-Poly1305 Cryptographic Security & TLS 1.3 (`cryptfs`, `fetch`)](#5-chacha20-poly1305-cryptographic-security--tls-13)
  - [6. High-Definition Audio Subsystem (`sound`, `playwav`, `mixer`)](#6-high-definition-audio-subsystem)
  - [7. VirtIO-Net 1.0 Network Driver & Dual-Stack IPv6 (`virtnet`, `ping6`)](#7-virtio-net-10-network-driver--dual-stack-ipv6)
  - [8. FAT32 / VFAT Filesystem & ESP Partitions (`vfat`)](#8-fat32--vfat-filesystem--esp-partitions)
  - [9. Wi-Fi 802.11 Subsystem & WPA2-PSK Negotiation (`wifi`, `wlan`)](#9-wi-fi-80211-subsystem--wpa2-psk-negotiation)
  - [10. WebAssembly Virtual Machine (WASM MVP 1.0) & Micro-Rust Bytecode (`wasm`)](#10-webassembly-virtual-machine-wasm-mvp-10--micro-rust-bytecode)
  - [11. RFC 1035 / RFC 3596 DNS Resolver & Name Resolution (`dns`, `nslookup`)](#11-rfc-1035--rfc-3596-dns-resolver--name-resolution)
  - [12. Native x86-64 Micro-Assembler & ELF64 Generator (`as64`, `asm`)](#12-native-x86-64-micro-assembler--elf64-generator)
  - [13. Userland Application Suite & Official .opk Repository (`pkg repo`, `calc`, `sysbench`)](#13-userland-application-suite--official-opk-repository)
  - [14. Hybrid Bootable Live ISO Generator (`create_iso.sh`)](#14-hybrid-bootable-live-iso-generator)
  - [15. Unified Declarative Network Configuration & Autonomous Self-Tests (`/etc/services.conf`, `config`)](#15-unified-declarative-network-configuration--autonomous-self-tests)
  - [16. Linux Reflex Utility Suite & Observability (`free`, `ss`, `lscpu`, `lspci`, `diff`, `dmesg`, `sysctl`)](#16-linux-reflex-utility-suite--observability)
  - [17. Modern Text Editor `leger` (Vim, Colors, Fonts, Case & `LegerSense` IntelliSense)](#17-modern-text-editor-leger)
  - [18. Zero-Trust Console Web Browser `Oweb v1.0` (`oweb` / `browse`)](#18-zero-trust-console-web-browser-oweb-v10)
  - [19. Native UEFI GOP, Console Font Zoom (`Ctrl++`/`Ctrl+-`, `font`) & Ext2 Persistence](#19-native-uefi-gop-console-font-zoom-ctrl-ctrl--font--ext2-persistence)
- [Guides & Complete Documentation](#guides--complete-documentation)
- [Quality Assurance & Testing](#quality-assurance--testing)
- [Version History](#version-history)

---

## Architecture & Overview

OrbitOne OS is built on a strictly layered modular design, eliminating memory corruption by construction thanks to Rust's formal safety guarantees (`#![no_std]`).

```mermaid
graph TD
    subgraph Ring3["User Space (Ring 3 Userland)"]
        Shell["Interactive Shell (202 Commands, OrbitSense Tab, Pipes '|', Jobs '&', '$VAR')"]
        WebApps["Console Web Client ('web'), Orbit Workspace 3.5 GUI & REST Dashboard"]
        Containers["Lightweight Containers (PID, Mount, Net Namespaces)"]
        UserBins["ELF64 Binaries, C Compiler ('cc'), Assembler ('as64') & .opk Apps"]
    end

    subgraph SyscallBoundary["System Call Boundary ('int 0x80' / 'syscall')"]
        SyscallTable["84 POSIX Syscalls ('usercopy', W^X, SMEP/SMAP, RLIMIT, fork, waitpid, futex)"]
    end

    subgraph KernelCore["OrbitOne Microkernel (Ring 0 — 100% Rust no_std)"]
        Scheduler["Preemptive Scheduler, POSIX Threads, Signals & CGroup V2"]
        VFS["Hybrid VFS (TmpFS, DiskFS, Ext2/Ext4, FAT32, OverlayFS, ProcFS, SysFS, DevFS)"]
        NetStack["Network Stack (e1000/e1000e, VirtIO-Net, DNS, DHCP, SMB2, NFSv3, SSH-2, HTTP/TLS 1.3)"]
        VirtIO["Graphics & USB Subsystem (VirtIO-GPU 2D, Wayland wl_shm, USB xHCI 1.2 HID)"]
        CryptoSubsystem["Cryptographic Engine (ChaCha20-Poly1305, CryptFS, SHA-256/512, WPA2/WPA3)"]
        AudioEngine["Intel HDA / AC97 Audio Engine (DMA Ring, Mixer, WAV Decoder)"]
        StorageEngine["Storage Drivers (ATA DMA, SATA AHCI, PCIe NVMe 1.4, MBR/GPT, WAL, fsck)"]
    end

    Ring3 --> SyscallBoundary
    SyscallBoundary --> KernelCore
```

---

## Core Pillars

- **Zero C Dependencies & Absolute Memory Safety**: Implemented 100% in pure bare-metal Rust `no_std`, preventing buffer overflows and data races by design.
- **Preemptive Multitasking & Multi-Core SMP**: Secondary processor (AP) startup via ACPI MADT and 64-bit trampoline (`0x8000`), per-core GDT/TSS/IST and Local APIC timer, thread affinity and migration with IPI (`0xFE`).
- **Lightweight Virtualization & Container Isolation**: Native container engine with three namespace axes (virtual PID 1, Mount with `pivot_root` confinement, Network with virtual IPs) and layered **OverlayFS** filesystem (Copy-Up & Whiteouts).
- **Full Embedded Web Stack**: RFC 7230/7231-compliant HTTP/1.1 server with responsive HTML dashboard, JSON REST API for system telemetry, and built-in console web browser client.
- **VirtIO-GPU 2D Hardware Acceleration**: VirtIO 1.0 PCI bus driver (0x1AF4:0x1050), split Virtqueue management, 32-bit memory surfaces, and high-resolution scanout.
- **Cryptography & VFS Resilience**: Transparent ChaCha20-Poly1305 AEAD encryption (`cryptfs`), TLS 1.3 Record Layer, Merkle-CRC32 integrity, transactional WAL journaling, and 5-pass `fsck` verification/repair utility.

---

## Why OrbitOne? (Comparison vs Linux, macOS & Windows 11)

> **Full Architectural Analysis:** Read the dedicated document **[OrbitOne OS vs Linux, macOS & Windows 11 — Architectural Manifesto & Technical Comparison](docs/ORBITONE_VS_LINUX_MAC.md)** (or type `help vs -f` in the OrbitOne shell).

OrbitOne follows the philosophy **"POSIX Reflex Compatibility + Modern Ergonomics + Structured Observability (`--json`) + `no_std` Kernel Safety"**:

| Key Capability | **OrbitOne OS v1.0** | **GNU / Linux** | **macOS (Darwin)** |
| :--- | :--- | :--- | :--- |
| **Memory & Kernel Safety** | Yes — **100% Rust `#![no_std]`**, 0 `panic!` outside tests verified in CI, 100% `unsafe` blocks documented | Partial — Monolithic C89/C11 (partial Rust) | No — C / C++ / Objective-C++ (XNU) |
| **POSIX & Modern CLI Arsenal** | Yes — **204 native commands** (`free`, `ps aux`, `ss -tulnp`, `lscpu`, `lspci`, `lsblk`, `sysctl`, `dmesg`, `man -f`, `sha256sum`, `diff`, `sort`, `uniq`, `cut`) | Partial — Scattered across >15 external packages | Partial — BSD utilities incompatible with GNU flags (`ps`, `ss`, `free`, `lsblk` missing) |
| **Universal `--json` Telemetry** | Yes — **Native on all system, network, and storage commands** (`free --json`, `ps --json`, `ss --json`, `lspci --json`, `sysctl --json`, `df --json`) | No — Missing from `free`, `ps`, `df`, `uname`, `id`, `sysctl`, `lspci` | No — Missing from nearly all core CLI tools |
| **Service Governance & Resilience** | Yes — **1 single declarative file** (`/etc/services.conf`) + **Per-Service Fault Isolation** (1 misconfigured service never prevents the other 6 from starting) + `config check/apply/test` | No — 7 incompatible files and syntaxes (`named.conf`, `dhcpd.conf`, `smb.conf`...) + `systemd` failure cascades | No — Opaque (`scutil`, `launchd` plists, `NetFS`) |
| **`Tab` Auto-Completion (OrbitSense)** | Yes — **Live summaries, fuzzy spell correction (Levenshtein $\le 2$), pipes `\|`, subcommands, `sysctl` keys, `$VAR` with value** | Partial — Raw list without descriptions or typo correction | Partial — `zsh` without native descriptions or fuzzy correction on `Tab` |
| **Boot Experience & LAN Security** | Yes — **Obsidian Harmony Boot Splash (6 `[Oui]` milestones) + Zero-Trust LAN (`peers allow/deny`, `who`, `lastb`)** | No — `printk` log floods + implicit LAN access as soon as a port is open | Partial — Silent Apple logo without diagnostics + firewall without CLI queue |

---

## Quick Start (2 Minutes)

### Prerequisites
- Official Rust toolchain (pinned in [`rust-toolchain.toml`](rust-toolchain.toml))
- QEMU (`qemu-system-x86_64`) and `bootimage`

### Build & Run

```bash
# 1. Install the bootable image builder
cargo install bootimage

# 2. Build the kernel and generate the binary image
cargo bootimage

# 3. Launch OrbitOne under QEMU (with network and serial console support)
cargo run
```

After loading, the text-mode welcome screen prompts for a username and masked password. It works on both the VGA screen and a serial console, even without a graphical interface.

On Windows (PowerShell / Windows Terminal), if the serial console displays corrupted characters such as `Γûê`, `S├curis├`, `ΓöÇ`, or `┬╖` (*mojibake* caused by the default OEM CP437/CP850 code page), configure the console to **UTF-8 (Code Page 65001)** **before** running QEMU or `cargo run`:

```powershell
# 1. Immediate fix in the active session
chcp 65001
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::InputEncoding  = [System.Text.Encoding]::UTF8
$OutputEncoding           = [System.Text.Encoding]::UTF8

# 2. Launch the kernel
cargo run
```

> **Permanent PowerShell Configuration:**
> Add these lines to your PowerShell profile (`notepad $PROFILE`) to enable UTF-8 automatically in every new session:
> ```powershell
> $OutputEncoding = [System.Text.Encoding]::UTF8
> [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
> [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
> chcp 65001 > $null
> ```

Preferably use **Windows Terminal** (standard on Windows 11) with a modern font supporting Unicode symbols and box-drawing characters (e.g., *Cascadia Code*, *Consolas*, or a *Nerd Font*). This setting applies to the PowerShell host terminal for the stdio serial console, not QEMU's internal VGA screen. If using a remote serial terminal or multiplexer (e.g., PuTTY, minicom), configure it for UTF-8 as well.

The console offers guided keyboard identification and **36 layouts**.
**F9** opens the layout menu, **F6** toggles kana/hangul IMEs, **F8** temporarily switches to US QWERTY while preserving input, **F10** restarts identification, and **F12** cycles to the next layout. Native USB xHCI, HID/NKRO reports, accents, dead keys, and UTF-8 input are supported on validated paths. Native Bluetooth remains to be implemented. The selection is persisted if a data disk is available. See the [keyboards and authentication guide](docs/AUTH_AND_JAMBAR.md).

To test the native USB keyboard in QEMU, with PS/2 disabled:

```sh
cargo bootimage
qemu-system-x86_64 -machine pc,i8042=off \
  -device qemu-xhci,id=xhci -device usb-kbd,bus=xhci.0 \
  -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin \
  -serial stdio
```

### Launching with VirtIO-GPU & Audio Hardware Acceleration under QEMU

```bash
qemu-system-x86_64 \
    -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin \
    -m 512M \
    -smp 2 \
    -vga std \
    -device virtio-gpu-pci \
    -device intel-hda -device hda-duplex \
    -netdev user,id=net0,hostfwd=tcp::8080-:8080 -device e1000,netdev=net0 \
    -serial mon:stdio
```

Once the command prompt appears (`[orbitone] [ok] [/] [aqua] > `), try:

```bash
# Inspect hardware status and diagnostics
sysinfo
cpu
gpu status
sound status

# Explore networking and containers
container list
overlayfs list
httpd start 8080
web get http://127.0.0.1:8080/api/status

# Storage and integrity
fsck /dev/disk0p1
cryptfs status
```

---

## Shell Catalog & Key Features

OrbitOne embeds a rich interactive shell with **202 built-in commands** across 12 functional domains, powered by the **OrbitSense (`Tab`)** smart auto-completion engine:

| Domain | Main Commands | Key Features |
| :--- | :--- | :--- |
| **Virtualization & Containers** | `container`, `overlayfs` | Container state machine, PID/Mount/Net namespaces, rootfs isolation, copy-up & whiteouts |
| **Graphics, GPU & USB** | `gpu`, `gui`, `usb` | VirtIO-GPU 2D driver, USB xHCI 1.2 host controller & HID decoder, [Orbit Workspace 3.0](docs/ORBIT_WORKSPACE.md), native BGA desktop & bare-metal TUI |
| **Web & Networking** | `httpd`, `web`, `net`, `dns`, `named`, `dhcp`, `dhcpd`, `ntpd`, `nfsd`, `share`, `route`, `iptables`, `rawsock`, `tcpdump`, `ifconfig`, `netstat`, `virtnet`, `wifi` | RFC 1813 NFSv3 file server `nfsd`, VFS network sharing `share`, native HTTP/1.1 server, recursive DNS server `named`, DHCP server `dhcpd`, NTP v4 daemon `ntpd`, `iptables` firewall, `tcpdump`/`rawsock` sniffer, dynamic routing `route`, console web client, TCP/UDP/IPv4/IPv6 stack, Wi-Fi 802.11 & WPA2-PSK |
| **Audio & Multimedia** | `sound`, `playwav`, `mixer` | PC Speaker synthesis, Intel HDA / AC97 44.1 kHz HD Audio WAV player, stereo mixer |
| **Security & Identity (RBAC)** | `login`, `logout`, `jambar`, `su`, `passwd`, `users`, `roles`, `cryptfs`, `audit`, `stress`, `cgroup`, `prlimit` | Mandatory boot authentication, admin provisioned at install time, passwords >= 12 chars (complexity + 90-day expiration), `jambar` elevation, Zero-Trust LAN (`share peer`), ChaCha20-Poly1305 encrypted VFS, CGroup V2, `usercopy`, W^X |
| **Files & VFS** | `ext2`, `vfat`, `fsck`, `mount`, `umount`, `share`, `stat`, `chmod`, `chown`, `quota`, `repquota` | Full R/W Ext2, FAT32/VFAT LFN, WAL journal, 5-pass fsck, NFS/VFS network mounts, multi-user quotas |
| **Multitasking & Userland** | `tasks`, `ps`, `kill`, `jobs`, `fg`, `bg`, `threads`, `smp`, `ldd`, `user`, `wasm`, `pkg`, `as64`, `calc`, `sysbench` | Preemptive scheduler & multi-core SMP, POSIX threads & CPU affinity/migration, ELF64 Dynamic Linker, WASM 1.0 VM, .opk package manager |
| **Editing & Console** | `edit`, `nano`, `kilo`, `leger`, `clear`, `prompt`, `history`, `aliases` | Full-screen **OrbitEdit** (`edit`/`nano`/`kilo`: UTF-8 safe, Undo/Redo, `.bak` backup, `/etc/services.conf` validation), **`leger`** (modal Vim, FR `-f` / EN `-d` dictionaries, `### <domain>` tags, `help leger` tutorial), 16-entry history & **OrbitSense (`Tab`)** |
| **Streams & Redirections** | `grep`, `wc`, `head`, `tail`, `hexdump`, `xxd`, `cat`, `more`, `less` | Pipeline engine `\|`, truncating `>` and appending `>>` redirections, streaming filters |
| **Environment & Scripts** | `export`, `env`, `unset`, `source`, `sh`, `echo` | Dynamic environment variables, `$VAR`/`$?`/`$$` expansion, batch script execution |
| **Hardware & Storage** | `storage`, `ahci`, `nvme`, `disk`, `fdisk`, `partitions`, `drives`, `install` | PCI bus detection, real ATA/AHCI/NVMe 1.4 DMA (`u64` LBA > 2 TiB), 128-entry GPT + CRC32, auto-mount GPT Ext2, bare-metal installer (`install preflight`, `install target --confirm [--ab] [--encrypt]`, `install slot`) & `scripts/install_baremetal.sh` |
| **Telemetry & System** | `sysinfo`, `health`, `diagnose`, `proc`, `resources`, `top`, `watch`, `uptime`, `hwclock`, `service`, `syslog`, `crontab` | CMOS RTC hardware clock (`hwclock`), PID 1 Init Supervisor, RFC 5424 Syslog, 5-field Crontab, real-time operational metrics, overall health, `/proc` and `/sys` inspection |

---

## Major Subsystems

### 1. Virtualization & Lightweight Containers

OrbitOne implements an OS-level isolation engine inspired by Linux containers:
- **PID Namespace**: Process ID virtualization. The first process started in a container receives virtual PID 1.
- **Mount Namespace**: Filesystem root confinement using `chroot` and `pivot_root` primitives.
- **Network Namespace**: Dedicated network stack, virtual IPv4 address allocation, and isolated local loopback interface per instance.
- **OverlayFS / UnionFS**: Transparent layering of a read-only base layer (`lowerdir`) and a writable layer (`upperdir`) under a merged mount point (`merged`), with *Copy-Up* on first write and *Whiteout* masking (`.wh.<name>`).

### 2. VirtIO-GPU 2D Hardware Acceleration

- **OASIS VirtIO 1.0** standard specification over PCI bus (`0x1AF4:0x1050`).
- Split Virtqueue manager (`SplitVirtqueue<N>`) enabling zero-copy DMA command exchanges.
- Support for 2D hardware primitives: `RESOURCE_CREATE_2D`, `RESOURCE_ATTACH_BACKING`, `SET_SCANOUT`, `TRANSFER_TO_HOST_2D`, and `RESOURCE_FLUSH`.
- 32-bit graphics formats: `B8G8R8A8_UNORM`, `B8G8R8X8_UNORM`, `R8G8B8A8_UNORM`.
- Dedicated CLI tool: `gpu status`, `gpu scan`, `gpu res <WxH>`, and built-in self-test `gpu test`.

### 3. Embedded HTTP/1.1 Web Server & Console Browser

- **Native HTTP/1.1 Daemon (`src/httpd.rs`)**: Full support for GET, HEAD, POST verbs, Keep-Alive, Content-Length, Content-Type headers, and standard HTTP status codes.
- **Responsive HTML Dashboard**: Live CPU metrics, memory allocations, active containers, and VFS state.
- **Built-in JSON REST API**: Endpoints `/api/status`, `/api/system`, `/api/containers`, `/api/mounts`, and diagnostic endpoint `/api/echo`.
- **Console Web Client (`src/commands/web.rs`)**: Text-mode browser for scripting and local/remote shell administration (`web get <url>`).

### 4. Resilient Ext2 Storage, WAL Journal & fsck

- Ext2 filesystem driver implemented entirely in `no_std` Rust (read, write, dynamic block and inode allocation).
- **Transactional Write-Ahead Logging (WAL) Journal (`src/journal.rs`)** guaranteeing consistency after unexpected power loss.
- 5-pass consistency check and repair utility **`fsck`** validating superblocks, group descriptors, inode tables, and directory trees.

### 5. ChaCha20-Poly1305 Cryptographic Security & TLS 1.3

- **Authenticated VFS Encryption (`cryptfs`)**: Pure RFC 8439 ChaCha20-Poly1305 AEAD implementation with 26-bit limb arithmetic modulo $2^{130}-5$.
- **TLS 1.3 Record Layer (`src/tls.rs`)**: Cryptographic network framing, RFC 8446 ClientHello negotiation (SNI, Supported Groups x25519), and secure HTTPS transport.
- Ring 3 hardware memory protection: $W \oplus X$ separation, strict `usercopy` pointer validation, and heap overflow canaries.

### 6. High-Definition Audio Subsystem

- **Intel High Definition Audio (HDA) / AC97** controller driver with a 64 KiB circular DMA ring.
- RIFF/WAVE 16-bit stereo 44.1 kHz PCM audio decoder.
- Software stereo mixer (`mixer`) with left/right volume control and logarithmic attenuation.

### 7. VirtIO-Net 1.0 Network Driver & Dual-Stack IPv6

- **VirtIO-Net 1.0 Driver (`src/virtio/net.rs`)**: Modern (0x1AF4:0x1041) and legacy (0x1AF4:0x1000) PCI detection, split RX (queue 0) and TX (queue 1) Virtqueue management, 12-byte OASIS `VirtioNetHdr` header, feature negotiation (`VIRTIO_NET_F_MAC`, `VIRTIO_NET_F_STATUS`, `VIRTIO_NET_F_MTU`).
- **Dual-Stack IPv6 Network Stack (`src/ipv6.rs`)**: RFC 5952 canonical representation with `::` compression, 40-byte RFC 8200 header serialization/deserialization, ICMPv6 checksum calculation and validation with pseudo-header, stateless SLAAC EUI-64 auto-configuration from MAC address.
- **Network Diagnostics & Shell (`virtnet`, `ping6`)**: `virtnet status [--json]`, virtual loopback self-test `virtnet test`, and `ping6` utility for IPv6 connectivity checks.

### 8. FAT32 / VFAT Filesystem & ESP Partitions

- **Native FAT32 / VFAT Driver (`src/fat.rs`)**: BIOS Parameter Block (FAT32 BPB) parsing, FSInfo signature validation (0x41615252, 0x61417272, 0xAA550000), FAT32 cluster chaining, dynamic allocation, and end-of-chain (`EOC = 0x0FFFFFFF`).
- **VFAT Long File Names (LFN)**: UTF-16LE to UTF-8 decoding for files and directories exceeding 8.3 characters, ordered LFN directory entry fragment handling with 8.3 alias checksum verification (`compute_83_checksum`).
- **Formatting & ESP Partitions**: Native `format_fat32` support for preparing EFI System Partitions (`/boot/efi`) and USB drives, recursive directory creation (`mkdir -p`), and file creation (`/EFI/BOOT/BOOTX64.EFI`).
- **Dedicated Shell Command (`vfat` / `fat32`)**: Volume diagnostics `vfat status [--json]`, memory self-test `vfat test`, formatting `vfat format <dev> [label]`, and browsing `vfat ls [path]`.

### 9. Wi-Fi 802.11 Subsystem & WPA2-PSK Negotiation

- **Pure `#![no_std]` IEEE 802.11 Protocol (`src/wifi.rs`)**: 802.11 MAC frame decoding and transmission (Frame Control, Duration, RA/DA, TA/SA, BSSID MAC addresses, Sequence Control), TLV Information Element decoder (SSID, Supported Rates, DS Parameter Set/Channel, TIM, RSN/WPA2 IE).
- **Wireless Cryptography & 4-Way Handshake Negotiation (802.11i)**:
  - Master key PMK derivation via PBKDF2-HMAC-SHA1 ($PMK = \text{PBKDF2}(passphrase, SSID, 4096, 256)$).
  - Session key PTK derivation via PRF-512: extraction of KCK (16 bytes for EAPOL-Key MIC authentication), KEK (16 bytes for GTK encryption), and TK (16 bytes for hardware AES-CCMP encryption).
  - Complete 4-Way Handshake state machine (M1, M2, M3, M4 frames) with SNonce generation and MIC verification.
- **Network Manager & Shell Commands (`wifi`, `wlan`, `80211`)**:
  - Multi-band 2.4 GHz / 5 GHz radio scan with RSSI reporting in dBm (`wifi scan [--json]`).
  - Secure connection with on-the-fly key derivation (`wifi connect <SSID> [password]`), virtual DHCP IP assignment, and clean disconnection (`wifi disconnect`).
  - Built-in self-test `wifi test` validating RFC 3174 SHA-1, RFC 2104 HMAC, PBKDF2, PRF-512 vectors, and EAPOL association.

### 10. WebAssembly Virtual Machine (WASM MVP 1.0) & Micro-Rust Bytecode

- **Pure `#![no_std]` WASM 1.0 Execution Engine (`src/wasm.rs`)**:
  - Full `.wasm` binary decoder (magic signature `\0asm`, version 1, signed and unsigned LEB128 compressed integers, sections 1 to 11).
  - Strongly dynamically typed stack virtual machine (I32, I64, F32, F64) with structured control flow (`block`, `loop`, `if`, `else`, `br`, `br_if`, `return`, `call`).
  - Full 32-bit and 64-bit arithmetic (`i32.add`, `sub`, `mul`, `div_s`, `rem_s`, `shl`, `shr`, relational comparisons).
- **Memory Isolation & Sandboxing**:
  - Paged linear memory in 64 KiB blocks (`WASM_PAGE_SIZE = 65536`) with a hardware cap (`MAX_MEMORY_PAGES = 16`, i.e., 1 MiB max).
  - Strict interception of memory bounds violations (`MemoryOutOfBounds`) and arithmetic traps (`DivisionByZero`).
  - Instruction quota / fuel counter (`DEFAULT_FUEL_LIMIT = 200000`) protecting the kernel against infinite loops.
  - Call stack depth limit (`MAX_CALL_DEPTH = 64`) preventing any kernel stack overflow.
- **Dedicated Shell Command (`wasm`)**:
  - Engine diagnostics: `wasm status [--json]`.
  - Run the built-in Fibonacci module: `wasm demo`.
  - Inspect sections and exports: `wasm info <file.wasm>`.
  - Execute user binaries: `wasm run <file.wasm> [func] [arg]`.
  - Full self-test: `wasm test` validating the stack, structured control flow, linear memory, sandboxing, and fuel quota.

### 11. RFC 1035 / RFC 3596 DNS Resolver & Name Resolution

- **Pure `#![no_std]` DNS Engine (`src/dns.rs`)**:
  - RFC 1035 and RFC 3596 compliant DNS query/response encoding and decoding (A, AAAA, CNAME, PTR, MX, TXT queries).
  - DNS pointer label decompression with strict infinite-loop protection (max depth 8 jumps).
  - In-memory DNS cache with Time-to-Live (TTL) management and ordered FIFO eviction.
  - Static host overrides (`/etc/hosts`) and hot-configurable DNS servers (default 8.8.8.8, 1.1.1.1).
- **Shell Diagnostic Tools (`src/commands/dns.rs`)**:
  - `dns` shell command (with `nslookup` and `dig` aliases):
    - `dns status [--json]`: engine telemetry, active server, statistics, and cached entries.
    - `dns resolve <hostname> [A|AAAA|MX|TXT]`: synchronous domain name resolution.
    - `dns server [ip]`: inspect or switch the primary DNS server.
    - `dns cache` and `dns flush`: inspect and flush the DNS cache.
    - `dns test`: full self-test covering resolution, compression, caching, and RFC validation.

### 12. Native x86-64 Micro-Assembler & ELF64 Generator

- **Pure `#![no_std]` 2-Pass Assembly Engine (`src/assembler.rs`)**:
  - Complete lexical and syntax analyzer with zero external libraries, supporting all 64-bit (`rax` to `r15`), 32-bit, and 8-bit registers.
  - Automatic generation of REX prefixes (`REX.W`, `REX.R`, `REX.B`), ModR/M bytes, and SIB bytes.
  - Encoding of arithmetic, logic, and control-flow instructions: `mov`, `push`, `pop`, `add`, `sub`, `xor`, `cmp`, `jmp`, `je`, `jne`, `call`, `ret`, `syscall`, `int3`, `nop`.
  - 32-bit relative label resolution in pass 2 with undefined symbol detection.
- **ELF64 Executable Packager**:
  - Generation of compliant ELF64 headers (`ELFCLASS64`, `ELFDATA2LSB`, `ET_EXEC`, `EM_X86_64`).
  - Alignment on physical page boundaries (4096 bytes) with strict $W \oplus X$ code segment (`PF_R | PF_X`).
  - Direct validation by the kernel's ELF parser (`crate::elf::parse`).
- **Dedicated Shell Command (`src/commands/as64.rs`)**:
  - `as64 status [--json]`: assembler capabilities and metrics.
  - `as64 demo`: live assembly of a program performing a `sys_write` syscall and displaying the ELF64 hex dump.
  - `as64 build <source.s> <output.elf>`: direct compilation of a source file into a VFS binary executable.
  - `as64 test`: self-test suite validating encoding, REX prefixes, jumps, and ELF64 compliance.

### 13. Userland Application Suite & Official .opk Repository

- **Official Repository Catalog (`src/pkg.rs`)**:
  - Signed application repository `repo.orbitone.org/pkgs/` featuring a catalog of official packages:
    - `calc.opk` (RPN & multi-base arithmetic calculator, v1.0.0).
    - `sysbench.opk` (Synthetic CPU, RAM, VFS, and context-switch benchmark suite, v1.0.0).
    - `editor.opk` (Text-mode micro-editor, v1.0.0).
    - `nettools.opk` (Network diagnostic and ping toolkit, v1.0.0).
  - Automated download and installation via `pkg repo list`, `pkg repo install <app>`, or `pkg install http://...`.
- **Dedicated Userland Applications**:
  - **`calc` Calculator (Command #133)**: Advanced arithmetic evaluation (`+`, `-`, `*`, `/`, `%`, `^`), Reverse Polish Notation (RPN), bitwise operations (`&`, `|`, `^`, `<<`, `>>`), instant decimal, hexadecimal, and binary conversion.
  - **`sysbench` System Benchmark (Command #134)**: Bare-metal performance measurement reporting in MFLOPS / MOps/s (integer math and Sieve of Eratosthenes), memory transfer throughput in MB/s (`memcpy`/`memset`), VFS I/O bandwidth in MB/s, and task context-switch latency.

### 14. Hybrid Bootable Live ISO Generator

- **Standalone Generation Script (`scripts/create_iso.sh`)**:
  - On-the-fly extraction of the 432-byte MBR boot sector from the compiled `bootimage-OrbitOne.bin` binary.
  - Zero-extra-dependency creation of a 5.0 MB `OrbitOne-bootable.iso` image compliant with ISO 9660 + El Torito bootable specification.
  - Dual UEFI and legacy BIOS hybrid MBR boot support.
  - Direct USB deployment via raw copy (`dd if=OrbitOne-bootable.iso of=/dev/sdX bs=4M status=progress`) or direct execution in QEMU (`qemu-system-x86_64 -cdrom OrbitOne-bootable.iso`).

### 15. Unified Declarative Network Configuration & Autonomous Self-Tests

> **Dedicated Guide:** Find the complete step-by-step engineering documentation, 4 ready-to-use deployment profiles, and troubleshooting matrix in the [DNS, DHCP & Samba Network Administration Guide](docs/services-configuration-guide.md).

- **Single Source of Truth (`/etc/services.conf`)**:
  - Centralizes configuration for **DNS** (resolver and local zone), **DHCP** (client or server with IP pool and lease time), and **Samba / SMB2** (NetBIOS machine name, workgroup, and multi-folder shares).
  - Eliminates Linux's historical fragmentation and conflicts (`resolv.conf`, `systemd-resolved`, `smb.conf`, `dhcpd.conf`) and macOS's opacity (`scutil`, `configd`, plists).
- **Preventive Validation, Per-Service Fault Isolation & Hot Atomic Reload (`config` / `services`)**:
  - `config check [file]`: Strict syntax parsing and semantic validation before applying (valid IP ranges, permissions, absolute paths) with precise diagnostics (line + key) and health score (`X/7 valid services`).
  - `config apply [file]` / `config reload`: Instant atomic reload with **Per-Service Fault Isolation** — if one service contains an error (e.g., `[dhcp]`), the other 6 properly configured services (`[dns]`, `[samba]`, `[httpd]`, `[sshd]`, `[ntpd]`, `[nfsd]`) start and apply normally, while only the faulty service is isolated and kept on its last known good configuration.
  - `config status [-f|-e] [--json]`: Unified visual dashboard (also displaying any isolated anomaly) or JSON payload for administration and scripting.
  - `config test`: Autonomous execution of the full in-memory self-test suite (RFC 1035 DNS resolution, DHCP DORA allocation, and SMB2 handshake with `read_only` enforcement).

### 16. Linux Reflex Utility Suite & Observability

- **POSIX & Coreutils Reflex Compatibility (`src/commands/coreutils.rs`)**:
  - **Memory & Hardware**: `free` (physical, cache, and swap report with `-b|-k|-m|-h|-t` options), `lscpu` (architecture, cores, and CPUID flags), `lspci` (full PCI bus and controller enumeration), `lsblk` (storage block tree).
  - **System & Telemetry**: `date` (ISO 8601, RFC 5322, or `+FORMAT` formats), `dmesg` (kernel message ring buffer), `sysctl` (atomic read and write of `/proc/sys` kernel tunables).
  - **Network & DNS**: `ss` (TCP/UDP socket and listener inspection), `host` and `dig` (DNS resolutions and A/AAAA/TXT records).
  - **Files & Text**: `sort` (line sorting), `uniq` (duplicate filtering), `cut` (delimited columns), `diff` (unified file comparison).
  - **Cryptography & Integrity**: `sha256sum`, `sha512sum`, `crc32`, `base64` (RFC 4648).
  - **Processes & Shell**: `killall`, `pkill`, `which`, `type`, `man` (**OrbitOne Live Manual**: ANSI cards adapting to the `prompt` theme, live kernel/network/RBAC context, `man -k` search, `man --try` preview, bilingual `-f`/`-e` and `--json`).
- **Session Management & LAN Security**:
  - `who` (active sessions and LAN connection requests), `last` (connection and attempt history), `peers` (Zero-Trust LAN host approval), `id` and `groups`.

### 17. Modern Text Editor `leger`

- **Vim Modal Core + Modern Ergonomics (`src/leger/`, `src/commands/leger.rs`)**:
  - Full modes: `NORMAL`, `INSERT`, `VISUAL`, `V-LINE`, `COMMAND` (`:`), `SEARCH` (`/`/`?`), `PALETTE` (`Ctrl+P` / `F2`), and `HELP` (`F1` / `:help`).
  - Universal modern shortcuts (`Ctrl+S` save, `Ctrl+Q` quit, `Ctrl+Z`/`Ctrl+Y` 64-level undo/redo, `Ctrl+F` find).
- **Case Transformations (ASCII + French Unicode)**:
  - Uppercase (`Ctrl+U`, `gUU`, `gUw`, `U` in Visual), lowercase (`Ctrl+L`, `guu`, `guw`, `u` in Visual), toggle (`~`), Title Case (`gt`), Sentence Case (`gs`), `:camel`, and `:snake`, with full support for French accented characters (`é↔É`, `è↔È`, `à↔À`, `ç↔Ç`, `œ↔Œ`).
- **Text Colors, Font Families & Themes**:
  - 12 text colors (`F3` / `:color`, including tricolor `senegal`), 7 highlights (`:bg`), bold (`Ctrl+B`/`:bold`), italic (`:italic`), underline (`:underline`), strikethrough (`:strike`), and 9 typographic font families (`F4` / `:font`: `mono`, `serif`, `italic`, `sans`, `script`, `fraktur`, `double`, `wide`, `smallcaps`).
  - Full style persistence in `.lgr` format and ANSI export (`:export ansi <file>`).
  - 5 visual themes (`F5` / `:theme`: `obsidian`, `nord`, `monokai`, `senegal`, `paper`).
- **`LegerSense` IntelliSense Engine & Bilingual Options (`-f` / `-e`)**:
  - Real-time syntax highlighting and IntelliSense for **OrbitOne commands**, **Rust (`.rs`)**, **Python (`.py`)**, **C# (`.cs`)**, **C**, **Shell**, **JSON**, **Conf**, and **Markdown** (with hybrid mode on blank buffers and manual selection `:ft <rust|python|csharp|shell>`).
  - Fuzzy completion popup + Ghost Text accepted with `Tab`, multi-line snippets (`fn`, `trait`, `def`, `@dataclass`, `class`, `record`, `async`, `Console.WriteLine`, etc.), live document symbol indexing, and real-time delimiter diagnostics.
  - Native French/English bilingual support via `leger -f` / `leger -e`, `leger --help -f|-e`, `leger --json [file] [-f|-e]`, and live `:lang fr|en` inside the editor.

### 18. Zero-Trust Web Browser `Oweb` & `Oweb Glass`
- **Oweb Glass (GUI — OrbitOne OS, macOS, Windows, Linux, HarmonyOS NEXT)**: Zero-Trust browser powered by `crates/oweb-core` (TLS 1.3 + X.509 DER, 8 tabs, Split-View `Ctrl+\`, Reader Mode `R`, Inspector `I`, VFS/local quarantine, zero JS/cookies/trackers by default).
  - **On OrbitOne-Glass-LTS**: click the **Globe (`Oweb`)** icon in the Dock or press **`F4`**.
  - **Desktop Downloads (`releases/oweb/`)**:
    - **macOS**: [`OwebGlass-macOS.dmg`](releases/oweb/OwebGlass-macOS.dmg) ([`SHA256SUMS.txt`](releases/oweb/SHA256SUMS.txt)) — open the `.dmg` and drag **Oweb Glass** to *Applications*.
    - **Windows & Linux**: built by the `Oweb Glass Cross-Platform Release` workflow (`oweb-glass-windows-x86_64.exe`, `oweb-glass-linux-x86_64`) and published in [`releases/oweb/`](releases/oweb/) (see [OWEB_GLASS.md](docs/OWEB_GLASS.md)).
- **Obsidian/Glass TUI (`80x24`) & `#![no_std]` HTML Parser**: `oweb [url]` (alias `browse`) renders headings (`h1..h3`), paragraphs, bullets, quotes, code blocks, and numbered links `[1]..[N]` with keyboard navigation (`Tab`, `Enter`, `g` URL bar, `/` search, `b` back, `about:home`, `about:security`).
- **Strict Zero-Trust Posture**: default **Anti-SSRF** guard (blocks loopback, link-local/metadata, and RFC1918 unless `--allow-lan`), **zero JavaScript**, **zero persistent cookies**, remote ANSI escape sanitization, and bounded limits (`256 KiB`, 5 redirects, 128 links).

### 19. Native UEFI GOP, Console Font Zoom (`Ctrl++`/`Ctrl+-`, `font`) & Ext2 Persistence
- **Standalone PE32+ UEFI Bootloader (`BOOTX64.EFI`)**: 32-bpp **UEFI GOP** high-resolution framebuffer, ACPI RSDP handoff, and hybrid BIOS+UEFI ISOs (`OrbitOne-Glass-LTS.iso`, `OrbitOne-Server-LTS.iso`).
- **Live Console Font Zoom**: `Ctrl++` / `Ctrl+-` / `Ctrl+0` and `font [1x|1.5x|2x|3x|+|-|reset]` command with anti-aliased bilinear + `smoothstep` font rendering and Ext2 persistence in `/etc/console_font.conf`.
- **Post-Install Ext2 Persistence & Zero-Trust LAN**: automatic restore of `/home/root/.auth_state` and `/etc/*` from GPT Root Ext2 at boot, write-through sync on password/account changes, cross-OS SMB2 compatibility (Windows 10/11, macOS Finder, Linux), and `PeerAuth` gating with console alerts on SSH (22) and FTP (21).

---

## Guides & Complete Documentation

> [!NOTE]
> **Documentation Anchor:** The site's official documentation is anchored to the stable **`v1.0.0` (LTS)** tag to provide an audited and durable reference baseline, even though the main development branch (`master`) already displays **`v1.2.0`** (including SMEP/SMAP hardening, OrbitSense `Tab` auto-completion, and Obsidian Harmony boot).

| Document | Description |
| :--- | :--- |
| **[System Architecture, Security & UX](docs/en/ARCHITECTURE.md)** | **Domain-based layout (`src/domains.rs`), defense in depth, OrbitGlass terminal rendering (Sixel/TrueColor), and Workspace/SMP roadmap** |
| **[Universal Multi-OS Architecture (EN / FR)](docs/en/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md)** | **Multi-Personality Kernel, `OrbitSandbox`, `OrbitBundle`, and `Windows`/`macOS`/`Linux`/`HarmonyOS` compatibility blueprint ([FR](docs/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md))** |
| **[User Guide & Learning Path](docs/USER_GUIDE.md)** | **15-minute step-by-step walkthrough: Obsidian Harmony boot, OrbitSense `Tab` completion, 5 guided steps, and 30-command cheat sheet** |
| **[OrbitOne vs Linux, macOS & Windows 11](docs/ORBITONE_VS_LINUX_MAC.md)** | **Architectural manifesto, 4-pillar philosophy, 8 technical advantages, and side-by-side comparison matrices** |
| **[Master Book (Complete Reference)](docs/MASTER_BOOK.md)** | Comprehensive 15-volume encyclopedic manual ("Getting Started Guide") |
| **[Network Services & Servers MasterBook (FR / EN)](docs/en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md)** | **Complete Systems & Network Administrator Manual ([FR](docs/ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)): 7 services (`/etc/services.conf`), Samba up to PDC/AD DC, Zero-Trust LAN (`share peer`), and diagnostics** |
| **[Network Services Guide (DNS, DHCP, Samba)](docs/services-configuration-guide.md)** | Declarative `/etc/services.conf` administration, 4 ready-to-use recipes, and diagnostics |
| **[Shell Command Dictionary (204)](docs/reference/command-reference.md)** | Exhaustive reference for syntax, OrbitSense shortcuts, bilingual `-f`/`-e` flags, `--json`, and usage examples |
| **[Development Roadmap](docs/DEVELOPMENT_ROADMAP.md)** | Phase progress and roadmap toward v1.2+ |
| **[Pseudo-Files Reference](docs/reference/pseudo-files.md)** | Mapping of virtual nodes `/dev/*`, `/proc/*`, `/sys/*`, and `/etc/*` |
| **[VFS Architecture](docs/vfs-architecture.md)** | Internal VFS design, catalogs, mounts, and OverlayFS semantics |
| **[System Monitoring Guide](docs/system-monitoring.md)** | Operational procedures, integrity metrics, and network telemetry |
| **[Bare-Metal USB Deployment](DEPLOY_USB_QUICK_START.en.md)** | Step-by-step guide to booting OrbitOne on a physical workstation |
| **[Windows 10/11 Testing & PDC Join Guide (EN / FR)](docs/en/WINDOWS_CLIENT_TESTING_GUIDE.md)** | Step-by-step PowerShell guide ([FR](docs/WINDOWS_CLIENT_TESTING_GUIDE.md)) to test SMB2, Zero-Trust `httpd`, and OrbitOne PDC domain join |
| **[Security Policy (`SECURITY.md`)](SECURITY.md)** | Private vulnerability disclosure, `CODEOWNERS` governance, and Dependabot scanning |
| **[Official Changelog](CHANGELOG.en.md)** | Detailed log of changes per version |

---

## Quality Assurance & Testing

OrbitOne enforces a strict quality assurance policy where every commit must pass 5 automated gates before validation:

```bash
# 1. Formatting and safety invariant checks (100% // SAFETY: and 0 panic! outside tests)
cargo fmt --all -- --check && ./scripts/check_unsafe_docs.sh && python3 ./scripts/check_zero_panic.py

# 2. Run the 706 pure-logic unit tests on the host machine
./scripts/test_lib_unit.sh

# 3. Host coverage ratchet check (786 unit tests)
./scripts/test_host_coverage.sh

# 4. Clippy budget check (0 warnings tolerated)
cargo clippy --locked

# 5. QEMU E2E regression suite (QEMU and bootimage required)
./scripts/test_integration_e2e.sh
```

`cargo test --lib` is not compatible with the global `build-std` of the custom target; always use `./scripts/test_lib_unit.sh`.

### Current Checks and Verification Status (v1.2.0 — 2026-12-01)

| Quality Check | Verified Result |
| :--- | :--- |
| **Kernel build `cargo build --locked --bin OrbitOne`** | **PASS** — 0 errors, 0 warnings |
| **Zero-Panic Gate (`scripts/check_zero_panic.py`)** | **PASS** — No panic-capable constructs outside tests |
| **`unsafe` Documentation (`scripts/check_unsafe_docs.sh`)** | **PASS** — 100% of `unsafe` blocks justified with a `// SAFETY:` comment |
| **Host unit tests (`scripts/test_lib_unit.sh`)** | **PASS** — **786 / 786 passed (100%)** |
| **Multi-Arch QA (`scripts/multi_arch_qa.sh`)** | **PASS** — **AArch64 QEMU `virt` + RISC-V 64 QEMU `virt` (OpenSBI)** |
| **Host coverage ratchet (`scripts/test_host_coverage.sh`)** | **PASS** — **787+ unit tests** (ratchet floor: 787) |
| **Static analysis (`cargo clippy --locked`)** | **PASS** — **0 warnings** (strict CI budget: 0) |
| **Formatting (`cargo fmt --all -- --check`)** | **PASS** — 100% compliant |

---

## Version History

| Version | Major Milestones |
| :--- | :--- |
| **v1.3.0-beta** | **100% Multi-Device Architecture (`x86_64`, `aarch64` QEMU `virt` & RPi4 BCM2711 `kernel8.img`, `riscv64` OpenSBI/Sv39/PLIC), Unified HAL (`src/hal/` + `src/drivers/multi_device.rs`), `CR4.SMEP`/`CR4.SMAP` (`stac`/`clac`) & UEFI `W^X`, `--features minimal-ring0` profile, Ed25519-signed Ring 3 `httpd.opk` microservice, `DynamicTaskTable` (>16 tasks), PSCI/SBI SMP, Audio DMA, IEEE 802.1Qbv TSN, CAN, Wi-Fi HAL, Bluetooth HCI/BLE, Touch, 786 unit tests** |
| **v1.2.0** | **x86-64 hardware hardening (SMEP/SMAP/Guard Pages), `liborbit` C runtime (`strlen`, `strcmp`, `memcpy`, `memset`), Intel PCIe e1000e networking, Wi-Fi WPA3-SAE, Wayland `wl_shm` surfaces, interactive Control Center panel, Ext4 superblock compatibility, host WASI syscalls (`fd_write`, `proc_exit`)** |
| **v1.1.0** | **Linux Coreutils suite (`free`, `lscpu`, `ss`, `sort`, `diff`, etc. - 202 built-in commands), unified declarative configuration `/etc/services.conf` (DNS/DHCP/Samba), Orbit Workspace 3.5 Obsidian Glass UI, bilingual help (`-f`/`-e`), 700 unit tests, 780 host assertions** |
| **v1.0.0 (project milestone)** | NFSv3 server (`nfsd`), VFS sharing (`share`), network and storage tools. SMP is not active; see verification status above. |
| **v0.11.0** | **Sysfs (`/sys`), Unified CGroup V2 (`cgroup` #160), POSIX Resource Limits (`prlimit` #161), RFC 2131/2132 DHCP Server (`dhcpd` #162), RFC 1035 Recursive DNS Server & Proxy Cache (`named` #163), RFC 5905 NTP Daemon (`ntpd` #165), CMOS RTC Hardware Clock (`hwclock` #164), Real-Time Network Analyzer (`tcpdump` #159), 165 Shell Commands, 616 Unit Tests, 680 Host Assertions, 55/55 QEMU E2E** |
| **v0.10.0** | **CIDR Dynamic Routing (`route` #156), Stateful Netfilter Firewall (`iptables` #157), Raw Sockets & Network Detection (`rawsock` #158), RFC 5424 Syslog Logging (`syslog` #154, `logger` #155), 5-Field Crontab Scheduler (`crontab` #153)** |
| **v0.9.0** | **PID 1 Init Supervisor & Runlevels (`service` #150), Multi-User Authentication & Shadow Passwords (`login` #151, `su` #152), POSIX Memory Mapping (`mman` #149), Atomic Signal Masking (`sigmask` #148)** |
| **v0.8.0** | **Scalable POSIX I/O Multiplexing (`poll` #145, `epoll` #146, `select`), Shared Memory (`shm` #147, `/dev/shm`), Named Pipes (`fifo` #144, `mkfifo`)** |
| **v0.7.0** | **PTY Pseudo-Terminals (`pty` #141), Removable Storage Hotplug Manager (`storage` #142), Swap Partition & Virtual Paging (`swap` #143), POSIX Local Sockets AF_UNIX (`unix_socket` #140)** |
| **v0.6.0** | **Native x86-64 UEFI PE32+ & GOP Bootloader (`uefi` #139), `no_std` SSH-2 Server (`ssh` #138), Futex Atomic Primitives (`futex` #137), POSIX Threads & TLS (`thread` #136), PCIe NVMe 1.4 Storage (`nvme` #135)** |
| **v0.5.0** | **RFC 1035 / RFC 3596 DNS Resolver (`dns` #131), x86-64 Micro-Assembler & ELF64 (`as64` #132), Userland .opk Application Suite & Official Repository (`calc` #133, `sysbench` #134, `pkg repo`), Hybrid Bootable Live ISO (`create_iso.sh`)** |
| **v0.4.0** | **VFS Package Manager & Cryptographic Containers (`pkg`), WASM MVP 1.0 Virtual Machine (`wasm` #130), Wi-Fi 802.11 & WPA2-PSK (`wifi` #129), FAT32 / VFAT (`vfat` #128), VirtIO-Net 1.0 & Dual-Stack IPv6 (`virtnet` #127)** |
| **v0.3.x** | ELF64 Dynamic Linker (`ldd`, `dlopen`), TLS 1.3 / HTTPS Client, ChaCha20-Poly1305 CryptFS, Intel HDA / AC97 Audio (`sound`, `playwav`, `mixer`), WAL Journal & 5-pass fsck |
| **v0.2.1** | Multi-Core SMP Scheduler (Work-Stealing), R/W Ext2 Filesystem, BSD Sockets (`liborbit::net`), Multi-User Quotas (`SYS_QUOTACTL`), MBR/GPT Partitions, OrbitGUI 2.0 Compositor |
| **v0.2.0** | Persistent ATA DMA Storage (`/disk`), Intel e1000 Network Controller, DHCP Client with NVRAM Persistence |
| **v0.1.x** | Bootloader, 4-Level Paging, Ring 3 Isolation, `int 0x80` Syscalls, Physical Frame Allocator, Interactive Shell |
| **v1.2.0+** | **OrbitDM** (Direct Zero-Trust Graphical Boot) & **Oweb Glass** (Zero-Trust browser powered by `crates/oweb-core`, TLS 1.3 + X.509 DER, Split-View, Reader Mode, Inspector, cross-platform for Windows, macOS, Linux, and HarmonyOS NEXT) |

---

<div align="center">

**Designed and created by Léger Djiba ([@djibox](https://github.com/djibox))**  
*OrbitOne OS is proprietary freeware (free for personal, educational, and evaluation use) and is NOT an open-source project. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).*

</div>
