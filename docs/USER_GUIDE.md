> [Manuels](_index.md) · Utiliser · **Alpha publique** · [English](en/USER_GUIDE.md)

# OrbitOne OS — Guide Utilisateur, Prise en Main & Parcours Pédagogique

Pour un premier essai de la version 1.3.0-alpha.1, ouvrir une session de test, puis exécuter `version`, `profile status`, `commands` et `hardware qa`. Appuyer sur `q` pour quitter le défilement. Le catalogue contient 209 entrées, alias compris. Le bureau est réservé à Glass sur écran compatible. Un disque vierge ne reçoit pas automatiquement les données de la session.

Si l’écran semble bloqué à la licence, essayez **↓** sans valider. Notez si la sélection change. Le journal **F2** à la licence appartient à la [version de développement B1](GLASS_B1_B2_P3.md).

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

## 1. Démarrer sur un support de test

Sauvegardez vos données et débranchez les autres disques. Vérifiez les empreintes de l’image avant utilisation. Choisissez l’ISO pour UEFI ou l’IMG pour le BIOS classique sur x86-64. L’installation repartitionne le disque cible et la partition Data reste en clair. Consultez la [fiche d’installation](OrbitOne-Procedure-Installation-BareMetal-Client.md) avant toute écriture.

Lisez la licence affichée au démarrage. Après acceptation, Glass peut ouvrir une session graphique sur un écran compatible. Server présente une console. Une fois connecté, utilisez `dmesg` pour relire les diagnostics du démarrage. Si la machine s’arrête avant la connexion, consultez le [guide de dépannage](BOOT_TROUBLESHOOTING.md).

## 2. Première Connexion, Clavier & Élévation `jambar`

### 2.1 Choisir sa disposition clavier en une touche
Dès l'écran de connexion, un bandeau en bas de l'écran vous rappelle les touches de fonction matérielles :
- **`F9`** : Ouvre le sélecteur interactif parmi **36 dispositions internationales** (`fr` AZERTY, `us` QWERTY, `de` QWERTZ, `es`, `it`, `pt`, `gb`, `ch`, `be`, `ca`, `jp`, `kr`...).
- **`F8`** : Bascule temporairement en `US QWERTY` (très pratique pour saisir un caractère spécial) sans perdre votre texte en cours.
- **`F10`** : Lance l'assistant d'identification automatique de votre clavier en quelques touches.
- **`F12`** : Passe rapidement à la disposition suivante.

### 2.2 Ouvrir et fermer une session

Sur un système neuf, saisissez `root` à l’invite utilisateur. Validez le premier champ de mot de passe vide pour accéder à la configuration, puis choisissez et confirmez un mot de passe conforme à la [politique de connexion](AUTH_AND_JAMBAR.md). Sur un système déjà configuré, utilisez le secret existant. Saisissez les secrets dans les champs masqués.

Pour un compte standard, `jambar -l` affiche les règles d’élévation et `jambar -k` révoque le jeton temporaire. Après avoir sauvegardé votre travail, utilisez `logout` dans la console.

## 3. Maîtriser OrbitSense : L'Auto-Complétion `Tab` Intelligente

Utiliser `Tab` pour compléter une saisie selon le contexte. Essayer ces exemples dans une session de test.

### Les 7 capacités de la touche `Tab` dans OrbitOne

| Ce que vous tapez puis `Tab` | Ce que fait **OrbitSense** |
| :--- | :--- |
| `sys` + `Tab` | Complète le préfixe commun et affiche les 5 commandes avec **leur explication en français** :<br>`▸ sysbench  Suite de benchmarks système`<br>`▸ sysctl    Paramètres du noyau à chaud (/proc/sys)`<br>`▸ sysfuzz   Fuzzer de robustesse des native system calls`<br>`▸ sysinfo   Tableau de bord matériel et système`<br>`▸ syslog    Démon et journalisation RFC 5424` |
| `sytsctl` + `Tab`<br>*(faute de frappe)* | **Corrige automatiquement** la faute de frappe et remplace par `sysctl ` |
| `config ` + `Tab` | Propose uniquement les **sous-commandes valides** de `config` (`apply`, `cat`, `check`, `reset`, `status`, `test`, `--json`, `-f`, `-e`) |
| `sysctl k` + `Tab` | Complète `sysctl kernel.` puis propose `kernel.hostname`, `kernel.osrelease`, `kernel.ostype`, `kernel.quantum_ticks` |
| `ps aux \| gr` + `Tab` | Détecte le tube `\|` et complète la commande suivante : `ps aux \| grep ` |
| `explain sys` + `Tab`<br>ou `man net` + `Tab` | Sait que `explain` et `man` attendent un **nom de commande** (et non un fichier) |
| `cd /` + `Tab`<br>ou `echo $H` + `Tab` | Pour `cd`, n'affiche **que les dossiers** (en cyan avec `/`). Pour `$H`, affiche les variables avec **leur valeur réelle** (`$HOME env=/home/root`). |

---

## 4. Le Parcours en 5 Étapes : De Débutant à Administrateur Senior

### Étape 1 — Découvrir sa machine & obtenir de l'aide en français

OrbitOne est intégralement bilingue (**Français `-f`** / **Anglais `-e`**) et embarque son propre manuel hors-ligne pour ses 209 commandes :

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

Utilisez un répertoire temporaire vide pour cet exercice.

```bash
# Où suis-je ? Visualiser le fil d'Ariane arborescent depuis la racine /
wai

# Lister les fichiers avec permissions, tailles humaines et indicateurs de type
ls -laFh /etc

# Créer une arborescence complète en une commande et éditer un fichier
mkdir -p /tmp/projet/docs
write /tmp/projet/docs/notes.txt "OrbitOne OS"
append /tmp/projet/docs/notes.txt "Deuxième ligne de test"

# Afficher avec numérotation des lignes (-n) et marqueur de fin de ligne (-E)
cat -n -E /tmp/projet/docs/notes.txt

# Rechercher, trier, comparer et vérifier l'intégrité cryptographique SHA-256
grep -n "OrbitOne" /tmp/projet/docs/notes.txt
sha256sum /tmp/projet/docs/notes.txt
```

> [!TIP]
> **Deux éditeurs complémentaires intégrés :**
> - **OrbitEdit (`edit`, `nano`, `kilo`)** : éditeur léger plein écran sans mode complexe, avec sûreté UTF-8, Undo/Redo (`Ctrl+Z`/`Ctrl+Y`), sauvegarde `.bak` automatique et validation en direct de `/etc/services.conf`.
> - **Leger (`leger [-f|-d]`)** : éditeur moderne modal (Vim + Palette `Ctrl+P` + LegerSense IntelliSense). Utilisez `-f` pour la complétion de mots français, `-d` pour l'anglais, et des tags `### rust`, `### c` ou `### alphabet` pour délimiter l'IntelliSense à un domaine précis. Tapez `help leger -f` pour suivre le cours complet !

---

### Étape 3 — Inspecter les processus, la mémoire et le matériel

Plusieurs commandes proposent une sortie JSON. Vérifiez les options avec `help`.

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

### Étape 4 — Contrôler le réseau

1. Relevez `config status --json` et `service status --json`. Les serveurs DHCP, SMB et NFS sont désactivés par défaut.
2. Conservez une copie de la configuration et vérifiez-la avec `config check`. Résolvez les erreurs signalées avant toute application par root. Vérifiez ensuite chaque service séparément.
3. Sur un segment privé, utilisez `who` et `peers` pour examiner les demandes LAN. Accordez uniquement les droits nécessaires puis révoquez les accès temporaires. Consultez les [règles d’accès](LAN_ZERO_TRUST_PEER_AUTH.md).
4. Laissez SSH désactivé. Le diagnostic de Server sur TCP 10022 échange uniquement les identifications avant de fermer la connexion. Aucun accès distant ni transfert SFTP.

### Étape 5 — Travailler dans Glass

Depuis la console du profil Glass, lancez `wm start 1024x768` sur un écran compatible. Appuyez sur **F7**, saisissez le nom de l’application, puis validez.

| Saisie | Premier essai |
| --- | --- |
| `otext` | Créer deux titres, puis insérer ou actualiser le sommaire avec Ctrl+M. |
| `classeur` | Ajouter une feuille avec Ctrl+T. Dans une formule, Ctrl+J sélectionne la première référence. |
| `oprez` | Ajouter une diapositive avec Ctrl+Entrée et lancer la présentation avec Ctrl+P. |
| `omail` | Rédiger un brouillon local. Ctrl+M ouvre la liste des brouillons. |
| `bsp` | Disposer les fenêtres en mosaïque. `float` rétablit le placement libre. |

Utilisez **Ctrl+S** pour enregistrer et **F3** pour rouvrir un fichier. Vérifiez le message d’enregistrement avant de quitter avec Échap. En l’absence de disque de données, un fichier conservé en mémoire disparaît à l’arrêt. **Ctrl+Maj+R** affiche les copies de reprise disponibles. Le [guide bureautique](ORBIT_WORKSPACE.md) décrit le coffre, la restauration et les exports en clair.

## 5. Aide-Mémoire Visuel : Commandes utiles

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
| **Qui est connecté / Demandes LAN** | `who` / `last` / `peers` | `share peer allow <IP> ro 600` accorde un accès en lecture seule de dix minutes à un hôte de test |
| **Naviguer sur le Web (Zero-Trust)** | `oweb [url]` / `browse` | Navigateur console sans JS ni cookies (`--allow-lan` pour IP privées) |
| **Agrandir/réduire la police console** | `font [1x\|1.5x\|2x\|3x]` | Raccourcis directs : `Ctrl++`, `Ctrl+-`, `Ctrl+0` (UEFI GOP / Framebuffer) |
| **Adresses IP & Routage** | `ip addr` / `ip route` / `ifconfig` | `ping <ip>` ou `dns resolve <domaine>` pour tester |
| **Explorer les fichiers** | `ls -laFh` / `tree` / `wai` | `find /etc -name *.conf` pour chercher un fichier |
| **Lire ou éditer un fichier** | `cat -n <f>` / `less <f>` / `leger <f>` | `leger --demo [-f\|-e]` ouvre l'éditeur Vim moderne (casse, couleurs, polices, IntelliSense) ; `Ctrl+P` ouvre la palette |
| **Changer la langue d'aide / éditeur** | `help -f` / `help -e` / `leger -e` | `-f` (français) et `-e` (anglais) fonctionnent sur `help`, `man`, `explain`, `config` et `leger` (`:lang fr\|en`) |
| **Vérifier une empreinte crypto** | `sha256sum <f>` / `sha512sum <f>` | `base64 <f>` et `base64 -d` pour encoder/décoder |
| **Conteneurs & Virtualisation** | `container list` / `overlayfs list` | `container test` valide l'isolation des namespaces |
| **Diagnostic HTTP local** | `httpd test` et `web test` | Une demande anonyme au tableau de bord doit renvoyer 401. |
| **Basculer le profil noyau (`Glass`/`Server`)** | `profile [status\|glass\|server]` | Réservé à `root` ; persisté dans `/etc/profile.conf` |
| **Vérifier la santé globale de l'OS** | `health` / `diagnose` / `selftest` | `sysfuzz` teste la robustesse des appels système |

---

## 6. Dépannage

- **Configuration refusée** — Lire les diagnostics de `config check`, puis comparer les réglages actifs au fichier proposé. Consultez le [guide des services](services-configuration-guide.md).
- **Fenêtres immobiles** — Vérifier l’espace disponible et l’état du service `wm`. Réessayer avec F5.
- **Enregistrement en mémoire uniquement** — Conserver la session ouverte et sauvegarder les documents sur un support vérifié avant l’arrêt. Consultez le [guide de persistance](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md).
- **Commande inconnue** — Appuyer sur Tab puis consulter le [catalogue du terminal](fr/reference/command-reference.md).

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.
