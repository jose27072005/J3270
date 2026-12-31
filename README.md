# J3270 — Free TN3270 Emulator for macOS and Windows

J3270 is a free standalone TN3270 terminal emulator for connecting to IBM mainframes and working in TSO, ISPF, and CICS. It runs on Apple Silicon Macs and Windows x64 PCs.

[Visit the J3270 download page](https://jose27072005.github.io/J3270/).

| Platform | Download | Setup |
| --- | --- | --- |
| Windows x64 | [J3270.exe](./J3270.exe) | [Windows guide](./README-Windows.md) |
| macOS 12+ on Apple Silicon | [J3270.dmg](./J3270.dmg) | [macOS setup](#download-and-connect-on-macos) |

## Download and connect on macOS

The macOS installer bundles s3270 and its libraries and runs without Homebrew.

1. Download [J3270.dmg](./J3270.dmg), open it, and drag **J3270** to **Applications**.
2. Launch J3270 and click **Configure**. Enter the hostname and port from your mainframe administrator. Choose the terminal model and enable **Direct TLS / SSL** if your host requires it.
3. Click **Connect** and sign in through the host’s terminal screen.

The build targets **macOS 12 Monterey or later** on **Apple Silicon (arm64)**. It is ad-hoc signed and has no Apple notarization, so macOS may show a security prompt on first launch.

## Keyboard mapping

Open **Keyboard → Keyboard Mapping…** for a resizable visual keyboard. The mapping window closes when you close the last terminal window. It stays open if another terminal remains open or you cancel the close. Switch between the Standard, Shift, Fn, Control, and Option views, and turn on **Show defaults** to see the original bindings.

- Select a key or click **Record Shortcut**, choose a **3270 Action**, then click **Assign**. For example, map **Control-L** to **Clear**. J3270 saves custom mappings across launches. Standard typing keys and macOS Command shortcuts are reserved.
- Use **Restore Key** to remove a selected override, or **Restore Defaults** to reset custom mappings.
- Enable **Hold for Insert** and choose a **Hold key**. Control is the default. You can also choose Shift, Option, Keypad Clear, or F1–F12. Hold the selected key for 0.1 seconds, then type while holding it. Release the key to restore the previous mode. Modifier shortcuts pressed before the hold activates work as usual. The feature is off by default.
- J3270 asks before replacing a shortcut’s existing action. If you reserve an assigned key for Hold for Insert, its previous action returns when you move or disable the hold binding.

## Select text with the keyboard on macOS

Hold **Shift** and press **Left**, **Right**, **Up**, or **Down** to extend a rectangular selection from the terminal cursor. If you already selected text with the mouse, the arrow keys extend that selection. Reverse direction to shrink it, or return to the starting cell to clear the outline. Press **Command-C** to copy the selected text.

The four selection actions appear in the **Shift** layer of **Keyboard → Keyboard Mapping…**.

## Sticky on macOS

Right-click the terminal to open **Copy**, **Paste**, and **Stick It**. **Copy** is available when text is selected. **Paste** is available when the macOS clipboard contains text and pastes at the terminal cursor.

Choose **Stick It** to open a small **Sticky** window near the right side of the terminal. It starts with the selected text, or opens blank when there is no selection. Edit the text directly, drag the title bar to move the Sticky independently of the terminal, or resize and close it normally. Stickies stay available until you close them or their terminal window.

## Import code from Apple Notes

1. In J3270, choose **File → Import from Notes…**. Allow J3270 to access Notes if macOS prompts you.
2. Select a note and click **Import**. J3270 holds the note in Last Cut for the current terminal window.
3. Open a new, empty member in ISPF Edit. Type `PASTE` in the **ISPF command field** and press Return.
4. Review the inserted text and save the member when ready.

A single `PASTE` can fill several ISPF screens. J3270 preserves indentation and blank lines, expands tabs to eight-column stops, and scrolls horizontally to enter text beyond the visible columns. It checks the reachable columns before inserting a note. Notes import supports plain ASCII text up to 64 KiB. Keep the member in Edit while the paste runs. J3270 returns to column 1 if you start from a horizontally scrolled view. It can reuse a single numbered row after checking the record is entirely blank.

For an 80-byte member, columns 73–80 can hold sequence numbers under ISPF standard numbering. If those columns are reserved and your program needs to write text there, use `NUMBER OFF` in the empty member’s ISPF command field before entering `PASTE`. J3270 leaves the ISPF numbering setting under your control. [IBM ISPF number mode documentation](https://www.ibm.com/docs/en/zos/3.1.0?topic=statements-numberset-query-number-mode)

J3270 enters the text into the editor buffer so you can review it before saving. If the host interrupts the paste, review the member before retrying because it may already contain some of the lines. Last Cut stays in the current J3270 window until the paste succeeds. **Command-V** uses the macOS clipboard.

## Terminal and editing features

| Feature | How to use it |
| --- | --- |
| 3270 keyboard | Use physical F1–F12 keys when macOS passes them to J3270. Shift with a function key sends PF13–PF24. The toolbar also provides PF1–PF24, PA1–PA3, SysReq, Clear, Erase, and Insert. Page Up and Page Down send PF7 and PF8. |
| Insert and overwrite | Click **Insert** to switch modes. The cursor changes shape and the Insert button is outlined while insert mode is active. |
| CICS autoskip | When typing fills a field and the next field is marked ASKIP, the cursor advances to the next input field. |
| Cursor guides | Choose **Terminal → Cursor Guides** for faint horizontal and vertical lines that follow the terminal cursor. |
| Selection and copy | Drag with the mouse or use **Shift + arrow keys** to select the same columns across one or more rows. Press **Command-C** to copy and clear the outline. **Terminal → Copy Screen** is also available. |
| Clipboard paste | Press **Command-V** or click **Paste**. Multi-row paste keeps the destination column aligned, sends clipboard text as literal characters, and checks editable fields before writing. |
| Delete and undo | Use the Mac Delete key for backspace, or Forward Delete to remove the character at the cursor. Delete can also clear selected editable text while preserving protected fields. **Command-Z** can undo up to 24 unsent local edits. |
| PDS member lists | Double-click a member name on a supported ISPF member list to open it in the list’s Edit, View, or Browse mode. |
| Printing | Click **Print** to open the macOS print dialog with a text copy of the terminal screen. |

## Sessions and recovery

- **Terminal → New Window** opens an independent session, so you can connect and sign in with another account.
- The **Terminal** menu provides **Connect**, **Disconnect**, **Reconnect**, and **Reconnect Ask…**. Use the last option when you want confirmation before reconnecting.
- If **X SYSTEM** appears, press **Esc** with the default mapping or choose **Terminal → Reset Keyboard** to attempt a reset on the current connection. The host may still be processing a request.
- Closing a connected window asks for confirmation before disconnecting. The name from **Configure** personalizes that prompt. J3270 also disconnects active sessions when macOS goes to sleep.
- The status bar reports the connection, keyboard lock, cursor position, and screen size.

## J3270 and Mocha TN3270

Both are macOS TN3270 clients for IBM mainframe access. J3270 combines an Apple Notes workflow with rectangular selection, local undo, and a bundled terminal engine. Mocha TN3270 is a separate commercial app whose published features include custom function keys, screen hardcopy, and IND$FILE transfer. MochaSoft also offers a Lite edition. [Mocha TN3270 on the Mac App Store](https://apps.apple.com/us/app/mocha-tn3270/id868791361?mt=12)

This repository distributes the J3270 installer. J3270 is an independent project.
