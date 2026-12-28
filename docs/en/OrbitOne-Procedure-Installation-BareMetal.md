> [Manuals](_index.md) · Get started · **Public alpha** · [Français](../OrbitOne-Procedure-Installation-BareMetal.md)

# OrbitOne OS on a test PC

Before writing to disk, boot from USB and check text input and pointer movement with each required device. If the system freezes, pause the trial and follow [boot diagnostics](BOOT_TROUBLESHOOTING.md).

December 28, 2026 · Kernel `1.3.0-alpha.1` · Development target `1.3.0-beta`

## Prepare a reversible trial

Use an x86-64 lab PC, UEFI boot media and an expendable target disk. Back up files and verify a restore on another device. Disconnect all disks you intend to keep. Installation repartitions the entire target. Dual boot is unqualified and the Data partition stays unencrypted.

Start with the [USB guide](USB_DEPLOYMENT_GUIDE.md). Test the same edition with OVMF. The OVMF probe checks the loader and kernel. Writing the ISO and booting the PC without the USB drive are separate trials.

## Check the target before writing

1. Select the UEFI entry in the firmware boot menu. Confirm GOP and a complete kernel. The raw BIOS image lacks the full installation payload.
2. Read the license and accept only if you agree. Then sign in locally as root. Stop if the drive identity is uncertain.
3. Run these commands inside OrbitOne. Replace `<idx>` with the index that matches the recorded model and capacity. Indices may change on reboot.

```text
hardware qa
install list --json
install preflight <idx> --ab --json
```

Stop if the disk is missing, ambiguous, undersized, locked or contains another OS. Each Ext2 partition is limited to 2 TiB. Leave `--force` off because it permits overwriting another OS. `install quick` requires exactly one detected disk.

## Install on the disposable target

**The first command below erases the target.** This example requests two system slots. For a standard layout omit `--ab` from both preflight and installation and skip slot status.

```text
install target <idx> --ab --confirm
install verify <idx>
install slot status <idx> --json
```

The installer prepares GPT, a FAT ESP and Ext2 roots. With A/B, check both kernels and the selected root. The installer rejects `--encrypt` before writing until key recovery is available. Review errors before attempting another installation.

## Verify across two boots

Remove the boot medium. Check the active root, accounts, `/etc` and a harmless test file under `/home`. Repeat after a complete shutdown. `install verify <idx>` requires root and inspects the disk. `install sync <idx>` writes current administrative state to the selected root. Do not sync from an empty rescue session.

`install slot rollback <idx>` previews the next boot selection. Review it before considering `--confirm`. Selection is manual. If boot fails, use rescue media and retain a disk copy. Signed upgrades, power loss recovery and migration from older images remain unqualified.

Record the hardware, firmware, image digests, revision and first failure in the [qualification report](QUALIFICATION_ORBITONE.md).
