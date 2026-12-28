> **Français** · [English](en/USB_DEPLOYMENT_GUIDE.md)

# Préparer un support USB de test

Deux ISO peuvent porter le même nom et afficher la même version. Comparez l’empreinte complète avant toute écriture et conservez le manifeste avec l’image. Les [tests B1, B2 et P3](GLASS_B1_B2_P3.md) nécessitent un support de développement.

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
