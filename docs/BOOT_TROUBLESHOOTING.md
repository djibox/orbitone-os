> [Manuels](_index.md) · Dépanner · **Alpha publique** · [English](en/BOOT_TROUBLESHOOTING.md)

# Diagnostic du démarrage

**[Choisir un symptôme](FIELD_GUIDE.md)** · Clé USB, licence, pavé tactile, bureau, Wi-Fi, Bluetooth et récupération.

## Isoler une panne sans réinstaller

1. Vérifiez l’empreinte de l’image avec le [manifeste de la publication](../releases/v1.3.0-alpha.1/SHA256SUMS.txt). Photographiez le dernier état visible en masquant les informations privées.
2. À la licence, utilisez une flèche pour tester le clavier. Sur le bureau, essayez **F1** puis `hardware qa`. Comparez séparément TrackPoint, pavé tactile et souris filaire. Un seul pointeur mobile ne valide pas les trois périphériques.
3. En cas de gel, notez si l’horloge avance, si le clavier répond et si vous veniez d’enregistrer un réglage. Réservez `hardware touchpad` aux [images de développement P3](GLASS_B1_B2_P3.md).

Commencer sur une machine de test. Conserver le premier message d’erreur, le mode de démarrage, le modèle du PC et l’empreinte du média. Éviter tout reformatage pendant le diagnostic.

| Observation | Contrôle | Action |
| --- | --- | --- |
| Arrêt avant la licence | Comparer la première erreur au [journal attendu](QUALIFICATION_ORBITONE.md) | Si le système refuse d’exécuter `/bin/init`, vérifier l’empreinte de l’image et l’ordre de démarrage. Préserver le disque. |
| La clé n’apparaît pas en UEFI | Vérifier l’empreinte et le fichier utilisé | Préparer l’ISO hybride avec le [guide USB](USB_DEPLOYMENT_GUIDE.md). Le fichier BIOS brut est distinct. |
| Le chargeur démarre sans noyau | Contrôler `EFI/ORBITONE/KERNEL.ELF` et le chargeur `EFI/BOOT/BOOTX64.EFI` | Télécharger l’ISO complète et vérifier son empreinte. |
| L’installateur annonce un noyau incomplet | Vérifier si le démarrage était BIOS | Redémarrer sur le support UEFI complet. Ne pas forcer l’écriture. |
| Bureau absent | Vérifier `profile status`, le framebuffer GOP et l’étape de licence | Server fonctionne en console. Pour Glass, vérifier l’écran puis la session. |
| Aucune persistance | Examiner le support et le mode de démarrage | Un disque vierge ne reçoit pas d’instantanés. Conserver toute ancienne image pour migration. |
| Échec après sélection B | Vérifier `install slot status <idx> --json` depuis le secours | Examiner `install slot rollback <idx>` en simulation. Aucun retour automatique n’est garanti. |
| Le shell semble bloqué sur `[More]` | Repérer l’invite de pagination | Appuyer sur `q` avant la prochaine commande ou sur Espace pour avancer. |

Consulter les [essais de démarrage](QUALIFICATION_ORBITONE.md). Retirer les mots de passe, jetons et données personnelles avant de partager des journaux.

**Avant de réinstaller** · Si seul le TrackPoint répond ou si une radio reste inactive, notez la révision et consultez les [observations sur le L14](QUALIFICATION_ORBITONE.md). Les [diagnostics récents](GLASS_CONSOLE.md) demandent une autre révision. Réinstaller la même image ne fournit aucun nouveau pilote.
