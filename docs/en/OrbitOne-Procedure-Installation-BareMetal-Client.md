> [Manuals](_index.md) · Get started · **Public alpha** · [Français](../OrbitOne-Procedure-Installation-BareMetal-Client.md)

# Test workstation acceptance sheet

December 28, 2026 · OrbitOne OS 1.3.0-alpha.1 · Technical evaluation

Record keyboard, TrackPoint, touchpad and USB mouse results separately. Include time to any freeze and the media SHA-256. Mark missing devices as untested.

## Before the session

Use an x86-64 lab PC, an empty USB drive and, only for installation trials, a separate disposable target. Keep an offline backup and verify a restore. Exclude production accounts and data. The Data partition remains unencrypted.

## First trial without installing

1. Obtain a Glass or Server test image with its reference digest. Verify the copy with the test owner.
2. Follow the [USB guide](USB_DEPLOYMENT_GUIDE.md) and select the USB drive’s UEFI entry.
3. Read the license and follow first sign-in. Glass needs a compatible display. Server uses the console.
4. Record `version`, `profile status` and `hardware qa`. Check keyboard input, display and `shutdown`.
5. If the PC boots from USB again, check the selected medium before installing. That boot does not validate the internal disk.

## Decision

For an authorized destructive trial, have the operator follow the [technical procedure](OrbitOne-Procedure-Installation-BareMetal.md). Stop writes on any discrepancy and keep redacted logs. QEMU results do not validate radio connectivity, battery life or recovery from a physical failure.

Record the date, model, firmware, edition, digest, two boots without USB and first reproducible fault. [Qualification](QUALIFICATION_ORBITONE.md) remains open.
