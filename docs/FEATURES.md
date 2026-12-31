> [Manuels](_index.md) · Découvrir · **Alpha publique** · [English](en/FEATURES.md)

# Fonctions disponibles et limites

Comparez l’empreinte complète de l’image avec son manifeste. Les deux révisions peuvent afficher `1.3.0-alpha.1`. Un résultat de laboratoire s’applique uniquement à la configuration testée.

## Alpha publique

| Fonction | État | Périmètre |
| --- | --- | --- |
| Démarrage | ✓ Validé sous QEMU | Six démarrages jusqu’à la licence, Glass et Server |
| Bureau Glass | ● Disponible | Écran compatible, F7 pour le lanceur |
| OText, OTab, OPrez et OMail | ● Disponibles | Travail local, exports à vérifier avant diffusion. OMail fonctionne hors ligne |
| Installation sur disque | ! Attention | Effacement du disque cible. Data reste en clair. Réserver un disque de test |
| Connexion Wi-Fi native sur Intel 51f0 | — Indisponible | Prévoir Ethernet compatible |
| Appairage Bluetooth | — Indisponible | Prévoir des périphériques filaires |

## Aperçu des révisions de développement

| Fonction | État | Contrôle |
| --- | --- | --- |
| Journal en onze étapes | ◇ En développement | B1 et suivants, F2 à la licence |
| Stabilité des fenêtres | ✓ Vérifiée sur les scénarios QEMU B2 | L’endurance sur le portable reste à vérifier |
| Relevé Wi-Fi au démarrage | ◐ Expérimental | B2 et suivants, firmware UEFI WiFi2 requis |
| Écoute Bluetooth LE | ◐ Expérimentale | B2 et suivants, contrôleur USB HCI compatible |
| Pavé tactile HID sur I²C | ◐ Expérimental | P3, mouvement et clic à vérifier sur le ThinkPad L14 |

[Résultats des essais](QUALIFICATION_ORBITONE.md) · [Dépannage](FIELD_GUIDE.md) · [Protocole de développement](GLASS_B1_B2_P3.md)

## Aperçu de Glass du 31 décembre

Ces fonctions nécessitent une version de développement. [Voir le guide pratique](GLASS_CONSOLE.md).

| Fonction | Essai | Limite |
| --- | --- | --- |
| Console | Compléter une commande ou un chemin | Aucun diagnostic du code Python |
| Applications locales | Installer Nginx et MicroPython hors ligne | Accès réseau expérimental pour Nginx en R7. MicroPython sans pip |
| Énergie | Vérifier le pourcentage et la charge | Dépend des capteurs |
