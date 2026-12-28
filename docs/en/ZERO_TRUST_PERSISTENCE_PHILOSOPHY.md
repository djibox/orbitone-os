> [Français](../ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) · **English**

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

## Recovering an old image

1. Keep a full read-only copy. Unmarked images may still contain valid data that the new detector cannot see.
2. Never force detection by writing sector zero. Examine the copy with the version that created it and verify an external backup.
3. Prepare separate media, restore verified files and check permissions across two boots. Automated migration remains unqualified.

The BIOS [qualification tests](QUALIFICATION_ORBITONE.md) check refusal to write and recovery from a normal shutdown. They do not exercise power loss. Data stays unencrypted and the installer refuses `--encrypt`.
