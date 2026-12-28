> **Langue :** **Français** | [English](en/services-configuration-guide.md)

# Guide Premium d'Administration & Configuration des Services Réseau OrbitOne

Le serveur HTTP intégré sert des fichiers à `/`. Le tableau de bord `/_orbit/dashboard` et les API d’administration requièrent un jeton. Un accès anonyme au tableau de bord doit renvoyer 401. Le paquet expérimental `httpd.opk` expose séparément `GET /health` sur le port 18080, sans TLS ni authentification. L’isoler du réseau de production.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)
## DNS, DHCP & Samba (SMB2/3) : Architecture Déclarative, Validation & Exploitation

---

> **Niveau :** Administrateur Système & Ingénieur Réseau Kernel
> **Composants :** `/etc/services.conf` · Commande `config` (`services`, `netconf`) · VFS Kernel Engine
> **Nouveau (7 services + Samba PDC) :** Consultez le **[MasterBook Administrateur Systèmes & Réseaux](ADMIN_MASTERBOOK_SERVICES_RESEAUX.md)** pour la référence complète à jour (`DNS`, `DHCP`, `Samba / PDC`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`, Zero-Trust LAN & `OrbitGuard`).

---

## Sommaire

1. [Périmètre de configuration](#1-périmètre-de-configuration)
2. [Architecture Kernel, Isolation de Panne & Machine d'États Déclarative](#2-architecture-kernel-isolation-de-panne--machine-détats-déclarative)
3. [Spécification Exhaustive de `/etc/services.conf`](#3-spécification-exhaustive-de-etcservicesconf)
   - [3.1 Section `[dns]` : Résolveur, Cache TTL & Serveur RFC 1035](#31-section-dns--résolveur-cache-ttl--serveur-rfc-1035)
   - [3.2 Section `[dhcp]` : Client DORA & Serveur d'Attribution RFC 2131/2132](#32-section-dhcp--client-dora--serveur-dattribution-rfc-21312132)
   - [3.3 Section `[samba]` : Serveur de Fichiers SMB2/3 & Partages Dynamiques](#33-section-samba--serveur-de-fichiers-smb23--partages-dynamiques)
4. [Manuel Opérationnel de la Commande Shell `config`](#4-manuel-opérationnel-de-la-commande-shell-config)
5. [Recettes & Profils de Déploiement Prêts à l'Emploi](#5-recettes--profils-de-déploiement-prêts-à-lemploi)
   - [Profil A : Passerelle d'Infrastructure Complète (PME / Datacenter)](#profil-a--passerelle-dinfrastructure-complète-pme--datacenter)
   - [Profil B : Nœud Client Léger / Station de Travail](#profil-b--nœud-client-léger--station-de-travail)
   - [Profil C : Serveur NAS / Fichiers Haute Intégrité (Partages RO/RW)](#profil-c--serveur-nas--fichiers-haute-intégrité-partages-rorw)
   - [Profil D : Résolveur DNS Privé & Cache DNS d'Entreprise](#profil-d--résolveur-dns-privé--cache-dns-dentreprise)
6. [Matrice de Dépannage, Diagnostics & Télémétrie Associée](#6-matrice-de-dépannage-diagnostics--télémétrie-associée)
7. [Recette](#7-recette)

---

## 1. Périmètre de configuration

Sauvegarder `/etc/services.conf`, relever `config status --json` et vérifier le fichier proposé avant application. Tester un service à la fois.

## 2. Architecture Kernel, Isolation de Panne & Machine d'États Déclarative

Le diagramme suivant détaille le cycle de vie d'une configuration réseau et le mécanisme d'**Isolation de Panne par Service** dans OrbitOne :

```mermaid
flowchart TD
    A["Édition Fichier\n(/etc/services.conf)"] --> B["Analyse Tolérante par Domaine\n(ServicesConfig::parse_tolerant)"]
    B -->|7/7 Services Sains| C["Application Complète\n(7/7 Services Démarrés / Mis à Jour)"]
    B -->|1 Service en Erreur + 6 Sains| ISO["Isolation de Panne par Service\n(apply_isolated_from_str)"]
    ISO --> OK6["✔ Les 6 Services Sains\ns'appliquent et démarrent normalement"]
    ISO --> KEEP1["🛡 Le Service en Erreur est Isolé\n(Conservé sur sa dernière config saine + Alerte dans config status)"]
    C & OK6 --> TEST["Auto-Test Bout-en-Bout\n(config test)"]
```

Au démarrage du noyau, `/etc/services.conf` est chargé via le service de configuration. Même si un administrateur a introduit une erreur dans `[dhcp]` ou `[ntpd]` avant de redémarrer, tous les autres services bien configurés (`[dns]`, `[samba]`, `[sshd]`, `[httpd]`, `[nfsd]`) démarrent avec leurs réglages personnalisés sans aucun impact collatéral.

---

## 3. Spécification Exhaustive de `/etc/services.conf`

Le fichier `/etc/services.conf` s'articule en trois sections clairement identifiées : `[dns]`, `[dhcp]` et `[samba]`.

### 3.1 Section `[dns]` : Résolveur, Cache TTL & Serveur RFC 1035

Cette section régit le résolveur client de la pile IP et le serveur DNS récursif/autoritaire intégré.

| Clé | Type | Exemple | Description & Règles |
| :--- | :--- | :--- | :--- |
| `nameserver` | IPv4 | `1.1.1.1` | Adresse IP du serveur DNS amont primaire (upstream). |
| `fallback` | IPv4 | `8.8.8.8` | Adresse IP du résolveur amont de secours (`secondary` accepté, ou `none`). |
| `local_zone` | Chaîne | `orbitone.local` | Domaine de zone locale (alias : `domain`) pour la qualification des noms courts. |
| `cache_ttl` | Entier (s) | `300` | Durée de vie par défaut des entrées DNS dans le cache mémoire. |
| `server_enabled` | Booléen | `true` | Active le démon serveur DNS local UDP port 53 (`named`). |
| `server_port` | Entier | `53` | Port UDP d'écoute du serveur (53 par défaut). |
| `auto_ptr` | Booléen | `true` | Génère automatiquement le `PTR` (`*.in-addr.arpa`) pour chaque `record` `A`. |
| `record` | `<nom> <ip> [ttl]` | `nas 192.168.1.50 600` | Enregistrement `A` local (répétable, alias : `host`). |
| `ptr` | `<ip\|arpa> <nom> [ttl]` | `192.168.1.50 nas` | Enregistrement `PTR` explicite (sans inversion manuelle des octets). |

#### Exemple DNS (zones directe & inversée unifiées) :
```ini
[dns]
nameserver = 1.1.1.1
fallback = 9.9.9.9
local_zone = orbitone.lan
server_enabled = true
server_port = 53
cache_ttl = 600
auto_ptr = true
record = gateway 192.168.1.1 86400
record = nas 192.168.1.50 600
record = cluster.orbitone.lan 192.168.1.100 600
ptr = 192.168.1.100 vip-cluster.orbitone.lan 600
```

---

### 3.2 Section `[dhcp]` : Client DORA & Serveur d'Attribution RFC 2131/2132

Cette section configure soit le client DHCP pour récupérer automatiquement les paramètres IP sur le réseau, soit le serveur DHCP pour distribuer des baux aux machines clientes.

| Clé | Type | Exemple | Description & Règles |
| :--- | :--- | :--- | :--- |
| `client_enabled` | Booléen | `false` | Active le client DHCP sur l'interface (mutuellement exclusif avec serveur). |
| `server_enabled` | Booléen | `true` | Active le démon serveur DHCP local (écoute UDP 67). |
| `interface` | Chaîne | `eth0` | Interface réseau cible (`eth0`, `lo`, `wlan0`). |
| `server_ip` | IPv4 | `192.168.1.1` | Adresse IP fixe du serveur DHCP sur ce sous-réseau. |
| `netmask` | IPv4 | `255.255.255.0`| Masque de sous-réseau diffusé aux clients (Option 1 RFC 2132). |
| `gateway` | IPv4 | `192.168.1.1` | Passerelle par défaut annoncée (Option 3 RFC 2132). |
| `dns_server` | IPv4 | `192.168.1.1` | Serveur DNS annoncé dans les baux (Option 6 RFC 2132). |
| `pool_start` | IPv4 | `192.168.1.100`| Début de la plage d'adresses IPv4 allouables. |
| `pool_end` | IPv4 | `192.168.1.200`| Fin de la plage d'adresses IPv4 allouables. |
| `lease_time_secs`| Entier (s) | `86400` | Durée de validité du bail DHCP (Option 51 RFC 2132, 24h par défaut). |

> [!IMPORTANT]
> OrbitOne vérifie automatiquement que `pool_start` est strictement inférieur ou égal à `pool_end`, et que toutes deux appartiennent au même sous-réseau que `server_ip` au sens du masque configuré.

---

### 3.3 Section `[samba]` : Serveur de Fichiers SMB2/3 & Partages Dynamiques

Le démon SMB2/3 natif permet d'exposer n'importe quel point de montage ou répertoire du VFS aux postes clients Windows, macOS et Linux.

| Clé | Type | Exemple | Description & Règles |
| :--- | :--- | :--- | :--- |
| `enabled` | Booléen | `true` | Active le serveur de fichiers SMB2 (port TCP 445). |
| `server_name` | Chaîne | `ORBIT-STORE` | Nom NetBIOS / SMB du serveur annoncé sur le réseau. |
| `workgroup` | Chaîne | `WORKGROUP` | Groupe de travail SMB. |
| `max_connections`| Entier | `32` | Limite stricte de sessions simultanées (protection DoS). |
| `guest_ok` | Booléen | `true` | Autorise les connexions anonymes (sans mot de passe). |
| `share.<nom>` | Format VFS | `/tmp,rw` | Définition d'un partage : `<chemin_vfs>,[ro\|rw]`. |

#### Règles de Sécurité des Partages :
- `ro` (*Read-Only*) : Les opérations de modification (`SMB2_WRITE`, `SMB2_CREATE` avec écriture, suppression) sont bloquées au niveau du protocole avec code retour `STATUS_ACCESS_DENIED`.
- `rw` (*Read-Write*) : Accès complet sous réserve des permissions de l'utilisateur VFS.
- Plusieurs partages peuvent pointer vers des nœuds distincts (`/tmp`, `/disk`, `/mnt`).

```ini
[samba]
enabled = true
server_name = ORBIT-STORAGE
workgroup = ORBITGROUP
max_connections = 16
guest_ok = true

share.public = /tmp,rw
share.firmware = /disk,ro
share.backups = /mnt,rw
```

---

## 4. Manuel Opérationnel de la Commande Shell `config`

La commande `config` (avec ses alias `services` et `netconf`) constitue le centre de contrôle unique pour l'opérateur.

### 4.1 Syntaxe Globale
```bash
config [status [-f|-e] [--json] | cat | check [file] | apply [file] | reset | test]
```

### 4.2 Les Sous-Commandes en Détail

#### 1. `config status [-f|-e] [--json]`
Affiche la télémétrie en temps réel des trois sous-systèmes :
- **Mode français (`-f`) :**
  ```text
  === Configuration des Services OrbitOne ===
  [DNS]
    DNS Primaire    : 1.1.1.1
    DNS Secondaire  : 8.8.8.8
    Domaine         : local
    Serveur DNS Actif : OUI (port 53)
    Enregistrements : 3 definis
  [DHCP]
    Client DHCP     : NON
    Serveur DHCP    : OUI
    Interface       : eth0
    Plage IP        : 192.168.1.100 -> 192.168.1.200
    Passerelle      : 192.168.1.1
  [Samba / SMB]
    Samba Actif     : OUI
    Nom Serveur     : ORBITONE-SRV
    Groupe          : WORKGROUP
    Partages        : 2 configures
  ```
- **Mode JSON (`--json`) :** Retourne l'état complet au format JSON standard pour télémétrie ou intégration API REST.

#### 2. `config cat`
Affiche le contenu textuel brut du fichier `/etc/services.conf` actif dans le VFS.

#### 3. `config check [fichier]`
Effectue une validation syntaxique et sémantique exhaustive sans appliquer les changements :
```bash
config check /etc/services.conf
# Sortie en cas de succès :
# [services_conf] SUCCESS: validation passed without errors (file: /etc/services.conf).
```
En cas d'erreur :
```text
# [services_conf] ERROR at line 14 key 'pool_end': invalid IPv4 format '192.168.1.300'
```

#### 4. `config apply [fichier]` / `config reload` (avec Isolation de Panne par Service)
Valide chaque section indépendamment et applique immédiatement tous les services valides aux structures du noyau :
- **Si 7/7 services sont valides** : Tous les services sont mis à jour instantanément.
- **Si 1 service comporte une erreur (ex: `[dhcp]`) et que les 6 autres sont valides** : OrbitOne **applique et démarre les 6 services sains** (`dns`, `samba`, `httpd`, `sshd`, `ntpd`, `nfsd`) et **isole uniquement le service fautif** (`dhcp`), qui conserve sa dernière configuration saine sans aucune interruption.
  ```text
  ⚠ Application résiliente avec isolation par service (6/7 services appliqués, 1/7 isolé(s)) :
    ✔ Services démarrés/mis à jour : ["dns", "samba", "httpd", "sshd", "ntpd", "nfsd"]
    🛡 Services isolés (maintenus sur leur dernière config saine) : ["dhcp"]
      - [Section 'dhcp', clé 'pool_end'] La plage d'adresses DHCP est invalide...
  ```

#### 5. `config reset`
Restaure la configuration usine recommandée (DNS Cloudflare/Google, serveur désactivé, DHCP client activé, Samba désactivé).

#### 6. `config test`
Déclenche l'auto-test unitaire et d'intégration mémoire :
- Test de conformité RFC 1035 sur le DNS.
- Test du cycle 4 phases DORA sur le DHCP.
- Test de session et arborescence SMB2.
```text
[services_conf] running in-memory self-test...
[services_conf] DNS parser & record lookup: OK
[services_conf] DHCP subnet range validation: OK
[services_conf] Samba shares & permissions: OK
[services_conf] ALL TESTS PASSED SUCCESSFULLY.
```

---

## 5. Recettes & Profils de Déploiement Prêts à l'Emploi

### Profil A : Passerelle d'Infrastructure Complète (PME / Datacenter)
*Ce profil transforme OrbitOne en serveur d'infrastructure distribuant les adresses IP, résolvant les noms locaux et partageant les volumes de stockage.*

```ini
[dns]
primary = 1.1.1.1
secondary = 8.8.8.8
domain = corp.local
timeout_ms = 2000
server_enabled = true
listen_port = 53
cache_ttl = 300
record.router.corp.local = 192.168.10.1
record.storage.corp.local = 192.168.10.2
record.printer.corp.local = 192.168.10.25

[dhcp]
client_enabled = false
server_enabled = true
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.50
pool_end = 192.168.10.200
lease_time_secs = 43200

[samba]
enabled = true
server_name = CORP-STORAGE
workgroup = WORKGROUP
max_connections = 32
guest_ok = true
share.common = /tmp,rw
share.data = /disk,rw
```

---

### Profil B : Nœud Client Léger / Station de Travail
*Ce profil configure OrbitOne pour se connecter à une box ou un routeur existant (client DHCP), sans exposer de démons d'écoute inutiles.*

```ini
[dns]
primary = 1.1.1.1
secondary = 8.8.8.8
domain = local
timeout_ms = 2000
server_enabled = false

[dhcp]
client_enabled = true
server_enabled = false
interface = eth0

[samba]
enabled = false
```

---

### Profil C : Serveur NAS / Fichiers Haute Intégrité (Partages RO/RW)
*Ce profil se concentre sur la mise à disposition sécurisée de données en réseau avec des droits stricts en lecture seule pour protéger les archives système.*

```ini
[dns]
primary = 9.9.9.9
secondary = 149.112.112.112
domain = storage.lan
server_enabled = false

[dhcp]
client_enabled = false
server_enabled = false

[samba]
enabled = true
server_name = ORBIT-VAULT
workgroup = CORP
max_connections = 64
guest_ok = true

# Archive système : STRICTEMENT EN LECTURE SEULE
share.archives = /disk,ro
# Dépôt temporaire utilisateur : LECTURE ET ÉCRITURE
share.dropzone = /tmp,rw
# Volume de sauvegarde persistant : LECTURE ET ÉCRITURE
share.backups = /mnt,rw
```

---

### Profil D : Résolveur DNS Privé & Cache DNS d'Entreprise
*Ce profil configure OrbitOne en proxy DNS récursif à haute performance pour accélérer les requêtes d'un parc de machines et injecter des FQDN locaux.*

```ini
[dns]
primary = 1.1.1.1
secondary = 1.0.0.1
domain = internal.lan
timeout_ms = 1000
server_enabled = true
listen_port = 53
cache_ttl = 3600

record.srv-app1.internal.lan = 10.0.0.10
record.srv-app2.internal.lan = 10.0.0.11
record.db.internal.lan = 10.0.0.20
record.git.internal.lan = 10.0.0.30

[dhcp]
client_enabled = false
server_enabled = false

[samba]
enabled = false
```

---

## 6. Matrice de Dépannage, Diagnostics & Télémétrie Associée

### 6.1 Matrice des Erreurs Fréquentes & Résolutions

| Symptôme / Diagnostic | Cause Racine Probable | Résolution OrbitOne |
| :--- | :--- | :--- |
| `ERROR at line X: invalid IPv4 format` | Un octet dépasse 255 ou présence de caractères non numériques. | Corriger l'IP dans `/etc/services.conf` puis relancer `config check`. |
| `ERROR: pool_start > pool_end` | La fin de plage DHCP est inférieure au début. | Vérifier les adresses `pool_start` et `pool_end` (ex: `.100` à `.200`). |
| `ERROR: DHCP client and server both enabled` | Conflit logique : activation simultanée des 2 modes. | Définir `client_enabled = false` ou `server_enabled = false`. |
| `Share path does not exist` | Le point de montage VFS (`/mnt`, etc.) n'est pas encore attaché. | Vérifier les montages avec `mount` ou créer le dossier avec `mkdir`. |
| Les clients SMB ne peuvent pas écrire | Le partage est configuré avec l'attribut `ro`. | Remplacer `ro` par `rw` dans `share.<nom> = <chemin>,rw` puis `config apply`. |
| Les requêtes DNS timeout | Serveurs `primary`/`secondary` injoignables ou passerelle erronée. | Vérifier la connectivité avec `ping <ip_dns>` et `route`. |

### 6.2 Commandes d'Inspection Complémentaires

Pour aller plus loin que `config status`, OrbitOne met à disposition des commandes spécialisées :

- **Résolution DNS directe :**
  ```bash
  nslookup mon-domaine.local
  named status        # Affiche les statistiques du démon DNS UDP 53
  named records       # Liste tous les enregistrements A locaux chargés
  ```
- **Inspection DHCP :**
  ```bash
  dhcpd leases        # Visualise tous les baux IPv4 distribués aux clients
  dhcp status         # Affiche l'état du bail client actif de la machine
  ```
- **Inspection Samba & Partages :**
  ```bash
  share list          # Tableau des partages VFS actifs avec leurs droits
  ```
- **Surveillance Réseau Bas Niveau :**
  ```bash
  netstat             # Table des sockets TCP et UDP ouverts (ports 53, 67, 445)
  tcpdump -i eth0     # Capture en temps réel du trafic Ethernet
  cat /proc/net/udp   # Compteurs bruts des sockets UDP du noyau
  ```

---

## 7. Recette

Conserver une copie expurgée de la configuration appliquée. Vérifier depuis un client de test une demande authentifiée et une demande refusée après redémarrage. Voir le [protocole de mesure](ORBITONE_VS_LINUX_MAC.md).
