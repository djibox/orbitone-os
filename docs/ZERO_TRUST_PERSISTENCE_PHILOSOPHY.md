> **Français** · [English](en/ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md)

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

## Reprendre une ancienne image

1. Conserver une copie intégrale en lecture seule. Une image sans marqueur peut contenir des données valides qui ne sont plus détectées.
2. Ne jamais forcer la détection en écrivant le premier secteur. Examiner la copie avec la version qui l’a créée et vérifier une sauvegarde externe.
3. Préparer un support séparé, restaurer uniquement les fichiers contrôlés et vérifier les droits après deux démarrages. La migration automatique reste à qualifier.

Les essais BIOS de [qualification](QUALIFICATION_ORBITONE.md) vérifient le refus d’écriture et la relecture après arrêt normal. Ils ne couvrent pas une panne électrique. Data reste en clair et l’installateur refuse `--encrypt`.
