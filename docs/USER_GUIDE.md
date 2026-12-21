> **Langue :** **Français** | [English](en/USER_GUIDE.md)

# OrbitOne OS — Guide Utilisateur, Prise en Main & Parcours Pédagogique

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**Du premier démarrage à l'administration système avancée en 15 minutes**  
*Splash de démarrage Obsidian Harmony • Complétion intelligente OrbitSense (`Tab`) • 202 Commandes • `--json` universel • Bureau Obsidian Glass*

[![Version](https://img.shields.io/badge/Version-v1.0.0_LTS_(Site_Tag)-00bcd4.svg?style=for-the-badge)](../CHANGELOG.md)
[![Commandes](https://img.shields.io/badge/Commandes-208_Builtins-ff9800.svg?style=for-the-badge)](reference/command-reference.md)
[![Tests](https://img.shields.io/badge/Tests_H%C3%B4te-787_Assertions-4caf50.svg?style=for-the-badge)](../scripts/test_host_coverage.sh)
[![Comparatif](https://img.shields.io/badge/Comparatif-vs_Linux_%2F_macOS_%2F_Windows-7c4dff.svg?style=for-the-badge)](ORBITONE_VS_LINUX_MAC.md)

</div>

---

> [!NOTE]
> **Ancrage Documentaire :**  
> Ce guide officiel est ancré au tag stable **`v1.0.0` (LTS)** du site documentaire, garantissant la validité et la reproductibilité des parcours opérationnels, même si la branche principale (`master`) affiche déjà la version **`v1.2.0`** (qui enrichit le système avec le boot Obsidian Harmony, la complétion avancée OrbitSense `Tab`, et le durcissement SMEP/SMAP).

> [!TIP]
> **À qui s'adresse ce guide ?**  
> Que vous soyez **étudiant en systèmes d'exploitation**, **administrateur Linux/macOS**, **ingénieur sécurité** ou **curieux**, ce guide a été conçu pour vous accompagner pas à pas, sans jargon inutile, avec des exemples directement copiables-collables dans le terminal d'OrbitOne.

---

## Sommaire du Parcours Pédagogique

1. [Comprendre le Démarrage d'OrbitOne (Obsidian Harmony Boot)](#1-comprendre-le-démarrage-dorbitone-obsidian-harmony-boot)
2. [Première Connexion, Clavier & Élévation `jambar`](#2-première-connexion-clavier--élévation-jambar)
3. [Maîtriser OrbitSense : L'Auto-Complétion `Tab` Intelligente](#3-maîtriser-orbitsense--lauto-complétion-tab-intelligente)
4. [Le Parcours en 5 Étapes : De Débutant à Administrateur Senior](#4-le-parcours-en-5-étapes--de-débutant-à-administrateur-senior)
   - [Étape 1 — Découvrir sa machine & obtenir de l'aide en français](#étape-1--découvrir-sa-machine--obtenir-de-laide-en-français)
   - [Étape 2 — Naviguer et manipuler les fichiers en toute sécurité](#étape-2--naviguer-et-manipuler-les-fichiers-en-toute-sécurité)
   - [Étape 3 — Inspecter les processus, la mémoire et le matériel](#étape-3--inspecter-les-processus-la-mémoire-et-le-matériel)
   - [Étape 4 — Administrer le réseau avec `/etc/services.conf` & Zero-Trust LAN](#étape-4--administrer-le-réseau-avec-etcservicesconf--zero-trust-lan)
   - [Étape 5 — Lancer le bureau graphique Orbit Workspace & coder en C / ASM](#étape-5--lancer-le-bureau-graphique-orbit-workspace--coder-en-c--asm)
5. [Aide-Mémoire Visuel : Les 30 Commandes Indispensables](#5-aide-mémoire-visuel--les-30-commandes-indispensables)
6. [Questions Fréquentes (FAQ) & Dépannage Rapide](#6-questions-fréquentes-faq--dépannage-rapide)

---

## 1. Comprendre le Démarrage d'OrbitOne (Obsidian Harmony Boot)

Contrairement à Linux qui déverse des centaines de lignes techniques brutes à l'écran lors de l'amorçage, ou à Windows/macOS qui masquent totalement l'état du système derrière un logo muet, OrbitOne propose l'expérience **Obsidian Harmony Boot** :

```mermaid
flowchart LR
    S1["Étape 1/6\nAmorçage x86-64\nGDT • IDT • TSS • IST"] --> S2["Étape 2/6\nMémoire & Paging\n4-Level • W^X • Heap"]
    S2 --> S3["Étape 3/6\nMatériel & Bus PCI\nAHCI • NVMe • xHCI • HDA"]
    S3 --> S4["Étape 4/6\nStockage & VFS\nExt2 • FAT32 • CryptFS"]
    S4 --> S5["Étape 5/6\nPile Réseau & Services\ne1000 • TCP/IPv6 • DNS/SMB"]
    S5 --> S6["Étape 6/6\nSystème Prêt\nPortail Login & Clavier"]
```

- **Sur votre écran local (VGA 80×25)** : Vous voyez un tableau de bord centré avec le logo 3D d'OrbitOne, une **barre de progression à 6 jalons** (`████... 100%`) et des badges de validation par sous-système (`[] CPU & GDT`, `[] Mémoire W^X`, `[] Bus PCI & Stockage`, `[] VFS & Sécurité`, `[] Pile Réseau`, `[] Services & Shell`).
- **Dans le journal du noyau (`dmesg`)** : Aucune trace technique n'est perdue ! Dès que vous êtes connecté, tapez simplement `dmesg` (ou `dmesg -T` avec horodatage, ou `bootlog`) pour inspecter chaque détail matériel de l'amorçage.

---

## 2. Première Connexion, Clavier & Élévation `jambar`

### 2.1 Choisir sa disposition clavier en une touche
Dès l'écran de connexion, un bandeau en bas de l'écran vous rappelle les touches de fonction matérielles :
- **`F9`** : Ouvre le sélecteur interactif parmi **36 dispositions internationales** (`fr` AZERTY, `us` QWERTY, `de` QWERTZ, `es`, `it`, `pt`, `gb`, `ch`, `be`, `ca`, `jp`, `kr`...).
- **`F8`** : Bascule temporairement en `US QWERTY` (très pratique pour saisir un caractère spécial) sans perdre votre texte en cours.
- **`F10`** : Lance l'assistant d'identification automatique de votre clavier en quelques touches.
- **`F12`** : Passe rapidement à la disposition suivante.

### 2.2 S'authentifier
1. **Premier démarrage** : Si aucun compte administrateur n'a encore été configuré sur le disque, OrbitOne vous invite à définir votre mot de passe administrateur (**12 caractères minimum** avec majuscule, minuscule, chiffre et caractère spécial — les lettres accentuées comme `É`, `À`, `Ç` sont pleinement reconnues).
2. **Invite de commande** : Une fois connecté, l'invite intelligente affiche en temps réel votre identité, la machine, le répertoire courant, l'état de la dernière commande (`● ok` ou code d'erreur) et le thème actif :
   ```text
   # root@orbitone   ⌂ /  ● ok ✦ aqua >
   ```

> [!NOTE]
> **Pourquoi `jambar` au lieu de `sudo` ?**  
> Dans OrbitOne, l'élévation de privilèges s'appelle **`jambar`** (mot wolof signifiant *héros / guerrier courageux*). Un utilisateur standard autorisé dans `/etc/jambarers` exécute une commande d'administration avec `jambar <commande>` (par exemple `jambar config apply` ou `jambar peers allow 192.168.1.50 rw`).

---

## 3. Maîtriser OrbitSense : L'Auto-Complétion `Tab` Intelligente

Dans OrbitOne, la touche **`Tab`** active **OrbitSense**, un assistant de saisie contextuel plus intelligent que celui de Linux (`bash`/`zsh`), macOS ou Windows PowerShell. Il fonctionne à l'identique dans la **console texte** et dans le **terminal graphique** d'Orbit Workspace.

### Les 7 capacités de la touche `Tab` dans OrbitOne

| Ce que vous tapez puis `Tab` | Ce que fait **OrbitSense** | Pourquoi c'est mieux que Linux / Mac / Windows |
| :--- | :--- | :--- |
| `sys` + `Tab` | Complète le préfixe commun et affiche les 5 commandes avec **leur explication en français** :<br>`▸ sysbench  Suite de benchmarks système`<br>`▸ sysctl    Paramètres du noyau à chaud (/proc/sys)`<br>`▸ sysfuzz   Fuzzer de robustesse des 84 syscalls`<br>`▸ sysinfo   Tableau de bord matériel et système`<br>`▸ syslog    Démon et journalisation RFC 5424` | Plus besoin d'ouvrir `man` pour deviner la différence entre deux commandes proches ! |
| `sytsctl` + `Tab`<br>*(faute de frappe)* | **Corrige automatiquement** la faute de frappe et remplace par `sysctl ` | Sous Linux/macOS, une faute de frappe bloque la complétion. OrbitSense tolère jusqu'à 2 erreurs (Levenshtein $\le 2$). |
| `config ` + `Tab` | Propose uniquement les **sous-commandes valides** de `config` (`apply`, `cat`, `check`, `reset`, `status`, `test`, `--json`, `-f`, `-e`) | Zéro configuration externe requise : 35+ commandes ont leurs sous-commandes et options intégrées au noyau. |
| `sysctl k` + `Tab` | Complète `sysctl kernel.` puis propose `kernel.hostname`, `kernel.osrelease`, `kernel.ostype`, `kernel.quantum_ticks` | Complète directement les clés internes du noyau à chaud. |
| `ps aux \| gr` + `Tab` | Détecte le tube `\|` et complète la commande suivante : `ps aux \| grep ` | Comprend la syntaxe des pipelines et des préfixes comme `jambar` ou `watch`. |
| `explain sys` + `Tab`<br>ou `man net` + `Tab` | Sait que `explain` et `man` attendent un **nom de commande** (et non un fichier) | Évite de polluer les suggestions avec les fichiers du dossier courant. |
| `cd /` + `Tab`<br>ou `echo $H` + `Tab` | Pour `cd`, n'affiche **que les dossiers** (en cyan avec `/`). Pour `$H`, affiche les variables avec **leur valeur réelle** (`$HOME env=/home/root`). | Filtrage sémantique par type d'objet et prévisualisation en direct des variables. |

---

## 4. Le Parcours en 5 Étapes : De Débutant à Administrateur Senior

### Étape 1 — Découvrir sa machine & obtenir de l'aide en français

OrbitOne est intégralement bilingue (**Français `-f`** / **Anglais `-e`**) et embarque son propre manuel hors-ligne pour ses 202 commandes :

```bash
# 1. Afficher le guide thématique complet en français
help all -f

# 2. Lire la page de manuel Live Manual en français (avec aperçu en direct)
man config -f
man free -f --try
man -k reseau
explain sysctl -f

# 3. Afficher le comparatif architectural OrbitOne vs Linux / macOS
help vs -f

# 4. Changer le thème visuel de votre invite de commande
# (aqua, gold, ice, sn, civ, ml, bf, bn, tg, gb, fr, usa, cv, gn, lb, ng, sl, gbi, gc)
prompt set sn
prompt set civ
```

---

### Étape 2 — Naviguer et manipuler les fichiers en toute sécurité

Tous vos réflexes POSIX/Linux habituels fonctionnent immédiatement, enrichis d'outils visuels :

```bash
# Où suis-je ? Visualiser le fil d'Ariane arborescent depuis la racine /
wai

# Lister les fichiers avec permissions, tailles humaines et indicateurs de type
ls -laFh /etc

# Créer une arborescence complète en une commande et éditer un fichier
mkdir -p /tmp/projet/docs
write /tmp/projet/docs/notes.txt "OrbitOne est 100% Rust no_std"
append /tmp/projet/docs/notes.txt "Deuxième ligne de test"

# Afficher avec numérotation des lignes (-n) et marqueur de fin de ligne (-E)
cat -n -E /tmp/projet/docs/notes.txt

# Rechercher, trier, comparer et vérifier l'intégrité cryptographique SHA-256
grep -n "Rust" /tmp/projet/docs/notes.txt
sha256sum /tmp/projet/docs/notes.txt
```

> [!TIP]
> **Deux éditeurs complémentaires intégrés :**  
> - **OrbitEdit (`edit`, `nano`, `kilo`)** : éditeur léger plein écran sans mode complexe, avec sûreté UTF-8, Undo/Redo (`Ctrl+Z`/`Ctrl+Y`), sauvegarde `.bak` automatique et validation en direct de `/etc/services.conf`.
> - **Leger (`leger [-f|-d]`)** : éditeur moderne modal (Vim + Palette `Ctrl+P` + LegerSense IntelliSense). Utilisez `-f` pour la complétion de mots français, `-d` pour l'anglais, et des tags `### rust`, `### c` ou `### alphabet` pour délimiter l'IntelliSense à un domaine précis. Tapez `help leger -f` pour suivre le cours complet !

---

### Étape 3 — Inspecter les processus, la mémoire et le matériel

Chaque commande de diagnostic peut être lue par un humain (tableaux alignés et colorés) **ou** exportée en **JSON pur (`--json`)** pour vos scripts et tableaux de bord :

```bash
# Identité complète du noyau et architecture matérielle
uname -a
lscpu
lspci -v
lsblk -f

# État de la mémoire RAM, du tas (Heap) et du Swap en format humain (-h) ou JSON
free -h
free --json

# Processus actifs, sockets réseau en écoute et paramètres noyau à chaud
ps aux
ss -tulnp
sysctl -a
dmesg -T --tail 15
```

---

### Étape 4 — Administrer le réseau avec `/etc/services.conf` & Zero-Trust LAN

Plus besoin de jongler entre 7 fichiers de configuration incompatibles comme sous Linux :

```bash
# 1. Consulter le tableau de bord unifié des services (DNS, DHCP, Samba/SMB2)
config status -f

# 2. Vérifier la validité syntaxique et mathématique de /etc/services.conf
config check

# 3. Appliquer les changements à chaud (avec isolation de panne par service :
#    si 1 service a une erreur, les 6 autres services valides démarrent quand même !)
config apply

# 4. Exécuter l'auto-test complet en mémoire (DNS RFC 1035 + DHCP DORA + SMB2)
config test
```

**Protéger votre réseau local avec le pare-feu Zero-Trust LAN :**
Lorsqu'un ordinateur Windows, Mac ou Linux tente d'accéder à un partage OrbitOne, il est automatiquement mis en attente d'approbation :

```bash
# Voir les sessions actives ET les demandes de connexion LAN en attente
who
peers

# Autoriser un poste distant en lecture/écriture ou bloquer un intrus
peers allow 192.168.1.50 rw
peers deny 192.168.1.99
```

---

### Étape 5 — Lancer le bureau graphique Orbit Workspace & coder en C / ASM

OrbitOne embarque un environnement de bureau graphique complet (**Orbit Workspace 3.5 — Obsidian Glass**) ainsi qu'une chaîne de compilation native :

```bash
# 1. Lancer l'environnement de bureau graphique (Appuyez sur Échap pour revenir au terminal texte)
gui start

# 2. Tester le compilateur C99 auto-hébergé et le micro-assembleur x86-64 ELF64
cc test
as64 demo

# 3. Exécuter un module dans la machine virtuelle WebAssembly (sandboxée avec quota de fuel)
wasm demo

# 4. Lancer un benchmark complet du processeur, de la mémoire et du VFS
sysbench all
```

---

## 5. Aide-Mémoire Visuel : Les 30 Commandes Indispensables

| Objectif | Commande OrbitOne | Astuce / Option Recommandée |
| :--- | :--- | :--- |
| **Obtenir de l'aide en français** | `help all -f` ou `man <cmd> -f` | Tapez `Tab` après `man ` pour auto-compléter la commande |
| **Comparer OrbitOne à Linux/Mac** | `help vs -f` | Affiche la synthèse des 4 piliers directement dans le shell |
| **Voir la mémoire RAM & Swap** | `free -h` | Ajoutez `-t` pour le total ou `--json` pour le JSON |
| **Lister les processus** | `ps aux` ou `top` | `killall <nom>` ou `pkill <motif>` pour arrêter une tâche |
| **Voir les ports TCP/UDP ouverts** | `ss -tulnp` | Compatible avec les réflexes `iproute2` Linux |
| **Inspecter le processeur & PCI** | `lscpu` / `lspci -v` / `lsblk -f` | Supportent tous `--json` |
| **Lire les journaux du noyau** | `dmesg -T` | `-l err` filtre uniquement les erreurs |
| **Régler le noyau à chaud** | `sysctl -a` | `sysctl -w kernel.hostname=mon-serveur` |
| **Gérer DNS, DHCP & Samba** | `config status -f` | `config check`, `config apply`, `config test` |
| **Qui est connecté / Demandes LAN** | `who` / `last` / `peers` | `peers allow <IP> rw` approuve un hôte sur le LAN (SMB2, HTTP, NFS, SSH) |
| **Naviguer sur le Web (Zero-Trust)** | `oweb [url]` / `browse` | Navigateur console sans JS ni cookies (`--allow-lan` pour IP privées) |
| **Agrandir/réduire la police console** | `font [1x\|1.5x\|2x\|3x]` | Raccourcis directs : `Ctrl++`, `Ctrl+-`, `Ctrl+0` (UEFI GOP / Framebuffer) |
| **Adresses IP & Routage** | `ip addr` / `ip route` / `ifconfig` | `ping <ip>` ou `dns resolve <domaine>` pour tester |
| **Explorer les fichiers** | `ls -laFh` / `tree` / `wai` | `find /etc -name *.conf` pour chercher un fichier |
| **Lire ou éditer un fichier** | `cat -n <f>` / `less <f>` / `leger <f>` | `leger --demo [-f\|-e]` ouvre l'éditeur Vim moderne (casse, couleurs, polices, IntelliSense) ; `Ctrl+P` ouvre la palette |
| **Changer la langue d'aide / éditeur** | `help -f` / `help -e` / `leger -e` | `-f` (français) et `-e` (anglais) fonctionnent sur `help`, `man`, `explain`, `config` et `leger` (`:lang fr\|en`) |
| **Vérifier une empreinte crypto** | `sha256sum <f>` / `sha512sum <f>` | `base64 <f>` et `base64 -d` pour encoder/décoder |
| **Conteneurs & Virtualisation** | `container list` / `overlayfs list` | `container test` valide l'isolation des namespaces |
| **Bureau graphique & Serveur Web** | `gui start` / `httpd start 8080` | `web get http://127.0.0.1:8080/api/status` |
| **Basculer le profil noyau (`Glass`/`Server`)** | `profile [status\|glass\|server]` | Réservé à `root` ; persisté dans `/etc/profile.conf` |
| **Vérifier la santé globale de l'OS** | `health` / `diagnose` / `selftest` | `sysfuzz` teste la robustesse des 84 appels système |

---

## 6. Questions Fréquentes (FAQ) & Dépannage Rapide

### Que se passe-t-il si je fais une erreur sur un service dans `/etc/services.conf` ?
Grâce à l'**Isolation de Panne par Service (*Per-Service Fault Isolation*)** d'OrbitOne, **une erreur sur un service mal configuré n'affecte jamais le démarrage ni la mise à jour des autres services bien configurés** ! Par exemple, si votre section `[dhcp]` contient une erreur de plage d'adresses mais que `[dns]`, `[samba]`, `[sshd]` et `[httpd]` sont valides :
- Les **6 services valides** démarrent et appliquent immédiatement leurs nouveaux paramètres.
- Seul le service en erreur (`[dhcp]`) est **isolé** : il conserve sa dernière configuration saine et l'anomalie précise (numéro de ligne + clé) est affichée dans `config status -f` et `config apply -f`.

### Comment revenir au terminal texte après avoir lancé `gui start` ?
Appuyez simplement sur la touche **`Échap` (`Esc`)** ou fermez la session depuis le menu d'Orbit Workspace. OrbitOne restaure intégralement la mémoire vidéo VGA (texte + police matérielle de caractères) sans aucun artefact visuel.

### J'ai fait une faute de frappe dans une commande, comment la corriger vite ?
Appuyez sur **`Tab`** ! Grâce à **OrbitSense**, si vous tapez `ifocnfig` ou `sytsctl` puis `Tab`, le noyau calcule la distance d'édition et remplace automatiquement votre saisie par `ifconfig ` ou `sysctl `. Vous pouvez aussi utiliser `Ctrl+W` pour effacer le dernier mot ou les flèches `↑`/`↓` pour rappeler vos 16 dernières commandes.

### Sous Windows (PowerShell), certains cadres Unicode s'affichent mal en console série (`-serial stdio`)
Exécutez `chcp 65001` et `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` dans PowerShell avant de lancer `cargo run`, afin que Windows Terminal interprète les caractères UTF-8 du port série sans *mojibake*. (L'écran VGA natif de QEMU, lui, convertit automatiquement l'UTF-8 vers la page de code matérielle CP437).

---

## Pour Aller Plus Loin

- **[Manifeste Comparatif : OrbitOne vs Linux, macOS & Windows 11](ORBITONE_VS_LINUX_MAC.md)** — Comprendre les 8 supériorités architecturales d'OrbitOne.
- **[MasterBook Administrateur Systèmes & Réseaux](ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)** — Manuel complet des 7 services (`DNS`, `DHCP`, `Samba` jusqu'au `PDC / AD DC`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`) et sécurité Zero-Trust LAN.
- **[Guide de Test depuis Windows 10/11](WINDOWS_CLIENT_TESTING_GUIDE.md)** — Tester SMB2, `httpd` Zero-Trust et la jonction au domaine OrbitOne PDC depuis PowerShell.
- **[Guide des Services Réseau (`/etc/services.conf`)](services-configuration-guide.md)** — Configurer un serveur DNS, DHCP et Samba en 2 minutes.
- **[Dictionnaire des 203 Commandes Shell](reference/command-reference.md)** — Syntaxe exhaustive, options bilingues `-f`/`-e` et exemples.
- **[OrbitOne Master Book (15 Tomes)](MASTER_BOOK.md)** — Plongée complète dans le code Rust `#![no_std]` du noyau.

---

## Nouveautés OrbitGlass 3.5 (Bureau Graphique & Zero-Trust)

- **Dock à 7 raccourcis épinglés** : `Console` (`F1`), `Moniteur` (`F2`), `Fichiers` (`F3`) | `Éditeur` (`/etc/services.conf`), `Contrôle` (Centre de Contrôle), `Apps` (OrbitBundle/Wayland), **`Oweb Glass` (`F4`, navigateur Zero-Trust)** avec infobulles au survol.
- **OrbitDM (Démarrage Graphique Direct)** : sur `OrbitOne-Glass-LTS`, connexion graphique vitrée directe au boot après acceptation unique de l'EULA (configuration `root` en 2 étapes au premier démarrage, `Échap` pour revenir en Mode Console).
- **Oweb Glass (`F4`)** : onglets (`Ctrl+T`), **Split-View (`Ctrl+\`)**, **Mode Lecture (`R`)**, **Inspecteur Zero-Trust (`I`)**, barre d'adresse (`Ctrl+L`), Score Zero-Trust en direct (`0–100 %`), LAN scopé (`LAN`), signets VFS (`*`), et éditions portables pour Windows, macOS, Linux et HarmonyOS ([OWEB_GLASS.md](OWEB_GLASS.md)).
- **Flou OrbitGlass Mica & Snap Layouts** : flou séparable entier temps réel derrière la barre supérieure, le dock et le lanceur ; aimantage par glisser-déposer (gauche/droite/haut) avec *Snap Preview* translucide ou via `Alt+Flèches`.
- **Orbit Spotlight (`F7`) & Switcher HUD (`F6` / `Ctrl+Tab`)** : recherche interactive d'applications au clavier et aperçu visuel des fenêtres du bureau actif (`W1..W4` via `Alt+1..4`).
- **Quick Control Center & Menu Bureau** : clic sur `Réglages` pour ouvrir le popover rapide (Thème, Texte agrandi, Contraste, Mode `Float`/`BSP`/`Focus`, IPv4/Heap) ; clic droit sur le fond du bureau pour les actions rapides.
- **Zero-Trust LAN Mesh Drawer & `SAK`** : clic sur la capsule centrale pour approuver (`RO`/`RW`) ou révoquer les pairs LAN ; `Ctrl+Alt+Suppr` ouvre le Hub `SAK` avec verrouillage de session (`Lock Screen`).
- **Support UEFI GOP & EDID 256 octets** : démarrage graphique natif jusqu'en `1920x1080` sur PC UEFI réels, en plus de BGA/QEMU et du repli TUI Legacy BIOS.
