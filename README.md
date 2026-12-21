> **Langue :** **Français** | [English](README.en.md)

# OrbitOne OS

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**OrbitOne v1.3.0-beta — Noyau Bare-Metal Nouvelle Génération en Rust `no_std`**
*Compatibilité Réflexe POSIX • Complétion Intelligente OrbitSense (`Tab`) • Navigateur Zero-Trust `Oweb` • UEFI GOP & Zoom Police (`Ctrl++`/`Ctrl+-`) • Bureau Obsidian Glass*

---

[![Rust Edition](https://img.shields.io/badge/Rust-2024_%23!%5Bno__std%5D-DEA584.svg?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/Version-v1.3.0--beta-00bcd4.svg?style=for-the-badge)](CHANGELOG.md)
[![Unit Tests](https://img.shields.io/badge/Unit_Tests-799_Passed_(100%25)-4caf50.svg?style=for-the-badge)](scripts/test_lib_unit.sh)
[![Coverage Assertions](https://img.shields.io/badge/Coverage-787_Tests-7c4dff.svg?style=for-the-badge)](scripts/test_host_coverage.sh)
[![E2E Harness](https://img.shields.io/badge/E2E_QEMU-regression_in_CI-informational.svg?style=for-the-badge)](.github/workflows/ci.yml)
[![Shell Commands](https://img.shields.io/badge/Shell_Commands-208_Builtins-ff9800.svg?style=for-the-badge)](docs/reference/command-reference.md)
[![POSIX Syscalls](https://img.shields.io/badge/POSIX_Syscalls-84_Primitives-e91e63.svg?style=for-the-badge)](docs/MASTER_BOOK.md)
[![Guide Utilisateur](https://img.shields.io/badge/Guide_P%C3%A9dagogique-D%C3%A9marrer_en_15_min-00e676.svg?style=for-the-badge)](docs/USER_GUIDE.md)
[![OrbitOne vs Linux/Mac](https://img.shields.io/badge/Comparatif-OrbitOne_vs_Linux_%2F_macOS-00e5ff.svg?style=for-the-badge)](docs/ORBITONE_VS_LINUX_MAC.md)

</div>

---

## Sommaire & Navigation Rapide

- [Architecture & Vue d'Ensemble](#architecture--vue-densemble)
- [Piliers Fondamentaux](#piliers-fondamentaux)
- [Pourquoi OrbitOne ? (Comparatif vs Linux, macOS & Windows 11)](#pourquoi-orbitone--comparatif-vs-linux-macos--windows-11)
- [Démarrage Rapide (2 Minutes)](#démarrage-rapide-2-minutes)
- [Catalogue Shell & Fonctionnalités Clés](#catalogue-shell--fonctionnalités-clés)
- [Sous-Systèmes Majeurs](#sous-systèmes-majeurs)
  - [1. Virtualisation & Conteneurs Légers (`container`, `overlayfs`)](#1-virtualisation--conteneurs-légers)
  - [2. Accélération Matérielle Graphique VirtIO-GPU 2D (`gpu`)](#2-accélération-matérielle-graphique-virtio-gpu-2d)
  - [3. Serveur Web HTTP/1.1 Embarqué & Navigateur Console (`httpd`, `web`)](#3-serveur-web-http11-embarqué--navigateur-console)
  - [4. Stockage Résilient Ext2, Journal WAL & fsck (`fsck`, `journal`)](#4-stockage-résilient-ext2-journal-wal--fsck)
  - [5. Sécurité Cryptographique ChaCha20-Poly1305 & TLS 1.3 (`cryptfs`, `fetch`)](#5-sécurité-cryptographique-chacha20-poly1305--tls-13)
  - [6. Sous-Système Audio Haute Définition (`sound`, `playwav`, `mixer`)](#6-sous-système-audio-haute-définition)
  - [7. Pilote Réseau VirtIO-Net 1.0 & Dual-Stack IPv6 (`virtnet`, `ping6`)](#7-pilote-réseau-virtio-net-10--dual-stack-ipv6)
  - [8. Système de Fichiers FAT32 / VFAT & Partitions ESP (`vfat`)](#8-système-de-fichiers-fat32--vfat--partitions-esp)
  - [9. Sous-Système Wi-Fi 802.11 & Négociation WPA2-PSK (`wifi`, `wlan`)](#9-sous-système-wi-fi-80211--négociation-wpa2-psk)
  - [10. Machine Virtuelle WebAssembly (WASM MVP 1.0) & Bytecode Micro-Rust (`wasm`)](#10-machine-virtuelle-webassembly-wasm-mvp-10--bytecode-micro-rust)
  - [11. Résolveur DNS RFC 1035 / RFC 3596 & Résolution de Noms (`dns`, `nslookup`)](#11-résolveur-dns-rfc-1035--rfc-3596--résolution-de-noms)
  - [12. Micro-Assembleur x86-64 Natif & Générateur ELF64 (`as64`, `asm`)](#12-micro-assembleur-x86-64-natif--générateur-elf64)
  - [13. Suite d'Applications Userland & Dépôt Officiel .opk (`pkg repo`, `calc`, `sysbench`)](#13-suite-dapplications-userland--dépôt-officiel-opk)
  - [14. Générateur Live ISO Bootable Hybride (`create_iso.sh`)](#14-générateur-live-iso-bootable-hybride)
  - [15. Configuration Déclarative Unifiée Réseau & Tests Autonomes (`/etc/services.conf`, `config`)](#15-configuration-déclarative-unifiée-réseau--tests-autonomes)
  - [16. Suite d'Utilitaires Réflexe Linux & Observabilité (`free`, `ss`, `lscpu`, `lspci`, `diff`, `dmesg`, `sysctl`)](#16-suite-dutilitaires-réflexe-linux--observabilité)
  - [17. Éditeur de Texte Moderne `leger` (Vim, Couleurs, Polices, Casse & IntelliSense `LegerSense`)](#17-éditeur-de-texte-moderne-leger)
  - [18. Navigateur Web Console Zero-Trust `Oweb v1.0` (`oweb` / `browse`)](#18-navigateur-web-console-zero-trust-oweb-v10)
  - [19. UEFI Natif GOP, Zoom de Police (`Ctrl++`/`Ctrl+-`, `font`) & Persistance Ext2](#19-uefi-natif-gop-zoom-de-police-ctrl-ctrl--font--persistance-ext2)
- [Guides & Documentation Complète](#guides--documentation-complète)
- [Assurance Qualité & Tests](#assurance-qualité--tests)
- [Historique des Versions](#historique-des-versions)

---

## Architecture & Vue d'Ensemble

OrbitOne OS repose sur une conception modulaire en couches strictes, éliminant par construction les corruptions mémoire grâce à la sûreté formelle de Rust (`#![no_std]`).

```mermaid
graph TD
    subgraph Ring3["Espace Utilisateur (Ring 3 Userland)"]
        Shell["Shell Interactif (202 Commandes, OrbitSense Tab, Pipes '|', Jobs '&', '$VAR')"]
        WebApps["Client Web Console ('web'), Orbit Workspace 3.5 GUI & Dashboard REST"]
        Containers["Conteneurs Légers (Namespaces PID, Mount, Net)"]
        UserBins["Binaires ELF64, Compilateur C ('cc'), Assembleur ('as64') & Apps .opk"]
    end

    subgraph SyscallBoundary["Barrière d'Appels Système ('int 0x80' / 'syscall')"]
        SyscallTable["84 Syscalls POSIX ('usercopy', W^X, SMEP/SMAP, RLIMIT, fork, waitpid, futex)"]
    end

    subgraph KernelCore["Noyau Microkernel OrbitOne (Ring 0 — 100 % Rust no_std)"]
        Scheduler["Ordonnanceur Préemptif, Threads POSIX, Signaux & CGroup V2"]
        VFS["VFS Hybride (TmpFS, DiskFS, Ext2/Ext4, FAT32, OverlayFS, ProcFS, SysFS, DevFS)"]
        NetStack["Pile Réseau (e1000/e1000e, VirtIO-Net, DNS, DHCP, SMB2, NFSv3, SSH-2, HTTP/TLS 1.3)"]
        VirtIO["Sous-Système Graphique & USB (VirtIO-GPU 2D, Wayland wl_shm, USB xHCI 1.2 HID)"]
        CryptoSubsystem["Moteur Cryptographique (ChaCha20-Poly1305, CryptFS, SHA-256/512, WPA2/WPA3)"]
        AudioEngine["Moteur Audio Intel HDA / AC97 (Ring DMA, Mixer, Décodeur WAV)"]
        StorageEngine["Pilotes Stockage (ATA DMA, SATA AHCI, PCIe NVMe 1.4, MBR/GPT, WAL, fsck)"]
    end

    Ring3 --> SyscallBoundary
    SyscallBoundary --> KernelCore
```

---

## Piliers Fondamentaux

- ** Zéro Dépendance C & Sûreté Mémoire Absolue** : Implémenté à 100 % en Rust pur bare-metal `no_std`, interdisant les dépassements de mémoire tampon et les courses critiques de données (*data races*).
- ** Multitâche préemptif & SMP Multi-Cœurs** : Démarrage des processeurs secondaires (AP) via ACPI MADT et trampoline 64-bit (`0x8000`), GDT/TSS/IST et timer Local APIC par cœur, affinité et migration de threads avec IPI (`0xFE`).
- ** Virtualisation Légère & Isolation par Conteneurs** : Moteur de conteneurs natif avec trois axes de namespaces (PID virtuel 1, Mount avec confinement `pivot_root`, Network avec IP virtuelles) et système de fichiers en grappe **OverlayFS** (Copy-Up & Whiteouts).
- ** Pile Web Complète Embarquée** : Serveur HTTP/1.1 conforme RFC 7230/7231 avec tableau de bord HTML responsive, API REST JSON pour la télémétrie système, et client navigateur console intégré.
- ** Accélération Graphique VirtIO-GPU 2D** : Pilote de bus PCI VirtIO 1.0 (0x1AF4:0x1050), gestion des Virtqueues scindées, surfaces mémoires 32-bit et balayage scanout haute résolution.
- ** Cryptographie & Résilience VFS** : Chiffrement transparent ChaCha20-Poly1305 AEAD (`cryptfs`), TLS 1.3 Record Layer, intégrité Merkle-CRC32, journalisation transactionnelle WAL et utilitaire de vérification/réparation `fsck` en 5 passes.

---

## Pourquoi OrbitOne ? (Comparatif vs Linux, macOS & Windows 11)

> **Analyse Architecturale Complète :** Consultez le dossier dédié **[OrbitOne OS vs Linux, macOS & Windows 11 — Manifeste Architectural & Comparatif Technique](docs/ORBITONE_VS_LINUX_MAC.md)** (ou tapez `help vs -f` dans le shell OrbitOne).

OrbitOne applique la philosophie **« Compatibilité Réflexe POSIX + Ergonomie Moderne + Observabilité Structurée (`--json`) + Sûreté Noyau `no_std` »** :

| Capacité Clé | **OrbitOne OS v1.0** | **GNU / Linux** | **macOS (Darwin)** |
| :--- | :--- | :--- | :--- |
| **Sûreté Mémoire & Noyau** | Oui **100 % Rust `#![no_std]`**, 0 `panic!` hors tests vérifié en CI, 100 % blocs `unsafe` documentés | Partiel C89/C11 monolithique (Rust partiel) | Non C / C++ / Objective-C++ (XNU) |
| **Arsenal CLI POSIX & Moderne** | Oui **204 commandes natives** (`free`, `ps aux`, `ss -tulnp`, `lscpu`, `lspci`, `lsblk`, `sysctl`, `dmesg`, `man -f`, `sha256sum`, `diff`, `sort`, `uniq`, `cut`) | Partiel Dispersées dans >15 paquets externes | Partiel Utilitaires BSD incompatibles avec les drapeaux GNU (`ps`, `ss`, `free`, `lsblk` absents) |
| **Télémétrie `--json` Universelle** | Oui **Native sur toutes les commandes système, réseau et stockage** (`free --json`, `ps --json`, `ss --json`, `lspci --json`, `sysctl --json`, `df --json`) | Non Absente de `free`, `ps`, `df`, `uname`, `id`, `sysctl`, `lspci` | Non Absente de presque tous les outils CLI de base |
| **Gouvernance & Résilience des Services** | Oui **1 fichier déclaratif unique** (`/etc/services.conf`) + **Isolation de Panne par Service** (1 service mal configuré n'empêche jamais les 6 autres de démarrer) + `config check/apply/test` | Non 7 fichiers et syntaxes incompatibles (`named.conf`, `dhcpd.conf`, `smb.conf`...) + cascades d'échecs `systemd` | Non Opaque (`scutil`, `launchd` plists, `NetFS`) |
| **Auto-Complétion `Tab` (OrbitSense)** | Oui **Résumés FR en direct, correction orthographique floue (Levenshtein $\le 2$), pipes `\|`, sous-commandes, clés `sysctl`, `$VAR` avec valeur** | Partiel Liste brute sans description ni correction de faute de frappe | Partiel `zsh` sans descriptions natives ni correction floue sur `Tab` |
| **Expérience de Boot & Sécurité LAN** | Oui **Boot Splash Obsidian Harmony (6 jalons `[Oui]`) + Zero-Trust LAN (`peers allow/deny`, `who`, `lastb`)** | Non Avalanches de logs `printk` + accès LAN implicite dès qu'un port est ouvert | Partiel Pomme muette sans diagnostic + pare-feu sans file CLI |

---

## Démarrage Rapide (2 Minutes)

### Prérequis
- Toolchain Rust officielle (épinglée dans [`rust-toolchain.toml`](rust-toolchain.toml))
- QEMU (`qemu-system-x86_64`) et `bootimage`

### Compilation & Exécution

```bash
# 1. Installer le constructeur d'image bootable
cargo install bootimage

# 2. Compiler le noyau et générer l'image binaire
cargo bootimage

# 3. Lancer OrbitOne sous QEMU (avec support réseau et console série)
cargo run
```

Après le chargement, l'écran d'accueil en mode texte invite à saisir le nom
d'utilisateur puis le mot de passe masqué. Il reste utilisable sur l'écran VGA
comme sur une console série, y compris sans interface graphique.

Sous Windows (PowerShell / Windows Terminal), si la console série affiche des caractères corrompus tels que `Γûê`, `S├curis├`, `ΓöÇ` ou `┬╖` (effet *mojibake* lié à la page de code OEM CP437/CP850 par défaut), configurez la console en **UTF-8 (Code Page 65001)** **avant** de lancer QEMU ou `cargo run` :

```powershell
# 1. Solution immédiate dans la session active
chcp 65001
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::InputEncoding  = [System.Text.Encoding]::UTF8
$OutputEncoding           = [System.Text.Encoding]::UTF8

# 2. Lancer le noyau
cargo run
```

> **Configuration permanente sous PowerShell :**
> Ajoutez ces lignes à votre profil PowerShell (`notepad $PROFILE`) pour activer automatiquement l'UTF-8 à chaque nouvelle session :
> ```powershell
> $OutputEncoding = [System.Text.Encoding]::UTF8
> [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
> [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
> chcp 65001 > $null
> ```

Utilisez de préférence **Windows Terminal** (standard sous Windows 11) avec une police moderne couvrant les symboles et cadres Unicode (ex. *Cascadia Code*, *Consolas*, ou une *Nerd Font*). Cette configuration concerne le terminal hôte PowerShell pour la console série stdio, pas l'écran VGA interne de QEMU. Si un terminal série distant ou un multiplexeur (ex. PuTTY, minicom) est employé, configurez-le également en UTF-8.

La console propose une identification guidée du clavier et **36 dispositions**.
**F9** ouvre leur menu, **F6** active les IME kana/hangul, **F8** bascule temporairement vers US QWERTY en conservant
la saisie, **F10** relance l'identification et **F12** passe à la disposition
suivante. USB natif xHCI, rapports HID/NKRO, accents, touches mortes et saisie UTF-8
sont pris en charge sur les chemins validés. Le Bluetooth natif reste à implémenter. Le choix
est mémorisé si un disque de données est disponible. Voir le
[guide des claviers et de l'authentification](docs/AUTH_AND_JAMBAR.md).

Pour essayer le clavier USB natif dans QEMU, avec PS/2 désactivé :

```sh
cargo bootimage
qemu-system-x86_64 -machine pc,i8042=off \
  -device qemu-xhci,id=xhci -device usb-kbd,bus=xhci.0 \
  -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin \
  -serial stdio
```

### Lancement avec Accélération Matérielle VirtIO-GPU & Audio sous QEMU

```bash
qemu-system-x86_64 \
    -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin \
    -m 512M \
    -smp 2 \
    -vga std \
    -device virtio-gpu-pci \
    -device intel-hda -device hda-duplex \
    -netdev user,id=net0,hostfwd=tcp::8080-:8080 -device e1000,netdev=net0 \
    -serial mon:stdio
```

Dès l'apparition de l'invite de commande (`[orbitone] [ok] [/] [aqua] > `), essayez :

```bash
# Découvrir l'état matériel et les diagnostics
sysinfo
cpu
gpu status
sound status

# Explorer le réseau et les conteneurs
container list
overlayfs list
httpd start 8080
web get http://127.0.0.1:8080/api/status

# Stockage et intégrité
fsck /dev/disk0p1
cryptfs status
```

---

## Catalogue Shell & Fonctionnalités Clés

OrbitOne intègre un shell interactif riche de **202 commandes intégrées** réparties en 12 domaines fonctionnels, propulsées par le moteur d'auto-complétion intelligente **OrbitSense (`Tab`)** :

| Domaine | Commandes Principales | Fonctionnalités Clés |
| :--- | :--- | :--- |
| **Virtualisation & Conteneurs** | `container`, `overlayfs` | Machine d'états conteneurs, namespaces PID/Mount/Net, isolation rootfs, copy-up & whiteouts |
| **Graphisme, GPU & USB** | `gpu`, `gui`, `usb` | Pilote VirtIO-GPU 2D, contrôleur d'hôte USB xHCI 1.2 & décodeur HID, [Orbit Workspace 3.0](docs/ORBIT_WORKSPACE.md), bureau natif BGA & TUI bare-metal |
| **Web & Réseau** | `httpd`, `web`, `net`, `dns`, `named`, `dhcp`, `dhcpd`, `ntpd`, `nfsd`, `share`, `route`, `iptables`, `rawsock`, `tcpdump`, `ifconfig`, `netstat`, `virtnet`, `wifi` | Serveur de fichiers NFSv3 RFC 1813 `nfsd`, partage réseau VFS `share`, serveur HTTP/1.1 natif, serveur DNS récursif `named`, serveur DHCP `dhcpd`, démon NTP v4 `ntpd`, firewall `iptables`, sniffer `tcpdump`/`rawsock`, routage dynamique `route`, client web console, pile TCP/UDP/IPv4/IPv6, Wi-Fi 802.11 & WPA2-PSK |
| **Audio & Multimédia** | `sound`, `playwav`, `mixer` | Synthèse PC Speaker, lecteur WAV HD Audio Intel HDA / AC97 44.1 kHz, mixeur stéréo |
| **Sécurité & Identité (RBAC)** | `login`, `logout`, `jambar`, `su`, `passwd`, `users`, `roles`, `cryptfs`, `audit`, `stress`, `cgroup`, `prlimit` | Authentification obligatoire au démarrage, admin provisionné à l'installation, mots de passe >= 12 car. (complexité + expiration 90 j), élévation `jambar`, Zero-Trust LAN (`share peer`), VFS chiffré ChaCha20-Poly1305, CGroup V2, `usercopy`, W^X |
| **Fichiers & VFS** | `ext2`, `vfat`, `fsck`, `mount`, `umount`, `share`, `stat`, `chmod`, `chown`, `quota`, `repquota` | Ext2 R/W complet, FAT32/VFAT LFN, journal WAL, fsck 5 passes, montage réseau NFS/VFS, quotas multi-utilisateurs |
| **Multitâche & Userland** | `tasks`, `ps`, `kill`, `jobs`, `fg`, `bg`, `threads`, `smp`, `ldd`, `user`, `wasm`, `pkg`, `as64`, `calc`, `sysbench` | Ordonnanceur préemptif & SMP multi-cœurs, threads POSIX & affinité/migration CPU, Dynamic Linker ELF64, VM WASM 1.0, gestionnaire .opk |
| **Édition & Console** | `edit`, `nano`, `kilo`, `leger`, `clear`, `prompt`, `history`, `aliases` | **OrbitEdit** plein écran (`edit`/`nano`/`kilo` : UTF-8 sûr, Undo/Redo, backup `.bak`, validation `/etc/services.conf`), **`leger`** (Vim modal, dictionnaires FR `-f` / EN `-d`, tags `### <domaine>`, cours `help leger`), historique 16 entrées et **OrbitSense (`Tab`)** |
| **Flux & Redirections** | `grep`, `wc`, `head`, `tail`, `hexdump`, `xxd`, `cat`, `more`, `less` | Moteur de pipelines `\|`, redirections troncantes `>` et complétives `>>`, filtres streaming |
| **Environnement & Scripts**| `export`, `env`, `unset`, `source`, `sh`, `echo` | Variables d'environnement dynamiques, expansion `$VAR`/`$?`/`$$`, exécution de scripts batch |
| **Matériel & Stockage** | `storage`, `ahci`, `nvme`, `disk`, `fdisk`, `partitions`, `drives`, `install` | Détection bus PCI, ATA/AHCI/NVMe 1.4 DMA réel (`u64` LBA > 2 Tio), GPT 128 entrées + CRC32, montage auto GPT Ext2, installateur bare-metal (`install preflight`, `install target --confirm [--ab] [--encrypt]`, `install slot`) & `scripts/install_baremetal.sh` |
| **Télémétrie & Système** | `sysinfo`, `health`, `diagnose`, `proc`, `resources`, `top`, `watch`, `uptime`, `hwclock`, `service`, `syslog`, `crontab` | Horloge matérielle RTC CMOS (`hwclock`), Superviseur PID 1 Init, Syslog RFC 5424, Crontab 5 champs, métriques d'exploitation temps réel, santé globale, inspection `/proc` et `/sys` |


---

## Sous-Systèmes Majeurs

### 1. Virtualisation & Conteneurs Légers

OrbitOne implémente un moteur d'isolation de niveau système d'exploitation inspiré des conteneurs Linux :
- **PID Namespace** : Virtualisation des identifiants de processus. Le premier processus démarré dans un conteneur reçoit le PID 1 virtuel.
- **Mount Namespace** : Confinement de la racine du système de fichiers avec les primitives `chroot` et `pivot_root`.
- **Network Namespace** : Stack réseau dédiée, allocation d'adresses IPv4 virtuelles et interface loopback locale propre à chaque instance.
- **OverlayFS / UnionFS** : Empilement transparent d'une couche de base en lecture seule (`lowerdir`) et d'une couche inscriptible (`upperdir`) sous un point de montage fusionné (`merged`), avec réplication *Copy-Up* à la première écriture et masquage par *Whiteouts* (`.wh.<nom>`).

### 2. Accélération Matérielle Graphique VirtIO-GPU 2D

- Spécification standard **OASIS VirtIO 1.0** sur bus PCI (`0x1AF4:0x1050`).
- Gestionnaire de files Virtqueue scindées (`SplitVirtqueue<N>`) assurant les échanges de commandes DMA sans copie.
- Prise en charge des primitives matérielles 2D : `RESOURCE_CREATE_2D`, `RESOURCE_ATTACH_BACKING`, `SET_SCANOUT`, `TRANSFER_TO_HOST_2D`, et `RESOURCE_FLUSH`.
- Formats graphiques 32-bit `B8G8R8A8_UNORM`, `B8G8R8X8_UNORM`, `R8G8B8A8_UNORM`.
- Outil CLI dédié : `gpu status`, `gpu scan`, `gpu res <LxH>` et auto-test intégré `gpu test`.

### 3. Serveur Web HTTP/1.1 Embarqué & Navigateur Console

- **Démon HTTP/1.1 Natif (`src/httpd.rs`)** : Support complet des verbes GET, HEAD, POST, en-têtes Keep-Alive, Content-Length, Content-Type et codes HTTP standards.
- **Tableau de bord HTML responsive** : Métriques live du processeur, allocations mémoire, conteneurs actifs et VFS.
- **API REST JSON intégrée** : Points d'accès `/api/status`, `/api/system`, `/api/containers`, `/api/mounts` et endpoint de diagnostic `/api/echo`.
- **Client Web Console (`src/commands/web.rs`)** : Navigateur en mode texte pour scripts et administration shell locale/distante (`web get <url>`).

### 4. Stockage Résilient Ext2, Journal WAL & fsck

- Pilote de système de fichiers Ext2 intégralement implémenté en Rust `no_std` (lecture, écriture, allocation dynamique de blocs et inodes).
- **Journal Write-Ahead Logging (WAL)** transactionnel (`src/journal.rs`) garantissant la cohérence après coupure de courant inopinée.
- Utilitaire de cohérence et de réparation en 5 passes **`fsck`** validant les superblocs, descripteurs de groupes, tables d'inodes et arborescences de répertoires.

### 5. Sécurité Cryptographique ChaCha20-Poly1305 & TLS 1.3

- **Chiffrement Authentifié VFS (`cryptfs`)** : Implémentation pure RFC 8439 ChaCha20-Poly1305 AEAD avec arithmétique 26-bit limb modulo $2^{130}-5$.
- **TLS 1.3 Record Layer (`src/tls.rs`)** : Cadrage réseau cryptographique, négociation ClientHello RFC 8446 (SNI, Supported Groups x25519) et transmission sécurisée HTTPS.
- Protection mémoire matérielle Ring 3 : Séparation $W \oplus X$, vérification étanche des pointeurs `usercopy`, et canaris anti-écrasement de tas.

### 6. Sous-Système Audio Haute Définition

- Pilote de contrôleur **Intel High Definition Audio (HDA) / AC97** avec anneau DMA circulaire 64 KiB.
- Décodeur de fichiers audio RIFF/WAVE PCM 16-bit stéréo 44.1 kHz.
- Mixeur logiciel stéréo (`mixer`) avec contrôle du volume gauche/droite et atténuation logarithmique.

### 7. Pilote Réseau VirtIO-Net 1.0 & Dual-Stack IPv6

- **Pilote VirtIO-Net 1.0 (`src/virtio/net.rs`)** : Détection PCI moderne (0x1AF4:0x1041) et legacy (0x1AF4:0x1000), gestion des Virtqueues scindées RX (queue 0) et TX (queue 1), en-tête `VirtioNetHdr` 12 octets OASIS, négociation de fonctionnalités (`VIRTIO_NET_F_MAC`, `VIRTIO_NET_F_STATUS`, `VIRTIO_NET_F_MTU`).
- **Pile Réseau Dual-Stack IPv6 (`src/ipv6.rs`)** : Représentation canonique RFC 5952 avec compression `::`, sérialisation/désérialisation d'en-tête RFC 8200 40 octets, calcul et validation de checksums ICMPv6 avec pseudo-en-tête, auto-configuration sans état SLAAC EUI-64 depuis l'adresse MAC.
- **Diagnostics Réseau & Shell (`virtnet`, `ping6`)** : Commandes `virtnet status [--json]`, auto-test de boucle locale virtuelle `virtnet test`, et utilitaire `ping6` pour vérification de connectivité IPv6.

### 8. Système de Fichiers FAT32 / VFAT & Partitions ESP

- **Pilote FAT32 / VFAT Natif (`src/fat.rs`)** : Analyse du BIOS Parameter Block (BPB FAT32), validation des signatures FSInfo (0x41615252, 0x61417272, 0xAA550000), chaînage de clusters FAT32, allocation dynamique et fin de chaîne (`EOC = 0x0FFFFFFF`).
- **Noms Longs VFAT (LFN)** : Décodage UTF-16LE vers UTF-8 pour fichiers et répertoires de plus de 8.3 caractères, gestion ordonnée des fragments d'entrées d'annuaires LFN avec vérification de somme de contrôle d'alias 8.3 (`compute_83_checksum`).
- **Formatage & Partitions ESP** : Prise en charge native de `format_fat32` pour préparer des partitions système EFI (`/boot/efi`) et clés USB, création récursive de dossiers (`mkdir -p`) et de fichiers (`/EFI/BOOT/BOOTX64.EFI`).
- **Commande Shell Dédiée (`vfat` / `fat32`)** : Diagnostics du volume `vfat status [--json]`, auto-test mémoire `vfat test`, formatage `vfat format <dev> [label]` et navigation `vfat ls [path]`.

### 9. Sous-Système Wi-Fi 802.11 & Négociation WPA2-PSK

- **Protocole IEEE 802.11 pur `#![no_std]` (`src/wifi.rs`)** : Décodage et émission des trames MAC 802.11 (Frame Control, Duration, adresses MAC RA/DA, TA/SA, BSSID, Sequence Control), décodeur d'Éléments d'Information TLV (SSID, Supported Rates, DS Parameter Set/Canal, TIM, RSN/WPA2 IE).
- **Cryptographie Sans Fil & Négociation 4-Way Handshake (802.11i)** :
  - Dérivation de la clé maîtresse PMK par PBKDF2-HMAC-SHA1 ($PMK = \text{PBKDF2}(passphrase, SSID, 4096, 256)$).
  - Dérivation des clés de session PTK par PRF-512 : extraction de la KCK (16 octets pour authentification EAPOL-Key MIC), KEK (16 octets pour chiffrement GTK) et TK (16 octets pour chiffrement matériel AES-CCMP).
  - Machine à états 4-Way Handshake complète (trames M1, M2, M3, M4) avec génération du SNonce et vérification du MIC.
- **Gestionnaire Réseau & Commandes Shell (`wifi`, `wlan`, `80211`)** :
  - Balayage radio multi-bande 2.4 GHz / 5 GHz avec rapport RSSI en dBm (`wifi scan [--json]`).
  - Connexion sécurisée avec dérivation à chaud (`wifi connect <SSID> [password]`), attribution d'adresses IP DHCP virtuelles et déconnexion propre (`wifi disconnect`).
  - Auto-test intégré `wifi test` validant les vecteurs SHA-1 RFC 3174, HMAC RFC 2104, PBKDF2, PRF-512 et l'association EAPOL.

### 10. Machine Virtuelle WebAssembly (WASM MVP 1.0) & Bytecode Micro-Rust

- **Moteur d'Exécution WASM 1.0 pur `#![no_std]` (`src/wasm.rs`)** :
  - Décodeur complet de fichiers binaires `.wasm` (signature magique `\0asm`, version 1, entiers compressés LEB128 signés et non signés, sections 1 à 11).
  - Machine virtuelle à pile avec typage dynamique fort (I32, I64, F32, F64) et flot de contrôle structuré (`block`, `loop`, `if`, `else`, `br`, `br_if`, `return`, `call`).
  - Arithmétique complète 32-bit et 64-bit (`i32.add`, `sub`, `mul`, `div_s`, `rem_s`, `shl`, `shr`, comparaisons relationnelles).
- **Isolation Mémoire & Confinement Bac-à-Sable (Sandbox)** :
  - Mémoire linéaire paginée par blocs de 64 KiB (`WASM_PAGE_SIZE = 65536`) avec plafond matériel (`MAX_MEMORY_PAGES = 16`, soit 1 MiB max).
  - Interception stricte des violations de bornes mémoire (`MemoryOutOfBounds`) et débordements arithmétiques (`DivisionByZero`).
  - Compteur de quota d'instructions / fuel (`DEFAULT_FUEL_LIMIT = 200000`) protégeant le noyau contre les boucles infinies.
  - Plafond de profondeur de pile d'appel (`MAX_CALL_DEPTH = 64`) empêchant tout débordement de pile du noyau.
- **Commande Shell Dédiée (`wasm`)** :
  - Diagnostics du moteur : `wasm status [--json]`.
  - Exécution du module Fibonacci pré-intégré : `wasm demo`.
  - Inspection de sections et d'exports : `wasm info <fichier.wasm>`.
  - Exécution de binaires utilisateur : `wasm run <fichier.wasm> [func] [arg]`.
  - Auto-test complet : `wasm test` validant la pile, le contrôle structuré, la mémoire linéaire, le confinement et le quota de fuel.

### 11. Résolveur DNS RFC 1035 / RFC 3596 & Résolution de Noms

- **Moteur DNS pur `#![no_std]` (`src/dns.rs`)** :
  - Encodage et décodage de questions/réponses DNS conformes RFC 1035 et RFC 3596 (requêtes A, AAAA, CNAME, PTR, MX, TXT).
  - Décompression d'étiquettes de pointeurs DNS avec protection stricte contre les boucles infinies (profondeur max 8 sauts).
  - Cache DNS en mémoire vive avec gestion du Time-to-Live (TTL) et éviction ordonnée FIFO.
  - Surcharges statiques d'hôtes (`/etc/hosts`) et serveurs DNS configurables à chaud (par défaut 8.8.8.8, 1.1.1.1).
- **Outils Diagnostics Shell (`src/commands/dns.rs`)** :
  - Commande shell `dns` (avec alias `nslookup` et `dig`) :
    - `dns status [--json]` : télémétrie du moteur, serveur actif, statistiques et entrées en cache.
    - `dns resolve <hostname> [A|AAAA|MX|TXT]` : résolution synchrone de noms de domaines.
    - `dns server [ip]` : consultation ou basculement du serveur DNS principal.
    - `dns cache` et `dns flush` : inspection et vidage du cache DNS.
    - `dns test` : auto-test complet de résolution, compression, cache et validation RFC.

### 12. Micro-Assembleur x86-64 Natif & Générateur ELF64

- **Moteur d'Assemblage 2-Passes pur `#![no_std]` (`src/assembler.rs`)** :
  - Analyseur lexical et syntaxique complet sans bibliothèque externe, supportant l'ensemble des registres 64 bits (`rax` à `r15`), 32 bits et 8 bits.
  - Génération automatique des préfixes REX (`REX.W`, `REX.R`, `REX.B`), octets ModR/M et octets SIB.
  - Encodage des instructions arithmétiques, logiques et de contrôle : `mov`, `push`, `pop`, `add`, `sub`, `xor`, `cmp`, `jmp`, `je`, `jne`, `call`, `ret`, `syscall`, `int3`, `nop`.
  - Résolution des étiquettes (*labels*) relatives 32 bits en passe 2 avec détection des symboles indéfinis.
- **Empaqueteur d'Exécutables ELF64** :
  - Génération d'en-têtes ELF64 conformes (`ELFCLASS64`, `ELFDATA2LSB`, `ET_EXEC`, `EM_X86_64`).
  - Alignement sur frontières de pages physiques (4096 octets) avec segment de code strict $W \oplus X$ (`PF_R | PF_X`).
  - Validation directe par l'analyseur ELF du noyau (`crate::elf::parse`).
- **Commande Shell Dédiée (`src/commands/as64.rs`)** :
  - `as64 status [--json]` : capacités et métriques de l'assembleur.
  - `as64 demo` : assemblage en direct d'un programme effectuant un appel système `sys_write` et affichage du dump hexadécimal ELF64.
  - `as64 build <source.s> <output.elf>` : compilation directe d'un fichier source en exécutable binaire VFS.
  - `as64 test` : suite d'auto-tests validant l'encodage, les préfixes REX, les sauts et la conformité ELF64.

### 13. Suite d'Applications Userland & Dépôt Officiel .opk

- **Catalogue de Dépôt Officiel (`src/pkg.rs`)** :
  - Dépôt applicatif signé `repo.orbitone.org/pkgs/` intégrant un catalogue de paquets officiels :
    - `calc.opk` (Calculatrice RPN & arithmétique multi-bases, v1.0.0).
    - `sysbench.opk` (Suite de benchmark synthétique CPU, RAM, VFS et commutations, v1.0.0).
    - `editor.opk` (Micro-éditeur de texte textuel, v1.0.0).
    - `nettools.opk` (Boîte à outils de diagnostic réseau et ping, v1.0.0).
  - Téléchargement et installation automatisés via `pkg repo list`, `pkg repo install <app>` ou `pkg install http://...`.
- **Applications Userland Dédiées** :
  - **Calculatrice `calc` (Commande #133)** : Évaluation arithmétique avancée (`+`, `-`, `*`, `/`, `%`, `^`), notation polonaise inversée (RPN), opérations bit-à-bit (`&`, `|`, `^`, `<<`, `>>`), conversion instantanée décimal, hexadécimal et binaire.
  - **Benchmark Système `sysbench` (Commande #134)** : Mesure des performances bare-metal avec restitution en MFLOPS / MOps/s (calcul d'entiers et crible d'Ératosthène), débit de transfert mémoire en Mo/s (`memcpy`/`memset`), bande passante VFS I/O en Mo/s, et latence de commutation de tâches.

### 14. Générateur Live ISO Bootable Hybride

- **Script de Génération Autonome (`scripts/create_iso.sh`)** :
  - Extraction à la volée du secteur d'amorce MBR (432 octets) à partir du binaire compilé `bootimage-OrbitOne.bin`.
  - Création sans dépendances externes supplémentaires d'une image `OrbitOne-bootable.iso` (5.0 Mo) conforme ISO 9660 + El Torito bootable.
  - Prise en charge du double amorçage UEFI et BIOS legacy hybride MBR.
  - Déploiement direct sur clé USB par copie brute (`dd if=OrbitOne-bootable.iso of=/dev/sdX bs=4M status=progress`) ou exécution directe dans QEMU (`qemu-system-x86_64 -cdrom OrbitOne-bootable.iso`).

### 15. Configuration Déclarative Unifiée Réseau & Tests Autonomes

> **Guide dédié :** Retrouvez la documentation d'ingénierie complète pas-à-pas, les 4 profils de déploiement prêts à l'emploi et la matrice de dépannage dans le [Guide d'Administration Réseau DNS, DHCP & Samba](docs/services-configuration-guide.md).

- **Source de Vérité Unique (`/etc/services.conf`)** :
  - Centralise la configuration du **DNS** (résolveur et zone locale), du **DHCP** (client ou serveur avec pool IP et durée de bail) et de **Samba / SMB2** (nom de machine NetBIOS, workgroup et partages multi-dossiers).
  - Élimine la dispersion et les conflits historiques de Linux (`resolv.conf`, `systemd-resolved`, `smb.conf`, `dhcpd.conf`) et l'opacité de macOS (`scutil`, `configd`, plists).
- **Validation Préventive, Isolation de Panne par Service & Rechargement Atomique à Chaud (`config` / `services`)** :
  - `config check [fichier]` : Analyse syntaxique et validation sémantique stricte avant application (plages IP valides, droits, chemins absolus) avec diagnostics précis (ligne + clé) et score de santé (`X/7 services valides`).
  - `config apply [fichier]` / `config reload` : Rechargement atomique instantané avec **Isolation de Panne par Service (*Per-Service Fault Isolation*)** — si un service contient une erreur (ex: `[dhcp]`), les 6 autres services bien configurés (`[dns]`, `[samba]`, `[httpd]`, `[sshd]`, `[ntpd]`, `[nfsd]`) démarrent et s'appliquent normalement, tandis que seul le service fautif est isolé et maintenu sur sa dernière configuration saine.
  - `config status [-f|-e] [--json]` : Tableau de bord visuel unifié (affichant aussi toute anomalie isolée) ou charge utile JSON pour administration et scripts.
  - `config test` : Exécution autonome de la suite complète d'auto-tests en mémoire (résolution DNS RFC 1035, allocation DORA DHCP, et poignée de main SMB2 avec restriction `read_only`).

### 16. Suite d'Utilitaires Réflexe Linux & Observabilité

- **Compatibilité Réflexe POSIX & Coreutils (`src/commands/coreutils.rs`)** :
  - **Mémoire & Matériel** : `free` (rapport physique, cache et swap avec options `-b|-k|-m|-h|-t`), `lscpu` (architecture, cœurs et flags CPUID), `lspci` (énumération complète des bus et contrôleurs PCI), `lsblk` (arborescence des blocs de stockage).
  - **Système & Télémétrie** : `date` (formats ISO 8601, RFC 5322 ou `+FORMAT`), `dmesg` (tampon annulaire des messages noyau), `sysctl` (lecture et écriture atomique des réglages noyau `/proc/sys`).
  - **Réseau & DNS** : `ss` (inspection des sockets et listeners TCP/UDP), `host` et `dig` (résolutions DNS et records A/AAAA/TXT).
  - **Fichiers & Texte** : `sort` (tri de lignes), `uniq` (filtrage doublons), `cut` (colonnes délimitées), `diff` (comparaison unifiée de fichiers).
  - **Cryptographie & Intégrité** : `sha256sum`, `sha512sum`, `crc32`, `base64` (RFC 4648).
  - **Processus & Shell** : `killall`, `pkill`, `which`, `type`, `man` (**OrbitOne Live Manual** : cartes ANSI adaptatives au thème `prompt`, contexte noyau/réseau/RBAC en direct, recherche `man -k`, aperçu `man --try`, bilingue `-f`/`-e` et `--json`).
- **Gestion des Sessions & Sécurité LAN** :
  - `who` (sessions actives et demandes de connexion LAN), `last` (historique des connexions et tentatives), `peers` (approbation Zero-Trust d'hôtes LAN), `id` et `groups`.

### 17. Éditeur de Texte Moderne `leger`

- **Noyau Modal Vim + Ergonomie Moderne (`src/leger/`, `src/commands/leger.rs`)** :
  - Modes complets : `NORMAL`, `INSERT`, `VISUAL`, `V-LINE`, `COMMAND` (`:`), `SEARCH` (`/`/`?`), `PALETTE` (`Ctrl+P` / `F2`) et `HELP` (`F1` / `:help`).
  - Raccourcis modernes universels (`Ctrl+S` sauver, `Ctrl+Q` quitter, `Ctrl+Z`/`Ctrl+Y` annuler/rétablir sur 64 niveaux, `Ctrl+F` rechercher).
- **Transformations de Casse (ASCII + Unicode Français)** :
  - Majuscules (`Ctrl+U`, `gUU`, `gUw`, `U` en Visual), minuscules (`Ctrl+L`, `guu`, `guw`, `u` en Visual), inversion (`~`), Casse Titre (`gt`), Casse Phrase (`gs`), `:camel` et `:snake`, avec prise en charge complète des accents français (`é↔É`, `è↔È`, `à↔À`, `ç↔Ç`, `œ↔Œ`).
- **Polices de Couleurs, Polices de Caractères & Thèmes** :
  - 12 couleurs de texte (`F3` / `:color`, dont `senegal` tricolore), 7 surlignages (`:bg`), attributs gras (`Ctrl+B`/`:bold`), italique (`:italic`), souligné (`:underline`), barré (`:strike`), et 9 familles de polices typographiques (`F4` / `:font`: `mono`, `serif`, `italic`, `sans`, `script`, `fraktur`, `double`, `wide`, `smallcaps`).
  - Persistance intégrale des styles dans le format `.lgr` et export ANSI (`:export ansi <fichier>`).
  - 5 thèmes visuels (`F5` / `:theme`: `obsidian`, `nord`, `monokai`, `senegal`, `paper`).
- **Moteur IntelliSense `LegerSense` & Options Bilingues (`-f` / `-e`)** :
  - Coloration syntaxique temps réel et IntelliSense pour les **commandes OrbitOne**, **Rust (`.rs`)**, **Python (`.py`)**, **C# (`.cs`)**, **C**, **Shell**, **JSON**, **Conf** et **Markdown** (avec mode hybride sur les tampons vierges et sélection manuelle `:ft <rust|python|csharp|shell>`).
  - Popup de complétion floue + texte fantôme (*Ghost Text*) accepté par `Tab`, snippets multi-lignes (`fn`, `trait`, `def`, `@dataclass`, `class`, `record`, `async`, `Console.WriteLine`, etc.), indexation live des symboles du document et diagnostics de délimiteurs temps réel.
  - Bilingue natif Français/Anglais via `leger -f` / `leger -e`, `leger --help -f|-e`, `leger --json [fichier] [-f|-e]` et `:lang fr|en` à chaud dans l'éditeur.

### 18. Navigateur Web Zero-Trust `Oweb` & `Oweb Glass`
- **Oweb Glass (Graphique — OrbitOne OS, macOS, Windows, Linux, HarmonyOS NEXT)** : navigateur Zero-Trust basé sur `crates/oweb-core` (TLS 1.3 + X.509 DER, 8 onglets, Split-View `Ctrl+\`, Mode Lecture `R`, Inspecteur `I`, quarantaine VFS/locale, zéro JS/cookies/traqueur par défaut).
  - **Sur OrbitOne-Glass-LTS** : cliquez sur l’icône **Globe (`Oweb`)** dans le Dock ou appuyez sur **`F4`**.
  - **Téléchargement Desktop (`releases/oweb/`)** :
    - **macOS** : [`OwebGlass-macOS.dmg`](releases/oweb/OwebGlass-macOS.dmg) ([`SHA256SUMS.txt`](releases/oweb/SHA256SUMS.txt)) — ouvrez le `.dmg` et glissez **Oweb Glass** dans *Applications*.
    - **Windows & Linux** : générés par le workflow `Oweb Glass Cross-Platform Release` (`oweb-glass-windows-x86_64.exe`, `oweb-glass-linux-x86_64`) et publiés dans [`releases/oweb/`](releases/oweb/) (voir [OWEB_GLASS.md](docs/OWEB_GLASS.md)).
- **TUI Obsidian/Glass (`80x24`) & Parseur HTML `#![no_std]`** : `oweb [url]` (alias `browse`) affiche titres (`h1..h3`), paragraphes, listes, citations, blocs code et liens numérotés `[1]..[N]` avec navigation clavier (`Tab`, `Entrée`, `g` URL, `/` recherche, `b` retour, `about:home`, `about:security`).
- **Posture Zero-Trust stricte** : garde **Anti-SSRF** activée par défaut (bloque loopback, link-local/metadata et RFC1918 sauf `--allow-lan`), **zéro JavaScript**, **zéro cookie persistant**, assainissement ANSI distant et limites bornées (`256 Kio`, 5 redirections, 128 liens).

### 19. UEFI Natif GOP, Zoom de Police (`Ctrl++`/`Ctrl+-`, `font`) & Persistance Ext2
- **Amorceur UEFI PE32+ (`BOOTX64.EFI`)** : framebuffer **UEFI GOP** 32-bpp haute résolution, ACPI RSDP et ISO hybrides BIOS+UEFI (`OrbitOne-Glass-LTS.iso`, `OrbitOne-Server-LTS.iso`).
- **Zoom de police console à chaud** : `Ctrl++` / `Ctrl+-` / `Ctrl+0` et commande `font [1x|1.5x|2x|3x|+|-|reset]` avec rendu typographique lissé anti-aliasé (`sample_glyph_aa` + `smoothstep`) et persistance `/etc/console_font.conf` sur Ext2.
- **Persistance post-installation & Zero-Trust LAN** : rechargement automatique de `/home/root/.auth_state` et `/etc/*` depuis la partition GPT Root Ext2 au démarrage, écriture immédiate lors des changements de mot de passe, compatibilité SMB2 multi-OS (Windows 10/11, macOS Finder, Linux), et contrôle `PeerAuth` avec alerte console sur SSH (22) et FTP (21).

---

## Guides & Documentation Complète

> [!NOTE]
> **Ancrage Documentaire :** La documentation officielle du site est ancrée au tag stable **`v1.0.0` (LTS)** pour offrir un socle de référence audité et pérenne, même si la branche principale (`master`) de développement affiche déjà la version **`v1.2.0`** (incluant le durcissement SMEP/SMAP, l'auto-complétion OrbitSense `Tab`, et le boot Obsidian Harmony).

| Document | Description |
| :--- | :--- |
| **[Architecture Système, Sécurité & UX](docs/ARCHITECTURE.md)** | **Découpage par domaines (`src/domains.rs`), défense en profondeur, rendu terminal OrbitGlass (Sixel/TrueColor) et feuille de route Workspace/SMP** |
| **[Architecture Universelle Multi-OS (FR / EN)](docs/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md)** | **Spécification Multi-Personality Kernel, `OrbitSandbox`, `OrbitBundle` et ponts `Windows`/`macOS`/`Linux`/`HarmonyOS` ([EN](docs/en/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md))** |
| **[Guide Utilisateur & Parcours Pédagogique](docs/USER_GUIDE.md)** | **Prise en main pas-à-pas en 15 minutes : Boot Obsidian Harmony, complétion `Tab` OrbitSense, 5 étapes guidées et aide-mémoire des 30 commandes clés** |
| **[OrbitOne vs Linux, macOS & Windows 11](docs/ORBITONE_VS_LINUX_MAC.md)** | **Manifeste architectural, philosophie des 4 piliers, 8 supériorités techniques et matrices comparatives côte-à-côte** |
| **[Master Book (Grand Livre de Référence)](docs/MASTER_BOOK.md)** | Manuel encyclopédique absolu en 15 Tomes ("Guide de prise en main") |
| **[MasterBook Services Réseau & Serveurs (FR / EN)](docs/ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)** | **Manuel complet Administrateur Systèmes & Réseaux ([EN](docs/en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md)) : 7 services (`/etc/services.conf`), Samba jusqu'au PDC/AD DC, Zero-Trust LAN (`share peer`) et diagnostics** |
| **[Guide de Test Windows 10/11 (FR / EN)](docs/WINDOWS_CLIENT_TESTING_GUIDE.md)** | **Procédure PowerShell pas-à-pas ([EN](docs/en/WINDOWS_CLIENT_TESTING_GUIDE.md)) pour tester SMB2, `httpd` Zero-Trust et la jonction au domaine OrbitOne PDC** |
| **[Guide des Services Réseau (DNS, DHCP, Samba)](docs/services-configuration-guide.md)** | Administration déclarative `/etc/services.conf`, 4 recettes prêtes à l'emploi et diagnostics |
| **[Dictionnaire des Commandes Shell (204)](docs/reference/command-reference.md)** | Référentiel exhaustif de syntaxe, raccourcis OrbitSense, options bilingues `-f`/`-e`, `--json` et exemples d'utilisation |
| **[Roadmap de Développement](docs/DEVELOPMENT_ROADMAP.md)** | État d'avancement des phases et feuille de route vers la v1.2+ |
| **[Référentiel des Pseudo-Fichiers](docs/reference/pseudo-files.md)** | Cartographie des nœuds virtuels `/dev/*`, `/proc/*`, `/sys/*` et `/etc/*` |
| **[Architecture du VFS](docs/vfs-architecture.md)** | Conception interne du VFS, catalogues, montages et sémantique OverlayFS |
| **[Guide de Surveillance Système](docs/system-monitoring.md)** | Procédures d'exploitation, métriques d'intégrité et télémétrie réseau |
| **[Déploiement Bare-Metal sur Clé USB](DEPLOY_USB_QUICK_START.md)** | Guide pas-à-pas pour booter OrbitOne sur station de travail physique |
| **[Politique de Sécurité (`SECURITY.md`)](SECURITY.md)** | Signalement privé de vulnérabilités, gouvernance `CODEOWNERS` et veille Dependabot |
| **[Changelog Officiel](CHANGELOG.md)** | Journal détaillé des évolutions par version |

---

## Assurance Qualité & Tests

OrbitOne applique une politique d'assurance qualité stricte où chaque commit doit franchir 5 barrières automatisées avant d'être validé :

```bash
# 1. Vérification du formatage et des invariants de sûreté (100% // SAFETY: et 0 panic! hors tests)
cargo fmt --all -- --check && ./scripts/check_unsafe_docs.sh && python3 ./scripts/check_zero_panic.py

# 2. Exécution des 706 tests unitaires de logique pure sur la machine hôte
./scripts/test_lib_unit.sh

# 3. Vérification du cliquet de couverture hôte (786 tests unitaires)
./scripts/test_host_coverage.sh

# 4. Vérification du budget Clippy (0 warning toléré)
cargo clippy --locked

# 5. Suite de régression E2E sous QEMU (QEMU et bootimage requis)
./scripts/test_integration_e2e.sh
```

`cargo test --lib` n'est pas compatible avec le `build-std` global de la cible personnalisée ; utilisez toujours `./scripts/test_lib_unit.sh`.

### Contrôles et statut de vérification actuel (v1.2.0 — 2026-12-01)

| Contrôle Qualité | Résultat Vérifié |
| :--- | :--- |
| **Compilation noyau `cargo build --locked --bin OrbitOne`** | **PASS** — 0 erreur, 0 warning |
| **Barrière Zéro Panique (`scripts/check_zero_panic.py`)** | **PASS** — Aucune construction pouvant paniquer hors tests |
| **Documentation `unsafe` (`scripts/check_unsafe_docs.sh`)** | **PASS** — 100 % des blocs `unsafe` justifiés par un commentaire `// SAFETY:` |
| **Tests unitaires hôte (`scripts/test_lib_unit.sh`)** | **PASS** — **786 / 786 réussis (100 %)** |
| **QA Multi-Arch (`scripts/multi_arch_qa.sh`)** | **PASS** — **AArch64 QEMU `virt` + RISC-V 64 QEMU `virt` (OpenSBI)** |
| **Cliquet de couverture hôte (`scripts/test_host_coverage.sh`)** | **PASS** — **787+ tests unitaires** (plancher cliquet : 787) |
| **Analyse statique (`cargo clippy --locked`)** | **PASS** — **0 avertissement** (budget CI strict : 0) |
| **Formatage (`cargo fmt --all -- --check`)** | **PASS** — 100 % conforme |

---

## Historique des Versions

| Version | Étape / Jalons Majeurs |
| :--- | :--- |
| **v1.3.0-beta** | **Architecture Multi-Devices 100 % (`x86_64`, `aarch64` QEMU `virt` & RPi4 BCM2711 `kernel8.img`, `riscv64` OpenSBI/Sv39/PLIC), HAL unifié (`src/hal/` + `src/drivers/multi_device.rs`), `CR4.SMEP`/`CR4.SMAP` (`stac`/`clac`) & `W^X` UEFI, profil `--features minimal-ring0`, microservice Ring 3 `httpd.opk` signé Ed25519, `DynamicTaskTable` (>16 tâches), SMP PSCI/SBI, Audio DMA, IEEE 802.1Qbv TSN, CAN, Wi-Fi HAL, Bluetooth HCI/BLE, Touch, 786 tests unitaires** |
| **v1.2.0** | **Durcissement matériel x86-64 (SMEP/SMAP/Guard Pages), Runtime C `liborbit` (`strlen`, `strcmp`, `memcpy`, `memset`), Réseau Intel PCIe e1000e, Wi-Fi WPA3-SAE, Surfaces Wayland `wl_shm`, Panneau Control Center interactif, Compatibilité superbloc Ext4, Syscalls WASI hôte (`fd_write`, `proc_exit`)** |
| **v1.1.0** | **Suite Coreutils Linux (`free`, `lscpu`, `ss`, `sort`, `diff`, etc. - 202 commandes built-in), Configuration déclarative unifiée `/etc/services.conf` (DNS/DHCP/Samba), Orbit Workspace 3.5 Obsidian Glass UI, aide bilingue (`-f`/`-e`), 700 tests unitaires, 780 assertions hôte** |
| **v1.0.0 (jalon du projet)** | Serveur NFSv3 (`nfsd`), partage VFS (`share`), outils réseau et stockage. Le SMP n'est pas actif ; voir l'état de validation ci-dessus. |
| **v0.11.0** | **Sysfs (`/sys`), CGroup V2 Unifié (`cgroup` #160), Limites de Ressources POSIX (`prlimit` #161), Serveur DHCP RFC 2131/2132 (`dhcpd` #162), Serveur & Cache Proxy DNS Récursif RFC 1035 (`named` #163), Démon NTP RFC 5905 (`ntpd` #165), Horloge Matérielle RTC CMOS (`hwclock` #164), Analyseur Réseau en Temps Réel (`tcpdump` #159), 165 Commandes Shell, 616 Tests Unitaires, 680 Assertions Hôte, 55/55 E2E QEMU** |
| **v0.10.0** | **Routage Dynamique CIDR (`route` #156), Pare-feu Netfilter Stateful (`iptables` #157), Sockets Raw & Détection Réseau (`rawsock` #158), Journalisation Syslog RFC 5424 (`syslog` #154, `logger` #155), Planificateur Crontab 5-Champs (`crontab` #153)** |
| **v0.9.0** | **Superviseur PID 1 Init & Niveaux d'Exécution (`service` #150), Authentification Multi-Utilisateurs & Shadow Passwords (`login` #151, `su` #152), Projection Mémoire POSIX (`mman` #149), Masquage Atomique de Signaux (`sigmask` #148)** |
| **v0.8.0** | **Multiplexage d'E/S POSIX Évolutif (`poll` #145, `epoll` #146, `select`), Mémoire Partagée (`shm` #147, `/dev/shm`), Tubes Nommés (`fifo` #144, `mkfifo`)** |
| **v0.7.0** | **Pseudo-Terminaux PTY (`pty` #141), Gestionnaire Hotplug Stockage Amovible (`storage` #142), Partition de Swap & Paging Virtuel (`swap` #143), Sockets Locales POSIX AF_UNIX (`unix_socket` #140)** |
| **v0.6.0** | **Bootloader Natif UEFI x86-64 PE32+ & GOP (`uefi` #139), Serveur SSH-2 no_std (`ssh` #138), Primitives Atomiques Futex (`futex` #137), Threads POSIX & TLS (`thread` #136), Stockage PCIe NVMe 1.4 (`nvme` #135)** |
| **v0.5.0** | **Résolveur DNS RFC 1035 / RFC 3596 (`dns` #131), Micro-Assembleur x86-64 & ELF64 (`as64` #132), Suite d'Applications Userland .opk & Dépôt Officiel (`calc` #133, `sysbench` #134, `pkg repo`), Live ISO Bootable Hybride (`create_iso.sh`)** |
| **v0.4.0** | **Gestionnaire de Paquets VFS & Conteneurs Cryptographiques (`pkg`), Machine Virtuelle WASM MVP 1.0 (`wasm` #130), Wi-Fi 802.11 & WPA2-PSK (`wifi` #129), FAT32 / VFAT (`vfat` #128), VirtIO-Net 1.0 & Dual-Stack IPv6 (`virtnet` #127)** |
| **v0.3.x** | Dynamic Linker ELF64 (`ldd`, `dlopen`), TLS 1.3 / HTTPS Client, CryptFS ChaCha20-Poly1305, Audio Intel HDA / AC97 (`sound`, `playwav`, `mixer`), Journal WAL & fsck 5 passes |
| **v0.2.1** | Scheduler SMP Multi-Cœurs (Work-Stealing), Système de fichiers Ext2 R/W, Sockets BSD (`liborbit::net`), Quotas multi-utilisateurs (`SYS_QUOTACTL`), Partitions MBR/GPT, Compositeur OrbitGUI 2.0 |
| **v0.2.0** | Stockage ATA DMA persistant (`/disk`), Contrôleur réseau Intel e1000, Client DHCP avec persistance NVRAM |
| **v0.1.x** | Bootloader, Paging 4-niveaux, Isolation Ring 3, Syscalls `int 0x80`, Allocateur de trames physiques, Shell interactif |
| **v1.2.0+** | **OrbitDM** (boot graphique direct Zero-Trust) & **Oweb Glass** (navigateur Zero-Trust `crates/oweb-core`, TLS 1.3 + X.509 DER, Split-View, Mode Lecture, Inspecteur, portable sur Windows, macOS, Linux et HarmonyOS NEXT) |

---

<div align="center">

**Conçu et créé par Léger Djiba ([@djibox](https://github.com/djibox))**  
*OrbitOne OS est un système d'exploitation propriétaire gratuit (freeware pour usage personnel, éducatif et évaluation) et n'est pas un projet open source. Voir [LICENSE](LICENSE) et [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).*

</div>
