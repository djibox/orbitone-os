> [Manuals](_index.md) · Use · **Public alpha** · [Français](../USER_GUIDE.md)

# OrbitOne OS — User Guide, Getting Started & Learning Path

For a first trial of version 1.3.0-alpha.1, sign in with a test account, then run `version`, `profile status`, `commands` and `hardware qa`. Press `q` to exit the pager. The catalog contains 209 entries including aliases. The desktop requires Glass and a compatible display. Blank disks do not automatically store session data.

If the license screen seems frozen, press **↓** without confirming. Record whether the selection changes. The **F2** log at the license screen requires the [B1 development build](GLASS_B1_B2_P3.md).

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

## 1. Boot from test media

Back up your data and disconnect unrelated disks. Check the image checksum before use. Choose the ISO for UEFI or the IMG for legacy BIOS on x86-64. Installation repartitions the target disk and Data remains unencrypted. Review the [installation checklist](OrbitOne-Procedure-Installation-BareMetal-Client.md) before writing anything.

Review the license at startup. After acceptance, Glass may present a graphical sign-in on compatible displays. Server shows a console. Once signed in, use `dmesg` to inspect boot diagnostics. If boot stops before sign-in, read the [troubleshooting guide](BOOT_TROUBLESHOOTING.md).

## 2. First Login, Keyboard & `jambar` Privilege Elevation

### 2.1 Choosing Your Keyboard Layout in One Key
Right from the login screen, a banner at the bottom reminds you of the hardware function keys:
- **`F9`**: Opens the interactive selector among **36 international layouts** (`fr` AZERTY, `us` QWERTY, `de` QWERTZ, `es`, `it`, `pt`, `gb`, `ch`, `be`, `ca`, `jp`, `kr`...).
- **`F8`**: Temporarily switches to `US QWERTY` (very handy for typing a special character) without losing your current input.
- **`F10`**: Launches the automatic keyboard identification wizard in just a few keystrokes.
- **`F12`**: Quickly cycles to the next layout.

### 2.2 Sign in and out

On a fresh system, enter `root` at the username prompt. Submit the first password field empty to begin setup, then choose and confirm a password following the [sign-in policy](AUTH_AND_JAMBAR.md). On an existing system, enter your current password. Use only masked prompts for secrets.

For a standard account, `jambar -l` shows elevation rules and `jambar -k` revokes the temporary ticket. After saving your work, use `logout` in the console.

## 3. Mastering OrbitSense: Smart `Tab` Auto-Completion

Use `Tab` for context-sensitive completion. Try these examples on a test session.

### The 7 Capabilities of the `Tab` Key in OrbitOne

| What you type then `Tab` | What **OrbitSense** does |
| :--- | :--- |
| `sys` + `Tab` | Completes the common prefix and displays the 5 commands with **their description**:<br>`▸ sysbench  Suite de benchmarks système`<br>`▸ sysctl    Paramètres du noyau à chaud (/proc/sys)`<br>`▸ sysfuzz   Fuzzer de robustesse des native system calls`<br>`▸ sysinfo   Tableau de bord matériel et système`<br>`▸ syslog    Démon et journalisation RFC 5424` |
| `sytsctl` + `Tab`<br>*(typo)* | **Automatically corrects** the typo and replaces it with `sysctl ` |
| `config ` + `Tab` | Suggests only the **valid subcommands** of `config` (`apply`, `cat`, `check`, `reset`, `status`, `test`, `--json`, `-f`, `-e`) |
| `sysctl k` + `Tab` | Completes `sysctl kernel.` then suggests `kernel.hostname`, `kernel.osrelease`, `kernel.ostype`, `kernel.quantum_ticks` |
| `ps aux \| gr` + `Tab` | Detects the pipe `\|` and completes the next command: `ps aux \| grep ` |
| `explain sys` + `Tab`<br>or `man net` + `Tab` | Knows that `explain` and `man` expect a **command name** (not a file) |
| `cd /` + `Tab`<br>or `echo $H` + `Tab` | For `cd`, shows **only directories** (in cyan with `/`). For `$H`, shows variables with **their actual value** (`$HOME env=/home/root`). |

---

## 4. The 5-Step Journey: From Beginner to Senior Administrator

### Step 1 — Exploring Your Machine & Getting Help

OrbitOne is fully bilingual (**French `-f`** / **English `-e`**) and embeds its own offline manual for all 209 commands:

```bash
# 1. Display the thematic guide in English
help all -e

# 2. Read the Live Manual page (with live preview)
man config -e
man free -e --try
man -k network
explain sysctl -e

# 3. Display the architectural comparison OrbitOne vs Linux / macOS
help vs -e

# 4. Change the visual theme of your command prompt
# (aqua, gold, ice, sn, civ, ml, bf, bn, tg, gb, fr, usa, cv, gn, lb, ng, sl, gbi, gc)
prompt set sn
prompt set civ
```

---

### Step 2 — Navigating and Manipulating Files Safely

Use a new temporary directory for this exercise.

```bash
# Where am I? Visualize the tree breadcrumb from root /
wai

# List files with permissions, human-readable sizes, and type indicators
ls -laFh /etc

# Create a full directory tree in one command and edit a file
mkdir -p /tmp/projet/docs
write /tmp/projet/docs/notes.txt "OrbitOne OS"
append /tmp/projet/docs/notes.txt "Second test line"

# Display with line numbering (-n) and end-of-line marker (-E)
cat -n -E /tmp/projet/docs/notes.txt

# Search, sort, compare, and verify SHA-256 cryptographic integrity
grep -n "OrbitOne" /tmp/projet/docs/notes.txt
sha256sum /tmp/projet/docs/notes.txt
```

> [!TIP]
> **Two complementary built-in editors:**
> - **OrbitEdit (`edit`, `nano`, `kilo`)**: lightweight full-screen modeless editor, with UTF-8 safety, Undo/Redo (`Ctrl+Z`/`Ctrl+Y`), automatic `.bak` backup, and live validation of `/etc/services.conf`.
> - **Leger (`leger [-f|-d]`)**: modern modal editor (Vim + `Ctrl+P` Palette + LegerSense IntelliSense). Use `-f` for French word completion, `-d` for English, and `### rust`, `### c`, or `### alphabet` tags to scope IntelliSense to a specific domain. Type `help leger -e` for the full walkthrough!

---

### Step 3 — Inspecting Processes, Memory, and Hardware

Several commands offer JSON output. Check individual options with `help`.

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

### Step 4 — Check networking

1. Record `config status --json` and `service status --json`. DHCP, SMB and NFS servers are disabled by default.
2. Back up the configuration and run `config check`. Resolve reported issues before root applies changes. Then verify each service separately.
3. On a private network, use `who` and `peers` to review LAN requests. Grant only the required permissions and revoke temporary access afterwards. See the [peer access guide](LAN_ZERO_TRUST_PEER_AUTH.md).
4. Keep SSH disabled. Server diagnostics on TCP 10022 exchange identification strings and close the connection. Remote access and SFTP are unavailable.

### Step 5 — Work in Glass

From the Glass console, run `wm start 1024x768` on a compatible display. Press **F7**, type the application name and press Enter.

| Entry | First trial |
| --- | --- |
| `otext` | Create two headings and insert or refresh the contents list with Ctrl+M. |
| `workbook` | Add a worksheet with Ctrl+T. In a formula, Ctrl+J selects the first reference. |
| `oprez` | Add a slide with Ctrl+Enter and start the presentation with Ctrl+P. |
| `omail` | Write a local draft. Ctrl+M opens the draft list. |
| `bsp` | Tile windows. Use `float` to restore free positioning. |

Use **Ctrl+S** to save and **F3** to reopen a file. Check the save message before exiting with Escape. Without a data disk, files held in memory disappear at shutdown. **Ctrl+Shift+R** lists available recovery copies. The [office guide](ORBIT_WORKSPACE.md) covers the vault, restoration and plaintext exports.

## 5. Visual Cheat Sheet: Useful Commands

| Goal | OrbitOne Command | Recommended Tip / Option |
| :--- | :--- | :--- |
| **Get help** | `help all -e` or `man <cmd> -e` | Press `Tab` after `man ` to auto-complete the command (`-e` for English) |
| **Compare OrbitOne to Linux/Mac** | `help vs -e` | Displays the 4-pillar summary directly in the shell (`-e` for English) |
| **View RAM & Swap memory** | `free -h` | Add `-t` for total or `--json` for JSON output |
| **List processes** | `ps aux` or `top` | `killall <name>` or `pkill <pattern>` to stop a task |
| **View open TCP/UDP ports** | `ss -tulnp` | Compatible with Linux `iproute2` habits |
| **Inspect CPU & PCI** | `lscpu` / `lspci -v` / `lsblk -f` | All support `--json` |
| **Read kernel logs** | `dmesg -T` | `-l err` filters errors only |
| **Tune kernel parameters live** | `sysctl -a` | `sysctl -w kernel.hostname=my-server` |
| **Manage DNS, DHCP & Samba** | `config status -e` | `config check`, `config apply`, `config test` |
| **Who is connected / LAN requests** | `who` / `last` / `peers` | `share peer allow <IP> ro 600` grants a test host read-only access for ten minutes |
| **Browse the Web (Zero-Trust)** | `oweb [url]` / `browse` | Console browser with no JS or cookies (`--allow-lan` for private IPs) |
| **Zoom console font size** | `font [1x\|1.5x\|2x\|3x]` | Direct shortcuts: `Ctrl++`, `Ctrl+-`, `Ctrl+0` (UEFI GOP / Framebuffer) |
| **IP addresses & Routing** | `ip addr` / `ip route` / `ifconfig` | `ping <ip>` or `dns resolve <domain>` to test |
| **Explore files** | `ls -laFh` / `tree` / `wai` | `find /etc -name *.conf` to search for a file |
| **Read or edit a file** | `cat -n <f>` / `less <f>` / `leger <f>` | `leger --demo [-f\|-e]` opens the modern Vim editor (case, colors, fonts, IntelliSense); `Ctrl+P` opens the palette |
| **Switch help / editor language** | `help -f` / `help -e` / `leger -e` | `-f` (French) and `-e` (English) work on `help`, `man`, `explain`, `config`, and `leger` (`:lang fr\|en`) |
| **Verify a cryptographic hash** | `sha256sum <f>` / `sha512sum <f>` | `base64 <f>` and `base64 -d` to encode/decode |
| **Containers & Virtualization** | `container list` / `overlayfs list` | `container test` validates namespace isolation |
| **Local HTTP checks** | `httpd test` and `web test` | An anonymous dashboard request must return 401. |
| **Switch kernel profile (`Glass`/`Server`)** | `profile [status\|glass\|server]` | Restricted to `root`; persisted in `/etc/profile.conf` |
| **Check overall OS health** | `health` / `diagnose` / `selftest` | `sysfuzz` tests the robustness of the available system calls |

---

## 6. Troubleshooting

- **Configuration rejected** — Read the `config check` diagnostics and compare the active settings with the proposed file. See the [service guide](services-configuration-guide.md).
- **Windows do not move** — Check the available space and the status of `wm`. Press F5 to retry.
- **Saved in memory only** — Keep the session open and back up documents to verified storage before shutdown. See the [persistence guide](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md).
- **Unknown command** — Press Tab and consult the [shell catalog](../reference/command-reference.md).

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.
