> [Manuals](_index.md) · Get started · **Public alpha** · [Français](../USB_DEPLOYMENT_GUIDE.md)

# Prepare test USB media

**Trial without installation** · For a desktop on a UEFI PC, choose `OrbitOne-Glass-LTS.iso`. For console only, use `OrbitOne-Server-LTS.iso`. Use IMG files for BIOS.

1. Compare all 64 SHA-256 digits with the manifest for this exact build. On Windows, run `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` in PowerShell, adjusting the filename. On macOS, use `shasum -a 256` and on Linux `sha256sum` followed by the filename. Stop on any mismatch.
2. **Writing erases the selected drive.** Check its model and capacity. In Rufus, select the empty drive and the ISO. Choose DD mode if offered.
3. Select the drive’s UEFI entry. Read the license before deciding. Leave the installer closed. If startup fails, see the [troubleshooting guides](FIELD_GUIDE.md).

For [1.3.0-alpha.1](RELEASE_NOTES.md), use a separate test drive. Keep the old medium and its own checksum file together.

## Choose the right file

The hybrid ISO contains the UEFI loader `EFI/BOOT/BOOTX64.EFI` and the kernel `EFI/ORBITONE/KERNEL.ELF`. The `.img` is a raw copy of the BIOS boot image. Renaming an image cannot change its boot mode. `LTS` is part of the filename.

## Verify the download

Compare the SHA-256 digest with the [manifest](../../releases/v1.3.0-alpha.1/SHA256SUMS.txt) from the same revision. See [download instructions](../../README.en.md). Stop on a mismatch.

## Write and verify

**Writing an image erases the entire selected drive.** Disconnect other removable media. Compare model, serial and capacity before and after insertion with `lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINTS`, `diskutil list external` or `Get-Disk`. Stop if identity remains uncertain.

Use an image writer in raw mode with verification. Select the ISO and the entire USB drive. Copying a file into a partition is insufficient. Eject after verification.

## Persistence and boot

ISO mode does not create a snapshot partition. The kernel no longer allocates the end of an unmarked disk. Never add a marker by hand to force recognition of an old volume.

Select the USB drive’s UEFI entry. Check the profile and payload using [boot troubleshooting](BOOT_TROUBLESHOOTING.md). [Disk installation](OrbitOne-Procedure-Installation-BareMetal.md) is a separate operation.

**Check the build.** Compare your file with the [public checksums](../../releases/SHA256SUMS.txt). Another build may have the same name and version. The [December 31 guide](GLASS_CONSOLE.md) covers features in development.
