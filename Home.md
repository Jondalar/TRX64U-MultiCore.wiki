# TRX64 Ultimate MultiCore

One host, n cores, on the Ultimate 64 Elite II and the C64 Ultimate (same board, XC7A50T FPGA). The host stays loaded in the FPGA and starts the machines: small ones as partial cores swapped under the running host, large ones as full bitstreams, the C64 as full firmware. The host application and the core application run on the RISC-V processor of the host and give every core the same menu, the same keys and the same HDMI picture path.

State of 2026-12-19, release 0.3.5.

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
| [Building your own core](Building-your-own-core) | Developer guide: large cores, the start from core-example, the contract, what the host brings, the flat build, what can be taken over, return to host, CI, release |
| [Using the SDK](Using-the-SDK) | Developer guide, step by step: get the TRX64 SDK, build the example, set up your core's app, check the menu, test, pack the `.cor`, start it on the board |

## Release

The current release is [TRX64 MultiCore 0.3.5](https://github.com/Jondalar/TRX64U-MultiCore/releases/tag/v0.3.5) (2026-12-19): the host installer, the cores and `INSTALL.md`. The host's F5 Download installs and updates cores from the [core registry](https://github.com/trx64-mc/registry). All releases: [Releases](https://github.com/Jondalar/TRX64U-MultiCore/releases).

## At a glance

- **Layers.** Layer 1 is the host gateware (never reconfigured), layer 2 is a core (replaceable), layer 3 is software (host application, core application).
- **Partial cores** (Atari 800 XL, Apple IIe, DDT Look Ma, No VIC) are swapped under the running host through the ICAP. **Large cores** (VIC-20, Commodore 128, C16/Plus-4, C64 with SuperCPU, Commodore PET, Amiga 500 and 1200, Amstrad CPC, ZX Spectrum, ZX Spectrum Next, NES, SNES, Neo Geo, DDT Mandelbrot, Port Diagnostics) are full bitstreams started by IPROG. The **C64** comes as full firmware or as the large cores `trx64u` (TRX64-Ultimate) and `trx64uk` (TRX64 Kawari).
- **Picture.** The host makes the HDMI output for every core: nine modes from 576p to 1280 x 1024, chosen from the screen's EDID, with a "Keep this picture?" question that reverts after 8 s.
- **Contract.** 247 ports between host and core, version 2. A core never edits a host file.
- **Not in any bundle.** ROMs, Kickstart and disk images. You bring them yourself.

## Coming

The plan per release is in the [issues](https://github.com/Jondalar/TRX64U-MultiCore/issues), by the labels `0.3.6` and `0.4.0`.
