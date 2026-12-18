# OrbitOne OS — Documentation Hub & Master Index

Bienvenue dans le portail documentaire officiel d'**OrbitOne OS**. Ce hub centralise l'ensemble des manuels d'architecture, des guides opérationnels, des spécifications d'appels système et des références de commandes.

> [!NOTE]
> **Ancrage Documentaire (Version Officielle) :**  
> La documentation officielle du site est ancrée au **tag `v1.0.0` (LTS)** afin de garantir un référentiel immuable et stable, même si la branche principale (`master`) affiche déjà la version **`v1.2.0`** (contenant les avancées actives de développement : complétion OrbitSense `Tab`, boot Obsidian Harmony, Control Center et durcissement SMEP/SMAP).

**Version Documentée (Tag Stable) :** `v1.0.0 LTS` *(Ancrée au tag `v1.0.0` — Branche principale en `v1.2.0`)*  
**Statut :** Microkernel Rust `#![no_std]` Nouvelle Génération • 204 Commandes Shell Natives • **OrbitOne Live Manual (`man 2.0`)** • Auto-Complétion Intelligente **OrbitSense (`Tab`)** • Boot Splash **Obsidian Harmony** • 84 Syscalls POSIX • Durcissement Matériel SMEP/SMAP & $W \oplus X$ • Configuration Réseau Déclarative Unifiée (`/etc/services.conf`) • Sécurité LAN Zero-Trust (`peers`) • Virtualisation Légère (Namespaces PID/Mount/Net & OverlayFS) • Pile Réseau Complète (Realtek RTL8101E/8136/8168/8169, RTL8188EE Wi-Fi, e1000/e1000e, VirtIO-Net IPv6, DNS, DHCP, SMB2, NFSv3, SSH-2, HTTP/1.1 & TLS 1.3) • Stockage ATA/AHCI/NVMe 1.4 DMA `u64` LBA (Ext2/Ext4, FAT32, A/B atomique, CryptFS ChaCha20-Poly1305 AEAD, WAL, `fsck`) • Bureau Graphique **Orbit Workspace 3.5 — Obsidian Glass** • 733 Tests Unitaires Hôte (0 Warning Clippy).

---

## Parcours Pédagogique, Manifeste Comparatif & Grand Livre

- **[Guide Utilisateur & Parcours Pédagogique (Démarrer en 15 minutes)](USER_GUIDE.md)** — **Le point d'entrée idéal pour découvrir et maîtriser OrbitOne :**
  - Comprendre le démarrage visuel **Obsidian Harmony Boot** (6 jalons) et le portail d'authentification (36 dispositions clavier, `F8`/`F9`/`F10`/`F12`, élévation `jambar`).
  - Maîtriser les 7 capacités de la touche **`Tab` (OrbitSense)** : résumés en français en direct, correction orthographique floue, pipelines `|`, sous-commandes, clés `sysctl` et variables `$VAR`.
  - Parcours pratique en 5 étapes progressives et aide-mémoire des 30 commandes indispensables.
- **[OrbitOne OS vs Linux, macOS & Windows 11 — Manifeste Architectural & Comparatif Technique](ORBITONE_VS_LINUX_MAC.md)** — **Analyse approfondie de ce qu'OrbitOne fait de mieux que les OS traditionnels :**
  - Les 4 piliers d'ingénierie (*Compatibilité Réflexe POSIX*, *Ergonomie Moderne*, *Observabilité Structurée `--json`*, *Sûreté Noyau `no_std`*).
  - Les 8 supériorités architecturales, matrices comparatives globales et scénarios d'administration côte-à-côte (`/etc/services.conf`, Zero-Trust LAN `peers`, `--json` universel, OrbitSense `Tab`, `man -f` bilingue, 204 commandes intégrées).
- **[OrbitOne OS Master Book](MASTER_BOOK.md)** — **Le manuel encyclopédique de référence absolue en 15 Tomes ("Guide de prise en main") :**
  - **Prolégomènes :** Philosophie Rust bare-metal, 4 piliers cardinaux et cursus didactique Niveaux 1 à 6
  - **Tome I :** Architecture Fondamentale, GDT, TSS, IST & Amorçage Matériel
  - **Tome II :** Mémoire Virtuelle, W^X, Paging 4-Niveaux, Pont `usercopy` & Mappings `mmap`/`munmap`
  - **Tome III :** Ordonnancement Préemptif, Machine d'États, Sandboxing RLIMIT & Scheduler SMP Multi-Cœurs
  - **Tome IV :** Système de Fichiers Virtuel (VFS), Ext2 Complet (R/W), Quotas Multi-Utilisateurs, Partitions MBR/GPT, Dynamic Mounts & Permissions POSIX
  - **Tome V :** Pile Réseau (E1000, ARP, IPv4, ICMP, UDP, TCP State Machine), Sockets BSD, Tubes IPC & Pipelines
  - **Tome VI :** Interface Système, Table des 50 Syscalls & SDK `liborbit` (`liborbit::net`, `liborbit::fs`, `liborbit::dl`, `liborbit::unshare`, `liborbit::setns`, `liborbit::pivot_root`)
  - **Tome VII :** Sécurité, Entropie Cryptographique (`RDRAND`), ChaCha20-Poly1305, TLS 1.3, Audit & Stress-Tests
  - **Tome VIII :** Dictionnaire Exhaustif des 134 Commandes Shell
  - **Tome IX :** Sous-Système Graphique Framebuffer & Compositeur OrbitGUI 2.0 (Double-Backend Hybride)
  - **Tome X :** Architecture Multi-Plateforme AArch64 (ARM 64-bit, MMU 4-Niveaux, GICv2/v3, Generic Timer, PL011, PSCI)
  - **Tome XI :** Éditeur de Texte Interactif & Sous-Système PTY (`edit` / `nano`)
  - **Tome XII :** Contrôleurs de Stockage Modernes (SATA AHCI DMA & NVMe PCIe SSD)
  - **Tome XIII :** Virtualisation Légère, Namespaces (PID, Mount, Net/UTS) & Système OverlayFS (Copy-Up & Whiteouts)
  - **Tome XIV :** Services Web, VirtIO-GPU, USB xHCI, VirtIO-Net IPv6, FAT32, Wi-Fi 802.11, WebAssembly, Gestionnaire de Paquets (.opk), Résolveur DNS RFC 1035/3596, Micro-Assembleur x86-64 & Suite d'Applications
  - **Tome XV :** Glossaire Technique, FAQ Système & Index des Notions Clés

---

## Guides Spécialisés & Manuels Opérationnels

### Pour les Nouveaux Utilisateurs & Opérateurs
- [Guide Utilisateur & Parcours Pédagogique (15 min)](USER_GUIDE.md) — Prise en main progressive, complétion `Tab` OrbitSense, configuration réseau et aide-mémoire des 30 commandes clés.
- [Guide d'Administration Réseau Déclarative (DNS, DHCP, Samba)](services-configuration-guide.md) — Gouvernance unifiée via `/etc/services.conf`, validation `config check`, bascule atomique `config apply` et 4 profils prêts à l'emploi.
- [Installation et Prise en Main Rapide](kernel-installation-usage.md) — Prérequis, compilation `cargo bootimage`, lancement QEMU et commandes de base.
- [Procédure d'Installation Bare-Metal Client](OrbitOne-Procedure-Installation-BareMetal-Client.md) — Guide de déploiement direct sur matériel physique sans émulateur.
- [Déploiement Rapide sur Clé USB](../DEPLOY_USB_QUICK_START.md) — Assistant interactif et flashage automatisé.
- [Guide de Surveillance & Monitoring Système](system-monitoring.md) — Diagnostics de performance, santé temps réel, métriques réseau et alertes.
- [Autorisation Zero-Trust des OS Externes sur le LAN](LAN_ZERO_TRUST_PEER_AUTH.md) — Partage réseau sécurisé avec Windows, Linux et macOS soumis à l'approbation explicite de l'administrateur (`UID 0`).
- [Authentification Obligatoire, Politique de Mots de Passe & `jambar`](AUTH_AND_JAMBAR.md) — Connexion obligatoire au démarrage, compte admin par défaut, complexité/expiration des mots de passe et élévation `jambar`.

### Pour les Développeurs & Concepteurs de Systèmes
- [Dictionnaire des 202 Commandes Shell](reference/command-reference.md) — Syntaxe précise, arguments, complétion OrbitSense, options `--json` et exemples.
- [Architecture Système, Sécurité & Performance](ARCHITECTURE.md) — Domaines fonctionnels, HAL unifié (`src/hal/`), pilotes multi-appareils et isolation Ring 3.
- [Philosophie de Persistance & Stockage Zero-Trust](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) — 5 zones Zero-Trust, leçons comparatives (Linux, macOS, Windows, HarmonyOS) et matrice par cas d'usage.
- [Feuille de Route d'Architecture Multi-Devices](MULTI_DEVICE_ARCHITECTURE_ROADMAP.md) — 4 chantiers à 100 % (`x86_64`, `aarch64`/RPi4, `riscv64`, `minimal-ring0`, `httpd.opk`).
- [Feuille de Route de Développement](DEVELOPMENT_ROADMAP.md) — État des phases et objectifs vers la version 1.0.
- [Référentiel des Pseudo-Fichiers & Périphériques](reference/pseudo-files.md) — Catalogue des nœuds `/dev/*`, `/proc/*` (dont `/proc/net/*` et `/proc/quota`), `/sys/*` et `/etc/*`.
- [Architecture du Système de Fichiers Virtuel (VFS)](vfs-architecture.md) — Conception du catalogue, gestionnaires de magasins, quotas multi-utilisateurs et télémétrie réseau.
- [Audit de Sécurité & Performance](SECURITY_PERFORMANCE_AUDIT.md) — Analyse de robustesse, isolation Ring 3 et benchmark des allocations.
- [Journal des Modifications (CHANGELOG)](../CHANGELOG.md) — Évolutions détaillées par version.

---

## Sommaire Synthétique des Capacités (v0.4.0)

| Domaine | Fonctionnalité | Commande / Interface Associée |
|---|---|---|
| **Virtualisation** | Moteur de conteneurs légers & machine d'états | `container [list\|create\|start\|stop\|rm\|inspect\|test]` |
| **Virtualisation** | Namespaces PID, Mount (`pivot_root`) et Network | `SYS_UNSHARE` (47), `SYS_SETNS` (48), `SYS_PIVOT_ROOT` (49) |
| **Virtualisation** | Système OverlayFS / UnionFS (Copy-Up & Whiteouts) | `overlayfs [list\|mount\|unmount\|test]`, `src/overlayfs.rs` |
| **Accélération GPU**| Pilote matériel VirtIO-GPU 2D & Virtqueues | `gpu [status\|scan\|res\|test]`, `src/virtio/` |
| **Matériel & USB**  | Contrôleur d'hôte USB xHCI 1.2 & protocoles Boot HID | `usb [status\|lsusb\|ports\|test]`, `src/usb/` |
| **Web & API** | Serveur Web HTTP/1.1 natif, HTML dashboard & API REST | `httpd [start\|stop\|status\|get\|test]`, `src/httpd.rs` |
| **Web & Client** | Navigateur console & inspecteur Web textuel | `web [get <url>\|status\|test]`, `src/commands/web.rs` |
| **Stockage & EFI** | Pilote FAT32 / VFAT LFN & Partition ESP | `vfat [status\|test\|format\|ls]`, `src/fat.rs` |
| **Sans-Fil** | Sous-système Wi-Fi 802.11 & WPA2-PSK 4-Way Handshake | `wifi [status\|scan\|connect\|test]`, `wlan`, `src/wifi.rs` |
| **Machine Virtuelle** | WebAssembly (WASM MVP 1.0) & Sandbox Bytecode | `wasm [status\|test\|demo\|info\|run]`, `src/wasm.rs` |
| **Gestionnaire de Paquets** | Conteneurs (.opk) signés RFC 8439 ChaCha20-Poly1305 & Dépôt | `pkg [status\|list\|repo\|fetch\|install\|run\|info\|verify\|create\|test]`, `src/pkg.rs` |
| **DNS & Noms** | Résolveur DNS RFC 1035 / RFC 3596 & Cache TTL | `dns [status\|resolve\|set\|cache\|flush\|test]`, `src/dns.rs` |
| **Toolchain & ASM** | Micro-assembleur x86-64 natif & Générateur ELF64 | `as64 [status\|build\|compile\|assemble\|demo\|test]`, `src/assembler.rs` |
| **Applications** | Suite logicielle (.opk) & Calculatrice scientifique | `calc [<n1> <op> <n2>\|fib\|sqrt\|fact]`, `src/pkg.rs` |
| **Benchmarks** | Suite de benchmarks synthétiques système | `sysbench [cpu\|memory\|vfs\|all]`, `src/pkg.rs` |
| **Déploiement** | Générateur Live ISO hybride El Torito & Clé USB | `scripts/create_iso.sh`, `OrbitOne-bootable.iso` |
| **Multi-Cœurs** | Ordonnanceur SMP distribué avec vol de travail | `smp [status\|cores]`, `src/smp_sched.rs` |
| **Multi-Arch & HAL** | Support `x86_64`, `aarch64` (QEMU `virt`, RPi4 BCM2711 `kernel8.img`) & `riscv64` (OpenSBI/Sv39/PLIC), PSCI/SBI SMP | `src/arch/`, `src/hal/`, `src/drivers/multi_device.rs`, `scripts/multi_arch_qa.sh` |
| **Mémoire** | Mappings virtuels et libération mémoire | `SYS_MMAP` (30), `SYS_MUNMAP` (31) |
| **Graphisme** | Compositeur OrbitGUI 2.0 (BGA TrueColor & TUI Bare-Metal) | `gui [start\|stop\|draw\|demo\|benchmark\|status]` |
| **Édition** | Éditeur de texte interactif plein écran | `edit <chemin>`, `nano <chemin>` |
| **Sécurité** | Authentification obligatoire, RBAC, politique de mots de passe & élévation `jambar` | `login`, `logout`, `jambar`, `su`, `passwd`, `users`, `roles`, `src/auth.rs` |
| **Sécurité** | Chiffrement transparent ChaCha20-Poly1305 AEAD | `cryptfs [status\|test\|benchmark\|verify]`, `src/crypto.rs` |
| **Sécurité** | Protocole TLS 1.3 Record Layer & HTTPS Client | `src/tls.rs`, `fetch <url> --https` |
| **Sécurité** | Pont mémoire étanche Ring 3 / Ring 0 (`CR4.SMEP`/`SMAP` `stac`/`clac`, `W^X` UEFI, Ed25519 `.opk`) | `src/security/usercopy.rs`, `src/security/ed25519.rs`, syscalls sécurisés |
| **Sécurité** | Aléa matériel & CSPRNG | `entropy`, `/dev/random`, `/dev/urandom` |
| **Sécurité** | Audit global & Torture-tests | `audit`, `stress --all` |
| **Stockage** | Linux Ext2 complet (Lecture & Écriture) | `ext2 [status\|ls\|cat\|write]` |
| **Stockage** | Journal transactionnel WAL & fsck 5 passes | `fsck <device> [-y]`, `src/journal.rs` |
| **Stockage** | Gestionnaire de partitions MBR & GPT | `fdisk`, `partitions` |
| **Stockage** | Table de montage dynamique VFS | `mount`, `umount`, `/etc/fstab` |
| **Stockage** | Permissions, horodatages et métadonnées POSIX | `ls [-l\|-la\|-lh]`, `stat [--json]`, `chmod`, `chown` |
| **Stockage** | Quotas multi-utilisateurs blocs & inodes | `quota`, `repquota -a`, `SYS_QUOTACTL` (42), `/proc/quota` |
| **Stockage** | Contrôleurs SATA AHCI & NVMe SSD | `storage`, `ahci`, `drives` |
| **Audio** | Intel High Definition Audio & Décodeur WAV | `sound`, `playwav <file.wav>`, `mixer` |
| **Réseau** | Sockets BSD POSIX & Table des connexions | `socket`, `bind`, `connect`, `netstat [--json]`, `net` |
| **Partage Multi-OS** | Découverte mDNS, WebDAV, SMB2, NFSv3 & Autorisation Zero-Trust LAN (`UID 0`) | `share [list\|add\|rm\|mount\|peer]`, `src/mdns.rs`, `src/smb2.rs`, `src/peer_auth.rs` |
| **Processus** | Ordonnanceur préemptif 100 Hz & Job Control | `task`, `tasks`, `ps`, `jobs`, `fg`, `bg`, `kill` |
| **Lieur Dynamique** | Chargeur de bibliothèques ELF64 à l'exécution | `ldd [--json]`, `SYS_DLOPEN` (43), `SYS_DLSYM` (44) |
| **Surveillance** | Rafraîchissement périodique interactif | `watch <délai> <commande>` |

---

*Documentation officielle maintenue par l'équipe d'ingénierie OrbitOne.*
