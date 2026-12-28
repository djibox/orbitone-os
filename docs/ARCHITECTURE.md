> [Manuels](_index.md) · Approfondir · **Alpha publique** · [English](en/ARCHITECTURE.md)

# OrbitOne OS — Architecture Système, Sécurité, Performance & UX

Pour interpréter un diagnostic, distinguez la détection du contrôleur, l’identification du périphérique et les événements réellement reçus. Le [guide de développement](GLASS_B1_B2_P3.md) détaille les voies PS/2, USB et HID sur I²C ainsi que la différence entre relevé UEFI et réception Wi-Fi native.

Le noyau modulaire x86-64 partage un socle entre Glass et Server. Les programmes en anneau 3 utilisent une politique par tâche, des copies utilisateur bornées et une ABI conservée lors du fork. Le verrou de synchronisation est libéré avant la restauration des interruptions. La profondeur des interruptions est suivie par processeur. La validation sur QEMU AArch64 et RISC-V porte sur les noyaux de démarrage dédiés.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

## Repères pour la version 1.3.0-alpha.1

| Composant | Fonctionnement | Vérification |
| --- | --- | --- |
| Démarrage | ISO UEFI, IMG pour BIOS classique. Les images de distribution ciblent x86-64. | Comparer les empreintes avant le démarrage, puis vérifier `version` et `profile status`. |
| Session | Glass propose [Orbit Workspace](ORBIT_WORKSPACE.md) sur écran compatible. Server utilise la console. | Si le superviseur indique `maintenance` dans `service status --json`, examiner le journal avant de réessayer avec une image de confiance. |
| Stockage | La racine installée et les instantanés de données ont des cycles distincts. | Lire le [guide de persistance](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) et consulter `storage watch --json`. |
| Réseau | La configuration d’un service, le pare-feu et les autorisations des pairs sont des contrôles distincts. | Vérifier les [services](services-configuration-guide.md) et les [autorisations LAN](LAN_ZERO_TRUST_PEER_AUTH.md). |

## Bureau et documents

Le service de mosaïque propose une disposition que Glass valide avant de déplacer les fenêtres. Le clavier et l’affichage restent sous le contrôle de Glass. En cas d’indisponibilité, les fenêtres conservent leur position.

OText, OTab, OPrez et OMail disposent chacun d’un moteur séparé en anneau 3. Seul le document actif peut être analysé. Pour les calculs entre feuilles, OTab fournit au moteur la feuille active et les cellules référencées, y compris les dépendances indirectes. Un changement de révision invalide les résultats en attente. La saisie et la sauvegarde restent possibles pendant une suspension du moteur.

Les originaux et les copies de reprise peuvent être protégés par le coffre facultatif. La partition Data, les exports et les anciennes copies en clair restent à protéger séparément. Un enregistrement en mémoire disparaît à l’arrêt sans support persistant.

## Limites de l’évaluation

Les essais en machine virtuelle couvrent des configurations précises. Vérifier séparément le matériel, le stockage après coupure et les [échanges avec les autres systèmes](UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md) avant toute décision de déploiement.
