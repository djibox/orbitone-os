> [Manuals](_index.md) · Explore further · **P3 preview** · [Français](../GLASS_B1_B2_P3.md)

# Glass · startup, desktop stability and hardware

**Development preview.** The public images dated December 28, 2026 do not include the B1, B2 and P3 changes described here. These checks require a build that includes them. See the [release notes](RELEASE_NOTES.md) for the published alpha.

Several builds share the name `OrbitOne-Glass-LTS.iso` and the version `1.3.0-alpha.1`. Compare all 64 SHA-256 digits with the entry for your file in [public alpha manifest](../../releases/v1.3.0-alpha.1/SHA256SUMS.txt). If they differ, check the origin of your download before booting.

## B1 · distinguish a delay from a failure

The panel tracks eleven stages. Each symbol applies to one operation. A working USB controller alone cannot tell you whether the keyboard responds.

| Symbol | Meaning |
| --- | --- |
| Green ✓ `[OK]` | Operation succeeded |
| Cyan … `[..]` or grey · `[ ]` | Running or waiting |
| Blue i `[i]` or purple ? `[?]` | Detected but unconfirmed, or unknown |
| Grey − `[-]` | Feature disabled |
| Amber ! `[!]` or red × `[X]` | Degraded operation or failure |

Once the keyboard is ready or on the main license screen, press **F2** to open the log. Browse with **↑ / ↓**. Close with **F2** or **Esc**. Pressing **Enter** inside the log does not accept the license. After sign-in **F2** opens Monitor. In the shell, `bootlog --json` shows up to 64 events, prioritizing incidents. Check `dropped` before drawing conclusions about missing entries.

Measure the time to the license screen, from acceptance to sign-in and from password confirmation to the desktop separately. Across three QEMU boots per image, the median from the first kernel marker to the license prompt fell from 5,433 ms on P2 to 360 ms on B1. The next two B1 medians were 106 ms and 946 ms. The first interval excludes firmware and loader time. Physical laptop timings remain unverified.

## B2 · check desktop responsiveness

In a test session, open Console (**F1**), Monitor (**F2**) and Files (**F3**) in turn. Save work and close each window with **Ctrl + W**. Open Settings with **F8**, save with **Enter**, then press **F8** to close. Move the pointer and enter a command. Repeat for several minutes.

The fixes cover saving settings with a USB keyboard and waking the desktop when timer interrupts stop. If the desktop freezes, record elapsed time, the last action, attached USB devices, whether the clock advances and which inputs respond. The cause of the freeze on the L14 remains unconfirmed.

## B2 · check wireless hardware

- **Wi-Fi** — Hold **W** as the UEFI loader starts and release it at kernel entry. On WiFi2 firmware the request can add about five seconds. In Console, check `wifi status --json`. The `uefi_scan` field shows `complete` on success, `not_requested` for a missed request, `unsupported` for a missing protocol, `timeout` for an expired wait or `failed` for an error. `wifi scan` recalls up to eight names seen at boot. Names can appear on serial output. Intel `8086:51f0` still lacks native live scanning and association. Plan to use Ethernet for network tests.
- **Bluetooth LE** — As an administrator, press **F8**, then **B**. Press **1** and wait for the controller to become ready. **2** starts about eight seconds of passive listening. **3** stops it and **Esc** returns to Settings. Check `bluetooth status --json` in the shell. This requires a compatible USB HCI controller with working firmware. Pairing, audio, Bluetooth keyboards and mice remain unavailable.

## P3 · isolate the touchpad from the TrackPoint

On the ThinkPad L14 tested on B2, the TrackPoint works. Using only the touchpad leaves `ps2_motion` unchanged. The `hid_i2c=true` field in `hardware qa` provides a clue. The exact touchpad model remains unknown.

1. Open **F1** and run `hardware touchpad`. Only for `needs_test` can an administrator request `hardware touchpad test` on the declared address. For `no_device`, `no_resource` or `ambiguous`, record the `[touchpad]` lines, especially `AML` and `hint`. Avoid probing arbitrary addresses.
2. Wait two seconds and run `hardware touchpad` again. The `power` and `reset` states mean initialization is underway. At `ready` the driver understands the report format. Record `i2c_motion`.
3. Slide one finger for five seconds without touching the TrackPoint. Press **↑**, then **Enter**. Check that the pointer moves **and** `i2c_motion` increases. Test physical click, TrackPoint (`ps2_motion`) and USB mouse (`usb_motion`) separately.
4. If the pointer drifts or the desktop slows, `hardware touchpad off` suspends I²C polling for the session and releases touchpad buttons. TrackPoint and USB input remain independent. **Ctrl + Left Alt + arrows** moves the pointer. **Space** with the same modifiers clicks. Add **Shift** for fine movement or a right click.

This experimental driver targets selected Lenovo systems with Intel 51xx controllers and declared ELAN or Synaptics HID over I²C devices. It does not emulate taps or multitouch gestures. Physical L14 validation is pending.

Before sharing results, remove passwords, personal identifiers, serial numbers, addresses, device names and network names. Keep the image checksum, boot mode, states and counters from before and after each test.

[Boot diagnostics](BOOT_TROUBLESHOOTING.md) · [Desktop](ORBIT_WORKSPACE.md) · [Edition qualification](QUALIFICATION_ORBITONE.md)

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.
