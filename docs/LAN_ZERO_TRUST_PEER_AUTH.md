> [Manuels](_index.md) · Sécuriser · **Alpha publique** · [English](en/LAN_ZERO_TRUST_PEER_AUTH.md)

# OrbitOne OS — Autoriser un pair du réseau local

La visibilité d’un réseau ou d’un appareil radio ne donne aucun droit de partage. Vérifiez la liaison Ethernet et l’identité du pair sur un canal indépendant avant d’autoriser un accès.

**1.3.0-alpha.1** · Testez dans un laboratoire isolé avec un poste identifié et des données fictives. Un bail DHCP ou une adresse dans le même sous-réseau n’accorde aucun droit de partage. Vérifiez [le périmètre des essais](QUALIFICATION_ORBITONE.md) et [la configuration du service](services-configuration-guide.md).

## 1. Observer le refus avant toute autorisation

Relevez `iptables -L INPUT` et `share peer list` sur OrbitOne. Depuis le client, lancez une seule requête vers le service prévu. Si le pare-feu l’arrête avant le contrôle des pairs, aucune demande ne sera nécessairement visible. Limitez toute exception au client et au port du test.

| Service | Résultat possible pour un pair non approuvé |
| --- | --- |
| HTTP ou WebDAV sur TCP 80 ou 8080 | Réponse 403 |
| SMB2 sur TCP 445 | Accès refusé |
| NFSv3 sur 2049 | Absence de réponse |
| Diagnostic SSH-2 sur TCP 10022 | Connexion refusée ou interrompue |

Une absence de réponse peut aussi signaler une erreur de routage ou un service arrêté. Vérifiez la demande en attente dans `share peer list`. Confirmez l’adresse et l’identité du client par un autre moyen. Le système d’exploitation indiqué est un indice.

## 2. Accorder un accès limité

Dans une session root locale, remplacez `192.168.10.20` par l’IPv4 vérifiée du client en attente. Cet exemple demande cinq minutes de lecture seule.

```text
share peer allow 192.168.10.20 ro 300
share peer list
```

Spécifiez toujours la portée et la durée en secondes. Sans portée reconnue, la commande peut accorder `rw`. Sans durée valide, la règle peut rester sans expiration. Réservez `rw` et `full` aux essais qui en ont besoin.

L’autorisation peut concerner plusieurs services. Imposez aussi la lecture seule sur les partages et les exports. Vérifiez les droits du compte, la lecture d’un fichier factice et le refus d’écriture. Une règle issue d’une demande en attente associe l’adresse MAC observée à l’IPv4. Le diagnostic SSH exige cette association. Il s’arrête avant l’échange de clés et ne donne aucun accès distant.

## 3. Révoquer et contrôler

Exécutez `share peer revoke 192.168.10.20`, relisez `share peer list` puis lancez une nouvelle requête depuis le client. Pour bloquer explicitement une machine, utilisez `share peer deny 192.168.10.20`. Fermez les sessions, retirez la règle temporaire du pare-feu et contrôlez les droits après chaque changement de réseau. Commencez par Ethernet. Le Wi-Fi physique reste à qualifier.
