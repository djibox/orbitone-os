> [Manuels](_index.md) · Démarrer · **Alpha publique** · [English](en/UBUNTU_MIGRATION_GUIDE.md)

# Essai de migration depuis Ubuntu

1. Sous Ubuntu, réaliser une sauvegarde hors ligne et tester une restauration sur un second support. Relever les empreintes, les droits et les propriétaires des fichiers. Éteindre la machine et débrancher le disque d’origine avant tout essai d’installation.
2. Démarrer Glass ou Server sur un autre poste de test. Pour un stockage persistant, suivre la [fiche d’installation](OrbitOne-Procedure-Installation-BareMetal-Client.md). L’installation repartitionne la cible. Data reste en clair.
3. Transférer un petit lot de fichiers non sensibles via un [partage réseau](LAN_ZERO_TRUST_PEER_AUTH.md) testé. Contrôler le contenu, les droits et les empreintes après deux démarrages. Révoquer l’accès temporaire.
4. Conserver les applications d’origine et le support de restauration. La compatibilité générale avec les exécutables Linux reste à démontrer. Consulter les [limites des essais](QUALIFICATION_ORBITONE.md).

## Points à vérifier sur 1.3.0-alpha.1

- Prévoir une liaison Ethernet testée. Vérifier la détection du disque de destination et de la carte réseau avec `hardware qa`.
- Conserver les volumes Ext4, Btrfs, XFS, LVM et LUKS sous Ubuntu. Préparer les copies de fichiers depuis ce système. Ne pas transférer les mots de passe, les clés privées ni les bases de comptes.
- Recréer les comptes avec des droits limités. Commencer les essais de partage en lecture seule. SSH et SFTP sont indisponibles.
- Ouvrir une copie de chaque type de document sur le poste destinataire. Les [exports bureautiques](ORBIT_WORKSPACE.md) restent en clair et les formules XLSX sont du texte.
- Si les empreintes, les droits ou le contenu divergent, interrompre l’essai et reprendre depuis la sauvegarde vérifiée.
