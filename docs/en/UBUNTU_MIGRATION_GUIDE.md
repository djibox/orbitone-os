> **Language:** [Français](../UBUNTU_MIGRATION_GUIDE.md) | **English**

# Trial migration from Ubuntu

1. Keep the original disk disconnected. Make an offline backup and test a restore on Ubuntu. Record the file hashes, permissions and owners.
2. Boot Glass or Server on a separate test machine. Follow the [installation checklist](OrbitOne-Procedure-Installation-BareMetal-Client.md) if you need persistent storage. Installation repartitions the target. Data remains unencrypted.
3. Transfer a small non-sensitive data set using a tested [network share](LAN_ZERO_TRUST_PEER_AUTH.md). Verify contents, permissions and hashes after two boots. Revoke temporary access.
4. Keep your original applications and recovery media. General Linux binary compatibility is unproven. See [evaluation limits](QUALIFICATION_ORBITONE.md).
