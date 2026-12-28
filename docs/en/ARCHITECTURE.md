> **Language:** [Français](../ARCHITECTURE.md) | **English**

# OrbitOne OS — System Architecture, Security, Performance & UX

Glass and Server share the modular x86-64 kernel. Ring 3 programs use task policies, bounded user copies and an ABI preserved across fork. The synchronization lock is released before interrupts are restored. Interrupt depth is tracked per CPU. AArch64 and RISC-V validation covers dedicated QEMU boot kernels.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

## Components

- **Boot** — UEFI loads the kernel from the ISO. The raw image targets legacy BIOS.
- **Session** — Glass provides [Orbit Workspace](ORBIT_WORKSPACE.md). Server uses a console. Check `profile status` after boot.
- **Storage** — The [persistence guide](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) distinguishes snapshot storage from an installed root.
- **Networking** — Verify [peer access](LAN_ZERO_TRUST_PEER_AUTH.md) separately from service availability.
