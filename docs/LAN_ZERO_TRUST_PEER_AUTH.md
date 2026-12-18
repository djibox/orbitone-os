> **Langue :** **Français** | [English](en/LAN_ZERO_TRUST_PEER_AUTH.md)

# OrbitOne — Autorisation Zero-Trust des OS externes sur le réseau local (LAN)

## 1. Le principe en bref

Par défaut, **OrbitOne applique une politique Zero-Trust stricte sur le réseau local (LAN)** :

- **En boucle locale (`127.x.x.x`)** : la communication interne sur la machine est autorisée.
- **Depuis toute machine externe sur le LAN** (**Windows**, **Linux**, **macOS**, **OrbitOne externe** ou **inconnu**) : **tout partage de données est bloqué par défaut** tant que l'administrateur de la machine OrbitOne (`UID 0`) n'a pas donné son autorisation explicite. (Aucun contournement automatique basé sur l'OS annoncé n'est accepté.)

Cette protection s'applique à tous les protocoles de partage réseau intégrés :
- **HTTP / WebDAV** (ports TCP `80` et `8080`)
- **SMB2** — partage Windows/macOS/Linux (port TCP `445`)
- **NFSv3** — partage UNIX/Linux (ports UDP et TCP `2049`)

---

## 2. Comment cela se passe, étape par étape

```mermaid
sequenceDiagram
    participant Client as Machine externe (Windows / Linux / macOS)
    participant Net as OrbitOne net_dispatch
    participant Auth as OrbitOne peer_auth (UID 0)
    participant Admin as Administrateur OrbitOne

    Client->>Net: Requête de partage (HTTP/WebDAV, SMB2 ou NFSv3)
    Net->>Auth: check_lan_peer_access(ip, mac, os, protocole, écriture?)
    alt Pair non encore autorisé
        Auth-->>Net: Refus + ajout dans la file d'attente (pending)
        Net-->>Client: HTTP 403 Forbidden / SMB2 STATUS_ACCESS_DENIED
        Admin->>Auth: share peer list
        Admin->>Auth: share peer allow <ip> [ro|rw|full] [ttl_s]
        Client->>Net: Nouvelle requête de partage
        Net->>Auth: check_lan_peer_access(...)
        Auth-->>Net: Autorisé (IP + MAC + Scope + TTL valides)
        Net-->>Client: HTTP 200 OK / Réponse SMB2 ou NFSv3
    end
```

### Étape 1 — Une machine externe tente d'accéder à OrbitOne
Un poste **Windows**, **Linux** ou **macOS** sur le même réseau local tente de lire ou d'écrire un fichier sur OrbitOne (par exemple via WebDAV sur le port `80`, SMB2 sur le port `445`, ou NFSv3 sur le port `2049`).

### Étape 2 — OrbitOne bloque immédiatement la requête et enregistre la demande
Le répartiteur réseau ([net_dispatch.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/net_dispatch.rs)) interroge le module de contrôle ([peer_auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/peer_auth.rs)) :
- Si le pair n'est pas autorisé, la requête est **immédiatement rejetée** :
  - **HTTP / WebDAV** : réponse `403 Forbidden` (`OrbitOne Zero-Trust LAN: Admin authorization required`).
  - **SMB2** : réponse `STATUS_ACCESS_DENIED` (`0xC000_0022`).
  - **NFSv3** : requête ignorée/bloquée.
- OrbitOne enregistre l'adresse **IP**, l'adresse **MAC**, l'**OS détecté** et le **protocole demandé** dans une file d'attente (`pending`), prête pour validation par l'administrateur.

### Étape 3 — L'administrateur (`UID 0`) consulte et décide
Sur la machine OrbitOne, l'administrateur exécute :

```sh
share peer list
```

Il voit la liste des machines en attente d'approbation ainsi que les règles déjà actives. Il peut alors :

1. **Autoriser en lecture seule** (recommandé pour un simple transfert ou consultation) :
   ```sh
   share peer allow 10.0.2.2 ro
   ```
2. **Autoriser en lecture/écriture** (pour partager et modifier des fichiers) :
   ```sh
   share peer allow 10.0.2.2 rw
   ```
3. **Autoriser temporairement** (par exemple pour **10 minutes = 600 secondes**) :
   ```sh
   share peer allow 10.0.2.2 rw 600
   ```
4. **Bloquer explicitement** une machine suspecte :
   ```sh
   share peer deny 10.0.2.2
   ```
5. **Révoquer à tout moment** une autorisation existante :
   ```sh
   share peer revoke 10.0.2.2
   ```

> [!IMPORTANT]
> Seul le compte administrateur (**`UID 0`**) peut autoriser, bloquer ou révoquer un pair réseau. Toute tentative par un utilisateur standard est refusée.

### Étape 4 — L'échange de données peut commencer
Dès que l'administrateur a validé le pair, la machine distante peut accéder aux partages autorisés selon le niveau choisi (`ro`, `rw`, `full`) et pendant la durée définie (`ttl_s`). À l'expiration du délai, l'accès est automatiquement retiré.

---

## 3. Processus complet étape par étape : Branchement Câble / Wi-Fi & Zero-Trust LAN

Lorsqu'un utilisateur branche un câble Ethernet ou se connecte en Wi-Fi après le démarrage sur clé USB ou disque dur, OrbitOne applique automatiquement la chaîne suivante sans jamais compromettre le modèle Zero-Trust :

1. **Étape 1 — Contrôle matériel (`OrbitGuard` / `devices`)** :
   - Les interfaces PCI intégrées (`e1000`/`e1000e`, `rtl8169`) et Wi-Fi connues sont initialisées au boot.
   - Si un adaptateur USB externe est branché à chaud, il reste soumis à la gouvernance Zero-Trust `OrbitGuard` (`devices`).
2. **Étape 2 — Détection automatique du lien (`Link Up` / Wi-Fi) dans [main.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/main.rs)** :
   - Dès que `e1000::is_link_up()` passe de `false` à `true`, le noyau lance automatiquement une requête DHCP (`net::begin_dhcp` + `send_dhcp_discover`) si aucun bail n'est en cours.
   - De même, tout changement d'état de connexion Wi-Fi (`arch::wifi::current_connection()`) est détecté dans la boucle principale.
3. **Étape 3 — Mise à jour automatique des fichiers de configuration (sans secret en clair)** :
   - Dès qu'une IP/passerelle/DNS change ou qu'un lien Ethernet/Wi-Fi change d'état, le noyau appelle `net::persist_network_config_files()` ([net.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net.rs#L223)) :
     - `/etc/network.conf` : interface active (`eth0` ou `wlan0`), mode (`dhcp`/`static`), IP, masque, passerelle, DNS.
     - `/etc/resolv.conf` : serveur DNS actif.
     - `/etc/wifi.conf` : interface, état (`connected`/`disconnected`), SSID et IP — **aucun mot de passe/PSK Wi-Fi n'est écrit en clair**.
   - L'écriture marque le magasin persistant comme modifié (`PERSIST_DIRTY`), et `persistence::sync_if_dirty()` sauvegarde automatiquement ces fichiers sur la clé USB ou le disque dur toutes les 3 secondes.
4. **Étape 4 — Maintien strict du Zero-Trust sur le nouveau réseau** :
   - **Avoir une adresse IP sur le réseau ne donne aucune confiance aux autres machines.**
   - Même après obtention d'un bail DHCP ou connexion Wi-Fi, toute machine distante (Windows, Linux, macOS ou autre OrbitOne) reste bloquée par défaut (`403 Forbidden` / `STATUS_ACCESS_DENIED`) jusqu'à approbation explicite de l'administrateur (`UID 0`) via `share peer allow <ip> [ro|rw|full] [ttl_s]`.

---

## 4. Niveaux d'accès (Scopes)

| Niveau (`scope`) | Argument CLI | Lecture | Écriture (`PUT`, `POST`, `DELETE`, `MKCOL`, etc.) | Usage typique |
| :--- | :--- | :---: | :---: | :--- |
| `PeerScope::ReadOnly` | `ro` | Oui | Non | Consultation ou récupération de fichiers |
| `PeerScope::ReadWrite` | `rw` *(défaut)* | Oui | Oui | Collaboration / dépôt de fichiers sur un partage |
| `PeerScope::Full` | `full` | Oui | Oui | Administration ou synchronisation complète |

---

## 5. Garanties de sécurité intégrées

- **Principe du moindre privilège (`UID 0` requis)** : les fonctions `admin_authorize_peer`, `admin_deny_peer` et `admin_revoke_peer` vérifient l'identité de l'appelant (`crate::auth::AUTH.lock().current_uid() == 0`).
- **Liaison IP + MAC (anti-usurpation)** : lorsqu'un pair en attente est autorisé, son adresse MAC est associée à la règle. Une autre machine tentant d'usurper la même IP avec une MAC différente reste bloquée.
- **Expiration automatique (TTL)** : les règles temporaires (`expires_at_tick`) sont purgées automatiquement avant chaque vérification d'accès.
- **Protection contre la saturation mémoire (DoS)** : les tables internes sont strictement bornées (`MAX_PEERS = 64` règles, `MAX_PENDING = 32` demandes en attente, `MAX_AUDIT_LOG = 128` événements d'audit).
- **Traçabilité** : chaque autorisation, refus, blocage ou révocation est enregistré dans le journal d'audit interne (`audit_log`).

---

## 6. Références techniques

- Module d'autorisation Zero-Trust : [peer_auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/security/peer_auth.rs)
- Filtrage des trames réseau (HTTP/WebDAV, SMB2, NFSv3, SSH-2 port 22, FTP port 21 bloqué en clair, Kerberos, LDAP, DCE-RPC) : [net_dispatch.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net_dispatch.rs)
- Persistance réseau & DHCP : [net.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/network/net.rs) et [main.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/main.rs)
- Commandes d'administration `share peer` / `peers` : [share.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/share.rs)

> [!NOTE]
> **SSH-2 (port 22) & FTP (port 21) :** Toute tentative SSH entrante non approuvée est rejetée immédiatement (`TCP RST+ACK`) avec une alerte console unique `[PEER-AUTH][ALERTE]` (déblocable via `peers allow <ip> rw`). Le protocole FTP en clair (port 21) déclenche la même alerte d'audit et reste bloqué en permanence (`530 FTP cleartext disabled`) par politique Zero-Trust.

