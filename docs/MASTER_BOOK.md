# OrbitOne OS — Le Grand Livre de Référence (Master Book)
*Manuel d'Architecture, Internals du Noyau, Sécurité et Référence Opérationnelle "Guide de prise en main"*

---

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

> [!NOTE]
> **Référentiel de Version :**  
> La documentation officielle du site est ancrée au tag **`v1.0.0` (LTS)** pour préserver un cadre technique stable et audité, même si la branche principale (`master`) affiche déjà la version **`v1.2.0`**.

**Version Officielle Documentée :** `v1.0.0 LTS` *(Ancrée au tag `v1.0.0` — Branche principale en `v1.2.0`)*  
**Auteur :** Leger DJIBA (@djibox)  
**Architectures Cibles :** `x86_64-unknown-none` & `aarch64-unknown-none` (Bare-Metal)  
**Langage Fondateur :** Rust (Édition 2024, `no_std`, `no_main`, runtime zéro-dépendance)  
**Assurance Qualité :** 733 Tests Unitaires Hôtes (100 % Réussite, 0 Warning Clippy)  
**Commandes Shell Disponibles :** 204 Commandes Intégrées + **OrbitOne Live Manual (`man 2.0`)** + Auto-Complétion **OrbitSense (`Tab`)**  
**Appels Système POSIX :** 84 Syscalls (`int 0x80` / `syscall` / `svc #0`)

---

## Table des Matières

- [Prolégomènes : Philosophie, Principes & Parcours Didactique](#prolégomènes--philosophie-principes--parcours-didactique)
  - [Guide Utilisateur & Parcours Pédagogique en 15 Minutes](USER_GUIDE.md)
  - [Le Manifeste Bare-Metal en Rust no_std](#le-manifeste-bare-metal-en-rust-no_std)
  - [Les 4 Piliers Cardinaux de Conception](#les-4-piliers-cardinaux-de-conception)
  - [Comparatif Architectural : OrbitOne vs Linux, macOS & Windows 11](ORBITONE_VS_LINUX_MAC.md)
  - [Le Cursus Pédagogique "Guide de prise en main" (Niveaux 1 à 6)](#le-cursus-pédagogique-de-zéro-à-héros-niveaux-1-à-6)
- [Tome I : Amorçage Matériel & Séquence d'Initialisation](#tome-i--amorçage-matériel--séquence-dinitialisation)
- [Tome II : Mémoire Virtuelle, Pagination 4-Niveaux & Pont de Sécurité](#tome-ii--mémoire-virtuelle-pagination-4-niveaux--pont-de-sécurité)
- [Tome III : Ordonnancement Préemptif, Scheduler SMP & Machine d'États](#tome-iii--ordonnancement-préemptif-scheduler-smp--machine-détats)
- [Tome IV : Système de Fichiers Virtuel (VFS), Stockage Ext2 & Quotas](#tome-iv--système-de-fichiers-virtuel-vfs-stockage-ext2--quotas)
- [Tome V : Pile Réseau, IPC & Moteur de Pipelines Shell](#tome-v--pile-réseau-ipc--moteur-de-pipelines-shell)
- [Tome VI : Interface Système, SDK `liborbit` & Table des 50 Syscalls](#tome-vi--interface-système-sdk-liborbit--table-des-50-syscalls)
- [Tome VII : Sécurité, Entropie Matérielle & Audits Formels](#tome-vii--sécurité-entropie-matérielle--audits-formels)
- [Tome VIII : Dictionnaire Exhaustif des 204 Commandes Shell](#tome-viii--dictionnaire-exhaustif-des-204-commandes-shell)
- [Tome IX : Sous-Système Graphique & Compositeur OrbitGUI 2.0](#tome-ix--sous-système-graphique--compositeur-orbitgui-20)
- [Tome X : Architecture Multi-Plateforme AArch64 (ARM 64-bit)](#tome-x--architecture-multi-plateforme-aarch64-arm-64-bit)
- [Tome XI : Éditeur de Texte Plein Écran & Environnement Opérateur](#tome-xi--éditeur-de-texte-plein-écran--environnement-opérateur)
- [Tome XII : Contrôleurs de Stockage Modernes (SATA AHCI & NVMe SSD)](#tome-xii--contrôleurs-de-stockage-modernes-sata-ahci--nvme-ssd)
- [Tome XIII : Virtualisation Légère, Namespaces & Système OverlayFS](#tome-xiii--virtualisation-légère-namespaces--système-overlayfs)
- [Tome XIV : Services Web & HTTPS, VirtIO-GPU 2D, Contrôleur USB xHCI, VirtIO-Net 1.0, FAT32, Wi-Fi WPA2, WebAssembly, Gestionnaire de Paquets, Résolveur DNS, Micro-Assembleur x86-64, Window Manager & Compilateur C](#tome-xiv--services-web--https-virtio-gpu-2d-contrôleur-usb-xhci-virtio-net-10-fat32-wi-fi-wpa2-webassembly-gestionnaire-de-paquets-résolveur-dns-micro-assembleur-x86-64-window-manager--compilateur-c)
- [Tome XV : Glossaire Technique, FAQ Système & Index](#tome-xv--glossaire-technique-faq-système--index)

---

# Prolégomènes : Philosophie, Principes & Parcours Didactique

Bienvenue dans le manuel de référence absolue d'**OrbitOne OS**. Ce document est conçu comme un traité exhaustif et méthodique, guidant le lecteur des concepts élémentaires du matériel jusqu'à l'écriture de modules noyau avancés et d'applications Ring 3.

### Le Manifeste Bare-Metal en Rust no_std

OrbitOne OS est entièrement écrit en **Rust moderne** sans bibliothèque standard (`#![no_std]`). Contrairement aux systèmes d'exploitation classiques hérités du C, OrbitOne élimine par construction l'immense majorité des failles de corruption mémoire grâce au système de types et à l'emprunt (*borrow checker*) de Rust :
- **Zéro pointeur suspendu (*Dangling Pointers*)** : L'analyse statique garantit la durée de vie (*lifetimes*) de chaque référence.
- **Zéro course aux données (*Data Races*)** : Les primitives de synchronisation ([`SpinLock`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/sync.rs)) associent la protection de l'accès exclusif à la donnée elle-même via le type `Mutex<T>`.
- **Zéro dépassement de tampon non intercepté (*Buffer Overflows*)** : L'accès aux tableaux et tranches mémoire est systématiquement borné ou protégé par des abstractions formelles testées.

### Les 4 Piliers Cardinaux de Conception

```mermaid
graph LR
    P1[1. Sûreté Mémoire Absolue] --> Core[Noyau OrbitOne]
    P2[2. Zéro Panique en Espace Noyau] --> Core
    P3[3. Isolation Stricte W^X & Ring 3] --> Core
    P4[4. Déterminisme & Préemption SMP] --> Core
```

1. **Sûreté Mémoire Formelle (`Safe Kernel Foundations`)** : L'usage du mot-clé `unsafe` est strictement cantonné aux interactions matérielles bas niveau indispensables (registres MSR, tables de pagination, ports I/O, assembleur nu). Tout le reste du noyau s'appuie sur des abstractions saines et sécurisées.
2. **Zéro Panique en Espace Noyau (`Never Panic`)** : Aucune défaillance d'allocation, aucun paquet réseau malformé, aucun fichier corrompu ne peut provoquer un `panic!` dans le noyau. Toutes les erreurs sont propagées via des types `Result<T, SystemError>` ou résolues par dégradation contrôlée.
3. **Isolation Stricte $W \oplus X$ (`Write XOR Execute`)** : Aucune page mémoire du système ne peut être à la fois accessible en écriture et marquée comme exécutable. Le matériel (bit NX/XD sur x86_64, bit XN sur AArch64) sanctionne immédiatement toute tentative d'exécution de code sur la pile ou le tas.
4. **Déterminisme Temporel & Ordonnancement Équitable** : Le scheduler préemptif cadencé à 100 Hz garantit qu'aucun processus utilisateur ou tâche d'arrière-plan ne peut monopoliser un processeur, même en présence d'une boucle infinie.

---

### Le Cursus Pédagogique "Guide de prise en main" (Niveaux 1 à 6)

Pour maîtriser OrbitOne OS de manière progressive et méthodique, suivez les six étapes ci-dessous :

```
[NIVEAU 1 : L'Explorateur] ───→ Démarrage QEMU, découverte des 117 commandes, navigation VFS, variables $VAR
            │
[NIVEAU 2 : L'Opérateur]   ───→ Manipulation des fichiers, éditeur 'edit', gestion des quotas
            │
[NIVEAU 3 : L'Ingénieur Flux]───→ Pipelines shell '|', redirections '>', signaux POSIX 'kill'
            │
[NIVEAU 4 : L'Admin Système] ──→ Réseau BSD, sockets, inspection '/proc/net', stockage Ext2/GPT
            │
[NIVEAU 5 : Le Développeur]  ──→ SDK 'liborbit', appels système int 0x80, compilation Ring 3
            │
[NIVEAU 6 : L'Architecte]    ──→ SMP multi-cœurs, MMU 4-niveaux, drivers DMA PCI/AHCI, AArch64
```

- **Niveau 1 : L'Explorateur (Prise en main)** :
  Lancez le système sous QEMU (`cargo bootimage && qemu-system-x86_64 ...`). Tapez `help`, `about`, `sysinfo` et `commands`. Apprenez à naviguer dans l'arborescence avec `pwd`, `cd`, `wai` et `ls -la`.
- **Niveau 2 : L'Opérateur (Gestion des Données & Quotas)** :
  Créez vos fichiers avec `touch`, `write`, `append`. Modifiez-les en plein écran avec `edit /tmp/notes.txt`. Ajustez les permissions avec `chmod 0755` et `chown 1000:1000`. Vérifiez l'espace disque et les seuils d'inodes avec `quota`, `repquota` et `df -h`.
- **Niveau 3 : L'Ingénieur Flux (Traitement de Données & Processus)** :
  Maîtrisez les pipelines en mémoire : `ps | grep ring | wc -l`. Examinez les flux hexadécimaux avec `cat /proc/cpuinfo | hexdump`. Contrôlez les tâches en arrière-plan avec `task list`, surveillez avec `top`, et terminez proprement un processus avec `kill -SIGTERM <pid>`.
- **Niveau 4 : L'Administrateur Système (Réseau & Stockage)** :
  Configurez l'interface Ethernet avec `ifconfig` et `dhcp`. Inspectez les sockets avec `netstat` et la télémétrie temps réel `/proc/net/tcp`. Examinez les disques physiques avec `storage`, `drives`, et gérez les partitions avec `fdisk` et `ext2 status`.
- **Niveau 5 : Le Développeur Ring 3 (Espace Utilisateur & `liborbit`)** :
  Comprenez la séparation Ring 0 / Ring 3. Écrivez des programmes autonomes exploitant les 47 syscalls via `liborbit::net` (`TcpStream`, `UdpSocket`), `liborbit::dl` et `liborbit::fs`. Exécutez-les dynamiquement avec `exec` ou le lanceur `user run`.
- **Niveau 6 : L'Architecte du Noyau (Conception Interne & Portabilité)** :
  Plongez dans les entrailles du noyau : les tables de pagination à 4 niveaux, le pont `usercopy`, le scheduler SMP distribué avec vol de travail (*work-stealing*), le compositeur graphique OrbitGUI 2.0 et la portabilité 64 bits AArch64.

---

# Tome I : Amorçage Matériel & Séquence d'Initialisation

### 1.1 Séquence de Boot en 11 Étapes Déterministes

Dès que le bootloader UEFI/BIOS a chargé l'image ELF du noyau et activé le mode long 64 bits, l'exécution débute dans la fonction `kernel_main` ([`src/main.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/main.rs)). Le démarrage s'opère selon 11 étapes strictement ordonnées :

```mermaid
sequenceDiagram
    autonumber
    participant Boot as Bootloader ELF
    participant Core as kernel_main (src/main.rs)
    participant HW as Matériel x86_64
    participant VFS as VFS / Ext2 / TmpFS
    participant Shell as Console Shell

    Boot->>Core: Transmission BootInfo (Map mémoire physique)
    Core->>HW: Étape 1 : Initialisation UART Série COM1 (115200 bauds)
    Core->>HW: Étape 2 : Chargement GDT + TSS + 7 Piles IST
    Core->>HW: Étape 3 : Chargement IDT (256 portes d'interruption)
    Core->>HW: Étape 4 : Détection mémoire & Allocateur de trames
    Core->>HW: Étape 5 : CPUID, Extensions SSE/AVX & Entropie RDRAND
    Core->>HW: Étape 6 : Pagination 4-Niveaux & Découverte Bus PCI
    Core->>HW: Étape 7 : Timer PIT 100 Hz, PIC 8259A & Activation STI
    Core->>HW: Étape 8 : Lecture NVRAM RTC & Ramdisk 512 KiB
    Core->>VFS: Étape 9 : Montage VFS, Quotas TmpFS & Restauration ATA
    Core->>Shell: Étape 10 : Diagnostic Health & Bannière OrbitOne
    Core->>Shell: Étape 11 : Lancement de la Boucle d'Événements Shell
```

> [!NOTE]
> Chaque étape est horodatée en microsecondes et consignée dans le journal binaire circulaire en mémoire ([`src/bootlog.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/bootlog.rs)). La commande `bootlog` (ou `bootlog --json`) permet d'inspecter ce journal à tout instant.

### 1.2 Table des Descripteurs Globaux (GDT) & Modèle de Privilèges

Le module [`src/arch/x86_64/gdt.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/gdt.rs) configure une GDT plate (*flat model*) en mode 64 bits, instaurant deux domaines de sécurité totalement disjoints :

| Sélecteur | Indice | Anneau (DPL) | Rôle & Description | Droits d'Accès |
|---|:---:|:---:|---|---|
| `0x00` | 0 | - | Null Descriptor (Exigé par l'architecture x86) | Inaccessible |
| `0x08` | 1 | Ring 0 | **Kernel Code Segment** : Code 64-bit exécutable du noyau | Exécutable, Lecture, Supervisor |
| `0x10` | 2 | Ring 0 | **Kernel Data Segment** : Données globales et tas noyau | Lecture/Écriture, Supervisor |
| `0x18` | 3 | Ring 3 | **User Data Segment** : Pile et tas des processus utilisateurs | Lecture/Écriture, User |
| `0x20` | 4 | Ring 3 | **User Code Segment** : Binaire ELF utilisateur exécuté | Exécutable, Lecture, User |
| `0x28` | 5 | Ring 0 | **Task State Segment (TSS)** (Descripteur 128-bit) | Pointeur `rsp0` et table IST |

### 1.3 Table des Vecteurs d'Interruption (IDT) & Traitement des 256 Portes

Le module [`src/arch/x86_64/idt.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/idt.rs) peuple l'intégralité des 256 portes de l'IDT :
- **Vecteurs d'Exceptions CPU (0 à 31)** :
  - `0x00` : `#DE` (Divide Error)
  - `0x06` : `#UD` (Invalid Opcode)
  - `0x08` : `#DF` (Double Fault) — Bascule automatique sur la pile isolée **IST1**
  - `0x0D` : `#GP` (General Protection Fault) — Violation de privilèges Ring 0/Ring 3
  - `0x0E` : `#PF` (Page Fault) — Enregistre l'adresse fautive depuis le registre `CR2`
- **Vecteurs d'Interruptions Matérielles (32 à 47)** : Routées via les contrôleurs PIC 8259A en mode cascade (`0x20` et `0xA0`) :
  - `0x20` (IRQ 0) : Timer PIT (100 Hz, cadence l'ordonnanceur préemptif)
  - `0x21` (IRQ 1) : Clavier PS/2 (Lecture non-bloquante du port `0x60`)
  - `0x2B` (IRQ 11) : Contrôleur Ethernet Intel 82540EM (E1000)
  - `0x2C` (IRQ 12) : Souris PS/2
  - `0x2E` (IRQ 14) : Contrôleur ATA Primaire
- **Vecteur d'Appel Système (`0x80`)** : Porte de trappe (*Trap Gate*) configurée avec un DPL de 3, permettant aux processus Ring 3 de basculer vers le noyau via l'instruction assembleur `int 0x80`.

### 1.4 Task State Segment (TSS) & Piles d'Interruption Dédiées (IST)

En mode 64 bits, le TSS n'est plus utilisé pour la commutation de tâches matérielle, mais remplit deux fonctions vitales :
1. **Pile Ring 0 Privilégiée (`rsp0`)** : Lors d'un passage Ring 3 -> Ring 0 (interruption ou syscall), le processeur charge automatiquement `rsp0` dans le registre `RSP` pour éviter qu'une pile utilisateur corrompue n'écrase le noyau.
2. **Interrupt Stack Table (IST)** : 7 pointeurs de pile indépendants de 16 KiB chacun avec pages de garde (*guard pages*). En cas de Double Fault (`#DF`), la CPU charge impérativement la pile **IST1**, garantissant l'analyse du crash même si la pile principale du noyau a débordé.

---

# Tome II : Mémoire Virtuelle, Pagination 4-Niveaux & Pont de Sécurité

### 2.1 Cartographie Canonique x86_64

OrbitOne implémente une division stricte de l'espace d'adressage virtuel 64 bits :

```
+------------------------------------+ 0xFFFF_FFFF_FFFF_FFFF
| Noyau : Fenêtre Mémoire Physique   | 512 GiB (Mapping direct physical offset)
| Noyau : Tas Étendu (FreeList)      | 1 MiB initial (extensible dynamiquement)
| Noyau : Code (.text), Données, BSS | Entrée PML4 n° 0 (Haute Mémoire)
+------------------------------------+ 0xFFFF_8000_0000_0000 (Frontière Espace Noyau)
|                                                                    |
|                   ESPACE CANONIQUE NON-MAPPÉ (TROU NOIR)           |
|                                                                    |
+------------------------------------+ 0x0000_7FFF_FFFF_FFFF (Frontière Espace Utilisateur)
| Espace Utilisateur (Isolé par CR3) | Entrée PML4 n° 1 (512 GiB)
|   - Zone Mappings mmap (R/W, NX)   | Base : 0x80_0040_0000 ..
|   - Tas Dynamique brk (R/W, NX)    | Base : 0x80_0001_0000 ..
|   - Code Binaire ELF (R/X, RO)     | Base : 0x80_0000_0000 ..
+------------------------------------+ 0x0000_0000_0000_0000
```

### 2.2 Arborescence de Pagination 4-Niveaux & Drapeaux Matériels

La traduction d'une adresse virtuelle s'effectue à travers 4 niveaux de tables de 512 entrées chacune :
1. **PML4** (*Page Map Level 4*) — Sélectionné par le registre `CR3`
2. **PDPT** (*Page Directory Pointer Table*)
3. **PD** (*Page Directory*)
4. **PT** (*Page Table*) — Pointe vers la trame physique de 4 KiB

Chaque entrée de table contient des drapeaux matériels fondamentaux :
- **Bit 0 (`Present`)** : La page est résidente en mémoire physique.
- **Bit 1 (`Read/Write`)** : Si 0, la page est en lecture seule (`RO`) ; si 1, l'écriture est autorisée (`RW`).
- **Bit 2 (`User/Supervisor`)** : Si 0, la page est strictement réservée au Ring 0 ; si 1, le Ring 3 peut y accéder.
- **Bit 63 (`No-Execute / NX`)** : Empêche toute exécution d'instruction depuis cette page ($W \oplus X$).

### 2.3 Allocateurs de Mémoire : Trames Physiques & Tas `FreeList`

- **Allocateur de Trames Physiques ([`src/memory.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/memory.rs))** :
  Gère la mémoire vive sous forme de blocs de 4096 octets grâce à une carte de bits (*Bitmap Frame Allocator*).
- **Allocateur de Tas Noyau ([`src/free_list.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/free_list.rs))** :
  Un allocateur par blocs libres chaînés (*FreeList Allocator*) gérant un tas de 1024 KiB. Il fusionne immédiatement les blocs adjacents libérés pour éliminer la fragmentation externe et intègre des canaris de débordement de 32 bits (`0xDEAD_BEEF`).

### 2.4 Le Pont d'Isolation `usercopy`

Lorsqu'un appel système doit lire ou écrire des données depuis l'espace utilisateur, le noyau n'utilise **jamais** de pointeur brut non vérifié. Le module [`src/usercopy.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/usercopy.rs) fournit la fonction fondamentale `check_user_bounds(ptr, len, write)` :
- Rejette tout pointeur nul (`0x0`).
- Rejette tout pointeur dont la plage `[ptr, ptr + len]` chevauche l'espace noyau (`>= 0x0000_8000_0000_0000`).
- Rejette tout débordement arithmétique `ptr + len < ptr`.
- Vérifie que la page cible possède bien le bit `User` et, si une écriture est demandée, le bit `Read/Write`.

```rust
// Extrait de validation usercopy (src/usercopy.rs)
pub fn copy_from_user(src: *const u8, dst: &mut [u8]) -> Result<(), SystemError> {
    check_user_bounds(src as u64, dst.len() as u64, false)?;
    unsafe { core::ptr::copy_nonoverlapping(src, dst.as_mut_ptr(), dst.len()); }
    Ok(())
}
```

### 2.5 Mappings Dynamiques : `SYS_MMAP` & `SYS_MUNMAP`

OrbitOne implémente les syscalls `SYS_MMAP` (`30`) et `SYS_MUNMAP` (`31`) permettant l'allocation dynamique de pages virtuelles pour les processus utilisateurs :
- Support des protections `PROT_READ` (`0x1`), `PROT_WRITE` (`0x2`), `PROT_EXEC` (`0x4`).
- Refus strict de `PROT_WRITE | PROT_EXEC` en respect de la politique $W \oplus X$.
- Mappings anonymes (`MAP_ANONYMOUS`) et fichiers.

### 2.6 Mécanisme Copy-on-Write (CoW), Refcounting Physique & Fork POSIX

Pour garantir des forks POSIX quasi-instantanés ($O(1)$ en allocation mémoire) sans duplication anticipée des données, OrbitOne implémente un moteur complet de **Copy-on-Write (CoW)** matériellement assisté :

1. **Bit CoW Personnalisé de l'OS (`ENTRY_FLAG_COW = 1 << 9`)** :
   Dans l'architecture x86_64, les bits 9 à 11 des entrées de table de pages (PTEs) sont réservés à l'OS. Le bit 9 est utilisé comme marqueur CoW canonique.
2. **Gestionnaire de Références de Trames Physiques ([`src/frame_bitmap.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/frame_bitmap.rs))** :
   La structure `FrameRefCount<const N: usize>` associe à chaque trame physique du pool matériel un compteur de références thread-safe.
   - Initialisé à `1` lors de l'allocation via `alloc_phys_frame()`.
   - Incrémenté lors d'un `clone_user_space()` pour chaque page partagée.
   - Décrémenté lors de la libération d'un espace d'adressage ; la trame n'est restituée au bitmap physique que lorsque son compteur atteint `0`.
3. **Duplication CoW lors de `SYS_FORK` ([`src/arch/x86_64/paging.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/paging.rs))** :
   Le parent et l'enfant partagent les mêmes trames physiques. Les droits d'écriture sont révoqués (`ENTRY_FLAG_WRITABLE` effacé) et le bit `ENTRY_FLAG_COW` est armé sur les deux tables de pages.
4. **Résolution Transparente des Fautes de Page (`#PF`)** :
   Sur tentative d'écriture (violation de protection Ring 3 ou accès noyau pour le compte de l'utilisateur avec `CR0.WP`), le gestionnaire de fautes intercepte l'événement :
   - Si le refcount de la trame est $> 1$ : une nouvelle trame physique privée est allouée, les 4096 octets y sont copiés, l'ancienne trame est déréférencée et la PTE est mise à jour en lecture/écriture (`ENTRY_FLAG_WRITABLE`) avec purge TLB (`invlpg`).
   - Si le refcount est égal à $1$ (propriétaire unique) : la trame est promue directement en écriture sans aucune copie mémoire.
5. **Synchronisation Parent-Enfant & `WNOHANG`** :
   Le syscall `SYS_WAITPID` supporte l'option non bloquante `WNOHANG` (`1`), permettant une scrutation asynchrone des processus enfants sans gel du processus parent.

---

# Tome III : Ordonnancement Préemptif, Scheduler SMP & Machine d'États

### 3.1 Cycle de Vie d'un Processus & Machine d'États des Tâches

Le module [`src/sched.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/sched.rs) gère le multitâche préemptif. Chaque tâche traverse un cycle de vie rigoureusement contrôlé :

```mermaid
stateDiagram-v2
    [*] --> Ready: task_spawn()
    Ready --> Running: pick_next() & switch_context()
    Running --> Ready: Quantum expiré (PIT 100 Hz) / task_yield()
    Running --> Sleeping: sys_nanosleep() / attente I/O
    Sleeping --> Ready: Échéance atteinte (PIT tick)
    Running --> Dead: sys_exit() / signal SIGKILL
    Dead --> [*]: Nettoyage & Libération pile/CR3
```

- **`Ready`** : La tâche est dans la file d'exécution (*RunQueue*) et attend son tour processeur.
- **`Running`** : La tâche s'exécute activement sur le cœur processeur.
- **`Sleeping`** : La tâche est suspendue jusqu'à un timestamp d'horloge futur.
- **`Dead`** : La tâche a terminé son exécution ; ses trames mémoire et ses descripteurs sont nettoyés.

### 3.2 Commutation de Contexte Assembleur Nu (`switch_context`)

La bascule entre deux fils d'exécution s'effectue en assembleur nu x86_64 ([`src/arch/x86_64/context.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/context.rs)) sans altérer les registres non-volatils de l'ABI System V AMD64 (`RBX`, `RBP`, `R12`, `R13`, `R14`, `R15`) :

```nasm
; src/arch/x86_64/context.rs
global switch_context
switch_context:
    ; Sauvegarde du contexte de l'ancienne tâche
    push rbx
    push rbp
    push r12
    push r13
    push r14
    push r15
    mov [rdi], rsp       ; Sauvegarde l'ancien RSP dans old_stack

    ; Chargement du contexte de la nouvelle tâche
    mov rsp, [rsi]       ; Charge le nouveau RSP depuis new_stack
    pop r15
    pop r14
    pop r13
    pop r12
    pop rbp
    pop rbx
    ret                  ; Reprend l'exécution de la nouvelle tâche
```

### 3.3 Horloge PIT 100 Hz & Quantum Dynamique

Le timer programmable PIT 8254 génère une interruption IRQ 0 toutes les 10 millisecondes (100 Hz). À chaque tick :
1. Le compteur d'uptime système est incrémenté.
2. Les tâches en sommeil (`Sleeping`) dont l'échéance est atteinte basculent à l'état `Ready`.
3. Le quantum de temps de la tâche courante est décrémenté. Lorsqu'il tombe à zéro, l'ordonnanceur préempte la tâche et passe la main à la suivante selon une rotation équitable (*Round-Robin*).

### 3.4 Ordonnanceur SMP Multi-Cœurs & Algorithme de Vol de Travail

Le module [`src/smp.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/smp.rs) étend l'ordonnancement aux architectures multi-processeurs symétriques (jusqu'à 16 cœurs APIC) :
- **Files d'Exécution par Cœur (*Per-CPU Runqueues*)** : Chaque cœur physique dispose de sa propre liste de tâches prêtes, éliminant la contention globale sur un verrou unique.
- **Vol de Travail (*Work-Stealing*)** : Lorsqu'un processeur épuise sa file locale, il inspecte les files des cœurs voisins et migre une tâche prête pour équilibrer la charge.
- **Affinité CPU** : Les tâches peuvent être épinglées à un cœur spécifique pour maximiser l'efficacité des caches L1/L2.

---

# Tome IV : Système de Fichiers Virtuel (VFS), Stockage Ext2 & Quotas

### 4.1 Architecture Modulaire du VFS

OrbitOne OS unifie l'accès à tous les types de fichiers (en mémoire, sur disque, pseudo-systèmes, périphériques matériels) sous une arborescence POSIX unique :

```
/
├── dev/          (DevFS : disk0, tty0, null, zero, random)
├── proc/         (ProcFS : cpuinfo, meminfo, uptime, mounts, quota)
│   └── net/      (Télémétrie réseau : tcp, udp, dev)
├── sys/          (SysFS : kernel, fs, memory)
│   └── fs/quota/ (Limits de quota et compteurs d'usage)
├── etc/          (Configuration : hostname, resolv.conf, services.conf)
├── tmp/          (TmpFS Ramdisk 32 KiB avec Quota & Persistance NVRAM)
├── disk/         (OrbitFS / ATA DMA brut)
└── mnt/          (Point de montage Ext2 persistant)
```

### 4.2 TmpFS Ramdisk & Persistance NVRAM

Le répertoire `/tmp` est un système de fichiers en mémoire vive haute performance doté d'une protection native :
- **Plafond de Quota Physique** : 32 KiB maximum pour prémunir le noyau contre les attaques par déni de service (*RAM exhaustion*).
- **Persistance entre Redémarrages** : Lors de l'exécution de `reboot` ou `shutdown`, le contenu de `/tmp` est sérialisé, validé par une somme de contrôle CRC32 et sauvegardé dans le secteur NVRAM réservé du disque. Au boot suivant, il est restauré automatiquement à l'identique.

### 4.3 Pilote Ext2 Complet (Lecture & Écriture)

Le module [`src/ext2.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/ext2.rs) implémente un pilote Ext2 complet conforme au standard Linux :
- **Superbloc (Offset 1024 octets)** : Analyse du nombre total de blocs, d'inodes, de la taille de bloc (1024, 2048 ou 4096 octets) et du nombre magique `0xEF53`.
- **Descripteurs de Groupes de Blocs (*Block Group Descriptors*)** : Localisation des bitmaps de blocs, bitmaps d'inodes et tables d'inodes pour chaque groupe.
- **Inodes & Blocs de Données** : Gestion des 12 pointeurs directs, du pointeur indirect simple, double et triple indirect, permettant la manipulation de fichiers volumineux.
- **Écriture & Allocation Dynamique** : Allocation atomique de blocs libres dans le bitmap de groupe, mise à jour de la taille dans l'inode et synchronisation du cache de secteurs LRU ([`src/sector_cache.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/sector_cache.rs)).

### 4.4 Tables de Partitions MBR & GPT

Le module [`src/mbr.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/mbr.rs) inspecte le secteur LBA 0 et les secteurs LBA 1..=33 :
- **Master Boot Record (MBR)** : Détecte les 4 partitions primaires, leurs drapeaux d'amorçage (`0x80`), leurs types (`0x83` Linux Ext2, `0xEE` GPT Protective) et leurs offsets LBA.
- **GUID Partition Table (GPT)** : Analyse l'en-tête GPT (`EFI PART`), vérifie le CRC32 de l'en-tête et parcourt le tableau des partitions pour créer les nœuds de périphériques `/dev/disk0p1` à `/dev/disk0p4`.

### 4.5 Système de Quotas Multi-Utilisateurs (`SYS_QUOTACTL`)

Le module [`src/quota.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/quota.rs) et le syscall `SYS_QUOTACTL` (`42`) fournissent une comptabilité stricte de l'espace disque et des inodes par utilisateur (UID) et par groupe (GID) :
- Structure `struct if_dqblk` (`DqBlk`) compatible Linux avec seuils *Soft Limit* et *Hard Limit*.
- Période de grâce (*Grace Period*) temporelle pour les dépassements de soft limit.
- Commandes d'administration : `quota`, `setquota`, `repquota`.

### 4.6 Journalisation WAL (Write-Ahead Logging) & Réparation de Fichiers fsck

Le sous-système de résilience du stockage VFS garantit la cohérence des métadonnées face aux coupures d'alimentation inopinées :
- **Journal WAL Transactionnel ([`src/journal.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/journal.rs))** : Journal circulaire séquentiel enregistrant atomiquement chaque opération de modification de fichier (`CreateFile`, `WriteChunk`, `Truncate`, `Delete`, `Chmod`, `Rename`) avec somme de contrôle CRC32 par transaction (`begin_tx`, `log_op`, `commit_tx`, `abort_tx`).
- **Reprise après Panne au Démarrage (`recover_on_boot`)** : Lors de la séquence d'amorçage, le noyau rejoue les transactions validées non synchronisées et annule les transactions orphelines.
- **Vérificateur et Réparateur Ext2 fsck ([`src/fsck.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/fsck.rs), [`src/commands/fsck.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/fsck.rs))** : Moteur d'audit et de correction en 5 passes calqué sur `e2fsck` :
  1. *Passe 1* : Validation de l'intégrité des inodes, des blocs alloués et de la validité des plages LBA.
  2. *Passe 2* : Structure hiérarchique des répertoires, entrées `.` et `..`, validité des noms de fichiers.
  3. *Passe 3* : Connectivité de l'arbre VFS et détection des nœuds orphelins (rattachement automatique dans `/lost+found`).
  4. *Passe 4* : Cohérence des compteurs de liens matériels (`i_links_count`).
  5. *Passe 5* : Réconciliation des bitmaps de blocs et d'inodes libres avec les descripteurs de groupes.

---

# Tome V : Pile Réseau, IPC & Moteur de Pipelines Shell

### 5.1 Pile Réseau Modulaire (Intel E1000, Realtek RTL8169/8136, Wi-Fi RTL8188EE, IPv4, TCP/UDP)

La pile réseau d'OrbitOne ([`src/network/net.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/network/net.rs), [`src/network/tcp.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/network/tcp.rs)) est architecturée en couches modulaires :

```mermaid
graph TD
    NIC["Pilote Ethernet (Intel E1000 / Realtek RTL8136-8169)"] --> RXTX[Anneaux DMA RX / TX]
    RXTX --> ETH[Couche Ethernet II MAC]
    ETH --> ARP[Protocole ARP Table Cache IP->MAC]
    ETH --> IP[Couche IPv4 Filtrage & Routage]
    IP --> ICMP[ICMP Echo Request / Reply 'ping']
    IP --> UDP[Sockets UDP Datagrammes]
    IP --> TCP[Machine d'États TCP Streams]
    UDP --> DHCP[Client DHCP IP Dynamique]
    UDP --> SOCK[Interface Sockets BSD int 0x80]
    TCP --> SOCK
```

- **Pilotes Ethernet (`eth0`) — [`e1000.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/e1000.rs) & [`rtl8169.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/rtl8169.rs)** : Prise en charge Intel E1000 avec repli automatique transparent sur les contrôleurs PCIe Realtek (`10ec:8136` RTL8101E/8106E, `8168`, `8169`, `8161`, `8129`), anneaux DMA RX/TX de 2048 octets.
- **Wi-Fi (`wlan0`) & Persistance Config — [`wifi.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/wifi.rs)** : Détection matérielle Realtek (`10ec:8179` RTL8188EE, `8178`, `B822`) et mise à jour automatique des fichiers `/etc/network.conf`, `/etc/wifi.conf` et `/etc/resolv.conf` lors de toute connexion filaire ou sans-fil (`persist_network_config_files`).
- **Machine d'États TCP ([`src/tcp.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/tcp.rs))** : Gestion rigoureuse des états `CLOSED`, `LISTEN`, `SYN_SENT`, `SYN_RCVD`, `ESTABLISHED`, `FIN_WAIT_1`, `FIN_WAIT_2`, `CLOSE_WAIT`, `TIME_WAIT` avec calcul du checksum TCP sur pseudo-en-tête IPv4.

### 5.2 Tubes Anonymes (Pipes IPC)

Le module [`src/pipe.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/pipe.rs) fournit des tampons circulaires de 4096 octets synchronisés par spinlock :
- L'appel `SYS_PIPE` alloue un couple de descripteurs de fichiers `[read_fd, write_fd]`.
- Envoi automatique du signal `SIGPIPE` et retour de l'erreur `EPIPE` en cas d'écriture sur un tube sans lecteur.

### 5.3 Moteur d'Exécution de Pipelines Shell (`|`)

Le shell intègre un moteur de streaming multi-commandes ([`src/console.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/console.rs)) permettant de chaîner les commandes via le caractère pipe `|` :
- **Capture Console Synchrone ([`src/arch/x86_64/serial.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/serial.rs))** : La sortie de la commande initiale est déviée vers un tampon mémoire sans perte d'octets.
- **Filtres de Traitement en Cascade** :
  - `grep [-i] [-v] <motif>` : Filtrage de lignes par correspondance de sous-chaîne.
  - `wc [-l] [-w] [-c]` : Comptage précis de lignes, mots et octets.
  - `head [-n N]` / `tail [-n N]` : Extraction des premières ou dernières lignes.
  - `hexdump` / `hd` : Inspection binaire avec offsets et représentation ASCII.
  - `cat` : Relais transparent de flux.
- **Combinaison avec Redirections de Fichiers** : Tout pipeline peut être redirigé vers un fichier VFS :
  ```bash
  ps | grep ring | wc -l > /tmp/user_tasks_count.txt
  ```

### 5.4 Variables d'Environnement POSIX & Moteur de Scripts Shell (`src/env.rs`, `src/commands/env.rs`)

OrbitOne propose un gestionnaire d'environnement d'exécution thread-safe conforme aux spécifications POSIX, couplé à un moteur d'expansion dynamique de variables avant interprétation par le shell.

#### Architecture du Magasin d'Environnement (`EnvState`)
Le stockage global repose sur une structure `EnvState` protégée par un spinlock noyau ([`SpinLock<EnvState>`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/sync.rs)) :
- **Variables Prédéfinies à l'Amorçage** :
  - `USER=root` / `HOME=/` / `SHELL=/bin/sh` : Identité d'exécution par défaut.
  - `PATH=/bin:/usr/bin` : Chemins de recherche d'exécutables.
  - `OS=OrbitOne` / `TERM=xterm-256color` : Définition de plateforme et terminal.
  - `PWD=/` : Synchronisé automatiquement lors de tout appel `cd`.
  - `?=0` : Dernier code de retour d'une commande exécutée (convention POSIX).
- **Règles d'Expansion Syntaxique (`src/shell_parse.rs`)** :
  - `$VAR` et `${VAR}` : Remplacement transparent par la valeur textuelle associée.
  - `$?` : Expansion dynamique vers la valeur de code retour courante (`0` pour succès, non-zéro pour erreur).
  - `$$` : Identifiant de processus (PID) de la tâche shell parente (`1`).
  - `\$` : Séquence d'échappement préservant le caractère littéral `$`.

#### Interpréteur de Scripts Batch (`source` / `sh`)
Le sous-système permet l'exécution séquentielle de scripts stockés dans le VFS :
- Lecture ligne par ligne depuis le VFS avec élimination des commentaires (`#`) et des lignes vides.
- Traitement récursif de commandes composées, expansions `$VAR` et pipelines.
- Commande `export KEY=VAL` pour propager de nouvelles définitions dans l'environnement.
- Commande `env` pour exporter ou inspecter les paires clé/valeur actives.
- Commande `unset KEY` pour libérer une variable de l'environnement.

### 5.5 Contrôle des Travaux Shell (Job Control) & Exécution en Arrière-Plan (`src/jobs.rs`, `src/commands/job.rs`)

Le shell d'OrbitOne intègre un gestionnaire de travaux (*Job Control*) conforme aux standards Unix POSIX :
- **Opérateur d'Arrière-Plan `&`** : Toute commande terminée par `&` (analysée par `src/shell_parse.rs::parse_background_operator`) est enregistrée dans la table des travaux et s'exécute de façon asynchrone sans bloquer l'invite interactive.
- **Table des Travaux (`JobTable`)** : Protégée par un spinlock noyau thread-safe, elle attribue un Job ID séquentiel (ex. `[1]`, `[2]`), enregistre le PID de la tâche sous-jacente et surveille sa machine d'état :
  - `Running` : Processus actif s'exécutant en arrière-plan.
  - `Stopped` : Processus suspendu (par signal ou demande opérateur).
  - `Done(code)` : Processus ayant achevé son exécution avec son code de retour.
- **Commandes Dédiées** :
  - `jobs [-l|--json]` : Affiche la liste des travaux, leur PID respectif, leur statut et la commande associée.
  - `fg [%id]` : Bascule un travail d'arrière-plan au premier plan interactif.
  - `bg [%id]` : Relance en arrière-plan un travail préalablement suspendu.

### 5.6 Tubes POSIX Redirigés (`pipe2`, `dup2`) & Signaux Asynchrones Ring 3 (`sigaction`, `sigreturn`)

Pour la communication inter-processus haute performance et la gestion fine des flux :
- **Duplication de Descripteurs (`SYS_DUP2`, Syscall 13)** : Permet de cloner un descripteur vers une cible précise (par exemple rediriger l'extrémité d'un tube vers `stdout` fd 1 ou `stdin` fd 0), garantissant l'encapsulation modulaire des processus enfants.
- **Création de Tubes avec Drapeaux (`SYS_PIPE`, Syscall 11)** : Supporte les drapeaux POSIX `O_CLOEXEC` et `O_NONBLOCK` pour la non-propagation aux sous-processus et la lecture/écriture non bloquante.
- **Signaux Asynchrones Ring 3 (`SYS_SIGACTION`, Syscall 28 & `SYS_SIGRETURN`, Syscall 29)** :
  - Permet aux processus Ring 3 d'enregistrer des gestionnaires d'interruptions logicielles personnalisés (`sigaction`) pour `SIGHUP`, `SIGINT`, `SIGTERM`, `SIGPIPE`, etc.
  - Sauvegarde et restauration atomique du contexte d'exécution de la pile utilisateur lors du déclenchement du gestionnaire et du retour par `sigreturn`.
### 5.7 Protocole Sécurisé TLS 1.3 & Chiffrement Authentifié ChaCha20-Poly1305 (`src/tls.rs`, `src/crypto.rs`)

Le noyau intègre une pile cryptographique bare-metal autonome sans aucune dépendance externe pour sécuriser les communications réseau :
- **Authentificateur Poly1305 (RFC 8439 Section 2.5)** : Calcul d'empreinte d'authentification MAC sur 128 bits modulo le nombre premier $2^{130}-5$, implémenté en arithmétique 26-bit sur 5 membres pour une exécution ultra-rapide et déterministe.
- **Chiffrement Authentifié ChaCha20-Poly1305 AEAD (RFC 8439 Section 2.8)** : Chiffrement symétrique avec données associées (AAD) validé par les vecteurs de test officiels de l'IETF.
- **Couche d'Enregistrement TLS 1.3 (RFC 8446 Record Layer)** :
  - Encapsulation des enregistrements (ChangeCipherSpec `0x14`, Alert `0x15`, Handshake `0x16`, ApplicationData `0x17`) avec version de protocole TLS 1.2/1.3 (`0x0303`/`0x0304`).
  - Générateur de trames `ClientHello` intégrant l'extension SNI (*Server Name Indication*, RFC 6066), la liste des versions supportées (`SupportedVersions` avec `0x0304`) et les groupes de négociation de clés Diffie-Hellman x25519 (`0x001d`).
  - Intégration complète dans la commande réseau `fetch <url> --https` (alias `curl`).

---

# Tome VI : Interface Système, SDK `liborbit` & Table des 50 Syscalls

### 6.1 Convention d'Appel Système (`int 0x80` / `syscall` / `svc #0`)

Le passage entre l'espace utilisateur Ring 3 et le noyau Ring 0 respecte l'ABI System V x86_64 :
- **Numéro d'appel système** : Registre `RAX`
- **Arguments (jusqu'à 6)** : `RDI` (arg 1), `RSI` (arg 2), `RDX` (arg 3), `R10` (arg 4), `R8` (arg 5), `R9` (arg 6)
- **Valeur de retour** : Registre `RAX` (une valeur négative comprise entre `-1` et `-4095` représente un code d'erreur `-errno`).

### 6.2 Table Exhaustive des 84 Appels Système

| Numéro | Constante | Description Fonctionnelle | Arguments Principaux |
|:---:|---|---|---|
| `0` | `SYS_EXIT` | Termine le processus appelant | `rdi: exit_code` |
| `1` | `SYS_WRITE` | Écrit une chaîne sur la console série | `rdi: ptr`, `rsi: len` |
| `2` | `SYS_GETPID` | Retourne le PID de la tâche courante | *(Aucun)* |
| `3` | `SYS_READ` | Lit depuis un descripteur ouvert (fichier/pipe/socket) | `rdi: fd`, `rsi: buf`, `rdx: count` |
| `4` | `SYS_OPEN` | Ouvre ou crée un chemin dans le VFS | `rdi: path`, `rsi: len`, `rdx: flags` |
| `5` | `SYS_CLOSE` | Ferme un descripteur ouvert | `rdi: fd` |
| `6` | `SYS_WRITE_FILE`| Écrit dans un descripteur ouvert | `rdi: fd`, `rsi: buf`, `rdx: count` |
| `7` | `SYS_SEEK` | Modifie la position de lecture/écriture | `rdi: fd`, `rsi: offset`, `rdx: whence` |
| `8` | `SYS_BRK` | Ajuste la limite supérieure du tas utilisateur | `rdi: new_brk` |
| `9` | `SYS_SLEEP` | Endort la tâche appelante en millisecondes | `rdi: ms` |
| `10` | `SYS_YIELD` | Cède volontairement le processeur au scheduler | *(Aucun)* |
| `11` | `SYS_PIPE` | Alloue un couple de descripteurs de tube IPC | `rdi: pipefd_array_ptr` |
| `12` | `SYS_DUP` | Duplique un descripteur ouvert | `rdi: old_fd` |
| `13` | `SYS_DUP2` | Duplique vers un descripteur spécifique | `rdi: old_fd`, `rsi: new_fd` |
| `14` | `SYS_FORK` | Duplique l'espace d'adressage et crée un processus fils | *(Aucun)* |
| `15` | `SYS_EXECVE` | Remplace l'image du processus par un binaire ELF | `rdi: path`, `rsi: argv`, `rdx: envp` |
| `16` | `SYS_WAITPID` | Attend la fin d'exécution d'un processus fils | `rdi: pid`, `rsi: status_ptr`, `rdx: options` |
| `17` | `SYS_SOCKET` | Crée un point de terminaison de communication réseau | `rdi: domain`, `rsi: type`, `rdx: protocol` |
| `18` | `SYS_BIND` | Associe une adresse locale et un port à un socket | `rdi: sockfd`, `rsi: addr_ptr`, `rdx: addrlen` |
| `19` | `SYS_SENDTO` | Envoie un datagramme UDP vers une adresse cible | `rdi: fd`, `rsi: buf`, `rdx: len`, `r10: flags`, `r8: addr` |
| `20` | `SYS_RECVFROM` | Reçoit un datagramme UDP et l'adresse émettrice | `rdi: fd`, `rsi: buf`, `rdx: len`, `r10: flags`, `r8: addr` |
| `21` | `SYS_KILL` | Émet un signal POSIX vers un processus | `rdi: pid`, `rsi: signal` |
| `22` | `SYS_CONNECT` | Établit une connexion TCP vers un serveur distant | `rdi: sockfd`, `rsi: addr_ptr`, `rdx: addrlen` |
| `23` | `SYS_LISTEN` | Place un socket TCP en écoute passive | `rdi: sockfd`, `rsi: backlog` |
| `24` | `SYS_ACCEPT` | Accepte une connexion TCP entrante | `rdi: sockfd`, `rsi: addr_ptr`, `rdx: addrlen_ptr` |
| `25` | `SYS_STAT` | Récupère les métadonnées par chemin VFS | `rdi: path`, `rsi: len`, `rdx: stat_buf` |
| `26` | `SYS_MKDIR` | Crée un nouveau répertoire dans le VFS | `rdi: path`, `rsi: len`, `rdx: mode` |
| `27` | `SYS_UNLINK` | Supprime un fichier régulier du VFS | `rdi: path`, `rsi: path_len` |
| `28` | `SYS_SIGACTION` | Configure un gestionnaire de signal POSIX | `rdi: sig`, `rsi: act_ptr`, `rdx: oldact_ptr` |
| `29` | `SYS_SIGRETURN` | Restaure la pile et les registres après un signal | *(Contexte sur pile)* |
| `30` | `SYS_MMAP` | Alloue une zone de mémoire virtuelle ($W \oplus X$) | `rdi: addr`, `rsi: len`, `rdx: prot`, `r10: flags` |
| `31` | `SYS_MUNMAP` | Libère une zone de mémoire virtuelle | `rdi: addr`, `rsi: len` |
| `32` | `SYS_GETDENTS64`| Lit les entrées d'un répertoire (`linux_dirent64`) | `rdi: fd`, `rsi: dirp`, `rdx: count` |
| `33` | `SYS_RENAME` | Déplace ou renomme un fichier/dossier | `rdi: oldpath`, `rsi: oldlen`, `rdx: newpath`, `r10: newlen`|
| `34` | `SYS_RMDIR` | Supprime un répertoire vide | `rdi: path`, `rsi: path_len` |
| `35` | `SYS_FSTAT` | Métadonnées d'un fichier par descripteur ouvert | `rdi: fd`, `rsi: stat_buf` |
| `36` | `SYS_TRUNCATE`| Redimensionne un fichier par chemin VFS | `rdi: path`, `rsi: len`, `rdx: length` |
| `37` | `SYS_FTRUNCATE`| Redimensionne un fichier par descripteur ouvert | `rdi: fd`, `rsi: length` |
| `38` | `SYS_CHMOD` | Modifie les permissions d'accès octales | `rdi: path`, `rsi: len`, `rdx: mode` |
| `39` | `SYS_CHOWN` | Modifie le propriétaire (UID) et le groupe (GID) | `rdi: path`, `rsi: len`, `rdx: uid`, `r10: gid` |
| `40` | `SYS_GETCWD` | Récupère le répertoire de travail courant de la tâche | `rdi: buf`, `rsi: size` |
| `41` | `SYS_CHDIR` | Modifie le répertoire courant de la tâche | `rdi: path`, `rsi: len` |
| `42` | `SYS_QUOTACTL`| Configure et interroge les quotas utilisateurs | `rdi: cmd`, `rsi: special`, `rdx: id`, `r10: addr` |
| `43` | `SYS_DLOPEN` | Charge une bibliothèque dynamique partagée en mémoire | `rdi: filename`, `rsi: flags` |
| `44` | `SYS_DLSYM` | Résout l'adresse d'un symbole dans une bibliothèque | `rdi: handle`, `rsi: symbol_name` |
| `45` | `SYS_AUDIO_WRITE` | Transmet un flux d'échantillons audio PCM vers le tampon DMA HDA | `rdi: buf`, `rsi: len` |
| `46` | `SYS_POLL` | Scrute l'état des descripteurs pour les événements E/S | `rdi: fds`, `rsi: nfds`, `rdx: timeout` |
| `47` | `SYS_UNSHARE` | Détache le contexte appelant et crée de nouveaux namespaces (`CLONE_NEW*`) | `rdi: flags` |
| `48` | `SYS_SETNS` | Rattache le processus appelant à un namespace existant | `rdi: fd`, `rsi: nstype` |
| `49` | `SYS_PIVOT_ROOT`| Permute la racine du système de fichiers virtuel pour le conteneur | `rdi: new_root`, `rsi: put_old` |
| `53` | `SYS_CLONE` | Crée un thread léger ou processus fils avec partage mémoire / descripteurs | `rdi: flags`, `rsi: stack`, `rdx: parent_tid`, `r10: child_tid`, `r8: tls` |
| `54` | `SYS_ARCH_PRCTL`| Configure la base de segment FS/GS pour le Thread-Local Storage (TLS) | `rdi: code`, `rsi: addr` |
| `55` | `SYS_FUTEX` | Primitives de synchronisation atomique rapide en espace utilisateur (Futex) | `rdi: uaddr`, `rsi: op`, `rdx: val`, `r10: val2`, `r8: uaddr2`, `r9: val3` |
| `56` | `SYS_SCHED_SETAFFINITY`| Définit le masque d'affinité CPU d'un thread ou processus | `rdi: pid`, `rsi: len`, `rdx: mask` |
| `57` | `SYS_SCHED_GETAFFINITY`| Récupère le masque d'affinité processeur actuel | `rdi: pid`, `rsi: len`, `rdx: mask_ptr` |
| `58` | `SYS_SOCKETPAIR`| Alloue une paire de sockets connectés bidirectionnels | `rdi: domain`, `rsi: type`, `rdx: proto`, `r10: sv` |
| `59` | `SYS_OPENPT` | Alloue un pseudo-terminal maître PTY | `rdi: flags` |
| `60` | `SYS_SELECT` | Multiplexage synchrone d'E/S sur ensembles de fds | `rdi: nfds`, `rsi: readfds`, `rdx: writefds`, `r10: exceptfds`, `r8: timeout` |
| `61` | `SYS_MKFIFO` | Crée un tube nommé (FIFO) dans le VFS | `rdi: path`, `rsi: len`, `rdx: mode` |
| `62` | `SYS_SHM_OPEN` | Ouvre ou crée un segment de mémoire partagée POSIX | `rdi: name`, `rsi: len`, `rdx: flags`, `r10: mode` |
| `63` | `SYS_SHM_UNLINK`| Détruit un segment de mémoire partagée POSIX | `rdi: name`, `rsi: len` |
| `64` | `SYS_EPOLL_CREATE`| Crée une instance epoll de notification d'événements | `rdi: size` |
| `65` | `SYS_EPOLL_CTL`| Contrôle les descripteurs surveillés par epoll | `rdi: epfd`, `rsi: op`, `rdx: fd`, `r10: event` |
| `66` | `SYS_EPOLL_WAIT`| Attend des événements E/S sur une instance epoll | `rdi: epfd`, `rsi: events`, `rdx: maxevents`, `r10: timeout` |
| `67` | `SYS_RT_SIGPROCMASK`| Examine ou modifie le masque de signaux bloqués | `rdi: how`, `rsi: set`, `rdx: oldset`, `r10: sigsetsize` |
| `68` | `SYS_RT_SIGPENDING`| Examine les signaux en attente de délivrance | `rdi: set`, `rsi: sigsetsize` |
| `69` | `SYS_RT_SIGSUSPEND`| Remplace temporairement le masque et suspend la tâche | `rdi: mask`, `rsi: sigsetsize` |
| `70` | `SYS_MSYNC` | Synchronise un mapping mémoire avec le stockage | `rdi: addr`, `rsi: len`, `rdx: flags` |
| `71` | `SYS_GETUID` | Retourne l'identifiant utilisateur réel (UID) | *(Aucun)* |
| `72` | `SYS_GETGID` | Retourne l'identifiant groupe réel (GID) | *(Aucun)* |
| `73` | `SYS_SETUID` | Définit l'identifiant utilisateur (privilège root requis) | `rdi: uid` |
| `74` | `SYS_SETGID` | Définit l'identifiant groupe (privilège root requis) | `rdi: gid` |
| `75` | `SYS_SYSLOG` | Contrôle et lecture du journal système noyau | `rdi: type`, `rsi: bufp`, `rdx: len` |
| `76` | `SYS_MPROTECT` | Modifie les protections de mémoire virtuelle ($W \oplus X$) | `rdi: addr`, `rsi: len`, `rdx: prot` |
| `77` | `SYS_CLOCK_GETTIME`| Lit l'horloge temps réel ou monotone haute précision | `rdi: clock_id`, `rsi: tp` |
| `78` | `SYS_NANOSLEEP` | Endort la tâche appelante en nanosecondes | `rdi: req`, `rsi: rem` |
| `79` | `SYS_FCNTL` | Contrôle de descripteur (F_DUPFD, F_GETFD, F_SETFD) | `rdi: fd`, `rsi: cmd`, `rdx: arg` |
| `80` | `SYS_STATVFS` | Statistiques du système de fichiers monté | `rdi: path`, `rsi: len`, `rdx: buf` |
| `81` | `SYS_SYMLINK` | Crée un lien symbolique vers une cible | `rdi: target`, `rsi: target_len`, `rdx: linkpath`, `r10: link_len` |
| `82` | `SYS_READLINK` | Lit la cible d'un lien symbolique | `rdi: path`, `rsi: path_len`, `rdx: buf`, `r10: bufsiz` |
| `83` | `SYS_WAIT4` | Attend l'état d'un processus avec usage de ressources | `rdi: pid`, `rsi: status_ptr`, `rdx: options`, `r10: rusage` |

### 6.3 SDK Utilisateur `liborbit` (`src/liborbit.rs`)

Le runtime utilisateur fournit une bibliothèque standard minimale, élégante et RAII pour développer des programmes Ring 3 en Rust :
- **`liborbit::net::TcpStream`** : Connexion client TCP (`connect`, `write`, `read`, fermeture automatique par `Drop`).
- **`liborbit::net::UdpSocket`** : Socket datagramme (`bind`, `send_to`, `recv_from`).
- **`liborbit::dl`** : Interface de liaison dynamique d'exécution (`dlopen`, `dlsym`, `dlclose`, `RTLD_DEFAULT`, `RTLD_NOW`).
- **`liborbit::unshare` / `liborbit::setns` / `liborbit::pivot_root`** : Primitives d'isolation et de virtualisation légère par conteneurs.
- **`liborbit::audio_write`** : Émission directe d'échantillons audio PCM vers le contrôleur HD Audio DMA.
- **`liborbit::OrbitAlloc`** : Implémentation du trait `core::alloc::GlobalAlloc` adossée à `SYS_BRK` pour permettre l'usage de types dynamiques (`Vec`, `String`, `Box`) en Ring 3.

### 6.4 Chargeur et Lieur Dynamique d'Exécution (`src/dl.rs`)

Le sous-système de liaison dynamique permet aux processus Ring 3 de charger des bibliothèques partagées et de résoudre dynamiquement des symboles à l'exécution :
- **Gestionnaire `DynamicLinker` & Poignées (`LibraryHandle`)** : Enregistrement de bibliothèques ELF64 en mémoire avec compteurs de références (`ref_count`), drapeaux `RTLD_LAZY`, `RTLD_NOW`, `RTLD_GLOBAL` et déchargement sécurisé via `dlclose`.
- **Résolution de Symboles d'Exécution (`SYS_DLSYM`)** : Résolution par bibliothèque ou globale (`RTLD_DEFAULT`) pour les symboles système usuels (`libc.so.6`, `libm.so.6`, `libcrypto.so.3`).
- **Commande `ldd` ([`src/commands/bin.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/bin.rs))** : Inspection des en-têtes ELF64, entrées `PT_DYNAMIC`, tags `DT_NEEDED`, tables de symboles `.dynsym` et chaînes `.dynstr`.

---

# Tome VII : Sécurité, Entropie Matérielle & Audits Formels

### 7.1 Matrice des Menaces & Barrières Architecturales

OrbitOne applique le principe de défense en profondeur (*Defense in Depth*) à chaque niveau de la pile logicielle :

```
+--------------------------------------------------------------------------+
| Attaque Potentielle            | Contre-Mesure Matérielle / Noyau OrbitOne |
+--------------------------------+-----------------------------------------+
| Exécution de shellcode sur tas | Politique W^X stricte (Bit NX matériel)  |
| Écriture en mémoire noyau      | Bit User/Supervisor (Ring 3 vs Ring 0)  |
| Dépassement de pile noyau      | Piles IST séparées + Guard Pages 4 KiB  |
| Débordement d'allocations tas  | Canaris 32-bit (0xDEADBEEF) vérifiés    |
| Falsification de pointeurs     | Module usercopy avec check_user_bounds  |
| Déni de service mémoire TmpFS  | Quota strict de 32 KiB par ramdisk      |
| Prévisibilité cryptographique  | Entropie matérielle CPUID RDRAND        |
+--------------------------------------------------------------------------+
```

### 7.2 Entropie Cryptographique Matérielle (`RDRAND`)

Le module [`src/arch/x86_64/entropy.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/entropy.rs) interroge directement le générateur de nombres aléatoires matériel du processeur via l'instruction assembleur `rdrand`. Ces valeurs alimentent le pseudo-fichier `/dev/random` et protègent la génération des numéros de séquence TCP contre les attaques par prédiction (*TCP Sequence Number Prediction*).

### 7.3 Outils d'Audit Intégrés : `audit` & `stress`

- **Commande `audit` ([`src/commands/system.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/system.rs))** : Vérifie dynamiquement l'intégrité de l'isolation mémoire, les bits NX, les canaris de tas, les quotas et l'état des registres de contrôle `CR0`, `CR3`, `CR4`.
- **Commande `stress`** : Exécute des tests de charge intensive simulant des millions d'allocations, des commutations de contexte à haute fréquence et des transferts réseau concurrents.

---

# Tome VIII : Dictionnaire Exhaustif des 204 Commandes Shell

Le shell interactif d'OrbitOne propose **204 commandes intégrées** réparties en domaines fonctionnels :

### 8.1 Découverte, Manuel & Environnement

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `help` | `help [topic] [-f\|-e]` | Tableau de bord d'aide (`shell`, `system`, `vfs`, `net`, `all`) bilingue français (`-f`) / anglais (`-e`). |
| `commands` | `commands` | Inventaire complet des 204 commandes disponibles. |
| `explain` | `explain <cmd> [-f\|-e] [--json]`| Manuel d'utilisation unifié bilingue (carte ANSI, contexte live, synopsis, options, exemples). |
| `explain all` | `explain all [-f\|-e] [--json]` | Exportation bilingue de l'intégralité du manuel au format JSON machine ou texte. |
| `aliases` | `aliases` | Liste des raccourcis shell actifs (`cn`, `ps`, `st`, `up`, `nano`, `sh`, `w`, `ss`, etc.). |
| `history` | `history [--json]` | Affiche les 16 dernières lignes de commandes exécutées. |
| `clear` | `clear` | Efface le terminal VGA / Série (raccourci : `Ctrl+L`). |
| `echo` | `echo <texte>` | Affiche une chaîne de caractères sur la sortie standard (avec expansion `$VAR`). |
| `export` | `export [KEY=VAL]` | Définit ou exporte une variable d'environnement (`export PATH=/bin`). |
| `env` | `env` | Affiche toutes les variables d'environnement actives. |
| `unset` | `unset <KEY>` | Supprime une variable de l'environnement actif. |
| `source` | `source <script.sh>` | Exécute les commandes d'un script VFS séquentiellement (alias : `sh`). |
| `prompt` | `prompt set <theme>` | Personnalise les couleurs du prompt (`aqua`, `gold`, `ice`, `sn`, `civ`, `ml`, `bf`, `bn`, `tg`, `gb`, `fr`, `usa`, `cv`, `gn`, `lb`, `ng`, `sl`, `gbi`, `gc`). |
| `about` | `about` | Résumé d'ingénierie, version, compilateur et licence d'OrbitOne. |
| `banner` | `banner` | Affiche le logo ASCII art officiel d'OrbitOne OS. |
| `which` | `which <cmd>...` | Localise l'exécutable ou la commande dans le catalogue shell. |
| `type` | `type <cmd>...` | Indique si une commande est un builtin noyau, un alias ou un binaire. |
| `man` | `man <cmd> [-f\|-e] [--try] [--json]` | **OrbitOne Live Manual** : carte ANSI adaptative, état noyau/réseau/RBAC en direct, `man -k <mot>`, aperçu `--try` et suggestions floues. |

### 8.2 Navigation & Gestion du VFS

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `pwd` | `pwd` | Affiche le chemin absolu du répertoire de travail actuel. |
| `cd` | `cd [chemin\|-]` | Change de répertoire courant (supporte `cd -` pour `$OLDPWD`). |
| `wai` | `wai` | *"Who Am I & Where Am I"* : Affiche l'arborescence jusqu'au dossier courant. |
| `ls` | `ls [-l\|-a\|-lh] [path]`| Liste les fichiers avec droits, propriétaire, taille et dates. |
| `cat` | `cat <chemin>` | Affiche le contenu textuel d'un fichier. |
| `more` | `more <chemin>` | Visualiseur de fichier paginé écran par écran. |
| `less` | `less <chemin>` | Visualiseur interactif avec défilement fluide vers le haut et le bas. |
| `head` | `head [-n <N>] <chemin>`| Affiche les $N$ premières lignes d'un fichier (défaut : 10). |
| `tail` | `tail [-n <N>] <chemin>`| Affiche les $N$ dernières lignes d'un fichier (défaut : 10). |
| `wc` | `wc [-l\|-w\|-c] <chemin>`| Compte le nombre de lignes (`-l`), mots (`-w`) ou caractères (`-c`). |
| `grep` | `grep [-i\|-v] <motif>` | Recherche un motif dans un fichier ou un flux piped. |
| `find` | `find [path] [-name *]` | Recherche récursivement des fichiers selon leur nom ou type. |
| `cp` | `cp [-r] <src> <dst>` | Copie un fichier ou une arborescence complète (`-r`). |
| `mv` | `mv <src> <dst>` | Déplace ou renomme un fichier ou dossier dans le VFS. |
| `stat` | `stat <chemin> [--json]` | Affiche les métadonnées complètes (inode, droits, UID, GID, timestamps). |
| `tree` | `tree [chemin]` | Rendu arborescent graphique d'un sous-dossier. |
| `truncate` | `truncate -s <taille>` | Tronque ou étend un fichier à la dimension octale spécifiée. |
| `umask` | `umask [masque_octal]` | Affiche ou modifie le masque de création de fichiers (défaut : `0022`). |
| `du` | `du [-s] [-h] [chemin]` | Calcule l'espace disque occupé par un répertoire. |
| `df` | `df [-h] [--json]` | Affiche l'espace libre et les inodes des systèmes de fichiers montés. |
| `file` | `file <chemin>` | Analyse le contenu et identifie le format du fichier (ELF, texte, etc.). |
| `ln` | `ln [-s] <cible> <nom>` | Crée un lien physique ou symbolique vers un fichier existant. |
| `mount` | `mount [src dst fstype]`| Liste ou attache un système de fichiers sur un point de montage. |
| `umount` | `umount <point_montage>`| Détache proprement un système de fichiers du VFS. |
| `touch` | `touch <chemin>` | Crée un fichier vide ou rafraîchit ses horodatages. |
| `write` | `write <path> <texte>` | Écrit une chaîne de caractères en écrasant le fichier existant. |
| `append` | `append <path> <texte>` | Concatène du texte à la fin d'un fichier VFS existant. |
| `mkdir` | `mkdir <chemin>` | Crée un nouveau répertoire dans l'arborescence. |
| `rm` | `rm [-r\|-f] <chemin>` | Supprime un fichier ou un dossier (avec récursion `-r` et force `-f`). |
| `rmdir` | `rmdir <chemin>` | Supprime un répertoire obligatoirement vide. |
| `chmod` | `chmod <mode> <chemin>` | Modifie les permissions POSIX d'un fichier (ex: `chmod 0755 script.sh`). |
| `chown` | `chown <uid:gid> <path>`| Change l'utilisateur propriétaire et le groupe d'un fichier. |
| `sort` | `sort [-n] [-r] [fichier]`| Trie les lignes d'un fichier texte par ordre alphabétique ou numérique. |
| `uniq` | `uniq [-c] [-d] [fichier]`| Filtre ou dénombre les doublons consécutifs dans un flux textuel. |
| `cut` | `cut -d <delim> -f <champs>`| Découpe et extrait des colonnes ou champs selon un délimiteur. |
| `diff` | `diff [-u] <f1> <f2>` | Compare deux fichiers texte ligne par ligne au format unifié. |
| `base64`| `base64 [-d] [fichier]` | Encode ou décode des données au format Base64 (RFC 4648). |
| `sha256sum`| `sha256sum [fichier...]`| Calcule l'empreinte cryptographique SHA-256 (256 bits) d'un fichier. |
| `sha512sum`| `sha512sum [fichier...]`| Calcule l'empreinte cryptographique SHA-512 (512 bits) d'un fichier. |
| `crc32` | `crc32 [fichier...]` | Calcule la somme de contrôle cyclique CRC32 (32 bits) d'un fichier. |

### 8.3 Quotas, Disques & Stockage

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `quota` | `quota [-u <uid>] [-h]` | Affiche la consommation et les limites de quota utilisateur/groupe. |
| `setquota` | `setquota -u <id> ...` | Configure les seuils soft/hard de blocs et d'inodes (`SYS_QUOTACTL`). |
| `repquota` | `repquota [-a] [--json]`| Rapport récapitulatif global des quotas sur tous les filesystems. |
| `lsblk` | `lsblk [--json]` | Arborescence hiérarchique des périphériques de blocs, partitions et montages. |
| `disk` | `disk [status\|save]` | Pilote de persistance ATA et gestion de la partition `/disk`. |
| `fsdisk` | `fsdisk format` | Formatage et initialisation bas niveau du disque de stockage. |
| `ext2` | `ext2 [status\|ls\|cat]` | Diagnostic, inspection et écriture sur le système de fichiers Ext2. |
| `fdisk` | `fdisk [list\|mbr\|gpt]`| Éditeur et inspecteur de partitions MBR et GPT. |
| `partitions` | `partitions` | Alias d'inspection rapide de la table des partitions détectées. |
| `storage` | `storage [--json]` | Inventaire exhaustif des contrôleurs de stockage (ATA, AHCI, NVMe). |
| `ahci` | `ahci` | Diagnostics détaillés des contrôleurs SATA AHCI 1.0/1.3. |
| `drives` | `drives` | Liste des unités physiques de disques durs et SSD connectées. |
| `cryptfs` | `cryptfs [status\|test\|benchmark\|verify]` | Chiffrement transparent VFS (ChaCha20-Poly1305 AEAD RFC 8439) et vérification d'intégrité anti-bitrot (Merkle-CRC32). |
| `fsck` | `fsck <device> [-y] [-v] [--json]` | Vérificateur et réparateur de cohérence Ext2 en 5 passes (inodes, répertoires, connectivité, liens, bitmaps). |
| `vfat` | `vfat [status\|test\|format\|ls]` | Pilote FAT32 / VFAT LFN natif, formatage partition ESP EFI et listing de répertoires. |
| `install` | `install [list\|preflight\|target <idx> [--confirm] [--ab] [--encrypt]\|slot\|rollback\|verify\|sync]` | Installateur bare-metal (`NVMe`/`AHCI`/`ATA` 64 bits > 2 Tio, pré-audit matériel, GPT + ESP FAT32 `BOOTX64.EFI`/`LIMINE.CFG` + Root Ext2 A/B + ChaCha20-Poly1305 AEAD). |

### 8.4 Processus, Ordonnancement & Ring 3

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `task` | `task [list\|stats]` | Gestion de l'ordonnanceur préemptif (`spawn`, `yield`, `burn`, `quantum`). |
| `tasks` | `tasks` | Affiche la table des tâches d'arrière-plan actives (alias : `ps`). |
| `ps` | `ps [--json]` | Liste tous les processus système avec PID, état, CPU et pile. |
| `kill` | `kill [-sig] <pid>` | **Émet un signal POSIX** vers une tâche (`kill -9 <pid>`, `kill -l`). |
| `jobs` | `jobs [-l\|--json]` | Affiche la table des travaux d'arrière-plan shell avec ID, statut et PID. |
| `fg` | `fg [%id]` | Bascule une tâche d'arrière-plan au premier plan interactif. |
| `bg` | `bg [%id]` | Reprend l'exécution d'une tâche suspendue en arrière-plan. |
| `user` | `user [status\|run]` | Contrôle du sous-système Ring 3 et exécution de programmes intégrés. |
| `exec` | `exec </path/bin> [args]`| Charge et exécute un binaire ELF64 dynamiquement depuis le VFS. |
| `ldd` | `ldd [--json] <binaire>`| Inspecteur de dépendances dynamiques ELF64 et bibliothèques partagées (`DT_NEEDED`, `PT_DYNAMIC`, relocations). |
| `top` | `top` | Moniteur dynamique en temps réel de l'activité CPU et des processus. |
| `smp` | `smp [status\|cores]` | Inspection de la topologie multi-cœurs et des runqueues par APIC. |
| `proc` | `proc [cpu\|mem]` | Affiche la télémétrie des compteurs de performance du noyau. |
| `resources` | `resources` | Bilan global de la consommation mémoire, descripteurs et quotas. |
| `killall` | `killall [-sig] <nom>` | Émet un signal vers tous les processus portant exactement le nom spécifié. |
| `pkill` | `pkill [-sig] <motif>` | Émet un signal vers les processus dont le nom correspond au motif. |

### 8.5 Diagnostic Matériel, Télémétrie & Système

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `cpu` | `cpu [--json]` | Identification CPUID, modèle processeur, fréquence et drapeaux matériels. |
| `memory` | `memory [--json]` | État du tas noyau, mémoire physique libre et blocs de la FreeList. |
| `free` | `free [-h\|-m\|-k] [-t]` | Rapport de la mémoire physique, heap noyau, cache VFS et swap. |
| `lscpu` | `lscpu [--json]` | Synthèse des capacités CPUID, architecture, fréquence et cœurs. |
| `lspci` | `lspci [-v] [--json]` | Énumération des contrôleurs et périphériques PCI sur les bus matériels. |
| `paging` | `paging [--json]` | Structure des tables de pages actives et pool de trames physiques. |
| `selftest` | `selftest` | Exécute à la demande la suite d'auto-tests mémoire du démarrage. |
| `faults` | `faults [--json]` | Compteurs et historiques détaillés des défauts de page (#PF). |
| `keyboard` | `keyboard [--json]` | Diagnostics du pilote clavier PS/2 (buffer, scancodes, modifiers). |
| `date` | `date [-u] [-I\|-R] [+fmt]`| Affiche ou formate la date et l'heure système depuis la RTC CMOS. |
| `dmesg` | `dmesg [-c\|-h] [--json]` | Tampon annulaire des messages d'initialisation et d'exécution du noyau. |
| `sysctl` | `sysctl [-a\|<cle>[=<val>]]`| Lecture et ajustement à chaud des paramètres du noyau (`/proc/sys`). |
| `status` | `status [--json]` | Compteurs globaux d'exécution du système depuis l'amorçage. |
| `health` | `health [--verbose]` | Évaluation de la santé générale du noyau (mémoire, locks, irq). |
| `diagnose` | `diagnose [--json]` | Rapport d'investigation approfondi en cas d'anomalie détectée. |
| `audit` | `audit [--json]` | Vérification des barrières de sécurité, W^X, canaris et isolation. |
| `stress` | `stress [--all]` | Banc d'épreuve de torture du processeur, de la mémoire et du scheduler. |
| `version` | `version` | Numéro de version, tag de compilation et révision du noyau. |
| `info` | `info [--json]` | Vue condensée des caractéristiques de l'environnement d'exécution. |
| `sysinfo` | `sysinfo [--json]` | Vue panoramique complète du système (OS, hardware, mémoire, VFS). |
| `uptime` | `uptime` | Durée de fonctionnement ininterrompu du système en secondes et ticks. |
| `ticks` | `ticks` | Nombre brut d'interruptions d'horloge PIT écoulées depuis le boot. |
| `bootlog` | `bootlog [--json]` | Affiche les événements horodatés de la séquence d'initialisation. |
| `hostname` | `hostname` | Affiche le nom réseau officiel de la machine. |
| `chostname` | `chostname <nom>` | Modifie le nom machine et le persiste immédiatement en NVRAM. |
| `cn` | `cn <nom>` | Raccourci usuel de `chostname`. |
| `uname` | `uname -a` | Affiche les métadonnées système selon la norme standard POSIX. |
| `watch` | `watch -n 2 <cmd>` | Exécute périodiquement une commande pour en surveiller la sortie. |
| `hexdump` | `hexdump -C <path>` | Visualiseur hexadécimal et ASCII pour fichiers et périphériques (alias : `hd`). |
| `logs` | `logs [on\|off]` | Active ou suspend l'affichage des logs noyau en arrière-plan. |
| `outputs` | `outputs [serial\|local]`| Active ou désactive sélectivement les sorties COM1 et VGA. |

### 8.6 Réseau & Communications

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `net` | `net [status\|config]` | Statut global, adresse IP, passerelle, persistance `/etc/network.conf` et lien `eth0`/`wlan0`. |
| `netstat` | `netstat [--json]` | Table des flux TCP actifs, connexions et sockets UDP ouverts. |
| `ifconfig` | `ifconfig [eth0 <ip>]` | Consultation et attribution d'adresses IP statiques et masques réseau. |
| `ip` | `ip [addr\|route]` | Gestionnaire moderne d'adresses réseau et de tables de routage. |
| `route` | `route [add\|del]` | Affichage et modification de la table de routage IPv4 et gateway. |
| `dhcp` | `dhcp [renew\|status]` | Négociation et renouvellement dynamique du bail IP via protocole DHCP. |
| `ping` | `ping <ip> [-c N] [-s taille]` | Émet des requêtes ICMP Echo Request, supporte les tailles personnalisées et calcule le RTT (min/avg/max ms). |
| `nslookup` | `nslookup <domaine>` | Résolution de noms de domaine via le serveur DNS configuré. |
| `ntp` | `ntp [sync\|status]` | Synchronisation de l'horloge système via protocole Network Time. |
| `arp` | `arp [--json]` | Table de correspondance des adresses logiques IPv4 vers MAC physiques. |
| `arping` | `arping <ip>` | Sonde un hôte sur le sous-réseau local par trames ARP directes. |
| `eth` | `eth [--json]` | Diagnostics bas niveau des descripteurs RX/TX du contrôleur Ethernet (`E1000` / `RTL8136-8169`). |
| `ethernet` | `ethernet` | Alias d'inspection matérielle Ethernet de `eth`. |
| `wifi` | `wifi [status\|scan\|connect\|test]` | Sous-système Wi-Fi 802.11, négociation 4-Way Handshake WPA2-PSK et auto-test (alias: `wlan`, `80211`). |
| `wlan` | `wlan [status\|scan\|connect\|test]` | Alias officiel du gestionnaire de station sans-fil Wi-Fi 802.11. |
| `virtnet` | `virtnet [status [--json]\|test\|ping6 <ipv6>]` | Contrôleur VirtIO-Net 1.0, Virtqueues RX/TX, SLAAC EUI-64 et requêtes ICMPv6 (alias: `virtio-net`). |
| `httpd` | `httpd [start\|stop]` | Serveur Web HTTP intégré pour servir des pages depuis le VFS. |
| `fetch` | `fetch <url> [--https]` | Client de téléchargement de fichiers par requête HTTP / HTTPS (TLS 1.3 RFC 8446) (alias : `curl`). |
| `config` | `config [status [-f\|-e]\|cat\|check\|apply\|reset\|test]` | Moteur unifié de configuration déclarative pour DNS, DHCP et Samba (`/etc/services.conf`), validation et auto-test (aliases : `services`, `netconf`). Manuel dédié : [`docs/services-configuration-guide.md`](file:///Users/macbookpro/Sources/repos/rustos-kernel/docs/services-configuration-guide.md). |
| `ss` | `ss [-t] [-u] [-l] [--json]` | Inspection avancée des sockets et ports d'écoute TCP/UDP (alias : `netstat`). |
| `host` | `host <domaine>` | Résolution DNS rapide retournant les adresses A et AAAA. |
| `dig` | `dig <domaine> [type]` | Interrogation DNS détaillée avec drapeaux, TTL et sections d'autorité. |

### 8.7 Graphisme, Audio, Édition & Contrôle de l'Énergie

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `gui` | `gui [start\|stop]` | Lance ou arrête le compositeur graphique de bureau OrbitGUI 2.0. |
| `sound` | `sound [status\|beep\|play\|mute\|pci]` | Synthèse sonore sur haut-parleur PC (PIT Canal 2, Port 0x42/0x61), mélodies et sondage PCI (alias : `beep`). |
| `playwav`| `playwav <file.wav> [--test]` | Lecteur audio HD Audio / AC97 pour fichiers RIFF/WAVE PCM ou tonalité test 440 Hz vers `/dev/dsp`. |
| `mixer` | `mixer [status\|set <L> <R>\|mute]` | Table de mixage logicielle HD Audio (contrôle volume stéréo Master/PCM, balance et atténuation). |
| `edit` | `edit <fichier>` | Éditeur de texte interactif plein écran (alias : `nano`). |
| `power` | `power [status\|sim]` | Bascule entre le mode simulation ACPI et le mode matériel réel. |
| `reboot` | `reboot` | Sauvegarde `/tmp` en NVRAM et déclenche un redémarrage chaud (alias : `rb`). |
| `shutdown` | `shutdown` | Sauvegarde `/tmp` en NVRAM et éteint proprement l'ordinateur via ACPI. |

### 8.8 Virtualisation, Conteneurs, Services Web, GPU & Matériel USB

| Commande | Syntaxe Exemple | Description Synthétique & Options |
|---|---|---|
| `container`| `container [list\|create\|start\|stop\|rm\|inspect\|test]` | Moteur de conteneurs légers, cycle de vie et isolation par namespaces (`--json`). |
| `overlayfs`| `overlayfs [list\|mount\|unmount\|test]` | Système de fichiers empilé, Copy-Up automatique et masquage par Whiteouts (`--json`). |
| `httpd` | `httpd [start [port] [--tls [tls_port]]\|tls [port]\|stop\|status\|get <url>\|test]` | Serveur Web HTTP/1.1 et HTTPS (TLS 1.3 RFC 8446, ChaCha20-Poly1305) natif, dashboard HTML et API REST JSON. |
| `web` | `web [get <url>\|<url>\|status\|test]` | Client HTTP console et navigateur texte pour inspection locale/distante. |
| `gpu` | `gpu [status [--json]\|scan\|res <LxH>\|test]` | Pilote d'accélération matérielle VirtIO-GPU 2D (OASIS VirtIO 1.0, Virtqueues, scanout). |
| `usb` | `usb [status [--json]\|lsusb\|ports\|test]` | Contrôleur d'hôte USB xHCI 1.2 & décodeur de protocoles Boot HID (clavier et souris). |
| `wasm` | `wasm [status [--json]\|test\|demo\|info <file.wasm>\|run <file.wasm> [func] [arg]]` | Machine Virtuelle WebAssembly (WASM MVP 1.0) pure no_std & sandbox bytecode. |
| `pkg` | `pkg [status [--json]\|list\|info <file.opk>\|verify <file.opk>\|install <file.opk> [--force]\|remove <pkg>\|create <name> <ver> <dest> <src> [desc]\|demo\|test]` | Gestionnaire de paquets VFS (.opk) avec chiffrement authentifié RFC 8439 ChaCha20-Poly1305. |
| `wm` | `wm [status [--json]\|start [res]\|stop\|list\|move <id> <x> <y>\|focus <id>\|min <id>\|max <id>\|mouse <x> <y> [-c]\|demo\|test]` | Gestionnaire de fenêtres interactif (double-buffering, glisser-déposer, souris USB/PS2, VirtIO-GPU). |
| `cc` | `cc [status [--json]\|build <src.c> <out.elf>\|<src.c> -o <out.elf>\|emit-asm <src.c>\|eval "<expr>"\|demo\|test]` | Compilateur C minimal auto-hébergé (sous-ensemble C99 -> assembleur x86-64 -> ELF64 natif). |

---

# Tome IX : Sous-Système Graphique & Compositeur OrbitGUI 2.0

Le sous-système graphique ([`src/graphics/`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/graphics/), [`src/gui/`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/gui/)) transforme OrbitOne en une station de travail visuelle moderne :

```mermaid
graph TD
    PCI[Scanner PCI Classe 0x03] --> BGA[Pilote Bochs/QEMU BGA]
    BGA --> FB[Framebuffer Linéaire 32-bit BGRX]
    FB --> Canvas[Moteur Graphique 2D Canvas]
    Canvas --> Compositor[Compositeur OrbitGUI 2.0]
    Compositor --> Win1[Fenêtre Console Terminal]
    Compositor --> Win2[Fenêtre Télémétrie CPU/RAM]
    Compositor --> Win3 = [Barre des Tâches & Horloge]
```

### 9.1 Détection PCI & Double-Backend Hybride

- **TrueColor Framebuffer (BGA / VBE)** : Mappé en haute mémoire physique, il offre des résolutions $640 \times 480$ jusqu'à $3840 \times 2160$ (4K UHD) avec 32 bits par pixel.
- **Backend TUI Bare-Metal de Secours** : Si aucun contrôleur graphique compatible n'est présent, OrbitGUI bascule automatiquement sur un moteur de fenêtrage en mode texte VGA $80 \times 25$ sans interruption de service.

### 9.2 Rendu 2D & Composition Alpha

Le module [`src/graphics/canvas.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/graphics/canvas.rs) fournit une bibliothèque de primitives géométriques sans virgule flottante FPU :
- Composition alpha (Porter-Duff Source Over) pour fenêtres translucides et effets d'ombrage portés.
- Tracé de cercles par algorithme de point médian de Bresenham, rectangles arrondis et dégradés de couleurs 24-bit.
- Courbes télémétriques animées (*sparklines*) pour visualiser l'activité processeur et réseau en temps réel.

### 9.3 Sous-Système Haute Définition Audio (Intel HDA / AC97 PCI DMA) (`src/audio_hda.rs`, `src/wav.rs`)

OrbitOne propose un sous-système audio numérique complet adossé au bus PCI et aux contrôleurs sonores standards :
- **Moteur DMA Matériel & Anneau Circulaire 64 KiB** : Tampon en anneau circulaire alloué en mémoire physique continue pour un streaming sans latence ni coupure (glitch-free).
- **Périphériques VFS `/dev/dsp` et `/dev/audio` ([`src/devfs.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/devfs.rs))** : Points de montage de périphériques caractères standardisés permettant l'injection de flux PCM par simple redirection ou appel système `SYS_AUDIO_WRITE` (`45`).
- **Analyseur Canonique RIFF/WAVE ([`src/wav.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/wav.rs))** : Décodage complet des en-têtes WAV (magique `RIFF`, format `WAVE`, sous-blocs `fmt ` et `data`), validation des métadonnées (fréquence 8 à 192 kHz, 8/16/24/32 bits, mono/stéréo) et extraction des échantillons.
- **Lecteur Audio `playwav` & Mixeur Logiciel `mixer` ([`src/commands/playback.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/playback.rs))** :
  - Commande `playwav` capable de jouer des fichiers VFS ou de synthétiser une onde sinusoïdale pure à 440 Hz (La 3 / Concert A) via l'option `--test`.
  - Commande `mixer` offrant une régulation logicielle précise des gains Master et PCM (0-100%), coupure muet et bascule stéréo.

---

# Tome X : Architecture Multi-Plateforme AArch64 (ARM 64-bit)

Le répertoire [`src/arch/aarch64/`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/aarch64/) assure la portabilité native d'OrbitOne sur les microprocesseurs ARMv8-A et ARMv9-A (cartes Raspberry Pi 4/5, machines virtuelles QEMU virt) :

### 10.1 MMU 4-Niveaux AArch64

- Traduction d'adresses virtuelles 64 bits via les tables L0, L1, L2 et L3 avec granularité standard de 4 KiB.
- Séparation stricte de l'espace d'adressage via les registres `TTBR0_EL1` (espace utilisateur bas) et `TTBR1_EL1` (espace noyau haut).
- Contrôle d'accès mémoire par les bits `AP[2:1]` (Read/Write, Unprivileged/Privileged) et bits d'interdiction d'exécution `UXN` (*User Execute-Never*) et `PXN` (*Privileged Execute-Never*).

### 10.2 Contrôleurs Matériels ARM Standards

- **Generic Interrupt Controller (GICv2 / GICv3)** : Gestion du Distributeur (GICD) et des Interfaces CPU (GICC) pour le routage des interruptions logicielles, privées et périphériques.
- **ARM Generic Timer** : Cadence de l'ordonnanceur préemptif via les registres système `CNTP_TVAL_EL0` et `CNTP_CTL_EL0`.
- **Port Série PrimeCell UART PL011** : Contrôleur série à mémoire mappée (`0x09000000`) avec tampons FIFO.
- **Power State Coordination Interface (PSCI)** : Appels `HVC`/`SMC` pour les fonctions `SYSTEM_OFF` et `SYSTEM_RESET`.

---

# Tome XI : Éditeur de Texte Plein Écran & Environnement Opérateur

### 11.1 L'Éditeur Interactif `edit` / `nano`

Le module [`src/commands/editor.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/editor.rs) dote OrbitOne d'un éditeur de texte interactif autonome :
- **Structure `TextBuffer`** : Tampon dynamique organisant le texte sous forme de lignes de caractères éditables, avec fonctions d'insertion, de scission et de fusion.
- **Navigation Viewport** : Défilement fluide de l'écran lorsque le curseur franchit les limites visibles du terminal.
- **Raccourcis Clavier Opérateur** :
  - `Ctrl + O` : Écriture et synchronisation atomique sur le fichier VFS.
  - `Ctrl + K` : Coupe la ligne courante et la stocke dans le presse-papiers interne.
  - `Ctrl + X` : Quitte l'éditeur et restaure l'affichage normal du shell.

### 11.2 Déploiement : Émulateur QEMU vs Matériel Réel

- **Exécution sous QEMU** :
  ```bash
  cargo bootimage
  qemu-system-x86_64 -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin \
                     -serial stdio -net nic,model=e1000 -net user
  ```
- **Déploiement Bare-Metal sur Clé USB** :
  ```bash
  # Écriture brute de l'image bootable sur périphérique USB (/dev/sdX)
  sudo dd if=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin of=/dev/sdX bs=4M status=progress
  sync
  ```

---

# Tome XII : Contrôleurs de Stockage Modernes (SATA AHCI & NVMe SSD)

Le module [`src/arch/x86_64/ahci.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/ahci.rs) implémente la détection et le pilotage des bus de stockage modernes découverts par le scanneur PCI ([`src/arch/x86_64/pci.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/pci.rs)) :

```
Bus PCI (Classe 0x01 - Mass Storage Controller)
├── Sous-classe 0x01 : Contrôleur IDE Legacy / Parallel ATA (PIO Ports 0x1F0/0x170)
├── Sous-classe 0x06 : Serial ATA AHCI 1.0/1.3 (Mémoire Mappée ABAR / BAR5)
│   └── Jusqu'à 32 ports SATA avec files de commandes DMA Command List
└── Sous-classe 0x08 : NVM Express (NVMe PCIe SSD haute performance)
```

- **SATA AHCI DMA** : Pilotage des registres HBA (*Host Bus Adapter*), activation des moteurs de commandes DMA et gestion des trames FIS (*Frame Information Structure*) pour des transferts disques à haute vitesse sans blocage CPU.
- **Commandes d'Observation** : `storage`, `ahci`, `drives` permettent à l'administrateur d'examiner les adresses de base, les modes de transfert et les capacités des disques physiques raccordés.

### 12.2 Installation Bare-Metal Autonome (`install`) & Script Linux (`install_baremetal.sh`)

OrbitOne prend en charge deux modes d'installation physique sur disque :
- **Depuis le noyau (`install preflight [--json]`, `install target <idx> --confirm [--ab] [--encrypt]`)** :
  - **Pré-audit matériel (`install preflight [--json]`)** : sonde NVMe/AHCI/ATA, réseau (`rtl8169` / `wifi`), capacité disque et détection d'OS tiers (`detect_foreign_os` : Windows/Linux/BSD/macOS) avant toute écriture ; bloque l'écrasement d'un OS existant sans `--force`.
  - **Adressage 64 bits (`u64` LBA)** : support des disques > 2 Tio sur NVMe 1.4 DMA réel, SATA AHCI DMA (`FLUSH CACHE EXT`) et ATA, avec validation CRC32 des 128 entrées GPT.
  - **Topologie Standard ou A/B Atomique (`--ab` & `install slot [status|switch|rollback]`)** : écrit un Protective MBR (avec message BIOS 16-bit explicite) + table GPT (Partition 1 ESP FAT32 + `OrbitOne Root A` [+ `OrbitOne Root B` + `OrbitOne Data` en mode `--ab`]).
  - **Mises à jour non-destructives (`install update` & `install upgrade`)** :
    - `install update <idx> [--source <p>] [--confirm]` : mise à jour corrective sur le slot actif (`BOOTX64.EFI`, `KERNEL.ELF` avec backup `.BAK`, `/etc/os-release`) **sans toucher** à `/etc/services.conf`, `/etc/passwd`, `/home/*`, `/var/*` ni `Data`.
    - `install upgrade <idx> [--source <p>] [--confirm]` : mise à niveau majeure (noyau + services) sur le **slot passif A/B** (`A ↔ B`) avec mise à jour cohérente de `ORBITONE.CFG`/`LIMINE.CFG` (repli double dans `uefi-boot`), préservation de `.auth_state` (`0600`) et **merge additif non-destructif** de `/etc/services.conf` (`services.conf.bak`, 100 % des valeurs existantes préservées). Mode simulation (`dry-run`) par défaut sans `--confirm` et refus sur `TAMPER_LOCKED` ou stub `< 64 Ko`.
  - **Chiffrement AEAD (`--encrypt`)** : génère une clé 256 bits via `entropy::get_random_bytes` et valide le chiffrement authentifié `ChaCha20-Poly1305` (`cryptfs::seal_sector_aead`).
  - **Amorce & Montage automatique** : déploie `/EFI/BOOT/BOOTX64.EFI`, `/EFI/ORBITONE/KERNEL.ELF`, `/ORBITONE.CFG` et `/LIMINE.CFG` (`OrbitBootHandoff`), et `kernel_main` monte automatiquement la partition GPT Ext2 au démarrage (`fs::mount_gpt_root_if_present`).
  - Formate la partition racine en Ext2 et déploie l'arborescence FHS complète (`/bin`, `/boot/efi`, `/dev`, `/etc`, `/home/root`, `/proc`, `/sys`, `/tmp`, `/usr/bin`, `/var/log`) ainsi que `/etc/passwd`, `/etc/shadow` (`0600`), `/etc/roles`, `/etc/fstab` et `/etc/os-release`.
- **Depuis un hôte Linux (`sudo ./scripts/install_baremetal.sh /dev/<disque-entier>`)** :
  - Reconstruit l'image `bootimage` BIOS/CSM, refuse les partitions ou disques système montés, écrit l'image et vérifie l'intégrité des octets relus.

---

# Tome XIII : Virtualisation Légère, Namespaces & Système OverlayFS

Le sous-système de virtualisation d'OrbitOne ([`src/namespace.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/namespace.rs), [`src/overlayfs.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/overlayfs.rs)) implémente un partitionnement strict des ressources du noyau sans surcharge d'émulation matérielle :

### 13.1 Architecture des Namespaces

OrbitOne isole trois axes fondamentaux de l'environnement système :
1. **PID Namespace (`PidNamespace`)** :
   - Table de correspondance bidirectionnelle entre PIDs globaux (Ring 0) et PIDs virtuels (Ring 3).
   - Le processus initial lancé au sein d'un conteneur reçoit systématiquement le **PID virtuel 1** (rôle d'init de conteneur).
   - Les appels système `SYS_GETPID` et la commande `ps` à l'intérieur du conteneur ne voient que les processus enfants de son arborescence propre.
2. **Mount Namespace (`MountNamespace`)** :
   - Arborescence VFS cloisonnée interdisant toute évasion vers la racine globale de l'hôte.
   - Primitives de confinement `chroot` et permutation atomique `pivot_root` (`SYS_PIVOT_ROOT = 49`).
   - Résolution de chemins canonique neutralisant les tentatives de franchissement via les séquences `../..`.
3. **Network & UTS Namespace (`NetNamespace`)** :
   - Isolation du nom d'hôte (`UTS`) propre à chaque conteneur.
   - Interfaces réseau loopback indépendantes et attribution d'adresses IPv4 virtuelles dédiées (ex: `10.0.100.X/24`).

### 13.2 Système de Fichiers en Grappe OverlayFS / UnionFS

Le pilote [`src/overlayfs.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/overlayfs.rs) empile deux couches de stockage pour former une vue unifiée transparente :
- **Couche Inférieure en Lecture Seule (`lowerdir`)** : Image de base immuable du système (ex: rootfs de distribution ou binaire modèle).
- **Couche Supérieure en Lecture-Écriture (`upperdir`)** : Espace inscriptible éphémère ou persistant stockant les modifications propres au conteneur.
- **Point de Montage Fusionné (`merged`)** : Racine virtuelle présentée à l'espace utilisateur.
- **Sémantique Copy-Up** : À la première tentative d'écriture ou modification d'un fichier hérité de `lowerdir`, le fichier est copié instantanément et intégralement vers `upperdir` sans altérer la couche de base immuable.
- **Gestion des Masquages (Whiteouts)** : La suppression d'un fichier hérité génère un marqueur `.wh.<nom>` dans `upperdir`, masquant immédiatement l'élément dans la vue `merged`.

---

# Tome XIV : Services Web & HTTPS, VirtIO-GPU 2D, Contrôleur USB xHCI, VirtIO-Net 1.0, FAT32, Wi-Fi WPA2, WebAssembly, Gestionnaire de Paquets, Résolveur DNS, Micro-Assembleur x86-64, Window Manager & Compilateur C

### 14.1 Serveur Web HTTP/1.1 Embarqué (`src/httpd.rs`)

OrbitOne intègre un démon de serveur Web autonome conforme aux spécifications RFC 7230 et RFC 7231 :
- **Parser & Constructeur HTTP/1.1** : Découpage rapide des requêtes, gestion des en-têtes obligatoires (`Host`, `User-Agent`), persistance `Keep-Alive`, calcul de `Content-Length` et de `Content-Type`.
- **Tableau de Bord HTML Responsive** : Servi à la racine `/` ou `/index.html`, ce dashboard offre une interface visuelle moderne restituant le temps de fonctionnement, l'occupation mémoire, les conteneurs actifs et le catalogue des commandes shell.
- **API REST JSON Native** : Points d'accès d'introspection système `/api/status`, `/api/system`, `/api/containers`, `/api/mounts` et `/api/echo` pour intégration dans des outils de supervision externes.
- **Commande Shell `httpd`** : Contrôleur démon avec `httpd start [port]`, `httpd stop`, `httpd status [--json]`, et suite d'auto-test en 7 passes `httpd test`.

### 14.2 Client Web Console (`src/commands/web.rs`)

Le navigateur console `web` permet aux opérateurs d'interagir avec des services HTTP locaux ou distants directement depuis le terminal texte ou les scripts batch :
- **Requêtes HTTP GET** : Émission de requêtes avec `User-Agent: OrbitOne-Web-Client/0.4.0 (Console/x86_64)`.
- **Rendu Visuel Adaptatif** : Nettoyage et rendu textuel fluide des balises HTML ou mise en forme indentée des charges utiles JSON.

### 14.3 Pilote d'Accélération Matérielle VirtIO-GPU 2D (`src/virtio/`)

Pour dépasser les limites des tampons vidéo linéaires VGA/BGA, OrbitOne intègre un sous-système **VirtIO 1.0 (OASIS)** moderne :
- **Découverte PCI Standard** : Identification de l'accélérateur graphique VirtIO sur le bus PCI (`Vendor: 0x1AF4`, `Device: 0x1050`).
- **Files Virtqueue Scindées (`SplitVirtqueue<N>`)** : Anneaux de descripteurs linéaires DMA (`VirtqDesc`), anneaux disponibles (`VirtqAvail`) et anneaux utilisés (`VirtqUsed`) pour des échanges asynchrones sans copie mémoire.
- **Protocole VirtIO-GPU 2D** :
  - `CMD_RESOURCE_CREATE_2D` : Allocation d'une ressource graphique hôte 32-bit (`B8G8R8A8_UNORM`, etc.).
  - `CMD_RESOURCE_ATTACH_BACKING` : Liaison des pages physiques mémoires du noyau au contrôleur GPU hôte.
  - `CMD_SET_SCANOUT` : Liaison de la surface 2D au moteur de balayage d'affichage.
  - `CMD_TRANSFER_TO_HOST_2D` & `CMD_RESOURCE_FLUSH` : Synchronisation DMA haute vitesse et rafraîchissement écran.
- **Commande Shell `gpu`** : Commande #124 offrant `gpu status [--json]`, `gpu scan`, `gpu res <LxH>` et auto-test matériel `gpu test`.

### 14.4 Contrôleur d'Hôte USB xHCI 1.2 & Périphériques d'Interface Humaine HID

OrbitOne prend en charge les contrôleurs d'hôte USB xHCI (eXtensible Host Controller Interface) pour le matériel moderne :
- **Découverte PCI** : Détection automatique des contrôleurs USB xHCI (Classe `0x0C`, Sous-classe `0x03`, ProgIF `0x30`).
- **Architecture TRB (Transfer Request Block)** : Anneaux circulaires de commandes DMA (`CommandRing`) avec gestion du bit de cycle matériel (*Cycle Bit*) et bascule automatique de pointeurs d'anneaux.
- **Gestionnaire USB & Énumération** : Négociation dynamique des vitesses (`LowSpeed`, `FullSpeed`, `HighSpeed`, `SuperSpeed`), décodage standardisé des descripteurs (`DeviceDescriptor`, `InterfaceDescriptor`, `EndpointDescriptor`).
- **Décodeurs USB HID Boot Protocol** : Prise en charge native des claviers USB (`KeyboardBootReport` avec scancodes vers ASCII) et des souris USB (`MouseBootReport` avec boutons et deltas relatifs X/Y/Z).
- **Commande Shell `usb`** : Commande #125 offrant `usb status [--json]`, `usb lsusb`, `usb ports` et auto-test de la pile `usb test`.

### 14.5 Pilote Réseau VirtIO-Net 1.0 & Pile Dual-Stack IPv6 (`src/virtio/net.rs`, `src/ipv6.rs`)

L'infrastructure réseau virtualisée d'OrbitOne supporte le standard OASIS VirtIO-Net 1.0 et l'adressage Dual-Stack IPv6 complet :
- **Découverte & Spécification VirtIO-Net** : Détection des identifiants PCI Modernes (`0x1AF4:0x1041`) et Legacy (`0x1AF4:0x1000`). Négociation des drapeaux de fonctionnalités `VIRTIO_NET_F_MAC`, `VIRTIO_NET_F_STATUS` et `VIRTIO_NET_F_MTU`.
- **En-Tête de Cadrage VirtIO-Net (`VirtioNetHdr`)** : Structure de 12 octets préfixant chaque trame avec les métadonnées de segmentation matérielle (flags, gso_type, hdr_len, gso_size, csum_start, csum_offset, num_buffers).
- **Virtqueues Scindées RX & TX** : Allocation de files circulaires dédiées (queue 0 pour la réception, queue 1 pour l'émission) avec chaînage de descripteurs DMA sans copie.
- **Pile Réseau Dual-Stack IPv6 (RFC 8200)** :
  - **Représentation Canonique RFC 5952** : Type `Ipv6Address` (16 octets) avec compression `::` de la plus longue séquence de zéros consécutifs et parseur textuel robuste.
  - **Auto-Configuration sans État SLAAC EUI-64** : Dérivation automatique d'adresse link-local (`fe80::/64`) depuis l'adresse MAC Ethernet par insertion des octets `0xFF, 0xFE` et inversion du bit universel/local (U/L).
  - **Protocole ICMPv6 (RFC 4443)** : Génération et traitement des messages Echo Request (type 128) et Echo Reply (type 129), calcul et validation de sommes de contrôle avec pseudo-en-tête IPv6.
- **Commande Shell `virtnet`** : Commande #126 offrant `virtnet status [--json]`, `virtnet test` (auto-test de boucle fermée en émission/réception) et `virtnet ping6 <adresse_ipv6>`.

### 14.5 Système de Fichiers FAT32 / VFAT & Montage Partitions ESP (EFI)

OrbitOne intègre un pilote complet et autonome de système de fichiers FAT32 (`src/fat.rs`) conçu pour les partitions amorçables UEFI (ESP) et les supports amovibles USB :
- **Décodage BPB & FSInfo** : Analyse rigoureuse du BIOS Parameter Block FAT32 (secteurs par cluster, régions réservées, tables FAT jumelles) et validation des signatures de contrôle de la structure FSInfo (`0x41615252`, `0x61417272`, `0xAA550000`).
- **Chaînage de Clusters FAT32 & Masquage 28-bit** : Traitement conforme des pointeurs de clusters 28-bit, gestion des marqueurs de fin de chaîne EOC (`0x0FFFFFFF`) et allocation dynamique de nouveaux blocs de données.
- **Gestion VFAT Noms Longs (LFN)** : Accumulateur UTF-16LE réassemblant les tranches de 13 caractères d'annuaire et transcodage sécurisé en UTF-8 sans allocations superflues, lié à l'alias court 8.3 via somme de contrôle dynamique (`compute_83_checksum`).
- **Formatage Natif `format_fat32`** : Capacité de formater à chaud des volumes vierges pour accueillir des chargeurs UEFI (`/EFI/BOOT/BOOTX64.EFI`) et des fichiers de configuration système.
- **Commande Shell Dédiée `vfat` / `fat32`** : Outil #127 permettant l'inspection des métadonnées du volume (`vfat status [--json]`), la validation par auto-test matériel simulé (`vfat test`), le formatage d'un périphérique (`vfat format <dev> [label]`), et l'exploration de répertoires (`vfat ls [path]`).

### 14.6 Sous-Système Wi-Fi 802.11 & Négociation WPA2-PSK (IEEE 802.11i)

OrbitOne intègre une pile sans-fil native IEEE 802.11 pur `#![no_std]` (`src/wifi.rs`) supportant le chiffrement WPA2-PSK (AES-CCMP) :
- **Décodage & Encodage des Trames 802.11** : Traitement exhaustif de l'en-tête MAC (`Dot11Header`) avec champ `FrameControl` 16 bits (Gestion, Contrôle, Données), adresses MAC émetteur/récepteur/BSSID, et analyseur TLV d'Éléments d'Information (`InformationElement`) pour SSID, canaux radio et suites de chiffrement RSN/WPA2.
- **Cryptographie Sans-Fil Formelle (FIPS / RFC)** : Implémentation native de SHA-1 (RFC 3174), HMAC-SHA1 (RFC 2104), PBKDF2-HMAC-SHA1 (dérivation de la PMK à partir du mot de passe et du SSID) et de la fonction d'expansion PRF-512 générant la PTK (KCK, KEK et TK pour AES-CCMP).
- **Machine d'États 4-Way Handshake (EAPOL-Key)** : Négociation en 4 passes (trames M1, M2, M3, M4) assurant l'échange mutuel de nonces (ANonce, SNonce), la vérification d'intégrité par MIC et l'installation sécurisée des clés de session unicast et multicast (GTK).
- **Commandes Shell & Diagnostics (`wifi`, `wlan`, `80211`)** : Commande #128 offrant le balayage radio instantané (`wifi scan [--json]`), la connexion WPA2 avec acquisition DHCP (`wifi connect <SSID> [password]`), la gestion rfkill (`wifi on` / `wifi off`), et l'auto-test complet de la pile cryptographique (`wifi test`).

### 14.7 Machine Virtuelle WebAssembly (WASM MVP 1.0) & Bytecode Micro-Rust (`src/wasm.rs`)

OrbitOne intègre un environnement d'exécution WebAssembly 1.0 (MVP) pur `#![no_std]` capable d'exécuter du bytecode binaire portable dans un bac à sable (sandbox) confiné :
- **Décodeur Binaire Standard** : Validation rigoureuse de la signature magique `\0asm` (`0x6D736100`), de la version 1 et décodage LEB128 multi-largeurs (`u32`, `i32`, `u64`, `i64`). Analyse modulaire des sections 1 (Type), 2 (Import), 3 (Function), 5 (Memory), 6 (Global), 7 (Export), 10 (Code) et 11 (Data).
- **Machine Virtuelle à Pile (Stack Machine)** : Typage dynamique fort (`I32`, `I64`), cadre d'appels `CallFrame`, et contrôle de flot structuré (`block`, `loop`, `if`, `else`, `br`, `br_if`, `return`, `call`).
- **Mémoire Linéaire & Confinement Matériel** : Pagination mémoire par blocs de 64 KiB (`WASM_PAGE_SIZE = 65536`) jusqu'à 1 MiB max, interception des accès hors-bornes (`MemoryOutOfBounds`), pièges de division par zéro (`DivisionByZero`), et quota de fuel par défaut (`DEFAULT_FUEL_LIMIT = 200000`) garantissant l'immunité du noyau face aux boucles infinies.
- **Commande Shell Dédiée `wasm`** : Commande #129 offrant `wasm status [--json]`, `wasm demo` (calcul de Fibonacci `fib(10)=55`), `wasm info <fichier.wasm>`, `wasm run <fichier.wasm> [func] [arg]`, et l'auto-test complet de conformité `wasm test`.

### 14.8 Gestionnaire de Paquets VFS & Conteneurs Cryptographiques (.opk) (`src/pkg.rs`)

OrbitOne intègre un système de gestion de paquets et de conteneurs binaires portables (`.opk`) garantissant l'intégrité et l'authenticité absolue des binaires déployés dans le VFS :
- **Format Binaire Standardisé `.opk`** : En-tête fixe de 256 octets incluant le nombre magique `\x7fOPK` (`[0x7F, 0x4F, 0x50, 0x4B]`), version 1, métadonnées complètes (Nom, Version, Architecture cible, Auteur, Description, Horodatage de compilation, Nombre de fichiers, Taille de charge utile).
- **Cryptographie AEAD RFC 8439 (ChaCha20-Poly1305)** : Clé de distribution 256 bits, nonce 96 bits et tag d'authentification Poly1305 de 128 bits calculé sur les métadonnées de l'en-tête (AAD) et la charge utile. Toute corruption ou tentative d'altération (*tampering*) d'un seul bit entraîne le rejet immédiat (`IntegrityCheckFailed`) avant toute extraction.
- **Intégration Transparente VFS & Déploiement** : Prise en charge des chemins `/usr/bin`, `/bin`, `/etc`, et `/tmp`. Les binaires installés (WASM, ELF64, scripts) sont immédiatement indexés et visibles dans `ls /usr/bin`, lisibles par le noyau et exécutables.
- **Commande Shell Dédiée `pkg`** : Commande #130 offrant `pkg status [--json]`, `pkg list [--json]`, `pkg repo [list|install]`, `pkg fetch <url>`, `pkg install <file|url> [--force]`, `pkg run <app>`, `pkg info <file.opk>`, `pkg verify <file.opk>`, `pkg remove <pkg>`, `pkg create <name> <version> <dest> <src>`, `pkg demo` et l'auto-test complet de conformité `pkg test`.

### 14.9 Résolveur DNS RFC 1035 / RFC 3596 & Résolution de Noms d'Hôtes (`src/dns.rs`)

OrbitOne intègre un moteur de résolution de noms de domaine (DNS) autonome pur `#![no_std]` communicant sur le port UDP 53 :
- **Encodage & Décodage Wire Format RFC 1035** : Format QNAME par labels préfixés par leur longueur, requêtes récursives avec bit `RD=1` (Recursion Desired), ID de transaction 16 bits aléatoire et validation des drapeaux d'en-tête (QR, Opcode, RCODE).
- **Décompression de Pointeurs avec Garde Anti-Boucle (RFC 1035 §4.1.4)** : Décodage récursif des pointeurs d'adresses (`0xC000`) avec profondeur maximale stricte (max 8) garantissant l'immunité absolue du noyau contre les attaques par boucle infinie de pointeurs compressés.
- **Support des Enregistrements DNS** : Traitement des enregistrements de type A (IPv4), AAAA (IPv6 RFC 3596), CNAME (alias canonique), PTR (résolution inverse), MX (serveurs mail) et TXT (métadonnées textuelles).
- **Cache TTL Dynamique & Hôtes Statiques** : Table de correspondance en mémoire avec expiration automatique basée sur les valeurs TTL, éviction FIFO, hôtes statiques intégrés (`localhost`, `gateway`, `orbitone.local`), et liaison directe avec `fetch` / pile HTTP.
- **Commande Shell Dédiée `dns`** : Commande #131 offrant `dns status [--json]`, `dns resolve <domaine> [A|AAAA|PTR]`, `dns set <ip>`, `dns cache [--clear]`, `dns flush`, et l'auto-test complet de conformité `dns test`.
- **Serveur DNS Local, Zones Directe & Inversée Unifiées (`src/network/dns_server.rs`, `named` / `/etc/services.conf`)** : Support des zones directe (`A`) et inversée (`PTR` / `*.in-addr.arpa`) avec **auto-génération `PTR` (`auto_ptr = true`)**, qualification automatique des noms courts avec `local_zone`, et protection des surcharges `PTR` manuelles (`named add <nom> <ip> [ttl] [--no-ptr]`, `named ptr <ip|arpa> <nom> [ttl]`, `named del <nom|ip|arpa>`, `named zone`, `named test`).

### 14.10 Micro-Assembleur x86-64 Natif & Générateur d'Exécutables ELF64 (`src/assembler.rs`)

OrbitOne intègre un assembleur natif en deux passes pur `#![no_std]` capable de compiler du code source x86-64 directement en binaire machine ou en exécutable ELF64 autonome vérifié par le noyau :
- **Analyse en Deux Passes & Table des Symboles** : Première passe enregistrant les adresses des étiquettes et calculant la taille des instructions ; seconde passe résolvant les sauts relatifs et adresses de symboles sans nécessiter d'outils externes.
- **Jeu d'Instructions x86-64 Supporté** : Registres 64 bits (`rax` à `r15`), préfixe REX (`REX.W`, `REX.R`, `REX.B`), encodage ModR/M, arithmétique et logique (`mov`, `add`, `sub`, `xor`, `cmp`, `and`, `or`, `inc`, `dec`), sauts relatifs conditionnels et inconditionnels (`jmp`, `je`/`jz`, `jne`/`jnz`), appels et retours (`call`, `ret`), primitives système (`syscall`, `int 0x80`, `nop`, `hlt`), et pile (`push`, `pop`).
- **Générateur ELF64 `ET_EXEC` Structuré** : Production d'un en-tête ELF64 standard, table des en-têtes de programmes (`Elf64Phdr`), segment `PT_LOAD` aligné sur page (`0x400000`), et conformité stricte au principe $W \oplus X$ (`PF_R | PF_X`) validée par le chargeur du noyau.
- **Commande Shell Dédiée `as64` / `asm`** : Commande #132 offrant `as64 status [--json]`, `as64 build <source.s> <out.elf>`, `as64 assemble <instruction>` (assemblage interactif), `as64 demo` (binaire hello world dans `/tmp`), et `as64 test`.

### 14.11 Suite d'Applications Userland & Dépôt Officiel .opk (`src/pkg.rs`)

OrbitOne intègre un dépôt officiel d'applications logicielles tierces distribuées sous forme de conteneurs cryptographiques `.opk` signés ChaCha20-Poly1305 :
- **Catalogue de Dépôt Officiel (`REPO_CATALOG`)** : `calc.opk` (Calculatrice scientifique), `sysbench.opk` (Benchmarks matériels), `editor.opk` (Éditeur de texte console), `nettools.opk` (Diagnostics et sondes réseau).
- **Téléchargement Distant & Installation Réseau** : Primitives `pkg fetch <url> [dest]` et `pkg install http://...` coordonnant la résolution de noms DNS, la connexion TCP et l'installation atomique dans `/usr/bin` et `/etc`.
- **Calculatrice Scientifique Userland (`calc` #133)** : Évaluation arithmétique 64 bits (`+`, `-`, `*`, `/`, `%`, `^`, `&`, `|`, `<<`, `>>`), calcul de suite de Fibonacci `fib <n>`, racine carrée entière `sqrt <n>`, et factorielle `fact <n>`.
- **Suite de Benchmarks Système (`sysbench` #134)** : Test de criblage de nombres premiers CPU (débit en ops/sec), benchmark de débit mémoire séquentiel et aléatoire (MB/s), et torture-test VFS `/tmp` (latence et IOPS), avec calcul d'un score d'indice global.

### 14.12 Générateur d'Image Live Bootable Hybride (UEFI + BIOS / Clé USB)

OrbitOne propose un outil de génération d'image ISO universelle (`scripts/create_iso.sh`) :
- **Format Hybride El Torito & MBR** : Extraction automatique du secteur d'amorçage MBR depuis le binaire noyau et encapsulation sans dépendance externe via `xorriso`.
- **Compatibilité Universelle Bare-Metal** : L'image produite (`OrbitOne-bootable.iso`) est immédiatement bootable sur CD/DVD optique, en émulation machine virtuelle (QEMU, VirtualBox, VMware), ou directement déployable sur clé USB matérielle via simple commande `dd if=OrbitOne-bootable.iso of=/dev/sdX bs=4M`.

### 14.13 Serveur TLS 1.3 Natif pour `httpd` (`src/tls.rs`, `src/httpd.rs`)

OrbitOne intègre une terminaison de session serveur TLS 1.3 pure `#![no_std]` conforme à la spécification RFC 8446 :
- **Arithmétique Curve25519 pure `no_std`** : Implémentation basée sur TweetNaCl avec réduction de corps modulo $2^{255}-19$ respectant rigoureusement les vecteurs de test officiels RFC 7748 (génération de paires de clés scalaires et échange diffie-hellman éphémère ECDHE-X25519).
- **Décodage ClientHello & Négociation de Session** : Parsing des extensions TLS 1.3 (`SupportedVersions` 0x0304, `SupportedGroups` x25519, `KeyShare`, `ServerNameIndication` SNI).
- **Dérivation Cryptographique HKDF-SHA256 (RFC 5869)** : Calcul de la clé secrète partagée, extraction du secret de poignée de main (`Handshake Secret`), expansion des clés de chiffrement client/serveur (`server_handshake_traffic_secret`, `client_handshake_traffic_secret`), et génération des clés d'application (`Application Traffic Secrets`).
- **Chiffrement Authentifié Record Layer ChaCha20-Poly1305 (RFC 8439)** : Encapsulation des enregistrements applicatifs avec dérivation du nonce par XOR sur le numéro de séquence 64 bits (`IV ^ seq_num`), protection contre le rejeu et tag d'intégrité Poly1305 128 bits.
- **Intégration HTTPS & Commandes Shell** : `httpd start 8080 --tls 8443` ou `httpd tls 8443` activant la double écoute HTTP en clair et HTTPS chiffré, certificats X.509 stockés sous `/etc/ssl/cert.pem` et `/etc/ssl/key.pem`, et validation par test unitaire/d'intégration dans `httpd test` (Test 8).

### 14.14 Interface Graphique Fenêtrée Interactive (Window Manager #135 `wm`)

OrbitOne élève son sous-système graphique vers un gestionnaire de fenêtres fenêtré interactif complet (`src/gui/mod.rs`, `src/commands/wm.rs`) :
- **Gestionnaire Multi-Fenêtres & Double-Buffering** : Allocation de tampons mémoires linéaires 32 bits par fenêtre, composition fluide à 60 FPS avec barre de titre, icônes d'action (minimiser, maximiser, fermer), et suivi du focus au premier plan (*Z-ordering* dynamique).
- **Glisser-Déposer & Intégration Souris Matérielle/Logicielle** : Prise en charge combinée de la souris PS/2 (IRQ 12) et USB xHCI (`src/usb/hid.rs`), détection du clic gauche sur les barres de titre et translation interactive de coordonnées (drag-and-drop fluide).
- **Accélération Graphique VirtIO-GPU 2D & Fallback BGA** : Rendu accéléré par DMA Virtqueues sous virtualisation moderne ou Framebuffer linéaire Bochs/QEMU BGA VBE 2.0 (1024x768 @ 32 bpp).
- **Commande Shell Dédiée `wm`** : Commande #135 offrant `wm status [--json]`, `wm start [res]`, `wm stop`, `wm list`, `wm move <id> <x> <y>`, `wm focus <id>`, `wm min <id>`, `wm max <id>`, `wm mouse <x> <y> [-c]`, `wm demo` (ouverture des fenêtres Terminal, Calc, Sysbench, Sysinfo), et auto-test complet `wm test`.

### 14.15 Compilateur C Minimal Auto-Hébergé (`cc` #136, `src/cc.rs`)

OrbitOne propose un micro-compilateur C Ring 3 pur `#![no_std]` capable de compiler du code source standard en exécutables binaires ELF64 autonomes sans aucune dépendance externe :
- **Analyseur Lexical & Syntaxique (Lexer / Parser C99)** : Reconnaissance des mots-clés (`int`, `char`, `void`, `return`, `if`, `else`, `while`, `for`), opérateurs arithmétiques (`+`, `-`, `*`, `/`, `%`), logiques et comparatifs (`==`, `!=`, `<`, `<=`, `>`, `>=`), littéraux entiers, caractères et chaînes avec encodage `.byte`.
- **Générateur de Code & Conformité System V AMD64 ABI** : Émission de code machine x86-64 avec gestion des cadres de pile (`push rbp; mov rbp, rsp`), allocation des variables locales (`[rbp - 8]`), passage de paramètres de fonctions selon l'ABI System V (`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`), et extensions d'instructions signées (`imul`, `cqo`, `idiv`, `jl`, `jge`, `jle`, `jg`).
- **Runtime Ring 3 Embarqué** : Inclusion automatique du point d'entrée `_start` effectuant l'appel vers `main()`, suivi des stubs d'appels système POSIX (`write`, `read`, `exit`, `yield`, `getpid`) pour des programmes C autonomes.
- **Commande Shell Dédiée `cc`** : Commande #136 (avec alias `tcc`, `ucc`) offrant `cc status [--json]`, `cc build <src.c> <out.elf>`, `cc <src.c> -o <out.elf>`, `cc emit-asm <src.c>`, `cc eval "<expr>"`, `cc demo` (génération et exécution de code C direct), et auto-test complet `cc test`.

### 14.16 Pilote de Stockage Haute Performance PCIe NVMe 1.4 (`src/nvme.rs`, `src/commands/nvme.rs`)

OrbitOne prend en charge le stockage SSD moderne PCIe NVMe 1.4 sans dépendance C :
- **Découverte PCI & Registres MMIO** : Détection des contrôleurs (Classe `0x01` Mass Storage, Sous-classe `0x08` NVMe, ProgIF `0x02`), configuration des registres CAP, VS, CC, CSTS, AQA, ASQ, ACQ et gestion des Doorbells.
- **Queues d'Administration & d'E/S (SQE 64B / CQE 16B)** : Émission de commandes Identify Controller/Namespace, création dynamique des queues d'E/S et commandes NVM Read/Write/Flush.
- **Intégration Périphérique de Blocs** : Exposition standard dans le VFS sous `/dev/nvme0n1` et commande shell dédiée `nvme` (#137) avec sous-commandes `status`, `list`, `id-ctrl`, `id-ns`, `benchmark`, `read`, `test`.

### 14.17 Multithreading POSIX & Synchronisation Rapide Futex (`src/thread.rs`, `src/futex.rs`, `src/commands/thread.rs`)

OrbitOne introduit le support complet des threads légers et de la synchronisation rapide en espace utilisateur :
- **Sous-système Futex (`SYS_FUTEX` #55)** : Prise en charge des opérations atomiques `FUTEX_WAIT`, `FUTEX_WAKE`, `FUTEX_REQUEUE`, `FUTEX_CMP_REQUEUE` avec masques `FUTEX_BITSET` et gestion de réveil sélectif sans interblocage.
- **Gestionnaire de Threads POSIX (`SYS_CLONE` #53)** : Création de threads légers partageant l'espace mémoire virtuel (`CLONE_VM`), descripteurs de fichiers (`CLONE_FILES`), signaux (`CLONE_SIGHAND`) et Thread-Group (`CLONE_THREAD`).
- **Thread-Local Storage TLS (`SYS_ARCH_PRCTL` #54)** : Configuration des registres MSR IA32_FS_BASE et IA32_GS_BASE pour le support natif des variables thread-local.
- **Commande Shell Dédiée `threads` / `futex`** : Commande #138 avec `threads status`, `threads list`, `threads spawn`, `threads test`, `futex test`.

### 14.18 Serveur SSH-2 Sécurisé Embarqué pur `no_std` (`src/ssh.rs`, `src/commands/ssh.rs`)

OrbitOne intègre un démon serveur SSH-2 sécurisé complet conforme aux RFC 4253, 8731 et 8439 :
- **Échange de Clés & Cryptographie** : Négociation KEX `curve25519-sha256`, dérivation de clés de session de transport RFC 4253 Section 7.2 (IVs, Clés de chiffrement, Clés MAC).
- **Authentification & Shell Distant** : Prise en charge de l'authentification `password` et `none`, multiplexage de canaux (Channel 94 `SSH_MSG_CHANNEL_DATA`) et exécution directe de commandes shell à distance.
- **Commande Shell Dédiée `sshd`** : Commande #139 avec `sshd start [port]`, `sshd stop`, `sshd status`, `sshd sessions`, `sshd test`.

### 14.20 Support d'Amorçage UEFI Natif x86-64 & Protocole GOP (`src/uefi.rs`, `uefi` #141)

OrbitOne prend en charge le démarrage direct sur microprogrammes UEFI 2.10 x86-64 sans passer par le mode CSM legacy :
- **Spécification PE32+ & Application EFI** : Génération autonome de binaires exécutables PE32+ (AMD64) conformes à la norme UEFI avec sous-système `IMAGE_SUBSYSTEM_EFI_APPLICATION` (10) et point d'entrée Long Mode 64-bit.
- **Protocole Graphique GOP (Graphics Output Protocol)** : Acquisition automatique de l'adresse de base du Framebuffer linéaire, de la résolution d'écran (1024x768 par défaut) et de la profondeur de couleur (32 bpp TrueColor BGRX) pour alimenter le compositeur OrbitGUI 2.0.
- **Commande Shell Dédiée `uefi` (Commande #141)** : Outil CLI avec `uefi status [--json]`, `uefi test`, `uefi gop`, et `uefi build-esp [path]` pour générer et déployer le fichier `BOOTX64.EFI` sur la partition système EFI (ESP FAT32).
- **Image ISO Hybride Universelle** : Création d'images disque ISO bootables à la fois en BIOS El Torito legacy et en UEFI GPT natif via partition ESP `efiboot.img`.

### 14.21 Sockets Locales POSIX AF_UNIX / AF_LOCAL & socketpair (`src/unix_socket.rs`, `unixsock` #142)

OrbitOne intègre un sous-système complet de communication locale inter-processus et inter-threads basé sur les domaines UNIX POSIX :
- **Communication en Mémoire & Zéro Pile Réseau** : Transfert direct via tampons circulaires de 4096 octets (`UNIX_SOCKET_BUF_SIZE`) sans encapsulation IP/Ethernet ni latence matérielle.
- **Topologie Duplex Intégral & socketpair** : Primitives créant deux descripteurs de fichiers connectés (`DescriptorKind::SocketUnix`), exploitables immédiatement après un `fork()` pour la communication parent-enfant.
- **Sémantique POSIX de Déconnexion** : Gestion stricte des ruptures de canal (`EPIPE` / `SIGPIPE` sur tentative d'écriture dans un socket dont le pair est fermé, lecture renvoyant EOF `0`).
- **Liaison VFS (bind) & Écoute Serveur** : Possibilité de lier une socket à un chemin absolu du système de fichiers (ex: `/tmp/service.sock`) et de recevoir des connexions clientes (`bind_unix_socket`, `listen_unix_socket`, `connect_unix_socket`).
- **Syscall POSIX #58 (`SYS_SOCKETPAIR`)** : Intégration dans la table d'appels système avec validation sécurisée de mémoire utilisateur (`usercopy`).
- **Commande Shell Dédiée `unixsock` (Commande #142)** : Outil CLI avec `unixsock status [--json]`, `unixsock list`, `unixsock pair`, `unixsock bind <path>` et `unixsock test`.

### 14.22 Mémoire Virtuelle Étendue & Espace de Swap (`src/swap.rs`, `swap` #143)

OrbitOne intègre un gestionnaire de pagination virtuelle et d'espace de swap sur partition brute ATA PIO / NVMe :
- **Spécification SWAPSPACE2** : Formatage, initialisation et vérification de la signature standard de swap aux 10 derniers octets de la première page (offset 4086..4096).
- **Slots de Pagination 4 KiB** : Découpage de la partition brute en blocs de 4096 octets (8 secteurs de 512B) avec table de bits d'allocation et suivi virtuel-physique.
- **Politique d'Éviction LRU (Least Recently Used)** : Sous pression mémoire, le noyau identifie la page utilisateur résidente la plus ancienne, sauvegarde son contenu vers un slot libre du swap et démarque la trame physique correspondante.
- **Swap-In Transparent sur Page Fault (#PF)** : Intégration dans `page_fault_handler` (`src/arch/x86_64/interrupts.rs`). Dès qu'un fil d'exécution tente d'accéder à une page évincée, le noyau alloue une trame physique, recharge son contenu depuis la partition de swap, rétablit le mappage matériel et reprend l'exécution sans incident.
- **Commande Shell Dédiée `swap` (Commande #143)** : Outil CLI complet avec `swap status [--json]`, `swap on <lba> <sectors>`, `swap off`, `swap evict` et `swap test`.

### 14.23 Gestionnaire de Montage & Hotplug de Stockage (`src/storage.rs`, `storage` #91)

OrbitOne propose un sous-système de gestion dynamique du stockage amovible et des périphériques de blocs :
- **Détection Automatique Hotplug** : Scrutation continue et détection des périphériques USB Mass Storage (classe 0x08) énumérés par le contrôleur xHCI, ainsi que des disques secondaires ATA/SATA (`PRIMARY_SLAVE`).
- **Moteur d'Auto-Montage Dynamique** : Montage automatisé des périphériques amovibles sous `/media/<device>` (ex: `/media/usb0`) via la table `DYNAMIC_MOUNTS` du VFS, avec permissions FHS appropriées.
- **Journal Circulaire d'Événements** : Traçabilité des actions `PLUG`, `UNPLUG`, `MOUNT` et `UMOUNT` avec horodatage T+secondes et alertes console en direct (`[storage-hotplug]`).
- **Commande Shell Étendue `storage` (Commande #91)** : Gestion interactive et programmatique via les sous-commandes `storage [status|inventory|devices|hotplug|mount|umount|rescan|automount|test]` avec mode `--json` complet.
### 14.24 Pseudo-Terminaux PTY (`/dev/ptmx`, `/dev/pts/`) & Contrôle de Ligne `termios` (`src/pty.rs`, `pty` #144)

OrbitOne intègre un sous-système de Pseudo-Terminaux (PTY) conforme aux standards POSIX.1-2008 / IEEE Std 1003.1 :
- **Architecture Contrôleur / Réplique (Maître / Esclave)** : Permet aux émulateurs de terminaux graphiques (`wm term`), aux démons distants (`sshd`) et aux outils interactifs de piloter des processus applicatifs à travers une ligne virtuelle bidirectionnelle.
- **Nœud Multiplexeur `/dev/ptmx` & Slaves Dynamiques `/dev/pts/<id>`** : L'ouverture de `/dev/ptmx` via `sys_open` ou `sys_openpt` alloue dynamiquement une paire PTY et enregistre le nœud d'esclave correspondant dans le système de fichiers `/dev/pts/`.
- **Discipline de Ligne POSIX `termios` Complète** :
  - *Mode Canonique (`ICANON`)* : Accumulation des caractères en tampon de ligne avec édition interactive, suppression unitaire Backspace (`VERASE`), effacement de ligne Kill (`VKILL`), et transmission sur saut de ligne ou `VEOF` (Ctrl+D).
  - *Mode Brut (`RAW`)* : Transmission immédiate octet par octet sans traitement, indispensable pour les éditeurs plein écran (`edit`, `nano`) et interfaces temps réel.
  - *Écho Automatique (`ECHO`, `ECHOE`, `ECHOK`, `ECHONL`)* : Rétroaction visuelle configurable vers le terminal maître.
  - *Traduction CR/NL (`ICRNL`, `OPOST`, `ONLCR`)* : Conversion transparente des retours chariots en sauts de ligne en entrée et sortie.
  - *Génération de Signaux Asynchrones (`ISIG`)* : Interception de `VINTR` (Ctrl+C -> `SIGINT`) et `VQUIT` (Ctrl+\ -> `SIGQUIT`) et routage vers la tâche de premier plan (`foreground_pid`).
- **Dimensions de Fenêtre Terminal (`TIOCGWINSZ` / `TIOCSWINSZ`)** : Suivi de la géométrie en lignes, colonnes et pixels via la structure standard `WinSize`.
- **Syscall POSIX Dédié `SYS_OPENPT = 59`** : Allocation directe d'un descripteur maître depuis l'anneau Ring 3, avec routage transparent des lectures et écritures dans la table de descripteurs (`DescriptorKind::PtyMaster` et `DescriptorKind::PtySlave`).
- **Commande Shell Dédiée `pty` (Commande #144)** : Diagnostic et contrôle complet via `pty [status|list|create|close|write|read|termios|winsize|test] [--json]`.

---

# Tome XV : Glossaire Technique, FAQ Système & Index

### 15.1 Glossaire des Termes Fondamentaux

- **APIC (Advanced Programmable Interrupt Controller)** : Contrôleur d'interruption moderne remplaçant le vieux PIC 8259, indispensable pour la coordination des architectures multi-cœurs (Local APIC et I/O APIC).
- **CR3 (Control Register 3)** : Registre du processeur x86_64 contenant l'adresse physique de la table de pagination racine (PML4). La modification de `CR3` permute instantanément tout l'espace d'adressage virtuel.
- **DPL (Descriptor Privilege Level)** : Champ de 2 bits dans un sélecteur de segment ou une porte d'interruption définissant le niveau de privilège requis (`0` pour le noyau, `3` pour l'utilisateur).
- **FreeList** : Structure de données d'allocateur de tas reliant les blocs mémoire inoccupés par une liste simplement chaînée, avec fusion des blocs adjacents lors de la libération.
- **IST (Interrupt Stack Table)** : Mécanisme matériel x86_64 permettant à des interruptions critiques (telles que le Double Fault) de basculer automatiquement sur une pile dédiée connue et saine.
- **OverlayFS** : Système de fichiers unifié empilant une couche immuable (`lowerdir`) et une couche modifiable (`upperdir`) avec sémantique *Copy-Up* et masquage *Whiteouts*.
- **PML4 (Page Map Level 4)** : Table maîtresse du mécanisme de pagination à 4 niveaux sur x86_64, capable d'adresser jusqu'à 256 Tio d'espace virtuel.
- **Ring 0 / Ring 3** : Anneaux de protection matérielle du processeur x86. L'Anneau 0 dispose d'un accès total aux instructions privilégiées et au matériel ; l'Anneau 3 est l'espace cloisonné réservé aux programmes applicatifs.
- **Usercopy** : Mécanisme de sécurité vérifiant méticuleusement la validité, l'alignement et les droits d'un pointeur utilisateur avant que le noyau n'y lise ou n'y écrive la moindre donnée.
- **VirtIO** : Standard d'interface de périphériques virtualisés et accélérés (OASIS VirtIO 1.0) reposant sur des files de descripteurs DMA partagées (*Virtqueues*).
- **$W \oplus X$ (Write XOR Execute)** : Principe de sécurité interdisant à toute page mémoire d'être simultanément inscriptible et exécutable, neutralisant les attaques par injection directe de code machine.

### 15.2 Foire Aux Questions (FAQ)

**Q : Pourquoi OrbitOne OS a-t-il été développé en Rust plutôt qu'en C ou C++ ?**  
*R :* Le langage Rust garantit la sûreté mémoire sans avoir recours à un ramasse-miettes (*garbage collector*). Il élimine statiquement à la compilation les débordements de tampon, les pointeurs suspendus et les courses aux données, qui représentent historiquement plus de 70 % des vulnérabilités critiques dans les noyaux écrits en C.

**Q : Comment fonctionne la virtualisation par conteneurs sous OrbitOne ?**  
*R :* Les conteneurs d'OrbitOne reposent sur des namespaces au niveau du noyau (PID, Mount et Network) combinés au système de fichiers en grappe OverlayFS. Le premier processus démarré dans un conteneur devient le PID 1 virtuel, confiné dans un répertoire isolé via `pivot_root`, tout en bénéficiant de la réplication à l'écriture (Copy-Up) sur la couche de base immuable.

**Q : Comment exécuter un nouveau programme utilisateur Ring 3 ?**  
*R :* Deux méthodes sont offertes :
1. Via les programmes ELF intégrés en tapant `user run <prog>` (par exemple `user run net_demo` ou `user run quota_demo`).
2. En plaçant un binaire ELF64 compilé sur le système de fichiers (`/tmp` ou `/disk`) et en l'invoquant directement avec la commande `exec /chemin/mon_binaire arg1 arg2`.

**Q : Que se passe-t-il si un processus utilisateur plante ou tente une opération illégale ?**  
*R :* L'isolation matérielle Ring 3 intercepte immédiatement la faute (General Protection Fault `#GP` ou Page Fault `#PF`). Le noyau ne panique jamais : il journalise l'anomalie, capture les registres du processus coupable, libère son espace mémoire et restaure le fil d'exécution du shell sans aucune interruption du système.

**Q : Comment fonctionne la redirection par pipeline `|` dans le shell ?**  
*R :* Lorsqu'une commande est exécutée avec un pipe (ex: `ps | grep ring`), le noyau détourne la sortie console de la première commande dans un tampon mémoire dédié. Ce flux textuel est ensuite transmis en entrée des étages de filtrage séquentiels (`grep`, `wc`, `head`, etc.) avant d'être affiché à l'écran ou redirigé vers un fichier VFS.

---

*Fin du Master Book OrbitOne OS — Édition Officielle 2026 — v0.6.0 (Roadmap vers v1.0).*

---

## 16. OrbitDM & Oweb Glass — Démarrage Graphique & Navigateur Zero-Trust (v1.2.0)

### 16.1 OrbitDM (Direct Graphical Boot)
- Sur **OrbitOne-Glass-LTS** (écran `>= 640×480` UEFI GOP ou BGA), une fois le contrat **EULA** accepté (une seule fois), le système démarre directement sur **OrbitDM** sans passer par la console texte.
- **Premier démarrage :** configuration guidée en 2 étapes du mot de passe `root` (`>= 12` caractères, `A-Z`/`a-z`/`0-9`/spécial).
- **Démarrages suivants :** saisie directe du mot de passe `root` → ouverture immédiate du bureau **OrbitGlass 3.5**.
- **Mode Console (`Échap`) :** efface les tampons mémoire et bascule vers la console texte. Sur **OrbitOne-Server-LTS** ou Legacy BIOS `80×25`, OrbitOne reste directement en console **TUI 2.0**.

### 16.2 Oweb Glass (Navigateur Zero-Trust multi-plateforme)
- Basé sur la crate `#![no_std]` partagée **`crates/oweb-core`**, intégrée dans OrbitOne OS (`src/gui/oweb_glass.rs`) et portable sur **Windows, macOS, Linux** (`apps/oweb-desktop`) et **HarmonyOS NEXT** (`apps/oweb-ohos`).
- **Sécurité par construction :** HTTPS-First, zéro JavaScript/cookies/traqueurs, Anti-SSRF IPv4+IPv6 (`::ffff:0:0/96` bloqué), `TlsClientSession` RFC 8446 + parseur X.509 ASN.1 DER, score Zero-Trust en direct (`0–100 %`), et quarantaine VFS `/vfs/quarantine/oweb/` (`0400`, SHA-256).
- **Ergonomie OrbitGlass :** icône officielle **« L’Orbite O1 »** (Titane & Verre Fumé) dans le Dock (`F4`), onglets + Split-View (`Ctrl+\`), Mode Lecture (`R`), Inspecteur Zero-Trust (`I`), cockpits `about:home`, `about:zero-trust`, `about:lan`. Voir [OWEB_GLASS.md](OWEB_GLASS.md).

