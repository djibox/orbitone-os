> **Langue :** **Français** | [English](en/BOOT_TROUBLESHOOTING.md)

# [Attention] Le système ne boot pas? - Arbre de décision

## Trois approches à essayer (dans cet ordre)

### **1⃣ PREMIÈRE: Binaire directement (le plus fiable)**

```bash
./scripts/deploy_usb.sh /dev/sdX
```

**Cette méthode:**
- [OK] Écrit le binaire bootable brut
- [OK] Pas de couche ISO supplémentaire
- [OK] Taille: 1M
- [OK] Fonctionne sur 99% des BIOS

**Si ça ne marche pas → Allez à l'étape 2**

---

### **2⃣ DEUXIÈME: ISO El Torito (hybride)**

```bash
./scripts/deploy_usb.sh /dev/sdX --iso
```

**Cette méthode:**
- [OK] Utilise l'ISO hybride existante
- [Attention] **BIOS/CSM uniquement — pas d'amorçage UEFI natif**
- [OK] Standard CD/USB
- [OK] Taille: 2M

**Si ça ne marche pas → Allez à l'étape 3**

---

### **3⃣ TROISIÈME: Créer une ISO simple et rééssayer**

```bash
./scripts/create_iso_simple.sh
./scripts/deploy_usb.sh /dev/sdX --iso
```

**Cette méthode:**
- [OK] ISO ultra-minimale
- [OK] Bootloader direct
- [OK] Pas de couches supplémentaires
- [OK] Dernière chance avant BIOS

---

## Paramètres BIOS à vérifier

### Si aucune des 3 méthodes ne marche:

1. **Accéder au BIOS:**
   - Redémarrer
   - Appuyer rapidement sur: **F2**, **Del**, **F10**, ou **Esc** (selon constructeur)

2. **Désactiver Secure Boot:**
   - Chercher: `Secure Boot` → `Disabled`

3. **Mode de démarrage:**
   - Chercher: `Boot Mode` ou `UEFI/Legacy`
   - Choisir: **Legacy / CSM / BIOS**
   - [Attention] En UEFI natif la machine ne démarrera **jamais**: le noyau est amorcé
     par un secteur MBR 16 bits, que le firmware UEFI ne sait pas charger.
     Si le menu n'offre pas de mode Legacy ou CSM, ce matériel ne peut pas
     exécuter OrbitOne en l'état.

4. **Ordre de démarrage:**
   - Mettre la clé USB **en première position**
   - Souvent: `Boot Device 1`

5. **Support USB:**
   - Chercher: `USB Support` ou `USB Boot` → `Enabled`

6. **Ports USB:**
   - Essayer les ports **arrière** de la carte mère
   - Essayer **USB 2.0** à la place d'USB 3.0 si disponible

---

## Checklist de dépannage

- [] Clé USB insérée correctement
- [] Bonne clé sélectionnée (pas le disque principal!)
- [] Image écrite avec `dd` ou `deploy_usb.sh` (pas juste copiée)
- [] Synchronisation effectuée (`sync` ou fin de `dd`)
- [] Secure Boot **désactivé**
- [] Mode **Legacy/CSM** activé (obligatoire, l'UEFI natif ne fonctionne pas)
- [] Clé USB **en première position** dans le Boot Menu
- [] Ports USB **arrière** essayés
- [] USB 2.0 essayé (pas juste USB 3.0)

---

## Procédure complète de test

### Quand vous avez votre clé USB:

```bash
# 1. Identifier la clé
lsblk -o NAME,SIZE,MODEL,TRAN

# 2. Méthode 1: Binaire direct (RECOMMANDÉ)
./scripts/deploy_usb.sh /dev/sdX

# 3. Insérer dans l'ordinateur cible
# 4. Redémarrer et accéder au Boot Menu (F12/Esc)
# 5. Sélectionner la clé USB

# 6. SI ÇA NE MARCHE PAS:
#    a) Retirer la clé
#    b) Éjecter: sudo eject /dev/sdX
#    c) Essayer la méthode 2: ./scripts/deploy_usb.sh /dev/sdX --iso
#    d) Remettre dans l'ordinateur et rédémarrer
#    e) Vérifier les paramètres BIOS (voir ci-dessus)

# 7. SI TOUJOURS PAS:
#    a) Créer ISO simple: ./scripts/create_iso_simple.sh
#    b) ./scripts/deploy_usb.sh /dev/sdX --iso
#    c) Rédémarrer
#    d) Vérifier le BIOS très attentivement
```

---

## [Non] Erreurs courantes

### "error: version too old for 32-bit boot"
- **Cause:** Ancien GRUB/bootloader
- **Solution:** Utiliser la **Méthode 1** (binaire direct)

### La clé n'apparaît pas au Boot Menu
- **Cause:** Clé non bootable ou BIOS ne la voit pas
- **Solution:**
  - Vérifier qu'elle est bien insérée
  - Essayer un autre port USB (préférer arrière)
  - Vérifier que USB Boot est activé dans le BIOS

### "Boot device not found"
- **Cause:** Image mal écrite
- **Solution:**
  - Vérifier: `lsblk | grep sdX`
  - Réécrire avec `deploy_usb.sh`
  - Vérifier que `sync` s'est exécuté complètement

### Boot sur la clé mais écran noir
- **Cause:** Clé boot correctement mais système n'affiche rien
- **Solution:**
  - Attendre 10 secondes
  - Vérifier vidéo/câbles
  - Essayer le mode Legacy dans le BIOS

### Affichage corrompu / Caractères bizarres dans PowerShell (Mojibake console série QEMU)
- **Symptôme :** La console affiche des caractères étranges tels que `Γûê`, `S├curis├`, `ΓöÇ`, `┬╖`, `Γ£ª` au lieu des cadres ASCII/Unicode, logos et textes accentués.
- **Cause :** La console PowerShell sur Windows 11 utilise par défaut la page de code OEM CP437/CP850 au lieu de l'UTF-8 (Code Page 65001) émis par le port série d'OrbitOne.
- **Solution immédiate :** Exécutez dans la session PowerShell avant `cargo run` :
  ```powershell
  chcp 65001
  [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
  $OutputEncoding           = [System.Text.Encoding]::UTF8
  cargo run
  ```
- **Solution permanente :** Ajoutez dans votre profil (`notepad $PROFILE`) :
  ```powershell
  $OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
  chcp 65001 > $null
  ```
- **Terminal conseillé :** Exécutez sous **Windows Terminal** avec la police **Cascadia Code** ou une **Nerd Font**.

---

## Fichiers de déploiement

| Fichier | Taille | Usage |
|---------|--------|-------|
| `bootimage-OrbitOne.bin` | 1M | Binaire brut (Méthode 1) |
| `OrbitOne-bootable.iso` | 2M | ISO El Torito (Méthode 2) |
| `OrbitOne-simple.iso` | ~3M | ISO simple (Méthode 3) |

---

## Erreurs fréquentes sur PC réel (UEFI / Réseau)

- **`OrbitOne GPT: Activez UEFI ou utilisez l'image bootimage Legacy`** : le BIOS est réglé en mode Legacy/CSM. Passez `Legacy Support = Disabled` et `Secure Boot = Disabled` dans le BIOS (`F10`).
- **`Boot device not found / Hard Disk (3F0)`** : la table GPT ou l'ESP du disque doit être réécrite depuis une session **UEFI** (et non Legacy/CSM) avec `OrbitOne-Glass-LTS.iso` à jour (`install target 0 --confirm --force`).
- **`dhcp renew failed error=NoDevice`** : utilisez d'abord `dhcp discover` pour obtenir le bail initial auprès du routeur avant `dhcp renew`.

---

## [Aide] Rapport de problème

Si rien ne marche, incluez:

```bash
# Système
uname -a

# BIOS info
sudo dmidecode --type system

# Clé USB
lsblk
sudo fdisk -l /dev/sdX

# Vérifier l'image
file target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
file OrbitOne-bootable.iso
```

