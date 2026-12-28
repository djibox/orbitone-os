> [Manuals](_index.md) · Explore further · **Public alpha** · [Français](../ARCHITECTURE.md)

# OrbitOne OS — System Architecture, Security, Performance & UX

When reading diagnostics, distinguish controller detection, device identification and actual input events. The [development guide](GLASS_B1_B2_P3.md) covers PS/2, USB and HID over I²C and explains the difference between a UEFI survey and native Wi-Fi reception.

Glass and Server share the modular x86-64 kernel. Ring 3 programs use task policies, bounded user copies and an ABI preserved across fork. The synchronization lock is released before interrupts are restored. Interrupt depth is tracked per CPU. AArch64 and RISC-V validation covers dedicated QEMU boot kernels.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

## Checkpoints for version 1.3.0-alpha.1

| Component | Behavior | Check |
| --- | --- | --- |
| Boot | UEFI ISO and legacy BIOS IMG. Distribution images target x86-64. | Compare checksums before boot, then check `version` and `profile status`. |
| Session | Glass offers [Orbit Workspace](ORBIT_WORKSPACE.md) on compatible displays. Server uses the console. | If `service status --json` reports `maintenance`, inspect the log before retrying with a trusted image. |
| Storage | The installed root and data snapshots have separate lifecycles. | Read the [persistence guide](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) and check `storage watch --json`. |
| Network | Service configuration, firewall rules and peer permissions are separate checks. | Verify [services](services-configuration-guide.md) and [LAN permissions](LAN_ZERO_TRUST_PEER_AUTH.md). |

## Desktop and documents

The tiling service proposes a layout that Glass validates before moving windows. Glass controls input and rendering. Windows retain their positions if the service is unavailable.

OText, OTab, OPrez and OMail each use a separate Ring 3 worker. Only the active document can be analyzed. For calculations across worksheets, OTab supplies the active sheet and referenced cells, including indirect dependencies. A new revision invalidates pending results. Editing and saving remain available while analysis is suspended.

The optional vault can protect originals and recovery copies. Protect the Data partition, exports and previous plaintext copies separately. Without persistent storage, files saved in memory disappear at shutdown.

## Evaluation limits

Virtual machine tests cover specific configurations. Assess hardware, recovery from power loss and [interoperability](UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md) separately before deployment.
