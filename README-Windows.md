# J3270 for Windows

J3270 is a free TN3270 terminal emulator for connecting to IBM mainframes. The Windows download is a single **64-bit x86 Windows executable**. It bundles the ws3270 terminal engine.

## Download and connect

1. Download [J3270.exe](./J3270.exe) and open it on a Windows x64 PC.
2. Select **Configure**. Enter the hostname, port, and terminal model supplied by your mainframe administrator. Enable **Direct TLS / SSL** if your host requires it.
3. Open the connection and sign in on the terminal screen.

## Keyboard mapping

Open **Keyboard → Keyboard Mapping** to view the emulator’s keyboard layout and configure bindings.

- Enable **Hold for Insert**, then choose a **Hold key**. Control is the default. Hold the selected key for **0.1 seconds (100 ms)** to enter Insert mode, and release it to restore the previous mode. Modifier shortcuts pressed before the hold activates work as usual.
- When you assign a shortcut that already has an action, J3270 asks whether to replace that action. Choose **Replace** to use the new action, or **Cancel** to keep the existing assignment. Each exact key combination has one active action.
- If you choose an assigned plain key for **Hold for Insert**, its previous action is suspended while the key is reserved. Changing the hold key or turning the feature off restores the previous action. To reassign the reserved key directly, change the hold key or disable **Hold for Insert** first.

**Keyboard Mapping** closes automatically when the last terminal window closes. It stays open if another terminal window remains or if you cancel a close. You can open it again from a new terminal window.

## Select text with the keyboard

Hold **Shift** and press any arrow key to extend the same rectangular selection you get by dragging with the mouse. Selection starts at the terminal cursor or extends an existing mouse selection. Reverse direction to shrink the selection. Returning to the starting cell clears the outline.

Press **Ctrl+C** to copy the selected text. The outline clears after copying. The default bindings are listed in the **Shift** layer of **Keyboard → Keyboard Mapping**.

## Sticky

Right-click in the terminal to see **Copy**, **Paste**, and **Stick It**. **Copy** is available when text is selected, and **Paste** is available when the Windows clipboard contains text.

Choose **Stick It** to open a small **Sticky** window near the terminal. It starts with your selected text, or opens blank if you have no selection. Edit it directly, drag its title bar to move it independently of the terminal, or resize and close it like a regular window. You can open more than one Sticky. Each closes with its terminal window.

## Import a note

Windows provides **Import from Text File** and **Import from Clipboard**. To use Apple Notes, choose **Open iCloud Notes in Browser**, copy the note’s text, then return to J3270 and choose **Import from Clipboard**. In ISPF Edit, enter `PASTE` in the command field to use the imported text, then review the member before saving.

## Download checksum

SHA-256 for this Windows build

`18677883ecd582e037ada980e892d57470b3c429bce8af7169d0df7203469829`
