> **Langue :** **Français** | [English](en/UBUNTU_MIGRATION_GUIDE.md)

# Essai de migration depuis Ubuntu

1. Garder le disque d’origine débranché. Réaliser une sauvegarde hors ligne et tester une restauration sous Ubuntu. Relever les empreintes, les droits et les propriétaires des fichiers.
2. Démarrer Glass ou Server sur un autre poste de test. Pour un stockage persistant, suivre la [fiche d’installation](OrbitOne-Procedure-Installation-BareMetal-Client.md). L’installation repartitionne la cible. Data reste en clair.
3. Transférer un petit lot de fichiers non sensibles via un [partage réseau](LAN_ZERO_TRUST_PEER_AUTH.md) testé. Contrôler le contenu, les droits et les empreintes après deux démarrages. Révoquer l’accès temporaire.
4. Conserver les applications d’origine et le support de restauration. La compatibilité générale avec les exécutables Linux reste à démontrer. Consulter les [limites des essais](QUALIFICATION_ORBITONE.md).
