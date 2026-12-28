> **Langue :** **Français** | [English](en/ARCHITECTURE.md)

# OrbitOne OS — Architecture Système, Sécurité, Performance & UX

Le noyau modulaire x86-64 partage un socle entre Glass et Server. Les programmes en anneau 3 utilisent une politique par tâche, des copies utilisateur bornées et une ABI conservée lors du fork. Le verrou de synchronisation est libéré avant la restauration des interruptions. La profondeur des interruptions est suivie par processeur. La validation sur QEMU AArch64 et RISC-V porte sur les noyaux de démarrage dédiés.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

## Composants

- **Démarrage** — UEFI charge le noyau de l’ISO. L’image brute cible le BIOS classique.
- **Session** — Glass propose [Orbit Workspace](ORBIT_WORKSPACE.md). Server utilise une console. Vérifier `profile status` après démarrage.
- **Stockage** — Le [guide de persistance](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) distingue les instantanés de la racine installée.
- **Réseau** — Vérifier [l’accès des pairs](LAN_ZERO_TRUST_PEER_AUTH.md) séparément de la disponibilité des services.
