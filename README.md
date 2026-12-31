[English](README.en.md)　·　[Tous les guides](docs/_index.md)　·　[Manuel hors ligne](docs/OrbitOne.html)

![OrbitOne OS · Documentation](docs/assets/obsidian-gold.svg)

# OrbitOne OS

**Alpha publique　/　1.3.0-alpha.1　/　x86-64**

OrbitOne est un système d’exploitation expérimental écrit en Rust. Choisissez **Glass** pour le bureau et la suite bureautique, ou **Server** pour administrer la machine en console. Commencez dans une machine virtuelle isolée.

**[Essayer sans installer](docs/USB_DEPLOYMENT_GUIDE.md)**　·　**[Résoudre un problème](docs/FIELD_GUIDE.md)**　·　[Fonctions et limites](docs/FEATURES.md)

Pour consulter les guides sans connexion, ouvrez le [manuel bilingue](docs/OrbitOne.html), choisissez **Download raw file** et ouvrez le fichier téléchargé dans votre navigateur.

## Choisir une image de test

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

## Suivre les évolutions

**[Aperçu de la console, des applications et de la batterie](docs/GLASS_CONSOLE.md)** · Le guide du 31 décembre présente la complétion, Nginx local, MicroPython et le panneau Énergie. Les téléchargements ci-dessus restent ceux de l’alpha du 28 décembre.

Les [six démarrages sous QEMU](docs/QUALIFICATION_ORBITONE.md) concernent les images publiques. Les [travaux B1, B2 et P3](docs/GLASS_B1_B2_P3.md) restent distincts de ces téléchargements.

[Licence](LICENSE) · [Mentions tierces](THIRD-PARTY-NOTICES.md)
