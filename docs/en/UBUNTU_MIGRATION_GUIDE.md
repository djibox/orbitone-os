> [Manuals](_index.md) · Get started · **Public alpha** · [Français](../UBUNTU_MIGRATION_GUIDE.md)

# Trial migration from Ubuntu

1. On Ubuntu, make an offline backup and test restoration on separate media. Record file hashes, permissions and owners. Power down and disconnect the original disk before testing installation.
2. Boot Glass or Server on a separate test machine. Follow the [installation checklist](OrbitOne-Procedure-Installation-BareMetal-Client.md) if you need persistent storage. Installation repartitions the target. Data remains unencrypted.
3. Transfer a small non-sensitive data set using a tested [network share](LAN_ZERO_TRUST_PEER_AUTH.md). Verify contents, permissions and hashes after two boots. Revoke temporary access.
4. Keep your original applications and recovery media. General Linux binary compatibility is unproven. See [evaluation limits](QUALIFICATION_ORBITONE.md).

## Checks for 1.3.0-alpha.1

- Use a tested Ethernet link. Check detection of the target disk and network adapter with `hardware qa`.
- Keep Ext4, Btrfs, XFS, LVM and LUKS volumes on Ubuntu and prepare file copies there. Leave passwords, private keys and account databases behind.
- Recreate accounts with limited privileges. Start with read-only sharing. SSH and SFTP are unavailable.
- Open a sample of each document type on the receiving computer. [Office exports](ORBIT_WORKSPACE.md) remain unencrypted and XLSX formulas are text.
- If checksums, permissions or contents differ, stop the trial and return to the verified backup.
