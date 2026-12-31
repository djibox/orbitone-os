> [Manuels](_index.md) · Découvrir · **Alpha publique** · [English](en/RELEASE_NOTES.md)

# OrbitOne OS 1.3.0-alpha.1

28 décembre 2026 · x86-64 · [Images et empreintes de cette version](../releases/v1.3.0-alpha.1/) · [Résultats des essais](QUALIFICATION_ORBITONE.md)

## Préversion R7 du 31 décembre 2026

Téléchargez les [images R7 et leurs empreintes](../releases/preview-r7/) séparément de l’alpha du 28 décembre. Le numéro de version est identique. Utilisez les empreintes du dossier des images choisies. Le [guide de Glass](GLASS_CONSOLE.md) présente le test TCP de Nginx et les diagnostics du portable. Ces images de développement sont destinées aux essais isolés. La validation sur le ThinkPad L14 reste à faire.

## Mise à jour documentaire du 31 décembre 2026

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.

Les essais de la nouvelle console sous QEMU ont couvert les suggestions au clavier et à la souris. Les applications locales ont été relancées après redémarrage sur un volume de test. Les résultats de cette révision ne s’appliquent pas aux téléchargements de l’alpha.

## Mise à jour documentaire du 28 décembre 2026

Les quatre images et leurs empreintes restent inchangées. Le [suivi de Glass B1, B2 et P3](GLASS_B1_B2_P3.md) décrit des travaux postérieurs à cette publication. La version affichée par `version` peut être identique. Vérifiez le SHA-256 complet de chaque fichier.

## Choisir son édition

**Glass** propose le bureau et la suite bureautique. **Server** démarre en console. Commencez dans une machine virtuelle isolée, sans disque de production. Choisissez l’ISO pour UEFI ou l’IMG pour le BIOS. Le suffixe LTS est conservé dans les noms de fichiers. Cette alpha est réservée à l’évaluation.

## À essayer dans Glass

Ouvrez le lanceur avec **F7**, saisissez le nom de l’application et validez. Enregistrez avec **Ctrl+S** et retrouvez le fichier avec **F3**. Le [guide du bureau](ORBIT_WORKSPACE.md) détaille les raccourcis et les limites.

| Application | Essai avec des données fictives | À vérifier |
| --- | --- | --- |
| OText | Créer deux sections, insérer un saut de page et afficher le sommaire | Relire les modifications et comparer la pagination du PDF |
| OTab | Calculer un total entre deux feuilles et regrouper des lignes | Comparer les résultats dans le classeur natif. Les formules exportées en XLSX restent du texte |
| OPrez | Ajouter des notes puis faire apparaître les éléments progressivement | Relire la présentation exportée avant diffusion |
| OMail | Créer un brouillon, planifier un rendez-vous et consulter l’agenda | Vérifier les horaires du fichier ICS. L’application intégrée travaille hors ligne |

Les exports PDF, Office et ICS sont en clair, même si le document de travail est dans le coffre. Un brouillon EML peut contenir des destinataires en copie cachée. Gardez les originaux et contrôlez les copies avant partage. Les échanges avec d’autres suites peuvent modifier la présentation.

## Démarrage et accès

Le programme d’initialisation s’exécute avec des droits limités avant l’application de la configuration. Le serveur DHCP reste désactivé au démarrage. Le port TCP 22 est fermé. Le diagnostic SSH ne permet aucune connexion distante. Voir le [guide des services](services-configuration-guide.md).

## Depuis une version antérieure

Conservez le support d’origine et son empreinte. Vérifiez la restauration d’une sauvegarde hors ligne, puis démarrez la nouvelle version sur un support séparé. Relevez `version`, `profile status` et `hardware qa`. Testez la persistance d’un fichier fictif avant de transférer des données. La migration sur place reste à qualifier.

**L’[installation](OrbitOne-Procedure-Installation-BareMetal.md) efface le disque cible et laisse Data en clair.** Les [six démarrages virtuels](QUALIFICATION_ORBITONE.md) ne couvrent pas une installation sur PC physique.
