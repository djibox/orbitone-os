> [Manuels](_index.md) · Sécuriser · **Alpha publique** · [English](en/AUTH_AND_JAMBAR.md)

# OrbitOne — Authentification Obligatoire, Politique de Mots de Passe & Commande `jambar`

Dans OrbitOne OS 1.3.0-alpha.1, vérifiez la disposition du clavier avant de saisir un secret. Entrez les mots de passe uniquement dans les champs masqués.

[Périmètre des essais et critères de livraison](QUALIFICATION_ORBITONE.md)

## Claviers et saisie multilingue

Les claviers PS/2 et USB HID natifs (xHCI) disposent de **36 dispositions**. Sans configuration,
le système demande des caractères publics (d'abord `1`), compare leurs positions
et leurs modificateurs, puis choisit une disposition si la correspondance est
unique. Ces échantillons ne sont pas transmis à la connexion. Une correspondance
ambiguë demande un choix explicite via F9. Une erreur de frappe peut fausser le
résultat ; utilisez F10 pour recommencer.

- **F6** : faire défiler les modes IME : désactivé, hiragana, katakana, hangul.
- **F8** : basculer temporairement entre la disposition choisie et US QWERTY,
  en conservant le texte déjà saisi. Utile pour saisir `root` sur un clavier
  russe, mélanger commandes latines et arguments non latins ou composer un
  mot de passe utilisant plusieurs écritures. Le choix mémorisé reste inchangé. La bascule désactive temporairement l’IME
  et le restaure au retour dans le groupe principal.
- **F9** : afficher le menu des 36 dispositions et entrer leur numéro, puis
  Entrée. Les positions de la rangée numérique et le pavé numérique sont
  reconnus indépendamment de la disposition (Maj facultatif).
- **F10** : relancer l'identification guidée.
- **F12** : passer à la disposition suivante.
- **Échap pendant l'identification ou le menu** : annuler sans enregistrer.

F9, F10 et F12 effacent les saisies partielles et les secrets. Le nom de compte
déjà validé est conservé si le système attend son mot de passe ; une confirmation
de nouveau mot de passe repart de la première saisie. F8 est une bascule de groupe
explicite qui conserve la saisie. Une touche morte en attente est annulée lors
d'un changement de disposition, d'un Ctrl+C ou d'une validation.
Les raccourcis conservent leurs actions existantes dans OrbitGUI.

| Numéros | Dispositions |
| --- | --- |
| 01–06 | US, français, belge, suisse français, allemand, britannique |
| 07–12 | français Mac, Dvorak, Colemak, espagnol, italien, portugais |
| 13–18 | US international, US Mac, canadien multilingue, suisse allemand, BÉPO, brésilien ABNT2 |
| 19–24 | néerlandais, suédois, norvégien, danois, finlandais, polonais |
| 25–30 | tchèque, slovaque, hongrois, roumain, turc, russe |
| 31–36 | ukrainien, grec, arabe, hébreu, japonais JIS, coréen |

### Unicode, accents et édition

Les tables sont générées avec libxkbcommon et xkeyboard-config : base, Maj,
AltGr/Option et Maj+AltGr/Option, avec une table distincte pour Verr. Maj.
Le comportement des accents et de Verr. Maj suit ainsi les données XKB.
Les voyants PS/2 de Verr. Maj et Verr. Num sont synchronisés par une commande
non bloquante ; un clavier qui ne répond pas désactive cette mise à jour sans
bloquer la saisie. Les touches Ctrl gauche/droite restent indépendantes et la
séquence Pause ne modifie pas Verr. Num. Option est reconnu sur les dispositions
Mac ; Ctrl+Alt peut servir d'AltGr.
Les touches mortes sont conservées et 730 compositions à deux touches sont
embarquées (par exemple `^` puis `a` donne `â`, `^` puis Espace donne `^`).
Un retour arrière annule d'abord l'accent en attente. Une combinaison inconnue
émet l'accent espacé et le caractère suivant, sans perdre le texte.

La saisie UTF-8 fonctionne au clavier et sur la console série. Insertion,
flèches, Suppr, retour arrière et historique conservent les frontières UTF-8.
Les champs secrets ajoutent un caractère entier ou le refusent si la capacité
est insuffisante ; un retour arrière efface le caractère entier et ses octets.
Les secrets sont masqués à raison d'une étoile par caractère. Ctrl+U efface
la saisie et Ctrl+W le mot précédent, en effaçant les octets retirés ; Ctrl+L
redessine le champ sans dévoiler le secret. La longueur
minimale des mots de passe est comptée en caractères, pas en octets ; les règles
de complexité restent applicables et reconnaissent les majuscules/minuscules
Unicode. Aucune normalisation des mots de passe n'est appliquée : les séquences
Unicode différentes restent des mots de passe différents.

L'affichage framebuffer dispose d'une police Unicode couvrant notamment les
accents latins, l'euro, le grec et le cyrillique. Le mode texte VGA garde ses
glyphes CP437 et utilise `?` pour les glyphes absents. La sortie série conserve
l'UTF-8, avec le rendu fourni par le terminal hôte. Les largeurs de colonnes
sont calculées à partir de la base Unicode, avec caractères combinants de
largeur nulle et caractères larges de deux colonnes.

#### Console série sous Windows

Si les accents ou les bordures sont illisibles, sélectionnez UTF-8 dans le terminal hôte avant de lancer la machine virtuelle. Vérifiez avec un texte public puis choisissez une police couvrant les caractères voulus. Le mode texte VGA conserve ses propres limites.

### Mémorisation

La disposition principale est enregistrée dans `/home/root/.keyboard_layout`
(root, 0600), puis un instantané est envoyé au disque de données. Sans disque,
la sélection reste en VFS pour ce démarrage, avec un diagnostic explicite.
Une configuration absente ou invalide relance l'identification. Après changement
de clavier, utilisez F10 : les événements PS/2 n'identifient pas le modèle.

### Limites réelles

La détection universelle sans interaction n'est pas possible : PS/2 transmet
les positions physiques et le `bCountryCode` USB HID peut être absent ou ne pas
distinguer les variantes. Voir la [spécification USB HID, section 6.2.1](https://www.usb.org/sites/default/files/hid1_11.pdf).
L'identification utilise seulement les échantillons ASCII directement disponibles
sur toutes les dispositions encore candidates ; certaines variantes nécessitent F9.

### USB natif et NKRO

Le transport xHCI initialise des anneaux DMA et des contextes de périphériques,
énumère les claviers raccordés aux ports racine et lit leurs endpoints interrupt IN.
Le pilote travaille dans la boucle principale ; les interruptions clavier PS/2 ne
sont pas utilisées pour le chemin USB. Il gère le maintien des touches, leur
répétition, les modificateurs par périphérique, les voyants via les rapports de
sortie HID, le débranchement et le rebranchement. Les pages DMA d'un clavier sont
libérées après confirmation de Disable Slot ; un arrêt non confirmé conserve les
pages, dans une limite bornée, pour éviter tout accès DMA à de la mémoire libérée.
Les anciennes grandes pages du bootloader sont divisées en préservant leurs
mappings et l'attribut PAT, afin de mapper les registres MMIO sans cache.

Le format est dérivé du descripteur HID plutôt que supposé sur huit octets :
rapports Boot, tableaux de touches, bitmaps NKRO, identifiants de rapports,
modificateurs sur un identifiant séparé et bourrage constant sont pris en compte.
Un rapport d'erreur/rollover ou un rapport non clavier ne relâche pas toutes les
touches. Les tailles et parcours de descripteurs sont bornés. Un clavier Boot dont
le format de rapport n'est pas pris en charge utilise le protocole Boot explicite.

Si `bCountryCode` fournit une localisation reconnue et qu'aucune préférence n'est
enregistrée, un profil conventionnel de ce pays peut être sélectionné. Cette
métadonnée ne distingue pas toutes les variantes (Mac, Dvorak, etc.) : F9 reste
prioritaire pour corriger le choix. Aucune déduction n'est faite à partir d'un
mot de passe et aucun essai automatique de plusieurs traductions n'est effectué.

La validation actuelle porte sur QEMU xHCI avec PS/2 désactivé et sur des fixtures
NKRO. Les concentrateurs externes, les contrôleurs EHCI/OHCI/UHCI, la reprise
après veille et tous les modèles physiques ne sont pas couverts. Ce pilote
clavier n'ajoute pas de pilote USB de stockage ou de souris.

### IME kana et hangul

Le prompt affiche le mode IME actif. F6 active des méthodes de saisie sans dictionnaire : romaji vers hiragana ou
katakana et clavier coréen deux jeux (2-beolsik) vers syllabes hangul.
La préédition visible est remplacée à chaque frappe ; Retour arrière revient à
l'étape précédente. Une validation ou un déplacement du curseur termine la
composition. Les remplacements sont vérifiés avant de modifier les buffers :
une capacité insuffisante rejette la frappe entière. Les frappes brutes en attente
sont effacées à la validation ou à l'annulation, y compris dans un champ secret.
Les touches USB LANG1/Hangul et hiragana/katakana sont reconnues.

Exemples : `konnichiha` → `こんにちは`, `gakkou` → `ガッコウ` en katakana,
`dkssudgktpdy` → `안녕하세요` en hangul. La console série reçoit directement les
caractères Unicode du terminal hôte, sans leur appliquer une seconde translittération.
La conversion kanji/hanja, le pinyin et les dictionnaires de candidats ne sont pas
implémentés. Le texte produit reste UTF-8 ; les glyphes CJK absents de VGA/du
framebuffer nécessitent un terminal série doté de la police correspondante.
La mise en forme arabe/hébraïque, le rendu bidirectionnel, les graphèmes complexes
et les séquences d'emoji ne sont pas intégralement gérés. L'éditeur efface des
scalaires Unicode, pas des graphèmes complets.

### Bluetooth

Pour la première connexion, prévoyez un clavier intégré fonctionnel ou USB filaire. Même la [découverte BLE en développement](GLASS_B1_B2_P3.md) ne prend pas en charge l’appairage.

La connexion Bluetooth native reste indisponible. Un récepteur qui expose un clavier USB HID utilise le pilote USB.

## Première connexion

1. Utilisez un support de test. Lisez la licence affichée. Une fois acceptée, Glass peut présenter une connexion graphique. Server présente la console.
2. Pour une toute première configuration, entrez `root` dans le champ utilisateur. À la première invite de mot de passe, validez le champ vide pour accéder à la création du secret. Aucun mot de passe par défaut n’est fourni.
3. Choisissez un mot de passe unique, puis confirmez-le. Pour un compte déjà configuré, entrez le mot de passe existant à l’invite masquée. Pour changer votre secret, utilisez `passwd`. Quittez la session avec `logout`.
4. Vérifiez la [persistance](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) avant d’éteindre la machine. En l’absence de stockage persistant, la configuration peut être perdue. Si un disque connu affiche `persistence locked`, conservez le support intact avant toute tentative de récupération.

## Politique de mot de passe

Choisissez au moins **12 caractères** comprenant une majuscule, une minuscule, un chiffre ASCII et un signe de ponctuation ASCII. Le nom du compte ne doit pas apparaître dans le secret. La durée de validité par défaut est de 90 jours. Cinq échecs d’authentification entraînent un verrouillage. Vérifiez la disposition du clavier avant de réessayer.

## Élévation avec `jambar`

- Consultez les règles et l’état du jeton avec `jambar -l`. Si aucune règle ne couvre la commande, son exécution est refusée.
- Pour une commande autorisée, faites précéder son nom de `jambar`. Si une authentification est requise, l’invite masquée demande le mot de passe de root. Ne partagez jamais ce secret et n’inscrivez aucun mot de passe dans la commande.
- Révoquez le jeton temporaire avec `jambar -k`, puis vérifiez son état avec `jambar -l`.
- Les administrateurs peuvent vérifier les événements d’autorisation et de refus dans `/var/log/auth.log`. Les commandes peuvent y apparaître avec leurs arguments.
