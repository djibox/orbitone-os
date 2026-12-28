> [Français](../QUALIFICATION_ORBITONE.md) · **English**

# Image verification · December 28, 2026

These results apply to the [four current files](../../releases/SHA256SUMS.txt). Both x86-64 editions were tested with QEMU, Q35, one virtual CPU, 1 GiB of memory and no network adapter.

| Firmware | Medium | Glass | Server |
| --- | --- | --- | --- |
| UEFI | ISO as a virtual optical disc | Pass | Pass |
| UEFI | ISO attached as a raw disk | Pass | Pass |
| BIOS | IMG attached as a raw disk | Pass | Pass |

The serial log must show the expected active profile and `[boot] startup complete`. UEFI must also report `[uefi] GOP framebuffer`. A panic, fatal page fault, unexpected shutdown or timeout fails the test.

The kernel supervisor reaches the license prompt. The default `/bin/init` entry is a text placeholder. The executable check refuses it. DHCP configuration is isolated. Network service availability was outside the scope of these tests.

## Before going further

A virtual disk test cannot validate a physical USB controller. Test display, keyboard, storage and networking separately. Use the [acceptance sheet](OrbitOne-Procedure-Installation-BareMetal-Client.md) on a disposable machine. Power loss, unattended recovery, Wi-Fi, Bluetooth and sustained workloads still require testing. Keep sensitive data off these images. The installer refuses `--encrypt` and the Data partition is unencrypted.
