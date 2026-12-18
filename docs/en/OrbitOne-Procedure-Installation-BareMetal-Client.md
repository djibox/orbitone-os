> **Language:** [Français](../OrbitOne-Procedure-Installation-BareMetal-Client.md) | **English**

# OrbitOne OS - Client Guide & Bare-Metal Deployment

Date: 2026-09-11  
Project version: v0.2.1-enterprise

## Executive Summary

OrbitOne OS can be booted directly on a real computer (x86_64 PC with BIOS Legacy/CSM mode) for technical validation scenarios, industrial infrastructure, or embedded deployment.

On bare metal, OrbitOne provides:
- Deterministic boot with full diagnostics (12 stages),
- Interactive shell console equipped with **102 commands** and a full-screen editor (`edit`/`nano`),
- **OrbitGUI 2.0** graphics server and compositor (`gui start`),
- **Ext2** filesystem on ATA disk with dynamic mounting (`mount`, `umount`),
- Ethernet e1000 network connectivity and POSIX BSD sockets.

## What You Can Do Today

- Build a bootable binary image and write it to a USB drive.
- Boot directly on physical hardware without a virtual machine.
- Test hardware devices (`pcilist`, `cpu`, `memory`, `rtc`).
- Launch TrueColor graphics mode (`gui start` / `gui demo`).
- Run the full torture-test suite (`stress --all`, `audit`).

## What Not to Expect at This Stage

- A permanent Windows/Linux-style installation with a wizard.
- A desktop application environment.
- Complete coverage of all consumer hardware.

## Quick Procedure (10–20 Minutes)

### 1. Prepare the Environment

```bash
cargo install bootimage
```

### 2. Build the Image

```bash
cd /path/to/OrbitOne
cargo bootimage
```

Produced image:

```text
target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
```

### 3. Preliminary VM Verification (Recommended)

```bash
cargo run
```

### 4. Create a Bootable USB Drive

Warning: the command below completely erases the target drive.

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
sudo dd if=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Replace `/dev/sdX` with the actual USB disk (not a partition like `/dev/sdX1`).

### 5. Boot from the USB Drive

- Open the boot menu (F12/Esc/F10 depending on the machine).
- Select the USB drive.
- If needed: disable Secure Boot and enable Legacy/CSM mode
  (native UEFI booting is not supported).

### 6. Minimal Functional Validation

Once the prompt is visible:

```text
help
status
health
info
explain status
```

Then run a quick filesystem test:

```text
cd /tmp
mkdir demo
cd demo
touch note.txt
write note.txt hello
cat note.txt
```

## Expected Result

The test is considered successful if:
- the kernel boots to the prompt,
- the health commands (`status`, `health`) respond,
- basic operations on `/tmp` work,
- no critical panic is observed.

## Test Industrialization

To standardize hardware validations:
- `scripts/capture_baremetal_logs.sh`
- `scripts/baremetal_validation_report.sh`

Examples:

```bash
./scripts/capture_baremetal_logs.sh /tmp/serial.log
./scripts/capture_baremetal_logs.sh /tmp/serial.log --json
./scripts/baremetal_validation_report.sh
```

## Project Recommendation

For a product trajectory, keep this 2-step approach:
1. VM validation (fast, reproducible).
2. Bare-metal validation across a panel of machines (reliability, compatibility).

## References

- `docs/kernel-installation-usage.md`
- `docs/reference/command-reference.md`
- `docs/phase-1-backlog-baremetal.md`
- `scripts/smoke_boot_hw_vm.sh`
- `scripts/capture_baremetal_logs.sh`
- `scripts/baremetal_validation_report.sh`
