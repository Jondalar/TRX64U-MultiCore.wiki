# Cores

The cores are in four groups. The group tells who looks after a core.

Per core: **Download** is its file in the [latest release](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest) (a release candidate is on the [Releases](https://github.com/Jondalar/TRX64U-MultiCore/releases) page, not here). **Docs** is its section of the manual, chapter 11: the ROMs, the media and the keys. **Source** is where it is built.

## Cores owned by TRX64

| Core | Download | Docs | Source |
|---|---|---|---|
| Host: the boot menu, it starts all other cores | the update file `trx64host_update_<version>.txu` in the [latest release](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest) | [manual, boot menu](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/04-boot-menu.md) | [host](https://github.com/Jondalar/TRX64U-MultiCore/tree/main/host) |
| TRX64U: the C64 with the TRX64 menu | [trx64u.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/trx64u.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#112-trx64-c64) | [TRX64-Ultimate](https://github.com/Jondalar/TRX64-Ultimate) |
| TRX64 Kawari: the C64 with the VIC-II Kawari | [trx64uk.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/trx64uk.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#112-trx64-c64) | [TRX64-Ultimate-Kawari](https://github.com/Jondalar/TRX64-Ultimate-Kawari) |

More TRX64 cores will come into this group.

## Cores managed in this project

The Commodore cores and the Amiga cores. This project builds them and looks after them.

| Machine | Core | Download | Docs | Source |
|---|---|---|---|---|
| Commodore VIC-20 | `vc20` | [vc20.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/vc20.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#114-vic-20) | [source](https://github.com/trx64-mc/vc20) |
| Commodore PET | `pet` | [pet.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/pet.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1119-commodore-pet) | [source](https://github.com/trx64-mc/pet) |
| Commodore 16 / Plus/4 | `c264` | [c264.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/c264.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#115-commodore-264-c16-plus4) | [source](https://github.com/trx64-mc/c264) |
| Commodore 128 | `c128` | [c128.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/c128.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1114-commodore-128) | [source](https://github.com/trx64-mc/c128) |
| C64 with SuperCPU | `c64scpu` | [c64scpu.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/c64scpu.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1120-c64-with-supercpu) | [source](https://github.com/trx64-mc/c64scpu) |
| Amiga 500 (OCS/ECS, 68000) | `amiga` | [amiga.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/amiga.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#116-amiga-ocsecs-68000) | [source](https://github.com/trx64-mc/amiga) |
| Amiga 1200 (AGA, 68020) | `amiga1200` | [amiga1200.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/amiga1200.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#117-amiga-1200-aga-68020) | [source](https://github.com/trx64-mc/amiga) |

## Community-managed cores

Their authors build them and look after them, outside this project. F5 Download installs the cores that are in the [core registry](https://github.com/trx64-mc/registry). Docs: the README of the author's repository.

| Core | Author | Download | Docs and source | State |
|---|---|---|---|---|
| Commander X16 | [OldMan2525](https://github.com/OldMan2525) | [x16.core](https://github.com/OldMan2525/x16-trx64u/releases/latest/download/x16.cor) | [docs+source](https://github.com/OldMan2525/x16-trx64u) | 0.3.7 Experimental |
| Acorn Archimedes | [OldMan2525](https://github.com/OldMan2525) | [acorn26.core](https://github.com/OldMan2525/acorn26-trx64u/releases/latest/download/acorn26.cor) | [docs+source](https://github.com/OldMan2525/acorn26-trx64u) | 0.3.7 Experimental |
| Vectrex | [OldMan2525](https://github.com/OldMan2525) | [vectrex.cor](https://github.com/OldMan2525/vectrex-trx64u/releases/latest/download/vectrex.cor) | [docs+source](https://github.com/OldMan2525/vectrex-trx64u/) | 0.3.7 Experimental |
| CPM Plus 3.0 | [OldMan2525](https://github.com/OldMan2525) | [cpm.cor](https://github.com/OldMan2525/cpm-trx64u/releases/latest/download/cpm.cor) | [docs+source](https://github.com/OldMan2525/cpm-trx64u/) | 0.3.5 Experimental |
| Mac SE | [OldMan2525](https://github.com/OldMan2525) | [macse.cor](https://github.com/OldMan2525/mac68k-trx64u/releases/latest/download/macse.cor) | [docs+source](https://github.com/OldMan2525/mac68k-trx64u/) | 0.3.5 Experimental |
| Atari ST/STe | [OldMan2525](https://github.com/OldMan2525) | [atarist.cor](https://github.com/OldMan2525/atarist-trx64u/releases/latest/download/atarist.cor) | [docs+source](https://github.com/OldMan2525/atarist-trx64u/) | 0.3.6 Experimental |
| TI-99/4A | [OldMan2525](https://github.com/OldMan2525) | [ti99.cor](https://github.com/OldMan2525/ti99-trx64u/releases/latest/download/ti99.cor) | [docs+source](https://github.com/OldMan2525/ti99-trx64u/) | 0.3.3 Experimental |
| Intellivision | [OldMan2525](https://github.com/OldMan2525) | [intv.cor](https://github.com/OldMan2525/intv-trx64u/releases/latest/download/intv.cor) | [docs+source](https://github.com/OldMan2525/intv-trx64u/) | 0.3.4 Experimental |
| ColecoVision | [OldMan2525](https://github.com/OldMan2525) | [coleco.cor](https://github.com/OldMan2525/coleco-trx64u/releases/latest/download/coleco.cor) | [docs+source](https://github.com/OldMan2525/coleco-trx64u/) | 0.3.3 Experimental |
| Defender | [OldMan2525](https://github.com/OldMan2525) | [defender.cor](https://github.com/OldMan2525/defender-trx64u/releases/latest/download/defender.cor) | [docs+source](https://github.com/OldMan2525/defender-trx64u/) | 0.3.3 Experimental |
| Capcom CPS-1 | [OldMan2525](https://github.com/OldMan2525) | [cps1.cor](https://github.com/OldMan2525/cps1-trx64u/releases/latest/download/cps1.cor) | [docs+source](https://github.com/OldMan2525/cps1-trx64u/) | 0.3.7 Experimental |
| Capcom CPS-2 | [OldMan2525](https://github.com/OldMan2525) | [cps2.cor](https://github.com/OldMan2525/cps2-trx64u/releases/latest/download/cps2.cor) | [docs+source](https://github.com/OldMan2525/cps2-trx64u/) | 0.3.7 Experimental |
| Irem M72/M84 | [OldMan2525](https://github.com/OldMan2525) | [irem72.cor](https://github.com/OldMan2525/irem72-trx64u/releases/latest/download/irem72.cor) | [docs+source](https://github.com/OldMan2525/irem72-trx64u/) | 0.3.7 Experimental |
| Epoch Galaxy 2 | [OldMan2525](https://github.com/OldMan2525) | [egal2.cor](https://github.com/OldMan2525/egal2-trx64u/releases/latest/download/egal2.cor) | [docs+source](https://github.com/OldMan2525/egal2-trx64u/) | 0.3.3 Experimental |
| MERIDIAN | Retro-Modern | [latest release](https://github.com/Retro-Modern/MERIDIAN_Elite2/releases/latest) | [Retro-Modern/MERIDIAN_Elite2](https://github.com/Retro-Modern/MERIDIAN_Elite2) | its own gateware on the Ultimate 64 Elite II board (the board of the C64U) |
| VIC-X | [NebulaSleuth](https://github.com/NebulaSleuth) | [latest release](https://github.com/NebulaSleuth/VIC-X/releases/latest) | [NebulaSleuth/VIC-X](https://github.com/NebulaSleuth/VIC-X), issue [#149](https://github.com/Jondalar/TRX64U-MultiCore/issues/149) | idea: a C64 core with VIC-X |
| Atari 2600 | [zdooder](https://github.com/zdooder) | `a2600.cor` [latest](https://github.com/zdooder/trx64u-a2600/releases/latest/) | https://github.com/zdooder/trx64u-a2600/ | Experimental |
| CBM-II (B-High, B-Low, P500) | [0x444454](https://github.com/0x444454) | `cbm2.cor` [latest](https://github.com/0x444454/cbm2-trx64u/releases/latest/) | https://github.com/0x444454/cbm2-trx64u/ | Experimental (0.1.9 beta) |

## Unmanaged / experimental

Ports of open cores and showcases. They come as they are.

| Machine | Core | Download | Docs | Source |
|---|---|---|---|---|
| **Consoles:** Nintendo Entertainment System | `nes` | [nes.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/nes.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#119-nintendo-entertainment-system) | [source](https://github.com/trx64-mc/nintendo) |
| Super Nintendo | `snes` | [snes.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/snes.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1115-super-nintendo) | [source](https://github.com/trx64-mc/nintendo) |
| SNK Neo Geo (no A/V output: HDMI only) | `neogeo` | [neogeo.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/neogeo.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1116-snk-neo-geo) | [source](https://github.com/trx64-mc/neogeo) |
| **Other computers:** Apple IIe | `apple2` | [apple2.cor](https://github.com/trx64-mc/apple2/releases/latest/download/apple2.cor), F5 Download | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1110-apple-iie) | [trx64-mc/apple2](https://github.com/trx64-mc/apple2) |
| Atari 800 XL | `atari800` | [atari800.cor](https://github.com/trx64-mc/atari800/releases/latest/download/atari800.cor), F5 Download | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#118-atari-800-xl) | [trx64-mc/atari800](https://github.com/trx64-mc/atari800) |
| Amstrad CPC 464 / 664 / 6128 | `cpc` | [cpc.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/cpc.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1113-amstrad-cpc-464--664--6128) | [source](https://github.com/trx64-mc/cpc) |
| ZX Spectrum 48K / 128K | `zx` | [zx.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/zx.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1111-zx-spectrum-48k--128k) | [source](https://github.com/trx64-mc/sinclair) |
| ZX Spectrum Next | `zxnext` | [zxnext.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/zxnext.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1112-zx-spectrum-next) | [source](https://github.com/trx64-mc/sinclair) |
| **Showcases:** DDT Look Ma, No VIC | `ddt_novic` | [ddt_novic.cor](https://github.com/trx64-mc/ddt_novic/releases/latest/download/ddt_novic.cor), F5 Download | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1117-showcase-mandelbrult-and-look-ma-no-vic) | [trx64-mc/ddt_novic](https://github.com/trx64-mc/ddt_novic) |
| DDT Mandelbrot (mandelbrUlt) | `ddt_mandel` | [ddt_mandel.cor](https://github.com/Jondalar/TRX64U-MultiCore/releases/latest/download/ddt_mandel.cor) | [manual](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#1117-showcase-mandelbrult-and-look-ma-no-vic) | [source](https://github.com/Jondalar/TRX64U-MultiCore/tree/main/cores/ddt_mandel) |
