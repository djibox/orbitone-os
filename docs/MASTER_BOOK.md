> [Manuels](_index.md) · Découvrir · **Alpha publique** · [English](en/MASTER_BOOK.md)

# Manuel pratique OrbitOne OS

Pour votre premier relevé, notez le SHA-256, le mode UEFI ou BIOS et le résultat de `hardware qa`. Les commandes du [guide B1 à P3](GLASS_B1_B2_P3.md) concernent les images de développement.

[Manuels en français](_index.md) · [English manuals](en/_index.md)

[Notes de version 1.3.0-alpha.1](RELEASE_NOTES.md) · [English](en/MASTER_BOOK.md)

## Première session

Démarrer sur l’[ISO ou l’IMG](../README.md) selon le micrologiciel choisi. Lire la licence puis configurer le compte de test et le [clavier](AUTH_AND_JAMBAR.md). Relever `version` et `profile status` avant tout changement.

## Essai du poste

Ouvrir [Orbit Workspace](ORBIT_WORKSPACE.md) sur Glass. Tester la console, la saisie et un fichier sans données personnelles. Sur Server, commencer par `commands` et quitter la pagination avec `q`. Examiner les [conditions de persistance](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) avant de redémarrer.

## Essai bureautique sur Glass

Créer avec **F7** un document fictif dans chaque application. Enregistrer puis rouvrir avec **F3**. Comparer le texte, les résultats des calculs, les diapositives et les rendez-vous. Vérifier le contenu des exports avant de les transmettre. Les copies exportées restent en clair.

## Essai réseau

Sur un réseau isolé, valider la [configuration](services-configuration-guide.md). Depuis un autre poste, vérifier le refus avant autorisation puis l’accès limité et la révocation avec le [guide des pairs](LAN_ZERO_TRUST_PEER_AUTH.md).

## Bilan

Compléter la [fiche de réception](OrbitOne-Procedure-Installation-BareMetal-Client.md) en distinguant les [résultats sur machine virtuelle](QUALIFICATION_ORBITONE.md) des observations sur matériel physique.

**Aperçu du 31 décembre 2026.** La [console avec suggestions, App Center et la jauge de batterie](GLASS_CONSOLE.md) sont présentés pour les essais de développement. Les images publiques du 28 décembre ne comprennent pas ces changements.
