# Cores

The cores are in four groups. The group tells who looks after a core.

The ROMs, the media and the keys of each core are in the manual, [chapter 11](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md). The packages are on the [Releases](https://github.com/Jondalar/TRX64U-MultiCore/releases) page.

## Cores owned by TRX64

| Core | File | What it is |
|---|---|---|
| Host | the host firmware | The boot menu. It starts all other cores. |
| TRX64U | `trx64u.cor`, `trx64g.cor` | The C64 with the TRX64 gateware: `trx64u` with the TRX64 menu, `trx64g` with the Ultimate application. Built in the [TRX64-Ultimate](https://github.com/Jondalar/TRX64-Ultimate) repository. |

More TRX64 cores will come into this group.

## Cores managed in this project

The Commodore cores and the Amiga cores. This project builds them and looks after them.

| Machine | Core |
|---|---|
| Commodore VIC-20 | `vc20` |
| Commodore PET | `pet` |
| Commodore 16 / Plus/4 | `c264` |
| Commodore 128 | `c128` |
| C64 with SuperCPU | `c64scpu` |
| Amiga 500 (OCS/ECS, 68000) | `amiga` |
| Amiga 1200 (AGA, 68020) | `amiga1200` |

## Community-managed cores

Their authors build them and look after them, outside this project. This list is the start of a registry.

| Core | Author | Source | State |
|---|---|---|---|
| TI-99/4A | [OldMan2525](https://github.com/OldMan2525) | a port of [zeldin/Mega99](https://github.com/zeldin/Mega99), pull request [#102](https://github.com/Jondalar/TRX64U-MultiCore/pull/102) | experimental |
| MERIDIAN | Retro-Modern | [Retro-Modern/MERIDIAN_Elite2](https://github.com/Retro-Modern/MERIDIAN_Elite2) | its own gateware on the Ultimate 64 Elite II board (the board of the C64U) |
| VIC-X | [NebulaSleuth](https://github.com/NebulaSleuth) | [NebulaSleuth/VIC-X](https://github.com/NebulaSleuth/VIC-X), issue [#149](https://github.com/Jondalar/TRX64U-MultiCore/issues/149) | idea: a C64 core with VIC-X |

## Unmanaged / experimental

Ports of open cores and showcases. They come as they are.

| Group | Machine | Core |
|---|---|---|
| Consoles | Nintendo Entertainment System | `nes` |
| | Super Nintendo | `snes` |
| | SNK Neo Geo (no A/V output: HDMI only) | `neogeo` |
| Other computers | Apple IIe | `apple2` |
| | Atari 800 XL | `atari800` |
| | Amstrad CPC 464 / 664 / 6128 | `cpc` |
| | ZX Spectrum 48K / 128K | `zx` |
| | ZX Spectrum Next | `zxnext` |
| Showcases | DDT Look Ma, No VIC | `ddt_novic` |
| | DDT Mandelbrot (mandelbrUlt) | `ddt_mandel` |
