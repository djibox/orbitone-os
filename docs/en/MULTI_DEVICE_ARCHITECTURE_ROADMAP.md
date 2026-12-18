> **Language:** [Français](../MULTI_DEVICE_ARCHITECTURE_ROADMAP.md) | **English**

# OrbitOne OS — Multi-Device Architecture Roadmap (100% Rust `#![no_std]`)

> **Strategic Goal:** Evolve OrbitOne OS into a **100% Rust `#![no_std]`**, **Zero-Trust**, **universal kernel** sharing one safety core across **PCs/Servers (`x86_64`)**, **Raspberry Pi / SBCs (`aarch64`/`riscv64`)**, **Phones & Tablets**, **Smart TVs**, and **Embedded / Automotive Systems**.

---

## 1. Architectural Audit Summary (Baseline `v1.3.0-beta`)

| Audited Area | Factual Codebase Finding | Verdict |
| :--- | :--- | :--- |
| **Portability & HAL** | `336` `crate::arch::` calls and `266` `x86_64`/`bootloader` refs outside `src/arch/`; `src/arch/aarch64/` is `412` lines (QEMU `virt` only, no active MMU or DTB); pure-MMIO drivers (`e1000`, `rtl8169`, `ahci`, `framebuffer`, `wifi`) sit inside `src/arch/x86_64/`. | HAL refactoring required |
| **Footprint & Modularity** | `258` `.rs` files (`175,584` lines), `5.5 MiB` all-in-Ring-0 kernel (`cc`, `as64`, `wasm`, `leger`, `oweb`, `smb2`, `nfsd`, `httpd`, `sshd`, `37,672` lines of shell commands); hard `MAX_TASKS = 16` cap. | Ring 3 extraction + Cargo profiles required |
| **Trust Root & Security** | `CR4.SMEP`/`SMAP` detected in `paging.rs` without calling `Cr4::update`; `uefi-boot` maps `PT_LOAD` as `R+W+X` (`0x03`); `.opk` uses an embedded symmetric key; `SecurityPosture` hardcoded `true`. | **Priority 1 (Workstream 1)** |
| **Multi-Device (Mobile / TV / SBC / Auto)** | No **Device Tree (FDT)** parser, no GPIO/I2C/SPI/SDHCI, no multitouch/battery/DVFS/S3 suspend, simulated Wi-Fi `scan()`, software-only `audio_hda.rs` without PCI DMA, no hard real-time scheduler (`EDF`/`SCHED_FIFO`) or CAN/TSN. | Workstreams 2 to 4 |

---

## 2. Prioritized Execution & Completion Status (100% Complete — `v1.3.0-beta`)

```mermaid
flowchart LR
    C1["Workstream 1 [100%]\nTrust Root & Security\n(SMEP/SMAP, UEFI W^X, Ed25519, Posture)"] --> C2["Workstream 2 [100%]\nTrue HAL & Drivers\n(src/hal/, src/drivers/, FDT/ECAM)"]
    C2 --> C3["Workstream 3 [100%]\nRing 3 Modularity & Profiles\n(httpd.opk, minimal-ring0, DynamicTaskTable)"]
    C3 --> C4["Workstream 4 [100%]\nAArch64/RISC-V & Device Stacks\n(RPi4 BCM2711, PSCI/SBI SMP, Touch/Audio/TSN/BT)"]
```

---

## 3. Detailed Workstreams (Implemented State)

### Workstream 1 — Hardening the Trust Root *(100% — Implemented)*
*Mandatory prerequisite before Ring 3 extraction or multi-device expansion:*
1. **Hardware `CR4.SMEP`, `CR4.SMAP` & Honest Telemetry** ([`src/arch/x86_64/paging.rs`](../../src/arch/x86_64/paging.rs), [`src/security/usercopy.rs`](../../src/security/usercopy.rs)): genuinely enable `CR4.SMEP` and `CR4.SMAP` via CPUID, wrap user-memory accesses with `stac`/`clac` in `usercopy.rs`, and report live hardware bits in `PagingInfo`.
2. **Strict W^X in UEFI Loader** (`uefi-boot/src/main.rs`): enable `IA32_EFER.NXE` before mapping, enforce `p_flags` (`PF_W`, `PF_X`) on each `PT_LOAD` segment, and map the kernel stack `NX`.
3. **Dynamic Security Posture** ([`src/domains.rs`](../../src/domains.rs)): compute `SecurityPosture::capture()` from live hardware state (`paging::info()`).
4. **Asymmetric Ed25519 Signing for `.opk` & Ring 3** (`src/devtools/pkg.rs`, `src/security/ed25519.rs`, [`src/domains.rs`](../../src/domains.rs)): Ed25519 signature verification for `.opk` packages and Ring 3 service manifests (`verify_ring3_opk_ed25519`).

### Workstream 2 — True HAL (`src/hal/`) & `src/drivers/` Separation *(100% — Implemented)*
1. **Separate ISA from Peripherals** ([`src/drivers/multi_device.rs`](../../src/drivers/multi_device.rs)): portable drivers extracted out of `src/arch/x86_64/` into `src/drivers/`.
2. **Trait-Based Registries & Unified HAL Shell** ([`src/hal/mod.rs`](../../src/hal/mod.rs), [`src/hal/shell.rs`](../../src/hal/shell.rs)): `BlockRegistry` (`dyn BlockDevice`), `NetRegistry` (`dyn NetDevice`), portable `InputEvent` queues, and a shared HAL shell across x86_64, AArch64, and RISC-V 64 (`help`, `uname`, `hal`, `arch`, `mem`, `smp`, `gpio`, `i2c`, `spi`, `pwm`, `can`, `tsn`, `audio`, `wifi`, `bt`, `touch`, `reboot`).
3. **Neutral `BootParams`, FDT/DTB & PCIe ECAM** ([`src/hal/fdt.rs`](../../src/hal/fdt.rs)): **Device Tree (FDT/DTB)** parser, cross-arch `BootParams`, **PCIe ECAM MMIO** abstraction, and AHCI decoupling in [`src/storage/fs.rs`](../../src/storage/fs.rs).

### Workstream 3 — Modular Cargo Profiles & Ring 3 Services *(100% — Implemented)*
1. **Multi-Target Cargo Profiles** (`Cargo.toml`, `src/domains.rs`): `minimal-ring0` profile (verified via `cargo check --lib --features minimal-ring0`) gating heavy tools/daemons for reduced embedded footprints.
2. **Ring 3 Extraction (Ed25519-signed `.opk`)** (`userland/services/httpd_ring3.rs`, [`scripts/build_ring3_services.sh`](../../scripts/build_ring3_services.sh)): builds and packages the `httpd.opk` (`1.3 K`) microservice confined by `SyscallPolicy` and verified with Ed25519.
3. **Remove Fixed Scaling Caps (`>16` tasks & SMP)** ([`src/kernel/sched.rs`](../../src/kernel/sched.rs)): `DynamicTaskTable` with an overflow queue removing the fixed `MAX_TASKS = 16` cap, plus multi-core SMP startup via **PSCI** (AArch64) and **SBI HSM** (RISC-V 64).

### Workstream 4 — `aarch64`/`riscv64` Baselines & Device-Class Stacks *(100% — Implemented)*
1. **SBC / Raspberry Pi (`aarch64` / `riscv64`)** ([`src/arch/aarch64/`](../../src/arch/aarch64/boot.rs), [`src/arch/riscv64/`](../../src/arch/riscv64/mod.rs), `riscv64-boot/`, [`scripts/build_rpi_image.sh`](../../scripts/build_rpi_image.sh)):
   - **AArch64**: QEMU `virt` boot + **Raspberry Pi 4 / BCM2711 (`kernel8.img` + SD pack `aarch64-boot/target/rpi-sd/`)**, active 4-level MMU (`mmu.rs`), GICv2, generic timer, PL011 UART, `switch_context`, EL0/EL1 `svc`, and **PSCI `CPU_ON`** SMP.
   - **RISC-V 64**: `riscv64-boot` loader under **OpenSBI** (QEMU `virt`), active **Sv39** MMU (`satp`), **PLIC**, `ecall`, `switch_context`, and **SBI HSM (`0x48534D`)** SMP.
   - **SBC Buses** ([`src/hal/peripherals.rs`](../../src/hal/peripherals.rs), [`src/drivers/multi_device.rs`](../../src/drivers/multi_device.rs)): **SDHCI/eMMC**, **GPIO, I2C, SPI, PWM** controllers (including BCM2711 MMIO registers).
2. **Phones, Tablets & Smart TVs**: multitouch (`TouchController` / `wl_touch`), PMIC/battery/DVFS/thermal & S3/S2idle suspend, **Wi-Fi HAL** (`WifiHalDriver`), **Bluetooth HCI/BLE** (`BluetoothHciController`), **hardware DMA audio** (`AudioDmaController`), and HDMI/CEC.
3. **Automotive / Real-Time**: `SCHED_FIFO`/`EDF` scheduler classes, `hrtimer`, **CAN bus / SocketCAN** (`CanController`), deterministic **IEEE 802.1Qbv TSN Ethernet** (`TsnSchedulerController` with Gate Control List), and **hardware watchdog**.

---

## 4. Multi-Architecture QA & Verification

| Suite / Script | Target | Result |
| :--- | :--- | :--- |
| `cargo check --lib --features minimal-ring0` | Minimal microkernel profile | **PASS** |
| `./scripts/build_ring3_services.sh` | Ring 3 `httpd.opk` package | **PASS** |
| `./scripts/build_rpi_image.sh` | RPi4 `kernel8.img` + SD pack | **PASS** |
| `./scripts/multi_arch_qa.sh` | QEMU `aarch64` `virt` + `riscv64` `virt` (OpenSBI) | **PASS** |
| `./scripts/release_beta_qa.sh` | Clippy (0 warnings), **786/786 unit tests**, E2E `x86_64` & UEFI OVMF | **PASS** |
