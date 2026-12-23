# Command-Line Guide

How to use `x9z`, the XEL9-Zip command-line tool. Run `x9z <command> --help` for every option of a command.

## Using x9z from an installed app

The installers include `x9z`.

| Install | How to use it |
|---|---|
| Windows installer | Added to PATH during install. Use `x9z` in a **newly opened** terminal |
| macOS `.app` | Settings → **Terminal** → **Use x9z in the terminal** (creates a link at `~/.local/bin/x9z`) |
| Linux deb / rpm | `/usr/bin/x9z`, ready to use |
| Linux AppImage | The same button in Settings, or call it directly: `XEL9-Z.AppImage --x9z list a.zip` |

You can also download the command-line tool on its own; see [Installation and Updates](Installation-and-Updates).

## Commands at a glance

| Command | What it does |
|---|---|
| `pack` | Compress and encrypt files and folders into a vault (`.x9z`) |
| `sfx` | Turn an existing vault, zip or 7z into a self-extracting Windows `.exe` |
| `unpack` | Extract a vault, or safely extract an ordinary archive (zip/7z/rar/alz/iso/cab/deb/rpm/tar…) |
| `list` | Show what is inside a vault or archive |
| `add` | Add files to a vault (nothing is recompressed, key slots are kept) |
| `sync` | Make a vault match a folder on disk (changes only) |
| `remove` | Delete items from a vault |
| `compact` | Reclaim space used by deleted or replaced data |
| `compress` | Create an ordinary archive for other programs (zip, 7z, tar family, iso, egg, lzh, zpaq, wim, br, lz, and aar/dmg on macOS) |
| `encrypt` / `decrypt` | Encrypt / decrypt a single file |
| `verify` | Read to the end and verify (byte-level authentication for vaults; CRC, AES tags and digests for ordinary archives). Several files give a table of results |
| `hash` | BLAKE3 (default), SHA-256, SHA-1, SHA-512, SHA3-256, MD5, XXH64, CRC32 or CRC64; `--check` checks a checksum list |
| `info` | Show the vault header (no password needed) |
| `repair` | Repair a damaged vault from its recovery record (no password needed) |
| `recovery` | Add, remove or rebuild a vault's recovery record (no password needed) |
| `wipe` | Securely delete files and folders (best effort) |
| `keygen` | Create an identity (`name.x9id` secret key + `name.x9pub` public key) |
| `passwd` | Change the password (data is not re-encrypted) |
| `rekey` | Add or remove passwords, key files and recipients |
| `trust` | Manage trusted signers |
| `config` | View and change settings (cpu, background, memory, sync, breach-list, recovery) |
| `version` | Print the version |

Options available on every command:

- `--cpu <all|N%|N>`: CPU for this job (all cores, N% of cores, or a thread count)
- `--background`: run at low priority
- `--allow-weak-password`: accept a password the strength check rejects (not recommended)
- `--decoder-memory <SIZE>`: how much memory a 7z or rar decoder may use for its dictionary, e.g. `4G` (default 2G, like 7-Zip's `-smemx`). Archives that need more are refused with a hint to use this option

## Creating and extracting vaults

```bash
x9z pack ./docs -o docs.x9z          # asks for a password (not shown as you type)
x9z info docs.x9z                    # check the header without a password
x9z list docs.x9z
x9z unpack docs.x9z -d ./restored
x9z unpack docs.x9z -d ./one --only docs/report.pdf   # just one file (only the needed blocks are decrypted)
x9z encrypt secret.pdf               # one file → secret.pdf.x9z
x9z pack ./photos -o p.x9z -k ~/usb/recovery.key     # password + key file
x9z pack ./photos -o p.x9z -l 0      # level 0 = auto
x9z pack ./photos -o photos.x9z --split 4g           # photos.x9z.001, .002 … (for FAT32 USB drives)
x9z pack ./docs -o docs.x9z --password-stdin < pw.txt   # scripts: read secrets from stdin, one per line
```

## Recovery record (damage protection)

Reed-Solomon parity added to the end of a vault lets it be repaired when part of it is damaged, for example by bad disk sectors. Vaults with a recovery record can't be opened by very old XEL9-Zip versions (removing the record makes them open again).

```bash
x9z pack ./photos -o p.x9z --recovery 5%       # repairs contiguous damage of up to about 5%
x9z repair p.x9z                               # → p.repaired.x9z (--in-place replaces the original)
x9z recovery add docs.x9z --percent 3%         # add one later
x9z recovery remove docs.x9z                   # remove it (the vault becomes byte-identical to before)
x9z config set recovery 5%                     # default for new vaults
```

`x9z info` and `x9z verify` show the recovery record status, and if opening a damaged vault fails you are pointed to `x9z repair`.

## Self-extracting executables

Creates an `.exe` that can be extracted with a double-click on a Windows PC without XEL9-Zip (Windows x64). Works with password vaults, zip and 7z.

```bash
x9z pack ./photos -o photos.x9z --sfx          # → photos.exe
x9z sfx docs.x9z                               # existing vault → docs.exe
x9z compress ./site -o site.zip --sfx          # self-extracting zip (7z works too)
x9z sfx site.7z                                # existing zip or 7z → site.exe
```

Self-extracting zip and 7z files use the same safety rules as vaults (always a new folder, unsafe paths and zip bombs blocked, nothing kept unless everything succeeds) and ask for the password if there is one. A self-extracting zip still opens as a zip in programs such as 7-Zip and unzip. `--sfx` can't be combined with `--split`.

A self-extracting program always extracts into a new folder named after the program, even if the vault holds only one file.

Unattended use on the receiving side: `photos.exe -o D:\out -p -y` (`-p` reads the password from standard input; `--list` and `--verify` work too). `x9z` and the app open and extract this `.exe` like a vault.

## Changing a vault

Existing data is not recompressed, and duplicates are stored once. Password, key file and recipient slots all stay as they are.

```bash
x9z add docs.x9z ./new-files         # add (use --replace if the item exists)
x9z remove docs.x9z docs/old.pdf     # delete
x9z compact docs.x9z                 # reclaim space from deleted or replaced data
x9z sync docs.x9z ./docs             # like a backup: add new files, update changed ones, remove deleted ones
x9z sync docs.x9z ./docs --dry-run   # only show what would change (+ add, ~ update, - delete); the vault is untouched
x9z sync docs.x9z ./docs --keep-removed   # keep files in the vault that were deleted from the folder
```

## Passwords and keys

Only the header changes; the data is not re-encrypted.

```bash
x9z passwd docs.x9z
x9z rekey docs.x9z --to carol.x9pub              # add a recipient
x9z rekey docs.x9z --add-keyfile usb/recovery.key
x9z rekey docs.x9z --remove 1                    # see slot numbers with x9z info
```

Password checks:

- For every new password, the time to crack is estimated from the vault's actual Argon2 cost.
- Leaked passwords and passwords that would fall within a day are rejected.
- Weak passwords only get a warning.

To use a leaked password list (Have I Been Pwned, offline file):

```bash
x9z config set breach-list ~/pwned-passwords-sha1-ordered-by-hash.txt
```

## Signatures and sending to someone by public key

```bash
x9z keygen -o alice                               # alice.x9id (secret) + alice.x9pub (to share)
x9z pack ./report -o r.x9z --sign alice.x9id
x9z verify r.x9z --signature-only --signer alice.x9pub
x9z unpack r.x9z -d ./out --signer alice.x9pub    # refuses anything not signed by alice

x9z trust add alice.x9pub --name "Alice"          # add to the trusted signers
x9z unpack r.x9z -d ./out --require-trusted       # refuses signers not on the list
x9z trust revoke x9:3ce4-e1ca-be89-c72c --name "lost laptop"   # revoked keys are always refused

# for one person, without sharing a password
x9z pack ./contract -o c.x9z --to bob.x9pub --no-password --sign alice.x9id
x9z unpack c.x9z -d ./out -i bob.x9id --signer alice.x9pub
```

## Ordinary archives

### Creating

```bash
x9z compress ./site -o site.zip
x9z compress ./logs -o logs.tar.zst -l 9
x9z compress ./data -o data.7z --password        # 7z AES-256 (weaker than a vault)
x9z compress ./iso -o iso.7z --split 700m        # iso.7z.001 … (also opens in 7-Zip)
x9z compress ./src -o src.zip --zip-method zstd  # smaller and faster (needs 7-Zip 24+, bsdtar or Python 3.14+)
x9z compress ./big -o big.zip --split 700m --split-style zip   # big.z01 … big.zip (WinZip / Info-ZIP style)
x9z compress ./disc -o disc.iso --label MYDISC   # ISO 9660 + Joliet + Rock Ridge + UDF
x9z compress ./win -o win.iso --boot auto        # bootable ISO: uses the boot files found in the folder (or --boot PATH, --boot-efi PATH; --udf on|off overrides the automatic choice)
x9z compress ./logs -o logs.tar.lz4              # tar.lz4
x9z compress a.txt --format gz                   # one file without tar: a.txt.gz (gz, bz2, xz, zst, lz4, br, lz)
x9z compress big.log --format br                # Brotli → big.log.br (lz is lzip; folders and several files: tar.br, tar.lz)
x9z compress ./docs -o docs.egg                 # ALZip egg (stored or deflate, no password)
x9z compress ./docs -o docs.lzh                 # LZH (-lh5-); files of 4 GiB or more can't be stored
x9z compress ./backup -o backup.zpaq            # ZPAQ: no compression, identical chunks stored once
x9z compress ./win -o win.wim                   # WIM: one uncompressed image, identical files stored once
x9z compress ./app -o app.aar                   # macOS only: Apple Archive (via aa); .dmg via hdiutil
x9z compress a b.txt --each                     # one archive per item: a.zip, b.zip (not with -o)
x9z compress ./site -o site.zip --comment "Read me"   # zip comment (shown by x9z list)
x9z compress ./proj -o proj.zip --mac-metadata  # macOS: keep extended attributes, resource forks, ACLs (zip, tar)
x9z compress ./data -o data.7z --ntfs-streams   # Windows: also store NTFS alternate data streams (7z)
```

The format follows the output file's extension, or set it with `--format`: `zip`, `7z`, `tar`, `tar.gz`, `tar.bz2`, `tar.xz`, `tar.zst`, `tar.lz4`, `tar.br`, `tar.lz`, `gz`, `bz2`, `xz`, `zst`, `lz4`, `br`, `lz`, `iso`, `egg`, `lzh`, `zpaq`, `wim`, `aar`, `dmg`. egg, lzh, zpaq, wim, aar and dmg can't have a password, and aar and dmg can only be made on macOS.

`-l` / `--level` takes 0-9 (default 6); higher is smaller and slower. 0 stores without compressing in zip, gz and tar.gz, and is the fastest setting in formats with no store mode (7z, xz, zstd, bz2). tar, iso and lz4 ignore it. For zip and gz, `-l8` is about twice as fast as `-l9` (the smallest) and about 1.3% larger.

### Extracting safely

Ordinary archives are extracted with the same safety rules as vaults.

```bash
x9z list   download.zip
x9z unpack download.tar.gz -d ./out
x9z unpack shared.rar -d ./out                   # asks for a password only if it is encrypted
x9z unpack movie.z02 -d ./out                    # for split archives, name any piece
x9z unpack untrusted.zip -d ./out --skip-unsafe  # skip only unsafe entries such as "../" and report them
x9z unpack archive.zip -d . --smart              # one top-level item: as is; several: into a new folder
x9z verify download.zip                          # read to the end (fails if any file can't be extracted)
x9z verify a.zip b.7z c.rar                      # several files: checked one by one, then a table; non-zero exit if any fails
x9z hash big.iso                                 # BLAKE3 (-a sha256 for SHA-256)
x9z hash -a md5 big.iso                          # also sha1, sha512, sha3-256, md5, xxh64, crc32, crc64
x9z hash --check SHA256SUMS                      # check files against a sha256sum-style list (algorithm from the list's name or -a)
x9z unpack mac.zip -d ./out --keep-mac-metadata  # also extract __MACOSX/ and ._name files as files
x9z unpack data.7z -d ./out --ntfs-streams       # Windows: restore NTFS alternate data streams from a 7z
```

- The `__MACOSX` folder and `._name` files that macOS adds to zip and tar archives are not extracted as files by default (they still appear in the list, and can be extracted by name). On macOS their content is restored onto the extracted files as extended attributes, resource forks and Finder info. Use `--keep-mac-metadata` to extract them as files.
- `x9z list` shows a zip's comment (`comment` in `--json` output).
- Without `--ntfs-streams`, or on other systems, `file:stream` entries are skipped as special entries. Streams in RAR and WIM archives are listed only.
- Progress is not drawn when standard error is not a terminal (a pipe or log file). The summary line and `--json` output are unchanged.
- On macOS and Linux, extracted files follow your umask like `unzip` and `tar` (typically 0644, and 0755 for programs). setuid, setgid and sticky bits are never set.
- Entry names containing text-direction control characters (such as RLO) or C1 control characters are extracted with those characters replaced by `_`.
- A zip with several entries of the same name lists all of them; extracting follows the same rules as for an existing file.
- Links in RAR archives follow the same rules as in tar and zip: a link pointing outside the target folder is never created, and symbolic links in RAR 4 and older are skipped.

## Performance settings

These use the same settings file as the app.

```bash
x9z config set cpu 50%            # use 50% of cores (all | N% | thread count)
x9z config set background on      # low priority
x9z pack ./big -o big.x9z --cpu all   # all cores for this job only
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid arguments or usage |
| 2 | I/O error |
| 3 | Crypto error |
| 4 | Wrong password or key, or the data was tampered with |
| 5 | Unsupported format |
| 6 | Corrupted data |
| 7 | Unsafe path |
| 8 | Safety limit exceeded |
| 9 | Cancelled |
| 10 | Not implemented |
| 11 | Backend unavailable |
| 12 | Out of memory |
