> [Manuals](_index.md) · Discover · **Public alpha** · [Français](../RELEASE_NOTES.md)

# OrbitOne OS 1.3.0-alpha.1

December 28, 2026 · x86-64 · [Versioned images and checksums](../../releases/v1.3.0-alpha.1/) · [Test results](QUALIFICATION_ORBITONE.md)

## R7 preview · December 31, 2026

Download the [R7 images and checksums](../../releases/preview-r7/) separately from the December 28 alpha. The version string is unchanged. Use the checksums in the same folder as the images. The [Glass guide](GLASS_CONSOLE.md) covers the Nginx TCP test and laptop diagnostics. These development images are for isolated tests. The ThinkPad L14 still needs on-device testing.

## Documentation update on December 31, 2026

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.

QEMU testing covered keyboard and pointer completion in the new console. Local apps ran again after rebooting with a test volume. These results do not apply to the alpha downloads.

## Documentation update on December 28, 2026

All four images and checksums remain unchanged. The [Glass B1, B2 and P3 preview](GLASS_B1_B2_P3.md) covers work completed after this release. Builds can report the same `version`. Check the full SHA-256 of each file.

## Choose an edition

**Glass** includes the desktop and office suite. **Server** starts in the console. Start in an isolated VM with no production disks attached. Use the ISO for UEFI or the IMG for BIOS. The filenames retain the LTS suffix. This alpha is for evaluation only.

## Try the Glass applications

Press **F7**, type the application name and press Enter. Save with **Ctrl+S** and locate your file with **F3**. The [desktop guide](ORBIT_WORKSPACE.md) covers shortcuts and limits.

| Application | Sample task | What to check |
| --- | --- | --- |
| OText | Create two sections, insert a page break and open the table of contents | Review changes and compare page breaks in the PDF |
| OTab | Total values across sheets and group rows | Check results in the native workbook. Formulas export to XLSX as text |
| OPrez | Add speaker notes and reveal items in stages | Review the exported presentation before sharing |
| OMail | Create a draft, schedule an appointment and open the agenda | Check the times in the ICS file. The built-in application works offline |

PDF, Office and ICS exports are unencrypted even when the working document is in the vault. EML drafts can include blind copy recipients. Keep originals and review copies before sharing. Layout can change when exchanging documents with other suites.

## Startup and access

The initialization program runs with limited privileges before configuration takes effect. The DHCP server remains off at startup. TCP port 22 is closed. The SSH diagnostic provides no remote login. See the [services guide](services-configuration-guide.md).

## Moving from an earlier version

Keep the original medium and its checksum. Verify an offline restore, then boot this release from separate media. Record `version`, `profile status` and `hardware qa`. Check that a sample file survives a restart before transferring data. In-place migration remains unqualified.

**[Installation](OrbitOne-Procedure-Installation-BareMetal.md) erases the target disk and leaves Data unencrypted.** The [six virtual boots](QUALIFICATION_ORBITONE.md) do not cover installation on a physical PC.
