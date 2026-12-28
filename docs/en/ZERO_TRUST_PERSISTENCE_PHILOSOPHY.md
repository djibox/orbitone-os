> [Manuals](_index.md) · Protect · **Public alpha** · [Français](../ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md)

# Persistence and data recovery

## Identify the medium before testing

| Medium | Behavior | Check |
| --- | --- | --- |
| Blank or unrecognized disk | No snapshot area inferred from capacity | Compare all bytes against the initial image after shutdown |
| Raw ATA Primary Slave | `OrbitOne-Data-v1` marker or compatible `ORBF` DiskFS superblock | Keep a read-only copy of the original disk |
| Prepared OrbitOne MBR | MBR signature, `ORBT` disk ID and one bounded, non-overlapping `0xDB` primary partition | Verify layout and marker. The type alone is insufficient |
| Installed GPT Ext2 root | Separate mounted-root persistence path | Check the target and active root before syncing |

The kernel probes available devices by driver. A signature indicates a recognized format. It cannot establish ownership. Disconnect unrelated media during tests. `fsdisk format` rewrites the raw ATA data volume. It does not prepare UEFI media.

## Two different uses of A/B

Snapshot slots store system state. The two roots of an `--ab` installation select the kernel and root for the next boot. A snapshot cannot replace an external backup or automatic recovery to a working root.

## Monitoring data on 1.3.0-alpha.1

On x86-64, run `storage watch --json`. Check `current` and `snapshot` for the active target and last snapshot state. Monitoring responds to system events. When `machine_key` is `false`, the seal uses a built-in compatibility key. Verify the origin of the disk independently. A complete older image could still be replayed.

Unplugging and reconnecting a USB device gives it a new session identity even on the same port. If the target changes, suspend writes, inspect an offline copy and reboot with only the intended medium attached. Automatic mounting of removable media is off by default. Snapshot volume selection is independent of that setting.

A valid copy can be used when the other slot is empty or its checksum fails. Read errors, an invalid seal or ambiguous sequence numbers can block restoration. **If boot reports `persistence locked`, preserve a complete disk copy and restore a verified backup from a trusted environment.** New root password setup is blocked in this state.

Jobs saved with `crontab save` stay inactive after reboot. Root can review them with `crontab saved` and load them into an empty table with `crontab load`.

The [Glass vault](ORBIT_WORKSPACE.md) protects office documents saved after activation and their history. Protect exported copies and older plaintext snapshots separately.

## Recovering an old image

1. Keep a full read-only copy. Unmarked images may still contain valid data that the new detector cannot see.
2. Never force detection by writing sector zero. Examine the copy with the version that created it and verify an external backup.
3. Prepare separate media, restore verified files and check permissions across two boots. Automated migration remains unqualified.

The [BIOS tests](QUALIFICATION_ORBITONE.md) cover write refusal, normal shutdown, a simulated interruption and virtual USB replacement. Recovery from actual power loss still needs testing. Data remains unencrypted and the installer refuses `--encrypt`.
