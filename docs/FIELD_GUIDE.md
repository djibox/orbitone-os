> [Manuels](_index.md) · Dépanner · **Alpha publique** · [English](en/FIELD_GUIDE.md)

# Dépanner sans réinstaller

Commencez par le geste le plus simple. Notez le résultat avant de changer de périphérique. Les paragraphes **Développement P3** concernent seulement les images de développement. Vérifiez le SHA-256 du support avant de choisir une procédure.

## 1 · La clé USB est invisible

**Vérifier** — Retirez les autres clés, branchez la clé directement au PC puis ouvrez le menu de démarrage. Pour un PC UEFI, vérifiez que vous avez utilisé l’ISO hybride et comparé son SHA-256 avec le manifeste de la même révision.

**Si elle apparaît** — Sélectionnez son entrée UEFI. Attendez l’écran de licence.

**Sinon** — Essayez un autre port. En cas de doute sur le support, arrêtez. Ne modifiez aucune partition. Une nouvelle écriture effacerait la clé.

## 2 · La licence semble figée

**Vérifier** — Appuyez une fois sur ↓ sans confirmer de choix. Observez la sélection et le voyant d’alimentation.

**Si la sélection change** — Le clavier répond. Lisez le contrat avant de décider.

**Sinon** — Essayez un clavier USB filaire. Si le PC s’éteint, notez le dernier message affiché et suspendez l’essai.

**Développement P3** — Sur l’écran principal de licence, F2 ouvre le journal. Échap le ferme. Notez la première étape en échec.

## 3 · Le pavé tactile ne répond pas

**Vérifier** — Ouvrez la Console Glass avec F1 et lancez `hardware qa`. Glissez un doigt sur le pavé pendant cinq secondes. Testez ensuite le TrackPoint seul, puis une souris USB seule.

**Si seul le TrackPoint répond** — Utilisez-le pour continuer. Le compteur `ps2_motion` peut varier avec le TrackPoint même si le pavé reste inactif.

**Sinon** — Si le clavier se bloque également, consultez la fiche 4. Aucun formatage n’est nécessaire.

**Développement P3** — Lancez `hardware touchpad`. À `needs_test` uniquement, un administrateur peut lancer `hardware touchpad test`. Attendez deux secondes et relisez l’état. À `ready`, vérifiez le mouvement du curseur et la hausse de `i2c_motion` sur le pavé seul. Testez le clic séparément. En cas de dérive, `hardware touchpad off` suspend la lecture I²C.

## 4 · Le bureau se fige

**Vérifier** — Regardez si l’horloge avance, déplacez le pointeur puis essayez F1. Notez le délai depuis la connexion et la dernière fenêtre utilisée.

**Si la Console répond** — Enregistrez les documents accessibles. Fermez seulement la fenêtre concernée avec Ctrl + W puis vérifiez le clavier.

**Sinon** — Notez les appareils USB branchés et la dernière action. Masquez les données personnelles sur les photos. Une extinction forcée peut faire perdre les changements en mémoire.

## 5 · Le Wi-Fi ne se connecte pas

**Vérifier** — Dans le shell, lancez `wifi status`. Relevez le modèle du contrôleur et l’état de la liaison.

**Si un réseau est visible** — Vérifiez l’interface et l’adresse avec `ifconfig`. Le nom d’un réseau ne confirme aucune connexion.

**Sinon** — Prévoyez un adaptateur Ethernet compatible. L’Intel 8086:51f0 reste sans association Wi-Fi native.

**Développement P3** — Maintenir W au lancement du chargeur UEFI demande un relevé sur firmware WiFi2. Après connexion, `wifi status --json` indique le résultat. `uefi_scan=complete` confirme le relevé au démarrage. Masquez les noms de réseaux avant partage.

## 6 · Le Bluetooth reste introuvable

**Vérifier** — Utilisez un clavier intégré ou USB pour accéder à la session. L’alpha publique ne prend pas en charge l’appairage Bluetooth.

**Si vous avez un récepteur USB** — Vérifiez si le périphérique fonctionne en mode USB HID.

**Sinon** — Conservez un périphérique filaire. L’audio et les périphériques de saisie Bluetooth restent indisponibles.

**Développement P3** — Dans Glass, ouvrez F8 puis B en session administrateur. Appuyez sur 1 et attendez que le contrôleur soit prêt. Appuyez sur 2 pour écouter les annonces, sur 3 pour arrêter, puis sur Échap pour revenir. `bluetooth status --json` indique l’état du contrôleur USB HCI.

## 7 · Mes fichiers ont disparu

**Vérifier** — Arrêtez toute écriture sur le support concerné. Vérifiez le compte, le dossier et le support de démarrage. Une session en mémoire peut perdre ses données après redémarrage.

**Si une sauvegarde existe** — Restaurez une copie sur un autre support et ouvrez un fichier témoin avant de reprendre le travail.

**Sinon** — Conservez le disque en l’état. Évitez tout formatage, installation ou synchronisation. Demandez une assistance en indiquant le mode de démarrage et le dernier emplacement connu.
