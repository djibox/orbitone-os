> **Language:** [Français](../UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md) | **English**

# OrbitOne OS — Universal Multi-OS & Zero-Trust Architecture (`Windows`, `macOS`, `Linux`, `HarmonyOS`)

> **Status**: Official Architectural Specification (Phase 21+ / v1.3+)  
> **Objective**: Enable **OrbitOne OS** to communicate natively with **Windows, macOS, Linux, and HarmonyOS** and install/execute their software in **isolated Ring 3**, without ever compromising the `#![no_std]` zero-panic kernel.

---

## 1. Guiding Principle: *Multi-Personality Kernel + Ring 3 Runtime + OrbitSandbox*

```mermaid
flowchart TB
    subgraph Apps["Foreign Applications (Isolated Ring 3 - OrbitSandbox)"]
        LIN["Linux ELF64\n(.deb / .AppImage / OCI)"]
        WIN["Windows PE32/64\n(.exe / .msi via Wine/WoW64)"]
        HAR["HarmonyOS .hap\n(ArkTS .abc + NDK .so)"]
        MAC["macOS Mach-O 64\n(CLI / Foundation via dyld)"]
    end

    subgraph Bridges["Graphics & Capability Bridges"]
        COMP["OrbitGlass CompositorSurface\n(Wayland / X11 / DXVK / ArkUI)"]
        BROKER["OrbitBroker (Zero-Trust)\nCapHandle Files / NetNS / OrbitGuard"]
    end

    subgraph Kernel["Unified OrbitOne Kernel (#![no_std] Ring 0)"]
        PERS["AbiPersonality\n(OrbitNative | LinuxX86_64 | DarwinX86_64)"]
        POL["SyscallPolicy Allowlist\nTASK_CAPS=0 + Ephemeral UID"]
        CORE["VFS / OverlayFS noexec / CGroup v2 io.max / Futex / SHM"]
    end

    LIN --> PERS
    WIN --> LIN
    HAR --> LIN
    MAC --> PERS
    Apps --> COMP
    Apps --> BROKER
    PERS --> POL --> CORE
```

---

## 2. The 3 Architectural Pillars

### 2.1 Multi-Personality Kernel (`AbiPersonality`)
- Every task carries an ABI personality (`OrbitNative`, `LinuxX86_64`, `DarwinX86_64`) and enters the kernel via fast `syscall`/`sysret` or `int 0x80`.
- Ring 0 only handles syscall number/struct translation and core primitives: `mmap`/`mprotect` (strict **W^X**), `futex` / `ntsync` wait-many, `FS:`/`GS:` TLS, `CASEFOLD` VFS, and `CompositorSurface` over `shm.rs`.
- No PE, Mach-O, `.hap` ZIP parser, or Win32/Cocoa/ArkUI graphics stack ever runs in Ring 0.

### 2.2 Zero-Trust Security (`OrbitSandbox` + `OrbitBroker`)
- **Zero default privilege**: foreign apps start with `TASK_CAPS = 0`, an ephemeral `UID`/`GID` (`60000+`), `no_new_privs`, and a strict **allowlist** `SyscallPolicy::ForeignSandboxed(AbiPersonality)`.
- **Full containment**: `PidNamespace` + `MountNamespace` + `NetNamespace` (LAN egress denied by default) + `OverlayFS` (`upperdir` mounted `nosuid,nodev,noexec`) + `CGroup v2` (`memory.max`, `pids.max`, `cpu.max`, anti-ransomware `io.max`).
- **Zero ambient authority**: access to `/home`, external network, or USB drives (`OrbitGuard`) requires a revocable `CapHandle` explicitly granted by the user through the trusted UI.

### 2.3 Universal `OrbitBundle` / `.opk` v2 Format
- Asymmetric **Ed25519** signatures + **ChaCha20-Poly1305** integrity + `manifest.toml` declaring `abi`, `syscall_profile`, and requested permissions.
- Unified ingestion in `pkg` and the OrbitGlass App Center for `.opk`, `.deb`/`.AppImage`/OCI, `.exe`/`.msi`, `.hap`, and `.dmg`/`.pkg`.

---

## 3. Compatibility Matrix & Honest Scope Boundaries

| Target OS | Formats | Execution Substrate | OrbitGlass Bridge | Scope & Boundaries |
| :--- | :--- | :--- | :--- | :--- |
| **Linux** | `ELF64`, `.deb`, `.AppImage`, OCI | `AbiPersonality::LinuxX86_64` + `PT_INTERP` (`ld-musl`/`ld-linux`) | Wayland (`wl_compositor`) + X11 proxy -> `CompositorSurface` | **Foundation #1** (unblocks Wine & OpenHarmony) |
| **Windows** | `PE32`/`PE64` `.exe`, `.msi` | `orbit-winloader` + Ring 3 Wine/WoW64 + `GS:` + `ntsync` + `CASEFOLD` | `DXVK`/`VKD3D` -> Vulkan -> `CompositorSurface` | **Very high** (mature open-source Ring 3 stack) |
| **HarmonyOS** | `.hap`, `.abc` (ArkTS), NDK `.so` | `ets_runtime` (OpenHarmony Apache-2.0) + musl NDK shims | `ArkUI` / `native_drawing` -> `CompositorSurface` | ArkTS (`.abc`) & `x86_64` NDK native; `arm64` NDK requires Box64 |
| **macOS** | `Mach-O 64`, `.dmg`, `.pkg` | `AbiPersonality::DarwinX86_64` (BSD + Mach traps) + `dyld` + `libSystem` | OpenGL / MoltenVK | **CLI / Foundation only** (proprietary Apple `AppKit`/`Metal` out of legal scope) |

---

## 4. Native Zero-Trust Cross-OS Networking

- **Windows**: `SMB2/3` (signing/encryption + SPNEGO/Kerberos), `KDC 88`, `LDAPv3 389` / `LDAPS 636`, `DCE/RPC 135/IPC$` (`SAMR`/`NETLOGON`/`LSARPC`), `WSDD`.
- **macOS**: `mDNS/Bonjour` (`_adisk._tcp` Time Machine, `_device-info._tcp`), SMB `AAPL` extensions (`._*`), `WebDAV Class 2`, `SSH/SFTP Ed25519`.
- **Linux**: Full `NFSv3` (`rpcbind 111` + `mountd` + `AUTH_SYS`), `SSH/SFTP`, **OCI Distribution v2** registry, **S3** gateway.
- **HarmonyOS & Continuity**: Encrypted **DSoftBus-style** mesh (`_orbitbus._udp` + `CoAP 5683/5684` + `X25519`/`Ed25519` + `ChaCha20-Poly1305` under `PEER_AUTH`) for clipboard sync and file handoff.

---

## 5. Phased Implementation Plan (Phases 1–4 — Implemented)

1. **Phase 1 — Linux `ELF64` Substrate & `OrbitSandbox` [IMPLEMENTED]**: `AbiPersonality` (`src/kernel/abi.rs`), `LinuxX86_64` syscall table (`src/kernel/syscall.rs`), allowlist `SyscallPolicy::ForeignSandboxed` & `TASK_CAPS = 0` (`src/kernel/task.rs`), `CGroup io.max` (`src/kernel/cgroup.rs`), `PT_INTERP` + `auxv` in `src/kernel/elf.rs`.
2. **Phase 2 — Full Network Interop & `.opk` v2 (Ed25519) [IMPLEMENTED]**: `rpcbind` (111) / `mountd` NFSv3 (`src/network/nfsd.rs`), `mDNS` `_adisk._tcp` / `_device-info._tcp` / `_orbitbus._udp` (`src/network/mdns.rs`), encrypted `CoAP`/DSoftBus Zero-Trust (`src/network/dsoftbus.rs`, wired in `src/network/net_dispatch.rs`), and `OrbitBundle` / Ed25519 ingester (`src/devtools/ingest.rs`).
3. **Phase 3 — OrbitGlass `CompositorSurface`, Wayland & App Center UI [IMPLEMENTED]**: Wayland wire protocol `wl_display` / `wl_registry` / `wl_compositor` / `wl_shm` / `xdg_wm_base` + `CompositorSurface` (`src/gui/wayland.rs`) and `AppType::AppCenter` window (`src/gui/desktop.rs`, `src/gui/premium.rs`) with `WindowTrust::Sandboxed` (`[SBX]`).
4. **Phase 4 — Windows (PE32+ / `ntsync`), HarmonyOS (`.hap` / `.abc`), and Darwin CLI (`Mach-O 64`) Runtimes [IMPLEMENTED]**: `#![no_std]` binary inspectors, `NtSyncTable`, `.hap`/`PANDA\0\0\0` validators, and CLI-only `Mach-O 64` inspector (`src/kernel/foreign_runtime.rs`) explicitly rejecting `AppKit`/`UIKit`/`Metal`.

> **Verification**: `cargo fmt --check`, `cargo clippy --locked -- -D warnings`, `cargo build --locked`, `756` unit tests (`./scripts/test_lib_unit.sh`), and QEMU E2E harness (`./scripts/test_integration_e2e.sh`) all passing.
