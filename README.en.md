[Français](README.md)　·　[All guides](docs/en/_index.md)　·　[Offline manual](docs/OrbitOne.html)

![OrbitOne OS · Documentation](docs/assets/obsidian-gold.svg)

# OrbitOne OS

**Public alpha　/　1.3.0-alpha.1　/　x86-64**

OrbitOne is an experimental operating system written in Rust. Choose **Glass** for the desktop and office suite, or **Server** to manage the system from a console. Start in an isolated virtual machine.

**[Try without installing](docs/en/USB_DEPLOYMENT_GUIDE.md)**　·　**[Troubleshoot a problem](docs/en/FIELD_GUIDE.md)**　·　[Features and limits](docs/en/FEATURES.md)

For offline reading, open the [bilingual manual](docs/OrbitOne.html), select **Download raw file** and open the saved file in your browser.

**[December 31 R8 preview](releases/preview-r8/)**　·　[Test the console and Nginx](docs/en/GLASS_CONSOLE.md)　·　[R8 checksums](releases/preview-r8/SHA256SUMS.txt)

## December 28, 2026 alpha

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

## Test the R8 preview · December 31, 2026

The [R8 images](releases/preview-r8/) improve USB port handling and Intel radio startup checks. They retain the [Glass console and applications](docs/en/GLASS_CONSOLE.md) and the battery indicator. On a ThinkPad L14, try the ISO in UEFI mode without reinstalling the SSD. These native images omit Intel radio firmware. AX211 Wi-Fi association remains unavailable. Bluetooth and touchpad operation still need testing on the laptop.

| Preview | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass | [Glass ISO](releases/preview-r8/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/preview-r8/OrbitOne-Glass-LTS.img) |
| Server | [Server ISO](releases/preview-r8/OrbitOne-Server-LTS.iso) | [Server IMG](releases/preview-r8/OrbitOne-Server-LTS.img) |

Use the [R8 SHA-256 manifest](releases/preview-r8/SHA256SUMS.txt). The December 28 alpha above uses the same filenames and version number. Keep the two sets in separate folders.

[Previous R7 preview](releases/preview-r7/)

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
