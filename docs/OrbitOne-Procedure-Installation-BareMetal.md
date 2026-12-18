> **Langue :** **Français** | [English](en/OrbitOne-Procedure-Installation-BareMetal.md)

# OrbitOne OS - Procedure d'installation et de test sur ordinateur reel

Date: 2026-07-15

## Objectif

Ce document decrit la procedure pour tester OrbitOne OS sur un ordinateur reel (bare metal) via une cle USB bootable.

Important:
- OrbitOne est actuellement un noyau experimental orienté validation technique.
- Ce n'est pas encore un installateur systeme complet de type desktop Linux/Windows.

## 1. Prerequis

Verifier la disponibilite des outils:

```bash
rustc --version
cargo --version
qemu-system-x86_64 --version
```

Installer l'environnement si necessaire:

```bash
cargo install bootimage
```

## 2. Construire l'image bootable

Depuis la racine du depot:

```bash
cd /path/to/OrbitOne
cargo bootimage
```

Image attendue:

```text
target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
```

Verification:

```bash
ls -lh target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin
```

## 3. Validation recommandee en machine virtuelle (avant bare metal)

Option simple:

```bash
cargo run
```

Option QEMU interactive:

```bash
qemu-system-x86_64 -drive format=raw,file=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin -serial stdio
```

## 4. Installation sur disque interne

Depuis un système Linux de préparation, installer directement l'image BIOS/CSM
sur le disque cible:

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,MOUNTPOINTS
./scripts/install_baremetal.sh /dev/sdX
```

Le script reconstruit l'image avec la cible bare-metal épinglée, refuse les
partitions, les disques montés, le disque racine actif et les supports trop
petits, demande de saisir le chemin exact du disque, puis compare les octets
écrits avec l'image. Le disque entier est effacé. N'exécutez pas cette commande
sur le disque qui contient vos données. Le script ne compile pas avec `sudo`;
il ne demande les privilèges élevés qu'au moment de l'écriture et de la relecture.

Cette méthode installe l'image bootable brute `bootimage`; elle ne crée pas de
rootfs desktop autonome. Le démarrage physique documenté est BIOS/Legacy/CSM.

## 5. Creer une cle USB bootable

Attention: cette operation efface completement la cle cible.

1. Identifier le disque USB:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

2. Ecrire l'image (remplacer `/dev/sdX` par le disque USB, pas une partition comme `/dev/sdX1`):

```bash
sudo dd if=target/x86_64-OrbitOne/debug/bootimage-OrbitOne.bin of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

## 6. Demarrer sur le support

1. Redemarrer la machine.
2. Ouvrir le Boot Menu (souvent F12, Esc, F10, selon constructeur).
3. Selectionner la cle USB.
4. Si le boot echoue, verifier les parametres firmware:
- Desactiver Secure Boot.
- Activer Legacy/CSM. L'UEFI natif n'est pas supporte: l'amorceur est un
  secteur MBR 16 bits. Une machine sans mode CSM ne peut pas demarrer OrbitOne.

## 7. Verification apres boot

Verifier l'affichage du prompt et des messages de boot.

Executer ensuite:

```text
help
status
health
info
explain status
```

Test rapide du systeme de fichiers:

```text
cd /tmp
mkdir demo
cd demo
touch note.txt
write note.txt hello
ls
cat note.txt
rm note.txt
cd ..
rmdir demo
```

## 8. Capture et analyse des logs bare metal

Scripts disponibles dans le depot:

- `scripts/capture_baremetal_logs.sh`
- `scripts/baremetal_validation_report.sh`

Exemples:

```bash
./scripts/capture_baremetal_logs.sh /tmp/serial.log
./scripts/capture_baremetal_logs.sh /tmp/serial.log --json
./scripts/baremetal_validation_report.sh
```

## 9. Capacités installateur & limites actuelles

- L'installateur CLI intégré (`install preflight [--json]`, `install list [--json]`, `install target <idx> --confirm [--ab] [--encrypt]`, `install update <idx> [--source <p>] [--confirm]`, `install upgrade <idx> [--source <p>] [--confirm]`, `install slot [status|switch|rollback]`) gère les contrôleurs **NVMe 1.4 DMA**, **SATA AHCI** et **ATA**, l'adressage 64 bits (> 2 Tio), la protection anti-écrasement d'OS tiers, le montage automatique GPT Ext2 au démarrage, les mises à jour non-destructives (`update` corrective sans toucher à `/etc/services.conf`, `upgrade` A/B avec merge additif de `/etc/services.conf` et repli `uefi-boot`) et les slots A/B avec chiffrement ChaCha20-Poly1305 AEAD.
- L'image brute `bootimage-OrbitOne.bin` générée par `cargo bootimage` reste amorcée en **BIOS Legacy/CSM** (16-bit MBR) ; sur un disque GPT préparé par `install target`, un chargeur UEFI/Limine externe est requis pour démarrer directement le noyau ELF64 en UEFI pur sans clé USB.
- Le mode bare metal reste en durcissement continu pour les périphériques propriétaires hétérogènes.

## 10. References utiles

- `docs/kernel-installation-usage.md`
- `docs/reference/command-reference.md`
- `docs/phase-1-backlog-baremetal.md`
- `scripts/smoke_boot_hw_vm.sh`
- `scripts/capture_baremetal_logs.sh`
- `scripts/baremetal_validation_report.sh`
