> [Manuals](_index.md) · Explore further · **Public alpha** · [Français](../ORBITONE_VS_LINUX_MAC.md)

# Comparing OrbitOne with Linux, Windows, macOS and HarmonyOS

No shared campaign currently supports a ranking. [OrbitOne results](QUALIFICATION_ORBITONE.md) measure local scenarios. Identify the exact OS version, including the Linux distribution, and choose workloads available on the platforms being compared.

## Protocol

1. Record processor, memory, storage, firmware, drivers, network, display, temperature, power policy, active services and data set. Match hardware where possible. Separate incompatible devices and virtual machines.
2. Define completion and failure thresholds before collecting data. Run at least twenty cold trials per setting, alternate test order and keep failed attempts.
3. Report median, p95, attempts and success rate. Record unavailable features explicitly. They cannot be scored as zero latency.

| Metric | Start and outcome |
| --- | --- |
| [Office applications](ORBIT_WORKSPACE.md) | Open a fixed document set, edit, save, reopen and compare exported text, values and layout. Record missing features separately |
| Boot | Power on through the first successful interactive command. Distinguish serial readiness from desktop usability |
| Memory | Idle resident memory after a fixed interval and peak under identical load |
| Storage | Read, write and sync an identical corpus. Verify digests after reboot |
| Network | Useful throughput, errors, latency and reconnection between the same hosts |
| Desktop and mobile | Render delay, dropped frames, battery life at fixed brightness and successful resumes |
| Reliability | Incidents over 72 hours and time to restore a verified backup |

## Result record

Keep the date, version, protocol, hardware, redacted raw data, valid trial count, errors and limitations. OVMF host time includes QEMU launch. Physical boot times belong in a separate series.
