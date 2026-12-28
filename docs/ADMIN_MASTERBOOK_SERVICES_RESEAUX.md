> **Langue :** **Français** | [English](en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md)

# OrbitOne OS — MasterBook Administrateur Systèmes & Réseaux

Dans un réseau de laboratoire, vérifier `config check` puis `service status --json`. Un fichier absent dans `/sbin` produit un échec. Le superviseur peut relancer trois fois un service interrompu. Seul `/bin/init` est éligible au lancement privilégié automatique. L’état du processus ne remplace pas une requête depuis un second poste.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

> **Public cible** : Administrateurs systèmes, ingénieurs réseaux, architectes infrastructure et équipes DevSecOps.
> **Objectif** : Maîtriser de bout en bout l'installation, le déploiement, la configuration déclarative, la sécurisation Zero-Trust et le dépannage de tous les services réseau d'OrbitOne OS (`DNS`, `DHCP`, `Samba/SMB2` jusqu'à l'architecture `Primary Domain Controller (PDC / AD DC)`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`).

---

## Table des matières

1. [Fondations d'Architecture Serveur & Modèle Déclaratif](#1-fondations-darchitecture-serveur--modèle-déclaratif)
2. [Installation, Profil Serveur & Persistance Réseau](#2-installation-profil-serveur--persistance-réseau)
3. [Service DNS (`[dns]`) — Résolution Locale & Cache Récursif](#3-service-dns-dns--résolution-locale--cache-récursif)
4. [Service DHCP (`[dhcp]`) — Client & Serveur IPv4](#4-service-dhcp-dhcp--client--serveur-ipv4)
5. [Samba & SMB2 (`[samba]`) — Du Partage Sécurisé au Primary Domain Controller (PDC)](#5-samba--smb2-samba--du-partage-sécurisé-au-primary-domain-controller-pdc)
6. [Service HTTP / HTTPS (`[httpd]`) — Serveur Web & TLS](#6-service-http--https-httpd--serveur-web--tls)
7. [Service SSH (`[sshd]`) — Administration Distante Sécurisée](#7-service-ssh-sshd--administration-distante-sécurisée)
8. [Service NTP (`[ntpd]`) — Synchronisation Horaire Critique](#8-service-ntp-ntpd--synchronisation-horaire-critique)
9. [Service NFSv3 (`[nfsd]`) — Exports POSIX Haute Performance](#9-service-nfsv3-nfsd--exports-posix-haute-performance)
10. [Sécurité Zero-Trust LAN (`share peer`), OrbitGuard & Diagnostics](#10-sécurité-zero-trust-lan-share-peer-orbitguard--diagnostics)
11. [Patron Complet d'Infrastructure (`/etc/services.conf` de laboratoire)](#11-patron-complet-dinfrastructure-etcservicesconf-de-laboratoire)

---

## 1. Fondations d'Architecture Serveur & Modèle Déclaratif

Contrairement aux systèmes UNIX/Linux traditionnels où chaque démon impose son propre format et son propre emplacement (`/etc/named.conf`, `/etc/dhcp/dhcpd.conf`, `/etc/samba/smb.conf`, `/etc/ssh/sshd_config`, `/etc/exports`, `/etc/ntp.conf`), OrbitOne OS centralise les **7 services réseau majeurs** dans un fichier unique et atomique :

- **Fichier maître** : `/etc/services.conf`
- **Supervision** : `InitSupervisor` (`PID 1`) + isolation Ring 3
- **Isolation de panne par service** : si un service contient une erreur de syntaxe ou de logique (par exemple une plage DHCP inversée `pool_start > pool_end`), **seul ce service est isolé**. Les 6 autres services démarrent ou se rechargent normalement.

### Cycle de vie d'administration (`config`)

```text
  Édition de /etc/services.conf
               │
               ▼
         config check        ──► Validation syntaxique & sémantique sans impact prod
               │
               ▼
         config apply        ──► Rechargement à chaud atomique + rapport X/7 sains
               │
               ▼
         config status       ──► État temps réel des 7 services (option --json)
               │
               ▼
         config test         ──► Suite d'auto-tests d'intégration en mémoire
```

Commandes utiles :

```sh
config cat            # Affiche le contenu actuel de /etc/services.conf
config check          # Vérifie la validité avant application
config apply          # Applique à chaud sans redémarrer la machine
config status         # Vue synthétique (alias: services status)
config test           # Exécute les auto-tests de validation du noyau
config reset          # Restaure la configuration par défaut saine
```

---

## 2. Installation, Profil Serveur & Persistance Réseau

### 2.1 Basculer en profil Serveur pur

OrbitOne OS repose sur un **noyau unique** partagé entre le mode station graphique (`Glass`) et le mode serveur (`Server`). Sur un serveur dédié (rack, VM ou passerelle réseau), activez le profil `Server` pour économiser la mémoire framebuffer et dédier le CPU aux services réseau :

```sh
profile server        # Bascule vers le profil Server (persiste dans /etc/profile.conf)
profile status        # Vérifie le profil actif
```

### 2.2 Persistance Disque / USB & Auto-persistance Réseau Zero-Trust

Lorsqu'OrbitOne OS est installé sur disque (`NVMe`/`AHCI`) ou clé USB persistante :
1. **Changement de mot de passe initial** : sécurise l'accès administrateur et active le login direct au redémarrage suivant.
2. **Branchement câble Ethernet ou connexion Wi-Fi** :
   - Les paramètres IPv4/interface sont persistés automatiquement dans `/etc/network.conf` et `/etc/wifi.conf`.
   - Les approbations de pairs LAN (`share peer`) sont enregistrées dans `/etc/peers.conf`.
   - Le principe **Zero-Trust** reste actif par défaut : aucun partage réseau n'est exposé en écriture sans approbation explicite de l'administrateur.

---

## 3. Service DNS (`[dns]`) — Résolution Locale & Cache Récursif

Le service DNS d'OrbitOne gère à la fois la résolution cliente (vers des résolveurs amont) et, lorsque `server_enabled = true`, un serveur/proxy DNS local sur UDP `53`.

### 3.1 Directives exactes de `[dns]`

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `nameserver` | IPv4 (`1.1.1.1`) | Serveur DNS primaire amont |
| `fallback` | IPv4 (optionnel, ex. `8.8.8.8`) | Serveur DNS secondaire de secours |
| `local_zone` | Chaîne (`orbitone.local`) | Domaine DNS local (alias accepté : `domain`) |
| `cache_ttl` | Entier u32 (`300`) | Durée de vie du cache DNS en secondes |
| `server_enabled` | Booléen (`false` / `true`) | Active le démon DNS local (`named`) |
| `server_port` | Port u16 (`53`) | Port d'écoute du serveur DNS local |
| `auto_ptr` | Booléen (`true`) | Génère automatiquement les enregistrements inversés `PTR` (`*.in-addr.arpa`) pour chaque `record` `A` |
| `record` | `<nom> <ipv4> [ttl]` (répétable) | Ajoute un hôte en zone directe `A` (alias : `host`) ; les noms courts sont qualifiés avec `local_zone` |
| `ptr` | `<ip\|in-addr.arpa> <nom> [ttl]` (répétable) | Surcharge `PTR` explicite en zone inversée (accepte une IPv4 directe sans inversion manuelle) |

### 3.2 Exemple de configuration serveur DNS interne (zones directe & inversée)

```ini
[dns]
nameserver = 10.0.0.2
fallback = 1.1.1.1
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53
auto_ptr = true
record = nas 192.168.10.20 600
record = app.corp.orbitone.local 192.168.10.30 1200
ptr = 192.168.10.30 custom-app.corp.orbitone.local 900
```

### 3.3 Vérification, gestion à chaud et diagnostic DNS

```sh
config check
config apply
nslookup corp.orbitone.local
named status          # Statistiques du démon DNS
named zone            # Liste les zones directe (A) et inversée (PTR)
named add srv1 192.168.10.40 3600   # Ajoute A + PTR auto
named ptr 192.168.10.50 gw2         # Ajoute un PTR explicite
named test            # Auto-test RFC 1035 (direct A + inversé PTR)
```

---

## 4. Service DHCP (`[dhcp]`) — Client & Serveur IPv4

Le module `[dhcp]` fonctionne soit en **client** (récupération automatique d'un bail sur `eth0`), soit en **serveur** (attribution d'adresses IPv4 aux postes du LAN), soit désactivé (`off`).

### 4.1 Directives exactes de `[dhcp]`

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `mode` | `client` \| `server` \| `off` | Mode opératoire du service DHCP |
| `interface` | Chaîne (`eth0`) | Interface réseau liée au service |
| `server_ip` | IPv4 | Adresse IP du serveur DHCP (en mode `server`) |
| `netmask` | IPv4 (`255.255.255.0`) | Masque de sous-réseau distribué |
| `gateway` | IPv4 | Passerelle par défaut distribuée aux clients |
| `dns_server` | IPv4 | Serveur DNS distribué aux clients |
| `pool_start` | IPv4 | Première adresse du pool d'attribution |
| `pool_end` | IPv4 | Dernière adresse du pool d'attribution |
| `lease_time` | Entier (`86400`) | Durée du bail en secondes (24h par défaut) |

> [!WARNING]
> Le validateur `config check` bloque automatiquement les configurations incohérentes comme `pool_start > pool_end` tout en isolant uniquement `[dhcp]`.

### 4.2 Exemple de serveur DHCP d'entreprise

```ini
[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.100
pool_end = 192.168.10.200
lease_time = 86400
```

### 4.3 Inspection DHCP

```sh
dhcp status           # État du client/service DHCP
dhcpd leases          # Table des baux IPv4 actifs distribués
```

---

## 5. Samba & SMB2 (`[samba]`) — Du Partage Sécurisé au Primary Domain Controller (PDC)

Cette section couvre deux niveaux complémentaires :
1. Le service SMB2 intégré nécessite une recette sur un réseau isolé.
2. **La MasterClass d'architecture et de déploiement Samba Primary Domain Controller (PDC / Active Directory DC)** pour les administrateurs gérant un domaine complet d'entreprise.

> [!IMPORTANT]
> **Démons réseau PDC natifs OrbitOne OS** : Lorsque `[samba]` est configuré avec `domain_role = pdc` et `realm = <REALM>`, OrbitOne OS active nativement les démons suivants sous contrôle **Zero-Trust LAN (`PEER_AUTH`)** :
> - **MS-SMB2 (TCP `445`)** : serveur de fichiers compatible Windows 10/11, macOS Finder (`SMB1 -> SMB2` `0x02FF`, `SessionFlags` dynamique, éviction FIFO `64` sessions) et Linux (`mount.cifs` / `smbclient`) + provisionnement d'annuaire (`Administrator` RID `500`, utilisateurs/ordinateurs RID `1000+`).
> - **SSH-2 (TCP `22`) & FTP (TCP `21` bloqué)** : `PeerAuth` protège l'accès SSH (`TCP RST+ACK` + alerte console tant que l'IP n'est pas approuvée) et bloque le FTP en clair (`530 FTP cleartext disabled`).
> - **Kerberos v5 KDC (UDP/TCP `88`)** : `AS-REQ`/`AS-REP` (TGT `krbtgt`), `TGS-REQ`/`TGS-REP` (tickets de service scellés ChaCha20-Poly1305) et `KRB-ERROR`.
> - **LDAPv3 (TCP `389`)** : `BindRequest`, `RootDSE` Active Directory (`defaultNamingContext`, `supportedLDAPVersion=3`, `supportedSASLMechanisms=GSS-SPNEGO, GSSAPI`) et recherche d'annuaire.
> - **DCE/RPC 5.0 (TCP `135` / `IPC$`)** : `EPM`, `SAMR` (`SamrCreateUser2InDomain`), `NETLOGON` (`NetrGetDCName`, `NetrServerAuthenticate3`, `NetrLogonSamLogonEx`) et `LSARPC`.
>
> **Gestion CLI du PDC :**
> ```sh
> share pdc status                          # État du domaine et compteurs KDC / LDAP / DCE-RPC
> share pdc adduser alice 'PassAlice!2026'  # Provisionne un utilisateur du domaine
> share pdc addpc WIN11-PC01$ 'Secret!2026' # Provisionne un compte machine
> ```
> Consultez également le **[Guide Pratique de Test depuis Windows 10/11](WINDOWS_CLIENT_TESTING_GUIDE.md)** pour la procédure complète côté PowerShell, SMB2, `httpd` et jonction au domaine PDC.

---

### 5.1 Configuration native Samba / SMB2 sur OrbitOne OS

#### Directives `[samba]` (alias `[smb]`)

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `enabled` | Booléen (`true`/`false`) | Active ou désactive le serveur SMB2 (TCP `445`) |
| `workgroup` | Chaîne (`WORKGROUP`) | Nom du groupe de travail ou du domaine NetBIOS |
| `netbios_name` | Chaîne (`ORBITONE`) | Nom NetBIOS de la machine sur le réseau |
| `server_string` | Chaîne | Description diffusée aux clients Windows/macOS/Linux |
| `domain_role` | `workgroup` \| `member` \| `pdc` | Rôle Samba dans le domaine (alias : `role`, accepte aussi `dc`/`ad_dc`) |
| `realm` | Chaîne (ex. `CORP.ORBITONE.LOCAL`) | Royaume Kerberos/DNS (obligatoire si `domain_role = pdc`) |

#### Directives de partages `[samba.share.<nom>]` (alias `[share.<nom>]`)

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `path` | Chemin VFS | Répertoire exposé (ex. `/srv/samba/public`) |
| `read_only` | Booléen (`false`) | `true` = lecture seule, `false` = lecture/écriture (alias `readonly`) |
| `guest_ok` | Booléen (`true`) | Autorise l'accès invité (alias `public`) |
| `comment` | Chaîne | Libellé descriptif du partage |

#### Exemple complet sur OrbitOne OS

```ini
[samba]
enabled = true
workgroup = CORP
netbios_name = ORBIT-FS01
server_string = OrbitOne Enterprise File Server

[samba.share.public]
path = /srv/public
read_only = true
guest_ok = true
comment = Documents publics entreprise

[samba.share.projets]
path = /srv/projets
read_only = false
guest_ok = false
comment = Partage collaboratif equipe ingenierie
```

Validation et vérification :

```sh
mkdir -p /srv/public /srv/projets
config check
config apply
share list
```

---

### 5.2 MasterClass : Configurer Samba en Primary Domain Controller (PDC / AD DC)

Un **Primary Domain Controller (PDC)** centralise l'authentification des utilisateurs, des machines, les politiques de sécurité et les partages à l'échelle d'un domaine (ex. `CORP.LOCAL`).

#### A. Évolution historique : NT4 PDC vs Active Directory DC (Samba 4+)

| Critère | Samba NT4 PDC (historique) | Samba 4+ Active Directory DC (recommandé) |
| :--- | :--- | :--- |
| **Protocole d'authentification** | NTLM / Netlogon RPC | **Kerberos v5** + NTLMv2 |
| **Annuaire** | Base locale `tdbsam` / OpenLDAP | **LDAPv3 intégré** (LDB) compatible AD |
| **DNS** | WINS / NetBIOS | **DNS dynamique avec enregistrements SRV** |
| **Stratégies de groupe** | `NTConfig.pol` | **GPO (Group Policy Objects) dans `SYSVOL`** |
| **Compatibilité Windows 10/11** | Dépréciée (nécessite contournements registre) | **À vérifier par client** |

#### B. Les 5 rôles FSMO d'un contrôleur de domaine

Lorsqu'on déploie le premier PDC (AD DC), il détient par défaut les **5 rôles FSMO** (*Flexible Single Master Operations*) :
1. **Schema Master** : régit la structure des objets et attributs de l'annuaire.
2. **Domain Naming Master** : contrôle l'ajout ou la suppression de domaines dans la forêt.
3. **RID Master** : alloue des plages d'identifiants uniques (`RID`) aux contrôleurs pour créer comptes et groupes sans collision.
4. **PDC Emulator** : référence absolue pour les changements de mot de passe, le verrouillage de comptes et la synchronisation horaire (`NTP`) du domaine.
5. **Infrastructure Master** : met à jour les références inter-domaines.

#### C. Prérequis réseau obligatoires avant promotion PDC

1. **IP statique obligatoire** sur le PDC (jamais de bail DHCP dynamique sur un contrôleur de domaine).
2. **Synchronisation horaire NTP stricte** : Kerberos rejette tout ticket si l'écart d'horloge dépasse **5 minutes (300 s)** entre le client et le PDC.
3. **DNS faisant autorité sur la zone du domaine** : les clients doivent résoudre le domaine via le PDC (ou un DNS forwardant la zone AD vers le PDC).

Enregistrements DNS SRV critiques pour un domaine `corp.orbitone.local` :

```text
_ldap._tcp.corp.orbitone.local.        SRV  0 100 389  dc01.corp.orbitone.local.
_kerberos._tcp.corp.orbitone.local.    SRV  0 100 88   dc01.corp.orbitone.local.
_kerberos._udp.corp.orbitone.local.    SRV  0 100 88   dc01.corp.orbitone.local.
_kpasswd._tcp.corp.orbitone.local.     SRV  0 100 464  dc01.corp.orbitone.local.
_gc._tcp.corp.orbitone.local.          SRV  0 100 3268 dc01.corp.orbitone.local.
```

#### D. Procédure complète de déploiement Samba AD DC (Référence Linux/Samba 4)

##### Étape 1 — Nettoyer toute configuration Samba existante et provisionner le domaine

```sh
# Sauvegarde / nettoyage initial
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak

# Provisionnement interactif ou scripté du Primary Domain Controller
samba-tool domain provision \
  --use-rfc2307 \
  --realm=CORP.ORBITONE.LOCAL \
  --domain=CORP \
  --server-role=dc \
  --dns-backend=SAMBA_INTERNAL \
  --adminpass='MotDePasseComplexe!2026'
```

##### Étape 2 — Configurer Kerberos (`/etc/krb5.conf`)

```ini
[libdefaults]
    default_realm = CORP.ORBITONE.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = true
```

##### Étape 3 — Exemple de `/etc/samba/smb.conf` durci pour un PDC / AD DC

```ini
[global]
    netbios name = DC01
    realm = CORP.ORBITONE.LOCAL
    server role = active directory domain controller
    workgroup = CORP
    dns forwarder = 1.1.1.1

    # Durcissement sécurité moderne
    server min protocol = SMB2_10
    client min protocol = SMB2_10
    smb encrypt = desired
    ntlm auth = disabled
    ldap server require strong auth = yes

[netlogon]
    path = /var/lib/samba/sysvol/corp.orbitone.local/scripts
    read only = No

[sysvol]
    path = /var/lib/samba/sysvol
    read only = No
```

##### Étape 4 — Démarrage et validation du PDC

```sh
systemctl unmask samba-ad-dc
systemctl enable --now samba-ad-dc

# Vérification Kerberos, LDAP, DNS et SMB
kinit administrator@CORP.ORBITONE.LOCAL
klist
smbclient -L localhost -N
host -t SRV _ldap._tcp.corp.orbitone.local
host -t SRV _kerberos._tcp.corp.orbitone.local
samba-tool fsmo show
```

##### Étape 5 — Création d'utilisateurs, groupes et jonction de postes

```sh
# Créer un groupe et un utilisateur du domaine
samba-tool group add Ingenieurs
samba-tool user create alice 'PassAlice!2026' --given-name=Alice --surname=Martin
samba-tool group addmembers Ingenieurs alice

# Ajouter un serveur de fichiers OrbitOne OS comme membre du workgroup/domaine
# Dans /etc/services.conf d'OrbitOne OS :
#   [samba]
#   enabled = true
#   workgroup = CORP
#   netbios_name = ORBIT-FS01
```

---

## 6. Service HTTP / HTTPS (`[httpd]`) — Serveur Web & TLS

Le service `[httpd]` fournit un serveur web intégré capable d'écouter en HTTP clair (par défaut `8080`) et en HTTPS/TLS (par défaut `8443`).

### 6.1 Directives exactes de `[httpd]` (alias `[http]`)

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `enabled` | Booléen (`true`/`false`) | Active ou désactive le serveur web |
| `port` | Port u16 (`8080`) | Port HTTP |
| `tls_enabled` | Booléen (`true`/`false`) | Active le listener HTTPS/TLS |
| `tls_port` | Port u16 (`8443`) | Port HTTPS/TLS |

### 6.2 Exemple de configuration

```ini
[httpd]
enabled = true
port = 80
tls_enabled = true
tls_port = 443
```

> [!TIP]
> **Hébergement Web Zero-Trust (`/var/www`) :** `httpd` est désactivé par défaut (`enabled = false`). Lorsqu'il est activé, `/` et `/index.html` servent exclusivement `/var/www/index.html` (ou répondent `404` neutre si aucun site n'est déployé). Le tableau de bord système (`/_orbit/dashboard`) et les routes `/api/*` sont **protégés par défaut (`401 Unauthorized`)** et exigent un jeton d'administration (`Authorization: Bearer <token>` ou `X-Orbit-Token: <token>`). Les types MIME standards (`.html`, `.css`, `.js`, `.json`, `.svg`, `.png`, `.ico`, `.woff2`) et les en-têtes défensifs (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: no-referrer`) sont appliqués automatiquement.

### 6.3 Déployer votre site HTML et gérer le jeton d'administration

```sh
mkdir -p /var/www
# Déposez votre fichier /var/www/index.html (et vos .css/.js/.png sous /var/www/)
config check
config apply
httpd token generate   # Génère et persiste /etc/httpd.token (0600)
httpd
```

Commandes de gestion du jeton Zero-Trust (`root` requis) :
```sh
httpd token show               # Affiche le jeton actif
httpd token generate           # Génère un jeton aléatoire 128-bit
httpd token set <secret12+>    # Définit un jeton personnalisé (>= 12 caractères)
httpd token clear              # Révoque le jeton et supprime /etc/httpd.token
```

---

## 7. Service SSH (`[sshd]`) — Administration Distante Sécurisée

Le service `[sshd]` expose l'accès shell distant chiffré sur le port TCP `22` (ou un port personnalisé).

### 7.1 Directives exactes de `[sshd]` (alias `[ssh]`)

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `enabled` | Booléen (`true`/`false`) | Active ou désactive le démon SSH |
| `port` | Port u16 (`22`) | Port d'écoute TCP SSH |

### 7.2 Exemple et durcissement administrateur

```ini
[sshd]
enabled = true
port = 2222
```

Bonnes pratiques :
- **Pile cryptographique OpenSSH native** : échange de clés `curve25519-sha256`, clé d'hôte `ssh-ed25519` (`/home/root/.ssh_host_ed25519_key`), chiffrement authentifié `chacha20-poly1305@openssh.com`, authentification `password` vérifiée via `auth::verify_password()` et shell distant raccordé à l'interpréteur du noyau.
- **Autoriser le poste client (Zero-Trust LAN)** : avant `ssh root@<ip_orbitone>`, autorisez l'IP du poste client sur OrbitOne (`peers allow <IP_CLIENT> rw`), sinon le noyau rejette le `SYN` avec un `TCP RST`.
- Changer le port par défaut (`2222` au lieu de `22`) sur les serveurs exposés réduit drastiquement le bruit de scan automatisé.
- Valider systématiquement avec `config check` avant `config apply` pour ne jamais perdre l'accès distant lors d'une reconfiguration.

---

## 8. Service NTP (`[ntpd]`) — Synchronisation Horaire Critique

Une horloge système exacte est indispensable pour la validation des certificats TLS, la cohérence des journaux d'audit et l'authentification Kerberos d'un domaine PDC.

### 8.1 Directives exactes de `[ntpd]` (alias `[ntp]`)

| Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- |
| `enabled` | Booléen (`true`/`false`) | Active ou désactive le client/service NTP |
| `upstream` | IPv4 | Serveur NTP amont (alias accepté : `server`) |
| `poll_interval` | Entier u8 (`6`) | Intervalle d'interrogation (exposant de polling `2^n` secondes, ex. `6` = 64s) |

### 8.2 Exemple et vérification

```ini
[ntpd]
enabled = true
upstream = 192.168.10.1
poll_interval = 6
```

```sh
ntp status            # Vérifie l'état de synchronisation NTP
```

---

## 9. Service NFSv3 (`[nfsd]`) — Exports POSIX Haute Performance

Le service `[nfsd]` permet d'exporter des arborescences VFS vers d'autres systèmes UNIX/Linux/OrbitOne via le port `2049`.

### 9.1 Directives exactes de `[nfsd]` (alias `[nfs]`) et `[nfsd.export.<nom>]`

| Section | Clé INI | Type / Défaut | Description |
| :--- | :--- | :--- | :--- |
| `[nfsd]` | `enabled` | Booléen (`false`/`true`) | Active ou désactive le démon NFS |
| `[nfsd]` | `port` | Port u16 (`2049`) | Port d'écoute NFS |
| `[nfsd.export.<nom>]` | `path` | Chemin VFS | Répertoire exporté (alias section : `[nfs.export.<nom>]`) |
| `[nfsd.export.<nom>]` | `read_only` | Booléen (`false`) | `true` = lecture seule, `false` = lecture/écriture (alias `readonly`) |

### 9.2 Exemple de configuration NFS

```ini
[nfsd]
enabled = true
port = 2049

[nfsd.export.backups]
path = /srv/backups
read_only = false

[nfsd.export.isos]
path = /srv/isos
read_only = true
```

---

## 10. Sécurité Zero-Trust LAN (`share peer`), OrbitGuard & Diagnostics

### 10.1 Contrôle d'accès Zero-Trust LAN pour les partages réseau

Sur OrbitOne OS, activer `[samba]` ou `[nfsd]` ne suffit pas à exposer aveuglément vos données en écriture : chaque machine cliente du LAN est soumise à la politique **Zero-Trust LAN (`PEER_AUTH`)**.

```sh
share peer list                       # Liste les pairs en attente et les règles actives
share peer allow 192.168.10.50 ro     # Autorise en lecture seule
share peer allow 192.168.10.51 rw 3600 # Autorise en lecture/écriture pendant 1 heure
share peer allow 192.168.10.10 full   # Accès complet (admin)
share peer deny 192.168.10.99         # Bloque explicitement une machine
share peer revoke 192.168.10.51       # Révoque immédiatement une autorisation
```

Pour plus de détails sur le mécanisme complet de persistance et d'approbation, consultez [LAN_ZERO_TRUST_PEER_AUTH.md](LAN_ZERO_TRUST_PEER_AUTH.md).

### 10.2 Protection matérielle & périphériques (`OrbitGuard`)

```sh
devices               # Liste les périphériques détectés et leur statut de confiance
```

### 10.3 Boîte à outils de dépannage administrateur

| Besoin | Commande OrbitOne | Objectif |
| :--- | :--- | :--- |
| État des 7 services | `config status` | Vérifie quels services sont sains (`X/7`) ou isolés |
| Validation préventive | `config check` | Repère ligne et clé exacte d'une erreur INI |
| Sockets ouverts | `ss` ou `netstat` | Contrôle l'écoute des ports `22`, `53`, `67`, `80`, `443`, `445`, `2049` |
| Connectivité & routage | `ping <ip>` / `route` | Vérifie la joignabilité de la passerelle et des pairs |
| Capture réseau | `tcpdump -i eth0` | Inspecte les trames ARP, DHCP, DNS ou SMB2 |
| Santé noyau | `health` / `dmesg` | Vérifie les alertes matérielles, mémoire et `InitSupervisor` |

---

## 11. Patron Complet d'Infrastructure (`/etc/services.conf` de laboratoire)

Voici un fichier `/etc/services.conf` prêt pour un serveur d'infrastructure tout-en-un OrbitOne OS (passerelle DNS/DHCP interne + serveur de fichiers SMB2 & NFS + Web HTTPS + SSH + NTP) :

```ini
# ====================================================================
# OrbitOne OS - Configuration Lab Infrastructure
# ====================================================================

[dns]
nameserver = 1.1.1.1
fallback = 9.9.9.9
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53

[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.100
pool_end = 192.168.10.220
lease_time = 86400

[samba]
enabled = true
workgroup = CORP
netbios_name = ORBIT-SRV01
server_string = OrbitOne Enterprise Server

[samba.share.public]
path = /srv/public
read_only = true
guest_ok = true
comment = Ressources publiques lecture seule

[samba.share.equipe]
path = /srv/equipe
read_only = false
guest_ok = false
comment = Espace collaboratif Zero-Trust

[httpd]
enabled = true
port = 8080
tls_enabled = true
tls_port = 8443

[sshd]
enabled = true
port = 22

[ntpd]
enabled = true
upstream = 216.239.35.0
poll_interval = 6

[nfsd]
enabled = true
port = 2049

[nfsd.export.backups]
path = /srv/backups
read_only = false
```

Déploiement en 3 commandes :

```sh
config check
config apply
config status
```

---

## 12. Mises à Jour Système Non-Destructives (`install update` & `install upgrade`)

Pour maintenir un serveur OrbitOne en laboratoire sans jamais reformater ni écraser `/etc/services.conf`, `/home`, `/var` ou la partition `Data` :

- **Correctifs système (`install update`)** :
  ```sh
  install update 0                  # Simulation (dry-run) par défaut
  install update 0 --confirm        # Met à jour ESP (BOOTX64.EFI, KERNEL.ELF + .BAK) et /etc/os-release
  ```
  *Ne modifie jamais `/etc/services.conf`, les comptes ni les données.*

- **Montées de version majeures noyau + services (`install upgrade`)** :
  ```sh
  install upgrade 0                 # Simulation A/B + aperçu du merge additif services.conf
  install upgrade 0 --confirm       # Déploie sur le slot passif (A↔B), sauvegarde services.conf.bak, merge additif + bascule ORBITONE.CFG/LIMINE.CFG
  ```
  *Préserve 100 % de vos valeurs dans `/etc/services.conf` (ajout uniquement des nouvelles clés par défaut après validation) et garde l'ancien slot intact pour `install slot rollback`.*

---

## 13. Durcissement Zero-Trust & Réseau (Audit Décembre 2026)

Les démons et la pile réseau appliquent désormais des contrôles stricts par défaut :

- **SSH (`sshd`, port 22)** : machine d'états stricte (`KeysEstablished` → `Authenticated` → `ChannelOpen`), authentification via `AUTH_MANAGER::authenticate()` avec verrouillage **`faillock`** actif, validation de séquence TCP (`client_next_seq` / `server_seq`), ISN aléatoire et `line_buf` borné à 4096 octets.
- **SMB2 (`smb2`, port 445)** : sessions structurées (`Smb2Session`), rejet de tout blob non-NTLMSSP (`STATUS_LOGON_FAILURE`), exigence d'un `NtChallengeResponse` valide (≥ 24 octets) pour tout compte non-invité, et confinement des sessions `guest` (refusées hors `IPC$` ou partages `guest_ok`, et forcées en lecture seule).
- **HTTP / WebDAV (`httpd`, ports 80/8080/443)** : jeton administrateur (`X-Orbit-Token` ou `Authorization: Bearer`) **obligatoire** pour `POST`, `PUT`, `MKCOL`, `DELETE` et `PROPFIND` en plus de `/_orbit/dashboard` et `/api/*`, avec échappement HTML/JSON systématique.
- **NFSv3 (`nfsd`, port 2049)** : `/etc` n'est **plus** exporté par défaut (seul `/tmp/share` en lecture seule est exposé), afin d'empêcher toute lecture distante de `/etc/httpd.token` ou `/etc/orbit_peers.conf`.
- **`peer_auth` & `sudoers`** : rejet des paquets usurpant `127.0.0.0/8` ou `0.0.0.0` sur NIC physique, application du mode `ReadOnly` même aux pairs `OrbitOne`, et application stricte de `/etc/sudoers` aux rôles intermédiaires (seul `UID 0` contourne `sudoers`).
- **Stabilité protocole** : protection anti-panic sur option DHCP 53 vide (`dhcpd`) et réponses DNS > 512 octets (bit `TC=1` dans `dns_server`).
