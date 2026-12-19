# Core Registry Flow

How a core gets into the TRX64U MultiCore registry and, later, onto a board. State of 2026-12-15, after release 0.3.3.

The registry leads: it holds the entries and the one publish workflow. Every core repository calls that workflow for a full release.
Specs: T239.4 (the registry, summary: [Core Registry (epic T239.4)](Core-Registry-Epic)), T239.4.1 (the registry repository), T239.4.5
(publishing from a core repository), T279.1 (the example core), T239.4.2 (the host's client, not built).

## Who is who

| Part | Role |
|---|---|
| Registry, [`trx64-mc/registry`](https://github.com/trx64-mc/registry) | Leads. One TOML per core in `cores/` (a signed one with its `.sig`), `maintainers.toml`, `free-sources.toml`. Holds no `.cor`, builds nothing. Its CI checks every pull request, merges the trusted ones and publishes `index-t50.json` / `index-t100.json` in its release `index`. It also holds `publish-entry.yml`, the one workflow every core repository calls. |
| Core repositories | MultiCore (our cores and the host), GameBoy, Kawari, TRX64-Ultimate, [`trx64-mc/core-example`](https://github.com/trx64-mc/core-example) and its forks. Each builds its `.cor`, makes a full release and calls `publish-entry.yml` pinned to a commit. Alex's repositories open their pull requests as the GitHub App `trx64-mc-publisher[bot]`; an outside maintainer's fork opens them from his own account. |
| Board | The host menu reads the index of its part over TLS and installs a `.cor` from the asset URL. The SHA-256 in the index is the whole trust model. Not built (T239.4.2). |

## Who opens a pull request, and who merges

| Way | Who | What the registry does |
|---|---|---|
| 1 | Anyone: a pull request by hand, or an unsigned one | The check runs: the entry's form, the download's size and SHA-256, `cor_pack.py check`, the part from the IDCODE; the URL is the asset of any GitHub release. Green or not, the pull request waits for the team (Alex), who reviews and merges. |
| 2 | A registered maintainer: a login (or an App's bot login), its core ids and its public SSH key in `maintainers.toml` | The entries come signed. When the check is green, the signature verifies, only that maintainer's cores change and none is of the kind `host`, the workflow merges the pull request by itself. |
| always Alex | Host entries (`host-*`), `maintainers.toml`, `free-sources.toml`, the scripts and the workflows | Code owner Alex. Such a pull request needs his review with the verdict **Approve**, then the merge. |

Only full releases go in: `publish-entry.yml` and the check refuse a pre-release or a draft (T239.4.5 D15, Alex: "Only releases go into
the registry. No pre-release stuff."). Alex's four repositories are way 2 through the App's bot login; their core entries merge by
themselves, the MultiCore host entry waits for him.

## 1. A release of one of our repositories (way 2)

```mermaid
sequenceDiagram
  autonumber
  actor A as Alex
  participant MC as MultiCore (registry.yml)
  participant W as publish-entry.yml (registry's code)
  participant R as Registry CI
  participant I as Registry release "index"
  A->>MC: publish release v0.3.3 (a person's token)
  MC->>MC: event release published: tag form vX.Y.Z, maintained cores from core.toml
  MC->>W: call, pinned to commit d7420ea1
  W->>W: read the release: every .cor against its digest and SHA256SUMS
  W->>W: write cores/<id>.toml from each manifest, the host entry from the .txu
  W->>W: sign the core entries (REGISTRY_SSH_KEY), never the host entry
  W->>R: open pull requests as trx64-mc-publisher[bot]: core bundles, host entry alone
  R->>R: check: form, size, SHA-256, cor_pack check, part from the IDCODE
  R->>R: decide: signature against maintainers.toml, only own cores, no host
  alt core bundle, signed, green
    R->>R: merge by itself
  else host entry
    R-->>A: waits for the code owner
    A->>R: review "Approve", merge
  end
  R->>I: publish index-t50.json / index-t100.json
```

0.3.3 opened registry #12 and #13 (core bundles, merged by the workflow) and #14 (the host entry, merged by Alex). GameBoy (v0.2.0, #8),
Kawari (0.3.1, #9 and #11) and TRX64-Ultimate (v0.4.2, #15) call the same workflow. MultiCore skips `trx64u` and `trx64uk`: their own
repositories publish them. GitHub starts the event only for a release made with a person's token, so a release is published by hand
(`tools/release_mc.sh --publish`).

## 2. An outside maintainer: register once, then every tag publishes

```mermaid
sequenceDiagram
  autonumber
  actor M as Outside maintainer
  participant G as His fork of core-example
  participant W as publish-entry.yml
  participant R as Registry CI
  actor A as Alex
  M->>G: python3 tools/register.py (once)
  G->>G: key pair, classic token (public_repo), secrets REGISTRY_TOKEN + REGISTRY_SSH_KEY, trx64.toml publish = true
  G->>R: registry-register.yml: pull request adds his [[maintainer]] (login, core ids, public key)
  R-->>A: maintainers.toml is code-owned: waits
  A->>R: review "Approve", merge
  Note over M,R: from now on, every tag v1.2.3
  M->>G: push tag v1.2.3: full release with his .cor
  G->>W: job registry calls the workflow
  W->>R: signed pull request from his own fork of the registry
  R->>R: check + decide green: merge by itself
```

Without the registration a maintainer can still open a pull request by hand (way 1); the team merges it. The example's guides:
`docs/upstream/fork.md` (section 5) and `docs/upstream/registry.md`. OldMan2525's cores are in the registry since 2026-12-18 (Vectrex,
Intellivision, TI-99/4A, ColecoVision, Defender; T315, #372); release 0.3.5 no longer carries TI-99/4A, ColecoVision and Defender.

## 3. The board installs a core (T239.4.2, not built)

```mermaid
sequenceDiagram
  autonumber
  actor U as Person at the board
  participant H as Host menu
  participant I as Registry release "index"
  participant G as Core repo release asset
  U->>H: open the registry list
  H->>I: GET index-t50.json over TLS
  I-->>H: entries: id, name, version, url, size, sha256
  U->>H: install a core
  H->>G: GET the .cor from url
  H->>H: size + SHA-256 equal the index? else refuse
  H->>H: write /SD/cores/<id>.cor, add to the boot menu
```

## State (2026-12-15)

| Piece | Spec | State |
|---|---|---|
| Registry repository, checks, way-2 merge, index | T239.4.1 | live: 20 entries (19 cores and the host), the index rebuilt at each merge |
| `publish-entry.yml`, the one workflow every repository calls | T239.4.5 D13 | live at `d7420ea1`, full releases only (D15) |
| MultiCore: our cores and the host | T239.4.5 | live: v0.3.3 opened #12, #13, #14 |
| GameBoy, Kawari, TRX64-Ultimate | T239.4.5 | live: #8, #9 and #11, #15 |
| `core-example` and its forks: the tag's call and the registration | T279.1, T239.4.5 | live since 2026-12-15 (example PR #3) |
| The first outside maintainer registers and publishes | T239.4.5 S8 | waits for one (#371) |
| The host menu reads the index and installs | T239.4.2 | not built |

## Still open

- The board's client: the host menu lists the index and installs a core (T239.4.2).
- The first outside maintainer through `register.py` (#371).
- Rick's three cores from his forks of the example, then out of MultiCore's package (T315, #372).
