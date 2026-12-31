> [Manuels](../../_index.md) · Approfondir · **Alpha publique** · [English](../../reference/command-reference.md)

# Référence des commandes du shell

Le catalogue du shell contient 209 entrées, alias compris. `commands` affiche les entrées du noyau utilisé. Consulter `explain config -f` pour une fiche en français. Espace avance d’une page, Entrée d’une ligne et `q` ferme le défilement. La syntaxe proposée sert de repère. Lire l’aide complète avant une opération qui modifie des données ou des droits.

Cette liste correspond à l’alpha publique. `bluetooth` et le diagnostic `hardware touchpad` du [guide de développement](../../GLASS_B1_B2_P3.md) ne font pas partie de cette édition.

Version `1.3.0-alpha.1` · [Services réseau et diagnostics](../../ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)

## Contrôles opérateur

- Vérifier `profile status` puis `hardware qa` avant de tester les pilotes. Les possibilités graphiques dépendent de l’édition.
- Commencer par `install list --json` et `install preflight <idx> --ab --json`. Voir le [guide d’installation](../../OrbitOne-Procedure-Installation-BareMetal.md). Sous root, `install verify <idx>` inspecte la cible et `install sync <idx>` y écrit. `--encrypt` est refusé.
- `service status --json` donne l’état des processus. Vérifier ensuite une réponse depuis un autre poste. `httpd test` et `web test` exercent des requêtes locales.
- `sudo -l` affiche la politique. `sudo -k` révoque le jeton courant. Un rôle ne suffit pas à authentifier une session.

## Catalogue alphabétique

| Nom | Syntaxe | Utilité |
| --- | --- | --- |
| `about` | `about` | Afficher les crédits, la bannière et la philosophie d'OrbitOne. |
| `ahci` | `ahci [status\|ports\|selftest]` | Inspecter le contrôleur SATA/AHCI et les ports détectés. |
| `aliases` | `aliases` | Afficher les correspondances entre alias et commandes. |
| `append` | `append <path> <content>` | Ajouter du texte à la fin d'un fichier existant. |
| `arp` | `arp` | Afficher ou gérer la table de correspondance d'adresses ARP. |
| `arping` | `arping <ipv4\|gateway\|gw\|self>` | Découvrir et sonder des hôtes locaux via le protocole ARP. |
| `as64` | `as64 [status \| build <src.s> <out.elf> \| assemble <instruction> \| demo \| test] [--json]` | Assembleur x86_64 intégré pour compiler et exécuter du code machine. |
| `audit` | `audit [status\|run\|--json]` | Exécuter les vérifications d'audit de sécurité et d'intégrité du noyau. |
| `banner` | `banner` | Afficher la bannière de démarrage et les informations système. |
| `base64` | `base64 [-d\|--decode] <path \| --text <str>>` | Encoder ou décoder un fichier ou un texte au format Base64 (RFC 4648). |
| `bg` | `bg [%<job_id>\|<job_id>]` | Relancer un travail suspendu en arrière-plan. |
| `bootlog` | `bootlog` | Afficher le journal des étapes de démarrage du noyau. |
| `browse` | `browse help` | Navigation Web |
| `calc` | `calc [<n1> <op> <n2> \| fib <n> \| sqrt <n> \| fact <n> \| help]` | Calculatrice arithmétique et logique intégrée. |
| `cat` | `cat <path>` | Afficher le contenu textuel d'un ou plusieurs fichiers. |
| `cc` | `cc [status \| build <src.c> <out.elf> \| emit-asm <src.c> \| eval <expr> \| demo \| test] [--json]` | Compilateur C intégré pour générer des exécutables natifs. |
| `cd` | `cd [path\|-]` | Changer de répertoire de travail courant. |
| `cgroup` | `cgroup [list\|stats\|selftest]` | Inspecter ou gérer les groupes de contrôle et quotas. |
| `chmod` | `chmod <octal_mode> <path>` | Modifier les bits de permissions d'accès aux fichiers. |
| `chostname` | `chostname` | Afficher ou modifier le nom d'hôte du système. |
| `chown` | `chown <uid[:gid]> <path>` | Modifier le propriétaire et le groupe d'un fichier. |
| `clear` | `clear` | Effacer l'écran du terminal et réinitialiser le curseur (Ctrl+L). |
| `cn` | `cn <name>` | Nom de machine, alias de chostname |
| `commands` | `commands` | Lister toutes les commandes reconnues par le shell. |
| `config` | `config status --json`, `config check [file]`, `config apply [file]` | Valider avant application sous root. |
| `container` | `container [list \| create \| start \| stop \| rm \| inspect \| test] [--json]` | Isoler et exécuter des tâches dans un conteneur léger. |
| `cp` | `cp [-r] <source> <destination>` | Copier des fichiers ou arborescences entières. |
| `cpu` | `cpu` | Afficher les informations CPU, topologies et fonctionnalités matérielles. |
| `crc32` | `crc32 <path...>` | Calculer la somme de contrôle CRC32 (32 bits) d'un fichier. |
| `crontab` | `crontab status [--json]`, `list`, `add "m h dom mon dow" "action"`, `rm <id>`, `save`, `saved`, `load` | 32 tâches UTC au plus. Liste et modifications sous root. Chargement manuel. |
| `cryptfs` | `cryptfs status --json` | Diagnostic local, Data reste en clair |
| `cut` | `cut -d <delim> -f <fields> <path>` | Extraire des colonnes ou champs d'un fichier texte selon un délimiteur. |
| `date` | `date [-u] [-I\|--iso-8601] [-R\|--rfc-email] [+FORMAT] [--json]` | Afficher la date et l'heure système depuis l'horloge matérielle CMOS RTC. |
| `devices` | `devices [list]` | Gouverner l'autorisation Zero-Trust OrbitGuard des périphériques externes (USB, CD/DVD, disques, HID). |
| `df` | `df [-h] [--json]` | Afficher l'espace disque disponible sur les systèmes de fichiers. |
| `dhcp` | `dhcp status`, `discover`, `renew`, `release` | Client eth0. La libération efface le bail local. |
| `dhcpd` | `dhcpd status [--json]`, `start eth0`, `leases`, `stop`, `test` | Serveur expérimental sur segment isolé sans autre serveur DHCP. |
| `diagnose` | `diagnose` | Exécuter les diagnostics système et analyser les anomalies. |
| `diff` | `diff [-u] [-q] <path1> <path2>` | Comparer deux fichiers ligne par ligne au format unifié. |
| `dig` | `dig <domain> [A\|AAAA\|PTR\|TXT] [--json]` | Interroger les serveurs DNS et inspecter les enregistrements (A, AAAA, PTR, TXT). |
| `disk` | `disk` | Afficher les disques et statistiques du stockage par blocs. |
| `dmesg` | `dmesg [-T] [-l <level>] [-c] [--tail <N>] [--json]` | Root uniquement. La purge conserve l’archive formatée. |
| `dns` | `dns [status \| resolve <domain> [A\|AAAA] \| set <ip> \| cache [--clear] \| flush \| test] [--json]` | Serveur et résolveur DNS intégré au noyau. |
| `drives` | `drives [--json]` | Lister les unités de stockage physiques et virtuelles détectées. |
| `du` | `du [-s] [-h] [--json] [path]` | Estimer l'utilisation de l'espace disque des répertoires. |
| `echo` | `echo <text>` | Afficher du texte formaté sur la sortie console. |
| `edit` | `edit <path> [--set <content>\|--append <text>\|--lines]` | Éditer un fichier texte avec l'éditeur intégré. |
| `env` | `env [--json]` | Afficher toutes les variables d'environnement actives. |
| `epoll` | `epoll [selftest]` | Inspecter ou tester le multiplexage événementiel epoll. |
| `eth` | `eth` | Contrôler et afficher le statut des cartes Ethernet. |
| `ethernet` | `ethernet` | Configurer les paramètres matériels des adaptateurs Ethernet. |
| `explain` | `explain <command>` | Afficher la documentation complète d'une commande. |
| `export` | `export [NAME=VALUE \| NAME]` | Définir ou exporter des variables d'environnement. |
| `ext2` | `ext2 [status\|ls <path>\|cat <file>]` | Inspecter et manipuler les systèmes de fichiers ext2. |
| `faults` | `faults` | Afficher les compteurs d'interruptions et de défauts de page. |
| `fdisk` | `fdisk [status\|--json\|format-mbr <start_lba> <sectors>]` | Gérer les tables de partitionnement MBR et GPT. |
| `fg` | `fg [%<job_id>\|<job_id>]` | Basculer un travail d'arrière-plan au premier plan. |
| `file` | `file <path>` | Déterminer le type et le format d'un fichier. |
| `find` | `find [path] [-name <pattern>] [-type <f\|d>]` | Rechercher des fichiers dans l'arborescence par nom. |
| `font` | `font` | Zoom de la console |
| `free` | `free` | Mémoire utilisée et disponible |
| `fsck` | `fsck [-y] [-v] [--json] [device]` | Vérifier et réparer la cohérence d'un système de fichiers. |
| `fsdisk` | `fsdisk format` | Inspecter et gérer les systèmes de fichiers sur disque. |
| `futex` | `futex [status\|selftest]` | Inspecter ou tester les verrous rapides futex. |
| `gpu` | `gpu [status \| scan \| res <WxH> \| test] [--json]` | Inspecter et initialiser l'accélération graphique VirtIO-GPU. |
| `grep` | `grep [-i] [-n] <pattern> <path>` | Rechercher des motifs ou chaînes dans un fichier texte. |
| `groups` | `groups [user]` | Afficher les groupes et rôles associés à un compte utilisateur. |
| `gui` | `gui [status \| start [640x480\|800x600\|1024x768\|1280x720\|1366x768\|1440x900\|1600x900\|1920x1080\|2560x1440\|3840x2160] \| mode <WxH> \| stop \| draw \| benchmark [frames] \| demo \| --json \| --help]` | Lancer et piloter le bureau graphique 32-bpp OrbitGlass (adaptation automatique à l'écran). |
| `head` | `head [-n <lines>] <path>` | Afficher les premières lignes d'un fichier. |
| `health` | `health` | Vérifier la santé et l'intégrité des sous-systèmes du noyau. |
| `help` | `help` | Afficher les pages d'aide intégrées par rubrique. |
| `hexdump` | `hexdump [-n <len>] [-C] <file>` | Afficher le contenu binaire d'un fichier en hexadécimal et ASCII. |
| `history` | `history` | Afficher l'historique récent des commandes du shell. |
| `host` | `host <domain> [A\|AAAA\|PTR\|TXT] [--json]` | Résoudre un nom de domaine en adresse IP via le résolveur DNS. |
| `hostname` | `hostname` | Afficher ou modifier le nom d'hôte du système. |
| `httpd` | `httpd status [--json]`, `httpd test` | Serveur intégré et contrôles locaux. |
| `hwclock` | `hwclock --json`, `hwclock --set "YYYY-MM-DD HH:MM:SS"` | Lecture publique. Réglage du RTC et synchronisation NTP sous root. |
| `id` | `id [-u\|-g\|-G\|-n] [--json] [user]` | Afficher les identifiants UID, GID et rôles RBAC de l'utilisateur. |
| `ifconfig` | `ifconfig` | Configurer les adresses IP et paramètres des interfaces réseau. |
| `info` | `info` | Afficher un résumé complet de la configuration système. |
| `install` | `install list --json` | Inspecter un disque avant installation |
| `installer` | `installer list` | Alias de install |
| `ip` | `ip addr [show]` | Manipuler les adresses IP, liens et tables de routage. |
| `iptables` | `iptables -L [chain] [-v] [--json]`, `iptables -D <chain> <num>` | Examiner les règles avant toute suppression par numéro. |
| `jambar` | `jambar <command> [args...]` | Contrôler la couche de sécurité et de conformité JAMBAR. |
| `jobs` | `jobs [-l\|--json]` | Lister les travaux exécutés en arrière-plan dans le shell. |
| `keyboard` | `keyboard` | Configurer la disposition du clavier (azerty, qwerty, etc.). |
| `kill` | `kill <pid>` | Envoyer un signal de terminaison à un processus. |
| `killall` | `killall [-<SIGNAL>] <name>` | Envoyer un signal aux tâches noyau portant exactement le nom indiqué. |
| `last` | `last [--json]` | Afficher l'historique des connexions, tentatives échouées (lastb) et demandes d'accès LAN. |
| `ldd` | `ldd [--json] <binary_or_library_path>` | Inspecter les dépendances et liaisons de bibliothèques dynamiques ELF. |
| `leger` | `leger` | Éditeur de texte |
| `less` | `less <file>` | Parcourir un fichier texte avec pagination interactive. |
| `license` | `license` | Lire la licence |
| `ln` | `ln [-s] <target> <link_name>` | Créer des liens matériels ou symboliques. |
| `logger` | `logger [-p facility.severity] [-t tag] <message>` | Hors root, catégorie user uniquement et préfixe UID. |
| `login` | `login [username]` | Authentifier et ouvrir une session utilisateur. |
| `logout` | `logout` | Fermer la session utilisateur active et verrouiller le terminal. |
| `logs` | `logs` | Contrôler les journaux de battement de cœur sur la sortie série. |
| `ls` | `ls [options] [path]` | Lister les fichiers et métadonnées d'un répertoire. |
| `lsblk` | `lsblk` | Lister les périphériques de stockage |
| `lscpu` | `lscpu [--json]` | Afficher l'architecture CPU, les fonctionnalités et la topologie SMP. |
| `lspci` | `lspci [-v] [-n] [-k] [--json]` | Énumérer les bus et périphériques matériels PCI et leurs pilotes noyau. |
| `man` | `man <command> [-f\|-e] [--json]` | Afficher la page de manuel Unix complète d'une commande (bilingue -f/-e). |
| `memory` | `memory` | Afficher l'utilisation de la mémoire physique et virtuelle. |
| `mixer` | `mixer [status \| set <master> <pcm> \| mute] [--json]` | Régler les volumes audio et canaux du mélangeur sonore. |
| `mkdir` | `mkdir <path>` | Créer un ou plusieurs répertoires. |
| `mkfifo` | `mkfifo <path>` | Créer un tube nommé (FIFO) dans le VFS. |
| `mmap` | `mmap [status\|selftest]` | Inspecter ou tester les projections mémoire virtuelles. |
| `more` | `more <file>` | Afficher un fichier page par page dans la console. |
| `mount` | `mount` | Monter un système de fichiers sur un point de montage. |
| `mv` | `mv <source> <destination>` | Déplacer ou renommer des fichiers ou répertoires. |
| `named` | `named [status\|start\|stop\|zones]` | Contrôler et inspecter le serveur DNS intégré. |
| `net` | `net` | Gérer et inspecter les interfaces et la connectivité réseau. |
| `netstat` | `netstat [--json]` | Afficher les sockets ouverts et connexions réseau actives. |
| `nfsd` | `nfsd [status\|start\|stop\|exports]` | Contrôler et inspecter le serveur de fichiers NFS intégré. |
| `nslookup` | `nslookup <domain\|hostname>` | Résoudre un nom de domaine via le serveur DNS configuré. |
| `ntpd` | `ntpd [status\|start\|stop\|sync]` | Contrôler et inspecter le démon de synchronisation NTP. |
| `nvme` | `nvme [status\|list\|selftest]` | Inspecter les contrôleurs PCIe NVMe et leurs espaces de noms. |
| `outputs` | `outputs` | Gérer les backends de sortie série (COM1) et locale (VGA). |
| `overlayfs` | `overlayfs [list \| mount \| unmount \| test] [--json]` | Monter une couche de système de fichiers superposée (OverlayFS). |
| `oweb` | `oweb help` | Navigateur console |
| `paging` | `paging` | Inspecter les tables de pagination et l'espace d'adressage virtuel. |
| `partitions` | `partitions [list\|--json]` | Afficher les tables de partitions MBR/GPT des disques. |
| `passwd` | `passwd` | Changer le mot de passe du compte utilisateur. |
| `peers` | `peers` | Relations entre pairs du réseau local |
| `ping` | `ping <ipv4\|domain\|gateway\|gw\|self\|localhost>` | Envoyer des requêtes ICMP Echo à un hôte réseau distant. |
| `pkg` | `pkg [status \| list \| info <file.opk> \| verify <file.opk> \| install <file.opk> [--force] \| remove <pkg> \| create <name> <ver> <dest> <src> [desc] \| demo \| test] [--json]` | Gérer les paquets et applications du gestionnaire de paquets. |
| `pkill` | `pkill [-<SIGNAL>] <pattern>` | Envoyer un signal aux tâches noyau correspondant à un motif de nom. |
| `playwav` | `playwav <path.wav> \| --test \| --sine` | Lire un fichier audio au format WAV sur le périphérique de sortie. |
| `poll` | `poll [selftest]` | Inspecter ou tester le multiplexage d'entrées/sorties poll. |
| `power` | `power` | Gérer les profils d'alimentation et la mise en veille. |
| `prlimit` | `prlimit [status\|selftest]` | Inspecter ou ajuster les limites de ressources par processus. |
| `proc` | `proc` | Inspecter les entrées du système de fichiers virtuel /proc. |
| `prompt` | `prompt` | Inspecter et modifier le thème de l'invite du shell. |
| `ps` | `ps [aux\|-ef\|--json]` | Afficher la table complète des processus, workers noyau et démons actifs. |
| `pty` | `pty [status\|list\|create\|close\|write\|read\|termios\|winsize\|test] [--json]` | Allouer et gérer les pseudoterminaux maîtres et esclaves. |
| `pwd` | `pwd [-P]` | Afficher le chemin absolu du répertoire courant. |
| `quota` | `quota` | Afficher les quotas disque et limites d'utilisation. |
| `rawsock` | `rawsock [status\|selftest]` | Inspecter ou tester les sockets bruts L2/L3. |
| `reboot` | `reboot` | Redémarrer proprement le système d'exploitation. |
| `repquota` | `repquota [-a] [-h] [--json]` | Générer un rapport d'utilisation des quotas sur le système. |
| `resources` | `resources` | Afficher les ressources matérielles allouées aux processus. |
| `rm` | `rm <path>` | Supprimer un ou plusieurs fichiers ou répertoires. |
| `rmdir` | `rmdir <path>` | Supprimer un ou plusieurs répertoires vides. |
| `roles` | `roles list` | Inspecter les rôles et permissions RBAC. |
| `route` | `route` | Afficher et gérer la table de routage IP du noyau. |
| `selftest` | `selftest` | Exécuter la suite d'auto-tests intégrée du noyau. |
| `service` | `service status --json`, `service start <name>`, `service stop <name>` | Diagnostics manuels x86-64 sous root avec dns (UDP 10053), httpd (TCP 18080) et sshd (TCP 10022). |
| `setquota` | `setquota [-u\|-g] <id> <bsoft> <bhard> <isoft> <ihard>` | Configurer les quotas de blocs et d'inodes par utilisateur. |
| `sha256sum` | `sha256sum <file>` | Empreinte SHA-256 |
| `sha512sum` | `sha512sum <file>` | Empreinte SHA-512 |
| `share` | `share list [--json]`, `share add <path> [name] [ro]`, `share rm <name>`, `share peer list` | Vérifier les partages et les autorisations des pairs séparément. |
| `shm` | `shm [list\|selftest]` | Inspecter ou gérer les segments de mémoire partagée. |
| `shutdown` | `shutdown` | Arrêter et mettre hors tension le système. |
| `sigmask` | `sigmask [status\|selftest]` | Inspecter ou tester les masques de signaux par tâche. |
| `sort` | `sort [-r] [-n] [-u] <path>` | Trier les lignes d'un fichier texte par ordre alphabétique ou numérique. |
| `sound` | `sound [status [--json] \| beep [freq] [ms] \| play <boot\|alert\|success> \| mute \| pci]` | Tester et contrôler la lecture audio (haut-parleur PC / codec AC97). |
| `source` | `source <script_path>` | Exécuter des commandes depuis un fichier script du shell. |
| `ss` | `ss [-t] [-u] [-l] [-a] [-n] [-p] [--json]` | Inspecter les sockets TCP/UDP actifs et les démons réseau en écoute. |
| `sshd` | `sshd status [--json]`, `sessions`, `start`, `stop`, `test` | Identification SSH-2 sur TCP 10022 uniquement. Port 22 fermé, aucun accès distant. |
| `stat` | `stat <path>` | Afficher les métadonnées détaillées d'un nœud de fichier. |
| `status` | `status` | Afficher l'état opérationnel global du système. |
| `storage` | `storage status [--json]`, `storage watch [--json]`, `storage inventory`, `storage hotplug` | Diagnostic A/B avec watch. Montage automatique désactivé par défaut. Modifications réservées à root. |
| `stress` | `stress [cpu\|mem\|all]` | Lancer des tests de charge CPU, mémoire et ordonnanceur. |
| `su` | `su [username]` | Changer d'identité utilisateur active dans le shell. |
| `swap` | `swap status [--json]`, `swap watch [--json]`, `swap test [--json]`, `swap on ram`, `swap off` | Compression en RAM désactivée au démarrage. Tests et modifications sous root. Arrêt refusé si des pages restent compressées. |
| `sysbench` | `sysbench [cpu \| memory \| vfs \| all]` | Exécuter des bancs d'essai de performances CPU et mémoire. |
| `sysctl` | `sysctl [-a \| <key> \| -w <key>=<value>] [--json]` | Lire ou modifier à chaud les paramètres du noyau (/proc/sys). |
| `sysfuzz` | `sysfuzz [run]` | Exécuter les tests de robustesse (fuzzing) des appels système. |
| `sysinfo` | `sysinfo` | Afficher les métriques matérielles et de charge du noyau. |
| `syslog` | `syslog status [--json]`, `syslog tail [N] [--rfc5424]` | Compteurs publics. Événements réservés à root, même via journalctl. |
| `tail` | `tail [-n <lines>] <path>` | Afficher les dernières lignes d'un fichier. |
| `task` | `task` | Inspecter ou contrôler une tâche spécifique du noyau. |
| `tasks` | `tasks` | Lister les tâches et threads ordonnancés par le noyau. |
| `tcpdump` | `tcpdump [count <n>\|status]` | Capturer et analyser les trames réseau en direct. |
| `threads` | `threads [list\|selftest]` | Inspecter les threads noyau et leurs statistiques d'ordonnancement. |
| `ticks` | `ticks` | Afficher le compteur d'interruptions d'horloge du processeur. |
| `top` | `top` | Suivre les tâches actives |
| `touch` | `touch <path>` | Créer un fichier vide ou mettre à jour son horodatage. |
| `tree` | `tree` | Afficher l'arborescence des répertoires sous forme graphique. |
| `truncate` | `truncate -s <size> <path>` | Tronquer ou étendre la taille d'un fichier. |
| `type` | `type <command...>` | Indiquer si une commande est un alias, une primitive noyau ou un binaire. |
| `uefi` | `uefi` | Informations du démarrage UEFI |
| `umask` | `umask [mode]` | Afficher ou définir le masque de création de fichiers. |
| `umount` | `umount <target>` | Démonter un système de fichiers actif. |
| `uname` | `uname` | Afficher les informations d'architecture et du système d'exploitation. |
| `uniq` | `uniq [-c] [-d] [-u] <path>` | Filtrer ou compter les lignes adjacentes dupliquées d'un fichier. |
| `unixsock` | `unixsock [status\|selftest]` | Inspecter ou tester les sockets locaux AF_UNIX. |
| `unset` | `unset <NAME>...` | Supprimer une variable d'environnement active. |
| `uptime` | `uptime` | Afficher la durée de fonctionnement du système depuis le boot. |
| `usb` | `usb [status \| lsusb \| ports \| test] [--json]` | Énumérer les périphériques USB et contrôleurs xHCI. |
| `user` | `user` | Afficher l'identifiant et les détails de l'utilisateur courant. |
| `users` | `users list` | Gérer les comptes utilisateurs et lister les identités. |
| `version` | `version` | Afficher la version et les informations de compilation d'OrbitOne. |
| `vfat` | `vfat [status \| test \| format <dev> [label] \| ls [path]] [--json]` | Monter et inspecter les systèmes de fichiers FAT16/FAT32. |
| `virtnet` | `virtnet [status \| test \| ping6 <ipv6>] [--json]` | Inspecter et tester l'interface réseau VirtIO-Net. |
| `wai` | `wai` | Afficher le statut et les privilèges de l'utilisateur connecté. |
| `wasm` | `wasm [status \| test \| demo \| info <file.wasm> \| run <file.wasm> [func] [arg]] [--json]` | Exécuter des binaires et modules WebAssembly dans le noyau. |
| `watch` | `watch [-n <sec>] [-c <count>] <command>` | Exécuter périodiquement une commande et afficher son résultat. |
| `wc` | `wc [-l] [-w] [-c] <path>` | Compter les lignes, mots et octets d'un fichier. |
| `web` | `web test` | Client de test des routes locales |
| `which` | `which free` | Rechercher une commande |
| `who` | `who [--json]` | Afficher les sessions utilisateurs actives et les demandes de connexion LAN en attente. |
| `wifi` | `wifi status` | État du contrôleur et balises reçues. Association matérielle à qualifier |
| `wlan` | `wlan status [--json]` | Afficher les interfaces Wi-Fi et les réseaux détectés. |
| `wm` | `wm status`, `wm probe [--json]`, `wm start [res]`, `wm stop`, `wm list` | Fenêtres de Glass. Avec probe, root teste la mosaïque sur trois fenêtres hors écran. |
| `write` | `write <path> <content>` | Écrire du texte dans un fichier en écrasant son contenu. |
| `xxd` | `xxd <file>` | Afficher un vidage hexadécimal et ASCII d'un fichier. |

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](../../GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.
