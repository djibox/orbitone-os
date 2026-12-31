> [Manuals](_index.md) · Use · **Public alpha** · [Français](../ORBIT_WORKSPACE.md)

# Orbit Workspace 3.0

**Glass x86-64 · 1.3.0-alpha.1 · Test image guide**

## Try Glass and prepare for installation

1. On the [download page](../../README.en.md), choose **Glass** for the desktop and the four built-in office apps. Server starts in console mode. Compare the full SHA-256 digest with the manifest from the same release. Stop if they differ.
2. Start in an isolated virtual machine with sample documents. Boot the ISO in UEFI mode or attach the IMG as a raw BIOS disk. Follow the first sign-in prompts and read the license. Check the version and profile with `version` and `profile status`.
3. For a physical PC, review the [USB guide](USB_DEPLOYMENT_GUIDE.md) and [installation procedure](OrbitOne-Procedure-Installation-BareMetal.md). **Writing the ISO erases the USB drive. Installation repartitions the entire target disk.** Use a disposable test disk, disconnect drives you want to keep and verify an offline backup. You can explore the desktop from the USB drive before installing.
4. Press **F7**, enter `otext`, type a few words and press **Ctrl+S**. Reopen the document using **F3**. An in-memory save can disappear at shutdown. Verify a sample file survives a restart before relying on persistent storage.

The Data partition remains unencrypted. An optional vault protects selected documents. See [qualification results](QUALIFICATION_ORBITONE.md) and [troubleshooting](BOOT_TROUBLESHOOTING.md) for the limits of this alpha.

QEMU screenshots · [light desktop](../screenshots/orbit-workspace-light.png), [dark desktop](../screenshots/orbit-workspace-dark.png), [editor](../screenshots/orbit-workspace-editor.png), [preferences](../screenshots/orbit-workspace-preferences.png).

## Startup and Navigation

If your Glass session opens in the text console, use this command to start the desktop.

```text
gui start 1280x720
```

A compatible graphics mode is required. For a BIOS VM, use a BGA-compatible VGA adapter. The fallback TUI mode remains simplified.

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
| Return to shell | Esc, then confirm if needed |

Letters and digits are sent to the active application. Windows are dragged by their title bar and resized from their bottom-right corner. The dock restores minimized applications and reopens closed primary applications.

Press **F7** and enter `w1` through `w4` to switch workspaces. Choose `bsp` for tiling, `float` for floating windows or `focus` to prioritize the current window. Use `lock` when leaving the desk. The Wi-Fi panel displays local observations. Battery reporting requires a supported hardware profile.

## Built-in Console

The window runs shell commands including `echo`, `ls`, `cat`, `stat`, `date`, `uptime`, `whoami`, `id`, `hostname`, `uname`, `free`. It also provides `cd`, `pwd`, `clear`, and `help`, with a per-terminal working directory.

Enter executes the line. Up/Down arrows recall command history. Left/Right, Home/End, and Backspace edit input. Ctrl+L clears the display, Ctrl+C cancels a line without selection. PgUp/PgDn and the mouse wheel scroll the output, capped at 64 KiB, with automatic line wrapping.

Use the text shell for interactive commands, full-screen programs, pipelines, redirections and background jobs. Supported commands are listed by `help`. Others are explicitly rejected.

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
| Context menu | Right-click or Shift+F10, then arrows and Enter |
| Scroll | Mouse wheel, PgUp/PgDn, or `<` / `>` buttons to the right of the path |

Copies preserve binary bytes and include folders. They refuse to overwrite an existing destination or copy a folder into itself. A copy can include up to 256 items, 16 levels, 1 MiB per file, 4 MiB per operation. Writes already performed are rolled back if a copy fails. Moving depends on filesystem capabilities. Deletion is permanent, confirmed, and limited to files and empty folders.

## Glass office suite

Press **F7**, type a launcher name from the table and press Enter. Each launch creates a separate document in your home folder. To resume work on a saved file, use **F3**. The limit is 128 KiB per document.

| Launcher name | Local work | File | Ctrl+Shift+X |
| --- | --- | --- | --- |
| `otext` | Text and tables | `.md` | DOCX |
| `oprez` | Slide deck | `.oprez` | PPTX |
| `otab` or `workbook` | Sheet or workbook | `.tsv` or `.otab` | XLSX |
| `omail` | Drafts and appointments | `.eml` | ICS for an appointment |

- **Ctrl+S** saves the working document. **Ctrl+Shift+S** creates a copy with the same extension. **Ctrl+Shift+E** protects the original against overwrites from the current window. Repeat to turn protection off.
- **Ctrl+P** opens or closes preview in OText, OPrez and OMail. **Ctrl+F** finds the next exact match in these apps. In OTab it opens the data view.
- **Ctrl+V** pastes in the original window. Between two office documents, authorize each transfer with **Ctrl+Shift+V**. OTab rejects the entire block if a cell contains a formula. The console is excluded. The clipboard clears after 60 seconds, on lock, when switching desktops or when the source window closes.
- **Ctrl+Shift+I** pauses or resumes analysis of the active document. If the worker stops, editing, undo and saving remain available. In OTab, dots in a cell indicate a pending calculation.

### OText · write and review a report

In OText and OPrez, select text and use **Ctrl+B**, **Ctrl+I**, **Ctrl+U** or **Ctrl+K** for bold, italics, underline or strikethrough. **Ctrl+1**, **Ctrl+2** and **Ctrl+3** set heading levels. **Ctrl+H** toggles a top-level heading, **Ctrl+L** bullets and **Ctrl+N** numbering.

| Task in OText | Action |
| --- | --- |
| Compare text and rendering | Ctrl+J in a window at least 720 pixels wide |
| Replace every match | Ctrl+Shift+F, exact text, then replacement. An empty replacement removes all matches. Ctrl+Z undoes the whole operation |
| Insert a page break | Ctrl+Enter without a selection, up to 256 manual pages |
| Navigate pages and headings while editing | Ctrl+PgUp or Ctrl+PgDn for pages, Ctrl+Shift+Up or Down for headings |
| Generate or update the table of contents | Ctrl+M at the chosen location. Ctrl+Shift+M follows the selected entry |
| Review changes since the last save | Ctrl+R moves to the next block. Check the selection before restoring it with Ctrl+Shift+D |

After changing headings, refresh the table of contents with Ctrl+M. It holds up to 512 headings. In preview, Left and Right change pages and Up and Down scroll through the text. Export retains the table of contents as text and preserves manual page breaks. Revision history stays local. Each save sets the new baseline.

**Ctrl+T** creates a table. To reuse an OTab range, paste it into OText, select the rows and press Ctrl+T. Use 2 to 8 columns, the same number in each row, without vertical bars or spaces at cell edges. The first row is the header. Tab and Shift+Tab move between cells. Tab at the end adds a row. The table remains editable in DOCX.

### OPrez · prepare a presentation

1. Replace the title and add a slide with **Ctrl+Enter**, up to 128 slides. Ctrl+PgUp and Ctrl+PgDn change slides. Thumbnails are clickable in windows at least 640 pixels wide. Ctrl+D duplicates a slide and Ctrl+Shift+Up or Down moves it with its notes.
2. **Ctrl+T** cycles through Horizon, Minuit and Sienne. Ctrl+S saves the theme. **Ctrl+M** adds or selects speaker notes. **Ctrl+J** enables step-by-step reveal for the current slide.
3. Start presenting with **Ctrl+P**. Right, Space or Enter reveals one line at a time and then advances. Left goes back. Home and End jump to the first and last slides. Esc returns to editing.

**The .oprez file includes your notes.** The slide show, thumbnails and PPTX and PDF copies hide them while the notes marker remains intact. A line containing only three hyphens starts a new public slide. Inspect the copy before sharing. The PPTX retains the theme and adds a click-triggered fade for slides marked for step-by-step reveal. Exports show all public text at once.

### OTab · calculate in a workbook

**F7** then `workbook` opens a workbook with 1 to 8 sheets. In a TSV, **Ctrl+T** creates an independent `.otab` copy. Each sheet spans A1 to Z128 with 256 bytes per cell. The 128 KiB limit covers the entire workbook.

| Task | Shortcut |
| --- | --- |
| Edit a cell or select all its contents | Ctrl+M or Ctrl+A |
| Extend the selection | Shift+arrows |
| Sum or average adjacent cells above or to the left | Ctrl+K or Ctrl+L in an empty cell |
| Add a tab or switch tabs | Ctrl+T to add, Ctrl+PgUp and Ctrl+PgDn to switch |
| Rename, duplicate or move a sheet | Ctrl+R, Ctrl+D or Ctrl+Shift+Up and Down |
| Delete a sheet | Ctrl+Shift+D and confirm. Ctrl+Z undoes deletion |
| Jump to the first cell or range in a formula | Ctrl+J |

**Quick check.** Rename your first tab Budget. Enter 5 in B2 and 7 in B3. Add a sheet and type `=SUM(Budget!B2:B3)`. The result is 12. Quote sheet names with spaces, as in `='Annual budget'!B2`. Renaming updates links. Deletion produces `#REF!` and circular dependencies produce `#CYCLE!`. References stay within the same workbook. Calculations use thousandths with a limit of 16,384 cell lookups and eight formula levels.

**Data and summaries.** Select a range, or one cell to use the whole sheet, and press **Ctrl+F**. Type to filter rows, then Delete to clear the filter. Ctrl+H toggles the first row as a header. Choose a column with Left or Right, then Ctrl+O to cycle through ascending, descending and original order. Ctrl+P groups rows by label. Choose a value column with Left or Right to see row count, numeric count, sum and mean.

**Charts.** In the grid, select values with their labels to the left. **Ctrl+G** shows bars. Up and Down scroll through the series. In either view, Esc restores the grid and **Ctrl+B** creates a static results sheet in the workbook. The snapshot uses text bars with a maximum of 127 points. Recreate the copy when the data changes.

### OMail · prepare a message and an appointment

Glass stores local drafts. The built-in app does not synchronize accounts or send messages or invitations.

- Tab and Shift+Tab move between fields. Ctrl+Shift+K adds or selects Cc and Ctrl+Shift+B adds or selects Bcc. Separate up to 32 simple addresses with commas. The subject is limited to 256 bytes.
- **Ctrl+M** lists the 128 most recent drafts at the top level of your home folder. Filter by subject, visible recipient or date. Ctrl+F clears the search, Enter opens the selection and Ctrl+N creates a draft. **Ctrl+D** suggests recent To and Cc addresses.
- **Ctrl+J** sets an appointment. For example, enter `2028-02-29 14:00 60` for an hour starting at 14:00 UTC. The duration ranges from 1 to 1,440 minutes. Clear the field to remove the appointment. Ctrl+S saves and Ctrl+G displays the chronological agenda.
- With a subject and date, **Ctrl+Shift+X** creates an independent ICS event. A clock and hardware randomness must be available. The event contains the subject, date and duration. It excludes recipients and free-form message text.

### Before sharing a copy

**Ctrl+Shift+X** uses the format listed in the table and **Ctrl+Shift+P** creates a text PDF. Confirm an unused name in your home folder. **These exports are unencrypted, even with the vault enabled.** They are owner-only and limited to 1 MiB. Save the original separately with Ctrl+S.

- OTab exports all sheets, including rows excluded by a filter. XLSX formulas are text. The PDF uses Windows-1252.
- The EML draft retains Bcc recipients. Preview and PDF omit them. Check the body for addresses before sharing.
- Use the working formats to reopen files in Glass. The images do not provide direct DOCX, PPTX or XLSX import. Check the layout on the recipient’s device.

## Recover a document and protect versions

Glass prepares a draft after three idle seconds or thirty seconds of continuous editing in a home-folder document. **Ctrl+Shift+R** or **F7** then `versions` opens the journal. Select an entry and press Enter. Check the copy under its new name and save it. Delete followed by Enter removes the entry. Discarding edits when closing a document also removes its draft.

The journal holds up to 32 entries, including 16 drafts and three versions per path, within 512 KiB. It remains unencrypted without the vault. **Wait for disk confirmation before shutdown.** Changes after the last confirmed Data snapshot may be lost.

### Optional vault

1. On a processor supporting RDRAND, open **F7** then `vault`. Record the personal and emergency codes separately away from the machine. Either code grants access. They appear only once. Confirm with Enter within three minutes.
2. Activation encrypts the journal. Reopen and save older office documents in your home folder using Ctrl+S. Names, sizes, exports and earlier snapshots remain outside this protection.
3. **Ctrl+Shift+L** locks the session. After signing back in, open the vault for the same account using either 32-character hexadecimal code. An account password cannot replace these codes.

In the launcher, `rotate` renews codes. Keep the previous codes until the disk write is confirmed. `backup` creates a `Coffre.ovb` archive of the journal and previously encrypted documents, up to 1 MiB. Keep the archive code separately and test restoration on independent media. For `restore`, prepare a fresh account with the same name and UID and the necessary subfolders. Place the archive in its home folder before enabling a vault or creating a journal. After verification, keep the new codes.

## UTF-8 Editor

Opening a text file creates an editable window. Unicode input, line breaks, and navigation respect UTF-8 boundaries.

- Ctrl+S saves. Ctrl+Shift+S opens "Save As".
- Shift+arrows or mouse drag selects text.
- Ctrl+A/C/X/V select all, copy, cut, and paste via the desktop clipboard.
- Ctrl+Z/Y undo/redo. Home/End, arrows, PgUp/PgDn, and mouse wheel navigate.
- Closing a window or exiting the desktop prompts to save, discard, or cancel. Enter saves, Ctrl+D discards, Esc cancels the dialog.

If another application changed or deleted your file, use "Save As" to avoid a conflict. Binary files and files larger than 128 KiB are not opened in the editor from the file explorer. The undo history holds up to 32 states and 256 KiB of text. Open documents are not automatically restored after a reboot.

## Preferences and Persistence

Preferences offer the dark theme, enlarged text, and high contrast. Keys 1/2/3 toggle these options, Enter saves them, and Esc closes the panel. The layout of the three main windows is also saved when closing the desktop and adjusted to the resolution on load.

The user configuration file is `$HOME/.orbit-workspace`. When a data disk is configured, allow the system to finish saving an on-disk snapshot of your documents and settings before shutting down. Without a data disk, the desktop explicitly indicates that saves remain in memory. No automatic formatting is performed. Standard VFS permissions remain enforced.

## Mouse and Verification

Standard PS/2 and IntelliMouse mice are supported. IntelliMouse negotiation enables the scroll wheel. USB HID mice compatible with **boot protocol** are connected to the native xHCI driver for movement and three buttons. USB boot mode does not transmit scroll wheel events. Bluetooth, touchpads, gestures, and all proprietary HID formats are not covered by this implementation. Validation on physical hardware remains necessary.

Rendering and mouse events run in the main loop, outside hardware interrupts. Terminal commands are executed without holding the desktop lock.

## Fonts

DejaVu Sans masks are embedded. No font library is needed at runtime. See [the license](../gui-font-LICENSE). Characters outside Latin-1 use the existing bitmap Unicode renderer. Typographic coverage remains that of those fonts.

## If the desktop freezes

**Stability check** · In a test session, open Files, Console, Monitor and Settings. Save work and close each window. If both keyboard and pointer stop responding, record elapsed time and the last action. The [B2 fixes and P3 driver](GLASS_B1_B2_P3.md) are in development.

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.
