[Français](README.md) · **English**

# OrbitOne OS

**x86-64 test images · December 28, 2026 · Kernel 1.3.0-alpha.1**

**In development** · The [Glass B1, B2 and P3 guide](docs/en/GLASS_B1_B2_P3.md) covers the new boot log, desktop freeze fixes, wireless diagnostics and experimental touchpad driver. The downloads below do not include these changes.

Choose Glass for the [desktop](docs/en/ORBIT_WORKSPACE.md) or Server for a console. Start in an isolated virtual machine. These builds are for evaluation. The LTS filename does not imply production qualification.

[Release notes](docs/en/RELEASE_NOTES.md) · [Versioned images](releases/v1.3.0-alpha.1/) · [First session](docs/en/MASTER_BOOK.md)

| Edition | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass · desktop | [Glass ISO](releases/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/OrbitOne-Glass-LTS.img) |
| Server · console | [Server ISO](releases/OrbitOne-Server-LTS.iso) | [Server IMG](releases/OrbitOne-Server-LTS.img) |

## Verify and boot

1. Download the image and [SHA256SUMS.txt](releases/SHA256SUMS.txt) from the same revision. On GitHub, open the file and select **Download raw file**.
2. Run `sha256sum OrbitOne-Glass-LTS.iso` on Linux, `shasum -a 256 OrbitOne-Glass-LTS.iso` on macOS or `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` in PowerShell. Substitute your filename and compare the full digest. Stop on a mismatch.
3. Use UEFI for the ISO or attach the IMG as a raw BIOS disk. After sign-in check `version`, `profile status` and `hardware qa`. See the [six boot tests](docs/en/QUALIFICATION_ORBITONE.md).

**Writing the ISO erases the USB drive. Disk installation repartitions the target. Data remains unencrypted.** Use disposable media and keep a verified offline backup.

[Manuals](docs/en/_index.md) · [USB guide](docs/en/USB_DEPLOYMENT_GUIDE.md) · [Troubleshooting](docs/en/BOOT_TROUBLESHOOTING.md) · [License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
