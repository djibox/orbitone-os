> [Manuals](_index.md) · Protect · **Public alpha** · [Français](../AUTH_AND_JAMBAR.md)

# OrbitOne — Mandatory Authentication, Password Policy & `jambar` Command

In OrbitOne OS 1.3.0-alpha.1, check the keyboard layout before typing a secret. Enter passwords only at masked prompts.

[Evaluation scope and release criteria](QUALIFICATION_ORBITONE.md)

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

#### Windows serial console

If accents or borders appear corrupted, select UTF-8 in the host terminal before launching the virtual machine. Test with public text and choose a font covering the required characters. VGA text mode retains its own limits.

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

### Bluetooth

For first sign-in, use a working built-in or wired USB keyboard. Even the [BLE discovery preview](GLASS_B1_B2_P3.md) lacks pairing support.

Native Bluetooth pairing is unavailable. Receivers exposing a USB HID keyboard use the USB driver.

## First sign-in

1. Use test media and review the license displayed at startup. After acceptance, Glass may offer a graphical sign-in. Server uses the console.
2. On a fresh system, enter `root` in the username field. Submit the first password prompt empty to start initial setup. No default password is provided.
3. Choose a unique password and confirm it. For an existing account, enter its current password at the masked prompt. Use `passwd` to change your password and `logout` to end the session.
4. Check [persistence](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) before powering off. Without persistent storage, setup may be lost. If a known disk reports `persistence locked`, preserve the medium before attempting recovery.

## Password policy

Use at least **12 characters**, including an uppercase letter, a lowercase letter, an ASCII digit and an ASCII punctuation mark. The password must exclude the account name. Passwords expire after 90 days by default. Five failed attempts trigger a lockout. Check your keyboard layout before retrying.

## Elevation with `jambar`

- Review the rules and ticket status with `jambar -l`. Commands without a matching rule are denied.
- Prefix an authorized command with `jambar`. If authentication is required, the masked prompt asks for the root password. Never share that secret or put passwords on the command line.
- Revoke the temporary ticket with `jambar -k` and check the result with `jambar -l`.
- Administrators can review authorization and denial events in `/var/log/auth.log`. Logged commands may include their arguments.
