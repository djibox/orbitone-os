[Français](README.md)　·　[All guides](docs/en/_index.md)　·　[Offline manual](docs/OrbitOne.html)

![OrbitOne OS · Documentation](docs/assets/obsidian-gold.svg)

# OrbitOne OS

**Public alpha　/　1.3.0-alpha.1　/　x86-64**

OrbitOne is an experimental operating system written in Rust. Choose **Glass** for the desktop and office suite, or **Server** to manage the system from a console. Start in an isolated virtual machine.

**[Try without installing](docs/en/USB_DEPLOYMENT_GUIDE.md)**　·　**[Troubleshoot a problem](docs/en/FIELD_GUIDE.md)**　·　[Features and limits](docs/en/FEATURES.md)

For offline reading, open the [bilingual manual](docs/OrbitOne.html), select **Download raw file** and open the saved file in your browser.

## Choose a test image

| Edition | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass · desktop | [Glass ISO](releases/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/OrbitOne-Glass-LTS.img) |
| Server · console | [Server ISO](releases/OrbitOne-Server-LTS.iso) | [Server IMG](releases/OrbitOne-Server-LTS.img) |

[Release notes](docs/en/RELEASE_NOTES.md) · [Versioned images](releases/v1.3.0-alpha.1/) · [First session](docs/en/MASTER_BOOK.md)

> [!WARNING]
> Writing erases the USB drive. Installation repartitions the target and leaves Data unencrypted. Use blank media and a verified backup. The LTS filename label carries no production support guarantee.

Use **Download raw file** to save your image and its [SHA-256 manifest](releases/SHA256SUMS.txt). Run `sha256sum OrbitOne-Glass-LTS.iso` on Linux, `shasum -a 256 OrbitOne-Glass-LTS.iso` on macOS or `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` in PowerShell. Substitute your filename and compare the full digest. Stop on a mismatch.

## Explore Glass

Press **F7**, enter `otext` and confirm. Save a sample document with **Ctrl + S**, then open it again with **F3**.

[![Glass desktop preview in QEMU](docs/screenshots/orbit-workspace-dark.png)](docs/en/ORBIT_WORKSPACE.md)

[Desktop and office](docs/en/ORBIT_WORKSPACE.md) · [Server administration](docs/en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md) · [Commands](docs/reference/command-reference.md)

## Track development

**[Console, apps and battery preview](docs/en/GLASS_CONSOLE.md)** · The December 31 guide covers completion, local Nginx, MicroPython and the Energy panel. The downloads above still provide the December 28 alpha.

The [six QEMU boots](docs/en/QUALIFICATION_ORBITONE.md) cover the public images. The [B1, B2 and P3 changes](docs/en/GLASS_B1_B2_P3.md) are separate from these downloads.

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
