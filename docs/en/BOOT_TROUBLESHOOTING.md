> [Manuals](_index.md) · Troubleshoot · **Public alpha** · [Français](../BOOT_TROUBLESHOOTING.md)

# Boot troubleshooting

**[Choose a symptom](FIELD_GUIDE.md)** · USB drive, license, touchpad, desktop, Wi-Fi, Bluetooth and recovery.

## Isolate a fault without reinstalling

1. Verify the image against the [release manifest](../../releases/v1.3.0-alpha.1/SHA256SUMS.txt). Capture the last visible state and redact private information.
2. At the license screen, try an arrow key. On the desktop, try **F1** and `hardware qa`. Check the TrackPoint, touchpad and wired mouse separately. One working pointer cannot validate all three devices.
3. If the desktop freezes, record whether the clock advances, whether the keyboard responds and whether you just saved settings. Use `hardware touchpad` only on [P3 development images](GLASS_B1_B2_P3.md).

Start on a test PC. Keep the first error, boot mode, model and media digest. Avoid formatting drives during diagnosis.

| Observation | Check | Action |
| --- | --- | --- |
| Startup stops before the license prompt | Check the first error and the [expected startup log](QUALIFICATION_ORBITONE.md) | If the log shows a refused init program, check the image checksum and boot order. Keep the disk intact. |
| USB drive missing from the UEFI menu | Check the digest and source file | Prepare the hybrid ISO with the [USB guide](USB_DEPLOYMENT_GUIDE.md). The raw BIOS file is distinct. |
| Loader starts without a kernel | Check `EFI/ORBITONE/KERNEL.ELF` and `EFI/BOOT/BOOTX64.EFI` | Download the complete ISO and verify its digest. |
| Installer reports an incomplete kernel | Check for BIOS boot | Boot complete UEFI media. Do not force a write. |
| No desktop | Check `profile status`, GOP and license step | Server uses the console. For Glass check display and session. |
| No persistence | Inspect media and boot mode | Blank disks receive no snapshots. Preserve any old image for migration. |
| Failure after selecting B | Inspect `install slot status <idx> --json` from rescue media | Preview `install slot rollback <idx>`. Automatic recovery is unqualified. |
| Shell stops at `[More]` | Check the pager prompt | Press `q` before the next command or Space to continue. |

Check the [test matrix](QUALIFICATION_ORBITONE.md). Remove passwords, tokens and personal data before sharing logs.

**Before reinstalling** · If only the TrackPoint works or a radio remains inactive, record your build and check the [L14 findings](QUALIFICATION_ORBITONE.md). The [newer diagnostics](GLASS_CONSOLE.md) require a different build. Reinstalling the same image does not add drivers.
