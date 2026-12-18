> **Langue :** **Français** | [English](en/USB_DEPLOYMENT_GUIDE.md)

# Déploiement d'OrbitOne OS sur clé USB - Guide de dépannage

## Deux approches disponibles

### 1. [OK] **RECOMMANDÉ: Déploiement direct (Sans ISO)**

C'est la méthode la plus fiable car elle écrit l'image bootable binaire directement sur la clé USB.

```bash
# Identifier votre clé
lsblk -o NAME,SIZE,MODEL,TRAN

# Déployer (remplacer /dev/sdX par votre clé)
./scripts/deploy_usb.sh /dev/sdX
```

**Avantages:**
- Plus fiable (éprouvé)
- Plus rapide
- Taille optimale (~1M)
- Pas de problème de bootloader

---

### 2. Alternative: Image ISO hybride

Si vous préférez créer une ISO d'abord:

```bash
# Créer l'ISO
./scripts/create_iso.sh

# Puis écrire sur la clé
sudo dd if=OrbitOne-bootable.iso of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

---

## Dépannage

### Erreur: "error: version too old for 32-bit boot"

**Cause:** Vieux bootloader GRUB qui ne reconnaît pas le format

**Solution:** Utilisez la méthode directe (deploy_usb.sh) ou l'ISO El Torito mise à jour

---

### La clé USB ne boot pas du tout

1. **Vérifier le mode BIOS:**
   - Redémarrer → BIOS/UEFI (F2/Del/F10 selon constructeur)
   - Activer **Legacy/CSM** — obligatoire, l'UEFI natif n'est pas supporté
   - Désactiver **Secure Boot**

2. **Vérifier l'ordre de démarrage:**
   - Mettre la clé USB en **première position**
   - Sauvegarder et redémarrer

3. **Réécrire l'image:**
   ```bash
   # S'assurer que la clé est bien éjectée
   lsblk
   
   # Réécrire
   ./scripts/deploy_usb.sh /dev/sdX
   ```

---

### Le Boot Menu n'affiche pas la clé USB

1. Vérifier que la clé est bien insérée
2. Essayer un autre port USB (préférer les ports arrière)
3. Essayer une autre clé USB si disponible
4. Vérifier dans le BIOS qu'USB est activé

---

### Boot sur la clé mais écran noir après

- Attendre 10 secondes
- Vérifier les câbles d'alimentation/moniteur
- Essayer le mode **Legacy/CSM** dans le BIOS

---

## Fichiers créés

- **`scripts/deploy_usb.sh`** - Déploiement direct recommandé
- **`scripts/create_iso.sh`** - Création d'ISO hybride
- **`OrbitOne-bootable.iso`** - Image ISO hybride (généré par create_iso.sh)
- **`target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin`** - Image binaire brute (utilisée par deploy_usb.sh)

---

## Flux recommandé

1. **Pour tester rapidement:**
   ```bash
   ./scripts/deploy_usb.sh /dev/sdX
   ```

2. **Pour distribuer l'ISO:**
   ```bash
   ./scripts/create_iso.sh
   # Partagez: OrbitOne-bootable.iso
   ```

3. **En cas de problème:**
   ```bash
   # Vérifier que l'image bootable existe
   ls -lh target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
   
   # Reconstruire si nécessaire
   cargo bootimage
   
   # Rédéployer
   ./scripts/deploy_usb.sh /dev/sdX
   ```

---

## Notes techniques

- **bootimage-OrbitOne.bin**: Image complète incluant le bootloader (créée par le crate `bootloader`)
- **El Torito**: Standard pour démarrage BIOS depuis CD/USB
- **Hybrid**: L'ISO peut démarrer comme CD ou clé USB
- **isohybrid-mbr**: Table de partition MBR pour compatibilité USB

