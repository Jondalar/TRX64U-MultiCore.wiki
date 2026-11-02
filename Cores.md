# Every core: what it is, how it is built, where it stands

One table for all machines. State of 2026-11-02 on `main`; the tester release [`t164-c83a83c2`](https://github.com/Jondalar/TRX64U-MultiCore/releases/tag/trx64mc-t164-c83a83c2) (16 cores: 14 machines plus `trx64u.cor` and `trx64g.cor`; the Commodore 128 is withheld) is older than `main` and lacks the fixes marked "main" below. State of 2026-11-02 (VERSION 0.2.0, main after the merge of T164). Sources of the figures: the pipeline's reports (LUT and block-RAM tiles of the partial builds, runs 955, 958, 1104; the flat builds of the Amiga 1200, run 162, and the C128, run 180), the state column from `TODO.md`, the task files and the board sessions of 2026-11-01 and 2026-11-02 (package `t164-c83a83c2`). Each core's `core.toml` is the source of truth for id, version and sources. Every core uses the one generic core application.

## Machines and cores

- **DFX:** a partial bitstream in `pb_l2`, swapped under the running host (`.cor`).
- **large:** a full bitstream of the whole FPGA, started by IPROG (large `.cor`).
- **build only:** routed with the host, never shipped.
- **external .cfw:** full firmware from outside, started from a `.cfw`.
- **planned:** on the list, not built.

"Board" states what was run on the board; "built" means CI built it and no board run is recorded. Percentages are of the 13,600 LUT of `pb_l2`. "In progress" marks work that is not merged yet.

| Machine | Directory | Kind | Upstream | Task | Size | State | Open |
|---|---|---|---|---|---|---|---|
| VIC-20 | vc20 | DFX | VIC20Nano | T83 | 5,470 LUT · 40 % · 18.5 tiles | Board 2026-11-01: runs (picture, sound, .d64 with autostart) | start click |
| Atari 800 XL | atari800 | DFX | MiSTer Atari800 | T88, T108 | 7,073 · 52 % · 29.5 | Board 2026-11-01: runs. Cartridge and .xex seen (2026-10-28) | recheck of the app stop of 2026-10-23 |
| Apple IIe | apple2 | DFX | NanoApple2 | T89 | 4,684 · 34 % · 36 | Done (2026-10-30): .dsk/.nib/WOZ, Wasteland saves, ProDOS 2.4 from the hard disk. Board 2026-11-01: runs | - |
| DDT Mandelbrot | ddt_mandel | DFX | DDT demo (mandelbrUlt) | T168 | 4,912 (run 1104; 6 engines now) | Board 2026-10-31 and 2026-11-01: runs, picture over the host's HDMI | - |
| DDT Look Ma, No VIC | ddt_novic | DFX | DDT demo (look_ma_no_vic) | T168 | - | Board 2026-11-01: 800 × 600 picture OK | core-app menu was cut at the right edge: compact layout built (T164 D10a), board test open |
| C16 / Plus-4 | c264 | large | C16Nano | T90 | 5,292 LUT · 43 tiles (partial build) | Large since 2026-11-01 (43 tiles, pb_l2 has 40). Board 2026-11-01: runs | - |
| ZX Spectrum 48K / 128K | zx | large | ZX-Spectrum_MiSTer | T91, T119 | 5,411 · 42 tiles (partial build) | Large since 2026-11-01 (42 tiles). 48K black: the ULA's HBlank never rises after the model switch (JTAG read 2026-11-02; the core runs, frames and Z80 PC move). Cause: the blanking was lost in Vivado's synthesis of the ULA (found by a netlist simulation). 128K: picture shown | fix of the 48K picture (T119 5.15, branch `t164-zx48e`, not merged) |
| Amstrad CPC | cpc | large | Amstrad_MiSTer | T92 | 7,032 · 46.5 tiles (partial build) | Large since 2026-11-01 (46.5 tiles). Board 2026-11-02: `CAT` works, a game starts with sound (GitHub issue 17). The row `LED Load Indicator` is in the core since 2026-11-02 | floppy LED, board check (T159); tape |
| ZX Spectrum Next | zxnext | large | ZX Spectrum Next FPGA source (GPL v3) | T116 | 11,352 · 30 tiles (partial build) | Large since 2026-10-28 (did not route in layer 2). Board 2026-10-28: games, demos. Board 2026-11-02: a 2 GiB image with an older `TBBLUE.FW` stops with "wrong board revision" at the default issue 5 | board test of `Auto`, the new default: the issue is read from the image's `TBBLUE.FW` (T116 D11, merged into `main` 2026-11-02) |
| Amiga 500 | amiga | large | NanoMig / Minimig (LGPL v3) | T85 | 14,298 · 18 tiles (partial build) | Large since 2026-11-01 (more LUT than pb_l2). Board 2026-11-01: runs; the case floppy LED stayed dark. The settings row `LED Load Indicator` is in the core since the board test of 2026-11-02 | floppy LED, board check (T159) |
| NES | nes | large | NES_MiSTer (GPL v3) | T95 | 13,181 · 11 tiles (partial build) | Large since 2026-11-01, console build without Ethernet. Board 2026-11-01: runs. Board 2026-11-02: USB pad OK | real pad's HID dump (T156) |
| Super Nintendo | snes | large | MiSTer SNES (snestang Verilog) | T142 | console build, no Ethernet | Board 2026-10-31: Donkey Kong Country keys fixed. Board 2026-11-01: runs, no sound. Board 2026-11-02: sound correct (BRR sign), USB pad OK | menu verdict text; load progress |
| Neo Geo | neogeo | large | MiSTer NeoGeo | T143 | console build, no Ethernet | Board 2026-10-31: plays, speed and sound fine. Board 2026-11-02: USB pad OK, the map by position | sprite stripes (1 column in 8, fixed in the bench, board check); load progress |
| Amiga 1200 (AGA) | amiga1200 | large | NanoMig / Minimig-AGA, TG68K 68020 | T97 | Flat: routed, WNS +0.111 ns, run 162 | Runs AmigaVision with sound; full AGA colour passed (T136). Board 2026-11-02: runs on the host copy (WP18), package `t164-c83a83c2` OK | floppy LED (works, board 2026-10-31); compact layout |
| Commodore 128 | c128 | large | own, with C64U chip copies | T113 | Flat: about 87 % of the device's LUT, WNS +0.044 ns (run 180) | Board 2026-10-26: picture and sound in C128 and C64 mode. Board 2026-11-01: no signal. Board 2026-11-02: black picture with `t164-c83a83c2`. Cause: the DDR2 side of the core (`c128_ddrx`) dropped the first sweep request that came in the DDR2 reset, so the VIC never started. Fixed on `main` (bench with a control that fails on the old behaviour). Not in the tester release | board retest |
| C64 Reference | c64ref | build only | copy of the C64U machine | T115 | 9,212 · 67.7 % · 27 (run 1122) | The host is routed with it | - |
| Null core | null | build only | own | T123 | tiny | In the flash image with the host (`null_full.bit`); no machine | - |

The ten large cores each carry a copy of the host files in `cores/<id>/mono/host/`. The figures of the partial builds are those of the runs 955, 958 and 1104 against earlier hosts; the cores that left `pb_l2` have no partial build any more ([Floorplan](Floorplan)).

## The C64 comes as full firmware

| Firmware | File | From | State |
|---|---|---|---|
| Ultimate firmware 3.15 | .cfw | the vendor's release | Board: starts from the host with the picture whole, 10 of 10 starts (S9, 2026-10-25) |
| Commodore C64 Ultimate 1.1.0 | .cfw (built from its .ue2) | Commodore's release | Board 2026-10-26: started from the host; from it the MultiCore host was installed with the `.ue2` (that firmware takes no `.cfw`). The updater needs a USB stick for its backup (T132). The host update of 2026-11-01 went in as a `.txu` (T152) |
| TRX64-Ultimate | .cfw | own repository, TRX64-Ultimate | Release candidate 1 started on the board (2026-10-21). In the bundle as the large cores `trx64u.cor` (our application) and `trx64g.cor` (the Ultimate application); no result of 2026-11-01 recorded |

## Planned machines

| Machine | Kind | Task | State |
|---|---|---|---|
| Port Diagnostics (`diag`) | large, experimental, no machine | T175 | specified 2026-11-02, all questions answered; gateware and core application built and merged into `main` (benches and app tests pass, render check done); Vivado run and board steps open. Measures the joystick and paddle ports from TOML tests and writes the result to the SD card |
| Game Boy / Game Boy Color | not decided | T173 | candidate MiSTer Gameboy, licence not checked |
| Acorn Archimedes | not decided | T165 | source and licence not chosen |
| Atari ST | not decided | T130 | candidate MiSTeryNano has no licence file |
| BBC Micro | not decided | T125 | source and licence not chosen |
| Commodore PET | not decided | T126 | source and licence not chosen |

