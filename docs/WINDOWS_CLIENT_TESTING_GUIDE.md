> **Langue :** **Français** | [English](en/WINDOWS_CLIENT_TESTING_GUIDE.md)

# OrbitOne OS — Guide Pratique de Test depuis Windows 10 / 11

Il s’agit d’un protocole d’interopérabilité à exécuter sur un réseau de test. Noter la version exacte de Windows, les politiques client, les refus, les fichiers transférés et leurs empreintes. Ne pas affaiblir la sécurité du poste pour obtenir une connexion.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

> **Public cible** : Administrateurs systèmes, ingénieurs réseaux et testeurs terrain.
> **Objectif** : Valider étape par étape l'interopérabilité entre un poste client **Windows 10 / 11** et un serveur **OrbitOne OS** : partages **SMB2**, serveur Web **Zero-Trust `httpd`**, et jonction au **Primary Domain Controller (PDC)** natif (`Kerberos 88`, `LDAPv3 389`, `DCE/RPC 135/IPC$`, `SMB2 445`).

---

## 1. Architecture du Banc de Test

```mermaid
flowchart LR
    WIN["Poste Windows 10/11\nPowerShell / Explorer"] -->|"TCP/UDP 53 (DNS)\nTCP 445 (SMB2)\nTCP/UDP 88 (Kerberos)\nTCP 389 (LDAPv3)\nTCP 135 (DCE/RPC)\nTCP 8080 (HTTP)"| ZT["Filtre Zero-Trust LAN\n(PEER_AUTH)\nshare peer allow"]
    ZT -->|"Autorisé (rw)"| ORBIT["Serveur OrbitOne OS\n(profile server)\nDC01 / CORP.ORBITONE.LOCAL"]
    ZT -->|"Non approuvé"| DENY["Rejet / Quarantaine\n403 / Access Denied"]
```

> [!IMPORTANT]
> Par défaut, la stratégie **Zero-Trust LAN** d'OrbitOne OS bloque toute machine cliente non approuvée. Vous devez autoriser explicitement l'IP du poste Windows via `share peer allow` avant de lancer les tests.

---

## 2. Préparation du Serveur OrbitOne OS

### 2.1 Configuration déclarative (`/etc/services.conf`)

Éditez `/etc/services.conf` pour activer le résolveur DNS interne et le rôle **Samba PDC** ainsi que `httpd` :

```ini
[dns]
nameserver = 1.1.1.1
local_zone = corp.orbitone.local
cache_ttl = 600
server_enabled = true
server_port = 53

[samba]
enabled = true
workgroup = CORP
netbios_name = DC01
server_string = OrbitOne Enterprise PDC
domain_role = pdc
realm = CORP.ORBITONE.LOCAL

[samba.share.public]
path = /srv/public
read_only = false
guest_ok = true
comment = Partage de test Windows 10/11

[httpd]
enabled = true
port = 8080
tls_enabled = true
tls_port = 8443
```

### 2.2 Activation, Provisionnement & Autorisation Zero-Trust

Exécutez les commandes suivantes dans le shell OrbitOne (session `root`) :

```sh
# 1. Passer en profil Serveur et préparer les dossiers
profile server
mkdir -p /srv/public /var/www

# 2. Valider et appliquer la configuration à chaud
config check
config apply
config status

# 3. Provisionner un utilisateur et le compte ordinateur Windows
share pdc adduser alice 'PassAlice!2026'
share pdc addpc WIN11-PC01$ 'Secret!2026'
share pdc status

# 4. Générer le jeton d'admin Zero-Trust pour httpd (/api/* et /_orbit/dashboard)
httpd token generate
httpd

# 5. Autoriser le poste Windows dans Zero-Trust LAN (remplacer <IP_WINDOWS>)
share peer allow <IP_WINDOWS> rw
share peer list
```

---

## 3. Préparation du Poste Windows 10 / 11

Ouvrez **PowerShell en tant qu'Administrateur** sur le poste Windows (relié sur le même LAN physique, bridge QEMU/KVM ou réseau Host-Only) :

### 3.1 Résolution DNS & Nommage
Pointez le DNS de la carte réseau Windows vers l'adresse IP d'OrbitOne :

```powershell
# Remplacer "Ethernet" par le nom exact de votre interface (Get-NetAdapter)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "<IP_ORBITONE>"
```

*(Optionnel si vous testez sans DNS local)* : ajoutez dans `C:\Windows\System32\drivers\etc\hosts` :
```text
<IP_ORBITONE>   DC01 DC01.corp.orbitone.local corp.orbitone.local
```

### 3.2 Synchronisation Horaire (Obligatoire pour Kerberos)
Kerberos rejette tout ticket si l'écart d'horloge dépasse **5 minutes** :

```powershell
w32tm /config /manualpeerlist:<IP_ORBITONE> /syncfromflags:manual /update
w32tm /resync
```

---

## 4. Batterie de Tests Pas à Pas (PowerShell)

### Test 1 — Vérification des ports réseau PDC & HTTP
```powershell
445, 389, 88, 135, 8080 | ForEach-Object {
    Test-NetConnection -ComputerName "<IP_ORBITONE>" -Port $_
}
```
Résultat attendu : `TcpTestSucceeded : True` sur chaque port.

### Test 2 — Montage et écriture sur le partage SMB2
```powershell
net use Z: \\<IP_ORBITONE>\public
"Test OrbitOne SMB2" | Out-File -FilePath Z:\hello_orbitone.txt -Encoding utf8
Get-Content Z:\hello_orbitone.txt
```
*(Ou depuis l'Explorateur Windows : `\\<IP_ORBITONE>\public`.)*

### Test 3 — Serveur Web `httpd` Zero-Trust
1. **Site public (`/`)** : ouvrez `http://<IP_ORBITONE>:8080/` dans Edge/Chrome.
   - Si `/var/www/index.html` existe, votre site s'affiche.
   - Sinon, OrbitOne renvoie `404 Not Found` neutre (aucune fuite d'information système).
2. **Routes d'administration protégées (`/api/status` et `/_orbit/dashboard`)** :
   ```powershell
   # Sans jeton -> doit échouer en 401 Unauthorized
   Invoke-WebRequest -Uri "http://<IP_ORBITONE>:8080/api/status"

   # Avec le jeton affiché par `httpd token show` -> 200 OK JSON
   Invoke-RestMethod -Uri "http://<IP_ORBITONE>:8080/api/status" `
     -Headers @{ Authorization = "Bearer <VOTRE_TOKEN>" }
   ```

### Test 4 — Jonction au domaine OrbitOne PDC
```powershell
Add-Computer -DomainName "corp.orbitone.local" -Credential "CORP\administrator"
```
*(Ou via l'interface graphique : **Paramètres → Système → À propos → Domaine ou groupe de travail**.)*

---

## 5. Supervision en Direct & Dépannage sur OrbitOne

Pendant vos tests Windows, surveillez les compteurs et le trafic côté OrbitOne :

```sh
share pdc status      # Affiche les compteurs KDC (88), LDAPv3 (389), DCE/RPC (135/IPC$)
share peer list       # Vérifie l'approbation Zero-Trust du poste Windows
ss                    # Liste les sockets actifs
tcpdump -i eth0       # Capture les paquets ARP, DNS, SMB2, Kerberos, LDAP et RPC
```

### Matrice de Dépannage Rapide

| Symptôme Windows | Cause probable | Solution |
| :--- | :--- | :--- |
| `403 Forbidden` / accès SMB refusé | IP Windows non approuvée dans Zero-Trust LAN | `share peer allow <IP_WINDOWS> rw` |
| `401 Unauthorized` sur `/api/*` ou `/_orbit/dashboard` | Jeton manquant ou invalide | Récupérer avec `httpd token show` et passer `Authorization: Bearer ...` |
| `KRB_AP_ERR_SKEW` / échec Kerberos | Horloge désynchronisée (> 5 min) | `w32tm /resync` côté Windows et `ntp status` sur OrbitOne |
| Domaine introuvable lors de `Add-Computer` | DNS Windows ne pointe pas sur OrbitOne | Vérifier `Set-DnsClientServerAddress` et `named status` |
| Opcode RPC/LDAP non reconnu par une build Windows spécifique | Variation DCE/RPC ou attribut AD | Capturer la trame (`tcpdump -i eth0` ou Wireshark) pour identifier l'opnum |

> [!TIP]
> **Compatibilité SMB2 multi-OS (Windows 10/11, macOS Finder, Linux `cifs-utils`) :** OrbitOne gère nativement la mise à niveau `SMB1 -> SMB2` (`0x02FF`), l'éviction FIFO jusqu'à `64` sessions (`MAX_SESSIONS = 64`), et retourne `SessionFlags = 0x0000` (session authentifiée) dès qu'un jeton `SecurityBufferLength > 0` est présenté (`0x0001` Invité sinon).
