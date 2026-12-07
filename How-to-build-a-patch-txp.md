# How to build a patch (.txp)

This page is for an author who changes the application of a vendor firmware and wants MultiCore users to start it. It is read off the code on `integration` (2026-12-07): [`tools/txp_pack.py`](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/tools/txp_pack.py), `host/app/lib/txp.*` and `host/app/lib/host_core_txp.*`. The design and its decisions are in the spec [T271](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/done/T271-txp-app-patch.md). Where the spec and the code differ, this page follows the code.

## 1. What a .txp is

A `.txp` is an application patch without a bitstream. It carries the patched application of a vendor firmware (the RISC-V program, for example of the C64 Ultimate 1.2.1). It does not carry the bitstream. It names the bitstream it runs on by SHA-256.

The host takes that bitstream from a boot menu entry the user already has: a vendor `.ue2` or `.cfw`, or a large `.cor`. An entry fits when the SHA-256 of its bitstream is one of the hashes in the patch.

In the host menu the patch appears in the Config menu of every fitting entry, next to its configs. The user starts the entry with the patch or without it. A `.txp` never starts on its own and has no boot menu entry of its own. The patch runs from RAM only. The host writes nothing to the flash application slot and nothing to the ESP32.

## 2. What you need

- **The application image.** The `.app` form of the application, without its 12-byte header. The packer refuses an image that still has the header (`{0x30000, length, 0x30000}` in front). The image must be linked for 0x30000, and it holds 1 byte to 4 MiB.
- **The bitstream file or files.** The full `.bit` of the vendor firmware, header included, one per FPGA (at most 4). The packer takes the IDCODE from the bitstream and the SHA-256 over the whole file. A partial bitstream is refused.
- **The names.** Patch name, patch version, author, and the vendor firmware it is built on (product and version, for example `C64 Ultimate` and `1.2.1`).
- **The ESP32 version** the application needs, as `<major>.<minor>` (for example `1.14`). An optional `V` or `v` in front is accepted.
- **Python 3.** The packer uses only the standard library and the files `cor_pack.py`, `descrec.py` and `libtab.py` next to it in `tools/`. Take the whole `tools/` folder. It was run here with Python 3.12; a lowest version is not stated in the code.

How you build the patched application is outside this page. The packer starts from the finished image.

## 3. Step by step

1. Build the application image and strip the 12-byte header if your build has it.
2. Get the vendor's `.bit` file or files. Pack the file exactly as the vendor ships it: a changed byte is another hash and the patch fits no entry.
3. Run the packer:

```
python3 tools/txp_pack.py pack -o prkl.txp \
    --name prkl --version 1.2.1s2p19 --author someone \
    --base-product "C64 Ultimate" --base-version 1.2.1 \
    --bit u64e2_50t.bit --bit u64e2_100t.bit \
    --app app.bin --esp-version 1.14 --esp-tested 1.14 --app-commit 7a056bf3
```

| Option | Required | Meaning |
|---|---|---|
| `-o`, `--out` | yes | the file to write |
| `--name`, `--version`, `--author` | yes | shown in the Config menu as name and version |
| `--base-product`, `--base-version` | yes | the vendor firmware; the host names it when no entry fits |
| `--bit FILE` | at least one | a full `.bit`; repeat once per FPGA |
| `--app FILE` | yes | the application image without its header |
| `--esp-version` | yes | the ESP32 version the application needs |
| `--esp-tested` | no | the version it was tested with; default: the value of `--esp-version` |
| `--app-commit` | no | the commit the application was built from |

On success the packer prints the file name and its size, and exits 0:

```
prkl.txp: 75019 bytes
```

It checks its own output with the same parser as `check` before it writes. On an error it prints `txp_pack: <reason>` to stderr and exits 1. Nothing is written then.

4. Check a file:

```
python3 tools/txp_pack.py check prkl.txp
```

`check` prints the manifest as JSON with sorted keys and exits 0 when the file is intact. For a broken file it prints the reason and exits 1, for example `txp_pack: not a TRX64 app patch (magic)`.

An example of the whole chain with test data is `tests/hostapp/mktxptest.py`. It builds good and damaged patches with `tools/txp_pack.py`.

## 4. The file format

All numbers are little endian. The container is the `.cor` container.

| Offset | Size | Field |
|---|---|---|
| 0 | 8 | magic `TRXTXP01` |
| 8 | 4 | length of everything after this header (file size minus 12) |
| 12 | 4 | record 1 type: `1` (manifest) |
| 16 | 4 | record 1 length `M` (1 to 4096) |
| 20 | `M` | manifest: JSON object |
| 20+`M` | 4 | record 2 type: `3` (application) |
| 24+`M` | 4 | record 2 length `A` (1 to 4194304) |
| 28+`M` | `A` | application image, without the 12-byte header |

Each record is once, in this order. Nothing lies before, between or behind the two records.

The manifest keys:

| Key | Type | Meaning |
|---|---|---|
| `format` | number | `1`. The host refuses any other value. |
| `name`, `version` | text | the patch, as the Config menu shows it |
| `author` | text, optional on the host | the packer requires it |
| `base` | object | `product` and `version` (text): the vendor firmware |
| `bits` | list, 1 to 4 | one object per FPGA: `idcode` (8 lower-case hex digits, no prefix), `sha256` (64 lower-case hex digits, of the whole `.bit` file) |
| `app_size` | number | `A`, the application record's length |
| `app_sha256` | 64 lower-case hex digits | SHA-256 of exactly the application record |
| `app_load`, `app_entry` | number | both `196608` (0x30000) |
| `esp_version` | text | `<major>.<minor>`, the ESP32 firmware the application needs |
| `esp_tested` | text, optional | shown in the question, never compared |
| `app_commit` | text, optional | the commit the application was built from; the host reads it and checks it as a text |

A text is 1 to 63 printable ASCII characters (0x20 to 0x7E). The packer writes compact JSON with sorted keys. The host reads any valid JSON in any key order and does not check the order. The host refuses a key that occurs twice, a `\u` escape and any non-ASCII character in a text. The manifest holds at most 40 values in all, and the host reads it only up to 4096 bytes.

The host fits an entry by the SHA-256 alone. It reads `idcode` and shows nothing from it. The manifest has no checksum of its own. A damaged application fails `app_sha256`. A damaged `bits` entry fits no entry.

What the host checks when it reads a file (`txp_probe`, then `txp_verify_app`):

1. The file is at least 12 bytes and starts with `TRXTXP01`.
2. The length field equals the file size minus 12.
3. Record 1 has type 1 and a length from 1 to 4096. Record 2 has type 3. The two records fill the file exactly.
4. The manifest is a JSON object. `format` is 1. All required texts are 1 to 63 printable ASCII characters. `esp_version` is `<major>.<minor>`.
5. `bits` holds 1 to 4 entries, each with a valid `idcode` and `sha256`.
6. `app_load` and `app_entry` are 0x30000. `app_size` equals the application record's length, which is 1 to 4 MiB.
7. The SHA-256 of the application record equals `app_sha256`. The host computes this when it registers the file and again before a start.

## 5. Install

1. Copy the `.txp` to the SD card.
2. Open the file browser (F3), select the file and press **P** (register patch). The host checks the file and the application hash, copies it to `/SD/patches/` and reads the copy back. The folder is made if it is missing.
3. The host reports which boot menu entries offer the patch, or the firmware it needs when none does. The patch is registered in both cases.
4. Open the Config menu of a fitting entry: select its row in the boot menu and press **RIGHT**. The patch is listed by name and version next to the configs, with the badge `Patch`.
5. Select the patch row and press **RETURN**. The entry starts with the patch. RETURN on the boot menu row starts the entry plain.
6. Press **A** on the patch row to make it the entry's auto config. The countdown and the direct boot then start the patch, and RETURN on the row still starts the entry plain.

A patch row has no rename and no delete. To remove a patch, delete its file in `/SD/patches/` with the file browser. The entry's default is cleared then, and the entry starts plain.

The entry must be a full firmware: a `.ue2`, a `.cfw` or a large `.cor`, added to the boot menu. For a `.ue2` or `.cfw` the host uses the bitstream hash it stored when the entry was added. When the file changed since, the row is greyed with `changed: press R`, and R on the entry hashes it again.

If the module's ESP32 firmware is older than `esp_version`, or its version cannot be read, the host asks once before the start (see 6). The host reads the module's version and writes nothing to it.

## 6. Limits and errors

Limits:

- A patch file name has at most 31 characters, plain ASCII, none of `/ \ : * ? " < > |`, no leading dot, no trailing space. The name is stored as `@<file>` in the entry's default config.
- The host lists at most 16 registered patches and 8 patch rows per entry. A file in `/SD/patches/` that does not parse is not listed and gives no message.
- The application is at most 4 MiB.
- The patch starts a full firmware only. It cannot start an entry that is not one.

Messages when registering (file browser, P). These are the strings of the code:

| Message | Cause |
|---|---|
| `Cannot register: no SD card. The patches are kept on it.` | `/SD` is not a folder |
| `Cannot register: name over 31 characters. Rename it.` | the file name is too long |
| `Cannot register: plain ASCII, no special characters. Rename it.` | the file name fails the config name rule |
| `Cannot register: the patch file is damaged. Copy it again.` | the application's SHA-256 differs from `app_sha256` |
| `Cannot register: <reason>.` | any other check of section 4; the reasons are in the next table |
| `Cannot register: the folder /SD/patches could not be made on the card.` | the folder is missing and could not be made |
| `<name> <version> is already registered. Replace? Y/N` | a file of that name is in `/SD/patches/`; Y or RETURN replaces it |
| `Already registered` | the file already is the one in `/SD/patches/` |
| `Registered: <name> <version>. It is offered by: <entries>.` | success |
| `Registered: <name> <version>. Needs <base product> <base version>.` | success, no entry fits yet |

Reasons the reader gives (`txp_result_str`):

| Check | Reason |
|---|---|
| cannot read the file | `cannot read the patch file` |
| magic | `not an app patch (.txp)` |
| length fields, record sizes | `the patch file is cut short or its length fields are wrong` |
| record types or order | `the patch file does not hold exactly its manifest and its application` |
| JSON, a missing or malformed field | `the patch's manifest is damaged or lacks a field` |
| `format` is not 1 | `a patch format this host does not know` |
| no `bits` entry | `the patch names no bitstream` |
| `app_load` or `app_entry` is not 0x30000 | `the patch's application is not linked for 0x30000` |
| `app_size` differs from the record, or the record is empty or over 4 MiB | `the patch's application size does not match its record` |
| `esp_version` is not `<major>.<minor>` | `the patch's ESP32 version is not <major>.<minor>` |
| application hash | `SHA-256 mismatch: the patch file is damaged` |

Messages when starting (a file damaged or changed after it was registered):

| Message | Cause |
|---|---|
| `a patch starts a full firmware only` | the entry is not a full firmware |
| `the patch <file> is not in /SD/patches any more` | the file is gone |
| `<file>: <reason>` | the file fails a check of the table above |
| `the firmware's bitstream could not be read to compare it with the patch` | the entry's bitstream cannot be hashed |
| `<name> <version> needs <base product> <base version>: this firmware is another one` | the entry's bitstream is in none of `bits` |

In the Config menu a patch row that no longer fits shows `needs <base product> <base version>` or `changed: press R` instead of the badge. It is greyed, and it can neither start nor be made the auto config. It stays listed only while it is the entry's default. A default that is gone or does not fit starts the entry plain.

The ESP32 question. The host asks it when the module's version is older than `esp_version` or could not be read. The page reads:

```
Boot anyway?
<name> <version> needs ESP32 firmware <esp_version> or newer.
The module has <major>.<minor>.          (or: The module's version could not be read.)
The author tested it with <esp_tested>.
The host changes nothing on the module.
Y boots the patch anyway    N goes back to the menu
```

Y starts the patch and the host remembers the pair (patch application hash, module version) in `/Flash/trx/txp.cfg`. The same pair then boots without a question from every start path. When the version could not be read, a Y is remembered for the patch as such. N starts nothing and remembers nothing, so the next start asks again.

## 7. Not built or not proven

- On the board (2026-12-07) a real patch registers, starts from the Config menu, starts as the auto config from the countdown, and the ESP32 question works.
- The packer does not build the application and does not extract the `.bit` files from a vendor firmware. You supply both.
