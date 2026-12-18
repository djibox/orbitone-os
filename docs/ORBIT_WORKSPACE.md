> **Langue :** **Français** | [English](en/ORBIT_WORKSPACE.md)

# Orbit Workspace 3.0

Le bureau natif propose des fenêtres arrondies, une typographie anticrénelée, une barre des applications, des thèmes clair/sombre et une disposition compacte. Ses applications utilisent les fichiers, permissions et statistiques réels du noyau.

Captures QEMU : [bureau clair](screenshots/orbit-workspace-light.png), [bureau sombre](screenshots/orbit-workspace-dark.png), [éditeur](screenshots/orbit-workspace-editor.png), [préférences](screenshots/orbit-workspace-preferences.png).

## Démarrage et navigation

```text
gui start 1280x720
```

Le mode graphique nécessite un framebuffer BGA compatible. Le mode TUI de secours reste simplifié.

Dans QEMU, le bureau s'affiche dans la fenêtre VGA. Les options `-display none` et `-nographic` masquent cette fenêtre. Pour voir le bureau avec QEMU et garder le terminal série, lancez la VM depuis une session graphique avec `-vga std -display gtk -serial stdio`.

Appuyez sur **Échap** dans la fenêtre VGA ou sur **Ctrl+G** dans le terminal série pour revenir au shell. Si un document a été modifié, le bureau demande une confirmation dans la fenêtre VGA.

| Action | Commande |
| --- | --- |
| Console, Moniteur, Fichiers | F1, F2, F3 ou dock |
| Application suivante | Ctrl+Tab ou F6 |
| Agrandir/restaurer | F4 ou F11, bouton de fenêtre |
| Réduire | F9, bouton de fenêtre |
| Fermer une fenêtre | Ctrl+W, bouton de fermeture |
| Réorganiser | F5 |
| Lanceur | F7, logo OrbitOne |
| Préférences | F8, Ctrl+virgule ou « Réglages » |
| Thème clair/sombre | Icône soleil ou préférences |
| Texte agrandi / normal | Ctrl+plus / Ctrl+moins ou préférences |
| Revenir au shell | Échap ; confirmation si des documents sont modifiés |

Les lettres et chiffres sont transmis à l'application active. Les fenêtres se déplacent par leur barre de titre et se redimensionnent depuis leur coin inférieur droit. Le dock restaure les applications réduites et rouvre les applications principales fermées.

## Console intégrée

La fenêtre exécute réellement les commandes finies du shell : `echo`, `ls`, `cat`, `stat`, `date`, `uptime`, `whoami`, `id`, `hostname`, `uname`, `free`. Elle fournit aussi `cd`, `pwd`, `clear` et `help`, avec un dossier courant propre à chaque terminal.

Entrée exécute la ligne. Les flèches haut/bas rappellent l'historique ; gauche/droite, Début/Fin et Retour arrière modifient la saisie. Ctrl+L efface l'affichage, Ctrl+C annule une ligne sans sélection. PgUp/PgDn et la molette parcourent la sortie, limitée à 64 Kio, avec retour à la ligne automatique.

Cette première console intégrée n'est pas un terminal de processus général : commandes interactives, programmes plein écran, pipelines, redirections et tâches de fond restent accessibles dans le shell texte. Les commandes prises en charge sont indiquées par `help` ; les autres sont refusées explicitement.

## Fichiers

Cliquez pour sélectionner, puis cliquez une seconde fois sur la sélection ou appuyez sur Entrée pour ouvrir. Les dossiers sont affichés avant les fichiers. La barre d'outils et le menu contextuel donnent accès aux opérations.

| Action | Commande |
| --- | --- |
| Nouveau fichier / dossier | Ctrl+N / Ctrl+Maj+N |
| Renommer | Ctrl+F2 ou menu |
| Copier / couper / coller | Ctrl+C / Ctrl+X / Ctrl+V |
| Supprimer | Suppr, puis confirmation |
| Aller au dossier | Ctrl+L ou barre de chemin |
| Dossier parent | Retour arrière ou bouton `<` |
| Choisir un élément | Flèches haut/bas, Début/Fin |
| Menu contextuel | Clic droit ou Maj+F10 ; flèches et Entrée |
| Défiler | Molette, PgUp/PgDn ou boutons `<` / `>` à droite du chemin |

Les copies conservent les octets binaires et comprennent les dossiers. Elles refusent d'écraser une destination existante ou de copier un dossier dans lui-même. Limites : 256 éléments, 16 niveaux, 1 Mio par fichier, 4 Mio par opération. Les écritures déjà effectuées sont retirées si une copie échoue. Le déplacement dépend des possibilités du système de fichiers. La suppression est définitive, confirmée et limitée aux fichiers et dossiers vides.

## Éditeur UTF-8

L'ouverture d'un fichier texte crée une fenêtre éditable. La saisie Unicode, les sauts de ligne et la navigation respectent les frontières UTF-8.

- Ctrl+S enregistre ; Ctrl+Maj+S ouvre « Enregistrer sous ».
- Maj+flèches ou glissement à la souris sélectionnent du texte.
- Ctrl+A/C/X/V sélectionnent tout, copient, coupent et collent via le presse-papiers du bureau.
- Ctrl+Z/Y annulent/rétablissent ; Début/Fin, flèches, PgUp/PgDn et molette permettent la navigation.
- La fermeture ou la sortie du bureau propose d'enregistrer, d'abandonner ou d'annuler. Entrée enregistre, Ctrl+D abandonne, Échap annule la boîte de dialogue.

Un fichier modifié ou supprimé extérieurement n'est pas écrasé silencieusement : utilisez « Enregistrer sous ». Les fichiers binaires et les fichiers supérieurs à 128 Kio ne sont pas ouverts par l'explorateur dans l'éditeur. L'historique d'annulation contient 32 états ; les documents ouverts ne sont pas restaurés automatiquement après redémarrage.

## Préférences et conservation

Les préférences proposent le thème sombre, le texte agrandi et le contraste renforcé. Les touches 1/2/3 basculent ces options, Entrée les enregistre et Échap ferme le panneau. La disposition des trois fenêtres principales est également sauvegardée à la fermeture du bureau et ajustée à la résolution au chargement.

Le fichier utilisateur est `$HOME/.orbit-workspace`. Avec un disque de données configuré, l'enregistrement des documents et préférences déclenche un instantané persistant du VFS. Sans disque de données, le bureau indique explicitement que l'enregistrement reste en mémoire. Aucun formatage automatique n'est effectué. Les permissions habituelles du VFS restent appliquées.

## Souris et vérification

Les souris PS/2 standard et IntelliMouse sont prises en charge ; la négociation IntelliMouse active la molette. Les souris USB HID compatibles **boot protocol** sont raccordées au pilote xHCI natif pour les mouvements et trois boutons. Le mode boot USB ne transmet pas la molette. Bluetooth, pavés tactiles, gestes et tous les formats HID propriétaires ne sont pas couverts par cette implémentation. La validation sur machines physiques reste nécessaire.

```sh
bash scripts/test_lib_unit.sh
cargo bootimage
python3 scripts/test_gui_qmp.py
python3 scripts/test_gui_qmp.py --usb-mouse
bash scripts/render_gui_preview.sh
```

Le test QEMU utilise une copie jetable du noyau et un disque de données jetable. Il exerce le terminal, la création/édition/sauvegarde d'un fichier, le dialogue de modifications non enregistrées, les préférences, le lanceur, le retour au shell et le rechargement après réinitialisation matérielle. Les captures et journaux sont placés dans `/tmp/orbit-gui-qemu` ou `/tmp/orbit-gui-qemu-usb`.

Le rendu et les événements souris s'exécutent dans la boucle principale, hors interruptions matérielles. Les commandes du terminal sont exécutées sans conserver le verrou du bureau.

## Polices

Les masques DejaVu Sans sont embarqués : aucune bibliothèque de polices n'est nécessaire à l'exécution. `python3 tools/generate_gui_fonts.py` les régénère avec Pillow et DejaVu installés. Voir [la licence](gui-font-LICENSE). Les caractères hors Latin-1 utilisent le rendu Unicode bitmap existant ; la couverture typographique reste celle de ces polices.
