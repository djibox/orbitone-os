> **Français** · [English](en/QUALIFICATION_ORBITONE.md)

# Contrôle des images du 28 décembre 2026

Ces résultats concernent les [quatre fichiers courants](../releases/SHA256SUMS.txt). Les deux éditions x86-64 ont été testées sous QEMU avec une machine Q35, un processeur virtuel, 1 Gio de mémoire et aucune carte réseau.

| Micrologiciel | Support | Glass | Server |
| --- | --- | --- | --- |
| UEFI | ISO en lecteur optique virtuel | Réussi | Réussi |
| UEFI | ISO montée comme disque brut | Réussi | Réussi |
| BIOS | IMG montée comme disque brut | Réussi | Réussi |

Le journal série doit contenir le profil prévu et `[boot] startup complete`. En UEFI, vérifier aussi `[uefi] GOP framebuffer`. Une panique, une faute de page fatale, un arrêt imprévu ou un dépassement du délai invalide le test.

Le système atteint l’écran de licence avec le superviseur du noyau actif. L’entrée par défaut `/bin/init` contient du texte. Le contrôle des exécutables la refuse. La configuration DHCP est isolée. Ces essais ne valident pas la disponibilité des services réseau.

## Avant de poursuivre

Un disque virtuel ne permet pas de valider un contrôleur USB physique. Tester séparément l’affichage, le clavier, le stockage et le réseau. Utiliser la [fiche de réception](OrbitOne-Procedure-Installation-BareMetal-Client.md) sur un poste de laboratoire. Les coupures électriques, la reprise automatique, le Wi-Fi, le Bluetooth et les charges prolongées restent à qualifier. Garder les données sensibles hors de ces images. L’installateur refuse `--encrypt` et la partition Data reste en clair.
