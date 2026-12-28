> [Manuels](_index.md) · Démarrer · **Alpha publique** · [English](en/OrbitOne-Procedure-Installation-BareMetal-Client.md)

# Fiche de recette sur poste de test

28 décembre 2026 · OrbitOne OS 1.3.0-alpha.1 · Évaluation technique

Dans le compte rendu, séparez le clavier, le TrackPoint, le pavé tactile et la souris USB. Notez pour chacun le résultat et le délai avant un éventuel gel. Joignez le SHA-256 du média. Cochez « non testé » pour tout périphérique absent.

## Avant la séance

Prévoir un PC x86-64 de laboratoire, une clé vide et, uniquement pour un essai d’installation, un disque cible sans données utiles. Conserver hors ligne une sauvegarde dont la restauration a été vérifiée. Écarter les comptes et données de production. La partition Data reste en clair.

## Premier essai sans installation

1. Obtenir l’image de test Glass ou Server avec son empreinte de référence. Vérifier la copie avec le responsable du test.
2. Suivre le [guide USB](USB_DEPLOYMENT_GUIDE.md) et choisir l’entrée UEFI de la clé.
3. Lire la licence et suivre l’assistant de première connexion. Glass utilise un écran compatible. Server utilise la console.
4. Relever `version`, `profile status` et `hardware qa`. Tester la saisie, l’affichage et `shutdown`.
5. Si le poste redémarre sur la clé, vérifier le média choisi avant toute installation. Ne pas conclure que le disque interne fonctionne.

## Décision

Pour un essai destructif autorisé, faire appliquer la [procédure technique](OrbitOne-Procedure-Installation-BareMetal.md) par l’opérateur. En cas d’écart, conserver les journaux expurgés et suspendre les écritures. Les essais QEMU ne valident ni la radio, ni l’autonomie, ni la restauration après une panne physique.

Consigner la date, le modèle, le firmware, l’édition, l’empreinte, le résultat de deux démarrages sans clé et le premier défaut reproductible. La [qualification](QUALIFICATION_ORBITONE.md) reste ouverte.
