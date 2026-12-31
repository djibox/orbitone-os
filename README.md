[English](README.en.md)　·　[Tous les guides](docs/_index.md)　·　[Manuel hors ligne](docs/OrbitOne.html)

![OrbitOne OS · Documentation](docs/assets/obsidian-gold.svg)

# OrbitOne OS

**Alpha publique　/　1.3.0-alpha.1　/　x86-64**

OrbitOne est un système d’exploitation expérimental écrit en Rust. Choisissez **Glass** pour le bureau et la suite bureautique, ou **Server** pour administrer la machine en console. Commencez dans une machine virtuelle isolée.

**[Essayer sans installer](docs/USB_DEPLOYMENT_GUIDE.md)**　·　**[Résoudre un problème](docs/FIELD_GUIDE.md)**　·　[Fonctions et limites](docs/FEATURES.md)

Pour consulter les guides sans connexion, ouvrez le [manuel bilingue](docs/OrbitOne.html), choisissez **Download raw file** et ouvrez le fichier téléchargé dans votre navigateur.

**[Préversion R8 du 31 décembre](releases/preview-r8/)**　·　[Tester la console et Nginx](docs/GLASS_CONSOLE.md)　·　[Empreintes R8](releases/preview-r8/SHA256SUMS.txt)

## Alpha du 28 décembre 2026

| Édition | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass · bureau | [Glass ISO](releases/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/OrbitOne-Glass-LTS.img) |
| Server · console | [Server ISO](releases/OrbitOne-Server-LTS.iso) | [Server IMG](releases/OrbitOne-Server-LTS.img) |

[Notes de version](docs/RELEASE_NOTES.md) · [Images de cette version](releases/v1.3.0-alpha.1/) · [Première session](docs/MASTER_BOOK.md)

> [!WARNING]
> L’écriture efface la clé USB. Une installation repartitionne le disque cible et laisse Data en clair. Utilisez un support vide et une sauvegarde vérifiée. La mention LTS dans le nom des images ne garantit aucun support de production.

Utilisez **Download raw file** pour enregistrer l’image et son [manifeste SHA-256](releases/SHA256SUMS.txt). Exécutez `sha256sum OrbitOne-Glass-LTS.iso` sous Linux, `shasum -a 256 OrbitOne-Glass-LTS.iso` sous macOS ou `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` dans PowerShell. Adaptez le nom du fichier et comparez toute l’empreinte. Arrêtez en cas d’écart.

## Découvrir Glass

Appuyez sur **F7**, saisissez `otext` et validez. Enregistrez un document de test avec **Ctrl + S** puis retrouvez-le avec **F3**.

[![Aperçu du bureau Glass sous QEMU](docs/screenshots/orbit-workspace-dark.png)](docs/ORBIT_WORKSPACE.md)

[Bureau et bureautique](docs/ORBIT_WORKSPACE.md) · [Administration Server](docs/ADMIN_MASTERBOOK_SERVICES_RESEAUX.md) · [Commandes](docs/fr/reference/command-reference.md)

## Tester la préversion R8 du 31 décembre 2026

Les [images R8](releases/preview-r8/) améliorent la gestion des ports USB et les contrôles de démarrage des radios Intel. Elles conservent la console, la jauge de batterie et les applications de [Glass](docs/GLASS_CONSOLE.md). Sur un ThinkPad L14, essayez l’ISO en UEFI sans réinstaller le SSD. Ces images natives ne contiennent pas les microcodes radio Intel. La connexion Wi-Fi AX211 reste indisponible. Le fonctionnement du Bluetooth et du pavé tactile sur le portable reste à vérifier.

| Préversion | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass | [Glass ISO](releases/preview-r8/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/preview-r8/OrbitOne-Glass-LTS.img) |
| Server | [Server ISO](releases/preview-r8/OrbitOne-Server-LTS.iso) | [Server IMG](releases/preview-r8/OrbitOne-Server-LTS.img) |

Vérifiez les fichiers avec le [manifeste SHA-256 de R8](releases/preview-r8/SHA256SUMS.txt). L’alpha du 28 décembre présentée plus haut utilise les mêmes noms de fichiers et le même numéro de version. Gardez chaque série dans un dossier distinct.

[Préversion précédente R7](releases/preview-r7/)

[Licence](LICENSE) · [Mentions tierces](THIRD-PARTY-NOTICES.md)
