> [Manuels](_index.md) · Approfondir · **Alpha publique** · [English](en/ORBITONE_VS_LINUX_MAC.md)

# Comparer OrbitOne à Linux, Windows, macOS et HarmonyOS

Aucune campagne commune ne permet aujourd’hui de classer ces systèmes. Les [essais OrbitOne](QUALIFICATION_ORBITONE.md) mesurent des scénarios locaux. Pour comparer, choisir la version exacte de chaque OS, y compris la distribution Linux, et une tâche réalisable sur les plateformes retenues.

## Protocole

1. Enregistrer processeur, RAM, stockage, firmware, pilotes, réseau, écran, température, profil d’alimentation, services actifs et jeu de données. Comparer à matériel identique quand c’est possible. Séparer les appareils incompatibles et les VM.
2. Définir la fin de chaque action et un seuil d’échec avant les mesures. Effectuer au moins vingt essais à froid par configuration, alterner l’ordre de passage et conserver les échecs.
3. Publier médiane, p95, nombre de tentatives et taux de réussite. Une fonction indisponible est signalée comme telle. Elle ne reçoit pas une latence de zéro.

| Mesure | Départ et résultat |
| --- | --- |
| [Bureautique](ORBIT_WORKSPACE.md) | Ouvrir un corpus fixe, modifier, enregistrer, rouvrir puis comparer les textes, valeurs et mises en page exportés. Relever séparément les fonctions absentes |
| Démarrage | Mise sous tension jusqu’à la première commande interactive réussie. Distinguer le marqueur série du bureau utilisable |
| Mémoire | Mémoire résidente au repos après une période fixe et pic sous la même charge |
| Stockage | Lecture, écriture et synchronisation d’un corpus identique. Vérifier les empreintes après redémarrage |
| Réseau | Débit utile, erreurs, latence et reconnexion entre les mêmes hôtes |
| Bureau et portable | Délai de rendu, images perdues, autonomie à luminance fixée, reprises réussies |
| Fiabilité | Incidents pendant 72 h et temps de restauration d’une sauvegarde vérifiée |

## Fiche de résultat

Conserver la date, la version, le protocole, le matériel, les données brutes expurgées, le nombre d’essais valides, les erreurs et les limites. Pour les résultats OVMF, l’horloge hôte inclut le lancement de QEMU. Ne pas comparer directement cette durée au démarrage physique.
