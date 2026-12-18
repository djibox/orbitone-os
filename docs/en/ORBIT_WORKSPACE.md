> **Language:** [Français](../ORBIT_WORKSPACE.md) | **English**

# Orbit Workspace 3.0

The native desktop features rounded windows, anti-aliased typography, an application dock, light/dark themes, and a compact layout. Its applications use real kernel files, permissions, and statistics.

QEMU screenshots: [light desktop](../screenshots/orbit-workspace-light.png), [dark desktop](../screenshots/orbit-workspace-dark.png), [editor](../screenshots/orbit-workspace-editor.png), [preferences](../screenshots/orbit-workspace-preferences.png).

## Startup and Navigation

```text
gui start 1280x720
```

Graphics mode requires a compatible BGA framebuffer. The fallback TUI mode remains simplified.

In QEMU, the desktop is displayed in the VGA window. The `-display none` and `-nographic` options hide this window. To view the desktop with QEMU while keeping the serial terminal, launch the VM from a graphical session with `-vga std -display gtk -serial stdio`.

Press **Esc** in the VGA window or **Ctrl+G** in the serial terminal to return to the shell. If a document has been modified, the desktop prompts for confirmation in the VGA window.

| Action | Shortcut / Control |
| --- | --- |
| Console, Monitor, Files | F1, F2, F3, or dock |
| Next application | Ctrl+Tab or F6 |
| Maximize / restore | F4 or F11, window button |
| Minimize | F9, window button |
| Close a window | Ctrl+W, close button |
| Rearrange | F5 |
| Launcher | F7, OrbitOne logo |
| Preferences | F8, Ctrl+comma, or "Settings" |
| Light / dark theme | Sun icon or preferences |
| Larger / normal text | Ctrl+plus / Ctrl+minus or preferences |
| Return to shell | Esc; confirmation if documents are modified |

Letters and digits are sent to the active application. Windows are dragged by their title bar and resized from their bottom-right corner. The dock restores minimized applications and reopens closed primary applications.

## Built-in Console

The window runs real finite shell commands: `echo`, `ls`, `cat`, `stat`, `date`, `uptime`, `whoami`, `id`, `hostname`, `uname`, `free`. It also provides `cd`, `pwd`, `clear`, and `help`, with a per-terminal working directory.

Enter executes the line. Up/Down arrows recall command history; Left/Right, Home/End, and Backspace edit input. Ctrl+L clears the display, Ctrl+C cancels a line without selection. PgUp/PgDn and the mouse wheel scroll the output, capped at 64 KiB, with automatic line wrapping.

This initial built-in console is not a general-purpose process terminal: interactive commands, full-screen programs, pipelines, redirections, and background jobs remain accessible in the text shell. Supported commands are listed by `help`; others are explicitly rejected.

## Files

Click to select, then click a second time on the selection or press Enter to open. Folders are listed before files. The toolbar and context menu provide access to file operations.

| Action | Shortcut / Control |
| --- | --- |
| New file / folder | Ctrl+N / Ctrl+Shift+N |
| Rename | Ctrl+F2 or menu |
| Copy / cut / paste | Ctrl+C / Ctrl+X / Ctrl+V |
| Delete | Delete, then confirmation |
| Go to folder | Ctrl+L or path bar |
| Parent folder | Backspace or `<` button |
| Select an item | Up/Down arrows, Home/End |
| Context menu | Right-click or Shift+F10; arrows and Enter |
| Scroll | Mouse wheel, PgUp/PgDn, or `<` / `>` buttons to the right of the path |

Copies preserve binary bytes and include folders. They refuse to overwrite an existing destination or copy a folder into itself. Limits: 256 items, 16 levels, 1 MiB per file, 4 MiB per operation. Writes already performed are rolled back if a copy fails. Moving depends on filesystem capabilities. Deletion is permanent, confirmed, and limited to files and empty folders.

## UTF-8 Editor

Opening a text file creates an editable window. Unicode input, line breaks, and navigation respect UTF-8 boundaries.

- Ctrl+S saves; Ctrl+Shift+S opens "Save As".
- Shift+arrows or mouse drag selects text.
- Ctrl+A/C/X/V select all, copy, cut, and paste via the desktop clipboard.
- Ctrl+Z/Y undo/redo; Home/End, arrows, PgUp/PgDn, and mouse wheel navigate.
- Closing a window or exiting the desktop prompts to save, discard, or cancel. Enter saves, Ctrl+D discards, Esc cancels the dialog.

A file modified or deleted externally is not silently overwritten: use "Save As". Binary files and files larger than 128 KiB are not opened in the editor from the file explorer. The undo history holds 32 states; open documents are not automatically restored after a reboot.

## Preferences and Persistence

Preferences offer the dark theme, enlarged text, and high contrast. Keys 1/2/3 toggle these options, Enter saves them, and Esc closes the panel. The layout of the three main windows is also saved when closing the desktop and adjusted to the resolution on load.

The user configuration file is `$HOME/.orbit-workspace`. When a data disk is configured, saving documents and preferences triggers a persistent VFS snapshot. Without a data disk, the desktop explicitly indicates that saves remain in memory. No automatic formatting is performed. Standard VFS permissions remain enforced.

## Mouse and Verification

Standard PS/2 and IntelliMouse mice are supported; IntelliMouse negotiation enables the scroll wheel. USB HID mice compatible with **boot protocol** are connected to the native xHCI driver for movement and three buttons. USB boot mode does not transmit scroll wheel events. Bluetooth, touchpads, gestures, and all proprietary HID formats are not covered by this implementation. Validation on physical hardware remains necessary.

```sh
bash scripts/test_lib_unit.sh
cargo bootimage
python3 scripts/test_gui_qmp.py
python3 scripts/test_gui_qmp.py --usb-mouse
bash scripts/render_gui_preview.sh
```

The QEMU test uses a disposable copy of the kernel and a disposable data disk. It exercises the terminal, creating/editing/saving a file, the unsaved changes dialog, preferences, the launcher, returning to the shell, and reloading after a hardware reset. Screenshots and logs are placed in `/tmp/orbit-gui-qemu` or `/tmp/orbit-gui-qemu-usb`.

Rendering and mouse events run in the main loop, outside hardware interrupts. Terminal commands are executed without holding the desktop lock.

## Fonts

DejaVu Sans masks are embedded: no font library is needed at runtime. `python3 tools/generate_gui_fonts.py` regenerates them with Pillow and DejaVu installed. See [the license](../gui-font-LICENSE). Characters outside Latin-1 use the existing bitmap Unicode renderer; typographic coverage remains that of those fonts.
