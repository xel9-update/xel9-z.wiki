# Desktop App Guide

How to use the XEL9-Zip desktop app. Button and option names are written exactly as the app shows them in English. For terminal use, see the [Command-Line Guide](Command-Line-Guide).

## Start screen

![Start screen](images/home.png)

When you open the app you get a small window with a drop area. The window grows when you move to another screen (Compress, Extract) and shrinks again when you come back. If you resize it yourself, that size is remembered. The header shows your computer (model, chip and memory on a Mac; CPU, memory and graphics card on Windows).

- **Drag and drop:** drop files or folders to go to [Compress](#compress). Drop one archive to see its contents on the [Extract](#extract) screen. Drop several archives and choose between **Extract each** (each one is extracted next to itself, one after another, with one combined result; archives that need a password are skipped and listed) and **Compress into one**. You can also choose **Check all**: each archive is checked in turn and you get a list showing OK, the problem found, or skipped for each file. For archives that need a password you are asked once and can **Skip** or **Stop all**; cancelling on the progress screen leaves the rest unchecked. Picking several archives in **Open an archive…** works the same way.
- Or use the buttons **Compress files…**, **Compress a folder…** and **Open an archive…**.
- **Recently opened archives** lets you open them again. The X on an entry only removes it from the list.
- **?** at the top right opens Help (Settings → About, with common questions). The gear opens [Settings](#settings).
- **On first launch** a step-by-step setup guides you through: getting started → display (language, appearance, motion) → right-click menu and file types → permissions (macOS only) → updates. Each choice applies right away, and changing the language restarts the guide in that language. On macOS, if the Finder extension is off, it shows how to turn it on with an **Open System Settings** button; on Windows, if other apps are set for some formats, it offers **Open Windows default apps**. On Linux the right-click menu step appears only when Dolphin or Nemo is installed. The macOS **permissions** step shows whether Full Disk Access and the Finder right-click extension are on, with buttons that open the matching System Settings page; you can skip it. Update checks are off by default; once you have seen that step, closing the guide with × or Esc still keeps your choices. The guide appears only once, however you close it, and not when the app was started to open a file. On macOS, if a permission it needs is off later, only the **Permissions** step comes back; choose **Later** and it won't ask again.

## Compress

![Compress screen](images/compress.png)

The left side lists what will be compressed; the right side holds the options.

- **Compress each item separately:** shown when you add several files or folders. Turn it on to make one archive per item (`a` folder → `a.zip`, `b.txt` → `b.zip`) with the same format, level, password and splitting. Existing files are never overwritten; a new name such as `b (2).zip` is used. Cancelling one stops the rest, and the result screen lists any that could not be made and why. This also works from the right-click "Compress..." window.
- **Items:** add with **Add files** and **Add folder**, or drag onto this screen. Folders show their file count and size. Remove an item with its X. Hidden macOS files inside folders (`.DS_Store`, `._name`, `__MACOSX` and so on) are left out; files you pick yourself are always included.
- **File name** and **Save to** (default: the same folder as the original; click **Change** to pick another).
- **Archive format**
  - **ZIP** (For sending and sharing · recommended): opens anywhere. With a password it is encrypted with AES-256, but **file names stay visible**.
  - **X9Z** (For keeping secrets): an XEL9 Vault. File names and sizes are encrypted too, and it supports signatures, deduplication and backing up only what changed. A password is required.
  - **7Z** (Smaller (7-Zip)): for exchanging files with 7-Zip and similar programs. With a password, file names are encrypted as well.
  - **Other** (TAR, ISO and more): pick TAR.GZ, TAR.XZ, TAR.ZST, TAR.LZ4, TAR or ISO from the list, or GZ, XZ or ZST to compress a single file. LZH, ZPAQ and WIM are also in the list, and on macOS AAR (Apple Archive) and DMG (disk image). LZH can't store files of 4 GiB or more; ZPAQ and WIM store without compression but keep identical content only once. AAR and DMG are made by macOS's own tools and keep extended attributes and ACLs. These formats can't take a password, so the password fields are hidden. With ISO you can turn on **Make a bootable disc**: add exactly one folder; its contents become the top level of the disc, and the boot files already inside it (`boot/etfsboot.com`, `isolinux/isolinux.bin`, `efi/boot/efiboot.img` and so on) are used. If none are found, no image is made and you are told.
- **Password:** type it twice. The eye button shows what you typed, and you are told when Caps Lock is on. Below the fields you see "Passwords match", the strength and the estimated time to crack. For a weak or leaked password you are asked whether to **Use anyway**. When you put a password on ZIP or 7Z, you are reminded that the recipient may not be able to open it with the built-in tools of Windows or macOS (they need a program such as 7-Zip).
- **Also create a recovery code for a forgotten password (recommended)** (X9Z only, on by default; the right-click "Compress to encrypted vault" makes one too): a 48-digit code is shown once (save it to a file or copy it). If you forget the password, type this code into the password field to open the vault (spaces and dashes don't matter).
- **Add damage protection data** (X9Z only, +1–10%, under **Advanced settings**): lets a vault be repaired if part of it is damaged on disk. It does not help with a forgotten password. Vaults with this data can't be opened by very old XEL9-Zip versions.
- **Create a self-extracting executable (.exe) (X9Z·ZIP·7Z)** (under **Advanced settings**): makes an `.exe` that can be extracted with a double-click on a Windows PC without XEL9-Zip. It can't be combined with splitting. ZIP and 7Z ones extract with the same safety rules as vaults and ask for the password if there is one; a self-extracting ZIP still opens as a zip in programs such as 7-Zip.
- **Also keep extended attributes, resource forks and ACLs (ZIP, TAR, macOS)** (under **Advanced settings**): stores them the way Finder's compress and macOS tar do (`__MACOSX/._name` and `._name` files). System-managed attributes are left out.
- **Advanced settings**
  - **Compression level:** Fast / Normal (default) / Maximum / Auto (X9Z only; adjusts itself to what the computer is doing).
  - **Split archive:** Small pieces (10 MB each), For email attachments (25 MB each), 100 MB each, 1 GB each, For older USB drives (FAT32) (4 GB each), or Custom… (64 KB or more). Pieces are named `name.001`, `.002` and so on.
  - Safely delete the originals once the archive has been written and verified (X9Z only).
- **Garbled names:** if some names were read with the wrong character encoding (for example `ì¬ì©…`), you see "N items with garbled names". **Fix names** shows the new names first and, after you confirm, renames them back (for example to Korean text). Folders are searched too.
- Click **Compress** at the bottom to go to the [progress](#progress-and-queue) screen.

- If a file with the same name already exists, you are asked before it is replaced.

> If you forget a vault password and have no recovery code, nobody can open the vault.

## Extract

![Extract screen](images/extract.png)

Opening an archive shows its contents on the left and its properties and destination on the right. The format is recognized by content, not by extension, so files that are zip inside (`.apk`, `.jar`, `.docx`) open as well.

**Formats that open:** zip, 7z, rar, the tar family, egg, alz, lzh, arj, cab, iso, dmg, wim and more, plus WinZip `.zipx` (including `.wav` files stored with WavPack, experimental), StuffIt `.sit`, ACE, ARC, ZOO, Amiga LZX, uuencode, yEnc, BinHex and MacBinary, Outlook `winmail.dat`, split WIM (`.swm`), Makeself `.run`, Inno Setup installers, password-protected `.dmg`, `.sparseimage` and `.sparsebundle`, MAME `.chd`, PowerISO `.daa`, `.cso`/`.zso`/`.dax`, XFS, Btrfs and LVM2 inside Linux disk images, and Android `super.img`. These are read-only. Electron `.asar` and game archives (Godot `.pck`, Ren'Py `.rpa`, Bethesda `.bsa`/`.ba2`, Blizzard `.mpq`) have no file association; open them with **Open an archive…**. Also: macOS installer packages (`.pkg`; the `Payload` opens as a folder showing the files that would be installed, and install scripts are never run), Flash movies (`.swf`, with their images, sounds and data), email files (`.eml`, `.mim`) with their attachments, `.b64` files, pieces cut by the Linux `split` tool (`x.aa`, `xaa`, `x00` …; open any piece and they are joined), WordPress backups (`.wpress`), web archives (`.warc`, `.warc.gz`), lrzip (`.lrz`, `.tar.lrz`), very old LHA and LArc methods, and 7z archives made with the LZ5 or Lizard methods of 7-Zip-zstd and NanaZip. A zip that was cut off (such as an incomplete download) or whose file list at the end is damaged still opens: every intact file is extracted and the damaged ones are reported.

- **Toolbar:** **Extract** at the front extracts right away, followed by **Add**, **Delete**, **Vault tools** and **Verify**.
- **Locked vaults:** an X9Z vault encrypts even file names, so you type the password in the **Password** field where the list would be and click **Open** to see the list. Tick "Save the password in this Mac's Keychain" (Windows: "Save the password in Windows Credential Manager") and it opens without asking next time. To remove it, use **Vault tools → Forget saved password**. A ZIP whose contents are encrypted shows its list right away and asks for the password when extracting.
- **Saved passwords for zip, 7z and rar:** tick the save box under the password field and the password is remembered the same way (macOS Keychain, Windows Credential Manager). If a saved password no longer fits, it is tried once, removed, and you are asked again. To remove it, use **Forget saved password** at the top.
- **Archives that need a lot of memory:** a rar or 7z whose dictionary needs more than the memory limit (2 GB by default) is not refused straight away. The app shows how much memory it needs and offers **Allow and continue**, which applies to that archive until you close the app. The right-click task window and self-extractors still refuse them.

  ![A locked vault: enter the password to see the files](images/vault-locked.png)

- **Folder tree:** › expands and collapses. If there is just one top-level folder it is opened for you. **Search** looks through all subfolders by name. The sort box chooses **Name / Size / Recently modified** (folders always come first). File rows show size and modification date (the date is hidden in narrow windows). Clicking anywhere on a folder row expands or collapses it.
- **Selecting:** tick boxes and click **Extract N selected**. Shift+click selects a range, Ctrl+click (⌘+click on a Mac) adds one item. With nothing ticked the button reads **Extract all** and extracts everything. The box at the bottom selects all visible items. If a search finds more than 2,000 items, only the first 2,000 are shown (type more of the name to narrow it down).
- **Double-click to open and edit:** double-click a file to open it in the app associated with its type. If you save changes there, you are asked whether to update the archive ("Later" asks again on the next save). Files are sorted into three groups: text, images, music, video, documents (pdf, docx, xlsx and so on) and archives open right away; older Office files (doc, xls, ppt), svg, html and unknown types ask you to click **Open anyway** first (the default is Cancel); programs, installers, scripts, shortcuts, disk images and macro-enabled documents (docm, xlsm, pptm) are never opened, only extracted. On Windows, a file is first shown to your installed antivirus (Microsoft Defender or another) before it is opened; if it is flagged as malware, it is not written to disk or opened (this can be turned off in [Settings](#settings)). Disguising a name with trailing dots or spaces or direction-control characters does not get around this. Formats that can't be changed, such as rar or iso, open read-only. While you edit a file from a vault, an unencrypted copy sits in a temporary folder; it is deleted when you close the vault.
- **Keyboard:** Tab once to enter the list. ↑↓ move, →/← expand and collapse folders, Space ticks, Enter previews, Shift+Enter opens in the default app.
- **Leaving with unsaved edits:** if you go home, open another file or close the window while edited files have not been put back into the archive, you are asked first.
- **Preview:** click a file to see it at the top right without extracting.
  - Images (PNG, JPG, GIF, WebP, BMP, ICO, AVIF, SVG), text and code (first 256 KB), PDF, audio and video (formats your system can play).
  - Only that file is read into memory (up to 32 MB); nothing is written to disk. HTML is shown as text.
  - **Open with…** (Windows and macOS), above the preview, opens the file in a program you choose: Windows shows its "Open with" window, macOS lets you pick an application. The same rules as double-clicking apply (programs are never opened, risky types ask first), and edits can be put back into the archive.
- **Properties:** format, encryption, original size, compressed size (ratio), item count, signature, recovery record (**Add** / **Remove**), size saved by storing identical content once, and space that can be freed (Vault tools → Compact). A vault made with a key file opens with **Use a key file…**.
  - Signature states: verified / valid but from an unknown signer / does not match.
  - A zip's comment (description), if it has one.
  - **Checksums → Calculate…** computes SHA-256, SHA-1, MD5, CRC32 and BLAKE3 in one pass. Each value can be copied, and if you paste a checksum you were given it shows which one matches (or that none does). **Another file…** calculates them for any file. Large files show a progress bar and can be cancelled.
  - **List → Export as CSV…** saves the item list (path, folder or not, size, modified time in UTC, encrypted or not) as a CSV file that opens correctly in Excel.
- **Extract to:** by default the folder the archive is in (click **Change** to pick another). **New folder**:
  - **Automatic (recommended)** (default): if the archive holds just one folder, it is extracted as is; otherwise a folder named after the archive is created and everything goes inside. Existing names are never overwritten; a new name is used.
  - **Always**: always extracts into a folder named after the archive. If that folder exists, a new one such as `name (2)` is used.
  - **Never**: extracts straight into the chosen location.
  - Your choice is remembered.
- **File name characters:** if names in a ZIP look garbled, pick the language of the computer that made it (Korean, Japanese, Simplified or Traditional Chinese, Western European, Cyrillic). Only shown for ZIPs with non-English names. By default the app picks whichever of Korean, Japanese, Simplified Chinese or Traditional Chinese reads most naturally.
- **macOS extra files:** the `__MACOSX` folder and `._name` files that macOS adds to zip and tar archives are not extracted as files, so a zip made in Finder doesn't produce an extra folder. They still appear in the list and are extracted if you select them. On macOS their content is put back onto the extracted files as extended attributes, resource forks and Finder info.
- **Move the archive to the Trash after extracting everything** (off by default, and off again each time you open an archive): moved only when everything extracted without problems. It is not moved if files were skipped because of name clashes or if it is a split archive, and the option is not shown for vaults (.x9z).
- **File permissions (macOS and Linux):** extracted files follow your system's default permissions (umask), like `unzip` and `tar`: typically 0644, and 0755 for programs. While extracting, files wait in a private temporary folder.
- **Disguised names:** if an entry's name contains text-direction control characters (such as RLO) or other control characters, they are replaced with `_` when extracting, and hidden in the app's list.
- **If a file with the same name exists** (with Always or Never): **Ask** (default: before extracting, shows the clashing files and lets you choose **Replace**, **Skip** or **Keep both**), **Replace**, **Skip**, **Keep both** (`a (2).txt`).
- Click **Extract all** (or **Extract N selected**) to extract. If you chose Replace, a warning appears above the button. If anything dangerous is inside (paths escaping the folder, zip bombs, unsafe links), nothing is extracted and your computer is protected.

### Changing an archive

These are the buttons in the top bar. **Add** and **Delete** work on X9Z vaults and on **zip, 7z and tar (.gz, .bz2, .xz, .zst)**. The rest are for X9Z only.

- X9Z: existing data is not recompressed, and passwords and key slots stay as they are.
- zip, 7z, tar: these formats can't be changed in place, so the archive is extracted next to itself, recompressed and then swapped with the original. A password is reapplied. Archives holding items that can't be recreated are left untouched. Large archives need the matching time and free space.

| Button | What it does |
|---|---|
| **Add** | Adds files. If a folder (or a file inside it) is selected, they go **into that folder**. You can also drag files onto an open archive |
| **Delete** | Deletes the selected items. For X9Z, use **Compact** to free the space |
| **Vault tools → Sync** | Makes the vault match a folder you pick. First shows **which files will be added, updated or deleted**, and lets you keep files in the vault that were deleted from the folder. Files with the same size and time are not read again |
| **Vault tools → Compact** | Frees the space left by deleted items and shrinks the vault |
| **Vault tools → Change password** | Changes the vault password (the data is not re-encrypted, so it is quick) |
| **Verify** | Reads everything to the end and checks all data (works for zip, 7z and others too). The result is shown in a dialog |

If a damaged vault has a recovery record, opening or verifying it offers **Repair**. The original is left alone and a repaired copy is created next to it.

## Progress and queue

- The progress screen shows progress, the current file, throughput, speed and time left. **Cancel** stops the job.
- **Queue:** start another compress or extract while one is running and it waits in line.
  - Remove a waiting job with its X in the list below the progress.
  - Use ← at the top left to go to other screens; the job keeps running. A badge at the bottom right shows progress and the number queued; click it to return.
  - Vault Add, Delete, Sync, Compact, Verify and Repair are not queued. Wait for the running job to finish first.
- **Done screen:** size, item count and time taken, with **Show the file** (compress) or **Open folder** (extract; it opens ordinary folders in your file manager, while an app bundle such as `Evil.app` or a single extracted file is only shown in its parent folder, never launched), **Back to start** and **Close window**. It does not move on by itself. When several archives were extracted at once and some failed, the reason is shown for each one. If a job finishes while you are on another screen, you get a notification and a **Done · see the result** badge that opens the done screen.

## Settings

Click the gear at the top right. Settings have five tabs: General, Security, System integration, Updates and About. Arrow keys move between them, and the app reopens the tab you used last.

- **Save** applies both settings and menu changes. If you close Settings with changes you haven't saved, the app asks **Close without saving?**
- Point at the round question mark next to a name to see what it does. Click it to keep the help open; click again or press Esc to close it.

| Tab | Group | What's in it |
|---|---|---|
| **General** | Performance | Background mode. **Advanced settings** (collapsed): CPU usage (**Auto (leaves one core free)** (default) / All cores / percentage / thread count), memory limit (auto: 256 MB under 8 GB of RAM, otherwise 512 MB; or 256 MB–4 GB), **Also extract and store NTFS alternate data streams (7Z·RAR)** (Windows, off by default: restores `file:stream` data when extracting 7z or rar and stores it when creating 7z), **Scan files from an archive with your antivirus before opening them** (Windows, on by default), flush extracted files to disk before finishing (on by default), **Restore recommended values** |
| **General** | Display | Language (24 languages; starts with the system language, more can be added with a language file), appearance (Light (default) / Dark / Automatic (system setting); applies right away, including the task windows, message windows and title bar), motion (on / off; off stops screen transitions, the progress ring and window resize animations, as does the system's "Reduce motion") |
| **General** | Terminal | On macOS and AppImage, **Use x9z in the terminal** links the command-line tool |
| **Security** |  | Recovery record for new vaults (none by default), leaked password list (under **Advanced**; a Have I Been Pwned SHA-1 file, searched only on this computer) |
| **System integration** | Right-click menu | See [Right-click menu](#right-click-menu) below |
| **System integration** | File types | Choose which formats (ZIP, 7Z, RAR, EGG, ISO, DMG, WIM … more than 40) open with XEL9-Zip. The list has two groups, **Archive** and **Disk images and installer files**, and each box shows the real state on this computer. The first time the app starts, it takes only the formats that no program opens yet; formats that already open with another program are left alone and stay unchecked. Check a format and click **Apply** to make XEL9-Zip open it. **Archives only** selects just the archive formats. On macOS `.img` counts as DMG and is linked along with it; unlinking ISO and DMG hands them back to the disk image mounter. Uninstalling on Windows gives the formats back to the program that opened them before. The list also includes lzip (`.lz`, `.tlz`), lrzip (`.lrz`), LHA (`.lzh`, `.lha`) and WordPress backups (`.wpress`), and these files get their own icons. |
| **Updates** |  | Off by default. **Check for updates at startup**, **Check now** |
| **About** | About | Version, copyright, **Visit the website** (https://www.xel9.com), **Third-party licenses** (open-source packages and their licenses) |
| **About** | Help | Short answers about extracting, compressing, extracting only some files, forgotten passwords, damage protection data, the right-click menu and file types |

![Settings → System integration → File types: choose which formats open with XEL9-Zip](images/settings-file-types.png)

## Right-click menu

Right-click files in Explorer or Finder to extract or compress them directly. Manage it in Settings → **System integration**. The list shows a check box and a name for each entry; click the arrow on the right to open one and change its name, action or target, or delete it.

- For each entry, set on/off, its name, its action and what it shows for (archives / files / folders).
- Actions: Extract here, Extract to folder, Compress to ZIP now, Open compression settings, Compress to encrypted vault, Verify archive, Open with XEL9-Zip.
- Buttons: **Add item**, **Restore defaults**, **Remove menu**, **Apply menu**.
- The menu also appears on macOS installer packages (`.pkg`); file associations are unchanged.
- Extract, Verify and Open also show up for formats that are not in the file type list: arj, deb, rpm, split parts (`.001`) and virtual machine disks (vhd, vhdx, vmdk, vdi, qcow2). These formats are not associated with XEL9-Zip. The KDE (Dolphin) menu is unchanged.

| System | Where the menu appears |
|---|---|
| Windows | Under "Show more options" (Shift+F10). No administrator rights needed. With a **per-machine (administrator) install**, an **XEL9-Zip** submenu also appears in the first Windows 11 menu |
| macOS | Right-click in Finder → **XEL9-Zip** submenu (Finder extension; the entries you chose in Settings). **Services** also has **Compress with XEL9-Zip** and **Extract with XEL9-Zip**. If the extension is off, turn on XEL9-Zip in System Settings → General → Login Items & Extensions → Finder. The submenu now stays after the app updates itself |
| Linux | Dolphin (KDE) and Nemo. GNOME Files (Nautilus) is not supported |

Extracting, compressing and verifying from the right-click menu run in a small task window. It asks for a password when needed, and closes right away when everything finished without problems. It stays open only to show errors or warnings, with a result per file (✓ / ! / ✕). **Verify** always shows its result and then closes after 8 seconds (**Keep open** stops that). If you double-click a file that is not an archive (for example a `.bin` that holds something else), you get a short "Unsupported format" message instead of the app window.

**Folders you can't write to:** if you compress or extract in a protected folder (for example directly under `C:\`, Program Files, or a read-only disk), Windows asks for administrator permission (UAC) and, if you allow it, carries on in an administrator window. On macOS and Linux, and on read-only disks, a window asks you to choose another folder and the result goes there. Cancelling just ends quietly, without an error. If it still can't save, the message names the folder it couldn't save to.

Messages and confirmations from the main window (verification results, overwrite prompts and so on) appear in the same style of small window.

## If you receive a self-extracting .exe

An `.exe` made by XEL9-Zip opens an extraction window when double-clicked on Windows: choose where to extract, click **Extract**, enter the password, and wait for it to finish.

- It always extracts into a new folder named after the program, even if it holds only one file.
- Windows may warn about an "unknown publisher" the first time (each file carries its creator's vault, so it has no signature of its own).
- Only run files from people you trust. Sending the `.x9z` vault itself is safer.
- The XEL9-Zip app can open this `.exe` just like a vault.

## Finder preview (macOS)

Select an archive in Finder and press the space bar to see the list of files inside (ZIP, 7Z, RAR, TAR, TAR.GZ, TAR.BZ2; up to 500 lines). Vaults are encrypted, so only their size, number of keys, signature and recovery record are shown.

To turn it off, untick "Preview what is inside archives with the space bar in Finder" under Settings → File types. macOS's own preview comes back.

## Updates

See [Installation and Updates](Installation-and-Updates#updating). The app asks once, on its first launch (unless it was started to open a file), whether to turn on update checks. If you leave them off, it never connects to the internet.
