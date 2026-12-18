> **Langue :** **Français** | [English](en/ARCHITECTURE.md)

# OrbitOne OS — Architecture Système, Sécurité, Performance & UX

Ce document décrit l'architecture technique de référence d'OrbitOne OS (`#![no_std]`, Rust 2024), ses frontières de confiance, ses garanties de cybersécurité, ses optimisations de performance temps réel et son pipeline d'interface graphique OrbitGlass.

---

## 1. Noyau unique, profils dynamiques & découpage par domaines

OrbitOne OS repose sur **un noyau unique partagé** entre ses deux postures d'exécution (`src/domains.rs`) :
- **OrbitOne Glass LTS** (`SystemProfile::Glass`) : station de travail graphique 32-bpp **OrbitGlass** (BGA / VirtIO-GPU / UEFI LFB), rendu incrémental par *dirty rectangles* (`Canvas::present_dirty`), tiling hybride (`Floating` / `TilingBsp` / `Focus`), anti-aliasing 4×4 & Xiaolin Wu, souris PS/2 & USB HID.
- **OrbitOne Server LTS** (`SystemProfile::Server`, ou `--features server`) : édition headless sans pile graphique active (`gui::start_gui_mode()` et `gui::poll()` court-circuitent dès la lecture atomique du profil), surface d'attaque et empreinte mémoire réduites. Le profil Cargo `--features minimal-ring0` isole en outre les outils/services lourds pour les cibles embarquées et microservices Ring 3 (`httpd.opk`).

Le profil actif est persisté dans `/etc/profile.conf`, chargé dès le boot avant `init::init()`, et basculable à chaud par `root` via `profile [status|glass|server]`. L'identité active (`crate::domains::active_edition_name()`) est exposée au démarrage, dans `version` et `uname`.

OrbitOne sépare la couche matérielle (`src/arch/`), le HAL unifié (`src/hal/`) et les pilotes multi-appareils (`src/drivers/`) du noyau portable, avec des frontières explicites par domaine dans [`src/domains.rs`](../src/domains.rs) :

```mermaid
flowchart TD
    HAL["Couche Matérielle & HAL (src/arch/{x86_64, aarch64, riscv64} + src/hal/ + src/drivers/)"] --> KERNEL["Cœur Noyau Ring 0 (memory, paging, sched, syscall, usercopy)"]
    KERNEL --> DOM_SEC["domains::security (auth, peer_auth, crypto, ed25519, firewall, SecurityPosture)"]
    KERNEL --> DOM_IN["domains::input (keyboard_layout, serial_input, UART/SGR codec)"]
    KERNEL --> DOM_STO["domains::storage (vfs, ext2, fat, diskfs, overlayfs, cryptfs, nvme, sector_cache)"]
    KERNEL --> DOM_NET["domains::network (tcp, ipv6, dns, dhcpd, httpd, tls, ssh, route)"]
    KERNEL --> DOM_RT["domains::runtime (sched, cgroup, namespace, epoll, futex, wasm)"]
    DOM_IN --> DOM_DISP["domains::display (graphics Canvas/BGA, gui OrbitGlass, terminal_gfx Sixel/TrueColor)"]
    DOM_SEC --> DOM_DISP
```

### Domaines fonctionnels et arborescence physique (`src/`)

La racine `src/` ne contient plus que `main.rs`, `lib.rs` et `domains.rs` ; tous les modules sont rangés dans des répertoires métier explicites :

| Répertoire / Domaine | Responsabilité | Modules clés |
| :--- | :--- | :--- |
| `src/arch/` | Couche ISA (`x86_64`, `aarch64`, `riscv64`) | `gdt`, `interrupts`, `paging`, `mmu`, `vectors`, `power` (PSCI), `riscv64/mod.rs` (Sv39/PLIC/SBI) |
| `src/hal/` & `src/drivers/` | HAL unifié & pilotes multi-appareils portables | `BlockRegistry`, `NetRegistry`, `fdt`, `peripherals`, `shell`, `multi_device` (BCM2711, Touch, Audio DMA, TSN, CAN, Wi-Fi, BT) |
| `src/input/` (`domains::input`) | Décodage clavier multi-dispositions, composition Unicode, entrée série et éditeur de ligne | `keyboard_layout`, `keyboard_tables`, `keyboard_profiles`, `serial_input`, `line_editor`, `console`, `ime`, `text_input`, `pager` |
| `src/graphics/` & `src/gui/` (`domains::display`) | Double-buffering 32-bpp, compositeur OrbitGlass clair/sombre, rendu terminal Sixel & TrueColor | `canvas`, `bga`, `font`, `unicode_font`, `premium`, `workspace`, `desktop`, `style`, `terminal_gfx` |
| `src/security/` (`domains::security`) | Contrôle d'accès, cryptographie, isolation Ring 3, temps constant, effacement volatil | `auth`, `peer_auth`, `crypto`, `ed25519`, `entropy`, `usercopy`, `firewall`, `permissions`, `rlimit` |
| `src/storage/` (`domains::storage`) | VFS unifié, systèmes de fichiers persistants, chiffrement secteur et journal WAL | `fs`, `diskfs`, `ext2`, `fat`, `overlayfs`, `cryptfs`, `nvme`, `block`, `sector_cache`, `journal`, `fsck`, `quota` |
| `src/network/` (`domains::network`) | Pile dual-stack IPv4/IPv6, transport chiffré et services réseau embarqués | `net`, `tcp`, `ipv6`, `route`, `socket`, `dns`, `dhcpd`, `httpd`, `tls`, `ssh`, `smb2`, `nfsd`, `wifi` |
| `src/kernel/` (`domains::runtime`) | Cœur Ring 0, ordonnancement, mémoire, syscalls, IPC, namespaces/cgroups | `task`, `thread`, `sched`, `memory`, `mman`, `syscall`, `cgroup`, `namespace`, `epoll`, `poll`, `futex`, `elf` |
| `src/devtools/`, `src/leger/`, `src/commands/` | Compilateurs, runtime WASM, éditeur `leger`, shell & bus/drivers (`usb/`, `virtio/`) | `cc`, `assembler`, `wasm`, `pkg`, `audio`, `audio_hda`, `leger/*`, `commands/*` |

---

## 2. Architecture Cybersécurité (Defense in Depth)

1. **Garantie Zéro-Panic Noyau** :
   - Aucune construction susceptible de paniquer (`.unwrap()`, `.expect()`, `panic!()`, `assert!()`) hors `#[cfg(test)]`, vérifiée automatiquement par [`scripts/check_zero_panic.py`](../scripts/check_zero_panic.py).
2. **Audit strict des blocs `unsafe`** :
   - Tout bloc `unsafe` requiert un commentaire `// SAFETY:` justifiant ses invariants, vérifié par [`scripts/check_unsafe_docs.sh`](../scripts/check_unsafe_docs.sh) (`undocumented_unsafe_blocks`, `missing_safety_doc`).
3. **Isolation Ring 3 / Ring 0 (`CR4.SMEP`/`SMAP`, `W^X`, `usercopy`, `CAP_*`, `SyscallPolicy`)** :
   - Activation matérielle réelle de `CR4.SMEP` et `CR4.SMAP` (`src/arch/x86_64/paging.rs`) et `W^X` strict (`IA32_EFER.NXE` + `p_flags`) dans `uefi-boot`.
   - [`src/security/usercopy.rs`](../src/security/usercopy.rs) encapsule les accès utilisateur avec `stac`/`clac`, rejette tout pointeur nul, débordement arithmétique (`checked_add`), adresse noyau (`>= 0x8000_0000_0000_0000`) et vérifie les droits de lecture/écriture page par page.
   - Chaque tâche porte un masque de capacités granulaires (`CAP_*` dans `src/security/auth.rs`) et une politique `SyscallPolicy` (`Full`, `ServerDaemon`, `SandboxedApp`) héritée strictement sur `fork()`, avec confinement `/sbin/<service>` dans `InitSupervisor` et paquets Ring 3 signés Ed25519 (`httpd.opk`).
4. **Primitives résistantes aux canaux auxiliaires et à la rémanence mémoire** :
   - `domains::security::constant_time_eq` : comparaison en temps constant sans court-circuit avec barrière compilateur `SeqCst`.
   - `domains::security::secure_zero` : remise à zéro via `write_volatile` + barrière `SeqCst` empêchant la suppression des écritures mortes par LLVM.
   - `domains::security::SecurityPosture::capture()` : évaluation temps réel intégrée jusque dans la barre d'état OrbitGlass.
5. **Authentification & Zero-Trust LAN** :
   - Authentification RBAC, signatures `Ed25519`, chiffrement `ChaCha20-Poly1305` (`cryptfs`, `tls`), pare-feu déclaratif et approbation explicite des pairs LAN (`peer_auth`).

---

## 3. Architecture UX & Rendu Graphique (`OrbitGlass 32-bpp`)

Sur **OrbitOne Glass LTS**, `gui start` lance exclusivement le vrai compositeur **OrbitGlass 32-bpp** (`0xAARRGGBB`) sur le framebuffer matériel (BGA / VirtIO-GPU / UEFI LFB) :

1. **Design System OrbitGlass & Sécurité IHM** :
   - Thème clair/sombre adaptatif (`WALLPAPER_CACHE`), fenêtres à coins arrondis anti-aliasés 4×4 (`corner_coverage`) et tracés Xiaolin Wu (`draw_line_aa`), badges de confiance non falsifiables (`[SYS]`/`[SVC]`/`[SBX]`), mode **Trusted UI (Secure Attention Key)** isolant la saisie, et agencement hybride `Floating` / `TilingBsp` / `Focus` multi-workspaces.
   - Composition des surfaces clients Ring 3 `WaylandSurface` depuis la mémoire partagée `SHM` (`Canvas::blit_argb32`).
2. **Sortie propre par `Échap`** :
   - La touche `Échap` (clavier PS/2 ou série `0x1B` / `Ctrl+G`) ferme les éventuels overlays puis restaure proprement le mode console texte et le prompt shell.

---

## 4. Ingénierie de Performance

- **Rendu incrémental par *Dirty Rectangles* (`Canvas::present_dirty`), double-buffering BGA (`VIRT_HEIGHT` / `Y_OFFSET`) & `WALLPAPER_CACHE`** : suivi de la zone modifiée sur `Canvas` afin de ne transférer vers le LFB que les pixels réellement mis à jour.
- **IPC Zero-Copy (`SHM` 4 MiB + `sys_futex`)** : partage de frames physiques entre processus Ring 3 et réveil direct par l'ordonnanceur sans attente active.
- **Cache sectoriel et tampon circulaire** : [`src/storage/sector_cache.rs`](../src/storage/sector_cache.rs) et tampon console non destructif dans [`src/arch/x86_64/local_console.rs`](../src/arch/x86_64/local_console.rs).
- **Empreinte Server LTS** : avec `--features server` ou `profile server`, la pile graphique est désactivée sans allocation framebuffer ni cycles CPU graphiques.

---

## 5. État d'Évolutivité Multi-Architectures & Ring 3 (Implémenté)

Les jalons de passage à l'échelle multi-cœurs et multi-appareils sont détaillés dans [`MULTI_DEVICE_ARCHITECTURE_ROADMAP.md`](MULTI_DEVICE_ARCHITECTURE_ROADMAP.md) (4 chantiers à **100 %**) :

1. **HAL unifié & Multi-Architectures** : `src/hal/` (`BlockRegistry`, `NetRegistry`, `fdt`, `peripherals`, `shell`) et `src/drivers/multi_device.rs` unifient `x86_64`, `aarch64` (QEMU `virt` + **Raspberry Pi 4 / BCM2711 `kernel8.img`**) et `riscv64` (**OpenSBI** + **Sv39** + **PLIC**).
2. **Micro-noyau & Services Ring 3** : profil `--features minimal-ring0` et extraction Ring 3 signée Ed25519 (`httpd.opk` via `scripts/build_ring3_services.sh`).
3. **Ordonnancement & SMP** : `DynamicTaskTable` avec file de débordement (`>16` tâches dans `src/kernel/sched.rs`) et amorçage SMP multi-cœurs via **PSCI** (AArch64) et **SBI HSM** (RISC-V 64).
