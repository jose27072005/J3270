# J3270

J3270 is a native macOS TN3270 terminal client for connecting to IBM mainframes. This release is packaged as a standalone Apple Silicon app: the s3270 terminal backend and required libraries are bundled, so Homebrew is not needed at runtime.

## Download and install

1. Download [J3270.dmg](./J3270.dmg).
2. Open the disk image and drag **J3270** to **Applications**.
3. Launch J3270, open **Configuration**, enter your mainframe host and port, choose TLS if your host requires it, and connect.

## Features in this release

- TN3270 terminal display with 3270 keyboard actions and function keys.
- Host, port, terminal model, and TLS connection settings.
- Insert and overwrite modes, with a matching terminal cursor.
- Rectangular mouse selection across the same columns on multiple rows; the outline clears after copying (Command+C).
- Multi-row paste preserves destination columns and treats clipboard text as literal input, with protected-field and bounds checks.
- Delete selected editable text while preserving protected fields and column alignment.
- Undo up to 24 unsent local edits using Command+Z.
- Independent terminal sessions via **Terminal → New Window**.
- X SYSTEM indicator and Esc keyboard reset within the existing connection.
- Improved terminal rendering, backend timeout handling and disconnect recovery.
- Optional row and column cursor guides for aligned editing.
- Connect, disconnect, reconnect, and reconnect-with-confirmation actions.
- A close confirmation that disconnects the current session when you choose to close.
- Session disconnect when macOS goes to sleep.
- Bundled s3270 backend and libraries; no Homebrew installation is required.

## Compatibility

This build targets **macOS 12 Monterey or later** and **Apple Silicon (arm64)**. It has not been individually tested on every supported macOS release. It requires network access to a TN3270/TN3270E host and valid host-side access.

This app is ad-hoc signed and is not notarized. macOS may show a first-launch security warning when opening an app downloaded from the internet.

## J3270 and Mocha TN3270

Both apps provide TN3270 access to IBM mainframes. J3270 is a lightweight, standalone alternative focused on Mac keyboard use and the interaction features listed above. Mocha TN3270 is a separate commercial Mac product with additional features such as multiple screen sizes, user-defined function keys, printing, and IND$FILE file transfer. Feature availability and licensing for Mocha depend on its edition.

| | J3270 (this release) | Mocha TN3270 for Mac |
|---|---|---|
| Mainframe access | TN3270 terminal client | TN3270 terminal client |
| Distribution | Standalone DMG; backend libraries bundled | Commercial app, with a Lite edition |
| Editing aids | Insert/overwrite cursor, text selection, optional cursor guides | See MochaSoft's current feature list |
| Additional capabilities | Connect/reconnect controls, copy/paste, sleep disconnect | Multiple screen sizes, user-defined function keys, printing, IND$FILE |
| Minimum macOS for this build | macOS 12 Monterey | Check MochaSoft for current requirements |

The Mocha TN3270 feature summary is based on its [Mac App Store listing](https://apps.apple.com/us/app/mocha-tn3270/id868791361?mt=12). J3270 is an independent project and is not affiliated with MochaSoft.

## Notes

- This repository distributes the app installer. No source-code license is granted by this README.
- Your mainframe administrator can provide the required host, port, TLS, and access settings.
