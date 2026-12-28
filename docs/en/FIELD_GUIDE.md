> [Manuals](_index.md) · Troubleshoot · **Public alpha** · [Français](../FIELD_GUIDE.md)

# Troubleshoot without reinstalling

Start with the simplest check. Record the result before switching devices. **P3 development** paragraphs apply only to development builds. Verify the media SHA-256 before choosing a procedure.

## 1 · The USB drive is missing

**Check** — Remove other USB drives, connect the drive directly to the PC and open the boot menu. For UEFI, check that you used the hybrid ISO and compared its SHA-256 with the manifest for the same revision.

**If it appears** — Select the UEFI entry. Wait for the license screen.

**Otherwise** — Try another port. Stop if you cannot identify the drive. Leave partitions unchanged. Writing the image again would erase the USB drive.

## 2 · The license screen looks frozen

**Check** — Press ↓ once without confirming a choice. Watch the selection and power light.

**If the selection moves** — The keyboard responds. Review the agreement before deciding.

**Otherwise** — Try a wired USB keyboard. If the PC powers off, record the last visible message and stop the trial.

**P3 development** — F2 opens the log on the main license screen. Esc closes it. Record the first failed stage.

## 3 · The touchpad is unresponsive

**Check** — Open Glass Console with F1 and run `hardware qa`. Slide one finger on the touchpad for five seconds. Then test the TrackPoint alone, followed by a USB mouse alone.

**If only the TrackPoint works** — Keep using it. The `ps2_motion` count can change with TrackPoint movement even when the touchpad is inactive.

**Otherwise** — If the keyboard also freezes, see guide 4. No formatting is necessary.

**P3 development** — Run `hardware touchpad`. Only at `needs_test` can an administrator run `hardware touchpad test`. Wait two seconds and check again. At `ready`, check for pointer movement and an increase in `i2c_motion` using only the pad. Test clicking separately. If the pointer drifts, `hardware touchpad off` suspends I²C polling.

## 4 · The desktop freezes

**Check** — Watch the clock, move the pointer and try F1. Note the time since sign-in and the last window used.

**If Console responds** — Save accessible documents. Close only the affected window with Ctrl + W and check the keyboard.

**Otherwise** — Record attached USB devices and the last action. Redact personal details from photos. Forcing power off can lose unsaved changes.

## 5 · Wi-Fi will not connect

**Check** — In the shell, run `wifi status`. Record the adapter model and connection state.

**If you see a network** — Check the interface and address with `ifconfig`. A network name alone cannot confirm connectivity.

**Otherwise** — Prepare a compatible Ethernet adapter. Intel 8086:51f0 still lacks native Wi-Fi association.

**P3 development** — Hold W as the UEFI loader starts to request a survey on WiFi2 firmware. After sign-in, `wifi status --json` reports the result. `uefi_scan=complete` confirms a boot survey. Hide network names before sharing.

## 6 · Bluetooth is missing

**Check** — Use a built-in or USB keyboard to sign in. The public alpha does not support Bluetooth pairing.

**If you have a USB receiver** — Check whether the device works in USB HID mode.

**Otherwise** — Keep a wired device available. Bluetooth audio and input devices remain unavailable.

**P3 development** — In Glass, press F8 then B as administrator. Press 1 and wait until the controller is ready. Press 2 to listen for advertisements, 3 to stop, then Esc to return. `bluetooth status --json` reports USB HCI controller status.

## 7 · My files disappeared

**Check** — Stop writing to the affected drive. Verify the account, folder and boot media. In-memory sessions can lose data after reboot.

**If a backup exists** — Restore a copy to another drive and open a sample file before resuming work.

**Otherwise** — Preserve the disk. Avoid formatting, installing or synchronizing. Seek assistance and include the boot mode and last known location.
