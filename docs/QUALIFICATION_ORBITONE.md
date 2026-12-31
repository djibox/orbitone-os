> [Manuels](_index.md) · Découvrir · **Alpha publique** · [English](en/QUALIFICATION_ORBITONE.md)

# OrbitOne 1.3.0-alpha.1 · Contrôle des images

## Préversion R7 du 31 décembre 2026

Les quatre fichiers du [manifeste R7](../releases/preview-r7/SHA256SUMS.txt) ont réussi huit démarrages sous QEMU. Pour chaque édition, l’IMG a démarré en BIOS et l’ISO a démarré en UEFI sur lecteur optique, disque brut et clé USB virtuelle. Le profil attendu a atteint l’écran de licence dans les huit cas.

Sous Glass, les tests ont vérifié l’installation et la persistance de Nginx et de MicroPython, ainsi que les hôtes virtuels, TLS 1.3 et le proxy inverse sur un réseau isolé. La connexion Wi-Fi native reste indisponible. Le Bluetooth et le pavé tactile du ThinkPad L14 restent à valider sur la machine.

## Alpha du 28 décembre 2026

**Périmètre des résultats** · Les six démarrages ci-dessous concernent uniquement les fichiers publics identifiés par leurs empreintes. Les mesures de latence et les essais d’entrées du [guide de développement](GLASS_B1_B2_P3.md) portent sur d’autres images. Le fonctionnement du pavé tactile du L14 reste à vérifier sur la machine.

Ces résultats concernent les [quatre fichiers de l’alpha](../releases/v1.3.0-alpha.1/SHA256SUMS.txt). Les deux éditions x86-64 ont été testées sous QEMU avec une machine Q35, un processeur virtuel, 1 Gio de mémoire et aucune carte réseau.

| Micrologiciel | Support | Glass | Server |
| --- | --- | --- | --- |
| UEFI | ISO en lecteur optique virtuel | Réussi | Réussi |
| UEFI | ISO montée comme disque brut | Réussi | Réussi |
| BIOS | IMG montée comme disque brut | Réussi | Réussi |

Le journal série doit contenir le profil prévu et `[boot] startup complete`. En UEFI, vérifier aussi `[uefi] GOP framebuffer`. Une panique, une faute de page fatale, un arrêt imprévu ou un dépassement du délai invalide le test.

Les six démarrages atteignent l’écran de licence. Les journaux affichent `[init] /bin/init ring3 exit=0`, puis `[init] config applied=7 isolated=0 dhcp_server=false` avant la fin du démarrage. Le serveur DHCP reste désactivé. Les essais s’arrêtent avant la connexion et ne couvrent pas les services réseau.

## Fichiers vérifiés

Chaque essai utilise une nouvelle VM avec TCG et le processeur virtuel `max`. En UEFI, chaque instance OVMF dispose de sa propre copie des variables du micrologiciel. Dans chaque ISO, le chargeur et le noyau de la partition système EFI sont identiques à ceux du volume ISO. L’amorce BIOS correspond à l’IMG séparée, hors table d’informations de démarrage.

| Fichier | Octets | SHA-256 |
| --- | ---: | --- |
| OrbitOne-Glass-LTS.img | 8544768 | `8d4decab4186dd041361ce6d7ce17bbef912888687638b0cf5be8070f249c3e1` |
| OrbitOne-Glass-LTS.iso | 34603008 | `725dc5565f78a34b2883eea776be13ce87307c2c5ab2cb8b5beb7aec7af53da1` |
| OrbitOne-Server-LTS.img | 6865920 | `bb177d0a7e253b0aa9c4c429b74c0fec64cda8049b87dd27f0ee880093718bfc` |
| OrbitOne-Server-LTS.iso | 31457280 | `07c5571e5311d11f05a9926b46d8dc0fd5de682c387a37d43a4dc30d1372faf1` |

## Avant de poursuivre

Un disque virtuel ne permet pas de valider un contrôleur USB physique. Tester séparément l’affichage, le clavier, le stockage et le réseau. Utiliser la [fiche de réception](OrbitOne-Procedure-Installation-BareMetal-Client.md) sur un poste de laboratoire. Les coupures électriques, la reprise automatique, le Wi-Fi, le Bluetooth et les charges prolongées restent à qualifier. Garder les données sensibles hors de ces images. L’installateur refuse `--encrypt` et la partition Data reste en clair.

## Essais de développement du 31 décembre 2026

Une autre révision a passé huit démarrages sous QEMU, dont deux sur clé USB virtuelle. Sur Glass, les essais ont couvert la [console, les applications et le panneau Énergie](GLASS_CONSOLE.md). Les six résultats de l’alpha publique ci-dessus restent inchangés. Lors d’un essai matériel sur ThinkPad L14, le TrackPoint répondait tandis que le pavé tactile, le Wi-Fi et le Bluetooth restaient indisponibles. Tester les périphériques indispensables avant d’installer.
