> **Langue :** **Français** | [English](en/ORBITONE_VS_LINUX_MAC.md)

# OrbitOne OS vs Linux, macOS, Windows 11 & HarmonyOS — Manifeste Architectural & Comparatif Technique

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**Compatibilité Réflexe POSIX • Ergonomie Moderne • Observabilité Structurée (`--json`) • Sûreté Noyau `no_std`**

[![Architecture](https://img.shields.io/badge/Architecture-100%25_Rust_no__std-DEA584.svg?style=for-the-badge&logo=rust)](../README.md)
[![Commands](https://img.shields.io/badge/Commandes_Shell-203_Builtins_Natives-00bcd4.svg?style=for-the-badge)](reference/command-reference.md)
[![Safety](https://img.shields.io/badge/Zero_Panic_%26_Safety-100%25_V%C3%A9rifi%C3%A9_en_CI-4caf50.svg?style=for-the-badge)](../scripts/check_zero_panic.py)
[![Zero Trust](https://img.shields.io/badge/R%C3%A9seau_LAN-Zero--Trust_Peer_Auth-7c4dff.svg?style=for-the-badge)](LAN_ZERO_TRUST_PEER_AUTH.md)

</div>

---

> [!IMPORTANT]
> **Pourquoi OrbitOne existe-t-il ?**  
> Les systèmes d'exploitation généralistes (**Linux**, **macOS / Darwin**, **Windows 11 NT**, **HarmonyOS**) portent soit **35 à 50 ans d'héritage C/C++** (outils utilisateur fragmentés, fichiers de configuration dispersés et contradictoires, sorties textuelles impossibles à parser proprement sans `awk`/`sed`, vulnérabilités mémoire structurelles), soit une approche **orientée cloud/bus propriétaire** dépourvue d'outillage serveur/système unifié en local.  
> **OrbitOne OS** conserve **100 % des réflexes musculaires d'un ingénieur Linux senior** tout en éliminant la dette historique par une architecture **Rust `#![no_std]` unifiée, déterministe et auto-documentée**.

---

## Sommaire Exécutif

1. [Les 4 Piliers de la Philosophie OrbitOne](#1-les-4-piliers-de-la-philosophie-orbitone)
2. [Matrice Comparative Globale : OrbitOne vs Linux vs macOS vs Windows 11 vs HarmonyOS](#2-matrice-comparative-globale--orbitone-vs-linux-vs-macos-vs-windows-11-vs-harmonyos)
3. [Les 8 Supériorités Architecturales d'OrbitOne](#3-les-8-supériorités-architecturales-dorbitone)
   - [3.1 Observabilité Structurée Universelle (`--json` natif sur tout l'OS)](#31-observabilité-structurée-universelle---json-natif-sur-tout-los)
   - [3.2 Source de Vérité Réseau Unique (`/etc/services.conf`) & Isolation de Panne par Service](#32-source-de-vérité-réseau-unique-etcservicesconf--isolation-de-panne-par-service)
   - [3.3 Sécurité LAN Zero-Trust Native (`peers`, `who`, `lastb` & `jambar`)](#33-sécurité-lan-zero-trust-native-peers-who-lastb--jambar)
   - [3.4 Sûreté Mémoire Formelle & Invariant « Zéro Panique » vérifié par compilateur](#34-sûreté-mémoire-formelle--invariant--zéro-panique--vérifié-par-compilateur)
   - [3.5 Manuel Bilingue Embarqué & Auto-Tests en Direct (`man -f`, `<cmd> test`)](#35-manuel-bilingue-embarqué--auto-tests-en-direct-man--f-cmd-test)
   - [3.6 Cohérence de l'Arsenal CLI (202 Commandes POSIX + Modernes Intégrées)](#36-cohérence-de-larsenal-cli-202-commandes-posix--modernes-intégrées)
   - [3.7 Interface Graphique « Orbit Workspace 3.5 — Obsidian Glass » & Retour VGA Sans Artefact](#37-interface-graphique--orbit-workspace-35--obsidian-glass--retour-vga-sans-artefact)
   - [3.8 Auto-Complétion Intelligente « OrbitSense » (`Tab`) & Boot Splash « Obsidian Harmony »](#38-auto-complétion-intelligente--orbitsense--tab--boot-splash--obsidian-harmony-)
4. [Comparatif Côte-à-Côte par Scénario d'Administration](#4-comparatif-côte-à-côte-par-scénario-dadministration)
5. [Cartographie des 202 Commandes OrbitOne face à GNU/Linux & macOS](#5-cartographie-des-202-commandes-orbitone-face-à-gnulinux--macos)

---

## 1. Les 4 Piliers de la Philosophie OrbitOne

Chaque commande, chaque appel système et chaque démon d'OrbitOne obéit à quatre lois d'ingénierie strictes :

```mermaid
flowchart LR
    P1["1. Compatibilité Réflexe POSIX\n(ls -lahtr, ps aux, ss -tulnp,\nsysctl -a, df -h, uname -a)"] --> Core(("Noyau & Shell\nOrbitOne OS\n(202 Commandes)"))
    P2["2. Ergonomie Moderne\n(Barres visuelles, tri direct,\ncat -n/-E, mkdir -p, man -f)"] --> Core
    P3["3. Observabilité Structurée\n(Drapeau --json universel,\nBilingue FR/EN -f / -e)"] --> Core
    P4["4. Sûreté Noyau no_std\n(0 panic!, 100% // SAFETY:,\n0 warning Clippy, 779 tests)"] --> Core
```

| Pilier | Ce que fait Linux / macOS | Ce que fait **OrbitOne OS** |
| :--- | :--- | :--- |
| **1. Compatibilité Réflexe POSIX** | Sous macOS (BSD), `ps aux`, `ss`, `free`, `lsblk`, `ip addr` échouent ou ont des drapeaux incompatibles avec GNU/Linux. | Les réflexes d'un administrateur Linux (`uname -a`, `ps aux`, `free -h`, `df -h`, `ss -tulnp`, `lscpu`, `lspci`, `lsblk`, `sysctl -a`) fonctionnent **immédiatement et sans friction**. |
| **2. Ergonomie Moderne** | Commandes figées dans les conventions téléscripteur des années 1970 (octets bruts, erreurs cryptiques). | Sorties alignées, unités humaines intelligentes (`Ki`, `Mi`), indicateurs de santé explicites (`ok`/`warn`/`failed`) et diagnostics précis à la ligne près. |
| **3. Observabilité Structurée** | Chaque outil (`ps`, `df`, `free`, `uname`, `id`, `netstat`) a un format texte ad-hoc incompatible, obligeant à bricoler des expressions régulières fragiles. | **Toutes les commandes d'état acceptent `--json`** nativement et produisent un schéma JSON strict, déterministe et directement exploitable par script ou API REST. |
| **4. Sûreté Noyau `no_std`** | Noyaux monolithiques en C exposés aux erreurs de pointeurs et utilitaires userland pouvant crasher (`SIGSEGV`). | **100 % Rust `#![no_std]`**, 0 `unwrap()`/`expect()`/`panic!()` hors tests ([`check_zero_panic.py`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_zero_panic.py)), 100 % des blocs `unsafe` justifiés ([`check_unsafe_docs.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_unsafe_docs.sh)). |

---

## 2. Matrice Comparative Globale : OrbitOne vs Linux vs macOS vs Windows 11 vs HarmonyOS

| Dimension Technique | **OrbitOne OS** | **GNU / Linux (Ubuntu / RHEL)** | **macOS (Darwin / XNU)** | **Windows 11 (NT)** | **HarmonyOS (OpenHarmony / NEXT)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Langage & Sûreté Mémoire du Noyau** | Oui **100 % Rust `#![no_std]`** (Sûreté compilée, 0 C legacy) | Partiel ~99 % C89/C11 (Rust expérimental limité à quelques pilotes) | Non C / C++ / Objective-C++ (XNU Mach + BSD) | Non C / C++ majoritaire (quelques composants Rust récents) | Partiel Micro-noyau C/C++ (LiteOS / HongMeng) + ArkTS userland |
| **Garantie « Zéro Panique » Statique** | Oui **Bloquante en CI** (`check_zero_panic.py` refuse tout `unwrap`/`panic`) | Non `BUG_ON()` / `panic()` présents dans des milliers de chemins noyau | Non Kernel panics XNU | Non BSOD (`KeBugCheckEx`) | Non Kernel panics / reboot watchdog |
| **Sortie Structurée `--json` Universelle** | Oui **Native sur toutes les commandes système/réseau/stockage** | Partiel Partielle (`ip -j`, `lsblk -J`, mais absente de `free`, `uname`, `ps`, `df`, `id`) | Non Quasi inexistante sur les outils BSD de base | Partiel PowerShell objet (lourd, verbeux et non-POSIX) | Non Outils `hdc`/shell orientés debug mobile sans `--json` serveur |
| **Configuration des Services Réseau** | Oui **1 fichier unique déclaratif** (`/etc/services.conf` + `config check/apply`) | Non Éclatée (`resolv.conf`, `systemd-resolved`, `dhcpd.conf`, `smb.conf`, `exports`, `sshd_config`) | Non Opaque (`scutil`, `launchd` plists XML/binaires, `NetFS`) | Non Dispersée (Registre Windows, MMC, GPO, Netsh) | Non Orientée paramètres UI / SoftBus sans pile serveur unifiée |
| **Zones DNS Directe (`A`) & Inversée (`PTR`)** | Oui **Unifiée & Smart (`auto_ptr = true`)** : 1 ligne `record = nom ip` génère le `PTR` `in-addr.arpa` automatiquement ; `named ptr` accepte une IP directe | Non BIND9 exige 2 fichiers séparés (`db.zone` + `db.x.x.x` avec octets inversés à la main) et incrément manuel de `Serial` | Partiel mDNS `.local` uniquement ; pas de zone autoritaire `A`+`PTR` déclarative intégrée | Partiel Zones directe/inversée séparées dans MMC ; la case « Update PTR » dérive fréquemment | Non Résolution SoftBus/mDNS locale uniquement ; pas de serveur autoritaire `A`/`PTR` |
| **Persistance Disque Zero-Trust Multi-Profils** | Oui **A/B atomique scellée HMAC-SHA256** (`StoragePolicy::for_profile`) : anti-usure Flash sur SBC/Mobile/TV/Auto, écriture synchrone auth, refus sur disque étranger | Partiel `ext4`/`overlayfs` sans scellement HMAC natif des configs ; écriture `/etc` exposée si root | Partiel APFS chiffré + SSV (Sealed System Volume), mais complexe hors écosystème Apple | Partiel NTFS + BitLocker + Registre monolithique sujet à la corruption | Partiel EROFS read-only système + userdata Flash, sans politique serveur unifiée |
| **Mises à Jour (`update`) & Montées Majeures (`upgrade`)** | Oui **2 commandes distinctes non-destructives** : `install update` (correctifs ESP/`os-release` sans toucher à `/etc/services.conf`) + `install upgrade` (A/B atomique + merge additif `/etc/services.conf` sans jamais écraser l'existant) | Non `apt upgrade`/`dist-upgrade` mute in-place, prompts `.dpkg-new` bloquants ou écrasement `/etc` (OSTree reste lourd pour de petits correctifs) | Partiel Snapshots SSV monolithiques : même un petit correctif impose un lourd redémarrage | Non `WinSxS` bloat, boucles de reboot, corruption du Registre et des services | Partiel Bon A/B OTA embarqué, mais sans merge déclaratif de configuration serveur `/etc` |
| **Résilience en Cas d'Erreur de Config** | Oui **Isolation de Panne par Service** (Si 1 service est mal configuré, les 6 autres démarrent/s'appliquent normalement ; seul le service fautif est isolé) | Non Cascade d'échecs `systemd` (`Dependency failed`) ou crash brutal du démon au démarrage | Non Échec silencieux dans `launchd` sans diagnostic unifié | Non Échec de démarrage de service Windows ou blocage GPO | Non Redémarrage de service système SAMGR sans rollback granulaire CLI |
| **Contrôle d'Accès LAN Multi-OS** | Oui **Zero-Trust natif au niveau noyau** (`peers allow/deny`, file d'attente visible dans `who`/`last`) | Non Implicite par défaut dès qu'un démon écoute (nécessite `nftables` + `fail2ban` externes) | Partiel Pare-feu applicatif opaque sans file d'attente CLI unifiée | Partiel Pare-feu Windows Defender complexe par profil | Partiel Confiance liée à un compte cloud / appareil appairé |
| **Élévation de Privilèges & Audit** | Oui **`jambar` + RBAC par capacités + verrouillage `faillock` natif** | Partiel `sudo` (historique de CVE critiques en C comme Baron Samedit) | Partiel `sudo` BSD + TCC complexe | Partiel UAC graphique | Non Permissions applicatives mobiles (pas de `sudo`/RBAC serveur) |
| **Auto-Tests Noyau & Services en Direct** | Oui **Intégrés à chaque sous-système** (`selftest`, `config test`, `named test`, `paging selftest`) | Non Nécessite d'installer `kselftest` ou des suites externes lourdes | Non Aucun auto-test noyau accessible à l'administrateur | Non Aucun auto-test noyau intégré | Non Pas de suite `selftest` CLI en production |
| **Documentation Embarquée Hors-Ligne** | Oui **Bilingue FR/EN native + JSON** (`man <cmd> -f`, `explain all --json`) | Partiel Pages `man` roff uniquement en anglais par défaut, absentes des conteneurs minimaux | Partiel Pages `man` BSD souvent obsolètes | Non `Get-Help` nécessite un téléchargement réseau initial | Non Documentation développeur externe uniquement |
| **Auto-Complétion Shell (`Tab`)** | Oui **OrbitSense natif** (Résumés FR en direct, correction floue Levenshtein $\le 2$, pipes `\|`, sous-commandes, clés `sysctl`, `$VAR` avec valeur, terminal GUI) | Partiel `bash` muet sans description ; nécessite `zsh` + plugins tiers lourds | Partiel `zsh` sans descriptions natives ni correction floue sur `Tab` | Partiel PowerShell `TabExpansion2` sans correction orthographique floue | Non Shell minimaliste sans auto-complétion intelligente |
| **Expérience de Démarrage (Boot)** | Oui **Obsidian Harmony Splash** (Logo 3D, jauge 6 étapes, badges `[Oui]`, journaux conservés dans `dmesg` + port série) | Non Avalanches de traces `printk` désordonnées ou Plymouth lourd | Partiel Pomme muette sans aucun indicateur de sous-système | Partiel Roue muette sans diagnostic de progression | Partiel Animation propriétaire sans télémétrie CLI noyau |
| **Éditeur Moderne & IntelliSense** | Oui **`leger` intégré au noyau** (Vim complet, casse FR/UTF-8, 12 couleurs, 9 polices, IntelliSense `LegerSense`, palette `Ctrl+P`, bilingue `-f`/`-e`) | Partiel `vi`/`nano` basiques ; Vim/Neovim + LSP exigent des plugins externes lourds | Partiel `vi`/`nano` minimalistes sans IntelliSense natif | Non Bloc-notes / aucun éditeur terminal Vim natif | Non Aucun éditeur terminal intégré |
| **Protection CWD lors d'une Suppression** | Oui **Alerte + Confirmation `[o/N]` + Redirection automatique vers le parent sain** | Non Laisse le terminal dans un dossier orphelin corrompu | Non Laisse le terminal dans un dossier orphelin corrompu | Non Bloque l'opération avec une erreur de verrouillage | Non Comportement POSIX standard sans protection |
| **Empreinte Disque & Temps de Boot** | Oui **Image ISO ~3 à 5 Mo, boot < 1 seconde** avec 203 outils, GUI, éditeur `leger`, compilateur C et assembleur | Non 800 Mo à 4 Go, boot 5 à 25 secondes | Non > 15 Go, boot 15 à 30 secondes | Non > 25 Go, boot 15 à 40 secondes | Partiel ~2 à 8 Go selon cible embarquée/mobile |

---

## 3. Les 8 Supériorités Architecturales d'OrbitOne

### 3.1 Observabilité Structurée Universelle (`--json` natif sur tout l'OS)

Sur Linux ou macOS, récupérer par script la mémoire disponible, la version du noyau, les sockets en écoute et les disques montés oblige à chaîner `grep`, `awk`, `sed` et `tr` — avec le risque qu'une mise à jour de `procps` ou une locale différente casse le script en production.

Sur **OrbitOne**, le drapeau `--json` est un **contrat de première classe du noyau** :

```bash
# Identité système, CPU, mémoire, processus, sockets et paramètres noyau en JSON pur :
uname --json
free --json
ps --json
ss --json
lscpu --json
lspci --json
lsblk --json
sysctl --json
dmesg --json
df --json
id --json
who --json
config status --json
leger --json /etc/services.conf -f
```

Exemple concret de sortie `free --json` dans OrbitOne ([`src/commands/coreutils.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/coreutils.rs)) :
```json
{
  "mem": {
    "total": 67108864,
    "used": 1310720,
    "free": 65732608,
    "shared": 16384,
    "buff_cache": 65536,
    "available": 65765376,
    "heap_size": 4194304,
    "heap_allocated": 1048576
  },
  "swap": {
    "total": 1048576,
    "used": 0,
    "free": 1048576
  }
}
```

---

### 3.2 Source de Vérité Réseau Unique (`/etc/services.conf`) & Isolation de Panne par Service

Configurer un serveur d'infrastructure (DNS + DHCP + Samba SMB2 + NFSv3 + HTTP/HTTPS + SSH + NTP) sur Linux exige de maîtriser **7 syntaxes incompatibles** (`named.conf` en style C, `dhcpd.conf` ISC, `smb.conf` INI Samba, `/etc/exports` colonne, `sshd_config` espace, `chrony.conf`, `nginx.conf`). Pire encore : dans les systèmes à configuration centralisée classiques (ou avec des chaînes de dépendances `systemd`), **une seule erreur de syntaxe peut bloquer le démarrage de toute la pile réseau**.

Sur **OrbitOne**, l'intégralité des 7 services réseau est gouvernée par **un seul fichier déclaratif typé** (`/etc/services.conf`, [`src/services_conf.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/services_conf.rs)) doté d'une **Isolation de Panne par Service (*Per-Service Fault Isolation*)** :

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrateur (root / jambar) ou Boot PID 1
    participant CLI as Commande `config` / `init`
    participant Parser as Moteur d'Isolation (src/services_conf.rs)
    participant Healthy as 6 Services Sains (DNS, Samba, HTTP, SSH, NTP, NFS)
    participant Faulty as Service Fautif (ex: DHCP pool_start > pool_end)

    Admin->>CLI: config apply (ou démarrage système)
    CLI->>Parser: Analyse tolérante & validation indépendante des 7 domaines
    Parser->>Healthy: Applique immédiatement les nouvelles configurations valides (6/7)
    Parser->>Faulty: Isole l'erreur & maintient la dernière configuration saine connue (1/7)
    CLI-->>Admin: Rapport explicite : 6/7 appliqués, 1/7 isolé + numéro de ligne exact
```

- **Isolation de Panne par Service (*Zero Collateral Damage*)** : Si un service contient une erreur dans `/etc/services.conf` (par exemple une plage d'adresses inversée dans `[dhcp]`), **cela n'affecte jamais le démarrage ni la mise à jour des 6 autres services bien configurés** (`[dns]`, `[samba]`, `[httpd]`, `[sshd]`, `[ntpd]`, `[nfsd]`). Les services sains démarrent immédiatement avec leurs nouveaux réglages, tandis que seul le service mal configuré est isolé sur son état de secours sain et signalé dans `config status`.
- **Validation préventive (`config check`)** : Vérifie la cohérence mathématique des masques CIDR, des plages DHCP, des ports et des chemins d'exports avant toute modification, et affiche le bilan de santé granulaire (`6/7 services valides, 1/7 en erreur`).
- **Zones DNS Directe & Inversée Unifiées (`auto_ptr = true`)** : Au lieu de maintenir deux fichiers de zone séparés comme sous BIND9/Linux (`db.zone` + `db.in-addr.arpa` avec octets inversés à la main) ou de subir la dérive `A`/`PTR` de Windows DNS, une seule directive `record = nas 192.168.1.20` dans `[dns]` qualifie automatiquement le nom (`nas.orbitone.local`) **et** génère son enregistrement inversé `PTR` (`20.1.168.192.in-addr.arpa`). Les surcharges manuelles (`ptr = 192.168.1.20 custom.orbitone.local` ou `named ptr`) acceptent une IPv4 directe sans inversion manuelle et restent protégées contre tout écrasement automatique.
- **Auto-test de bout en bout (`config test` / `named test`)** : Simule en mémoire une requête DNS RFC 1035 directe (`A`) **et** inversée (`PTR`), un cycle complet DHCP DORA (`Discover -> Offer -> Request -> Ack`), une négociation SMB2 et un montage NFSv3 pour prouver que la pile fonctionne réellement.
- **Mises à jour non-destructives (`install update` & `install upgrade`)** : `install update` applique les correctifs sur le slot actif sans toucher à `/etc/services.conf`, `/home` ou `/var` ; `install upgrade` déploie les évolutions majeures noyau + services sur le **slot passif A/B** avec backup `.BAK`, bascule persistante (`ORBITONE.CFG` + `LIMINE.CFG` + double repli `uefi-boot`) et **merge additif non-destructif** de `/etc/services.conf` (préserve 100 % des valeurs existantes).

---

### 3.3 Sécurité LAN Zero-Trust Native (`peers`, `who`, `lastb` & `jambar`)

Sur Linux, macOS ou Windows, dès qu'un partage de fichiers (Samba/NFS) ou un service web est ouvert sur le réseau local, n'importe quelle machine du LAN peut tenter d'interagir avec le démon.

OrbitOne introduit une barrière **Zero-Trust LAN native au cœur du noyau** ([`src/peer_auth.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/peer_auth.rs)) :
1. **Mise en quarantaine automatique** : Toute nouvelle machine externe (Windows, Linux, macOS) qui tente de se connecter en SMB2, NFSv3 ou WebDAV est interceptée avant même d'atteindre le système de fichiers.
2. **Empreinte d'OS et visibilité immédiate** : La demande apparaît instantanément dans `who`, `w`, `last`, `lastb` et `peers` avec l'adresse IPv4, le système d'exploitation distant détecté, le protocole et le niveau d'accès demandé (`ro`/`rw`).
3. **Approbation explicite par `UID 0`** : L'administrateur décide en une commande :
   ```bash
   peers                        # Liste les demandes de connexion en attente et les règles actives
   peers allow 192.168.1.50 rw  # Autorise l'hôte en lecture/écriture (persisté dans /etc/orbit_peers.conf)
   peers deny 192.168.1.99      # Bloque définitivement l'hôte
   ```

---

### 3.4 Sûreté Mémoire Formelle & Invariant « Zéro Panique » vérifié par compilateur

Là où Linux et macOS reposent sur la discipline humaine en C, OrbitOne impose **trois barrières automatisées** à chaque compilation :

1. **Barrière Zéro Panique ([`scripts/check_zero_panic.py`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_zero_panic.py))** : Scanne l'intégralité de `src/` et rejette tout appel à `.unwrap()`, `.expect()`, `panic!()`, `todo!()`, `unimplemented!()` ou `unreachable!()` dans le code noyau.
2. **Barrière de Documentation `unsafe` ([`scripts/check_unsafe_docs.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_unsafe_docs.sh))** : Active `#![deny(clippy::undocumented_unsafe_blocks)]` sur tout le noyau. Aucun bloc `unsafe` ne peut compiler sans un commentaire `// SAFETY:` démontrant son invariant matériel.
3. **Cliquet de Tests Unitaires Hôte ([`scripts/test_host_coverage.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/test_host_coverage.sh))** : Exécute **779 tests unitaires** directement sur l'hôte en moins de 3 secondes (ordonnanceur, VFS, Ext2, FAT32, DNS, DHCP, SMB2, TLS 1.3, ChaCha20-Poly1305, Ed25519, assembleur x86-64, compilateur C, WASM, GUI) avec un plancher cliquet qui interdit toute régression.

---

### 3.5 Manuel Bilingue Embarqué & Auto-Tests en Direct (`man -f`, `<cmd> test`)

Sur un serveur Linux minimal, une image conteneur ou un environnement de secours (*initramfs*), `man` n'est souvent même pas installé, et lorsqu'il l'est, il est exclusivement en anglais et dépourvu d'exemples JSON.

Sur **OrbitOne**, les **204 commandes** embarquent leur documentation complète directement dans le binaire du noyau ([`src/commands/man.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/man.rs) et [`src/commands/help.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/help.rs)) via **OrbitOne Live Manual** :
- `man <commande>` ou `explain <commande>` : Affiche une carte ANSI 256 adaptative (teintée selon le thème `prompt` actif), avec résumé, syntaxe, sous-commandes synchronisées avec `Tab`, options, notes et exemples.
- **Contexte noyau & RBAC en direct** : `man` injecte l'état temps réel du système (IP/`eth0`/`wlan0`, `/proc/meminfo`, statut `/etc/services.conf`, profil Glass vs Server LTS) et vérifie si l'utilisateur possède la capacité RBAC requise (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, etc.).
- `man -k <mot-cle>` & tolérance aux fautes : Recherche sémantique dans les descriptions FR/EN/sous-commandes et suggestions floues (`fuzzy_edit_distance`) en cas de faute de frappe.
- `man <commande> --try` : Exécute un aperçu en lecture seule en direct sous la fiche (pour `free`, `uname`, `net`, `ps`, `lsblk`, `config`, etc.).
- `man <commande> -f` / `help all -f` : Bascule instantanément l'intégralité du manuel en **Français** (ou `-e` en **Anglais**).
- `man <commande> --json` / `explain all --json` : Exporte le catalogue documentaire et le contexte live au format JSON.

---

### 3.6 Cohérence de l'Arsenal CLI (202 Commandes POSIX + Modernes Intégrées)

OrbitOne réunit dans un seul noyau cohérent les outils qui, sous Linux, nécessitent d'installer des dizaines de paquets distincts (`coreutils`, `util-linux`, `procps-ng`, `iproute2`, `pciutils`, `dnsutils`, `net-tools`, `psmisc`, `diffutils`, `findutils`, `openssl`, `gcc`, `binutils`) :

- **Diagnostic Matériel & Noyau** : `lscpu`, `lspci [-v|-n]`, `lsblk [-f]`, `dmesg [-T|-l]`, `sysctl [-a|-w]`, `free [-h|-m|-t]`, `uname [-a|-s|-r|-m]`, `uptime`, `top`, `ps [aux|-ef]`.
- **Fichiers & Recherche Avancée** : `ls [-laShFtr]`, `cat [-n|-b|-E]`, `mkdir [-p]`, `touch`, `grep [-invcr]`, `find [-name|-type|-maxdepth|-size]`, `df [-h|-i]`, `du [-sh]`, `stat`, `tree`, `file`, `ln -s`.
- **Pipeline Texte & Cryptographie** : `sort [-r|-n|-u]`, `uniq [-c|-d|-u]`, `cut -d -f`, `diff [-u|-q]`, `wc`, `head`, `tail`, `sha256sum`, `sha512sum`, `crc32`, `base64 [-d]`, `hexdump`, `xxd`.
- **Réseau & Sécurité** : `ip`, `ss [-tulnp]`, `netstat`, `ping`, `arping`, `arp`, `route`, `dig`, `host`, `nslookup`, `tcpdump`, `iptables`, `peers`, `who`, `last`, `lastb`, `id`, `groups`, `jambar`.
- **Développement Natif Embarqué** : Compilateur C auto-hébergé (`cc`), Assembleur x86-64 (`as64`), Machine virtuelle WebAssembly (`wasm`), Éditeur plein écran (`edit`), Inspecteur ELF (`ldd`).

---

### 3.7 Interface Graphique « Orbit Workspace 3.5 — Obsidian Glass » & Retour VGA Sans Artefact

Contrairement aux serveurs Linux headless où lancer une interface graphique nécessite d'installer Xorg/Wayland et plusieurs centaines de mégaoctets de dépendances, OrbitOne intègre nativement **Orbit Workspace 3.5 — Obsidian Glass Edition** (`gui start`) :
- **Design Obsidian Glass** : Barre supérieure translucide avec pilule de statut en direct, dock flottant arrondi, boutons de fenêtre hybrides macOS/Windows 11, curseur vectoriel anti-aliasé 17×12 et terminal graphique interactif intégré.
- **Sauvegarde/Restauration Matérielle Intégrale de la VRAM VGA** : Lors de la sortie de l'interface graphique (`Esc` ou `gui stop`), OrbitOne sauvegarde et restaure non seulement les 2 000 cellules de texte, mais aussi les **16 Kio de glyphes de police VGA en Plane 2** ([`src/arch/x86_64/local_console.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/local_console.rs)), garantissant un retour au terminal texte 80×25 instantané et sans aucune corruption de couleurs sous QEMU/BGA.

---

### 3.8 Auto-Complétion Intelligente « OrbitSense » (`Tab`) & Boot Splash « Obsidian Harmony »

Sur les shells traditionnels (`bash`, `ash`, `dash`, `ksh`), la touche `Tab` se contente d'émettre un bip ou d'afficher une liste brute de noms sans aucun contexte, échoue dès la moindre faute de frappe, et ignore les sous-commandes tant qu'un paquet externe (`bash-completion`) n'est pas installé.

OrbitOne intègre nativement **OrbitSense** ([`src/line_editor.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/line_editor.rs), [`src/console.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/console.rs), [`src/gui/workspace.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/gui/workspace.rs)) :
- **Résumés francophones en direct** : Lorsqu'un préfixe correspond à $\le 6$ commandes (ex: `sys` + `Tab`), OrbitSense affiche chaque commande accompagnée de sa description en français (`▸ sysctl — Paramètres du noyau à chaud (/proc/sys)`).
- **Correction orthographique floue (*Fuzzy Tab*)** : Si aucun préfixe exact ne correspond (ex: `sytsctl` ou `ifocnfig` + `Tab`), OrbitSense calcule la distance d'édition de Levenshtein bornée ($\le 2$) et corrige automatiquement la commande.
- **Conscience des pipelines `|`, de `jambar` et des sous-commandes** : Complète les commandes après un tube (`ps aux | gr` $\rightarrow$ `ps aux | grep `), après `jambar`/`watch`, ainsi que les sous-commandes, options (`--json`, `-tulnp`) et clés noyau `sysctl` (`kernel.hostname`, `net.ipv4.ip_forward`, `vm.swap_enabled`) de plus de 35 commandes système.
- **Aperçu des variables `$VAR` et filtrage VFS intelligent** : Taper `$H` + `Tab` affiche `$HOME (env=/home/root)` et `$HOSTNAME (env=orbitone)` ; `cd ` + `Tab` filtre exclusivement les répertoires.
- **Démarrage Visuel « Obsidian Harmony »** : Dès la mise sous tension, l'écran VGA affiche une séquence d'amorçage structurée en 6 jalons avec jauge de progression et badges `[]`, tout en conservant 100 % des journaux techniques dans `dmesg` et sur le port série.

---

## 4. Comparatif Côte-à-Côte par Scénario d'Administration

### Scénario A : Configurer et vérifier un serveur DNS + DHCP + Samba (+ tolérance aux fautes)
| Étape | Sous **GNU / Linux** | Sous **OrbitOne OS** |
| :--- | :--- | :--- |
| **1. Éditer la config** | Éditer `/etc/bind/named.conf`, `/etc/dhcp/dhcpd.conf` et `/etc/samba/smb.conf` (3 formats différents) | `edit /etc/services.conf` (1 seul fichier INI déclaratif pour les 7 services) |
| **2. Valider la syntaxe** | `named-checkconf && dhcpd -t && testparm` (3 outils séparés) | `config check` (valide tout avec numéro de ligne exact et score `X/7 services valides`) |
| **3. Appliquer sans coupure** | `systemctl reload named isc-dhcp-server smbd` | `config apply` (bascule atomique en mémoire) |
| **4. En cas d'erreur sur 1 service** | Le démon crash ou bloque les unités `systemd` dépendantes | **Isolation de Panne par Service** : les 6 services bien configurés démarrent normalement, seul le service fautif est isolé sur sa config saine précédente |
| **5. Tester le fonctionnement** | Lancer un client externe ou `dig` + `dhcping` + `smbclient` | `config test` (auto-test complet DNS + DHCP DORA + SMB2 intégré) |

### Scénario B : Auditer les connexions et demandes d'accès sur le réseau local
| Besoin | Sous **GNU / Linux** | Sous **OrbitOne OS** |
| :--- | :--- | :--- |
| **Qui est connecté + demandes LAN ?** | `who` (ne montre que les PTY locaux, ignore Samba/NFS) | `who` ou `w` (affiche la session locale **et** les demandes LAN Zero-Trust en attente) |
| **Historique des échecs d'accès** | `lastb` + `grep` dans `/var/log/auth.log` + logs Samba | `lastb` (agrège `/var/log/auth.log` et les rejets Zero-Trust LAN) |
| **Approuver un poste externe** | Modifier `nftables`/`iptables` + `smb.conf` + `/etc/exports` | `peers allow 192.168.1.50 rw` |

### Scénario C : Inspecter l'état complet de la machine en JSON
| Besoin | Sous **GNU / Linux** | Sous **OrbitOne OS** |
| :--- | :--- | :--- |
| **Mémoire RAM & Swap en JSON** | Non `free` n'a pas d'option `--json` (nécessite `awk` sur `/proc/meminfo`) | Oui `free --json` |
| **Processus & Démons en JSON** | Non `ps` n'a pas d'option `--json` | Oui `ps --json` |
| **Sockets & Ports en écoute en JSON** | Non `ss` n'a pas d'option `--json` | Oui `ss --json` |
| **Bus PCI & Pilotes en JSON** | Non `lspci` n'a pas d'option `--json` | Oui `lspci --json` |
| **Paramètres `/proc/sys` en JSON** | Non `sysctl` n'a pas d'option `--json` | Oui `sysctl --json` |

---

## 5. Cartographie des 202 Commandes OrbitOne face à GNU/Linux & macOS

| Catégorie | Commandes Standards & Mises à Niveau dans OrbitOne | Bonus Exclusifs OrbitOne |
| :--- | :--- | :--- |
| **Identité, Temps & Sessions** | `uname [-a\|-s\|-r\|-m]`, `hostname`, `date [-I\|-R\|+FMT]`, `uptime`, `id [-u\|-g\|-G\|-n]`, `groups`, `who`, `w`, `last`, `lastb`, `login`, `logout`, `su`, `passwd`, `hwclock` | `--json` sur `uname`, `date`, `id`, `who`, `last` ; élévation `jambar` ; gestion `users` et `roles` RBAC |
| **Processus, Noyau & Matériel** | `ps [aux\|-ef]`, `top`, `kill`, `killall`, `pkill`, `jobs`, `fg`, `bg`, `free [-b\|-k\|-m\|-h\|-t]`, `dmesg [-T\|-l\|-c]`, `lscpu`, `lspci [-v\|-n]`, `lsblk [-f]`, `sysctl [-a\|-w]` | `tasks`, `task [spawn\|burn\|quantum]`, `smp`, `cpu`, `memory [selftest\|fragtest]`, `paging [selftest]`, `faults [selftest]`, `diagnose`, `health`, `status`, `sysfuzz` |
| **Fichiers & Stockage** | `ls [-laShFtr]`, `cat [-n\|-b\|-E]`, `mkdir [-p]`, `touch`, `cp`, `mv`, `rm [-rf]`, `rmdir`, `ln [-s]`, `stat`, `file`, `tree`, `find [-name\|-type\|-maxdepth\|-size]`, `df [-h\|-i]`, `du [-sh]`, `mount`, `umount`, `chmod`, `chown`, `umask`, `truncate`, `fsck`, `fdisk`, `quota`, `setquota`, `repquota` | `wai` (arbre visuel jusqu'au `cwd`), `write`, `append`, `cryptfs` (ChaCha20-Poly1305), `snapshot`, `sync`, `quarantine` (`/vfs/quarantine/oweb/` `0400`) |

---

## 6. Navigateur Web & Démarrage Graphique : Oweb Glass & OrbitDM vs Chrome, Safari, Edge et ArkWeb

| Critère | Chrome / Edge (Windows/Linux) & Safari (macOS) | HarmonyOS (ArkWeb) | **OrbitOne OS (OrbitDM + Oweb Glass)** |
| :--- | :--- | :--- | :--- |
| **Empreinte mémoire** | 250–600 Mo / onglet (moteur C++ + JIT JS) | 150–400 Mo (Chromium/Blink) | **2–8 Mo / onglet** (`PageArena` plat `#![no_std]` en Rust) |
| **Démarrage** | 200–800 ms (multi-processus IPC lourds) | ~300 ms | **< 1 ms** (intégré au compositeur OrbitGlass 3.5) |
| **Surface d'attaque** | Millions de lignes C++ + JIT JS + WebGL | Moteur Web C++ | **Zero-Trust natif** : 100 % Rust, zéro-JS, zéro-cookie, zéro-ANSI |
| **Anti-SSRF & DNS Pinning** | Absent ou permissif sur LAN | Absent par défaut | **IPv4 + IPv6 + `::ffff:0:0/96` bloqués**, IP épinglée anti-rebinding |
| **Portabilité multi-OS** | Chrome/Edge sur Win/Mac/Linux ; Safari limité à Apple | Limité à HarmonyOS | **Un seul cœur `oweb-core`** sur OrbitOne, Windows, macOS, Linux et HarmonyOS |-Poly1305), `ext2`, `vfat`, `nvme`, `ahci`, `overlayfs` |
| **Texte, Recherche & Crypto** | `grep [-invcr]`, `sort [-r\|-n\|-u]`, `uniq [-c\|-d\|-u]`, `cut -d -f`, `diff [-u\|-q]`, `wc [-l\|-w\|-c]`, `head`, `tail`, `sha256sum`, `sha512sum`, `crc32`, `base64 [-d]`, `hexdump`, `xxd` | Fonctionnent directement en Ring 0/Ring 3 sans dépendance externe, compatibles avec les pipelines `\|` et redirections `>` / `>>` |
| **Réseau & Services** | `ip [addr\|link\|route\|neigh]`, `ifconfig`, `ss [-tulnp]`, `netstat`, `route`, `arp`, `ping`, `arping`, `dig`, `host`, `nslookup`, `dhcp`, `wifi`, `tcpdump`, `iptables` | `config` (`/etc/services.conf`), `peers` (Zero-Trust LAN), `share`, `httpd`, `web`, `sshd`, `named`, `dhcpd`, `ntpd`, `nfsd` |
| **Aide, Shell & Toolchain** | `man [-f\|-e]`, `which`, `type`, `history`, `export`, `env`, `unset`, `source`, `watch`, `clear`, `echo`, `ldd`, `cc` | `help [all\|shell\|system\|vs] [-f\|-e]`, `explain <cmd> [--json]`, `as64`, `wasm`, `pkg`, `gui`, `wm`, `container` |

---

> [!TIP]
> **Essayer le comparatif directement dans le shell d'OrbitOne :**  
> Tapez `help vs -f` (ou `help vs` en anglais) à tout moment dans la console OrbitOne pour afficher la synthèse comparative interactive directement dans votre terminal.

---

## 6. OrbitGlass 3.5 face à Windows 11, macOS, Linux (Wayland) & HarmonyOS

| Capacité Graphique & Sécurité | Windows 11 / macOS / Linux | **OrbitOne OS (OrbitGlass 3.5)** |
| :--- | :--- | :--- |
| **Confiance visuelle des fenêtres** | Aucune distinction native (Windows/Linux) | Badges infalsifiables **`[SYS]`**, **`[SVC]`**, **`[SBX]`** + bordure ambre sur apps confinées |
| **Presse-papiers & SHM** | Ouvert par défaut (X11) ou portals complexes | **SHM isolé par `owner_pid`** + blocage automatique du collage **`[SBX] -> [SYS]`** |
| **Secure Attention Key (`SAK`) & Lock** | `Ctrl+Alt+Suppr` (Windows uniquement) | **Hub `SAK` noyau** + **Écran de verrouillage** isolé des applications |
| **Approbation LAN Zero-Trust** | Ligne de commande ou pare-feu complexe | **LAN Mesh Drawer** en 1 clic (`RO`/`RW`/`Révoquer`) dans la barre supérieure |
| **Disposition & Productivité** | Snap (Windows) / Spotlight (macOS) / BSP (Linux) | **Les 3 réunis** : *Snap Preview*, *Orbit Spotlight (`F7`)*, *Tiling BSP* & *Float* |
| **Empreinte totale (Noyau + Bureau)** | Plusieurs Go | **~6,2 Mo (`.img`) / ~29 Mo (`.iso`)** — boot UEFI GOP (1080p) + Legacy BIOS |
