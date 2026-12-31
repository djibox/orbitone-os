> [Manuels](_index.md) · Démarrer · **Alpha publique** · [English](en/USB_DEPLOYMENT_GUIDE.md)

# Préparer un support USB de test

**Essai sans installation** · Pour un PC UEFI avec bureau, choisissez `OrbitOne-Glass-LTS.iso`. Pour la console seule, utilisez `OrbitOne-Server-LTS.iso`. Réservez les IMG au BIOS.

1. Comparez les 64 caractères du SHA-256 au manifeste de la même révision. Sous Windows, lancez `Get-FileHash OrbitOne-Glass-LTS.iso -Algorithm SHA256` dans PowerShell en adaptant le nom du fichier. Sous macOS, utilisez `shasum -a 256` et sous Linux `sha256sum`, suivis du nom du fichier. Arrêtez en cas d’écart.
2. **L’écriture efface la clé sélectionnée.** Vérifiez son modèle et sa capacité. Dans Rufus, sélectionnez la clé vide et l’ISO. Choisissez le mode DD s’il est proposé.
3. Démarrez sur l’entrée UEFI de la clé. À la licence, lisez le contrat avant de choisir. Gardez l’installateur fermé. Si le démarrage échoue, ouvrez les [fiches de dépannage](FIELD_GUIDE.md).

Pour la [version 1.3.0-alpha.1](RELEASE_NOTES.md), utiliser une clé de test distincte. Conserver l’ancien support avec son propre manifeste.

## Choisir le bon fichier

L’ISO hybride inclut le chargeur UEFI `EFI/BOOT/BOOTX64.EFI` et le noyau `EFI/ORBITONE/KERNEL.ELF`. L’image `.img` est une copie brute de l’amorce BIOS. Renommer une image ne change pas son mode de démarrage. Le suffixe `LTS` fait partie du nom de fichier.

## Vérifier le téléchargement

Comparer le SHA-256 au [manifeste](../releases/v1.3.0-alpha.1/SHA256SUMS.txt) de la même révision. Voir les [instructions de téléchargement](../README.md). Arrêter en cas d’écart.

## Écrire et contrôler

**L’écriture efface toute la clé sélectionnée.** Débrancher les autres supports amovibles. Comparer le modèle, le numéro de série et la capacité avant et après insertion avec `lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINTS`, `diskutil list external` ou `Get-Disk`. Si l’identification reste ambiguë, arrêter.

Utiliser un outil d’écriture d’image en mode brut avec vérification, sélectionner l’ISO, puis la clé entière. Ne pas copier simplement le fichier dans une partition. Éjecter la clé après vérification.

## Persistance et démarrage

Le mode ISO ne crée pas de partition d’instantanés. Le noyau ne réserve plus la fin d’un disque vierge. Ne jamais marquer manuellement un ancien volume pour le faire reconnaître.

Sélectionner l’entrée UEFI de la clé. Vérifier le profil et le noyau avec le [guide de démarrage](BOOT_TROUBLESHOOTING.md). L’[installation sur disque](OrbitOne-Procedure-Installation-BareMetal.md) est une opération séparée.

**Vérifier la révision.** Comparez le fichier avec les [empreintes publiques](../releases/SHA256SUMS.txt). Le nom et la version peuvent être identiques à ceux d’une autre compilation. Le [guide du 31 décembre](GLASS_CONSOLE.md) décrit des fonctions en développement.
