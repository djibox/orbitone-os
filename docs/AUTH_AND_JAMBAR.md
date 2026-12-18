> **Langue :** **Français** | [English](en/AUTH_AND_JAMBAR.md)

# OrbitOne — Authentification Obligatoire, Politique de Mots de Passe & Commande `jambar`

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

#### Configuration de la console hôte & Dépannage encodage (Mojibake Windows)

Le noyau OrbitOne transmet tous ses flux série (bannières, boîtes d'encadrement, puces et invites) directement en flux d'octets UTF-8. Si le terminal hôte décode ces octets avec une page de code OEM DOS (CP437 ou CP850 par défaut sous Windows), un phénomène de *mojibake* apparaît :

| Caractère émis par OrbitOne | Octets UTF-8 | Rendu corrompu (CP437) |
| :--- | :--- | :--- |
| `é` (ex. *Sécurisé*, *opérationnel*) | `0xC3 0xA9` | `├` |
| `è` (ex. *Système*, *accès*) | `0xC3 0xA8` | `├¿` |
| `à` (ex. *mis à jour*) | `0xC3 0xA0` | `├á` |
| `─` (bordure horizontale) | `0xE2 0x94 0x80` | `ΓöÇ` |
| `│` (bordure verticale) | `0xE2 0x94 0x82` | `Γöé` |
| `╭` / `╰` (coins arrondis) | `0xE2 0x95 0xAD` / `0xAF` | `Γò¡` / `Γò░` |
| `█` (bloc logo) | `0xE2 0x96 0x88` | `Γûê` |
| `·` (séparateur médian) | `0xC2 0xB7` | `┬╖` |
| `` / `Oui` / `` (symboles) | 3 ou 4 octets UTF-8 | `Γ£ª` / `Γ£ö` / `Γî¿` |

**Correction sous Windows (PowerShell 5.1 / 7+) :**

1. **Session ponctuelle :** Avant de démarrer QEMU ou `cargo run`, passez la console en UTF-8 :
   ```powershell
   chcp 65001
   [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
   $OutputEncoding           = [System.Text.Encoding]::UTF8
   ```

2. **Automatisation permanente dans le profil PowerShell :**
   Ouvrez ou créez le profil utilisateur (`notepad $PROFILE`) et ajoutez :
   ```powershell
   $OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
   chcp 65001 > $null
   ```

3. **Environnement de terminal recommandé :** Utilisez **Windows Terminal** (standard sur Windows 11) avec une police prenant en charge les cadres et symboles Unicode complets (*Cascadia Code*, *JetBrains Mono*, *Consolas* ou une *Nerd Font*). Évitez l'ancienne console hôte `conhost.exe` avec police raster bitmap.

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

### Bluetooth : non implémenté

Le dépôt ne contient pas encore de pile Bluetooth HCI, L2CAP, SDP/GATT ni de
mécanisme d'appairage et de chiffrement HID/HOGP. Le transport USB HID ne remplace
pas cette pile radio. Aucun adaptateur/clavier Bluetooth n'étant disponible pour
cette intervention, aucune connexion radio n'est validée. Il ne faut donc pas
présenter Bluetooth comme opérationnel. Un récepteur qui expose déjà un clavier
USB HID utilise le chemin USB ; cela ne constitue pas un support Bluetooth natif.

### Validation et maintenance

`bash scripts/test_lib_unit.sh` couvre les tables, l'identification sans choix
arbitraire, UTF-8 invalide, l'édition Unicode, les secrets bornés, la police,
la composition, les IME, les rapports HID/NKRO, les identifiants séparés, les
rapports LED et la conservation des mappings lors de la division de grandes pages.

Après `cargo bootimage` :

```sh
python3 scripts/test_keyboard_qmp.py --layout 1 --usb --unicode --ime --hotplug --hotplug-cycles 20
python3 scripts/test_keyboard_qmp.py --layout 1 --unicode
python3 scripts/test_keyboard_qmp.py --layout 29 --unicode
python3 scripts/test_unicode_serial.py
```

Ces tests QEMU utilisent des copies temporaires du noyau et un disque jetable.
Ils vérifient les IRQ PS/2, l'identification/menu, la connexion, les mots de passe
accentués, les commandes multilingues et la restauration après démarrage à froid.
Les indices 0 à 35 suivent l'ordre du menu moins un.

Régénération des données (outils de développement uniquement) :

```sh
python3 tools/generate_keyboard_tables.py
python3 tools/generate_unicode_widths.py
python3 tools/generate_console_font.py
```

Les générateurs utilisent les données système de développement. Les tables
embarquées sont versionnées et n'ajoutent aucune dépendance à l'exécution.
Les notices associées sont dans `keyboard-tables-LICENSE`,
`compose-tables-LICENSE`, `unicode-data-LICENSE` et `console-font-LICENSE`.

## 1. Authentification obligatoire au démarrage

Depuis cette version, **toute session interactive sous OrbitOne démarre verrouillée** (`[LOCKED: login required]`). Aucune commande d'administration ou d'accès aux données ne peut être exécutée avant l'authentification par `login <utilisateur> <mot_de_passe>`.

- Seules les commandes minimales de connexion/diagnostic (`login`, `help`, `clear`, `status`, `shutdown`, `reboot`) sont accessibles avant ouverture de session.
- Pour fermer et reverrouiller une session : `logout`.

---

## 2. Compte administrateur provisionné à l'installation

Lors de l'installation bare-metal (`install target`) ou à l'initialisation système, le compte administrateur (`UID 0`) est provisionné avec :

- **Utilisateur** : `root`
- **Mot de passe initial** : aucun secret par défaut n'est intégré à l'image.
- **Configuration au premier démarrage** : saisir `root`, valider le champ mot de passe vide, puis choisir et confirmer un mot de passe conforme à la politique ci-dessous. Le compte reste verrouillé jusqu'à cette étape.
- **Persistance automatique sur partition Ext2 installée** : après `install target 0 --confirm --force`, tout changement de mot de passe (`passwd` ou premier login) est immédiatement écrit sur la partition GPT Root Ext2 (`/home/root/.auth_state`, `/etc/shadow`, `/etc/passwd`) et rechargé automatiquement à chaque démarrage. Les redémarrages suivants affichent directement l'écran d'utilisateur connu (`Login direct`) sans rejouer le premier démarrage.

---

## 3. Politique de mots de passe (Complexité, Longueur & Expiration)

Tout nouveau mot de passe (`useradd`, `passwd`) doit respecter les règles suivantes ([auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/auth.rs)) :

| Critère | Valeur / Règle |
| :--- | :--- |
| **Longueur minimale** | **12 caractères** (`PASSWORD_MIN_LENGTH = 12`) |
| **Complexité** | Au moins **1 majuscule**, **1 minuscule**, **1 chiffre** et **1 caractère spécial** |
| **Interdiction triviale** | Ne doit pas contenir le nom d'utilisateur |
| **Expiration** | **90 jours** par défaut (`DEFAULT_PASSWORD_MAX_AGE_DAYS = 90`), renouvellement forcé à l'échéance |
| **Anti-bruteforce** | Verrouillage automatique (`faillock`) après **5 échecs** (`MAX_FAILED_ATTEMPTS = 5`) |

---

## 4. Élévation de privilèges avec `jambar` (équivalent de `sudo`)

Sous OrbitOne, les commandes nécessitant les privilèges `root` (`UID 0`) — comme `install`, `useradd`, `userdel`, `usermod`, `groupadd`, `fdisk`, `fsck`, `mount`, `umount`, `firewall`, `route` ou `share peer ...` — doivent être précédées de **`jambar`** lorsqu'on utilise un compte standard ([su.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/su.rs)) :

```sh
# Exécuter une commande avec privilèges administrateur
jambar share peer allow 10.0.2.2 rw

# Lister les droits jambar actifs et l'état du jeton
jambar -l

# Révoquer le jeton d'élévation temporaire
jambar -k
```

- Lorsqu'une règle autorise la commande avec authentification, OrbitOne affiche une invite `[sudo]` et demande le mot de passe `root` après Entrée. La saisie est masquée, limitée à trois essais et n'est pas ajoutée à la ligne de commande.
- Le mot de passe valide ouvre un jeton temporaire ; `jambar -k` le révoque immédiatement.
- La politique d'autorisation est stockée dans `/etc/jambarers` (et `/etc/sudoers` pour compatibilité).
- Un jeton temporaire évite de ressaisir le mot de passe pendant la fenêtre `SUDO_TICKET_TTL_TICKS`.
- Toutes les exécutions `jambar` sont journalisées dans le log d'audit (`/var/log/auth.log`).

