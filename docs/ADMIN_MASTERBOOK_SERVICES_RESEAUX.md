> [Manuels](_index.md) · Administrer · **Alpha publique** · [English](en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md)

# OrbitOne OS — Manuel d’administration réseau

Une carte détectée par `hardware qa` peut rester sans liaison. Avant de tester un service, vérifiez l’interface Ethernet, l’adresse et la route. Le [relevé Wi-Fi et l’écoute Bluetooth LE en développement](GLASS_B1_B2_P3.md) ne fournissent pas de connexion IP.

**Version 1.3.0-alpha.1 · x86-64**. Travaillez sur un segment isolé avec une console locale et un client de test. Les essais réseau de cette alpha portent sur des machines virtuelles. L’interopérabilité avec un domaine Windows et l’endurance sur matériel physique restent à qualifier.

[Configuration des services](services-configuration-guide.md) · [Droits des pairs](LAN_ZERO_TRUST_PEER_AUTH.md) · [Essais Windows](WINDOWS_CLIENT_TESTING_GUIDE.md) · [Résultats](QUALIFICATION_ORBITONE.md)

## Préparer une session

1. Sur une VM Server jetable, vérifiez `profile status`, `ifconfig`, `route` et `dhcp status`. Utilisez Ethernet. L’association Wi-Fi sur matériel physique reste à qualifier.
2. Notez `config status --json`, `service status --json`, `ss` et `iptables -L INPUT`. Conservez la politique de refus par défaut. Sauvegardez `/etc/services.conf` avant toute modification.
3. Testez un seul service à la fois avec des données fictives. Pour modifier les services et le pare-feu, utilisez une session root locale. Comparez la configuration, l’état du processus, l’écoute réseau et la réponse reçue sur le poste client.
4. Vérifiez un refus initial, un échange autorisé puis un nouveau refus après révocation. Une connexion TCP seule ne prouve ni l’authentification ni le transfert d’un fichier.

## Services intégrés

| Section | Contrôles | Points à vérifier |
| --- | --- | --- |
| `[dns]` | `named status --json` et `named zones` | Le résolveur et le serveur local ont des rôles distincts. Sur UDP 53, demander un enregistrement A et vérifier son adresse et sa durée de vie. |
| `[dhcp]` | `dhcp status` et `dhcpd leases` | Un seul rôle par interface. Le serveur expérimental exige une adresse fixe sur `eth0` et un segment sans autre serveur DHCP. |
| `[samba]` | `share list --json` et `share peer list` | SMB2 utilise TCP 445. Commencer avec `read_only = true` et `guest_ok = false`. Un rechargement ferme les sessions. |
| `[httpd]` | `httpd status --json` et `httpd test` | Sur TCP 8080, `/` sert des fichiers statiques. Les routes `/api/` et `/_orbit/dashboard` nécessitent un jeton. Ne transmettez aucun secret en HTTP clair. |
| `[sshd]` | `sshd status --json` | Conserver `enabled = false`. TCP 22 reste fermé. |
| `[ntpd]` | `ntpd status --json` et `ntpd peers` | Vérifier l’adresse `upstream`. `poll_interval` est un exposant de 4 à 17. La valeur 6 correspond à 64 secondes. |
| `[nfsd]` | `nfsd status --json` et `nfsd exports --json` | NFSv3 est arrêté par défaut. Vérifier l’export `/tmp/share` en lecture seule. Ne jamais partager de répertoire système. |

Les fonctions expérimentales d’annuaire et de domaine ne garantissent aucune jonction Active Directory. `share pdc status` permet à root de consulter les compteurs locaux. N’utilisez aucun compte de production pour ces essais.

## Diagnostics manuels sur x86-64

Ces trois processus sont indépendants des sections intégrées. Exécutez `service start <nom>` sous root, vérifiez `service status --json` puis effectuez le contrôle depuis le client. Terminez par `service stop <nom>`. La relance est manuelle.

| Nom | Port | Observation attendue |
| --- | --- | --- |
| `dns` | UDP 10053 | La requête A pour `orbitone.test.` renvoie l’IPv4 courante avec un TTL de 30 secondes. Le diagnostic fonctionne sans récursion, relais ni TCP. |
| `httpd` | TCP 18080 | `GET /health` avec un en-tête Host renvoie HTTP 200 et `ok` suivi d’un saut de ligne. Cette route fonctionne sans authentification ni TLS. |
| `sshd` | TCP 10022 | Le serveur échange les identifications SSH-2 et ferme la connexion avant l’échange de clés. Aucun accès distant, shell ou transfert SFTP. |

### Restreindre l’accès au client choisi

Exemple pour un diagnostic HTTP avec le serveur `10.0.2.15` et un client unique `10.0.2.2` sur une liaison Ethernet privée. Vérifiez la politique INPUT et adaptez les deux adresses avant d’ajouter une règle temporaire.

```text
iptables -L INPUT
iptables -A INPUT -i eth0 -p tcp -s 10.0.2.2/32 -d 10.0.2.15/32 --dport 18080 -j ACCEPT
```

Pour SSH, `sshd test` contrôle l’image locale sans démarrer le processus. Vérifiez `running` et `listening` dans `sshd status --json`. Le diagnostic exige aussi une approbation valide liée à l’IPv4 et à la MAC du pair. Vérifiez la demande en attente avant toute approbation.

## Fermer le laboratoire

Arrêtez le diagnostic, révoquez l’autorisation du pair et relisez `iptables -L INPUT`. Retirez uniquement la règle ajoutée avec `iptables -D INPUT <position>` en utilisant son numéro actuel à partir de 1. Restaurez la configuration sauvegardée. Vérifiez l’absence d’accès après redémarrage et conservez les résultats sans jeton ni identifiant personnel.
