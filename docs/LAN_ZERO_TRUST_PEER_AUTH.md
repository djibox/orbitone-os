> **Langue :** **Français** | [English](en/LAN_ZERO_TRUST_PEER_AUTH.md)

# OrbitOne — Autorisation Zero-Trust des OS externes sur le réseau local (LAN)

Effectuer les scénarios sur un réseau isolé. La présence d’un pair, un contrôle local et un transfert réellement autorisé sont trois observations distinctes. Vérifier un refus, puis un échange autorisé depuis un second poste. Révoquer l’accès et vérifier le nouveau refus.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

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
Le répartiteur réseau interroge le module de contrôle :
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

## 3. Changement de réseau

Vérifier l’interface et son adresse IP après chaque reconnexion. Un bail DHCP ne donne aucun droit sur les partages. Commencer par Ethernet filaire. Le Wi-Fi physique reste à qualifier.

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
