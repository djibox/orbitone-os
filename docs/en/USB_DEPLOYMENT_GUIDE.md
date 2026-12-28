> [Français](../USB_DEPLOYMENT_GUIDE.md) · **English**

# Prepare test USB media

Two ISOs can share a name and version. Compare the full checksum before writing and keep the manifest with the image. The [B1, B2 and P3 tests](GLASS_B1_B2_P3.md) require development media.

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
