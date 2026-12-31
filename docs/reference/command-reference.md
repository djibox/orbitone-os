> [Manuals](../en/_index.md) · Explore further · **Public alpha** · [Français](../fr/reference/command-reference.md)

# Shell command reference

The `commands` catalog has 209 entries including aliases. Use `explain config -e` for English help and `explain config -f` for French. Press Space for the next page, Enter for a line or `q` to exit. The example syntax below identifies a command. Review the full help before running operations that write data or change access.

This list covers the public alpha. The `bluetooth` command and `hardware touchpad` diagnostic in the [development guide](../en/GLASS_B1_B2_P3.md) are outside this edition.

Version `1.3.0-alpha.1` · [Network services and diagnostics](../en/ADMIN_MASTERBOOK_NETWORK_SERVICES.md)

## Operational checks

- Inspect `profile status` and `hardware qa` before testing drivers. Glass and Server have different graphics behavior.
- Start with `install list --json` and `install preflight <idx> --ab --json`. See the [installation guide](../en/OrbitOne-Procedure-Installation-BareMetal.md). `install verify <idx>` inspects a target as root. `install sync <idx>` writes to it. `--encrypt` is refused.
- Use `service status --json` for process state. A network test must also verify a response from a separate client. `httpd test` and `web test` only exercise local requests.
- `sudo -l` displays policy. `sudo -k` revokes the current ticket. A role alone does not establish an authenticated session.
- For pipelines try `ps | head`. Review the [French catalog](../fr/reference/command-reference.md) for command syntax.

## Alphabetical catalog

| Name | Syntax | Purpose |
| --- | --- | --- |
| `about` | `about` | Print project overview and runtime context. |
| `ahci` | `ahci [status\|ports\|selftest]` | Inspect SATA/AHCI controller and attached ports. |
| `aliases` | `aliases` | Display alias-to-command mappings. |
| `append` | `append <path> <content>` | Append text content to the end of an existing file. |
| `arp` | `arp` | Inspect and manage the ARP (Address Resolution Protocol) cache. |
| `arping` | `arping <ipv4\|gateway\|gw\|self>` | Probe a host at layer 2 via ARP request and measure response time. |
| `as64` | `as64 [status \| build <src.s> <out.elf> \| assemble <instruction> \| demo \| test] [--json]` | Native x86-64 micro-assembler and ELF64 executable generator. |
| `audit` | `audit [status\|run\|--json]` | Run security and kernel integrity audit checks. |
| `banner` | `banner` | Reprint startup banner. |
| `base64` | `base64 [-d\|--decode] <path \| --text <str>>` | Base64 encode or decode file contents or inline text to standard output. |
| `bg` | `bg [%<job_id>\|<job_id>]` | Resume a suspended job in the background. |
| `bootlog` | `bootlog` | Display recorded boot stages and status. |
| `browse` | `browse help` | Browse web content |
| `calc` | `calc [<n1> <op> <n2> \| fib <n> \| sqrt <n> \| fact <n> \| help]` | Scientific arithmetic and expressions calculator CLI. |
| `cat` | `cat <path>` | Display file content. |
| `cc` | `cc [status \| build <src.c> <out.elf> \| emit-asm <src.c> \| eval <expr> \| demo \| test] [--json]` | Native self-hosted C compiler generating x86-64 assembly and standalone ELF64 binaries. |
| `cd` | `cd [path\|-]` | Change current working directory. |
| `cgroup` | `cgroup [list\|stats\|selftest]` | Inspect or manage control groups and resource quotas. |
| `chmod` | `chmod <octal_mode> <path>` | Change file mode and permissions. |
| `chostname` | `chostname` | Show or change the computer name. |
| `chown` | `chown <uid[:gid]> <path>` | Change file owner and group UID/GID. |
| `clear` | `clear` | Clear the terminal screen and reset cursor position. |
| `cn` | `cn <name>` | Host name, alias for chostname |
| `commands` | `commands` | List all available commands recognized by the shell. |
| `config` | `config status --json`, `config check [file]`, `config apply [file]` | Validate before applying as root. |
| `container` | `container [list \| create \| start \| stop \| rm \| inspect \| test] [--json]` | Manage lightweight containers isolated by kernel namespaces (PID, Mount, Net). |
| `cp` | `cp [-r] <source> <destination>` | Copy files or directories. |
| `cpu` | `cpu` | Inspect CPU identification and capabilities. |
| `crc32` | `crc32 <path...>` | Compute 32-bit CRC checksums for one or more files. |
| `crontab` | `crontab status [--json]`, `list`, `add "m h dom mon dow" "action"`, `rm <id>`, `save`, `saved`, `load` | Up to 32 UTC jobs. Listing and changes require root. Manual loading. |
| `cryptfs` | `cryptfs status --json` | Local diagnostics, Data remains unencrypted |
| `cut` | `cut -d <delim> -f <fields> <path>` | Remove sections from each line of files by delimiter and field list. |
| `date` | `date [-u] [-I\|--iso-8601] [-R\|--rfc-email] [+FORMAT] [--json]` | Print the system date and time from the CMOS Real-Time Clock (RTC). |
| `devices` | `devices [list]` | Manage OrbitGuard Zero-Trust Hardware authorization for external devices (USB, CD/DVD, external disks, HID). |
| `df` | `df [-h] [--json]` | Report filesystem disk space and inode usage. |
| `dhcp` | `dhcp status`, `discover`, `renew`, `release` | Client on eth0. Release clears the local lease. |
| `dhcpd` | `dhcpd status [--json]`, `start eth0`, `leases`, `stop`, `test` | Experimental server on an isolated segment without another DHCP server. |
| `diagnose` | `diagnose` | Run aggregated diagnostics across subsystems. |
| `diff` | `diff [-u] [-q] <path1> <path2>` | Compare files line by line in unified format. |
| `dig` | `dig <domain> [A\|AAAA\|PTR\|TXT] [--json]` | DNS lookup utility for querying DNS name servers. |
| `disk` | `disk` | Inspect and drive the persistent snapshot on the data disk. |
| `dmesg` | `dmesg [-T] [-l <level>] [-c] [--tail <N>] [--json]` | Root only. Clearing retains the formatted archive. |
| `dns` | `dns [status \| resolve <domain> [A\|AAAA] \| set <ip> \| cache [--clear] \| flush \| test] [--json]` | RFC 1035/3596 Domain Name System resolver, nameserver manager, and in-memory cache. |
| `drives` | `drives [--json]` | List detected physical and virtual storage drives. |
| `du` | `du [-s] [-h] [--json] [path]` | Estimate file and directory space usage. |
| `echo` | `echo <text>` | Print raw text to console output. |
| `edit` | `edit <path> [--set <content>\|--append <text>\|--lines]` | Interactive text file editor and inspector. |
| `env` | `env [--json]` | Display the current environment variables. |
| `epoll` | `epoll [selftest]` | Inspect or test event-driven I/O multiplexing (epoll). |
| `eth` | `eth` | Ethernet hardware diagnostics, DMA rings, link state, and selftest. |
| `ethernet` | `ethernet` | Alias for `eth` (Ethernet hardware controller diagnostics). |
| `explain` | `explain <command>` | Show complete documentation for one command. |
| `export` | `export [NAME=VALUE \| NAME]` | Set or export environment variables for the shell and sub-processes. |
| `ext2` | `ext2 [status\|ls <path>\|cat <file>]` | Inspect and manage ext2 filesystems. |
| `faults` | `faults` | Display page-fault and fault-handler counters. |
| `fdisk` | `fdisk [status\|--json\|format-mbr <start_lba> <sectors>]` | Inspect and manage disk partition tables (MBR/GPT). |
| `fg` | `fg [%<job_id>\|<job_id>]` | Bring a background job into the foreground. |
| `file` | `file <path>` | Determine file type and format by inspecting contents. |
| `find` | `find [path] [-name <pattern>] [-type <f\|d>]` | Search for files in a directory hierarchy. |
| `font` | `font` | Adjust console zoom |
| `free` | `free` | Report memory usage |
| `fsck` | `fsck [-y] [-v] [--json] [device]` | Ext2 filesystem consistency checker and repair engine. |
| `fsdisk` | `fsdisk format` | Format and measure the persistent filesystem mounted on /disk. |
| `futex` | `futex [status\|selftest]` | Inspect or self-test fast userspace mutexes. |
| `gpu` | `gpu [status \| scan \| res <WxH> \| test] [--json]` | Manage VirtIO-GPU 2D hardware accelerator and display resolutions. |
| `grep` | `grep [-i] [-n] <pattern> <path>` | Search for pattern matches in file content. |
| `groups` | `groups [user]` | Print primary group and RBAC roles for a user. |
| `gui` | `gui [status \| start [640x480\|800x600\|1024x768\|1280x720\|1366x768\|1440x900\|1600x900\|1920x1080\|2560x1440\|3840x2160] \| mode <WxH> \| stop \| draw \| benchmark [frames] \| demo \| --json \| --help]` | Launch and control the 32-bpp Obsidian Glass graphical desktop environment. |
| `head` | `head [-n <lines>] <path>` | Display first lines of a file. |
| `health` | `health` | Run health checks and print system health level. |
| `help` | `help` | Show integrated help pages by topic. |
| `hexdump` | `hexdump [-n <len>] [-C] <file>` | Display file content in hexadecimal and ASCII format. |
| `history` | `history` | Display recent commands kept in shell history. |
| `host` | `host <domain> [A\|AAAA\|PTR\|TXT] [--json]` | DNS lookup utility for resolving domain names to IPv4/IPv6 addresses. |
| `hostname` | `hostname` | Show or set the system hostname. |
| `httpd` | `httpd status [--json]`, `httpd test` | Embedded server and local checks. |
| `hwclock` | `hwclock --json`, `hwclock --set "YYYY-MM-DD HH:MM:SS"` | Public reading. Setting the RTC and syncing NTP require root. |
| `id` | `id [-u\|-g\|-G\|-n] [--json] [user]` | Print real and effective user and group IDs and RBAC roles. |
| `ifconfig` | `ifconfig` | Configure or display network interface parameters (UNIX standard). |
| `info` | `info` | Show consolidated kernel info and counters. |
| `install` | `install list --json` | Inspect a target before installation |
| `installer` | `installer list` | Alias for install |
| `ip` | `ip addr [show]` | Linux-style network configuration tool for addresses, links, routes, and neighbors. |
| `iptables` | `iptables -L [chain] [-v] [--json]`, `iptables -D <chain> <num>` | Inspect rules before deleting one by number. |
| `jambar` | `jambar <command> [args...]` | Execute an administrative command with root (UID 0) privileges. |
| `jobs` | `jobs [-l\|--json]` | List active and background shell jobs. |
| `keyboard` | `keyboard` | Inspect keyboard interrupt and decode statistics. |
| `kill` | `kill <pid>` | Send a POSIX signal to terminate or notify a process. |
| `killall` | `killall [-<SIGNAL>] <name>` | Kill processes by exact task name. |
| `last` | `last [--json]` | Display history of user logins, failed attempts, and LAN connection requests. |
| `ldd` | `ldd [--json] <binary_or_library_path>` | Inspect ELF dynamic shared libraries and relocation dependencies. |
| `leger` | `leger` | Text editor |
| `less` | `less <file>` | Inspect a text file with interactive paging. |
| `license` | `license` | Read the license |
| `ln` | `ln [-s] <target> <link_name>` | Create hard or symbolic links between files. |
| `logger` | `logger [-p facility.severity] [-t tag] <message>` | Non-root messages use the user facility and UID prefix. |
| `login` | `login [username]` | Authenticate and start a new user session. |
| `logout` | `logout` | Close the active session and lock the shell until next login. |
| `logs` | `logs` | Control background heartbeat logs on serial output. |
| `ls` | `ls [options] [path]` | List directory entries or detailed file information with POSIX metadata. |
| `lsblk` | `lsblk` | List block devices |
| `lscpu` | `lscpu [--json]` | Display information about the CPU architecture and SMP topology. |
| `lspci` | `lspci [-v] [-n] [-k] [--json]` | List all PCI buses, devices, vendor/device IDs, and bound kernel drivers. |
| `man` | `man <command> [-f\|-e] [--json]` | Format and display the on-line manual page for a command. |
| `memory` | `memory` | Inspect and test heap allocator. |
| `mixer` | `mixer [status \| set <master> <pcm> \| mute] [--json]` | Audio hardware software mixer and volume controls. |
| `mkdir` | `mkdir <path>` | Create a directory (typically in /tmp workspace). |
| `mkfifo` | `mkfifo <path>` | Create a named FIFO pipe in the VFS. |
| `mmap` | `mmap [status\|selftest]` | Inspect or test virtual memory mappings. |
| `more` | `more <file>` | View a file one screenful at a time. |
| `mount` | `mount` | List mounted filesystems or attach a new filesystem point. |
| `mv` | `mv <source> <destination>` | Move or rename files and directories. |
| `named` | `named [status\|start\|stop\|zones]` | Control and inspect the built-in DNS server. |
| `net` | `net` | Display comprehensive network status, adapter list, traffic metrics, and configuration. |
| `netstat` | `netstat [--json]` | Display active network sockets, TCP streams and UDP endpoints. |
| `nfsd` | `nfsd [status\|start\|stop\|exports]` | Control and inspect the built-in NFS file server. |
| `nslookup` | `nslookup <domain\|hostname>` | Query DNS name servers for domain name resolution. |
| `ntpd` | `ntpd [status\|start\|stop\|sync]` | Control and inspect the NTP time synchronization daemon. |
| `nvme` | `nvme [status\|list\|selftest]` | Inspect PCIe NVMe controllers and namespaces. |
| `outputs` | `outputs` | Manage serial/local output backends. |
| `overlayfs` | `overlayfs [list \| mount \| unmount \| test] [--json]` | Manage UnionFS / OverlayFS layered mounts with Copy-Up and Whiteouts. |
| `oweb` | `oweb help` | Console browser |
| `paging` | `paging` | Inspect and exercise paging / virtual memory manager. |
| `partitions` | `partitions [list\|--json]` | Inspect MBR/GPT partition tables on block devices. |
| `passwd` | `passwd` | Interactively set the current account password or another account password (masked with '*'). |
| `peers` | `peers` | Local network peer relationships |
| `ping` | `ping <ipv4\|domain\|gateway\|gw\|self\|localhost>` | Send ICMP Echo Requests to verify network connectivity and measure RTT. |
| `pkg` | `pkg [status \| list \| info <file.opk> \| verify <file.opk> \| install <file.opk> [--force] \| remove <pkg> \| create <name> <ver> <dest> <src> [desc] \| demo \| test] [--json]` | Manage, verify, install, and create cryptographically authenticated OrbitOne packages (.opk). |
| `pkill` | `pkill [-<SIGNAL>] <pattern>` | Signal processes based on partial name pattern match. |
| `playwav` | `playwav <path.wav> \| --test \| --sine` | Play RIFF/WAVE PCM audio files on Intel HDA / AC97 audio engine. |
| `poll` | `poll [selftest]` | Inspect or test synchronous I/O multiplexing (poll). |
| `power` | `power` | Inspect or set power mode for reboot/shutdown behavior. |
| `prlimit` | `prlimit [status\|selftest]` | Inspect or adjust per-process resource limits. |
| `proc` | `proc` | Show process/task snapshot. |
| `prompt` | `prompt` | Inspect and change shell prompt theme. |
| `ps` | `ps [aux\|-ef\|--json]` | List active kernel tasks and server workers. |
| `pty` | `pty [status\|list\|create\|close\|write\|read\|termios\|winsize\|test] [--json]` | Pseudo-Terminal (PTY) subsystem, termios line discipline, and /dev/ptmx /dev/pts multiplexer. |
| `pwd` | `pwd [-P]` | Print current working directory path. |
| `quota` | `quota` | Inspect and manage disk quota usage. |
| `rawsock` | `rawsock [status\|selftest]` | Inspect or test raw L2/L3 packet sockets. |
| `reboot` | `reboot` | Save runtime state and reboot system. |
| `repquota` | `repquota [-a] [-h] [--json]` | Summarize quotas for a filesystem. |
| `resources` | `resources` | Show CPU/memory/resource usage snapshot. |
| `rm` | `rm <path>` | Remove file or directory tree. |
| `rmdir` | `rmdir <path>` | Remove an empty directory. |
| `roles` | `roles list` | Manage capability-based roles and account assignments. |
| `route` | `route` | Display kernel IPv4 routing table. |
| `selftest` | `selftest` | Execute built-in self-test suite. |
| `service` | `service status --json`, `service start <name>`, `service stop <name>` | Manual x86-64 diagnostics as root with dns (UDP 10053), httpd (TCP 18080) and sshd (TCP 10022). |
| `setquota` | `setquota [-u\|-g] <id> <bsoft> <bhard> <isoft> <ihard>` | Set user or group disk and inode quota limits. |
| `sha256sum` | `sha256sum <file>` | SHA-256 digest |
| `sha512sum` | `sha512sum <file>` | SHA-512 digest |
| `share` | `share list [--json]`, `share add <path> [name] [ro]`, `share rm <name>`, `share peer list` | Check share and peer permissions separately. |
| `shm` | `shm [list\|selftest]` | Inspect or manage POSIX shared memory segments. |
| `shutdown` | `shutdown` | Save runtime state and power off system. |
| `sigmask` | `sigmask [status\|selftest]` | Inspect or test per-task signal masks. |
| `sort` | `sort [-r] [-n] [-u] <path>` | Sort lines of text files alphabetically or numerically. |
| `sound` | `sound [status [--json] \| beep [freq] [ms] \| play <boot\|alert\|success> \| mute \| pci]` | Hardware audio synthesis via PC Speaker and PCI audio probing. |
| `source` | `source <script_path>` | Execute commands from a script file in the current shell context. |
| `ss` | `ss [-t] [-u] [-l] [-a] [-n] [-p] [--json]` | Utility to investigate TCP/UDP sockets and listening network daemons. |
| `sshd` | `sshd status [--json]`, `sessions`, `start`, `stop`, `test` | SSH-2 identification only on TCP 10022. Port 22 closed, remote login disabled. |
| `stat` | `stat <path>` | Show comprehensive metadata about a file or directory. |
| `status` | `status` | Print runtime status summary. |
| `storage` | `storage status [--json]`, `storage watch [--json]`, `storage inventory`, `storage hotplug` | A/B diagnostics with watch. Automount defaults to off. Changes require root. |
| `stress` | `stress [cpu\|mem\|all]` | Run CPU, memory, and scheduler stress benchmarks. |
| `su` | `su [username]` | Switch active user identity in the shell. |
| `swap` | `swap status [--json]`, `swap watch [--json]`, `swap test [--json]`, `swap on ram`, `swap off` | In-memory compression starts disabled. Tests and changes require root. Cannot stop while pages remain compressed. |
| `sysbench` | `sysbench [cpu \| memory \| vfs \| all]` | System synthetic benchmarking suite for CPU, RAM throughput, and VFS I/O. |
| `sysctl` | `sysctl [-a \| <key> \| -w <key>=<value>] [--json]` | Configure and inspect kernel parameters at runtime. |
| `sysfuzz` | `sysfuzz [run]` | Run bounded syscall fuzzing checks. |
| `sysinfo` | `sysinfo` | Show broader system status summary. |
| `syslog` | `syslog status [--json]`, `syslog tail [N] [--rfc5424]` | Public counters. Only root can read events, including through journalctl. |
| `tail` | `tail [-n <lines>] <path>` | Display last lines of a file. |
| `task` | `task` | Inspect and drive the preemptive kernel thread scheduler. |
| `tasks` | `tasks` | Display scheduler task list and counters. |
| `tcpdump` | `tcpdump [count <n>\|status]` | Capture and inspect live network frames. |
| `threads` | `threads [list\|selftest]` | Inspect kernel threads and scheduling statistics. |
| `ticks` | `ticks` | Print scheduler/interrupt tick counter. |
| `top` | `top` | Monitor active tasks |
| `touch` | `touch <path>` | Create an empty file. |
| `tree` | `tree` | Display recursive directory tree. |
| `truncate` | `truncate -s <size> <path>` | Shrink or extend the size of a file to the specified size. |
| `type` | `type <command...>` | Describe how a command name would be interpreted if used as a command. |
| `uefi` | `uefi` | UEFI boot information |
| `umask` | `umask [mode]` | Display or set the file mode creation mask. |
| `umount` | `umount <target>` | Unmount an active dynamic filesystem mount point. |
| `uname` | `uname` | Print compact kernel identity string. |
| `uniq` | `uniq [-c] [-d] [-u] <path>` | Report or omit repeated adjacent lines in a file. |
| `unixsock` | `unixsock [status\|selftest]` | Inspect or test AF_UNIX local stream sockets. |
| `unset` | `unset <NAME>...` | Remove variables from the shell environment. |
| `uptime` | `uptime` | Print elapsed runtime since boot. |
| `usb` | `usb [status \| lsusb \| ports \| test] [--json]` | Manage USB devices, xHCI host controller, root hub ports and HID inputs. |
| `user` | `user` | Run and inspect ring 3 (user mode) tasks. |
| `users` | `users list` | List, create, and remove local accounts. |
| `version` | `version` | Print kernel semantic version. |
| `vfat` | `vfat [status \| test \| format <dev> [label] \| ls [path]] [--json]` | Manage and inspect FAT32 / VFAT filesystems and EFI System Partitions (ESP). |
| `virtnet` | `virtnet [status \| test \| ping6 <ipv6>] [--json]` | Manage VirtIO-Net 1.0 PCI device, virtqueues, and Dual-Stack IPv6 networking. |
| `wai` | `wai` | Show tree path from root to current working directory. |
| `wasm` | `wasm [status \| test \| demo \| info <file.wasm> \| run <file.wasm> [func] [arg]] [--json]` | Execute and manage WebAssembly (WASM MVP 1.0) binaries and sandboxed bytecodes. |
| `watch` | `watch [-n <sec>] [-c <count>] <command>` | Execute a command repeatedly and monitor its output. |
| `wc` | `wc [-l] [-w] [-c] <path>` | Print newline, word, and byte counts for a file. |
| `web` | `web test` | Local route test client |
| `which` | `which free` | Look up a command |
| `who` | `who [--json]` | Display active user sessions and pending LAN connection requests. |
| `wifi` | `wifi status` | Controller and received beacons. Hardware association is unqualified |
| `wlan` | `wlan status [--json]` | Wireless Local Area Network (WLAN) interface and 802.11 station manager. |
| `wm` | `wm status`, `wm probe [--json]`, `wm start [res]`, `wm stop`, `wm list` | Glass window controls. Root can use probe to check tiling with three off-screen windows. |
| `write` | `write <path> <content>` | Write text content to a file path. |
| `xxd` | `xxd <file>` | Display a hexadecimal and ASCII dump of a file. |

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](../en/GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.
