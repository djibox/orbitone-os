> **Language:** [Français](../USER_GUIDE.md) | **English**

# OrbitOne OS — User Guide, Getting Started & Learning Path

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**From First Boot to Advanced System Administration in 15 Minutes**  
*Obsidian Harmony Boot Splash • OrbitSense Smart Completion (`Tab`) • 202 Commands • Universal `--json` • Obsidian Glass Desktop*

[![Version](https://img.shields.io/badge/Version-v1.0.0_LTS_(Site_Tag)-00bcd4.svg?style=for-the-badge)](../../CHANGELOG.md)
[![Commands](https://img.shields.io/badge/Commands-208_Builtins-ff9800.svg?style=for-the-badge)](../reference/command-reference.md)
[![Tests](https://img.shields.io/badge/Host_Tests-787_Assertions-4caf50.svg?style=for-the-badge)](../../scripts/test_host_coverage.sh)
[![Comparison](https://img.shields.io/badge/Comparison-vs_Linux_%2F_macOS_%2F_Windows-7c4dff.svg?style=for-the-badge)](ORBITONE_VS_LINUX_MAC.md)

</div>

---

> [!NOTE]
> **Documentation Anchor:**  
> This official guide is anchored to the stable **`v1.0.0` (LTS)** documentation site tag, ensuring the validity and reproducibility of operational workflows, even though the main branch (`master`) already displays version **`v1.2.0`** (which enriches the system with the Obsidian Harmony boot, advanced OrbitSense `Tab` completion, and SMEP/SMAP hardening).

> [!TIP]
> **Who is this guide for?**  
> Whether you are an **operating systems student**, a **Linux/macOS administrator**, a **security engineer**, or simply **curious**, this guide is designed to walk you through step by step, without unnecessary jargon, with examples you can copy and paste directly into the OrbitOne terminal.

---

## Learning Path Table of Contents

1. [Understanding OrbitOne Boot (Obsidian Harmony Boot)](#1-understanding-orbitone-boot-obsidian-harmony-boot)
2. [First Login, Keyboard & `jambar` Privilege Elevation](#2-first-login-keyboard--jambar-privilege-elevation)
3. [Mastering OrbitSense: Smart `Tab` Auto-Completion](#3-mastering-orbitsense-smart-tab-auto-completion)
4. [The 5-Step Journey: From Beginner to Senior Administrator](#4-the-5-step-journey-from-beginner-to-senior-administrator)
   - [Step 1 — Exploring Your Machine & Getting Help](#step-1--exploring-your-machine--getting-help)
   - [Step 2 — Navigating and Manipulating Files Safely](#step-2--navigating-and-manipulating-files-safely)
   - [Step 3 — Inspecting Processes, Memory, and Hardware](#step-3--inspecting-processes-memory-and-hardware)
   - [Step 4 — Administering the Network with `/etc/services.conf` & Zero-Trust LAN](#step-4--administering-the-network-with-etcservicesconf--zero-trust-lan)
   - [Step 5 — Launching the Orbit Workspace GUI & Coding in C / ASM](#step-5--launching-the-orbit-workspace-gui--coding-in-c--asm)
5. [Visual Cheat Sheet: The 30 Essential Commands](#5-visual-cheat-sheet-the-30-essential-commands)
6. [Frequently Asked Questions (FAQ) & Quick Troubleshooting](#6-frequently-asked-questions-faq--quick-troubleshooting)

---

## 1. Understanding OrbitOne Boot (Obsidian Harmony Boot)

Unlike Linux, which dumps hundreds of raw technical lines onto the screen during boot, or Windows/macOS, which completely hide system state behind a silent logo, OrbitOne offers the **Obsidian Harmony Boot** experience:

```mermaid
flowchart LR
    S1["Step 1/6\nx86-64 Boot\nGDT • IDT • TSS • IST"] --> S2["Step 2/6\nMemory & Paging\n4-Level • W^X • Heap"]
    S2 --> S3["Step 3/6\nHardware & PCI Bus\nAHCI • NVMe • xHCI • HDA"]
    S3 --> S4["Step 4/6\nStorage & VFS\nExt2 • FAT32 • CryptFS"]
    S4 --> S5["Step 5/6\nNetwork Stack & Services\ne1000 • TCP/IPv6 • DNS/SMB"]
    S5 --> S6["Step 6/6\nSystem Ready\nLogin Portal & Keyboard"]
```

- **On your local screen (VGA 80×25)**: You see a centered dashboard with the 3D OrbitOne logo, a **6-milestone progress bar** (`████... 100%`), and validation badges per subsystem (`[] CPU & GDT`, `[] Memory W^X`, `[] PCI Bus & Storage`, `[] VFS & Security`, `[] Network Stack`, `[] Services & Shell`).
- **In the kernel log (`dmesg`)**: No technical trace is lost! As soon as you are logged in, simply type `dmesg` (or `dmesg -T` with timestamps, or `bootlog`) to inspect every hardware detail of the boot process.

---

## 2. First Login, Keyboard & `jambar` Privilege Elevation

### 2.1 Choosing Your Keyboard Layout in One Key
Right from the login screen, a banner at the bottom reminds you of the hardware function keys:
- **`F9`**: Opens the interactive selector among **36 international layouts** (`fr` AZERTY, `us` QWERTY, `de` QWERTZ, `es`, `it`, `pt`, `gb`, `ch`, `be`, `ca`, `jp`, `kr`...).
- **`F8`**: Temporarily switches to `US QWERTY` (very handy for typing a special character) without losing your current input.
- **`F10`**: Launches the automatic keyboard identification wizard in just a few keystrokes.
- **`F12`**: Quickly cycles to the next layout.

### 2.2 Authenticating
1. **First boot**: If no administrator account has been configured on disk yet, OrbitOne prompts you to set your administrator password (**12 characters minimum** with uppercase, lowercase, digit, and special character — accented letters such as `É`, `À`, `Ç` are fully supported).
2. **Command prompt**: Once logged in, the smart prompt displays in real time your identity, hostname, current directory, last command status (`● ok` or error code), and active theme:
   ```text
   # root@orbitone   ⌂ /  ● ok ✦ aqua >
   ```

> [!NOTE]
> **Why `jambar` instead of `sudo`?**  
> In OrbitOne, privilege elevation is called **`jambar`** (a Wolof word meaning *hero / brave warrior*). A standard user authorized in `/etc/jambarers` runs an administrative command with `jambar <command>` (for example `jambar config apply` or `jambar peers allow 192.168.1.50 rw`).

---

## 3. Mastering OrbitSense: Smart `Tab` Auto-Completion

In OrbitOne, the **`Tab`** key activates **OrbitSense**, a contextual input assistant smarter than those on Linux (`bash`/`zsh`), macOS, or Windows PowerShell. It works identically in both the **text console** and the **graphical terminal** of Orbit Workspace.

### The 7 Capabilities of the `Tab` Key in OrbitOne

| What you type then `Tab` | What **OrbitSense** does | Why it's better than Linux / Mac / Windows |
| :--- | :--- | :--- |
| `sys` + `Tab` | Completes the common prefix and displays the 5 commands with **their description**:<br>`▸ sysbench  Suite de benchmarks système`<br>`▸ sysctl    Paramètres du noyau à chaud (/proc/sys)`<br>`▸ sysfuzz   Fuzzer de robustesse des 84 syscalls`<br>`▸ sysinfo   Tableau de bord matériel et système`<br>`▸ syslog    Démon et journalisation RFC 5424` | No need to open `man` to guess the difference between two similar commands! |
| `sytsctl` + `Tab`<br>*(typo)* | **Automatically corrects** the typo and replaces it with `sysctl ` | On Linux/macOS, a typo blocks completion. OrbitSense tolerates up to 2 errors (Levenshtein $\le 2$). |
| `config ` + `Tab` | Suggests only the **valid subcommands** of `config` (`apply`, `cat`, `check`, `reset`, `status`, `test`, `--json`, `-f`, `-e`) | Zero external configuration required: 35+ commands have their subcommands and options built into the kernel. |
| `sysctl k` + `Tab` | Completes `sysctl kernel.` then suggests `kernel.hostname`, `kernel.osrelease`, `kernel.ostype`, `kernel.quantum_ticks` | Directly completes live internal kernel keys. |
| `ps aux \| gr` + `Tab` | Detects the pipe `\|` and completes the next command: `ps aux \| grep ` | Understands pipeline syntax and prefixes like `jambar` or `watch`. |
| `explain sys` + `Tab`<br>or `man net` + `Tab` | Knows that `explain` and `man` expect a **command name** (not a file) | Avoids cluttering suggestions with files from the current directory. |
| `cd /` + `Tab`<br>or `echo $H` + `Tab` | For `cd`, shows **only directories** (in cyan with `/`). For `$H`, shows variables with **their actual value** (`$HOME env=/home/root`). | Semantic filtering by object type and live variable preview. |

---

## 4. The 5-Step Journey: From Beginner to Senior Administrator

### Step 1 — Exploring Your Machine & Getting Help

OrbitOne is fully bilingual (**French `-f`** / **English `-e`**) and embeds its own offline manual for all 202 commands:

```bash
# 1. Display the complete thematic guide in French (or -e for English)
help all -f

# 2. Read the Live Manual page (with live preview)
man config -f
man free -f --try
man -k reseau
explain sysctl -f

# 3. Display the architectural comparison OrbitOne vs Linux / macOS
help vs -f

# 4. Change the visual theme of your command prompt
# (aqua, gold, ice, sn, civ, ml, bf, bn, tg, gb, fr, usa, cv, gn, lb, ng, sl, gbi, gc)
prompt set sn
prompt set civ
```

---

### Step 2 — Navigating and Manipulating Files Safely

All your usual POSIX/Linux habits work out of the box, enhanced with visual tools:

```bash
# Where am I? Visualize the tree breadcrumb from root /
wai

# List files with permissions, human-readable sizes, and type indicators
ls -laFh /etc

# Create a full directory tree in one command and edit a file
mkdir -p /tmp/projet/docs
write /tmp/projet/docs/notes.txt "OrbitOne est 100% Rust no_std"
append /tmp/projet/docs/notes.txt "Deuxième ligne de test"

# Display with line numbering (-n) and end-of-line marker (-E)
cat -n -E /tmp/projet/docs/notes.txt

# Search, sort, compare, and verify SHA-256 cryptographic integrity
grep -n "Rust" /tmp/projet/docs/notes.txt
sha256sum /tmp/projet/docs/notes.txt
```

> [!TIP]
> **Two complementary built-in editors:**  
> - **OrbitEdit (`edit`, `nano`, `kilo`)**: lightweight full-screen modeless editor, with UTF-8 safety, Undo/Redo (`Ctrl+Z`/`Ctrl+Y`), automatic `.bak` backup, and live validation of `/etc/services.conf`.
> - **Leger (`leger [-f|-d]`)**: modern modal editor (Vim + `Ctrl+P` Palette + LegerSense IntelliSense). Use `-f` for French word completion, `-d` for English, and `### rust`, `### c`, or `### alphabet` tags to scope IntelliSense to a specific domain. Type `help leger -f` for the full walkthrough!

---

### Step 3 — Inspecting Processes, Memory, and Hardware

Every diagnostic command can be read by a human (aligned, colorized tables) **or** exported as **pure JSON (`--json`)** for your scripts and dashboards:

```bash
# Full kernel identity and hardware architecture
uname -a
lscpu
lspci -v
lsblk -f

# RAM, Heap, and Swap status in human-readable format (-h) or JSON
free -h
free --json

# Active processes, listening network sockets, and live kernel parameters
ps aux
ss -tulnp
sysctl -a
dmesg -T --tail 15
```

---

### Step 4 — Administering the Network with `/etc/services.conf` & Zero-Trust LAN

No more juggling 7 incompatible configuration files like on Linux:

```bash
# 1. View the unified services dashboard (DNS, DHCP, Samba/SMB2)
config status -f

# 2. Check the syntactic and mathematical validity of /etc/services.conf
config check

# 3. Apply changes live (with per-service fault isolation:
#    if 1 service has an error, the other 6 valid services still start!)
config apply

# 4. Run the full in-memory self-test (DNS RFC 1035 + DHCP DORA + SMB2)
config test
```

**Protecting your local network with the Zero-Trust LAN firewall:**  
When a Windows, Mac, or Linux computer attempts to access an OrbitOne share, it is automatically placed in a pending approval queue:

```bash
# View active sessions AND pending LAN connection requests
who
peers

# Allow a remote host in read/write mode or block an intruder
peers allow 192.168.1.50 rw
peers deny 192.168.1.99
```

---

### Step 5 — Launching the Orbit Workspace GUI & Coding in C / ASM

OrbitOne includes a complete graphical desktop environment (**Orbit Workspace 3.5 — Obsidian Glass**) as well as a native compilation toolchain:

```bash
# 1. Launch the graphical desktop environment (Press Esc to return to the text terminal)
gui start

# 2. Test the self-hosted C99 compiler and the x86-64 ELF64 micro-assembler
cc test
as64 demo

# 3. Run a module in the WebAssembly virtual machine (sandboxed with fuel quota)
wasm demo

# 4. Run a full benchmark of CPU, memory, and VFS
sysbench all
```

---

## 5. Visual Cheat Sheet: The 30 Essential Commands

| Goal | OrbitOne Command | Recommended Tip / Option |
| :--- | :--- | :--- |
| **Get help** | `help all -f` or `man <cmd> -f` | Press `Tab` after `man ` to auto-complete the command (`-e` for English) |
| **Compare OrbitOne to Linux/Mac** | `help vs -f` | Displays the 4-pillar summary directly in the shell (`-e` for English) |
| **View RAM & Swap memory** | `free -h` | Add `-t` for total or `--json` for JSON output |
| **List processes** | `ps aux` or `top` | `killall <name>` or `pkill <pattern>` to stop a task |
| **View open TCP/UDP ports** | `ss -tulnp` | Compatible with Linux `iproute2` habits |
| **Inspect CPU & PCI** | `lscpu` / `lspci -v` / `lsblk -f` | All support `--json` |
| **Read kernel logs** | `dmesg -T` | `-l err` filters errors only |
| **Tune kernel parameters live** | `sysctl -a` | `sysctl -w kernel.hostname=my-server` |
| **Manage DNS, DHCP & Samba** | `config status -f` | `config check`, `config apply`, `config test` |
| **Who is connected / LAN requests** | `who` / `last` / `peers` | `peers allow <IP> rw` approves a host on the LAN (SMB2, HTTP, NFS, SSH) |
| **Browse the Web (Zero-Trust)** | `oweb [url]` / `browse` | Console browser with no JS or cookies (`--allow-lan` for private IPs) |
| **Zoom console font size** | `font [1x\|1.5x\|2x\|3x]` | Direct shortcuts: `Ctrl++`, `Ctrl+-`, `Ctrl+0` (UEFI GOP / Framebuffer) |
| **IP addresses & Routing** | `ip addr` / `ip route` / `ifconfig` | `ping <ip>` or `dns resolve <domain>` to test |
| **Explore files** | `ls -laFh` / `tree` / `wai` | `find /etc -name *.conf` to search for a file |
| **Read or edit a file** | `cat -n <f>` / `less <f>` / `leger <f>` | `leger --demo [-f\|-e]` opens the modern Vim editor (case, colors, fonts, IntelliSense); `Ctrl+P` opens the palette |
| **Switch help / editor language** | `help -f` / `help -e` / `leger -e` | `-f` (French) and `-e` (English) work on `help`, `man`, `explain`, `config`, and `leger` (`:lang fr\|en`) |
| **Verify a cryptographic hash** | `sha256sum <f>` / `sha512sum <f>` | `base64 <f>` and `base64 -d` to encode/decode |
| **Containers & Virtualization** | `container list` / `overlayfs list` | `container test` validates namespace isolation |
| **Graphical Desktop & Web Server** | `gui start` / `httpd start 8080` | `web get http://127.0.0.1:8080/api/status` |
| **Switch kernel profile (`Glass`/`Server`)** | `profile [status\|glass\|server]` | Restricted to `root`; persisted in `/etc/profile.conf` |
| **Check overall OS health** | `health` / `diagnose` / `selftest` | `sysfuzz` tests the robustness of all 84 system calls |

---

## 6. Frequently Asked Questions (FAQ) & Quick Troubleshooting

### What happens if I make a mistake in a service inside `/etc/services.conf`?
Thanks to OrbitOne's **Per-Service Fault Isolation**, **an error in a misconfigured service never affects the startup or update of the other properly configured services**! For example, if your `[dhcp]` section contains an address range error while `[dns]`, `[samba]`, `[sshd]`, and `[httpd]` are valid:
- The **6 valid services** start and immediately apply their new settings.
- Only the faulty service (`[dhcp]`) is **isolated**: it keeps its last healthy configuration and the exact anomaly (line number + key) is displayed in `config status -f` and `config apply -f`.

### How do I return to the text terminal after running `gui start`?
Simply press the **`Esc`** key or close the session from the Orbit Workspace menu. OrbitOne fully restores the VGA video memory (text + hardware character font) without any visual artifacts.

### I made a typo in a command, how do I fix it quickly?
Press **`Tab`**! Thanks to **OrbitSense**, if you type `ifocnfig` or `sytsctl` and then `Tab`, the kernel computes the edit distance and automatically replaces your input with `ifconfig ` or `sysctl `. You can also use `Ctrl+W` to delete the last word or the `↑`/`↓` arrow keys to recall your last 16 commands.

### On Windows (PowerShell), some Unicode frames display poorly in serial console (`-serial stdio`)
Run `chcp 65001` and `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` in PowerShell before running `cargo run`, so that Windows Terminal interprets the serial port's UTF-8 characters without *mojibake*. (QEMU's native VGA screen automatically converts UTF-8 to the CP437 hardware code page).

---

## Further Reading

- **[Comparative Manifesto: OrbitOne vs Linux, macOS & Windows 11](ORBITONE_VS_LINUX_MAC.md)** — Understand OrbitOne's 8 architectural advantages.
- **[Systems & Network Administrator MasterBook](ADMIN_MASTERBOOK_NETWORK_SERVICES.md)** — Complete manual for the 7 services (`DNS`, `DHCP`, `Samba` up to `PDC / AD DC`, `HTTP/HTTPS`, `SSH`, `NTP`, `NFSv3`) and Zero-Trust LAN security.
- **[Windows 10/11 Client Testing & PDC Domain Join Guide](WINDOWS_CLIENT_TESTING_GUIDE.md)** — Test SMB2, Zero-Trust `httpd`, and OrbitOne PDC domain join from PowerShell.
- **[Network Services Guide (`/etc/services.conf`)](services-configuration-guide.md)** — Configure a DNS, DHCP, and Samba server in 2 minutes.
- **[Dictionary of 203 Shell Commands](../reference/command-reference.md)** — Exhaustive syntax, bilingual `-f`/`-e` options, and examples.
- **[OrbitOne Master Book (15 Volumes)](../MASTER_BOOK.md)** — Complete deep dive into the `#![no_std]` Rust kernel code.
