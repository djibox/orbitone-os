> [Manuels](_index.md) · Administrer · **Alpha publique** · [English](en/services-configuration-guide.md)

# Configurer les services réseau d’OrbitOne OS

**1.3.0-alpha.1** · Utilisez une VM jetable reliée à un seul client sur un réseau isolé. Les six exemples ci-dessous sont des fragments de configuration. Intégrez un seul exemple à la fois à une copie complète de `/etc/services.conf`. Les sections absentes reprennent leurs valeurs par défaut.

[Manuel d’administration](ADMIN_MASTERBOOK_SERVICES_RESEAUX.md) · [Périmètre des essais](QUALIFICATION_ORBITONE.md)

## Valider avant d’appliquer

1. Depuis la console locale, relevez `config status --json` et `config cat`. Conservez une copie du fichier d’origine avant de modifier quoi que ce soit.
2. Préparez `/tmp/lab.conf` puis exécutez `config check /tmp/lab.conf`. Corrigez chaque diagnostic avant de poursuivre.
3. Sous root, exécutez `config apply /tmp/lab.conf`. Comparez `config status --json` et `service status --json`, puis vérifiez le service depuis un deuxième poste. L’application d’un fichier temporaire modifie la configuration en mémoire.
4. Réappliquez le fichier initial pour revenir en arrière. Pour conserver les changements, enregistrez séparément la configuration validée dans `/etc/services.conf` sur un support persistant et contrôlez-la après redémarrage.

Le chargement traite sept sections de manière indépendante. Une section invalide conserve ses derniers réglages valides au rechargement ou utilise les réglages d’usine au démarrage. Le compteur de sections appliquées inclut les services désactivés. **`config reset` écrase le fichier enregistré.**

## 1. Poste client Ethernet

Après acceptation de la licence, vérifiez `dhcp status`. Sous root, `dhcp discover` demande un bail et `dhcp renew` tente son renouvellement. `dhcp release` efface le bail local. Vérifiez séparément l’état du serveur.

```ini
[dhcp]
mode = client
interface = eth0

[samba]
enabled = false
```

## 2. DNS local

Adaptez les adresses au laboratoire. Vérifiez `named status --json` et `named zones` puis interrogez le serveur depuis le client. Le diagnostic manuel sur UDP 10053 est indépendant de ce serveur DNS sur UDP 53.

```ini
[dns]
local_zone = orbitone.test
server_enabled = true
server_port = 53
cache_ttl = 300
auto_ptr = true
record = storage 192.168.10.2 600
```

## 3. Serveur DHCP expérimental

**Aucun autre serveur DHCP ne doit se trouver sur ce segment.** Vérifiez que `192.168.10.1` est libre puis exécutez `net config 192.168.10.1/24` sous root avant l’application. L’adresse et le masque doivent correspondre à ceux d’`eth0`. Vérifiez la passerelle et le DNS annoncés. La plage ne varie que sur le dernier octet et exclut les adresses réservées, celles du serveur et de la passerelle.

```ini
[dhcp]
mode = server
interface = eth0
server_ip = 192.168.10.1
netmask = 255.255.255.0
gateway = 192.168.10.1
dns_server = 192.168.10.1
pool_start = 192.168.10.50
pool_end = 192.168.10.200
lease_time = 43200
```

Comparez `dhcpd status --json` et `dhcpd leases` avant et après la demande d’un client Ethernet direct. Les baux restent en mémoire. Les relais DHCP ne sont pas pris en charge. Terminez par `dhcpd stop` puis restaurez le fichier initial avant de reconnecter la machine.

## 4. Partage SMB2 en lecture seule

Placez uniquement des fichiers factices dans `/tmp/share`. Vérifiez les [droits du pair](LAN_ZERO_TRUST_PEER_AUTH.md) et les droits du compte. Par défaut, la lecture seule est active et les invités sont refusés. Un invité autorisé reste limité à la lecture. Un rechargement SMB ferme les sessions et fichiers ouverts.

```ini
[samba]
enabled = true
netbios_name = ORBIT-LAB
workgroup = WORKGROUP

[samba.share.public]
path = /tmp/share
read_only = true
guest_ok = false
```

## 5. Serveur HTTP intégré

Seuls des fichiers publics factices doivent figurer dans `/var/www`. Vérifiez `httpd status --json` puis demandez `/` depuis un pair approuvé. N’envoyez aucun jeton sur cette liaison en clair. Le diagnostic TCP 18080 répond séparément à `GET /health`.

```ini
[httpd]
enabled = true
port = 8080
tls_enabled = false
```

## 6. Services inactifs

Gardez `enabled = false` dans `[sshd]` et son alias `[ssh]`. L’activation est refusée et l’ancien réglage `port` n’ouvre aucune écoute. Sur x86-64, seul le diagnostic manuel d’identification SSH-2 utilise TCP 10022. Il ne donne aucun accès distant.

```ini
[sshd]
enabled = false

[ntpd]
enabled = false

[nfsd]
enabled = false
```

Consultez `ntpd status --json`, `nfsd status --json` et `sshd status --json`. Vérifiez le refus depuis un second poste et conservez une trace expurgée du résultat.
