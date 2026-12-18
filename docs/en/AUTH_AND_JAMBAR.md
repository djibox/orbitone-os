> **Language:** [Français](../AUTH_AND_JAMBAR.md) | **English**

# OrbitOne — Mandatory Authentication, Password Policy & `jambar` Command

## Keyboards and Multilingual Input

Native PS/2 and USB HID (xHCI) keyboards support **36 layouts**. Without configuration,
the system prompts for public characters (first `1`), compares their positions
and modifiers, and selects a layout if the match is unique. These samples are
not passed to login. An ambiguous match requires an explicit choice via F9. A
typo can skew the result; use F10 to restart.

- **F6**: cycle through IME modes: disabled, hiragana, katakana, hangul.
- **F8**: temporarily toggle between the chosen layout and US QWERTY,
  preserving already-typed text. Useful for typing `root` on a Russian keyboard,
  mixing Latin commands with non-Latin arguments, or composing a password using
  multiple scripts. The stored choice remains unchanged. Toggling temporarily
  disables the IME and restores it when returning to the primary group.
- **F9**: display the 36-layout menu and enter its number, then press Enter.
  Number-row positions and the numeric keypad are recognized regardless of the
  layout (Shift optional).
- **F10**: restart guided identification.
- **F12**: switch to the next layout.
- **Esc during identification or menu**: cancel without saving.

F9, F10, and F12 clear partial inputs and secrets. An already-validated account
name is kept if the system is waiting for its password; confirming a new password
restarts from the first entry. F8 is an explicit group toggle that preserves
input. A pending dead key is canceled on a layout change, Ctrl+C, or submission.
Shortcuts retain their existing actions in OrbitGUI.

| Numbers | Layouts |
| --- | --- |
| 01–06 | US, French, Belgian, Swiss French, German, UK |
| 07–12 | French Mac, Dvorak, Colemak, Spanish, Italian, Portuguese |
| 13–18 | US International, US Mac, Canadian Multilingual, Swiss German, BÉPO, Brazilian ABNT2 |
| 19–24 | Dutch, Swedish, Norwegian, Danish, Finnish, Polish |
| 25–30 | Czech, Slovak, Hungarian, Romanian, Turkish, Russian |
| 31–36 | Ukrainian, Greek, Arabic, Hebrew, Japanese JIS, Korean |

### Unicode, Accents, and Editing

Tables are generated with libxkbcommon and xkeyboard-config: base, Shift,
AltGr/Option, and Shift+AltGr/Option, with a separate table for Caps Lock.
Accent and Caps Lock behavior thus follows XKB data.
PS/2 Caps Lock and Num Lock LEDs are synchronized with a non-blocking command;
an unresponsive keyboard disables this update without blocking input. Left/right
Ctrl keys remain independent, and the Pause sequence does not alter Num Lock.
Option is recognized on Mac layouts; Ctrl+Alt can serve as AltGr.
Dead keys are preserved and 730 two-key compositions are embedded (for example,
`^` then `a` produces `â`, `^` then Space produces `^`).
Backspace first cancels the pending accent. An unknown combination emits the
spaced accent and the following character without losing text.

UTF-8 input works on both the keyboard and the serial console. Insertion, arrow
keys, Delete, Backspace, and history preserve UTF-8 boundaries.
Secret fields append a full character or reject it if capacity is insufficient;
Backspace deletes the entire character and its bytes.
Secrets are masked with one asterisk per character. Ctrl+U clears the input and
Ctrl+W clears the previous word, erasing the removed bytes; Ctrl+L redraws the
field without revealing the secret. Minimum password length is counted in
characters, not bytes; complexity rules remain enforced and recognize Unicode
uppercase/lowercase letters. No password normalization is applied: different
Unicode sequences remain different passwords.

The framebuffer display has a Unicode font covering Latin accents, the euro sign,
Greek, and Cyrillic, among others. VGA text mode keeps its CP437 glyphs and
uses `?` for missing glyphs. Serial output preserves UTF-8, with rendering
provided by the host terminal. Column widths are computed from the Unicode
database, with zero-width combining characters and two-column wide characters.

#### Host Console Configuration & Encoding Troubleshooting (Windows Mojibake)

The OrbitOne kernel sends all its serial streams (banners, box borders, bullets, and prompts) directly as a UTF-8 byte stream. If the host terminal decodes these bytes with an OEM DOS code page (CP437 or CP850 by default on Windows), *mojibake* appears:

| Character emitted by OrbitOne | UTF-8 Bytes | Corrupted Rendering (CP437) |
| :--- | :--- | :--- |
| `é` (e.g. *Sécurisé*, *opérationnel*) | `0xC3 0xA9` | `├` |
| `è` (e.g. *Système*, *accès*) | `0xC3 0xA8` | `├¿` |
| `à` (e.g. *mis à jour*) | `0xC3 0xA0` | `├á` |
| `─` (horizontal border) | `0xE2 0x94 0x80` | `ΓöÇ` |
| `│` (vertical border) | `0xE2 0x94 0x82` | `Γöé` |
| `╭` / `╰` (rounded corners) | `0xE2 0x95 0xAD` / `0xAF` | `Γò¡` / `Γò░` |
| `█` (logo block) | `0xE2 0x96 0x88` | `Γûê` |
| `·` (middle dot separator) | `0xC2 0xB7` | `┬╖` |
| `` / `Oui` / `` (symbols) | 3 or 4 UTF-8 bytes | `Γ£ª` / `Γ£ö` / `Γî¿` |

**Fix on Windows (PowerShell 5.1 / 7+):**

1. **One-off session:** Before starting QEMU or `cargo run`, switch the console to UTF-8:
   ```powershell
   chcp 65001
   [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
   $OutputEncoding           = [System.Text.Encoding]::UTF8
   ```

2. **Permanent automation in the PowerShell profile:**
   Open or create your user profile (`notepad $PROFILE`) and add:
   ```powershell
   $OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
   [Console]::InputEncoding  = [System.Text.Encoding]::UTF8
   chcp 65001 > $null
   ```

3. **Recommended terminal environment:** Use **Windows Terminal** (standard on Windows 11) with a font that supports full Unicode box-drawing characters and symbols (*Cascadia Code*, *JetBrains Mono*, *Consolas*, or a *Nerd Font*). Avoid the legacy `conhost.exe` console host with a raster bitmap font.

### Persistence

The primary layout is saved in `/home/root/.keyboard_layout`
(root, 0600), then a snapshot is flushed to the data disk. Without a disk,
the selection stays in the VFS for that boot, with an explicit diagnostic.
A missing or invalid configuration restarts identification. After changing
keyboards, use F10: PS/2 events do not identify the model.

### Known Limitations

Universal zero-interaction detection is not possible: PS/2 transmits physical
positions and USB HID `bCountryCode` may be absent or fail to distinguish
variants. See the [USB HID specification, section 6.2.1](https://www.usb.org/sites/default/files/hid1_11.pdf).
Identification only uses ASCII samples directly available across all still-candidate
layouts; some variants require F9.

### Native USB and NKRO

The xHCI transport initializes DMA rings and device contexts, enumerates keyboards
connected to root ports, and reads their interrupt IN endpoints.
The driver runs in the main loop; PS/2 keyboard interrupts are not used for the
USB path. It handles key hold, key repeat, per-device modifiers, LEDs via HID
output reports, unplugging, and replugging. A keyboard's DMA pages are freed after
Disable Slot confirmation; an unconfirmed stop retains the pages, within a bounded
limit, to prevent any DMA access to freed memory.
Legacy bootloader huge pages are split while preserving their mappings and PAT
attribute so MMIO registers can be mapped uncached.

The report format is derived from the HID descriptor rather than assumed to be
eight bytes: Boot reports, key arrays, NKRO bitmaps, report IDs, modifiers on a
separate report ID, and constant padding are all handled.
An error/rollover report or a non-keyboard report does not release all keys.
Descriptor sizes and traversals are bounded. A Boot keyboard whose report format
is unsupported uses the explicit Boot protocol.

If `bCountryCode` provides a recognized locale and no preference is saved, a
conventional profile for that country may be selected. This metadata does not
distinguish all variants (Mac, Dvorak, etc.): F9 remains authoritative to correct
the choice. No deduction is made from a password and no automatic trial of
multiple translations is performed.

Current validation covers QEMU xHCI with PS/2 disabled and NKRO fixtures.
External hubs, EHCI/OHCI/UHCI controllers, resume from sleep, and all physical
models are not covered. This keyboard driver does not add a USB storage or mouse
driver.

### Kana and Hangul IME

The prompt displays the active IME mode. F6 enables dictionary-free input methods:
romaji to hiragana or katakana, and Korean two-set keyboard (2-beolsik) to hangul
syllables.
The visible preedit is replaced on each keystroke; Backspace returns to the
previous step. Submission or cursor movement ends composition. Replacements are
checked before modifying buffers: insufficient capacity rejects the entire
keystroke. Pending raw keystrokes are cleared on submission or cancellation,
including in a secret field.
USB LANG1/Hangul and hiragana/katakana keys are recognized.

Examples: `konnichiha` → `こんにちは`, `gakkou` → `ガッコウ` in katakana,
`dkssudgktpdy` → `안녕하세요` in hangul. The serial console receives Unicode
characters directly from the host terminal without applying a second
transliteration.
Kanji/hanja conversion, pinyin, and candidate dictionaries are not implemented.
Output text remains UTF-8; CJK glyphs missing from VGA/framebuffer require a
serial terminal with a matching font.
Arabic/Hebrew shaping, bidirectional rendering, complex grapheme clusters, and
emoji sequences are not fully supported. The editor deletes Unicode scalar values,
not full grapheme clusters.

### Bluetooth: Not Implemented

The repository does not yet include a Bluetooth HCI, L2CAP, SDP/GATT stack, or
HID/HOGP pairing and encryption mechanism. The USB HID transport does not replace
that radio stack. Because no Bluetooth adapter/keyboard was available for this
effort, no radio connection has been validated. Bluetooth must therefore not be
presented as operational. A receiver that already exposes a USB HID keyboard
uses the USB path; that does not constitute native Bluetooth support.

### Validation and Maintenance

`bash scripts/test_lib_unit.sh` covers layout tables, identification without
arbitrary choice, invalid UTF-8, Unicode editing, bounded secrets, font,
composition, IMEs, HID/NKRO reports, separate report IDs, LED reports, and
mapping preservation during huge-page splitting.

After `cargo bootimage`:

```sh
python3 scripts/test_keyboard_qmp.py --layout 1 --usb --unicode --ime --hotplug --hotplug-cycles 20
python3 scripts/test_keyboard_qmp.py --layout 1 --unicode
python3 scripts/test_keyboard_qmp.py --layout 29 --unicode
python3 scripts/test_unicode_serial.py
```

These QEMU tests use temporary copies of the kernel and a disposable disk.
They verify PS/2 IRQs, identification/menu, login, accented passwords,
multilingual commands, and restoration after a cold boot.
Indices 0 to 35 follow the menu order minus one.

Regenerating data (development tools only):

```sh
python3 tools/generate_keyboard_tables.py
python3 tools/generate_unicode_widths.py
python3 tools/generate_console_font.py
```

The generators use development system data. The embedded tables are versioned
and add no runtime dependencies.
Related notices are in `keyboard-tables-LICENSE`, `compose-tables-LICENSE`,
`unicode-data-LICENSE`, and `console-font-LICENSE`.

## 1. Mandatory Authentication at Boot

Starting with this release, **every interactive session on OrbitOne starts locked** (`[LOCKED: login required]`). No administrative or data-access command can be executed before authenticating with `login <user> <password>`.

- Only minimal login/diagnostic commands (`login`, `help`, `clear`, `status`, `shutdown`, `reboot`) are accessible before opening a session.
- To close and re-lock a session: `logout`.

---

## 2. Administrator Account Provisioned at Installation

During bare-metal installation (`install target`) or system initialization, the administrator account (`UID 0`) is provisioned with:

- **User**: `root`
- **Initial password**: no default secret is baked into the image.
- **First-boot setup**: enter `root`, submit the empty password field, then choose and confirm a password compliant with the policy below. The account remains locked until this step is completed.
- **Automatic persistence on installed Ext2**: after `install target 0 --confirm --force`, any password change (`passwd` or first-boot setup) is immediately written through to the installed GPT Root Ext2 partition (`/home/root/.auth_state`, `/etc/shadow`, `/etc/passwd`) and automatically restored at every boot. Subsequent reboots show the known-user login screen directly without replaying first-boot setup.

---

## 3. Password Policy (Complexity, Length & Expiration)

Every new password (`useradd`, `passwd`) must satisfy the following rules ([auth.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/auth.rs)):

| Criterion | Value / Rule |
| :--- | :--- |
| **Minimum length** | **12 characters** (`PASSWORD_MIN_LENGTH = 12`) |
| **Complexity** | At least **1 uppercase**, **1 lowercase**, **1 digit**, and **1 special character** |
| **Triviality ban** | Must not contain the username |
| **Expiration** | **90 days** by default (`DEFAULT_PASSWORD_MAX_AGE_DAYS = 90`), forced renewal upon expiration |
| **Anti-bruteforce** | Automatic lockout (`faillock`) after **5 failures** (`MAX_FAILED_ATTEMPTS = 5`) |

---

## 4. Privilege Elevation with `jambar` (`sudo` Equivalent)

On OrbitOne, commands requiring `root` (`UID 0`) privileges — such as `install`, `useradd`, `userdel`, `usermod`, `groupadd`, `fdisk`, `fsck`, `mount`, `umount`, `firewall`, `route`, or `share peer ...` — must be prefixed with **`jambar`** when using a standard account ([su.rs](file:///Users/macbookpro/Sources/repos/rustos-kernel/src/commands/su.rs)):

```sh
# Run a command with administrator privileges
jambar share peer allow 10.0.2.2 rw

# List active jambar rights and token status
jambar -l

# Revoke the temporary elevation token
jambar -k
```

- When a rule authorizes the command with authentication, OrbitOne displays a `[sudo]` prompt and asks for the `root` password after pressing Enter. Input is masked, limited to three attempts, and is not added to the command line.
- A valid password opens a temporary token; `jambar -k` revokes it immediately.
- The authorization policy is stored in `/etc/jambarers` (and `/etc/sudoers` for compatibility).
- A temporary token avoids re-entering the password during the `SUDO_TICKET_TTL_TICKS` window.
- All `jambar` executions are logged in the audit log (`/var/log/auth.log`).
