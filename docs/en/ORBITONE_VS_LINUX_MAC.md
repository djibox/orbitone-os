> **Language:** [Français](../ORBITONE_VS_LINUX_MAC.md) | **English**

# OrbitOne OS vs Linux, macOS, Windows 11 & HarmonyOS — Architectural Manifesto & Technical Comparison

<div align="center">

```
  ██████╗ ██████╗ ██████╗ ██╗████████╗ ██████╗ ███╗   ██╗███████╗
 ██╔═══██╗██╔══██╗██╔══██╗██║╚══██╔══╝██╔═══██╗████╗  ██║██╔════╝
 ██║   ██║██████╔╝██████╔╝██║   ██║   ██║   ██║██╔██╗ ██║█████╗  
 ██║   ██║██╔══██╗██╔══██╗██║   ██║   ██║   ██║██║╚██╗██║██╔══╝  
 ╚██████╔╝██║  ██║██████╔╝██║   ██║   ╚██████╔╝██║ ╚████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**POSIX Muscle-Memory Compatibility • Modern Ergonomics • Structured Observability (`--json`) • `no_std` Kernel Safety**

[![Architecture](https://img.shields.io/badge/Architecture-100%25_Rust_no__std-DEA584.svg?style=for-the-badge&logo=rust)](../../README.md)
[![Commands](https://img.shields.io/badge/Shell_Commands-203_Native_Builtins-00bcd4.svg?style=for-the-badge)](../reference/command-reference.md)
[![Safety](https://img.shields.io/badge/Zero_Panic_%26_Safety-100%25_CI_Verified-4caf50.svg?style=for-the-badge)](../../scripts/check_zero_panic.py)
[![Zero Trust](https://img.shields.io/badge/LAN_Network-Zero--Trust_Peer_Auth-7c4dff.svg?style=for-the-badge)](../LAN_ZERO_TRUST_PEER_AUTH.md)

</div>

---

> [!IMPORTANT]
> **Why does OrbitOne exist?**  
> General-purpose operating systems (**Linux**, **macOS / Darwin**, **Windows 11 NT**, **HarmonyOS**) carry either **35 to 50 years of C/C++ legacy** (fragmented userland tools, scattered and contradictory configuration files, text outputs impossible to parse cleanly without `awk`/`sed`, structural memory vulnerabilities) or a **cloud/proprietary-bus orientation** lacking unified local server and system tooling.  
> **OrbitOne OS** preserves **100% of a senior Linux engineer's muscle memory** while eliminating historical debt through a **unified, deterministic, and self-documented Rust `#![no_std]` architecture**.

---

## Executive Summary

1. [The 4 Pillars of the OrbitOne Philosophy](#1-the-4-pillars-of-the-orbitone-philosophy)
2. [Global Comparison Matrix: OrbitOne vs Linux vs macOS vs Windows 11 vs HarmonyOS](#2-global-comparison-matrix-orbitone-vs-linux-vs-macos-vs-windows-11-vs-harmonyos)
3. [OrbitOne's 8 Architectural Advantages](#3-orbitones-8-architectural-advantages)
   - [3.1 Universal Structured Observability (Native `--json` Across the OS)](#31-universal-structured-observability-native---json-across-the-os)
   - [3.2 Single Network Source of Truth (`/etc/services.conf`) & Per-Service Fault Isolation](#32-single-network-source-of-truth-etcservicesconf--per-service-fault-isolation)
   - [3.3 Native Zero-Trust LAN Security (`peers`, `who`, `lastb` & `jambar`)](#33-native-zero-trust-lan-security-peers-who-lastb--jambar)
   - [3.4 Formal Memory Safety & Compiler-Verified "Zero-Panic" Invariant](#34-formal-memory-safety--compiler-verified-zero-panic-invariant)
   - [3.5 Embedded Bilingual Manual & Live Self-Tests (`man -f`, `<cmd> test`)](#35-embedded-bilingual-manual--live-self-tests-man--f-cmd-test)
   - [3.6 Consistency of the CLI Arsenal (202 Integrated POSIX + Modern Commands)](#36-consistency-of-the-cli-arsenal-202-integrated-posix--modern-commands)
   - [3.7 "Orbit Workspace 3.5 — Obsidian Glass" GUI & Artifact-Free VGA Return](#37-orbit-workspace-35--obsidian-glass-gui--artifact-free-vga-return)
   - [3.8 "OrbitSense" Smart Auto-Completion (`Tab`) & "Obsidian Harmony" Boot Splash](#38-orbitsense-smart-auto-completion-tab--obsidian-harmony-boot-splash)
4. [Side-by-Side Comparison by Administration Scenario](#4-side-by-side-comparison-by-administration-scenario)
5. [Mapping OrbitOne's 202 Commands Against GNU/Linux & macOS](#5-mapping-orbitones-202-commands-against-gnulinux--macos)

---

## 1. The 4 Pillars of the OrbitOne Philosophy

Every command, every system call, and every daemon in OrbitOne obeys four strict engineering laws:

```mermaid
flowchart LR
    P1["1. POSIX Muscle-Memory Compatibility\n(ls -lahtr, ps aux, ss -tulnp,\nsysctl -a, df -h, uname -a)"] --> Core(("Kernel & Shell\nOrbitOne OS\n(202 Commands)"))
    P2["2. Modern Ergonomics\n(Visual bars, direct sorting,\ncat -n/-E, mkdir -p, man -f)"] --> Core
    P3["3. Structured Observability\n(Universal --json flag,\nBilingual FR/EN -f / -e)"] --> Core
    P4["4. no_std Kernel Safety\n(0 panic!, 100% // SAFETY:,\n0 Clippy warnings, 779 tests)"] --> Core
```

| Pillar | What Linux / macOS does | What **OrbitOne OS** does |
| :--- | :--- | :--- |
| **1. POSIX Muscle-Memory Compatibility** | On macOS (BSD), `ps aux`, `ss`, `free`, `lsblk`, and `ip addr` fail or have flags incompatible with GNU/Linux. | A Linux administrator's muscle memory (`uname -a`, `ps aux`, `free -h`, `df -h`, `ss -tulnp`, `lscpu`, `lspci`, `lsblk`, `sysctl -a`) works **immediately and frictionlessly**. |
| **2. Modern Ergonomics** | Commands frozen in 1970s teletype conventions (raw bytes, cryptic errors). | Aligned output, smart human-readable units (`Ki`, `Mi`), explicit health indicators (`ok`/`warn`/`failed`), and line-accurate diagnostics. |
| **3. Structured Observability** | Every tool (`ps`, `df`, `free`, `uname`, `id`, `netstat`) has an incompatible ad-hoc text format, forcing brittle regex hacks. | **All status commands accept `--json`** natively and produce a strict, deterministic JSON schema directly consumable by scripts or REST APIs. |
| **4. `no_std` Kernel Safety** | Monolithic C kernels exposed to pointer errors and userland utilities that can crash (`SIGSEGV`). | **100% Rust `#![no_std]`**, 0 `unwrap()`/`expect()`/`panic!()` outside tests ([`check_zero_panic.py`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_zero_panic.py)), 100% of `unsafe` blocks documented ([`check_unsafe_docs.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_unsafe_docs.sh)). |

---

## 2. Global Comparison Matrix: OrbitOne vs Linux vs macOS vs Windows 11 vs HarmonyOS

| Technical Dimension | **OrbitOne OS** | **GNU / Linux (Ubuntu / RHEL)** | **macOS (Darwin / XNU)** | **Windows 11 (NT)** | **HarmonyOS (OpenHarmony / NEXT)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kernel Language & Memory Safety** | Yes **100% Rust `#![no_std]`** (Compile-time safety, 0 legacy C) | Partial ~99% C89/C11 (Experimental Rust limited to a few drivers) | No C / C++ / Objective-C++ (XNU Mach + BSD) | No Mostly C / C++ (a few recent Rust components) | Partial C/C++ microkernel (LiteOS / HongMeng) + ArkTS userland |
| **Static "Zero-Panic" Guarantee** | Yes **CI-blocking** (`check_zero_panic.py` rejects any `unwrap`/`panic`) | No `BUG_ON()` / `panic()` present in thousands of kernel paths | No XNU kernel panics | No BSOD (`KeBugCheckEx`) | No Kernel panics / watchdog reboots |
| **Universal `--json` Structured Output** | Yes **Native across all system/network/storage commands** | Partial (`ip -j`, `lsblk -J`, but missing from `free`, `uname`, `ps`, `df`, `id`) | No Virtually non-existent on base BSD tools | Partial PowerShell objects (heavy, verbose, non-POSIX) | No Mobile-oriented `hdc`/shell tools without server `--json` |
| **Network Services Configuration** | Yes **1 single declarative file** (`/etc/services.conf` + `config check/apply`) | No Fragmented (`resolv.conf`, `systemd-resolved`, `dhcpd.conf`, `smb.conf`, `exports`, `sshd_config`) | No Opaque (`scutil`, `launchd` XML/binary plists, `NetFS`) | No Scattered (Windows Registry, MMC, GPO, Netsh) | No UI/SoftBus-centric settings without unified server stack |
| **Forward (`A`) & Reverse (`PTR`) DNS Zones** | Yes **Unified & Smart (`auto_ptr = true`)**: 1 `record = name ip` line auto-generates `in-addr.arpa` `PTR`; `named ptr` accepts direct IPv4 | No BIND9 requires 2 separate files (`db.zone` + `db.x.x.x` with manually reversed octets) and manual `Serial` bumps | Partial mDNS `.local` only; no built-in declarative authoritative `A`+`PTR` zone | Partial Separate Forward/Reverse trees in MMC; "Update PTR" checkbox frequently drifts | No Local SoftBus/mDNS discovery only; no authoritative `A`/`PTR` server |
| **Multi-Profile Zero-Trust Disk Persistence** | Yes **HMAC-SHA256 sealed atomic A/B** (`StoragePolicy::for_profile`): Flash wear-leveling on SBC/Mobile/TV/Auto, write-through auth, foreign-disk refusal | Partial `ext4`/`overlayfs` without native config HMAC sealing; `/etc` writable by root | Partial Encrypted APFS + SSV (Sealed System Volume), complex outside Apple ecosystem | Partial NTFS + BitLocker + monolithic Registry prone to corruption | Partial Read-only EROFS system + Flash userdata, no unified server policy |
| **System Updates (`update`) & Upgrades (`upgrade`)** | Yes **2 distinct non-destructive commands**: `install update` (in-place ESP/`os-release` fixes without touching `/etc/services.conf`) + `install upgrade` (atomic A/B slot + additive `/etc/services.conf` merge preserving user values) | No `apt upgrade`/`dist-upgrade` mutates in-place, blocking `.dpkg-new` prompts or `/etc` overwrites (OSTree is heavy for small patches) | Partial Monolithic SSV snapshots: even minor fixes require heavy full-volume reboots | No `WinSxS` bloat, reboot loops, Registry & service corruption | Partial Solid embedded A/B OTA, but lacks declarative `/etc` server config merge |
| **Resilience on Config Error** | Yes **Per-Service Fault Isolation** (If 1 service is misconfigured, the other 6 start/apply normally; only the faulty service is isolated) | No `systemd` failure cascade (`Dependency failed`) or abrupt daemon crash at boot | No Silent failure in `launchd` without unified diagnostics | No Windows service startup failure or GPO lock | No SAMGR system service restart without granular CLI rollback |
| **Multi-OS LAN Access Control** | Yes **Native kernel-level Zero-Trust** (`peers allow/deny`, queue visible in `who`/`last`) | No Implicit by default once a daemon listens (requires external `nftables` + `fail2ban`) | Partial Opaque application firewall without unified CLI queue | Partial Complex profile-based Windows Defender firewall | Partial Trust tied to cloud account / paired device |
| **Privilege Elevation & Audit** | Yes **`jambar` + capability-based RBAC + native `faillock` lockout** | Partial `sudo` (history of critical C CVEs such as Baron Samedit) | Partial BSD `sudo` + complex TCC | Partial Graphical UAC | No Mobile app permissions (no server `sudo`/RBAC) |
| **Live Kernel & Service Self-Tests** | Yes **Built into every subsystem** (`selftest`, `config test`, `named test`, `paging selftest`) | No Requires installing `kselftest` or heavy external suites | No No kernel self-test accessible to the administrator | No No built-in kernel self-test | No No production CLI `selftest` suite |
| **Offline Embedded Documentation** | Yes **Native bilingual FR/EN + JSON** (`man <cmd> -f`, `explain all --json`) | Partial English-only roff `man` pages by default, absent from minimal containers | Partial Often outdated BSD `man` pages | No `Get-Help` requires an initial network download | No External developer docs only |
| **Shell Auto-Completion (`Tab`)** | Yes **Native OrbitSense** (Live descriptions, Levenshtein $\le 2$ fuzzy correction, pipes `\|`, subcommands, `sysctl` keys, `$VAR` with value, GUI terminal) | Partial Silent `bash` without descriptions; requires `zsh` + heavy third-party plugins | Partial `zsh` without native descriptions or fuzzy `Tab` correction | Partial PowerShell `TabExpansion2` without fuzzy spelling correction | No Minimal shell without smart completion |
| **Boot Experience** | Yes **Obsidian Harmony Splash** (3D logo, 6-step gauge, `[Yes]` badges, logs kept in `dmesg` + serial port) | No Unordered avalanches of `printk` traces or heavy Plymouth | Partial Silent Apple logo with no subsystem indicator | Partial Silent spinner with no progress diagnostics | Partial Proprietary animation without kernel CLI telemetry |
| **Modern Editor & IntelliSense** | Yes **Kernel-integrated `leger`** (Full Vim, FR/UTF-8 case, 12 colors, 9 fonts, `LegerSense` IntelliSense, `Ctrl+P` palette, bilingual `-f`/`-e`) | Partial Basic `vi`/`nano`; Vim/Neovim + LSP require heavy external plugins | Partial Minimalist `vi`/`nano` without native IntelliSense | No Notepad / no native Vim terminal editor | No No built-in terminal editor |
| **CWD Protection on Deletion** | Yes **Alert + Confirmation `[y/N]` + Automatic redirect to healthy parent** | No Leaves terminal in a corrupted orphaned directory | No Leaves terminal in a corrupted orphaned directory | No Blocks operation with a locking error | No Standard POSIX behavior without protection |
| **Disk Footprint & Boot Time** | Yes **~3 to 5 MB ISO image, < 1 second boot** with 203 tools, GUI, `leger` editor, C compiler, and assembler | No 800 MB to 4 GB, 5 to 25 seconds boot | No > 15 GB, 15 to 30 seconds boot | No > 25 GB, 15 to 40 seconds boot | Partial ~2 to 8 GB depending on embedded/mobile target |

---

## 3. OrbitOne's 8 Architectural Advantages

### 3.1 Universal Structured Observability (Native `--json` Across the OS)

On Linux or macOS, retrieving available memory, kernel version, listening sockets, and mounted disks in a script requires chaining `grep`, `awk`, `sed`, and `tr` — with the risk that a `procps` update or a different locale breaks the script in production.

On **OrbitOne**, the `--json` flag is a **first-class kernel contract**:

```bash
# System identity, CPU, memory, processes, sockets, and kernel parameters in pure JSON:
uname --json
free --json
ps --json
ss --json
lscpu --json
lspci --json
lsblk --json
sysctl --json
dmesg --json
df --json
id --json
who --json
config status --json
leger --json /etc/services.conf -f
```

Concrete example of `free --json` output in OrbitOne ([`src/commands/coreutils.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/coreutils.rs)):
```json
{
  "mem": {
    "total": 67108864,
    "used": 1310720,
    "free": 65732608,
    "shared": 16384,
    "buff_cache": 65536,
    "available": 65765376,
    "heap_size": 4194304,
    "heap_allocated": 1048576
  },
  "swap": {
    "total": 1048576,
    "used": 0,
    "free": 1048576
  }
}
```

---

### 3.2 Single Network Source of Truth (`/etc/services.conf`) & Per-Service Fault Isolation

Configuring an infrastructure server (DNS + DHCP + Samba SMB2 + NFSv3 + HTTP/HTTPS + SSH + NTP) on Linux requires mastering **7 incompatible syntaxes** (C-style `named.conf`, ISC `dhcpd.conf`, Samba INI `smb.conf`, column `/etc/exports`, space-delimited `sshd_config`, `chrony.conf`, `nginx.conf`). Worse still: in traditional centralized-config systems (or with `systemd` dependency chains), **a single syntax error can block the entire network stack from starting**.

On **OrbitOne**, all 7 network services are governed by **a single typed declarative file** (`/etc/services.conf`, [`src/services_conf.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/services_conf.rs)) equipped with **Per-Service Fault Isolation**:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator (root / jambar) or Boot PID 1
    participant CLI as `config` / `init` Command
    participant Parser as Isolation Engine (src/services_conf.rs)
    participant Healthy as 6 Healthy Services (DNS, Samba, HTTP, SSH, NTP, NFS)
    participant Faulty as Faulty Service (e.g., DHCP pool_start > pool_end)

    Admin->>CLI: config apply (or system boot)
    CLI->>Parser: Tolerant parsing & independent validation of all 7 domains
    Parser->>Healthy: Immediately applies new valid configurations (6/7)
    Parser->>Faulty: Isolates error & keeps last known healthy configuration (1/7)
    CLI-->>Admin: Explicit report: 6/7 applied, 1/7 isolated + exact line number
```

- **Per-Service Fault Isolation (*Zero Collateral Damage*)**: If a service contains an error in `/etc/services.conf` (for example, an inverted address range in `[dhcp]`), **it never affects the startup or update of the other 6 properly configured services** (`[dns]`, `[samba]`, `[httpd]`, `[sshd]`, `[ntpd]`, `[nfsd]`). Healthy services start immediately with their new settings, while only the misconfigured service is isolated on its healthy fallback state and reported in `config status`.
- **Preventive validation (`config check`)**: Verifies the mathematical consistency of CIDR masks, DHCP ranges, ports, and export paths before any modification, and displays the granular health summary (`6/7 valid services, 1/7 in error`).
- **Unified Forward & Reverse DNS Zones (`auto_ptr = true`)**: Instead of maintaining two separate zone files as in BIND9/Linux (`db.zone` + `db.in-addr.arpa` with manually reversed octets) or suffering `A`/`PTR` drift as in Windows DNS, a single `record = nas 192.168.1.20` directive in `[dns]` auto-qualifies the hostname (`nas.orbitone.local`) **and** generates its reverse `PTR` record (`20.1.168.192.in-addr.arpa`). Manual overrides (`ptr = 192.168.1.20 custom.orbitone.local` or `named ptr`) accept a direct IPv4 without manual octet reversal and are protected from automatic overwrite.
- **End-to-end self-test (`config test` / `named test`)**: Simulates in memory both forward (`A`) **and** reverse (`PTR`) RFC 1035 DNS queries, a complete DHCP DORA cycle (`Discover -> Offer -> Request -> Ack`), an SMB2 negotiation, and an NFSv3 mount to prove the stack actually works.
- **Non-destructive Maintenance (`install update` & `install upgrade`)**: `install update` applies corrective patches on the active slot without touching `/etc/services.conf`, `/home`, or `/var`; `install upgrade` deploys major kernel + service upgrades onto the **passive A/B slot** with `.BAK` backup, persistent boot switch (`ORBITONE.CFG` + `LIMINE.CFG` + `uefi-boot` double fallback), and **additive non-destructive `/etc/services.conf` merge** (100% of user values preserved).

---

### 3.3 Native Zero-Trust LAN Security (`peers`, `who`, `lastb` & `jambar`)

On Linux, macOS, or Windows, as soon as a file share (Samba/NFS) or web service is opened on the local network, any machine on the LAN can attempt to interact with the daemon.

OrbitOne introduces a **native kernel-level Zero-Trust LAN barrier** ([`src/peer_auth.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/peer_auth.rs)):
1. **Automatic quarantine**: Any new external machine (Windows, Linux, macOS) attempting to connect over SMB2, NFSv3, or WebDAV is intercepted before ever reaching the filesystem.
2. **OS fingerprinting & immediate visibility**: The request appears instantaneously in `who`, `w`, `last`, `lastb`, and `peers` with the IPv4 address, detected remote OS, protocol, and requested access level (`ro`/`rw`).
3. **Explicit approval by `UID 0`**: The administrator decides in one command:
   ```bash
   peers                        # Lists pending connection requests and active rules
   peers allow 192.168.1.50 rw  # Authorizes the host in read/write mode (persisted in /etc/orbit_peers.conf)
   peers deny 192.168.1.99      # Permanently blocks the host
   ```

---

### 3.4 Formal Memory Safety & Compiler-Verified "Zero-Panic" Invariant

Where Linux and macOS rely on human discipline in C, OrbitOne enforces **three automated barriers** on every build:

1. **Zero-Panic Barrier ([`scripts/check_zero_panic.py`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_zero_panic.py))**: Scans all of `src/` and rejects any call to `.unwrap()`, `.expect()`, `panic!()`, `todo!()`, `unimplemented!()`, or `unreachable!()` in kernel code.
2. **`unsafe` Documentation Barrier ([`scripts/check_unsafe_docs.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/check_unsafe_docs.sh))**: Enables `#![deny(clippy::undocumented_unsafe_blocks)]` across the entire kernel. No `unsafe` block can compile without a `// SAFETY:` comment demonstrating its hardware invariant.
3. **Host Unit Test Ratchet ([`scripts/test_host_coverage.sh`](file:///home/ldjiba/Sources/repos/rustos-kernel/scripts/test_host_coverage.sh))**: Runs **779 unit tests** directly on the host in under 3 seconds (scheduler, VFS, Ext2, FAT32, DNS, DHCP, SMB2, TLS 1.3, ChaCha20-Poly1305, Ed25519, x86-64 assembler, C compiler, WASM, GUI) with a ratchet floor that prevents any regression.

---

### 3.5 Embedded Bilingual Manual & Live Self-Tests (`man -f`, `<cmd> test`)

On a minimal Linux server, container image, or rescue environment (*initramfs*), `man` is often not even installed, and when it is, it is exclusively in English and lacks JSON examples.

On **OrbitOne**, all **204 commands** embed their complete documentation directly inside the kernel binary ([`src/commands/man.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/man.rs) and [`src/commands/help.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/commands/help.rs)) via **OrbitOne Live Manual**:
- `man <command>` or `explain <command>`: Displays an adaptive 256-color ANSI card (tinted to the active `prompt` theme), with summary, syntax, `Tab`-synchronized subcommands, options, notes, and examples.
- **Live kernel & RBAC context**: `man` injects the real-time system state (IP/`eth0`/`wlan0`, `/proc/meminfo`, `/etc/services.conf` status, Glass vs Server LTS profile) and checks whether the user holds the required RBAC capability (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, etc.).
- `man -k <keyword>` & typo tolerance: Semantic search across FR/EN descriptions and subcommands, with fuzzy suggestions (`fuzzy_edit_distance`) on typos.
- `man <command> --try`: Runs a live read-only preview below the card (for `free`, `uname`, `net`, `ps`, `lsblk`, `config`, etc.).
- `man <command> -f` / `help all -f`: Instantly switches the entire manual to **French** (or `-e` for **English**).
- `man <command> --json` / `explain all --json`: Exports the documentation catalog and live context in JSON format.

---

### 3.6 Consistency of the CLI Arsenal (202 Integrated POSIX + Modern Commands)

OrbitOne unifies in a single coherent kernel the tools that, on Linux, require installing dozens of separate packages (`coreutils`, `util-linux`, `procps-ng`, `iproute2`, `pciutils`, `dnsutils`, `net-tools`, `psmisc`, `diffutils`, `findutils`, `openssl`, `gcc`, `binutils`):

- **Hardware & Kernel Diagnostics**: `lscpu`, `lspci [-v|-n]`, `lsblk [-f]`, `dmesg [-T|-l]`, `sysctl [-a|-w]`, `free [-h|-m|-t]`, `uname [-a|-s|-r|-m]`, `uptime`, `top`, `ps [aux|-ef]`.
- **Files & Advanced Search**: `ls [-laShFtr]`, `cat [-n|-b|-E]`, `mkdir [-p]`, `touch`, `grep [-invcr]`, `find [-name|-type|-maxdepth|-size]`, `df [-h|-i]`, `du [-sh]`, `stat`, `tree`, `file`, `ln -s`.
- **Text Pipelines & Cryptography**: `sort [-r|-n|-u]`, `uniq [-c|-d|-u]`, `cut -d -f`, `diff [-u|-q]`, `wc`, `head`, `tail`, `sha256sum`, `sha512sum`, `crc32`, `base64 [-d]`, `hexdump`, `xxd`.
- **Networking & Security**: `ip`, `ss [-tulnp]`, `netstat`, `ping`, `arping`, `arp`, `route`, `dig`, `host`, `nslookup`, `tcpdump`, `iptables`, `peers`, `who`, `last`, `lastb`, `id`, `groups`, `jambar`.
- **Embedded Native Development**: Self-hosted C compiler (`cc`), x86-64 Assembler (`as64`), WebAssembly VM (`wasm`), full-screen editor (`edit`), ELF inspector (`ldd`).

---

### 3.7 "Orbit Workspace 3.5 — Obsidian Glass" GUI & Artifact-Free VGA Return

Unlike headless Linux servers where launching a GUI requires installing Xorg/Wayland and hundreds of megabytes of dependencies, OrbitOne natively integrates **Orbit Workspace 3.5 — Obsidian Glass Edition** (`gui start`):
- **Obsidian Glass Design**: Translucent top bar with live status pill, rounded floating dock, hybrid macOS/Windows 11 window buttons, 17×12 anti-aliased vector cursor, and built-in interactive graphical terminal.
- **Full Hardware VGA VRAM Save/Restore**: When exiting the GUI (`Esc` or `gui stop`), OrbitOne saves and restores not only the 2,000 text cells, but also the **16 KiB of VGA font glyphs in Plane 2** ([`src/arch/x86_64/local_console.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/arch/x86_64/local_console.rs)), guaranteeing an instant return to the 80×25 text terminal with zero color corruption under QEMU/BGA.

---

### 3.8 "OrbitSense" Smart Auto-Completion (`Tab`) & "Obsidian Harmony" Boot Splash

On traditional shells (`bash`, `ash`, `dash`, `ksh`), the `Tab` key merely beeps or dumps a raw list of names with no context, fails on the slightest typo, and ignores subcommands unless an external package (`bash-completion`) is installed.

OrbitOne natively integrates **OrbitSense** ([`src/line_editor.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/line_editor.rs), [`src/console.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/console.rs), [`src/gui/workspace.rs`](file:///home/ldjiba/Sources/repos/rustos-kernel/src/gui/workspace.rs)):
- **Live descriptions**: When a prefix matches $\le 6$ commands (e.g., `sys` + `Tab`), OrbitSense displays each command along with its description (`▸ sysctl — Paramètres du noyau à chaud (/proc/sys)`).
- **Fuzzy spelling correction (*Fuzzy Tab*)**: If no exact prefix matches (e.g., `sytsctl` or `ifocnfig` + `Tab`), OrbitSense computes the bounded Levenshtein edit distance ($\le 2$) and automatically corrects the command.
- **Awareness of `|` pipelines, `jambar`, and subcommands**: Completes commands after a pipe (`ps aux | gr` $\rightarrow$ `ps aux | grep `), after `jambar`/`watch`, as well as subcommands, options (`--json`, `-tulnp`), and `sysctl` kernel keys (`kernel.hostname`, `net.ipv4.ip_forward`, `vm.swap_enabled`) for over 35 system commands.
- **`$VAR` preview & smart VFS filtering**: Typing `$H` + `Tab` displays `$HOME (env=/home/root)` and `$HOSTNAME (env=orbitone)`; `cd ` + `Tab` filters exclusively for directories.
- **"Obsidian Harmony" Visual Boot**: From power-on, the VGA screen displays a 6-milestone structured boot sequence with a progress bar and `[]` badges, while keeping 100% of technical logs in `dmesg` and on the serial port.

---

## 4. Side-by-Side Comparison by Administration Scenario

### Scenario A: Configuring and Verifying a DNS + DHCP + Samba Server (+ Fault Tolerance)
| Step | On **GNU / Linux** | On **OrbitOne OS** |
| :--- | :--- | :--- |
| **1. Edit config** | Edit `/etc/bind/named.conf`, `/etc/dhcp/dhcpd.conf`, and `/etc/samba/smb.conf` (3 different formats) | `edit /etc/services.conf` (1 single declarative INI file for all 7 services) |
| **2. Validate syntax** | `named-checkconf && dhcpd -t && testparm` (3 separate tools) | `config check` (validates everything with exact line number and `X/7 valid services` score) |
| **3. Apply without downtime** | `systemctl reload named isc-dhcp-server smbd` | `config apply` (atomic in-memory switch) |
| **4. On error in 1 service** | Daemon crashes or blocks dependent `systemd` units | **Per-Service Fault Isolation**: the 6 properly configured services start normally; only the faulty service is isolated on its previous healthy config |
| **5. Test operation** | Launch an external client or `dig` + `dhcping` + `smbclient` | `config test` (built-in full DNS + DHCP DORA + SMB2 self-test) |

### Scenario B: Auditing Connections and Access Requests on the Local Network
| Need | On **GNU / Linux** | On **OrbitOne OS** |
| :--- | :--- | :--- |
| **Who is connected + LAN requests?** | `who` (shows only local PTYs, ignores Samba/NFS) | `who` or `w` (displays local session **and** pending Zero-Trust LAN requests) |
| **Failed access history** | `lastb` + `grep` in `/var/log/auth.log` + Samba logs | `lastb` (aggregates `/var/log/auth.log` and Zero-Trust LAN rejections) |
| **Approve an external host** | Edit `nftables`/`iptables` + `smb.conf` + `/etc/exports` | `peers allow 192.168.1.50 rw` |

### Scenario C: Inspecting Full Machine State in JSON
| Need | On **GNU / Linux** | On **OrbitOne OS** |
| :--- | :--- | :--- |
| **RAM & Swap memory in JSON** | No (`free` has no `--json` option; requires `awk` on `/proc/meminfo`) | Yes `free --json` |
| **Processes & Daemons in JSON** | No (`ps` has no `--json` option) | Yes `ps --json` |
| **Listening sockets & ports in JSON** | No (`ss` has no `--json` option) | Yes `ss --json` |
| **PCI bus & Drivers in JSON** | No (`lspci` has no `--json` option) | Yes `lspci --json` |
| **`/proc/sys` parameters in JSON** | No (`sysctl` has no `--json` option) | Yes `sysctl --json` |

---

## 5. Mapping OrbitOne's 202 Commands Against GNU/Linux & macOS

| Category | Standard & Upgraded Commands in OrbitOne | OrbitOne Exclusives |
| :--- | :--- | :--- |
| **Identity, Time & Sessions** | `uname [-a\|-s\|-r\|-m]`, `hostname`, `date [-I\|-R\|+FMT]`, `uptime`, `id [-u\|-g\|-G\|-n]`, `groups`, `who`, `w`, `last`, `lastb`, `login`, `logout`, `su`, `passwd`, `hwclock` | `--json` on `uname`, `date`, `id`, `who`, `last`; `jambar` elevation; `users` and RBAC `roles` management |
| **Processes, Kernel & Hardware** | `ps [aux\|-ef]`, `top`, `kill`, `killall`, `pkill`, `jobs`, `fg`, `bg`, `free [-b\|-k\|-m\|-h\|-t]`, `dmesg [-T\|-l\|-c]`, `lscpu`, `lspci [-v\|-n]`, `lsblk [-f]`, `sysctl [-a\|-w]` | `tasks`, `task [spawn\|burn\|quantum]`, `smp`, `cpu`, `memory [selftest\|fragtest]`, `paging [selftest]`, `faults [selftest]`, `diagnose`, `health`, `status`, `sysfuzz` |
| **Files & Storage** | `ls [-laShFtr]`, `cat [-n\|-b\|-E]`, `mkdir [-p]`, `touch`, `cp`, `mv`, `rm [-rf]`, `rmdir`, `ln [-s]`, `stat`, `file`, `tree`, `find [-name\|-type\|-maxdepth\|-size]`, `df [-h\|-i]`, `du [-sh]`, `mount`, `umount`, `chmod`, `chown`, `umask`, `truncate`, `fsck`, `fdisk`, `quota`, `setquota`, `repquota` | `wai` (visual tree up to `cwd`), `write`, `append`, `cryptfs` (ChaCha20-Poly1305), `ext2`, `vfat`, `nvme`, `ahci`, `overlayfs` |
| **Text, Search & Crypto** | `grep [-invcr]`, `sort [-r\|-n\|-u]`, `uniq [-c\|-d\|-u]`, `cut -d -f`, `diff [-u\|-q]`, `wc [-l\|-w\|-c]`, `head`, `tail`, `sha256sum`, `sha512sum`, `crc32`, `base64 [-d]`, `hexdump`, `xxd` | Run directly in Ring 0/Ring 3 with zero external dependencies, compatible with `\|` pipes and `>` / `>>` redirections |
| **Networking & Services** | `ip [addr\|link\|route\|neigh]`, `ifconfig`, `ss [-tulnp]`, `netstat`, `route`, `arp`, `ping`, `arping`, `dig`, `host`, `nslookup`, `dhcp`, `wifi`, `tcpdump`, `iptables` | `config` (`/etc/services.conf`), `peers` (Zero-Trust LAN), `share`, `httpd`, `web`, `sshd`, `named`, `dhcpd`, `ntpd`, `nfsd` |
| **Help, Shell & Toolchain** | `man [-f\|-e]`, `which`, `type`, `history`, `export`, `env`, `unset`, `source`, `watch`, `clear`, `echo`, `ldd`, `cc` | `help [all\|shell\|system\|vs] [-f\|-e]`, `explain <cmd> [--json]`, `as64`, `wasm`, `pkg`, `gui`, `wm`, `container` |

---

> [!TIP]
> **Try the comparison directly in the OrbitOne shell:**  
> Type `help vs -f` (or `help vs` in English) at any time in the OrbitOne console to display the interactive comparative summary directly in your terminal.
