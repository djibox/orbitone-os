> **Language:** [Français](../DEVELOPMENT_ROADMAP.md) | **English**

# Development Roadmap - OrbitOne Kernel

**Status:** OrbitOne `v1.3.0-beta` unifies the 100% Rust `#![no_std]` kernel across `x86_64` (`Glass` and `Server`), `aarch64` (QEMU `virt` + Raspberry Pi 4 `BCM2711` `kernel8.img`), and `riscv64` (OpenSBI / Sv39 / PLIC), backed by a unified HAL (`src/hal/` + `src/drivers/multi_device.rs`), `CR4.SMEP`/`CR4.SMAP` (`stac`/`clac`) and UEFI `W^X` hardening, the `--features minimal-ring0` profile, Ed25519-signed Ring 3 microservices (`httpd.opk`, `dnsd.opk`, `sshd.opk`), `DynamicTaskTable` (`>16` tasks), and PSCI/SBI SMP.
**Horizon:** Phase 20 — Universal bare-metal deployment on any physical computer (multi-vendor physical validation, real Wi-Fi firmware/DMA, and real-world Windows 10/11 domain join).


---

## Completed Achievements & Major Milestones

### [OK] PHASE 1: Foundations & Memory (v0.1.x - v0.2.0) — *Completed*
- [x] 4-level x86_64 paging and `usercopy` memory protection bridge with $W \oplus X$.
- [x] Physical frame allocator and dynamic heap allocator `free_list.rs`.
- [x] Ring 3 isolation with GDT segments and TSS `rsp0`.
- [x] Per-process dedicated virtual address space (`CR3` per task).
- [x] ELF64 binary loader and segment validation.
- [x] PCI bus driver and ATA DMA storage controller (`/disk`).
- [x] Intel e1000 Ethernet network driver with static DMA rings.
- [x] IPv4, ARP, ICMP Echo (`ping`) network stack, automatic DHCP client with NVRAM persistence.

### [OK] PHASE 2: Preemptive Multitasking & BSD Sockets (v0.2.1-enterprise) — *Completed*
- [x] **Preemptive Scheduler & SMP:** task switching on the BSP and secondary processor (AP) startup with multi-core runqueues, affinity, and cross-core migration.
- [x] **BSD Sockets & `liborbit::net` SDK:** `SYS_SOCKET`, `SYS_BIND`, `SYS_CONNECT`, `SYS_SEND`, `SYS_RECV`, `SYS_CLOSE` primitives.
- [x] **Network VFS Telemetry:** `/proc/net/tcp`, `/proc/net/udp`, `/proc/net/dev` nodes.
- [x] **Multi-User Quota System:** `SYS_QUOTACTL = 42` syscall, block/inode accounting, soft/hard thresholds, `quota`/`repquota` commands.
- [x] **Full Ext2 Filesystem:** read/write driver with dynamic block/inode allocation.
- [x] **MBR & GPT Partitions:** automatic decoding and creation of `/dev/disk0p1`..`/dev/disk0p4` nodes.
- [x] **Dynamic Mount Table:** `/proc/mounts` mount points, `mount`/`umount` commands.
- [x] **Advanced Virtual Memory Management:** `SYS_MMAP = 30` and `SYS_MUNMAP = 31` syscalls.
- [x] **Text Editor & Terminal:** interactive `edit` / `nano` editor with multi-line buffer.
- [x] **OrbitGUI 2.0 Graphics Subsystem:** dual-backend BGA TrueColor framebuffer and bare-metal TUI.
- [x] **AArch64 Multi-Platform Architecture:** 4-level MMU, GICv2/v3, Generic Timer, PL011, PSCI.
- [x] **117 Shell Commands & 47 POSIX Syscalls:** `|` pipeline engine, `&`/`jobs`/`fg`/`bg` job control, `pipe2`/`dup2` pipes, `sigaction`/`sigreturn` signals, dynamic `$VAR` expansion, `source`/`sh` scripts, 496-unit-test suite passing at 100%.

---

## Next Milestones Toward v0.3 & v1.0

### PHASE 3: Advanced POSIX Substrate, Cryptographic Security & Audio (v0.2.2 / v0.3.x) — *Completed*
- [x] **POSIX Signals & Job Control (`sigaction`, `sigreturn`, `kill`, `jobs`, `fg`, `bg`):** asynchronous signal delivery to Ring 3 contexts and shell background job manager.
- [x] **Dynamic Runtime Loader & Linker (`ldd`, `dlopen`, `dlsym`, `dlclose`):** `ET_DYN` support, `PT_DYNAMIC` segments, `DT_NEEDED`, `DT_RELA` tags, `R_X86_64_RELATIVE` relocations, `SYS_DLOPEN=43`, `SYS_DLSYM=44`.
- [x] **VFS Authenticated Encryption & Anti-Bitrot (`cryptfs`):** pure `no_std` RFC 8439 ChaCha20-Poly1305 AEAD, 128-bit Poly1305 MAC, and Merkle-CRC32 checksums.
- [x] **High-Definition Audio Controller (Intel HDA / AC97) & PC Speaker (`sound`, `playwav`, `mixer`):** 64 KiB circular DMA ring, RIFF/WAVE decoder, `/dev/dsp` and `/dev/audio` devices, `SYS_AUDIO_WRITE=45`.
- [x] **VFS Resilience & Ext2 Repair:** transactional WAL journal (`src/journal.rs`), boot crash recovery, 5-pass `fsck` consistency tool (#115).
- [x] **TLS 1.3 Protocol & HTTPS Client (`src/tls.rs`, `fetch --https`):** Record Layer framing, RFC 8446 ClientHello (SNI, Supported Versions 0x0304, Supported Groups x25519), ApplicationData encapsulation.
- [x] **Headless QEMU E2E Harness (`scripts/test_integration_e2e.sh`):** automated end-to-end validation in continuous integration.

### PHASE 4: Virtualization & Containers (v0.4.0) — *Completed*
- [x] **Namespaces & Lightweight Containers:** PID isolation (virtual PID 1 per container, isolated process hierarchy), Mount (`chroot` / `pivot_root` with confinement under virtual root), and Network (UTS hostname isolation, virtual IPv4 addresses, and dedicated loopback).
- [x] **Union / Stacked Filesystem (`overlayfs`):** stacked mount layers (*OverlayFS*), automatic copy-up on modification, masking via whiteout markers (`.wh.<name>`), merged view (`merged`) integrated into the VFS.
- [x] **Isolation Syscalls & Userland:** `SYS_UNSHARE` (47), `SYS_SETNS` (48), `SYS_PIVOT_ROOT` (49) syscalls, `CLONE_NEWPID`, `CLONE_NEWNS`, `CLONE_NEWNET`, `CLONE_NEWUTS` flags, `liborbit` wrappers.
- [x] **Shell Commands & CLI Tools:** `container` (#120) for full lifecycle (create, start, stop, rm, inspect, test), `overlayfs` (#121) for stacked layer management.

### PHASE 5: Production & Full OS (v0.5.0) — *Completed*
- [x] **Minimal Web Browser & Embedded Web Server:** native embedded HTTP/1.1 web server (`httpd` #122), real-time HTML dashboard, JSON REST API (`/api/status`, `/api/system`, `/api/containers`, `/api/mounts`), and console web client (`web` #123).
- [x] **VirtIO-GPU 2D Graphics Acceleration Driver:** PCI discovery (0x1AF4:0x1050), OASIS VirtIO 1.0 protocol, split virtqueues, 2D resource creation, scanout framebuffer, and `gpu` shell command (#124).
- [x] **USB xHCI Host Controller & HID Devices:** universal PCI discovery (0x0C:0x03:0x30), command and event TRB rings, generic USB manager, Boot HID protocol decoder (keyboard and mouse), and `usb` shell command (#125).
- [x] **Autonomous Bare-Metal Installation (`install target` & `install test`):** SATA AHCI and ATA (Primary Master/Slave) disk detection, `--confirm` safety guard and active boot disk protection, Protective MBR + GPT table writing, FAT32 formatting of the EFI System Partition (`/EFI/BOOT/BOOTX64.EFI`, `/EFI/BOOT/STARTUP.NSH`, `/ORBITONE.CFG`), and Ext2 formatting of the root partition with full deployment of the FHS hierarchy and system files (`/etc/passwd`, `/etc/shadow`, `/etc/roles`, `/etc/fstab`, `/etc/os-release`).
- [x] **POSIX Fork / Copy-on-Write & Waitpid Primitives (#126):** fine-grained page table duplication, CoW bit in x86-64 PTEs, physical frame refcount manager, `#PF` interception, parent-child isolation and synchronization with `WNOHANG`.
- [x] **VirtIO-Net 1.0 Network Driver & Dual-Stack IPv6 (#127):** modern OASIS VirtIO 1.0 virtualized network acceleration, RX/TX split virtqueues, `VirtioNetHdr` header, PCI feature negotiation, RFC 8200 Dual-Stack IPv6 stack, RFC 5952 canonical formatting, SLAAC EUI-64 link-local address generation, ICMPv6 checksums with pseudo-header, and `virtnet` / `ping6` shell commands.
- [x] **FAT32 / VFAT Filesystem & ESP Mounting (#128):** pure `#![no_std]` FAT32 driver with BPB decoding, FSInfo tracking, FAT32 chaining, VFAT LFN long filename support (UTF-16LE to UTF-8), native `format_fat32` formatting, `/EFI/BOOT/` hierarchy, and `vfat` / `fat32` shell command.
- [x] **Wi-Fi Hardware Support & WPA2 Negotiation (#129):** IEEE 802.11 MAC frame and IE decoding, SHA-1, HMAC-SHA1, PBKDF2, PRF-512 cryptography, WPA2-PSK 4-Way Handshake negotiation (EAPOL-Key M1..M4), PTK derivation (KCK, KEK, TK), and `wifi` / `wlan` shell commands.
- [x] **WebAssembly Virtual Machine (WASM MVP 1.0) & Micro-Rust Bytecode (#130):** pure `#![no_std]` WASM 1.0 execution engine, binary decoder (`\0asm`, sections 1..11, LEB128), evaluation stack, structured control flow (block, loop, if, br, call), 64 KiB paged linear memory with airtight sandbox, fuel quotas (200k steps), and `wasm` shell command.
- [x] **VFS Package Manager & Cryptographic Containers (.opk) (#131):** pure `#![no_std]` package engine validated by ChaCha20-Poly1305 AEAD (RFC 8439) with 256-bit key, strict rejection of tampered archives (anti-tamper), VFS integration (`/usr/bin`, `/bin`, `/etc`, `/tmp`), atomic extraction and uninstallation, `pkg` shell command.
- [x] **RFC 1035 / RFC 3596 DNS Resolver & Hostname Resolution (#131):** pure `#![no_std]` DNS resolution engine, QNAME wire format, recursive queries RD=1, pointer decompression with anti-loop guard, A, AAAA, CNAME, PTR, MX, TXT record types, in-memory TTL cache, `dns` / `nslookup` / `dig` command.
- [x] **Native x86-64 Micro-Assembler & ELF64 Executable Generator (#132):** two-pass `#![no_std]` assembler, 64-bit registers (rax..r15), REX prefix, ModR/M encoding, arithmetic/logic, jumps/calls with labels, syscalls, standalone `ET_EXEC` ELF64 binary compliant with kernel W^X standards, `as64` / `asm` / `as` command.
- [x] **Userland Application Suite & Official .opk Repository (#133 / #134):** official online repository (`calc.opk`, `sysbench.opk`, `editor.opk`, `nettools.opk`), remote download and installation via HTTP/repo URL (`pkg fetch`, `pkg install http://...`), scientific calculator `calc` (#133), system benchmark suite `sysbench` (#134).
- [x] **Hybrid Live ISO Generator (UEFI + BIOS / USB Drive):** standalone `scripts/create_iso.sh` script extracting the MBR boot stub and creating a universal hybrid El Torito ISO image (`OrbitOne-bootable.iso` 5.0M, `OrbitOne-bootable-release.iso` 3.0M), 134 commands, 563 unit tests, 619 assertions, 24/24 QEMU E2E checks.

### PHASE 6: The 3 Major Functional Pillars Toward OrbitOne OS v1.0 — *Completed*
- [x] **Workstream 1: Native TLS 1.3 Server for `httpd` (Inbound HTTPS with certificates):** RFC 8446 compliant server-side TLS 1.3 session termination, Curve25519 x25519, ChaCha20-Poly1305 AEAD, HKDF-SHA256, `httpd start 8443 --tls`.
- [x] **Workstream 2: Interactive Windowed Graphical Interface (Window Manager #135 `wm`):** full multi-tasking window manager with drag-and-drop, VirtIO-GPU 2D, hardware/software cursor, double-buffering.
- [x] **Workstream 3: Minimal Self-Hosted C Compiler (`cc` #136):** pure `#![no_std]` Ring 3 C micro-compiler, compilation to native assembly and executable ELF64 packaging.

### PHASE 7: The 5 Major Options Toward OrbitOne OS v1.0 — *Completed*
- [x] **Option 1: Native Graphical Applications for the Window Manager (`wm term`, `wm view`, `wm edit`):**
  - Dedicated windows for interactive terminal emulator, 24-bit image viewer, and text editor with line numbering.
  - `wm term [title]`, `wm view [path]`, `wm edit [path]` commands and 10-step self-test suite.
- [x] **Option 2: High-Performance PCIe NVMe 1.4 Storage Driver (`src/nvme.rs`, `nvme` #137):**
  - PCI discovery, MMIO registers, admin and I/O queues (64B SQE / 16B CQE).
  - Identify Controller/Namespace, Read/Write/Flush commands, `/dev/nvme0n1` BlockDevice, and `nvme` CLI tool.
- [x] **Option 3: POSIX Multithreading & Fast Futex Synchronization (`src/thread.rs`, `src/futex.rs`, `threads`/`futex` #138):**
  - Futex subsystem (`FUTEX_WAIT`, `FUTEX_WAKE`, `FUTEX_REQUEUE`, `FUTEX_CMP_REQUEUE`).
  - POSIX Thread Manager & TLS (`sys_arch_prctl` IA32_FS_BASE/GS_BASE).
  - New system calls Syscall #53 (`SYS_CLONE`), #54 (`SYS_ARCH_PRCTL`), #55 (`SYS_FUTEX`).
- [x] **Option 4: Pure `#![no_std]` Embedded Secure SSH-2 Server (`src/ssh.rs`, `sshd` #139):**
  - Complete RFC 4253 / RFC 8731 implementation with `curve25519-sha256` key exchange, session key derivation, and remote shell command execution.
- [x] **Option 5: C Preprocessor & Self-Hosted Compiler Enhancements (`src/cc.rs`):**
  - Full preprocessor (`#define`, `#include <stdio.h>/<stdlib.h>/<orbit.h>`, `#ifdef`/`#ifndef`/`#else`/`#endif`).
  - Support for function prototypes, `(void)` parameters, structs, and standard C library stubs (`malloc`, `free`, `puts`, `putchar`).

### PHASE 8: User Threads, Multi-Core SMP, Ring 3 C Pipeline & Native UEFI Bootloader (v0.8.0) — *Completed*
- [x] **Step 1: E2E Validation & Full Headless QEMU Tests (`scripts/test_integration_e2e.sh`):**
  - Integration of `nvme test`, `threads test`, `futex test`, `sshd test`, and `uefi test` into the automated headless harness.
  - Full validation of 31/31 E2E markers with zero regressions.
- [x] **Step 2: AP Startup and SMP Scheduling (`src/arch/x86_64/acpi.rs`, `src/arch/x86_64/smp.rs`, `src/arch/x86_64/apic.rs`, `src/arch/x86_64/gdt.rs`, `src/thread.rs`):**
  - ACPI MADT (`APIC`) discovery of logical processors and Local APIC MMIO address.
  - Hardware trampoline 16-bit Real Mode -> 32-bit Protected Mode -> 64-bit Long Mode at `0x8000` with executable identity page table, `INIT-SIPI-SIPI` sequence, per-core kernel stacks and GDT/TSS/IST (`init_ap`), periodic Local APIC timer (`0xFD`), and rescheduling IPI (`0xFE`).
  - Multi-core scheduling, CPU affinity (`SYS_SCHED_SETAFFINITY` #56, `SYS_SCHED_GETAFFINITY` #57), and cross-core migration (`threads migrate`, `smp`) validated under multi-vCPU QEMU (`-smp 4`).
- [x] **Step 3: Full Userland C Development Toolchain (`src/vfs_catalog.rs`, `src/cc.rs`, `src/commands/cc.rs`):**
  - Standard `/usr/include/` inclusion in the VFS (`stdio.h`, `stdlib.h`, `orbit.h`, `unistd.h`).
  - Resolution of `#include <...>` directives in the VFS.
  - `cc run <source.c>` subcommand for direct compilation to ELF64 binary and immediate Ring 3 execution.
- [x] **Step 4: Bootloader Enhancement & Native x86_64 UEFI Boot (`src/uefi.rs`, `src/commands/uefi.rs`, `scripts/create_iso.sh`):**
  - PE32+ specification for x86-64 EFI application with `IMAGE_SUBSYSTEM_EFI_APPLICATION` (10) subsystem.
  - `BOOTX64.EFI` executable generator and GOP (`Graphics Output Protocol`) structures.
  - `uefi` shell command (#141): `uefi status`, `uefi test`, `uefi gop`, `uefi build-esp`.
  - Universal hybrid ISO image bootable in Dual BIOS El Torito + UEFI GPT ESP (`efiboot.img`).

### [OK] PHASE 9: Advanced VFS Persistence, AF_UNIX Local Sockets, Extended Virtual Memory (Swap), Hotplug & PTY (v0.9.0) — *Completed*
- [x] **VFS Snapshot Format v3 & CRC Padding Fix (`src/persistence.rs`):**
  - `SnapshotHeader` v3 specification with `data_len` field for exact CRC32 calculation (eliminating corruptions caused by 64-byte ramdisk padding).
  - Double-boot persistence validated on physical ATA `/disk` storage and `/home` user directory.
- [x] **Shell Session & Persistent History (`src/console.rs`, `src/line_editor.rs`, `src/commands/help.rs`, `src/commands/system.rs`, `src/main.rs`):**
  - Automatic saving of shell history to `/home/root/.history` on `shutdown` / `reboot`.
  - Automatic reloading of history at boot.
  - New shell options: `history -c` (clear), `history -w` (manual write), `history -r` (reload).
  - Ordered startup execution of system script `/etc/rc.local` followed by user script `/home/root/.profile`.
- [x] **POSIX AF_UNIX Local Sockets / Stream IPC (`src/unix_socket.rs`, `src/commands/unixsock.rs`):**
  - Support for UNIX domain addresses (`AF_UNIX` / `AF_LOCAL`) with VFS file bindings (`/tmp/socket.sock`).
  - `socketpair(AF_UNIX, SOCK_STREAM, 0, fds)` primitives for high-performance bidirectional inter-process communication.
  - `SYS_SOCKETPAIR = 58` syscall, `FdTable` integration (`DescriptorKind::SocketUnix`), and `unixsock` shell command (Command #142).
- [x] **Swap Space & Virtual Paging on Raw Partition (`src/swap.rs`, `src/commands/swap.rs`):**
  - Formatting and validation of standard `SWAPSPACE2` header (offset 4086 of the first page).
  - Management of 4096-byte swap slots (8 sectors of 512B) on raw ATA / NVMe partition.
  - LRU (Least Recently Used) eviction algorithm freeing physical frames under memory pressure.
  - Transparent on-demand reload (swap-in) integrated into the page fault handler (`#PF`).
  - `swap` shell command (#143) with `status`, `on`, `off`, `evict`, `test` subcommands and `--json` support.
- [x] **Mount & Storage Hotplug Manager (`src/storage.rs`):**
  - Dynamic detection of removable devices (xHCI class 0x08 USB mass-storage drives, secondary ATA disks).
  - Automatic mounting under `/media/<device>` via `crate::fs::mount` and `[storage-hotplug]` event notifications.
  - Circular hotplug event log (Plug, Unplug, Mount, Umount) and auto-mount policy manager.
  - Extended `storage` shell command with `status`, `inventory`, `devices`, `hotplug`, `mount`, `umount`, `rescan`, `automount`, `test` subcommands and `--json` support.
  - Suite of 591 unit tests and 34/34 E2E checks validated in continuous integration.
- [x] **PTY Pseudo-Terminals (`/dev/ptmx`, `/dev/pts/`) & `termios` Line Control (`src/pty.rs`, `src/commands/pty.rs`):**
  - POSIX.1-2008 / IEEE Std 1003.1 compliant Master/Slave architecture for interactive SSH sessions, scripts, and GUI terminal emulators (`wm term`).
  - Complete line discipline with canonical (`ICANON`, backspace `VERASE`, kill `VKILL`, `VEOF`), raw (`RAW`), automatic echo (`ECHO`), interrupt signals (`ISIG`, `VINTR` Ctrl+C -> `SIGINT`, `VQUIT` Ctrl+\ -> `SIGQUIT`), and window geometry `WinSize` (`TIOCGWINSZ`).
  - `/dev/ptmx` multiplexer node, dynamic `/dev/pts/<id>` slave node subsystem in `devfs`, and `PtyMaster`/`PtySlave` descriptors in `FdTable`.
  - POSIX `SYS_OPENPT = 59` syscall, routing in `sys_read`, `sys_write`, `sys_close`, `sys_open`, and `sys_dup2`.
  - `pty` shell command (#144) with `status`, `list`, `create`, `close`, `write`, `read`, `termios`, `winsize`, `test` and `--json` support.
  - Suite of 594 unit tests and 35/35 E2E checks validated in continuous integration.

### PHASE 10: Interactive SSH Daemon, Advanced POSIX IPC (FIFOs, SHM) & I/O Multiplexing (poll / select) (v0.10.0) — *Completed*
- [x] **Option 1: Real Network SSH Daemon with Interactive Remote Shell (`src/ssh.rs`):**
  - Transparent bidirectional wiring to the master and slave PTY subsystem.
  - Interactive welcome banner emitted upon PTY allocation (`=== Welcome to OrbitOne Secure Shell ===`).
  - Canonical execution loop (`\n`/`\r`) processing native shell commands (`help`, `sysinfo`, `whoami`, `version`, `uname`, `status`, `exit`).
  - Real-time rendering of command prompts (`root@orbitone:~# `) and routing of output to the remote SSH client.
- [x] **Option 2: Complete POSIX IPC Primitives — Named Pipes (FIFOs) & Shared Memory (`src/fifo.rs`, `src/shm.rs`, `src/commands/mkfifo.rs`, `src/commands/shm.rs`):**
  - **Named Pipes (`mkfifo`):** 4096-byte circular queues associated with VFS paths, non-blocking synchronization, `EPIPE` handling, `FifoReader`/`FifoWriter` descriptors in `FdTable`, `SYS_MKFIFO = 61` syscall, `mkfifo` shell command (#145).
  - **POSIX Shared Memory (`/dev/shm`, `shm_open`):** named memory segments with dynamic size management (`truncate`), reentrant atomic I/O (`read_at`, `write_at`), `Shm` descriptor in `FdTable`, `SYS_SHM_OPEN = 62` and `SYS_SHM_UNLINK = 63` syscalls, `shm` shell command (#146).
- [x] **Option 3: Event-Driven POSIX I/O Multiplexing (`src/poll.rs`, `src/commands/poll.rs`, `src/syscall.rs`):**
  - Complete implementation of `poll(2)` and `select(2)` for all kernel descriptors (network sockets, AF_UNIX, master/slave PTYs, anonymous and named FIFO pipes, SHM files).
  - POSIX event masks (`POLLIN`, `POLLOUT`, `POLLPRI`, `POLLERR`, `POLLHUP`, `POLLNVAL`).
  - POSIX `SYS_POLL = 46` and `SYS_SELECT = 60` syscalls.
  - `poll` shell command (#147) with detailed metrics and complete `poll test` self-test.
  - Coverage: 597 unit tests passed, 660 host assertions, and 38/38 QEMU E2E checks passed.
- [x] **Option 4: O(1) Scalable Event Multiplexing `epoll` (`src/epoll.rs`, `src/commands/epoll.rs`, `src/syscall.rs`):**
  - High-performance $O(1)$ event waiting mechanism (`EpollManager`, `EpollInstance`).
  - Level-Triggered and Edge-Triggered (`EPOLLET`) modes, `EPOLLONESHOT`, descriptor closure handling.
  - POSIX / Linux syscalls: `SYS_EPOLL_CREATE = 64`, `SYS_EPOLL_CTL = 65`, `SYS_EPOLL_WAIT = 66`.
  - `epoll` shell command (#148) with complete `epoll test` self-test.
- [x] **Option 5: POSIX Signal Masking & Atomic Synchronization (`src/sigmask.rs`, `src/commands/sigmask.rs`, `src/syscall.rs`):**
  - Per-task signal mask control (`sigprocmask`) and pending signal management (`sigpending`, `sigsuspend`).
  - Absolute protection of unmaskable signals `SIGKILL` and `SIGSTOP`.
  - POSIX syscalls: `SYS_RT_SIGPROCMASK = 67`, `SYS_RT_SIGPENDING = 68`, `SYS_RT_SIGSUSPEND = 69`.
  - `sigmask` shell command (#149) with complete `sigmask test` self-test.
- [x] **Option 6: Full VFS Shared Memory Mapping (`mmap MAP_SHARED` & `msync`) (`src/mman.rs`, `src/commands/mman.rs`, `src/syscall.rs`):**
  - Multi-process mapped virtual memory manager supporting `MAP_SHARED`, `MAP_PRIVATE`, `MAP_ANONYMOUS`.
  - Resolution and binding with `/dev/shm` segments and VFS files for zero-copy communication.
  - Memory-to-storage synchronization: `msync` primitive (`MS_SYNC`, `MS_ASYNC`).
  - POSIX `SYS_MSYNC = 70` syscall, integration with `SYS_MMAP` and `SYS_MUNMAP`.
  - `mmap` shell command (#150, alias `msync`) with complete `mmap test` self-test.
  - Full validation: 600 unit tests, 663 host assertions, and 41/41 QEMU E2E checks validated.

### PHASE 11: PID 1 Service Supervisor, Runlevels & Multi-User PAM Security (v0.10.0) — *Completed*
- [x] **Step A: Service Supervisor & Init PID 1 (`src/init.rs`, `src/commands/service.rs`, `src/main.rs`):**
  - System daemon supervision engine `InitSupervisor` (`INIT_SUPERVISOR`) managing runlevels 1 (Single-User), 2 (Multi-User), 3 (Server), 4 (Graphical).
  - Ordered management of services (`httpd`, `sshd`, `dns`, `storage`, `swap`, `wm`).
  - Automatic restart (*respawn*) on crash or abnormal exit in `tick()`.
  - `service` shell command (#151, alias `systemctl`) with `--json` support and `service test` self-test.
- [x] **Step B: Multi-User Authentication, RBAC & VFS Persistence (`src/auth.rs`, `src/commands/login.rs`, `src/commands/su.rs`, `src/commands/accounts.rs`, `src/syscall.rs`, `src/main.rs`):**
  - PAM, RBAC, and user account security manager (`AuthManager`, `AUTH_MANAGER`).
  - Dynamic VFS files `/etc/passwd` (mode `0644`), `/etc/shadow` (mode `0600` restricted to `root`), `/etc/roles` (mode `0644`), and disk/NVRAM persistence via `/home/root/.auth_state` (mode `0600`) automatically restored at boot.
  - Salted cryptographic hashing PBKDF2-HMAC-SHA256 (`$orbit$pbkdf2-sha256$4096$salt$hash`) with zero external dependencies.
  - Bootstrap accounts: `root` (UID 0), `orbit` (UID 1000), `guest` (UID 1001).
  - Implemented POSIX syscalls: `SYS_GETUID = 71`, `SYS_GETGID = 72`, `SYS_SETUID = 73`, `SYS_SETGID = 74`.
  - Shell commands: `login` (#152, alias `whoami`), `su` (#153, alias `sudo`, `passwd`), `users`, and `roles`.
- [x] **Step C: Periodic Cron Task System (`src/cron.rs`, `src/commands/cron.rs`, `src/init.rs`, `src/main.rs`):**
  - Standard 5-field Crontab engine (`CronSchedule`, `CronField`) with wildcards, steps (`*/15`), lists, and ranges.
  - `CronManager` (`CRON_MANAGER`) manager, automatic command dispatch every minute and execution counting.
  - System daemon `cron` registered in `InitSupervisor` (MultiUser) and default system tasks.
  - `crontab` shell command (#154, alias `cron`) with `--json` support and `crontab test` self-test.
- [x] **Step D: Unified System Logging Daemon Syslog RFC 5424 (`src/syslog.rs`, `src/commands/logger.rs`, `src/commands/syslog.rs`, `src/syscall.rs`, `src/init.rs`, `src/main.rs`):**
  - Unified logging engine compliant with RFC 5424 / RFC 3164 with 8 severities and multiple facilities.
  - Reentrant ring buffer (512 entries) with unified system timestamps and persistence.
  - System daemon `syslogd` supervised by `InitSupervisor` (SingleUser).
  - POSIX / Linux syscall `SYS_SYSLOG = 75` (`sys_syslog`).
  - Shell commands: `logger` (#155) and `syslog` (#156, aliases `dmesg`, `journalctl`).
  - Full validation: 604 unit tests, 667 host assertions, and 45/45 QEMU E2E checks validated.

### PHASE 12: Dynamic Routing Table & Netfilter Packet-Filtering Firewall (v0.10.1 / Toward v1.0) — *Completed*
- [x] **Step A: Dynamic IP Routing Table & Longest-Prefix Match (`src/route.rs`, `src/commands/net.rs`):**
  - Dynamic IPv4 routing table (`RoutingTable`, `RouteEntry`) with Longest-Prefix Match (LPM) resolution.
  - Support for host routes (`/32`), arbitrary CIDR subnets (`/24`, `/16`, etc.), and default gateway (`0.0.0.0/0`).
  - Routing metrics for deterministic resolution on prefix ties.
  - Extension of `route` shell command: `route` (table display with Flags `U`/`G`/`H`, Netmask, Gateway, Iface, Metric), `route add [-net|-host] <dest/cidr> [gw <gw>] [dev <iface>] [metric <n>]`, `route del [-net|-host] <dest/cidr>`, and `route test` self-test.
- [x] **Step B: Netfilter Packet-Filtering Firewall & iptables (`src/firewall.rs`, `src/commands/iptables.rs`):**
  - Linux Netfilter-inspired packet-filtering engine with three main chains: `INPUT`, `OUTPUT`, `FORWARD`.
  - Configurable default policies per chain (`ACCEPT`, `DROP`).
  - Inspection rule targets: `ACCEPT`, `DROP`, `REJECT` (with error response), `LOG` (direct integration with `syslog`).
  - Fine-grained matching criteria: protocol (`tcp`, `udp`, `icmp`, `all`), source/destination CIDR ranges, source/destination ports, input (`-i`) and output (`-o`) network interfaces.
  - Per-rule and per-chain packet and byte counters.
  - `iptables` shell command (Command #157, alias `firewall`): `-L` (listing with counters), `-P <chain> <target>` (default policy), `-F [chain]` (flush), `-D <chain> <rule_num>` (deletion), `-A <chain> [matchers...] -j <target>` (append), `status [--json]`, and `iptables test` self-test.
- [x] **Step C: POSIX Raw Sockets & Network Inspection (`AF_PACKET` / `SOCK_RAW`) (`src/raw_socket.rs`, `src/commands/rawsock.rs`, `src/syscall.rs`, `src/fdtable.rs`):**
  - Support for `AF_PACKET` (17) and `AF_INET` (2) domains with `SOCK_RAW` (3) type.
  - Dedicated VFS descriptor `DescriptorKind::SocketRaw { raw_sock_id }` integrated into `FdTable`.
  - POSIX primitives `sys_socket`, `sys_bind`, `sys_read`, `sys_write`, `sys_sendto`, `sys_recvfrom`, `sys_close`.
  - Full integration with event-driven I/O multiplexing `poll` and `epoll` (`POLLIN`, `POLLOUT`).
  - Fine-grained filtering by interface (`eth0`, `virtnet0`, `lo`) and by protocol (`ETH_P_ALL`, `ETH_P_IP`, `ETH_P_ARP`, etc.).
  - Circular receive queue (16 packets) with FIFO eviction under saturation and real-time statistics.
  - `rawsock` shell command (Command #158, alias `sockraw`): `status [--json]`, `create`, `bind`, `send`, `recv`, `close`, and `rawsock test` self-test.
  - Full validation: 608 unit tests, 671 host assertions, and 48/48 QEMU E2E checks validated.
- [x] **Step D: Network Traffic Analyzer & Real-Time Packet Capture (`tcpdump` / `snoop`) (`src/commands/tcpdump.rs`):**
  - Real-time packet sniffer leveraging `AF_PACKET` / `SOCK_RAW` raw sockets.
  - Complete decoder for Ethernet frames (MAC addresses, EtherType), ARP (requests/replies), IPv4 (addresses, protocol, TTL, length), ICMP (Echo Request/Reply), TCP (source/destination ports, sequence and acknowledgment numbers, SYN/ACK/FIN/RST/PSH/URG flags), and UDP (ports, DNS detection).
  - Standard tcpdump/wireshark hexadecimal and ASCII dump display mode (`-X`).
  - Real-time dynamic filters: by protocol (`arp`, `ip`, `icmp`, `tcp`, `udp`), by port (`port <N>`), by IP address (`host <ip>`), and by interface (`-i <iface>`).
  - `tcpdump` shell command (Command #159, alias `snoop`): `-i`, `-c`, `-X`, `-v`, `-n` options, `status [--json]` and `test` subcommands.
  - Full validation: 608 unit tests, 672 host assertions, and 49/49 QEMU E2E checks validated.

### PHASE 13: Unified CGroup V2 Controller, Sysfs (/sys) & POSIX prlimit Resource Limits (v0.11.0) — *Completed*
- [x] **Step A: Unified CGroup V2 Controller (`src/cgroup.rs`, `src/commands/cgroup.rs`):**
  - Hierarchical CGroup V2 engine with `CGroupManager` (`CGROUP_MANAGER`) manager.
  - Group tree with CFS CPU (`cpu.max`, `cpu.weight`), Memory (`memory.max`, `memory.current`), and PIDs (`pids.max`, `pids.current`) controllers.
  - Task (`cgroup.procs`) and thread (`cgroup.threads`) migration and association.
  - `cgroup` shell command (#160, alias `cgroups`): `cgroup list [--json]`, `cgroup create`, `cgroup set`, `cgroup add`, `cgroup rm`, and `cgroup test` self-test.
- [x] **Step B: Sysfs Virtual Filesystem (`/sys`) & Procfs (`/proc/<pid>/`) (`src/sysfs.rs`, `src/procfs.rs`, `src/fs.rs`):**
  - `/sys` virtual filesystem with `/sys/kernel/`, `/sys/class/net/`, `/sys/class/block/`, `/sys/devices/system/cpu/`, `/sys/fs/cgroup/` nodes.
  - Bidirectional VFS integration for creating/removing cgroups via `mkdir`/`rmdir` and adjusting parameters via `cat`/`echo`.
  - Procfs extension with `/proc/<pid>/` directories (`status`, `cmdline`, `stat`, `limits`, `cgroup`).
- [x] **Step C: POSIX prlimit Resource Limits (`src/rlimit.rs`, `src/commands/prlimit.rs`, `src/syscall.rs`):**
  - Per-process POSIX resource query and limit primitives (`get_cpu_ticks_limit`, `set_cpu_ticks_limit`).
  - `prlimit` shell command (#161, alias `limit`): `prlimit [--pid <pid>] [--json]`, `prlimit [--pid <pid>] <RES>=<soft>:<hard>`, and `prlimit test` self-test.
  - Full validation: 610 unit tests, 674 host assertions, and 51/51 QEMU E2E checks validated.

### PHASE 14: RFC 2131/2132 DHCP Server & RFC 1035 DNS Server and Proxy Cache (v0.11.0) — *Completed*
- [x] **Step A: RFC 2131/2132 DHCP Server (`src/dhcpd.rs`, `src/commands/dhcpd.rs`):**
  - Pure `no_std` IPv4 DHCP server engine (`DhcpServer`, `DHCP_SERVER`).
  - Support for the DORA cycle (DHCPDISCOVER -> DHCPOFFER -> DHCPREQUEST -> DHCPACK) and DHCPRELEASE release.
  - IP lease manager with state table (`Lease`, `LeaseState`: `Offered`, `Bound`, `Expired`).
  - RFC 2132 DHCP options: Subnet Mask (1), Routers/Gateway (3), Domain Name Servers (6), Lease Time (51), Server Identifier (54).
  - Ethernet/IP broadcast reply transmission compliant with RFC 2131.
  - `dhcpd` shell command (#162): `dhcpd status [--json]`, `dhcpd start`, `dhcpd stop`, `dhcpd leases [--json]`, `dhcpd pool <start> <end>`, and `dhcpd test` self-test.
- [x] **Step B: RFC 1035 Recursive DNS Server and Proxy Cache (`src/dns_server.rs`, `src/commands/named.rs`):**
  - Pure `no_std` UDP port 53 DNS name server (`DnsServer`, `DNS_SERVER`).
  - DNS query decoder and RFC 1035 QNAME label decompression.
  - DNS response encoder with offset pointer compression (`0xc000`).
  - Support for record types: Type A (IPv4), Type AAAA (IPv6), Type CNAME, Type PTR.
  - Local DNS zone management and cache proxy with dynamic TTL and *upstream relay* forwarding.
  - `named` shell command (#163, alias `bind`): `named status [--json]`, `named start [upstream]`, `named stop`, `named records [--json]`, `named add <domain> <ip> [ttl]`, and `named test` self-test.
  - Full validation: 612 unit tests, 676 host assertions, and 53/53 QEMU E2E checks validated.

### PHASE 15: RFC 5905 NTP Clock Synchronization (ntpd) & CMOS RTC Hardware Clock (hwclock) (v0.11.0) — *Completed*
- [x] **Step A: CMOS RTC Hardware Clock Manager (`src/hwclock.rs`, `src/commands/hwclock.rs`):**
  - Direct hardware CMOS RTC access module (`HwClockManager`, `HWCLOCK_MANAGER`).
  - ISO-8601 conversions and formatting (`YYYY-MM-DD HH:MM:SS UTC`).
  - Bidirectional synchronization primitives: `hctosys` (RTC to system) and `systohc` (system to RTC).
  - Deterministic drift calculation relative to Unix time.
  - `hwclock` shell command (#164, alias `rtc`): `hwclock`, `--show`, `-r`, `--hctosys`, `-s`, `--systohc`, `-w`, `--set`, `--json`, and `hwclock test` self-test.
- [x] **Step B: RFC 5905 NTP v4 Time Synchronization Daemon (`src/ntpd.rs`, `src/commands/ntpd.rs`):**
  - IETF RFC 5905 compliant network synchronization engine (`Ntpd`, `NTPD`).
  - 48-byte NTP v4 packet decoder/encoder (LI, Stratum, Precision, Root Delay/Dispersion, Timestamps).
  - NTP-to-Unix epoch handling (`2_208_988_800` seconds offset).
  - NTP server (Mode 4) on UDP port 123 for network client responses.
  - Client and peer manager (*peers*) with clock offset (*offset*) and round-trip delay (*delay RTT*) calculation.
  - Full validation: 616 unit tests, 680 host assertions, and 55/55 QEMU E2E checks validated.

### PHASE 16: RFC 1813 NFSv3 Network File Server (nfsd) & VFS Network Sharing (share) (v1.0.0 LTS) — *Completed*
- [x] **Step A: RFC 1813 NFSv3 & SunRPC File Server Daemon (`src/nfsd.rs`, `src/commands/nfsd.rs`):**
  - Pure `#![no_std]` NFSv3 engine compliant with RFC 1813 & SunRPC XDR v2.
  - Default UDP/TCP port 2049, share point table and permissions (`ReadOnly`, `ReadWrite`).
  - Implemented RPC procedures: `NFSPROC3_NULL`, `NFSPROC3_LOOKUP`, `NFSPROC3_READ`, `NFSPROC3_WRITE`, `NFSPROC3_READDIR`.
  - VFS integration with atomic byte-stream reads/writes.
  - `nfsd` shell command (#166, alias `nfs`): `nfsd status [--json]`, `nfsd start [port]`, `nfsd stop`, `nfsd export <dir> <name> [ro|rw]`, `nfsd unexport <name>`, `nfsd exports [--json]`, and `nfsd test` self-test.
- [x] **Step B: Network Share & Remote Mount Manager (`src/commands/share.rs`):**
  - Unified management of local exports and remote mounts on the VFS (`share`).
  - `share` shell command (#167, aliases `shares`, `netshare`): `share`, `share list [--json]`, `share add <dir> [name] [ro|rw]`, `share rm <name>`, `share mount <ip> <share> <mountpoint>`, and `share test` self-test.
  - Full validation: 620 unit tests, 686 host assertions, and 57/57 QEMU E2E checks validated.

### PHASE 17: Multi-Core SMP Work-Stealing, Autonomous UEFI ELF64 Chain & PAM/RBAC Hardening (v1.0.0 LTS) — *Completed*
- [x] **Option D: Multi-Core Preemptive Scheduling & SMP Work-Stealing (`src/arch/x86_64/gdt.rs`, `src/arch/x86_64/smp.rs`, `src/thread.rs`, `src/sched.rs`, `src/task.rs`, `src/commands/system.rs`, `src/commands/thread.rs`):**
  - Per-processor Ring 0 privilege stack (`rsp0`) configured via `set_privilege_stack_for_cpu(cpu_idx, stack_top)` (`TSS` on BSP 0, `AP_TSS[cpu_idx]` on APs).
  - Automatic load rebalancing (*SMP Work-Stealing*) in `ThreadManager::steal_for_cpu` and `Scheduler::schedule_for_cpu` for threads and tasks without affinity restrictions (`cpu_affinity == None`).
  - Real-time telemetry of the `work_steals` counter and per-core active `current_task` in `smp` and `threads status [--json]`.
- [x] **Option E: End-to-End Autonomous UEFI Boot Chain (`BOOTX64.EFI` -> ELF64 kernel loading) (`src/uefi.rs`, `src/commands/uefi.rs`, `src/commands/installer.rs`):**
  - `parse_orbitone_cfg` boot manifest parser (`/ORBITONE.CFG`), `generate_kernel_elf64` ELF64 kernel image generator (`/EFI/ORBITONE/KERNEL.ELF` and `/boot/kernel.elf`), `validate_and_plan_elf64_kernel` `PT_LOAD` segment validator and planner, and `build_handoff_info` handoff descriptor (`UefiHandoffInfo` with GOP and UEFI memory map).
  - Full deployment of the `/EFI/BOOT/BOOTX64.EFI` + `/EFI/ORBITONE/KERNEL.ELF` + `/ORBITONE.CFG` chain onto the FAT32 ESP partition via `install target <idx> --confirm` and end-to-end verification in `install test` and `uefi test`.
- [x] **Option F: PAM Hardening, Anti-Brute-Force (`faillock`), Per-Command Granular `sudo` & Persistent `/var/log/auth.log` (`src/auth.rs`, `src/commands/su.rs`, `src/commands/login.rs`, `src/commands/accounts.rs`, `src/vfs_catalog.rs`, `src/vfs_render.rs`, `src/fs.rs`):**
  - Anti-brute-force protection (`MAX_FAILED_ATTEMPTS = 5`) automatically locking an account after 5 consecutive failures (`locked_by_faillock`), inspectable via `users faillock` and unlockable by an administrator via `users unlock <username>`.
  - Granular elevation `jambar <command> [args...]` with masked interactive root password prompt, three maximum attempts, temporary token, and immediate restoration of the caller's identity.
  - Security audit log `/var/log/auth.log` (mode `0600` restricted to `root`, persisted in `/home/root/.auth_state` and deployed on disk by the installer) recording `AUTH_OK`, `AUTH_FAIL`, `ACCOUNT_LOCKED`, `ACCOUNT_UNLOCKED`, `SU_OK`, `SU_DENIED`, `SUDO_EXEC`, `SUDO_DENIED`, and `PASSWD_UPDATED`.

### PHASE 18: Bidirectional GPT/Ext2 Sync, SMP TLB Shootdown (`0xFC`) & `/etc/sudoers` Policy (v1.0.0 LTS) — *Completed*
- [x] **Option G: GPT/Ext2 Auto-Detection & Mounting and VFS <-> Ext2 Sync (`src/gpt.rs`, `src/commands/installer.rs`):**
  - Primary GPT partition table decoder `read_gpt_layout` (`GptDiskLayout`) validating Protective MBR (`0xEE`), `b"EFI PART"` header at LBA 1, and `EFI_SYSTEM_PARTITION_GUID` + `ORBITONE_SYSTEM_PARTITION_GUID` entries.
  - Automatic verifier and mounter `verify_and_mount_installed_disk` (`install verify [index]`) validating the UEFI boot chain on the FAT32 ESP and FHS system files on the Ext2 root partition, then registering `/mnt` (`ext2`) and `/boot/efi` (`vfat`) mounts.
  - In-place synchronizer `sync_vfs_to_ext2_disk` (`install sync [index]`) propagating `/etc/passwd`, `/etc/shadow` (`0600`), `/etc/roles`, `/etc/sudoers` (`0440`), `/var/log/auth.log` (`0600`), and `/home/root/.auth_state` (`0600`) to the installed Ext2 volume.
- [x] **Option H: Cross-Core TLB Shootdown Synchronization (IPI `0xFC`) & Fine-Grained SMP Accounting (`/proc/stat`, `/proc/cpuinfo`) (`src/arch/x86_64/apic.rs`, `src/arch/x86_64/interrupts.rs`, `src/arch/x86_64/smp.rs`, `src/arch/x86_64/paging.rs`, `src/procfs.rs`, `src/commands/system.rs`):**
  - Interrupt vector `IPI_TLB_SHOOTDOWN_VECTOR = 0xFC`, IDT handler `ipi_tlb_shootdown_handler`, and `send_tlb_shootdown_ipi(vaddr)` / `on_ipi_tlb_shootdown()` / `tlb_shootdown_count()` primitives automatically triggered during page invalidations (`unmap_page_hw`).
  - Exposure of `/proc/stat` (`cpu`, `cpu0..cpuN`, `intr`, `ctxt`, `smp_tlb_shootdowns`, `smp_work_steals`) and multi-core enrichment of `/proc/cpuinfo` (`processor : 0..N`, `cpu cores`, `siblings`, `apicid`) and the `smp` command.
- [x] **Option I: Persistent `/etc/sudoers` Policy, Timed `sudo` Session Tokens & Syslog `Facility::Auth` Bridge (`src/auth.rs`, `src/commands/su.rs`, `src/vfs_catalog.rs`, `src/vfs_render.rs`, `src/fs.rs`, `src/syslog.rs`):**
  - `/etc/sudoers` policy (mode `0440` restricted to `root`, persisted in `/home/root/.auth_state` and deployed to Ext2) evaluated by `check_sudo_policy(username, cmd_name)` (`NOPASSWD` vs password required per user or `%role`).
  - Timed `sudo` session tokens (`SUDO_TICKET_TTL_TICKS = 30_000`, `grant_sudo_ticket`, `has_valid_sudo_ticket`, `revoke_sudo_ticket`) with `sudo -l` (rule and ticket inspection) and `sudo -k` (immediate revocation) subcommands.
  - Real-time audit bridge forwarding every `AuthManager::log_event` event to the RFC 5424 Syslog daemon (`Facility::Auth` with `Alert` / `Warning` / `Notice` severity).




### PHASE 19: Unified Glass/Server Kernel, OrbitGlass UEFI GOP, Zero-Trust LAN/Web & Native Samba PDC (v1.1.0 – v1.2.0) — *Completed*
- [x] **Unified Kernel & `Glass` / `Server` Profiles (`src/domains.rs`, `profile glass|server`):**
  - Single unified kernel shared between OrbitGlass desktop and dedicated Server mode, with Ring 3 confinement (`CAP_NET_BIND`, `MountNS`) for network daemons.
- [x] **OrbitGlass UEFI GOP/LFB & NVMe Persistence (`src/graphics/`, `src/storage/persistence.rs`, `src/security/device_auth.rs`):**
  - Generic UEFI GOP/LFB framebuffer support via `OrbitBootHandoff`, automatic adaptive resolution (`gui start`), NVMe/Ext2 persistence, and `OrbitGuard` BadUSB hardware quarantine.
- [x] **Zero-Trust LAN Network Auto-Persistence (`/etc/network.conf`, `/etc/wifi.conf`, `/etc/peers.conf`):**
  - Automatic persistence of wired/Wi-Fi network settings with strict Zero-Trust peer approval (`share peer`).
- [x] **Zero-Trust Web Hosting (`src/network/httpd.rs`, `httpd token`):**
  - Strict `/var/www` confinement (`/` -> `/var/www/index.html`, neutral `404` by default), complete MIME types, defensive headers, and `401` token protection for `/_orbit/dashboard` and `/api/*` (`/etc/httpd.token` mode `0600`).
- [x] **Native Samba PDC Network Daemons (`src/network/kerberos.rs`, `ldap.rs`, `dcerpc.rs`, `smb2.rs`):**
  - `[samba]` directives `domain_role = pdc` and `realm`, directory provisioning (`share pdc`), Kerberos v5 KDC (UDP/TCP `88`), LDAPv3 `RootDSE` (TCP `389`), and DCE/RPC 5.0 `SAMR`/`NETLOGON`/`LSARPC` (TCP `135` / `IPC$`).
- [x] **MasterBook & Bilingual FR/EN Documentation:**
  - Systems & Network Administrator MasterBook (`ADMIN_MASTERBOOK_SERVICES_RESEAUX.md` / `en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md`) and full FR/EN core documentation.

### PHASE 20: Universal Deployment on Any Physical Computer — *In Progress (Software Baseline Ready, Field Validation Remaining)*
- [x] **1a. Bare-Metal Ethernet Drivers & Wi-Fi VFS Firmware Loader:**
  - Intel (`e1000` / `e1000e` / `I219` / `I225`) and Realtek (`r8168`/`r8169`) Ethernet drivers integrated (`src/drivers/e1000.rs`, `src/drivers/rtl8169.rs`).
  - VFS Wi-Fi firmware loader (`wifi firmware load /lib/firmware/<chip>.bin`, `load_firmware_from_vfs` in `src/drivers/wifi.rs`).
- [ ] **1b. Real Hardware Wi-Fi DMA Validation:** finalize TX/RX DMA rings on physical Intel `iwlwifi` / Realtek `RTL8188EE` cards.
- [x] **2a. ACPI RSDP/XSDT/FADT/DSDT Parsing (`S5`, `S3`, `RESET_REG`, `PM_TMR_BLK`):**
  - `src/arch/x86_64/acpi.rs` implements `shutdown()` (`_S5_`), `sleep_s3()` (`_S3_`), `reset()` (`RESET_REG` MMIO/I/O/PCI), and `pm_timer_ticks()` (`PM_TMR_BLK`).
- [ ] **2b. Real-Hardware Thermal/Battery Telemetry & S3 Resume on Intel/AMD Motherboards.**
- [ ] **3. Real-Hardware Storage & USB 3.x Resilience:**
  - Validate **NVMe 1.4**, **AHCI**, and **xHCI USB 3.x** across diverse physical controllers (MSI/MSI-X, controller quirks, real USB flash drives, safe multi-disk / dual-boot GPT handling).
- [ ] **4. Display Fallback & Heterogeneous Monitors:**
  - Ensure reliable display across Legacy BIOS + UEFI GOP, EDID parsing, and DPI scaling from 1366×768 laptops to 4K monitors.
- [ ] **5. Real-World Field Testing (Physical PCs & Windows 10/11 Domain Join):**
  - Boot and install OrbitOne bare-metal across real Intel/AMD desktops, laptops, servers, and RPi4 (`kernel8.img`), and validate real-world Windows 10/11 domain join against OrbitOne PDC.
  - Confirm Ubuntu GitHub Actions CI runs (`Format, build, clippy` + `regression complete (qemu)`).

---

## Estimated Effort (Person-months)

```
Phase 1 (v0.2): 1-2 PM
Phase 2 (v0.3): 2-3 PM ⭐⭐⭐ CRITICAL
Phase 3 (v0.4): 2-3 PM ⭐⭐
Phase 4 (v0.5): 1-2 PM
Phase 5 (v0.6): 3-4 PM (optional)
Phase 6 (v0.7-0.9): 1-2 PM
────────────────────────
TOTAL v1.0: 10-16 PM (5-8 months, 1-2 devs)
```

---

## Required Resources

### Tools
- [OK] Rust nightly (already set up)
- [OK] QEMU (for testing)
- [OK] GDB (for debugging)
- LLDB (optional)

### Documentation
- [x] POSIX reference ([posix-syscall-reference.md](../reference/posix-syscall-reference.md))
- [x] x86-64 architecture ([x86_64-architecture.md](../reference/x86_64-architecture.md))
- [x] ext2/FAT specs ([pseudo-files.md](../reference/pseudo-files.md))

### Testing
- [x] Unit test framework (`./scripts/test_lib_unit.sh`, 700 unit tests)
- [x] Integration test framework (`./scripts/test_integration_e2e.sh`, 95 QEMU checks)
- [x] CI/CD pipeline (`.github/workflows/ci.yml`)

---

## Architecture Recommendations

### Future Process Structure
```
Process {
    pid: u32,
    state: ProcessState,  // Running/Ready/Blocked
    context: RegisterContext,  // CPU state
    memory: VirtualAddressSpace,
    files: FileDescriptorTable,
    signals: SignalHandlers,
}

VirtualAddressSpace {
    page_tables: PageTables,
    mappings: Vec<MemoryMapping>,
}
```

### Future Filesystem Structure
```
VFS {
    mounts: Vec<MountPoint>,
    inodes: InodeCache,
    dentries: DentryCache,
}

// Supports ext2/FAT/tmpfs
```

---

## [Warning] Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Context switch complexity | High | Implement simple first, then optimize |
| Page table bugs | Critical | Extensive testing, stress tests |
| Memory leak | High | Heap allocator audit, testing |
| Driver bugs | Medium | Minimal driver first, test bench |

---

## Success Criteria for v1.0

- [OK] Boots multiple processes
- [OK] Init launches applications
- [OK] Filesystem persists across reboots
- [OK] User mode functional
- [OK] Basic error recovery
- [OK] No panic in 1hr normal use

---

## Decision Points

### Decision 1: Networking priority?
- **Option A:** Skip for v1.0 (focus multitasking/filesystem)
- **Option B:** Minimal TCP/IP for v0.8+
- **Recommendation:** Skip for v1.0 (too much work)

### Decision 2: Multicore?
- **Observed state:** BSP and APs are booted via the ACPI MADT table and the 64-bit trampoline (`0x8000`); each core has its own GDT/TSS/IST and Local APIC timer.
- **Priority:** Maintain multi-vCPU SMP test coverage under QEMU (`-smp 4`).

### Decision 3: Filesystem choice?
- **Option A:** ext2 (POSIX compliant)
- **Option B:** FAT16 (simple)
- **Option C:** Custom minimal
- **Recommendation:** ext2 read-only for v0.4, then write support

---

## Success Metrics

| Metric | Current | v1.0 Target |
|--------|---------|-------------|
| Max processes | 1 | 16+ |
| Max heap | 1 MiB | 256 MiB |
| Max boot time | ~1s | <2s |
| Uptime (no crash) | ~1 min | >1 hr |
| Code size | 7.2K | ~20K |
| Build time | ~30s | <60s |

---

## Phase 21 — Universal Multi-OS & Zero-Trust Compatibility (Implemented)

- **Phase 1 (Linux ELF64 Substrate & `OrbitSandbox`)**: `src/kernel/abi.rs`, `SyscallPolicy::ForeignSandboxed`, `CGroup io.max`, `PT_INTERP` + `auxv`.
- **Phase 2 (Network Interop & `OrbitBundle`)**: `nfsd.rs` (`RPCBIND` 111 / `MOUNT`), `mdns.rs` (`_adisk._tcp`, `_device-info._tcp`, `_orbitbus._udp`), `dsoftbus.rs` (CoAP + ChaCha20-Poly1305), `ingest.rs` (`OrbitBundle` Ed25519).
- **Phase 3 (OrbitGlass Wayland & App Center)**: `src/gui/wayland.rs` (`CompositorSurface`), `AppType::AppCenter` with `WindowTrust::Sandboxed` isolation.
- **Phase 4 (`#![no_std]` Foreign Runtimes)**: `src/kernel/foreign_runtime.rs` (PE32+/PE64 + `/dev/ntsync`, HarmonyOS `.hap`/`.abc` + ZIP extractor in `ingest.rs`, Darwin `Mach-O 64` CLI-only excluding `AppKit`/`Metal`).
- **E2E & Userland Validation (`userland/`)**: `userland/tools/opk_pack.py` packager, live QEMU E2E check `compat selftest` running a real Ring 3 confined Linux x86-64 `ELF64` binary via `syscall`/`sysret` (`TASK_CAPS=0`), and extended bare-metal PCI tables (`I225/I226`, `AX211/BE200`).
- See [docs/en/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md](UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md).
- **Next (TRL 4–5 → TRL 7–8):** See the detailed production roadmap in [docs/en/PRODUCTION_ROADMAP.md](PRODUCTION_ROADMAP.md).

---

*Roadmap version: 1.1 (2026-12-14)*  
*Updated: Universal Multi-OS Compatibility Phases 1–4 verified (756 unit tests + QEMU E2E)*
