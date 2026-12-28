> [Manuels](_index.md) · Découvrir · **Alpha publique** · [English](en/UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md)

# Compatibilité avec les autres systèmes

Dans OrbitOne OS 1.3.0-alpha.1, vérifier séparément le transfert de données, l’accès réseau et l’exécution de programmes. Un document lisible sur deux systèmes ne démontre aucune compatibilité entre leurs applications.

| Usage | Portée des essais | Limites |
| --- | --- | --- |
| Programmes Linux x86-64 | Deux programmes de test en anneau 3 ont fourni la sortie et le code de retour attendus. | L’essai dynamique emploie un interpréteur synthétique. Les applications courantes et les paquets Ubuntu restent à qualifier. |
| Programmes Windows, macOS et HarmonyOS | Aucune exécution générale validée. | Conserver les logiciels et les supports de restauration d’origine. |
| Documents | Glass exporte des copies DOCX, XLSX, PPTX et PDF. Des exemples ont été relus sur macOS. | Les formules XLSX restent du texte. Vérifier tableaux, mises en page et diapositives sur le poste destinataire. |
| Messagerie | OMail prépare des brouillons locaux et des événements de calendrier ICS. | Les échanges distants ont été simulés sur l’hôte. Aucune synchronisation de compte dans Glass. |
| Réseau local | Tester chaque service avec un second appareil sur un segment privé. | Le diagnostic SSH s’arrête après l’échange des identifications. Shell distant et SFTP indisponibles. |

Consulter les [résultats et limites](QUALIFICATION_ORBITONE.md), le [guide bureautique](ORBIT_WORKSPACE.md), les [essais Ubuntu](UBUNTU_MIGRATION_GUIDE.md) et les [essais avec un client Windows](WINDOWS_CLIENT_TESTING_GUIDE.md).
