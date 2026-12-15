# Core Registry (epic T239.4)

State 2026-12-15: the registry and publishing from the core repositories are live (T239.4.1, T239.4.5, since release 0.3.3); the host's
client (T239.4.2) is not built. How it runs today: [Core Registry Flow](Core-Registry-Flow). The decisions below are of 2026-12-10.

The epic spec is [T239.4](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4-registry-tls.md). This page is its summary. The specs are the reference.

## What the registry is for

Alex (T239.4 D9, translated):

> In the host menu one can see which cores exist, install cores and update cores ... I do not want to be responsible for keeping and listing all cores on the MultiCore repository page. I want to do that for the Commodore cores, and the experimental part we simply put there, without maintenance ... others get the chance to develop cores further, make their own or take over experimental cores. This registry shall be the central place for publishing ... cores, updates for MultiCore, the patches too ... and maybe one day apps across cores on the SDK.

## Decisions

All decisions are in [T239.4 §3](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4-registry-tls.md).

| Decision | In one line |
|---|---|
| D1 | The SHA-256 in the index, read over TLS, is the whole trust model of the board. The board checks no signature. |
| D2 | Host updates come from the same index, as entries of the kind `host`. Only the host team adds them. |
| D3 | The board downloads only from GitHub: an entry's file is a release asset. No `.cfw` or `.ue2` in the registry. |
| D4 | TLS 1.2 and 1.3. Only the roots of the GitHub chains, built into the host app image. |
| D5 | Without a valid clock the host asks NTP once. A file put on the board by FTP, USB stick or SD card installs as today. |
| D6 | A registry install goes to the home medium. The home follows from `boot.cfg`. |
| D7 | The registry client is in the host menu. |
| D8 | One index per FPGA part (50T, 100T). The board reads the index of its part. |
| D9 | What the registry is for (quoted above). |
| D10 | Install hooks are wanted. Rules keep a hook inside its core's folder. |
| D11 | A hook is a fixed command list, driven by data: `mkdir`, `write`, `copy`, `ask`, `fetch`, `cfg set`. The answer to ROM downloads can be set once. |
| D12 | The hooks travel inside the `.cor`, written in TOML. |
| D13 | Two ways to publish: a pull request that Alex merges, or a trusted maintainer's entry signed with his SSH key, merged by the workflow. |
| D14 | A core's state (maintained, experimental, orphaned) is shown in the registry's README, not in the host menu. |
| D15 | ROMs: the core's own search first. By default a hook names a web page. A download URL only for a source that offers the ROMs freely. |
| D16 | Further sources are specified and the host supports them. We ship one source, ours. |
| D17 | The registry repository is `Jondalar/TRX64U-MC-CoreRegistry`. |
| D18 | Installing does not touch the boot menu by itself. The list offers D (download), R (run once), I (install into the boot menu). |

## Capabilities

| Child spec | What it covers |
|---|---|
| [T239.4.1](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4.1-registry-repo.md) | The registry repository: one TOML entry per core, an index per FPGA part built by CI, pull request checks, the two ways to publish, the README with each core's state, host entries. |
| [T239.4.2](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4.2-host-client.md) | The client in the host menu: TLS with mbedTLS and the GitHub roots, NTP once, the true random generator in the host gateware, the source list, the list of the board's part, D / R / I, install, update, remove, host updates. |
| [T239.4.3](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4.3-install-hooks.md) | Install hooks: pre and post TOML in the `.cor`, the fixed command list, every path inside the core's folder, the ROM step, when hooks run. |
| [T239.4.4](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4.4-cor-reader-and-part.md) | The `.cor` reader skips record types it does not know. The hooks records. The host takes its FPGA part from the running gateware. The 100T `.cor`. |
| [T239.4.5](https://github.com/Jondalar/TRX64U-MultiCore/blob/integration/docs/specs/T239.4.5-publish-from-core-repo.md) | Publishing from a core repository: the release workflow writes the entry from its immutable release, signs it, and opens the pull request. |

## Order of implementation

1. **At once, in parallel:**
   - **T239.4.4.** Hosts up to 0.3.0 refuse a `.cor` with a record type they do not know. The skipping reader must be in a host release and an SDK release before the first `.cor` with hooks is published. The client needs the board's part to pick its index.
   - **T239.4.1.** The repository, its entries and its checks. GitHub work only; no board.
   - **T239.4.5.** The publish step of a core repository. It writes the entry form of T239.4.1, so the two are built side by side.
2. **T239.4.2.** It needs TLS in the host app, the true random generator in the host gateware, the index of T239.4.1 and the part of T239.4.4.
3. **T239.4.3.** It needs the hooks records of T239.4.4 and the install flow of T239.4.2.

## From the proposal in #237

Thanks to zdooder for the proposal on the page [Core-Repository-Spec-WIP](Core-Repository-Spec-WIP). Its parts were asked one by one.

Taken over:

- One index per FPGA part; a board reads the index of its part (D8).
- Install steps inside the `.cor`, run by the host (D10, D12). Their form is TOML (D12).
- A hook writes only inside its core's folder (D10).
- The first interpreter is a fixed command list, not a shell (D11).
- The `.cor` reader skips record types it does not know (D12, T239.4.4).
- Installing adds no boot menu line by itself (D18).
- Removing a core keeps `.cfg`, `roms/` and `saves/` (D18).
- A download is written under a temporary name and renamed after the hash check (T239.4.2).
- An installed core records its source and takes updates only from that source (D16).
- Further sources, added by the user; one source is shipped (D16).

Not taken over:

- The client as a core of its own. It is in the host menu (D7).
- The apt archive layout with `Packages` files (D7).
- A signed `InRelease` and signing keys checked on the board (D1, D9).
- The `.cor` files in the registry repository. They are release assets of their publishers (D3).
- Host updates outside the index. They are entries of the kind `host` (D2).
- Install scripts as a tar archive in record 9. The hooks are TOML with a fixed command list (D11, D12).

## Open points

- A ROM download from a free source that is not on GitHub needs TLS roots beyond GitHub's (D3, D4 against D15).
- Where the "ask once" answer for ROM downloads is set: the host has no setup wizard today (D11).
- A core with no source record (copied by hand, or from an older package): how it is bound to a source for updates (D16).
- Where R (run once) keeps the core's folder, its ROMs and its configuration (D18).

## Review

Please review this plan and refine it in [#237](https://github.com/Jondalar/TRX64U-MultiCore/issues/237).
