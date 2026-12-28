> [Manuels](_index.md) · Démarrer · **Alpha publique** · [English](en/OrbitOne-Procedure-Installation-BareMetal.md)

# OrbitOne OS sur un PC de test

Avant toute écriture, démarrez sur la clé et vérifiez que vous pouvez saisir du texte et déplacer le pointeur avec chaque périphérique nécessaire. En cas de gel, interrompez la recette et suivez le [diagnostic](BOOT_TROUBLESHOOTING.md).

Révision du 28 décembre 2026 · Noyau `1.3.0-alpha.1` · Cible de développement `1.3.0-beta`

## Préparer une expérience réversible

Utiliser un PC x86-64 de laboratoire, un support de démarrage UEFI et un disque cible sacrifiable. Sauvegarder les fichiers et vérifier une restauration sur un autre support. Débrancher les disques à conserver. La procédure repartitionne la cible entière et ne propose pas de coexistence garantie avec un autre système. La partition Data reste en clair.

Commencer par le [guide USB](USB_DEPLOYMENT_GUIDE.md). Tester la même édition avec OVMF. La sonde OVMF vérifie le chargement du noyau. Elle ne reproduit ni la gravure de l’ISO ni le démarrage sans clé sur le PC.

## Vérifier avant d’écrire

1. Choisir l’entrée UEFI du support dans le menu du micrologiciel. Vérifier le mode GOP et la présence du noyau complet. L’image brute BIOS ne fournit pas le noyau complet requis.
2. Lire la licence et l’accepter uniquement si vous y consentez. Ouvrir ensuite une session root locale. En cas de doute sur l’identité du disque, arrêter la procédure.
3. Lancer les commandes suivantes dans OrbitOne. Remplacer `<idx>` par l’index correspondant au modèle et à la capacité relevés. Les index peuvent changer après redémarrage.

```text
hardware qa
install list --json
install preflight <idx> --ab --json
```

Si le disque est absent, ambigu, trop petit, verrouillé ou occupé par un autre OS, arrêter l’essai. Chaque partition Ext2 est limitée à 2 Tio. L’option `--force` autorise l’écrasement d’un OS détecté. La laisser désactivée. Le mode `install quick` exige qu’un seul disque soit détecté.

## Installer sur le disque jetable

**La première commande ci-dessous efface la cible.** L’exemple demande deux emplacements système. Pour un déploiement standard, retirer `--ab` du précontrôle et de l’installation, puis omettre le contrôle des slots.

```text
install target <idx> --ab --confirm
install verify <idx>
install slot status <idx> --json
```

L’installateur prépare la GPT, l’ESP FAT et les racines Ext2. En A/B, vérifier les deux noyaux et la racine choisie. `--encrypt` est refusé avant écriture en attendant la récupération de clé. Un échec impose d’examiner le journal avant une nouvelle tentative.

## Vérifier après deux redémarrages

Retirer le support de démarrage. Contrôler la racine active, les comptes, `/etc` et un fichier témoin non sensible dans `/home`. Refaire les observations après un arrêt complet. `install verify <idx>` exige root et inspecte le disque. `install sync <idx>` écrit l’état administratif courant sur la racine ciblée. Ne pas synchroniser depuis une session de secours vierge.

`install slot rollback <idx>` simule le changement du prochain démarrage. Examiner le résultat avant d’envisager `--confirm`. La sélection est manuelle. En cas de démarrage impossible, reprendre le support de secours et conserver une copie du disque. Les mises à jour signées, la restauration après coupure et la récupération des anciennes images restent à qualifier.

Consigner le modèle, le firmware, les empreintes des images, la révision et le premier échec dans le [dossier de qualification](QUALIFICATION_ORBITONE.md).
