> [Manuels](_index.md) · Utiliser · **Alpha publique** · [English](en/ORBIT_WORKSPACE.md)

# Orbit Workspace 3.0

**Glass x86-64 · 1.3.0-alpha.1 · Guide des images de test**

## Essayer Glass et préparer une installation

1. Sur la [page de téléchargement](../README.md), choisissez **Glass** pour accéder au bureau et aux quatre applications intégrées. Server démarre en console. Comparez le SHA-256 complet de votre image à celui du manifeste de la même version. En cas de différence, arrêtez.
2. Commencez dans une machine virtuelle isolée, avec des documents fictifs. Démarrez l’ISO en UEFI ou attachez l’IMG comme disque brut en mode BIOS. Suivez l’assistant de première connexion et lisez la licence. Vérifiez la version et le profil avec `version` et `profile status`.
3. Pour un essai sur PC, consultez le [guide USB](USB_DEPLOYMENT_GUIDE.md) et la [procédure d’installation](OrbitOne-Procedure-Installation-BareMetal.md). **Écrire l’ISO efface la clé. Installer sur disque repartitionne la cible entière.** Utilisez un disque de test, débranchez les disques à conserver et vérifiez une sauvegarde hors ligne. Un démarrage sur clé suffit pour découvrir le bureau.
4. Appuyez sur **F7**, saisissez `otext`, écrivez quelques mots puis appuyez sur **Ctrl+S**. Rouvrez le document avec **F3**. Si Glass indique un enregistrement en mémoire, vos données peuvent disparaître à l’arrêt. Vérifiez la persistance avec un fichier témoin après redémarrage avant de vous fier au stockage.

La partition Data reste en clair. Le coffre facultatif protège une partie des documents. Consultez les [résultats de qualification](QUALIFICATION_ORBITONE.md) et le [dépannage](BOOT_TROUBLESHOOTING.md) pour les limites de cette version alpha.

Captures QEMU · [bureau clair](screenshots/orbit-workspace-light.png), [bureau sombre](screenshots/orbit-workspace-dark.png), [éditeur](screenshots/orbit-workspace-editor.png), [préférences](screenshots/orbit-workspace-preferences.png).

## Démarrage et navigation

Si la session Glass s’ouvre sur la console texte, lancez le bureau avec cette commande.

```text
gui start 1280x720
```

La fenêtre graphique nécessite un mode d’affichage compatible. Dans une VM BIOS, utilisez une carte VGA compatible BGA. Le mode TUI de secours reste simplifié.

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
| Revenir au shell | Échap, puis confirmation si nécessaire |

Les lettres et chiffres sont transmis à l'application active. Les fenêtres se déplacent par leur barre de titre et se redimensionnent depuis leur coin inférieur droit. Le dock restaure les applications réduites et rouvre les applications principales fermées.

Utilisez **F7** puis `w1`, `w2`, `w3` ou `w4` pour changer d’espace de travail. Saisissez `bsp` pour une mosaïque, `float` pour des fenêtres flottantes ou `focus` pour privilégier la fenêtre active. Utilisez `lock` pour verrouiller la session. Le panneau Wi-Fi affiche des observations locales. L’indication de batterie dépend du profil matériel reconnu.

## Console intégrée

La fenêtre exécute réellement les commandes finies du shell, notamment `echo`, `ls`, `cat`, `stat`, `date`, `uptime`, `whoami`, `id`, `hostname`, `uname`, `free`. Elle fournit aussi `cd`, `pwd`, `clear` et `help`, avec un dossier courant propre à chaque terminal.

Entrée exécute la ligne. Les flèches haut/bas rappellent l'historique. Les flèches gauche/droite, Début/Fin et Retour arrière modifient la saisie. Ctrl+L efface l'affichage, Ctrl+C annule une ligne sans sélection. PgUp/PgDn et la molette parcourent la sortie, limitée à 64 Kio, avec retour à la ligne automatique.

Cette première console intégrée n'est pas un terminal de processus général. Les commandes interactives, programmes plein écran, pipelines, redirections et tâches de fond restent accessibles dans le shell texte. Les commandes prises en charge sont indiquées par `help`. Les autres sont refusées explicitement.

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
| Menu contextuel | Clic droit ou Maj+F10, puis flèches et Entrée |
| Défiler | Molette, PgUp/PgDn ou boutons `<` / `>` à droite du chemin |

Les copies conservent les octets binaires et comprennent les dossiers. Elles refusent d'écraser une destination existante ou de copier un dossier dans lui-même. La copie accepte au plus 256 éléments, 16 niveaux, 1 Mio par fichier, 4 Mio par opération. Les écritures déjà effectuées sont retirées si une copie échoue. Le déplacement dépend des possibilités du système de fichiers. La suppression est définitive, confirmée et limitée aux fichiers et dossiers vides.

## Suite bureautique de Glass

Avec **F7**, saisissez un nom du tableau puis appuyez sur Entrée. Chaque lancement ouvre un nouveau document dans votre dossier personnel. Pour reprendre un document, utilisez **F3**. La limite est de 128 Kio par document.

| Nom dans le lanceur | Travail local | Fichier | Ctrl+Maj+X |
| --- | --- | --- | --- |
| `otext` | Texte et tableaux | `.md` | DOCX |
| `oprez` | Diaporama | `.oprez` | PPTX |
| `otab` ou `classeur` | Feuille ou classeur | `.tsv` ou `.otab` | XLSX |
| `omail` | Brouillons et rendez-vous | `.eml` | ICS pour un rendez-vous |

- **Ctrl+S** enregistre le document de travail. **Ctrl+Maj+S** crée une copie avec la même extension. **Ctrl+Maj+E** protège l’original contre l’écrasement depuis cette fenêtre. Répétez le raccourci pour lever la protection.
- **Ctrl+P** ouvre ou ferme l’aperçu dans OText, OPrez et OMail. **Ctrl+F** cherche la prochaine occurrence exacte dans ces applications. Dans OTab, il ouvre la vue Données.
- **Ctrl+V** colle dans la fenêtre d’origine. Entre deux documents de la suite, autorisez chaque transfert avec **Ctrl+Maj+V**. OTab refuse le bloc si une cellule contient une formule. La console est exclue. Le presse-papiers s’efface après 60 secondes, au verrouillage, au changement de bureau ou à la fermeture de la fenêtre source.
- **Ctrl+Maj+I** suspend ou reprend l’analyse du document actif. Si le moteur s’arrête, les modifications, l’annulation et l’enregistrement restent accessibles. Dans OTab, attendez la fin du calcul lorsque la cellule affiche des points de suspension.

### OText · composer et relire un rapport

Dans OText et OPrez, sélectionnez du texte puis utilisez **Ctrl+B**, **Ctrl+I**, **Ctrl+U** ou **Ctrl+K** pour le gras, l’italique, le soulignement ou le barré. **Ctrl+1**, **Ctrl+2** et **Ctrl+3** choisissent un niveau de titre. **Ctrl+H** bascule le titre principal, **Ctrl+L** les puces et **Ctrl+N** la numérotation.

| Tâche dans OText | Geste |
| --- | --- |
| Comparer texte et rendu | Ctrl+J dans une fenêtre d’au moins 720 pixels de large |
| Remplacer toutes les occurrences | Ctrl+Maj+F, texte exact, puis remplacement. Un champ vide les supprime. Ctrl+Z annule l’ensemble |
| Insérer un saut de page | Ctrl+Entrée sans sélection, jusqu’à 256 pages manuelles |
| Parcourir pages et titres en édition | Ctrl+PgUp ou Ctrl+PgDn pour les pages, Ctrl+Maj+↑ ou ↓ pour les titres |
| Générer ou mettre à jour le sommaire | Ctrl+M à l’emplacement choisi. Ctrl+Maj+M suit l’entrée sélectionnée |
| Relire les modifications depuis le dernier enregistrement | Ctrl+R avance d’un bloc. Vérifiez la sélection avant de restaurer ce bloc avec Ctrl+Maj+D |

Après une modification des titres, actualisez le sommaire avec Ctrl+M. Il contient jusqu’à 512 titres. En aperçu, ← et → changent de page et ↑ et ↓ font défiler le texte. L’export conserve le sommaire comme texte et reprend les sauts manuels. L’historique de révision reste local. Chaque enregistrement devient la nouvelle référence.

**Ctrl+T** crée un tableau. Pour reprendre une plage OTab, collez-la dans OText, sélectionnez les lignes et appuyez sur Ctrl+T. Prévoyez le même nombre de colonnes sur chaque ligne, de 2 à 8, sans barre verticale ni espace en bord de cellule. La première ligne sert d’en-tête. Tab et Maj+Tab passent d’une cellule à l’autre. Tab à la fin ajoute une ligne. Le tableau reste modifiable dans le DOCX.

### OPrez · préparer une présentation

1. Remplacez le titre et ajoutez une diapositive avec **Ctrl+Entrée**, jusqu’à 128. Ctrl+PgUp et Ctrl+PgDn changent de diapositive. Les vignettes sont cliquables à partir de 640 pixels de largeur. Ctrl+D duplique la diapositive et Ctrl+Maj+↑ ou ↓ la déplace avec ses notes.
2. **Ctrl+T** alterne entre Horizon, Minuit et Sienne. Ctrl+S conserve le thème. **Ctrl+M** ajoute ou sélectionne les notes. **Ctrl+J** active la révélation progressive sur la diapositive courante.
3. Lancez le diaporama avec **Ctrl+P**. →, Espace ou Entrée révèle une ligne puis avance. ← revient en arrière. Début et Fin rejoignent les extrémités. Échap revient en édition.

**Les notes restent dans le fichier .oprez.** Le diaporama, les vignettes et les exports PPTX et PDF les masquent si le marqueur des notes reste intact. Une ligne contenant seulement trois tirets ouvre une nouvelle diapositive publique. Inspectez le fichier partagé. Le PPTX reprend le thème et un fondu au clic sur les diapositives par étapes. Les exports montrent tout le texte public en une fois.

### OTab · calculer dans un classeur

**F7** puis `classeur` ouvre un classeur de 1 à 8 feuilles. Dans un TSV, **Ctrl+T** crée une copie indépendante au format `.otab`. Une feuille va de A1 à Z128 avec 256 octets par cellule. La limite de 128 Kio couvre le classeur entier.

| Tâche | Raccourci |
| --- | --- |
| Modifier une cellule ou sélectionner tout son contenu | Ctrl+M ou Ctrl+A |
| Étendre une plage | Maj+flèches |
| Additionner les cellules contiguës du dessus ou de gauche, ou calculer leur moyenne | Ctrl+K ou Ctrl+L dans une cellule vide |
| Ajouter un onglet ou changer d’onglet | Ctrl+T ou Ctrl+PgUp et Ctrl+PgDn |
| Renommer, dupliquer ou déplacer une feuille | Ctrl+R, Ctrl+D ou Ctrl+Maj+↑ et ↓ |
| Supprimer une feuille | Ctrl+Maj+D puis confirmation. Ctrl+Z annule |
| Rejoindre la première cellule ou plage citée dans une formule | Ctrl+J |

**Essai rapide.** Renommez le premier onglet Budget. Inscrivez 5 en B2 et 7 en B3. Créez une autre feuille et saisissez `=SOMME(Budget!B2:B3)`. Le résultat est 12. Un nom contenant des espaces s’écrit entre apostrophes, comme dans `='Budget annuel'!B2`. Le renommage met à jour les liens. La suppression produit `#REF!` et une dépendance circulaire produit `#CYCLE!`. Les références restent dans le même classeur. OTab calcule au millième et limite le travail à 16 384 lectures de cellules et huit niveaux de formules.

**Données et synthèses.** Sur une plage ou une cellule pour toute la feuille, appuyez sur **Ctrl+F**. Tapez du texte pour filtrer les lignes, Suppr pour vider le filtre. Ctrl+H inclut ou exclut la première ligne comme en-tête. Choisissez une colonne avec ← ou →, puis Ctrl+O pour parcourir les tris croissant, décroissant et initial. Ctrl+P regroupe les lignes par libellé. Choisissez la colonne des valeurs avec ← ou → pour afficher le nombre de lignes, le nombre de valeurs numériques, leur somme et leur moyenne.

**Graphiques.** Dans la grille, sélectionnez les montants avec leurs libellés à gauche. **Ctrl+G** affiche les barres. ↑ et ↓ font défiler la série. Dans Données ou Graphique, Échap revient à la grille et **Ctrl+B** crée un onglet de résultats figés dans le classeur. Les barres sont reproduites en texte, avec 127 points au maximum. Recréez la copie après modification des données.

### OMail · préparer un message et un rendez-vous

Glass conserve des brouillons locaux. L’application intégrée ne synchronise aucun compte et n’envoie ni message ni invitation.

- Tab et Maj+Tab parcourent les champs. Ctrl+Maj+K ajoute ou sélectionne Cc, Ctrl+Maj+B ajoute ou sélectionne Cci. Séparez jusqu’à 32 adresses simples par des virgules. L’objet est limité à 256 octets.
- **Ctrl+M** examine les 128 brouillons les plus récents à la racine du dossier personnel. Filtrez par objet, destinataire visible ou date. Ctrl+F vide la recherche, Entrée ouvre la sélection et Ctrl+N crée un brouillon. **Ctrl+D** propose les adresses récentes de À et Cc.
- **Ctrl+J** définit le rendez-vous. Saisissez par exemple `2028-02-29 14:00 60` pour une heure à 14 h UTC. La durée va de 1 à 1 440 minutes. Videz le champ pour retirer le rendez-vous. Ctrl+S enregistre et Ctrl+G affiche l’agenda chronologique.
- Avec un objet et une date, **Ctrl+Maj+X** crée un événement ICS indépendant. L’horloge et une source matérielle d’aléa doivent être disponibles. L’événement reprend l’objet, la date et la durée. Il exclut les destinataires et le corps libre du message.

### Avant de partager une copie

**Ctrl+Maj+X** utilise le format du tableau et **Ctrl+Maj+P** crée un PDF texte. Confirmez un nom libre dans votre dossier personnel. **Ces exports sont en clair, même avec le coffre actif.** Ils sont réservés au propriétaire et limités à 1 Mio. Enregistrez aussi l’original avec Ctrl+S.

- OTab exporte toutes les feuilles, y compris les lignes écartées par le filtre. Les formules XLSX sont du texte. Le PDF utilise Windows-1252.
- Le brouillon EML garde les Cci. L’aperçu et le PDF les omettent. Vérifiez le corps, qui peut encore contenir une adresse.
- Utilisez les formats de travail pour rouvrir les documents dans Glass. Les images ne proposent pas d’import direct de DOCX, PPTX ou XLSX. Contrôlez le rendu sur l’appareil destinataire.

## Récupérer un document et protéger ses versions

Glass prépare un brouillon après trois secondes d’inactivité ou trente secondes de saisie continue dans un document du dossier personnel. **Ctrl+Maj+R** ou **F7** puis `versions` ouvre le journal. Sélectionnez une entrée et validez avec Entrée. Vérifiez la copie sous son nouveau nom et enregistrez-la. Suppr puis Entrée retire l’entrée. Abandonner les modifications à la fermeture retire aussi le brouillon.

Le journal peut conserver 32 entrées, dont 16 brouillons et trois versions par chemin, dans 512 Kio. Sans coffre, il reste en clair. **Attendez la confirmation sur disque avant l’arrêt.** Une interruption peut faire perdre les changements postérieurs au dernier instantané Data confirmé.

### Coffre facultatif

1. Avec un processeur compatible RDRAND, ouvrez **F7** puis `coffre`. Notez séparément les codes personnel et de secours, hors de la machine. Chacun permet l’accès. Ils sont affichés une seule fois. Confirmez avec Entrée dans les trois minutes.
2. Le journal est chiffré à l’activation. Rouvrez et réenregistrez avec Ctrl+S les anciens documents de la suite dans votre dossier personnel. Les noms, tailles, exports et anciens instantanés restent hors de cette protection.
3. **Ctrl+Maj+L** verrouille la session. Après reconnexion, ouvrez le coffre du même compte avec l’un des codes de 32 caractères hexadécimaux. Le mot de passe du compte ne remplace pas ces codes.

Dans le lanceur, `rotation` renouvelle les codes. Gardez les anciens jusqu’à confirmation sur disque. `sauvegarde` crée une archive `Coffre.ovb` du journal et des documents déjà chiffrés, limitée à 1 Mio. Conservez le code de l’archive séparément et testez la restauration sur un support indépendant. Pour `restaurer`, préparez un compte vierge au même nom et de même UID, avec les sous-dossiers nécessaires. Placez l’archive dans son dossier personnel avant d’activer le coffre ou de créer un historique. Après vérification, conservez les nouveaux codes.

## Éditeur UTF-8

L'ouverture d'un fichier texte crée une fenêtre éditable. La saisie Unicode, les sauts de ligne et la navigation respectent les frontières UTF-8.

- Ctrl+S enregistre. Ctrl+Maj+S ouvre « Enregistrer sous ».
- Maj+flèches ou glissement à la souris sélectionnent du texte.
- Ctrl+A/C/X/V sélectionnent tout, copient, coupent et collent via le presse-papiers du bureau.
- Ctrl+Z/Y annulent/rétablissent. Début/Fin, flèches, PgUp/PgDn et molette permettent la navigation.
- La fermeture ou la sortie du bureau propose d'enregistrer, d'abandonner ou d'annuler. Entrée enregistre, Ctrl+D abandonne, Échap annule la boîte de dialogue.

Un fichier modifié ou supprimé extérieurement n'est pas écrasé silencieusement. Utilisez « Enregistrer sous ». Les fichiers binaires et les fichiers supérieurs à 128 Kio ne sont pas ouverts par l'explorateur dans l'éditeur. L'historique d'annulation contient au plus 32 états et 256 Kio de texte. Les documents ouverts ne sont pas restaurés automatiquement après redémarrage.

## Préférences et conservation

Les préférences proposent le thème sombre, le texte agrandi et le contraste renforcé. Les touches 1/2/3 basculent ces options, Entrée les enregistre et Échap ferme le panneau. La disposition des trois fenêtres principales est également sauvegardée à la fermeture du bureau et ajustée à la résolution au chargement.

Le fichier utilisateur est `$HOME/.orbit-workspace`. Avec un disque de données configuré, attendez la fin de l’écriture de l’instantané des documents et préférences avant l’arrêt. Sans disque de données, le bureau indique explicitement que l'enregistrement reste en mémoire. Aucun formatage automatique n'est effectué. Les permissions habituelles du VFS restent appliquées.

## Souris et vérification

Les souris PS/2 standard et IntelliMouse sont prises en charge. La négociation IntelliMouse active la molette. Les souris USB HID compatibles **boot protocol** sont raccordées au pilote xHCI natif pour les mouvements et trois boutons. Le mode boot USB ne transmet pas la molette. Bluetooth, pavés tactiles, gestes et tous les formats HID propriétaires ne sont pas couverts par cette implémentation. La validation sur machines physiques reste nécessaire.

Le rendu et les événements souris s'exécutent dans la boucle principale, hors interruptions matérielles. Les commandes du terminal sont exécutées sans conserver le verrou du bureau.

## Polices

Les masques DejaVu Sans sont embarqués. Aucune bibliothèque de polices n'est nécessaire à l'exécution. Voir [la licence](gui-font-LICENSE). Les caractères hors Latin-1 utilisent le rendu Unicode bitmap existant. La couverture typographique reste celle de ces polices.

## En cas de gel

**Essai de stabilité** · Sur une session de test, ouvrez puis fermez Fichiers, Console, Moniteur et Réglages après avoir enregistré votre travail. Notez le délai et la dernière action si le clavier et le pointeur cessent de répondre. Les [correctifs B2 et le pilote P3](GLASS_B1_B2_P3.md) sont en développement.

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.
