> **Language:** [Français](../ARCHITECTURE.md) | **English**

# OrbitOne OS — System Architecture, Security, Performance & UX

This document describes the reference technical architecture of OrbitOne OS (`#![no_std]`, Rust 2024), its trust boundaries, cybersecurity guarantees, real-time performance optimizations, and OrbitGlass graphical interface pipeline.

---

## 1. Single Kernel, Dynamic Profiles & Domain Separation

OrbitOne OS is built on **a single shared kernel** across its two execution postures (`src/domains.rs`):
- **OrbitOne Glass LTS** (`SystemProfile::Glass`): 32-bpp graphical workstation **OrbitGlass** (BGA / VirtIO-GPU / UEFI LFB), incremental rendering via *dirty rectangles* (`Canvas::present_dirty`), hybrid tiling (`Floating` / `TilingBsp` / `Focus`), 4×4 & Xiaolin Wu anti-aliasing, PS/2 & USB HID mouse.
- **OrbitOne Server LTS** (`SystemProfile::Server`, or `--features server`): headless edition without an active graphics stack (`gui::start_gui_mode()` and `gui::poll()` short-circuit immediately upon atomic profile read), reduced attack surface and memory footprint. The `--features minimal-ring0` Cargo profile further gates heavy tools/daemons for embedded targets and Ring 3 microservices (`httpd.opk`).

The active profile is persisted in `/etc/profile.conf`, loaded at boot before `init::init()`, and hot-switchable by `root` via `profile [status|glass|server]`. The active identity (`crate::domains::active_edition_name()`) is exposed at boot, in `version`, and in `uname`.

OrbitOne separates the ISA layer (`src/arch/`), unified HAL (`src/hal/`), and multi-device drivers (`src/drivers/`) from the portable kernel and exposes explicit domain boundaries in [`src/domains.rs`](../../src/domains.rs):

```mermaid
flowchart TD
    HAL["Hardware & HAL Layer (src/arch/{x86_64, aarch64, riscv64} + src/hal/ + src/drivers/)"] --> KERNEL["Ring 0 Kernel Core (memory, paging, sched, syscall, usercopy)"]
    KERNEL --> DOM_SEC["domains::security (auth, peer_auth, crypto, ed25519, firewall, SecurityPosture)"]
    KERNEL --> DOM_IN["domains::input (keyboard_layout, serial_input, UART/SGR codec)"]
    KERNEL --> DOM_STO["domains::storage (vfs, ext2, fat, diskfs, overlayfs, cryptfs, nvme, sector_cache)"]
    KERNEL --> DOM_NET["domains::network (tcp, ipv6, dns, dhcpd, httpd, tls, ssh, route)"]
    KERNEL --> DOM_RT["domains::runtime (sched, cgroup, namespace, epoll, futex, wasm)"]
    DOM_IN --> DOM_DISP["domains::display (graphics Canvas/BGA, gui OrbitGlass, terminal_gfx Sixel/TrueColor)"]
    DOM_SEC --> DOM_DISP
```

### Functional Domains and Physical Directory Layout (`src/`)

The `src/` root now contains only `main.rs`, `lib.rs`, and `domains.rs`; all modules are organized into explicit domain directories:

| Directory / Domain | Responsibility | Key Modules |
| :--- | :--- | :--- |
| `src/arch/` | ISA Layer (`x86_64`, `aarch64`, `riscv64`) | `gdt`, `interrupts`, `paging`, `mmu`, `vectors`, `power` (PSCI), `riscv64/mod.rs` (Sv39/PLIC/SBI) |
| `src/hal/` & `src/drivers/` | Unified HAL & portable multi-device drivers | `BlockRegistry`, `NetRegistry`, `fdt`, `peripherals`, `shell`, `multi_device` (BCM2711, Touch, Audio DMA, TSN, CAN, Wi-Fi, BT) |
| `src/input/` (`domains::input`) | Multi-layout keyboard decoding, Unicode composition, serial input, and line editor | `keyboard_layout`, `keyboard_tables`, `keyboard_profiles`, `serial_input`, `line_editor`, `console`, `ime`, `text_input`, `pager` |
| `src/graphics/` & `src/gui/` (`domains::display`) | 32-bpp double-buffering, light/dark OrbitGlass compositor, Sixel & TrueColor terminal rendering | `canvas`, `bga`, `font`, `unicode_font`, `premium`, `workspace`, `desktop`, `style`, `terminal_gfx` |
| `src/security/` (`domains::security`) | Access control, cryptography, Ring 3 isolation, constant-time ops, volatile zeroing | `auth`, `peer_auth`, `crypto`, `ed25519`, `entropy`, `usercopy`, `firewall`, `permissions`, `rlimit` |
| `src/storage/` (`domains::storage`) | Unified VFS, persistent filesystems, sector encryption, and WAL journal | `fs`, `diskfs`, `ext2`, `fat`, `overlayfs`, `cryptfs`, `nvme`, `block`, `sector_cache`, `journal`, `fsck`, `quota` |
| `src/network/` (`domains::network`) | Dual-stack IPv4/IPv6 stack, encrypted transport, and embedded network services | `net`, `tcp`, `ipv6`, `route`, `socket`, `dns`, `dhcpd`, `httpd`, `tls`, `ssh`, `smb2`, `nfsd`, `wifi` |
| `src/kernel/` (`domains::runtime`) | Ring 0 core, scheduling, memory, syscalls, IPC, namespaces/cgroups | `task`, `thread`, `sched`, `memory`, `mman`, `syscall`, `cgroup`, `namespace`, `epoll`, `poll`, `futex`, `elf` |
| `src/devtools/`, `src/leger/`, `src/commands/` | Compilers, WASM runtime, `leger` editor, shell & buses/drivers (`usb/`, `virtio/`) | `cc`, `assembler`, `wasm`, `pkg`, `audio`, `audio_hda`, `leger/*`, `commands/*` |

---

## 2. Cybersecurity Architecture (Defense in Depth)

1. **Kernel Zero-Panic Guarantee**:
   - No panic-prone constructs (`.unwrap()`, `.expect()`, `panic!()`, `assert!()`) outside `#[cfg(test)]`, automatically verified by [`scripts/check_zero_panic.py`](../../scripts/check_zero_panic.py).
2. **Strict `unsafe` Block Auditing**:
   - Every `unsafe` block requires a `// SAFETY:` comment justifying its invariants, enforced by [`scripts/check_unsafe_docs.sh`](../../scripts/check_unsafe_docs.sh) (`undocumented_unsafe_blocks`, `missing_safety_doc`).
3. **Ring 3 / Ring 0 Isolation (`CR4.SMEP`/`SMAP`, `W^X`, `usercopy`, `CAP_*`, `SyscallPolicy`)**:
   - Genuine hardware activation of `CR4.SMEP` and `CR4.SMAP` (`src/arch/x86_64/paging.rs`) and strict `W^X` (`IA32_EFER.NXE` + `p_flags`) in `uefi-boot`.
   - [`src/security/usercopy.rs`](../../src/security/usercopy.rs) wraps user-memory accesses with `stac`/`clac`, rejects any null pointer, arithmetic overflow (`checked_add`), kernel address (`>= 0x8000_0000_0000_0000`), and verifies read/write permissions page by page.
   - Each task carries a granular capability mask (`CAP_*` in `src/security/auth.rs`) and a `SyscallPolicy` (`Full`, `ServerDaemon`, `SandboxedApp`) strictly inherited across `fork()`, with `/sbin/<service>` confinement in `InitSupervisor` and Ed25519-signed Ring 3 packages (`httpd.opk`).
4. **Side-Channel and Memory-Remanence Resistant Primitives**:
   - `domains::security::constant_time_eq`: short-circuit-free constant-time comparison with a `SeqCst` compiler barrier.
   - `domains::security::secure_zero`: zeroing via `write_volatile` + `SeqCst` barrier preventing LLVM dead-store elimination.
   - `domains::security::SecurityPosture::capture()`: real-time assessment integrated all the way into the OrbitGlass status bar.
5. **Authentication & Zero-Trust LAN**:
   - RBAC authentication, `Ed25519` signatures, `ChaCha20-Poly1305` encryption (`cryptfs`, `tls`), declarative firewall, and explicit LAN peer approval (`peer_auth`).

---

## 3. UX & Graphics Rendering Architecture (`OrbitGlass 32-bpp`)

On **OrbitOne Glass LTS**, `gui start` exclusively launches the true **OrbitGlass 32-bpp** compositor (`0xAARRGGBB`) on the hardware framebuffer (BGA / VirtIO-GPU / UEFI LFB):

1. **OrbitGlass Design System & UI Security**:
   - Adaptive light/dark theme (`WALLPAPER_CACHE`), 4×4 anti-aliased rounded-corner windows (`corner_coverage`) and Xiaolin Wu lines (`draw_line_aa`), unforgeable trust badges (`[SYS]`/`[SVC]`/`[SBX]`), **Trusted UI (Secure Attention Key)** mode isolating input, and hybrid multi-workspace `Floating` / `TilingBsp` / `Focus` layout.
   - Composition of Ring 3 `WaylandSurface` client surfaces from `SHM` shared memory (`Canvas::blit_argb32`).
2. **Clean Exit via `Esc`**:
   - The `Esc` key (PS/2 keyboard or serial `0x1B` / `Ctrl+G`) closes any open overlays and cleanly restores text console mode and the shell prompt.

---

## 4. Performance Engineering

- **Incremental Rendering via *Dirty Rectangles* (`Canvas::present_dirty`), BGA Double-Buffering (`VIRT_HEIGHT` / `Y_OFFSET`) & `WALLPAPER_CACHE`**: tracks the modified region on `Canvas` so only actually updated pixels are transferred to the LFB.
- **Zero-Copy IPC (`SHM` 4 MiB + `sys_futex`)**: physical frame sharing between Ring 3 processes and direct scheduler wakeup without busy-waiting.
- **Sector Cache and Ring Buffer**: [`src/storage/sector_cache.rs`](../../src/storage/sector_cache.rs) and non-destructive console buffer in [`src/arch/x86_64/local_console.rs`](../../src/arch/x86_64/local_console.rs).
- **Server LTS Footprint**: with `--features server` or `profile server`, the graphics stack is disabled with zero framebuffer allocation or graphical CPU cycles.

---

## 5. Multi-Architecture & Ring 3 Scalability Status (Implemented)

The multi-core and multi-device scaling milestones are tracked in [`MULTI_DEVICE_ARCHITECTURE_ROADMAP.md`](MULTI_DEVICE_ARCHITECTURE_ROADMAP.md) (4 workstreams at **100%**):

1. **Unified HAL & Multi-Architecture**: `src/hal/` (`BlockRegistry`, `NetRegistry`, `fdt`, `peripherals`, `shell`) and `src/drivers/multi_device.rs` unify `x86_64`, `aarch64` (QEMU `virt` + **Raspberry Pi 4 / BCM2711 `kernel8.img`**), and `riscv64` (**OpenSBI** + **Sv39** + **PLIC**).
2. **Microkernel & Ring 3 Services**: `--features minimal-ring0` profile and Ed25519-signed Ring 3 extraction (`httpd.opk` via `scripts/build_ring3_services.sh`).
3. **Scheduling & SMP**: `DynamicTaskTable` with an overflow queue (`>16` tasks in `src/kernel/sched.rs`) and multi-core SMP bring-up via **PSCI** (AArch64) and **SBI HSM** (RISC-V 64).
