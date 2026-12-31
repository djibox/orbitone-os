> [Manuals](_index.md) · Discover · **Public alpha** · [Français](../QUALIFICATION_ORBITONE.md)

# OrbitOne 1.3.0-alpha.1 · Image verification

## R7 preview · December 31, 2026

The four files in the [R7 manifest](../../releases/preview-r7/SHA256SUMS.txt) passed eight QEMU boot checks. Each edition booted its IMG in BIOS mode and its ISO in UEFI mode as an optical disc, a raw disk and a virtual USB drive. All eight boots reached the license screen with the expected profile.

Glass tests covered installation and persistence of Nginx and MicroPython, virtual hosts, TLS 1.3 and reverse proxying on an isolated network. Native Wi-Fi association remains unavailable. Bluetooth and touchpad operation on the ThinkPad L14 still need on-device testing.

## December 28, 2026 alpha

**Scope** · The six boots below apply only to the public files identified by their checksums. The timing and input tests in the [development guide](GLASS_B1_B2_P3.md) used different images. Touchpad operation on the physical L14 remains unverified.

These results apply to the [four alpha files](../../releases/v1.3.0-alpha.1/SHA256SUMS.txt). Both x86-64 editions were tested with QEMU, Q35, one virtual CPU, 1 GiB of memory and no network adapter.

| Firmware | Medium | Glass | Server |
| --- | --- | --- | --- |
| UEFI | ISO as a virtual optical disc | Pass | Pass |
| UEFI | ISO attached as a raw disk | Pass | Pass |
| BIOS | IMG attached as a raw disk | Pass | Pass |

The serial log must show the expected active profile and `[boot] startup complete`. UEFI must also report `[uefi] GOP framebuffer`. A panic, fatal page fault, unexpected shutdown or timeout fails the test.

All six boots reached the license prompt. The serial logs show `[init] /bin/init ring3 exit=0`, then `[init] config applied=7 isolated=0 dhcp_server=false` before startup completes. The DHCP server stays off. These tests stop before sign-in and do not cover network services.

## Verified files

Each boot used a fresh VM with TCG and CPU model `max`. UEFI used OVMF with a separate copy of firmware variables for each run. Each ISO contains the same EFI loader and kernel in its EFI System Partition and ISO filesystem. The BIOS boot image matches the separate IMG outside the boot information table.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| OrbitOne-Glass-LTS.img | 8544768 | `8d4decab4186dd041361ce6d7ce17bbef912888687638b0cf5be8070f249c3e1` |
| OrbitOne-Glass-LTS.iso | 34603008 | `725dc5565f78a34b2883eea776be13ce87307c2c5ab2cb8b5beb7aec7af53da1` |
| OrbitOne-Server-LTS.img | 6865920 | `bb177d0a7e253b0aa9c4c429b74c0fec64cda8049b87dd27f0ee880093718bfc` |
| OrbitOne-Server-LTS.iso | 31457280 | `07c5571e5311d11f05a9926b46d8dc0fd5de682c387a37d43a4dc30d1372faf1` |

## Before going further

A virtual disk test cannot validate a physical USB controller. Test display, keyboard, storage and networking separately. Use the [acceptance sheet](OrbitOne-Procedure-Installation-BareMetal-Client.md) on a disposable machine. Power loss, unattended recovery, Wi-Fi, Bluetooth and sustained workloads still require testing. Keep sensitive data off these images. The installer refuses `--encrypt` and the Data partition is unencrypted.

## Development tests on December 31, 2026

A different build passed eight QEMU boots including two virtual USB boots. Glass testing covered the [console, apps and Energy panel](GLASS_CONSOLE.md). The six public alpha results above remain unchanged. On a physical ThinkPad L14 trial, the TrackPoint worked while the touchpad, Wi-Fi and Bluetooth remained unavailable. Check essential devices before installing.
