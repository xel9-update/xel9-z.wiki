# Installation and Updates

## Downloads

These links always point to the newest release. Every file is also listed under **Assets** in the [latest release](https://github.com/xel9-update/xel9-z/releases/latest).

| System | File | Download |
|---|---|---|
| Windows 10/11 (64-bit) | Installer `.exe` (most people want this) | [XEL9-Z_x64-setup.exe](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z_x64-setup.exe) |
| Windows (deploying to many PCs) | MSI package | [XEL9-Z_x64_en-US.msi](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z_x64_en-US.msi) |
| macOS 11 or later (Apple silicon and Intel) | `.dmg` | [XEL9-Z_universal.dmg](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z_universal.dmg) |
| Linux (64-bit) | `.AppImage`, runs without installing | [XEL9-Z_amd64.AppImage](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z_amd64.AppImage) |
| Ubuntu / Debian | `.deb` | [XEL9-Z_amd64.deb](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z_amd64.deb) |
| Fedora / openSUSE | `.rpm` | [XEL9-Z.x86_64.rpm](https://github.com/xel9-update/xel9-z/releases/latest/download/XEL9-Z.x86_64.rpm) |

Installing the app also installs the `x9z` command-line tool. If you only want the command-line tool:

| System | Download |
|---|---|
| Windows | [xel9-z-cli-windows-x86_64.zip](https://github.com/xel9-update/xel9-z/releases/latest/download/xel9-z-cli-windows-x86_64.zip) |
| macOS | [xel9-z-cli-macos-universal.zip](https://github.com/xel9-update/xel9-z/releases/latest/download/xel9-z-cli-macos-universal.zip) |
| Linux | [xel9-z-cli-linux-x86_64.tar.gz](https://github.com/xel9-update/xel9-z/releases/latest/download/xel9-z-cli-linux-x86_64.tar.gz) |

See the [Command-Line Guide](Command-Line-Guide) for terminal usage.

## Updating

### From inside the app

Open Settings → **Updates** and click **Check now**, or turn on **Check for updates at startup**. When a new version is available you see what's new, then click **Install and restart**.

![Settings → Updates](images/settings-updates.png)

- Only the current version and the type of operating system are sent. File names and contents are never sent.
- Downloaded updates are checked against the public key built into the app and are not installed if the signature does not match.
- **Linux `.deb` and `.rpm`:** the app downloads the new package, checks its signature and installs it; your system asks for your password. If your version only shows a notice, download and install the newest package once by hand. After that, updates work inside the app.
- **Windows MSI:** an app installed with the `.msi` updates with the new `.msi`. Windows asks for administrator permission once, and the app opens again when it is done.

### Installing over the old version

If you don't use in-app updates, or an update failed, download the newest installer and **install it over the existing app**. Your settings, right-click menu, trusted signers and vaults are kept.

1. Download the file for your system from the table above.
2. (Recommended) Check the file with `SHA256SUMS` from the same release.
   - macOS: `shasum -a 256 -c SHA256SUMS --ignore-missing`
   - Linux: `sha256sum -c SHA256SUMS --ignore-missing`
   - Windows (PowerShell): compare `Get-FileHash .\XEL9-Z_x64-setup.exe -Algorithm SHA256` with the matching line in `SHA256SUMS`
3. Install it.
   - **Windows:** close the app and run the downloaded `-setup.exe`. It installs over the old version (if you installed with `.msi`, run the new `.msi`). If you switch between the two, the installer asks once whether to remove the installed one first, so you never end up with two copies.
   - **macOS:** quit the app, open the `.dmg`, drag the app into **Applications** and choose **Replace**.
4. Open the app and check the version under Settings → **About**.

## Download safely

- Get XEL9-Zip **only from this repository or https://www.xel9.com**. Do not run copies from anywhere else.
- The macOS app is signed with an Apple Developer ID and notarized.
- If Windows SmartScreen warns you the first time, make sure the file came from this repository or the website, then click "More info → Run anyway".
- To report a security problem, use the contact details on the website.
