# J3270 for Windows

J3270 is a free TN3270 terminal emulator for connecting to IBM mainframes. The Windows download is a single **64-bit x86 Windows executable**. It bundles the ws3270 terminal engine.

## Download and connect

1. Download [J3270.exe](./J3270.exe) and open it on a Windows x64 PC.
2. Select **Configure**. Enter the hostname, port, and terminal model supplied by your mainframe administrator. Enable **Direct TLS / SSL** if your host requires it.
3. Open the connection and sign in on the terminal screen.

## Keyboard mapping

Open **Keyboard → Keyboard Mapping** to view the emulator’s keyboard layout and configure bindings. **Hold Control for Insert** gives you a way to use Insert mode temporarily while holding Control.

## Select text with the keyboard

Hold **Shift** and press any arrow key to extend the same rectangular selection you get by dragging with the mouse. Selection starts at the terminal cursor or extends an existing mouse selection. Reverse direction to shrink the selection. Returning to the starting cell clears the outline.

Press **Ctrl+C** to copy the selected text. The outline clears after copying. The default bindings are listed in the **Shift** layer of **Keyboard → Keyboard Mapping**.

## Import a note

Windows provides **Import from Text File** and **Import from Clipboard**. To use Apple Notes, choose **Open iCloud Notes in Browser**, copy the note’s text, then return to J3270 and choose **Import from Clipboard**. In ISPF Edit, enter `PASTE` in the command field to use the imported text, then review the member before saving.

## Download checksum

SHA-256 for this Windows build

`9d490aa949665c44b18d4ae49c75dbb2ef7a91c54ab31e5d5264520ff1b8b1db`
