> [Manuels](_index.md) · Approfondir · **Aperçu P3** · [English](en/GLASS_B1_B2_P3.md)

# Glass · démarrage, stabilité et périphériques

**Aperçu du développement.** Les images publiques du 28 décembre 2026 ne contiennent pas les évolutions B1, B2 et P3 décrites ici. Les étapes ci-dessous concernent les images de développement. Pour utiliser l’alpha publiée, suivre les [notes de version](RELEASE_NOTES.md).

Le nom de fichier `OrbitOne-Glass-LTS.iso` et la version `1.3.0-alpha.1` sont communs à plusieurs révisions. Comparez les 64 caractères du SHA-256 avec la ligne du même fichier dans le [manifeste de l’alpha publique](../releases/v1.3.0-alpha.1/SHA256SUMS.txt). En cas de différence, vérifiez la provenance de votre téléchargement avant de démarrer.

## B1 · distinguer une attente d’un échec

Le panneau suit onze étapes. Chaque signe décrit l’opération de sa ligne. Un contrôleur USB prêt ne garantit pas qu’un clavier y réponde.

| Signe | Interprétation |
| --- | --- |
| ✓ vert `[OK]` | Opération réussie |
| … cyan `[..]` ou · gris `[ ]` | En cours ou en attente |
| i bleu `[i]` ou ? violet `[?]` | Détection à confirmer ou état inconnu |
| − gris `[-]` | Fonction désactivée |
| ! ambre `[!]` ou × rouge `[X]` | Service dégradé ou échec |

Une fois le clavier initialisé ou sur l’écran principal de licence, **F2** ouvre le journal. Parcourez-le avec **↑ / ↓**. **F2** ou **Échap** le ferme. **Entrée** dans le journal ne valide pas la licence. Après connexion, **F2** ouvre le Moniteur. Dans le shell, `bootlog --json` affiche au plus 64 événements en privilégiant les incidents. Vérifiez `dropped` avant de conclure qu’une étape manque.

Pour décrire une lenteur, chronométrez séparément l’arrivée de la licence, le passage de l’acceptation à la connexion puis celui de la validation du mot de passe au bureau. Sur trois démarrages QEMU par image, la médiane du premier repère du noyau à la licence passe de 5 433 ms sur P2 à 360 ms sur B1. Les deux intervalles suivants atteignent 106 ms et 946 ms sur B1. Le premier intervalle exclut le firmware et le chargeur. Les temps du PC physique restent à mesurer.

## B2 · vérifier que le bureau répond

Dans une session de test, ouvrez successivement la Console (**F1**), le Moniteur (**F2**) et Fichiers (**F3**). Enregistrez les données utiles et fermez chaque fenêtre avec **Ctrl + W**. Ouvrez Réglages avec **F8**, enregistrez avec **Entrée**, puis refermez avec **F8**. Déplacez le pointeur et saisissez une commande. Répétez pendant plusieurs minutes.

Les corrections concernent la sauvegarde depuis un clavier USB et le réveil du bureau en cas d’interruption du minuteur. En cas de gel, notez le délai, la dernière action, les appareils USB branchés, le mouvement de l’horloge et la réponse de chaque périphérique. La cause d’un gel sur le L14 reste à confirmer.

## B2 · vérifier les radios

- **Wi-Fi** — Maintenez **W** au lancement du chargeur UEFI et relâchez à l’entrée du noyau. Sur firmware WiFi2 compatible, la demande peut ajouter environ cinq secondes. Dans la Console, consultez `wifi status --json`. Le champ `uefi_scan` vaut `complete` si la demande a abouti, `not_requested` si elle n’a pas été reçue, `unsupported` si le protocole manque, `timeout` si le délai a expiré ou `failed` en cas d’erreur. `wifi scan` relit jusqu’à huit noms vus au démarrage. Ils peuvent apparaître sur la sortie série. Le contrôleur Intel `8086:51f0` ne permet encore ni recherche en direct ni connexion native. Prévoyez Ethernet pour les essais réseau.
- **Bluetooth LE** — En session administrateur, ouvrez **F8** puis **B**. Appuyez sur **1** et attendez que le contrôleur soit prêt. **2** lance une écoute passive d’environ huit secondes. **3** l’arrête et **Échap** revient aux réglages. Vérifiez `bluetooth status --json` dans le shell. Il faut un contrôleur USB HCI compatible avec firmware opérationnel. L’appairage, l’audio, les claviers et les souris Bluetooth restent indisponibles.

## P3 · isoler le pavé tactile du TrackPoint

Sur le ThinkPad L14 testé sous B2, le TrackPoint fonctionne. Le pavé seul ne fait pas progresser `ps2_motion`. La présence de `hid_i2c=true` dans `hardware qa` indique une piste. Le modèle exact du pavé reste à identifier.

1. Ouvrez **F1** et lancez `hardware touchpad`. Si l’état est `needs_test`, un administrateur peut lancer `hardware touchpad test` sur l’adresse déclarée. Pour `no_device`, `no_resource` ou `ambiguous`, relevez les lignes `[touchpad]`, notamment `AML` et `hint`. Évitez toute recherche manuelle d’adresse.
2. Attendez deux secondes et relancez `hardware touchpad`. Les états `power` et `reset` indiquent une initialisation en cours. À `ready`, le pilote comprend le format des données. Notez `i2c_motion`.
3. Glissez un doigt pendant cinq secondes, sans toucher au TrackPoint. Tapez **↑** puis **Entrée**. Vérifiez que le pointeur se déplace **et** que `i2c_motion` augmente. Testez ensuite le clic physique, le TrackPoint (`ps2_motion`) et la souris USB (`usb_motion`) séparément.
4. En cas de dérive ou de ralentissement, `hardware touchpad off` suspend la lecture I²C pour la session et relâche les boutons du pavé. Le TrackPoint et l’USB restent indépendants. **Ctrl + Alt gauche + flèches** déplace le pointeur, **Espace** avec les mêmes modificateurs clique. Ajoutez **Maj** pour le déplacement fin ou le clic droit.

Le pilote expérimental vise certains Lenovo à contrôleur Intel 51xx et pavé HID sur I²C ELAN ou Synaptics déclaré. Le tapotement et les gestes multipoints ne sont pas émulés. La validation sur le L14 physique reste ouverte.

Avant de transmettre un relevé, masquez les mots de passe, identifiants personnels, numéros de série, adresses et noms des appareils et réseaux. Conservez l’empreinte de l’image, le mode de démarrage, les états et les compteurs avant et après l’essai.

[Diagnostic du démarrage](BOOT_TROUBLESHOOTING.md) · [Bureau](ORBIT_WORKSPACE.md) · [Qualification de l’édition](QUALIFICATION_ORBITONE.md)

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.
