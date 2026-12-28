**Français** · [English](README.en.md)

# OrbitOne OS

**Images de test x86-64 · 28 décembre 2026 · Noyau 1.3.0-alpha.1**

**En développement** · Le [guide Glass B1, B2 et P3](docs/GLASS_B1_B2_P3.md) présente le nouveau journal de démarrage, les corrections de gel, les diagnostics radio et le pilote expérimental du pavé tactile. Ces changements ne figurent pas dans les téléchargements ci-dessous.

Choisissez Glass pour le [bureau graphique](docs/ORBIT_WORKSPACE.md) ou Server pour la console. Commencez dans une machine virtuelle isolée. Ces images sont destinées à l’évaluation. Le suffixe LTS du fichier ne garantit aucune qualification en production.

[Notes de version](docs/RELEASE_NOTES.md) · [Images de cette version](releases/v1.3.0-alpha.1/) · [Première session](docs/MASTER_BOOK.md)

| Édition | ISO · UEFI | IMG · BIOS |
| --- | --- | --- |
| Glass · bureau | [Glass ISO](releases/OrbitOne-Glass-LTS.iso) | [Glass IMG](releases/OrbitOne-Glass-LTS.img) |
| Server · console | [Server ISO](releases/OrbitOne-Server-LTS.iso) | [Server IMG](releases/OrbitOne-Server-LTS.img) |

## Vérifier puis démarrer

1. Téléchargez l’image et le fichier [SHA256SUMS.txt](releases/SHA256SUMS.txt) de la même révision. Sur GitHub, ouvrez le fichier puis sélectionnez **Download raw file**.
2. Exécutez `sha256sum OrbitOne-Glass-LTS.iso` sous Linux, `shasum -a 256 OrbitOne-Glass-LTS.iso` sous macOS ou `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` dans PowerShell. Adaptez le nom du fichier et comparez toute l’empreinte. Arrêtez en cas d’écart.
3. Pour l’ISO, choisissez UEFI. Pour l’IMG, utilisez un disque brut en mode BIOS. Après connexion, vérifiez `version`, `profile status` et `hardware qa`. Consultez les [six essais de démarrage](docs/QUALIFICATION_ORBITONE.md).

**L’écriture de l’ISO efface la clé USB. L’installation repartitionne le disque cible. Data reste en clair.** Utilisez des supports de test et conservez une sauvegarde hors ligne vérifiée.

[Manuels](docs/_index.md) · [Guide USB](docs/USB_DEPLOYMENT_GUIDE.md) · [Dépannage](docs/BOOT_TROUBLESHOOTING.md) · [Licence](LICENSE) · [Mentions tierces](THIRD-PARTY-NOTICES.md)
