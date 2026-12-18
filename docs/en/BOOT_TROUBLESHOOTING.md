> **Language:** [Français](../BOOT_TROUBLESHOOTING.md) | **English**

# [Warning] System Won't Boot? - Decision Tree

## Three Approaches to Try (in This Order)

### **1⃣ FIRST: Direct Binary (Most Reliable)**

```bash
./scripts/deploy_usb.sh /dev/sdX
```

**This method:**
- [OK] Writes the raw bootable binary
- [OK] No extra ISO layer
- [OK] Size: 1M
- [OK] Works on 99% of BIOSes

**If it doesn't work → Go to Step 2**

---

### **2⃣ SECOND: El Torito ISO (Hybrid)**

```bash
./scripts/deploy_usb.sh /dev/sdX --iso
```

**This method:**
- [OK] Uses the existing hybrid ISO
- [Warning] **BIOS/CSM only — no native UEFI boot**
- [OK] CD/USB standard
- [OK] Size: 2M

**If it doesn't work → Go to Step 3**

---

### **3⃣ THIRD: Create a Simple ISO and Retry**

```bash
./scripts/create_iso_simple.sh
./scripts/deploy_usb.sh /dev/sdX --iso
```

**This method:**
- [OK] Ultra-minimal ISO
- [OK] Direct bootloader
- [OK] No extra layers
- [OK] Last resort before BIOS settings

---

## BIOS Settings to Check

### If none of the 3 methods work:

1. **Enter BIOS:**
   - Reboot
   - Quickly press: **F2**, **Del**, **F10**, or **Esc** (depending on manufacturer)

2. **Disable Secure Boot:**
   - Look for: `Secure Boot` → `Disabled`

3. **Boot Mode:**
   - Look for: `Boot Mode` or `UEFI/Legacy`
   - Select: **Legacy / CSM / BIOS**
   - [Warning] Under native UEFI the machine will **never** boot: the kernel is booted
     by a 16-bit MBR sector, which UEFI firmware cannot load.
     If the menu does not offer a Legacy or CSM mode, this hardware cannot
     run OrbitOne as-is.

4. **Boot Order:**
   - Place the USB drive **in first position**
   - Often: `Boot Device 1`

5. **USB Support:**
   - Look for: `USB Support` or `USB Boot` → `Enabled`

6. **USB Ports:**
   - Try the **rear** motherboard ports
   - Try **USB 2.0** instead of USB 3.0 if available

---

## Troubleshooting Checklist

- [] USB drive inserted properly
- [] Correct drive selected (not the main disk!)
- [] Image written with `dd` or `deploy_usb.sh` (not just copied)
- [] Sync completed (`sync` or `dd` finished)
- [] Secure Boot **disabled**
- [] **Legacy/CSM** mode enabled (mandatory, native UEFI does not work)
- [] USB drive **in first position** in the Boot Menu
- [] **Rear** USB ports tried
- [] USB 2.0 tried (not just USB 3.0)

---

## Full Testing Procedure

### When you have your USB drive:

```bash
# 1. Identify the drive
lsblk -o NAME,SIZE,MODEL,TRAN

# 2. Method 1: Direct binary (RECOMMENDED)
./scripts/deploy_usb.sh /dev/sdX

# 3. Insert into the target computer
# 4. Reboot and open the Boot Menu (F12/Esc)
# 5. Select the USB drive

# 6. IF IT DOESN'T WORK:
#    a) Remove the drive
#    b) Eject: sudo eject /dev/sdX
#    c) Try Method 2: ./scripts/deploy_usb.sh /dev/sdX --iso
#    d) Reinsert into the computer and reboot
#    e) Check BIOS settings (see above)

# 7. IF STILL NOT WORKING:
#    a) Create simple ISO: ./scripts/create_iso_simple.sh
#    b) ./scripts/deploy_usb.sh /dev/sdX --iso
#    c) Reboot
#    d) Check BIOS settings very carefully
```

---

## [No] Common Errors

### "error: version too old for 32-bit boot"
- **Cause:** Old GRUB/bootloader
- **Solution:** Use **Method 1** (direct binary)

### USB drive does not appear in the Boot Menu
- **Cause:** Drive not bootable or BIOS does not detect it
- **Solution:**
  - Verify it is firmly inserted
  - Try another USB port (prefer rear ports)
  - Verify USB Boot is enabled in BIOS

### "Boot device not found"
- **Cause:** Image written incorrectly
- **Solution:**
  - Check: `lsblk | grep sdX`
  - Rewrite with `deploy_usb.sh`
  - Verify `sync` completed fully

### Boots from USB but black screen
- **Cause:** Drive boots properly but system displays nothing
- **Solution:**
  - Wait 10 seconds
  - Check video/cables
  - Try Legacy mode in BIOS

### Corrupted Display / Garbled Characters in PowerShell (QEMU Serial Console Mojibake)
- **Symptom:** The console displays strange characters such as `Γûê`, `S├curis├`, `ΓöÇ`, `┬╖`, `Γ£ª` instead of ASCII/Unicode box borders, logos, and accented text.
- **Cause:** The PowerShell console on Windows 11 defaults to OEM code page CP437/CP850 instead of UTF-8 (Code Page 65001) emitted by OrbitOne's serial port.
- **Immediate solution:** Run in the PowerShell session before `cargo run`:
  ```powershell
  chcp 65001
  [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
  $OutputEncoding           = [System.Text.Encoding]::UTF8
  cargo run
  ```
- **Permanent solution:** Add to your profile (`notepad $PROFILE`):
  ```powershell
  $OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
  chcp 65001 > $null
  ```
- **Recommended terminal:** Run in **Windows Terminal** with **Cascadia Code** or a **Nerd Font**.

---

## Deployment Files

| File | Size | Usage |
|------|------|-------|
| `bootimage-OrbitOne.bin` | 1M | Raw binary (Method 1) |
| `OrbitOne-bootable.iso` | 2M | El Torito ISO (Method 2) |
| `OrbitOne-simple.iso` | ~3M | Simple ISO (Method 3) |

---

## Common Bare-Metal Errors (UEFI / Network)

- **`OrbitOne GPT: Activez UEFI ou utilisez l'image bootimage Legacy`**: BIOS is still in Legacy/CSM mode. Set `Legacy Support = Disabled` and `Secure Boot = Disabled` in BIOS (`F10`).
- **`Boot device not found / Hard Disk (3F0)`**: the disk GPT/ESP must be written from a **UEFI** USB session (not Legacy/CSM) using an up-to-date `OrbitOne-Glass-LTS.iso` (`install target 0 --confirm --force`).
- **`dhcp renew failed error=NoDevice`**: run `dhcp discover` first to acquire the initial router lease before `dhcp renew`.

---

## [Help] Issue Report

If nothing works, include:

```bash
# System
uname -a

# BIOS info
sudo dmidecode --type system

# USB drive
lsblk
sudo fdisk -l /dev/sdX

# Verify image
file target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
file OrbitOne-bootable.iso
```
