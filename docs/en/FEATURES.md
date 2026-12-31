> [Manuals](_index.md) · Discover · **Public alpha** · [Français](../FEATURES.md)

# Available features and limitations

Compare the full image checksum with its manifest. Both builds can report `1.3.0-alpha.1`. Lab results apply only to the tested configuration.

## Public alpha

| Feature | Status | Scope |
| --- | --- | --- |
| Startup | ✓ Validated in QEMU | Six boots to the license screen across Glass and Server |
| Glass desktop | ● Available | Compatible display, F7 for the launcher |
| OText, OTab, OPrez and OMail | ● Available | Local work, check exports before sharing. OMail operates offline |
| Disk installation | ! Warning | The target disk is erased. Data remains unencrypted. Use a test disk |
| Native Intel 51f0 Wi-Fi connectivity | — Unavailable | Plan for compatible Ethernet |
| Bluetooth pairing | — Unavailable | Use wired peripherals |

## Development preview

| Feature | Status | Check |
| --- | --- | --- |
| Eleven-stage log | ◇ In development | B1 and later, F2 on the license screen |
| Window stability | ✓ Verified in the B2 QEMU scenarios | Sustained physical laptop use still needs testing |
| Boot-time Wi-Fi survey | ◐ Experimental | B2 and later, requires UEFI WiFi2 firmware |
| Bluetooth LE discovery | ◐ Experimental | B2 and later, compatible USB HCI adapter |
| HID over I²C touchpad | ◐ Experimental | P3, motion and click still need testing on the ThinkPad L14 |

[Test results](QUALIFICATION_ORBITONE.md) · [Troubleshooting](FIELD_GUIDE.md) · [Development procedure](GLASS_B1_B2_P3.md)

## December 31 Glass preview

These features require a development build. [Read the walkthrough](GLASS_CONSOLE.md).

| Feature | Trial | Limit |
| --- | --- | --- |
| Console | Complete commands and paths | No Python code diagnostics |
| Local applications | Install Nginx and MicroPython offline | R7 adds experimental Nginx networking. MicroPython has no pip |
| Power | Check the battery level and charging status | Depends on sensors |
