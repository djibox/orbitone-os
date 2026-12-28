> [Manuels](_index.md) · Administrer · **Alpha publique** · [English](en/WINDOWS_CLIENT_TESTING_GUIDE.md)

# OrbitOne OS — Essais depuis Windows 10 ou 11

**1.3.0-alpha.1** · Ce protocole permet de relever les résultats sur un poste Windows de laboratoire. La jonction à un domaine et la compatibilité complète SMB restent à qualifier. N’utilisez ni poste de production, ni compte réel, ni données sensibles.

[Configuration](services-configuration-guide.md) · [Accès des pairs](LAN_ZERO_TRUST_PEER_AUTH.md) · [Résultats et limites](QUALIFICATION_ORBITONE.md)

## Préparation

1. Reliez une VM OrbitOne Server et un client Windows à un segment Ethernet isolé. Relevez la version de Windows, ses règles de sécurité et les deux adresses IPv4. Les exemples supposent le serveur `192.168.10.2` et le client `192.168.10.20`.
2. Sur OrbitOne, vérifiez `profile status`, `ifconfig` et `iptables -L INPUT`. Préparez les exemples de partage public en lecture seule et de serveur HTTP intégré du guide de configuration. Créez un fichier factice `/tmp/share/lecture.txt` et une page de test `/var/www/index.html`.
3. Contrôlez `config status --json`, `share list --json`, `httpd status --json` et `share peer list`. Limitez les règles temporaires du pare-feu au seul client Windows et aux ports concernés.
4. Conservez les exigences de signature et d’authentification du poste. Laissez l’accès invité désactivé.

## Essais depuis Windows

Avant l’approbation, demandez `http://192.168.10.2:8080/` dans le navigateur. Notez le refus et vérifiez la demande en attente sur OrbitOne. Après vérification du client, exécutez `share peer allow 192.168.10.20 ro 300` sous root.

| Essai | Observation à consigner |
| --- | --- |
| Page publique | Actualisez la page sans cache. Comparez le texte au fichier de test. Un code 404 peut indiquer un fichier manquant. |
| Administration | Demandez `/api/status` sans jeton. Vérifiez le refus. Ne transmettez aucun jeton sur HTTP en clair. |
| Partage | Ouvrez `\\192.168.10.2\public` dans l’Explorateur avec un compte de test autorisé. Si la lecture fonctionne, comparez le contenu de `lecture.txt` et vérifiez le refus de création d’un fichier vide. |
| Compatibilité | Si la politique Windows refuse la session, relevez le message exact et arrêtez cet essai. N’activez pas SMB1 et ne réduisez pas les protections du poste. |

## Fin de session

Fermez les connexions du client. Exécutez `share peer revoke 192.168.10.20` et vérifiez le refus sur une nouvelle requête. Restaurez la configuration et les règles initiales. Consignez séparément les résultats HTTP, SMB et de révocation. Un port joignable ne valide pas une jonction de domaine.
