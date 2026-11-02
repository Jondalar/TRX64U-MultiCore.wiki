# TRX64 Ultimate MultiCore

One host, n cores, on the Ultimate 64 Elite II and the C64 Ultimate (same board, XC7A50T FPGA). The host stays loaded in the FPGA and starts the machines: small ones as partial cores swapped under the running host, large ones as full bitstreams, the C64 as full firmware. The host application and the core application run on the RISC-V processor of the host and give every core the same menu, the same keys and the same HDMI picture path.

State of 2026-11-02, `main`, VERSION 0.2.0.

## Pages

| Page | What it holds |
|---|---|
| [Overview](Overview) | System description: layers, core loading, video chain, contract, applications, status |
| [Architecture](Architecture) | arc42 architecture description: building blocks, runtime, deployment, decisions, risks |
| [Framework](Framework) | The generic application framework: shared view layer, service layer, descriptor, REST and JSON-RPC |
| [Floorplan](Floorplan) | The XC7A50T floorplan: host region, core region, how much each core uses |
| [Cores](Cores) | Every machine: kind, source, size, state on the board, what is open |
| [Screenshots](Screenshots) | 31 screens of the host application and the core application |
| [Writing a core application](Writing-a-core-application) | Developer guide: the generic core application, the descriptor, settings, ROMs, file types, pads, tests, how the host app differs |
| [Building your own core](Building-your-own-core) | Developer guide: DFX core or large core, the contract, what the host brings, what can be taken over, return to host, CI, release |

## Tester release

The current tester release is [`t164-c83a83c2`](https://github.com/Jondalar/TRX64U-MultiCore/releases/tag/trx64mc-t164-c83a83c2) (pre-release, 2026-11-02): the host installer (`.cfw` and `.ue2`), 16 cores and `INSTALL.md`, the whole guide for installing, the stick layout and the ROMs. The Commodore 128 is withheld (black picture). The first installer of that release carried the wrong bitstream and left the host menu black; it was replaced the same day. Fixes since then are on `main` and come with the next build: the mode-change question is shown again, every core with a drive has the floppy LED row, the Commodore 128 black picture is fixed, the ZX Spectrum Next board issue is read from the image (`Auto`).

## At a glance

- **Layers.** Layer 1 is the host gateware (never reconfigured), layer 2 is a core (replaceable), layer 3 is software (host application, core application).
- **Partial cores** (VIC-20, Atari 800 XL, Apple IIe, two DDT demos) are swapped under the running host through the ICAP. **Large cores** (Amiga 500 and 1200, Commodore 128, C16/Plus-4, Amstrad CPC, ZX Spectrum, ZX Spectrum Next, NES, SNES, Neo Geo) are full bitstreams started by IPROG. The **C64** comes as full firmware or as the large cores `trx64u` and `trx64g`.
- **Picture.** The host makes the HDMI output for every core: nine modes from 576p to 1280 x 1024, chosen from the screen's EDID, with a "Keep this picture?" question that reverts after 8 s.
- **Contract.** 247 ports between host and core, version 2. A core never edits a host file.
- **Not in any bundle.** ROMs, Kickstart and disk images. You bring them yourself.

## Coming

- Recovery boot (T177, decided, not built): RESTORE held, then F1, at power-on starts `recovery.cor` or the installer backup without a picture and without writing the flash.
- Port Diagnostics core (T175, merged, experimental): measures the joystick and paddle ports from TOML tests and writes the result to the SD card.
- Core menus from a saved picture (T176, deferred).
