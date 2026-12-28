> [Manuels](_index.md) · Sécuriser · **Alpha publique** · [English](en/ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md)

# Persistance et récupération des données

## Identifier le support avant tout essai

| Support | Traitement | Contrôle |
| --- | --- | --- |
| Disque vierge ou non reconnu | Aucune zone d’instantanés déduite de la capacité | Garder l’image initiale et comparer les octets après arrêt |
| ATA Primary Slave brut | Marqueur `OrbitOne-Data-v1` ou superbloc DiskFS `ORBF` compatible | Garder une copie en lecture seule du disque initial |
| MBR préparé pour OrbitOne | Signature MBR, identifiant `ORBT` et une partition primaire `0xDB` bornée et sans chevauchement | Vérifier la géométrie et le marquage. Le type seul ne suffit pas |
| Racine GPT Ext2 installée | Persistance de la racine montée par une voie distincte | Vérifier la cible et la racine active avant toute synchronisation |

Le noyau examine les supports accessibles selon le pilote. Une signature indique un format reconnu. Elle ne garantit pas l’identité du propriétaire. Déconnecter les autres supports lors d’un test. `fsdisk format` réécrit le volume brut de données ATA. Cette commande ne prépare pas un support UEFI.

## Distinguer deux usages de A/B

Les deux emplacements d’instantanés servent à sauvegarder l’état du système. Les deux racines d’une installation `--ab` permettent de sélectionner le noyau et la racine du prochain démarrage. Un instantané ne remplace ni une sauvegarde externe, ni un retour automatique vers une racine fonctionnelle.

## Surveiller les données sur 1.3.0-alpha.1

Sur x86-64, consulter `storage watch --json`. Les champs `current` et `snapshot` aident à contrôler la cible active et l’état du dernier instantané. La surveillance réagit aux événements du système. Si `machine_key` vaut `false`, le sceau utilise une clé de compatibilité intégrée. La provenance du disque reste à vérifier et le retour à une ancienne image complète reste possible.

Un retrait et un branchement USB créent une nouvelle identité de session pour le support, même sur le même port. En cas de changement de cible, suspendre les écritures, examiner une copie hors ligne et redémarrer avec le seul support attendu. Par défaut, les médias amovibles ne sont pas montés automatiquement. La sélection du volume d’instantanés est indépendante de ce réglage.

La copie valide peut servir lorsque le second emplacement est vide ou que sa somme de contrôle échoue. Une erreur de lecture, un sceau invalide ou une ambiguïté de séquence peuvent bloquer la restauration. **Si le démarrage affiche `persistence locked`, conserver une copie intégrale du disque et restaurer une sauvegarde vérifiée depuis un environnement de confiance.** La création d’un nouveau mot de passe root est alors bloquée.

Après redémarrage, les tâches enregistrées avec `crontab save` restent inactives. Root peut les examiner avec `crontab saved` puis les activer avec `crontab load` dans une table vide.

Le [coffre de Glass](ORBIT_WORKSPACE.md) protège les documents bureautiques enregistrés après activation ainsi que leur historique. Les copies exportées et les anciens instantanés en clair nécessitent une protection séparée.

## Reprendre une ancienne image

1. Conserver une copie intégrale en lecture seule. Une image sans marqueur peut contenir des données valides qui ne sont plus détectées.
2. Ne jamais forcer la détection en écrivant le premier secteur. Examiner la copie avec la version qui l’a créée et vérifier une sauvegarde externe.
3. Préparer un support séparé, restaurer uniquement les fichiers contrôlés et vérifier les droits après deux démarrages. La migration automatique reste à qualifier.

Les [essais BIOS](QUALIFICATION_ORBITONE.md) couvrent le refus d’écriture, un arrêt normal, une interruption simulée et le remplacement d’un support USB virtuel. La reprise après coupure électrique réelle reste à vérifier. Data reste en clair et l’installateur refuse `--encrypt`.
