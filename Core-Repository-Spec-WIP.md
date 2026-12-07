# Core repository

**Status:** PROPOSED (2026-12-06).

**Amends:** [T239.4](T239.4-registry-tls.md) and the registry half of [T239](T239-host-app-sdk-cores-outside.md). Those specs stay the basis. This plan drops partial (DFX) cores and host keys, names the board by architecture, signs the index, and lets a user add further repositories. It also drops T239.4 D2: a host update is not a package in this archive. Upstream's direction for this plan: partial cores are being abandoned, so a core is a full bitstream. Two architectures are in view, T50 and T100, and later ones may follow.

---

## 1 What this is

A core repository is an apt-style archive of packages for a TRX board. A client on the board fetches a signed index over HTTPS, lists what that board can install, and installs, upgrades, or removes it. The default archive is one public Git repository. A user may add others.

A package is the large `.cor` already defined in [T115](done/T115-full-bitstream-cores.md): manifest, full bitstream, application, optional icon. ROMs, cartridge images, and saves are never in an archive. A host update (`.txu`) is not a package here. It keeps the flash-update path it already has, which is a different operation from installing a core into a folder.

The client is one program. Two places it could run are a repository core, a FreeRTOS image shipped as its own `.cor`, and the host menu. This plan builds it in one of those places. It does not build it in both.

## 2 What a repository contains

A repository is a tree served over HTTPS. GitHub is the first origin. Any other HTTPS origin is allowed when the user adds it, which is why the index is signed as well as fetched over TLS.

```
keys/<keyid>.asc
dists/stable/InRelease
dists/stable/main/binary-t50/Packages
dists/stable/main/binary-t100/Packages
pool/t50/<id>/<id>_<version>_t50.cor
pool/t100/<id>/<id>_<version>_t100.cor
```

`stable` is the only suite in the first version. A later suite is a second directory with the same files.

`Packages` is deb822, one stanza per file:

```
Package: a2600
Version: 0.1.0
Architecture: t50
Maintainer: Example Name <name@example.com>
Filename: pool/t50/a2600/a2600_0.1.0_t50.cor
Size: 2939431
SHA256: <hex of the file>
Idcode: 0362c093
Description: Atari 2600
```

Every stanza is one `.cor`. Maintainer scripts, when the package has any, are a record inside that file, so the stanza's SHA256 covers them. The workflow refuses a stanza whose `Filename` does not end in `.cor`. `Depends` is reserved and unused: the first client installs one package and does not solve a graph.

`InRelease` is a clearsigned apt `Release` file. It names the suite, the architectures, and the SHA256 and size of each `Packages` file. The signature is made by a key whose public half is `keys/<keyid>.asc` in the same repository. The client checks the signature, then checks each `Packages` file against the hashes in `InRelease`, then checks the downloaded package against its stanza.

Humans do not edit `Packages` or `InRelease`. They add or change a file under `entries/`:

```
id = "a2600"
version = "0.1.0"
architecture = "t50"
name = "Atari 2600"
maintainer = "Example Name <name@example.com>"
filename = "pool/t50/a2600/a2600_0.1.0_t50.cor"
sha256 = "<hex>"
size = 2939431
idcode = "0362c093"
```

The `.cor` is in that pull request at `filename`. The publish workflow hashes the file in the repository. It does not download one. The board downloads from the repository origin, and the bytes it gets are the bytes the reviewer merged.

## 3 Trust

Two checks, both required:

1. **TLS.** The client verifies the server certificate against the roots of the origin it is talking to. The official repository's roots are the GitHub chain, built into the client, as in T239.4 D4. An added repository names its own roots, stored beside its signing key when the user adds it. A certificate that does not chain is a refusal, and nothing is written.
2. **The signed index.** `InRelease` must verify under a key the client already holds. The official key ships inside the client. A key for an added repository is stored when the user adds that repository, after they confirm the fingerprint. A bad signature, a `Packages` hash that is not in `InRelease`, or a file hash that is not in its stanza is a refusal. A partial download is deleted.

There is no per-maintainer signature in the first version. Review of a pull request into the official repository is the gate that admits an entry, which is T239 D8 and T239.4 D1, with the signature added on top of the SHA256. An added repository is trusted because the user installed its key, not because the official repository reviewed it.

Manual install of a `.cor` stays as it is (T239.4 D5). A `.cor` copied by FTP, USB, or SD card is installed by the existing file path. TLS, the clock, and the signature are not applied to that path.

A registry fetch needs a valid clock for the certificate. If NTP is off, the client asks once for the time and refuses the fetch when there is no answer. The manual path is unchanged.

## 4 The client

This plan puts that one program in the repository core: a large `.cor` for each architecture it runs on, FreeRTOS and the RISC-V network stack, enough of it to open HTTPS, read the medium, and write a core folder. The host menu is the other place the same program could run later. Moving it there replaces the repository core. It does not add a second copy of the installer.

TLS is Mbed TLS, as T239.4 D4. wolfSSL also speaks TLS 1.2 and 1.3, and a cut-down build of it is often smaller. Its public license is GPLv2; the non-GPL build is a commercial license. The lwIP already in this tree is the BSD-licensed stack and already has the Mbed TLS `altcp` glue, and it has no wolfSSL glue. The repository client links that lwIP and Mbed TLS. It does not link the GPLv2 host-app sources, so the Apache-2.0 Mbed TLS license stays compatible with the stack it sits on.

Neither library is a source of entropy. The main CPU has no hardware RNG, and `LWIP_RAND()` is an unseeded `rand()` (T239.4). The entropy source is the one T239.4 D7 already specifies: a ring-oscillator TRNG with health tests, seeding Mbed TLS's DRBG. A set health flag aborts the handshake and writes nothing. T239.4 puts that generator in the null core. A client in the host uses it there, because the null core is the bitstream loaded while the host menu runs. A client that is itself a full core does not have the null core loaded, so the same generator is built into that core's gateware. D7 is specified and not yet built, so this is that design, not an existing module to instantiate.

The client keeps its source list in its own core folder, beside its `.cor`:

```
# <home>/cores/<id>/sources.list
cor https://raw.githubusercontent.com/<org>/trx-core-repo/<branch> stable main
```

`<id>` is the repository core's id, the same name as `<home>/cores/<id>.cor`. The list is that core's data, as `<id>.cfg` and `saves/` are, and not a directory of its own. The hand-over path of the running `.cor` names the folder. When the file is missing, the client uses the official line built into it and writes that line here. Record 8 of the repository core does not carry `sources.list`.

The first field is `cor`. The rest of the line is the archive root, the suite, and the component, in the same order a Debian source line uses. The client reads a `cor` line and ignores any other first field.

The URL is the archive root. The client fetches `<root>/dists/stable/InRelease`, then the `Packages` file that `InRelease` names, then each `.cor` at `<root>/<Filename>`. For a repository on GitHub, that root is GitHub's raw content host, `raw.githubusercontent.com`, which serves the files committed on the branch over HTTPS. The publisher does not run a separate web server for those files. The certificate is GitHub's, and those roots are the ones the client already has for the official repository.

The first line is the official repository and cannot be removed from the list the client ships. Further lines are added in the client's menu: URL, suite, fingerprint, and the certificate roots for that origin. A line the user added can be removed. Removing it does not delete cores already installed from it.

On open, and again on a daily timer while the client is running, it fetches `InRelease` for each source. A changed `Packages` hash is a new index. The client then:

- lists packages whose `Idcode` matches this board, with name, version, source, and maintainer
- marks an installed core when the source named in its `<id>.install` file has a newer version of the same id and architecture
- marks a package for another architecture as present and not installable

The home medium is the one T239.4 D6 already names: the medium of the default `boot.cfg` entry, otherwise the medium most entries are on, otherwise one question. That chooses the medium only. It does not choose which cores are installed.

Install writes `<home>/cores/<id>.cor`. That is the T148 layout: the package sits beside `<home>/cores/<id>/`, and the folder holds the core's `.cfg`, `roms/`, and `saves/`. The one file the client adds in that folder is `<id>.install`, the record of which repository owns the package. Upgrade from that repository replaces `<id>.cor` and leaves `<id>.install` in place. Remove deletes `<id>.cor` and `<id>.install`, and leaves `.cfg`, `roms/`, and `saves/` until the user deletes them.

`boot.cfg` is the boot menu. Install does not add a line. A core can be installed and absent from the menu. When a line already points at the file just replaced, the client refreshes that line's size, mtime, and header digest. When remove deletes a file a line points at, the client drops that line. Both edits keep an existing menu entry honest. Neither one decides that the core is installed.

A download that fails, a hash that fails, or a power loss mid-write leaves the previous `.cor` byte-for-byte. The client writes to a temporary name in `<home>/cores/` and renames only after the hash matches.

## 5 Install, upgrade, remove

Order for a core:

1. Fetch and check `InRelease`, `Packages`, and the `.cor`. The scripts ride inside the `.cor` when the package has any.
2. Read record 9 of the installed `.cor`, when this is an upgrade or a remove. Run `prerm` from that copy, when the script exists.
3. On upgrade or remove, retire the old `.cor` only after `prerm` returns 0. `postrm` is the copy read in step 2. It is not read from the file after the file is gone.
4. On install or upgrade, write the new `.cor` to `<home>/cores/<id>.cor`.
5. On a new install, write `<home>/cores/<id>/<id>.install` naming the source that supplied the file. The client creates `<home>/cores/<id>/` for that file and does not create `roms/` or `saves/`. An upgrade from the source already named there does not rewrite the file.
6. If a `boot.cfg` line already points at that path, refresh its size, mtime, and header digest. On remove, drop such a line and delete `<id>.install`. Install does not add a `boot.cfg` line.
7. Run `postinst` on install and upgrade, or `postrm` on remove. A non-zero `postinst` deletes the new `.cor`, restores the previous one, and does not leave a new `<id>.install`.

There is no separate install database. A directory of records about every core, under a name like `storefront/`, would be one. Ownership of a single package lives in one reserved file beside that package.

On open the client lists the `.cor` files directly in `<home>/cores/`, the same names T148 uses. For each file it reads the manifest and takes `id`, `version`, and `idcode`. The manifest id must equal the file name without `.cor`. That set is what is installed. A file the user copied there by FTP, USB, or SD card is installed on the same terms as one the client wrote. A `.cor` that lives somewhere else is not installed, including one the boot menu starts from another directory.

`<home>/cores/<id>/<id>.install` is text, one assignment per line:

```
source=https://github.com/<org>/trx-core-repo/raw/stable
suite=stable
component=main
id=a2600
architecture=t50
```

`source`, `suite`, and `component` are the `sources.list` line that supplied the package. `id` and `architecture` must match the manifest. The version is not stored here. The manifest of the `.cor` is the version, so a file the user replaces by hand still reports the version of the bytes on disk. The client writes this file only when it installs from a source, or when the user binds an unbound core to a source. Record 8 of a `.cor` must not carry a path named `<id>.install`. The core application does not read or write the file. F8 maintenance does not list it as an orphan and does not delete it while the `.cor` is present (T148 D7 already keeps the inside of a present core's folder).

An upgrade is a stanza from the source named in `<id>.install`, with the same `Package` and `Architecture` and a greater `Version`. Versions are dotted integers (`1.2.0`), compared field by field. A version that is not dotted integers is shown and is not offered as an upgrade. Another enabled source publishing the same id is not an upgrade. The client will not replace the `.cor` from that source. Installing that id from the other source is refused while `<id>.install` names the first one. The user can remove the core, or bind it to the other source. Binding rewrites `<id>.install` and does not download. A later upgrade then comes only from the source just named.

A `.cor` with no `<id>.install` is installed and unbound. No source may upgrade it. The user binds it to one enabled source that publishes the same id and architecture. Until that file exists, the bytes stay as they are.

## 6 Maintainer scripts

Scripts are record type 9 of the `.cor`. Types 1 through 8 are already assigned (manifest, partial, application, icon, full bitstream, description, libraries, installed files). A record is `u32` type, `u32` length, then that many bytes, so a reader can walk past a type it does not implement. The value of type 9 is a ustar of zero or more of these names, each a text file:

| Name | When |
|---|---|
| `postinst` | after `<home>/cores/<id>.cor` is the new file, on install and on upgrade |
| `prerm` | before the old `.cor` is retired, on upgrade and on remove |
| `postrm` | after `<home>/cores/<id>.cor` is gone. The client already holds the script from before the delete |

The host reader today rejects a type above 8 (`cor.cc`: `t > 8` returns `COR_ERR_FORMAT`; `tests/hostapp/test_correc.cc` plants a type 9 and expects that). The release that ships the repository client changes that reader, in the host application that probes a `.cor` for the boot menu. A type above 8, still strictly increasing and still inside the file, is skipped. Known records stay required and are checked as they are now. The manifest may carry `scripts_size` and `scripts_sha256` for type 9; the host does not look at those keys. The repository client does, and it refuses a type 9 whose bytes do not match them.

A v0.2.1 host still refuses a `.cor` that contains type 9. Packages that use the record are for the release that skips unknown types, and later ones.

Starting a core does not run the scripts. The boot menu skips type 9. The repository client is what reads the record and runs the hooks. A `.cor` copied onto the stick by hand still boots; its hooks do not run.

Who runs the script is the open point in section 11. The constraint the format already has: `postinst` and `prerm` run while the repository client is the machine that is up, because the core being installed is not running yet and the core being removed should not be the thing deleting itself.

A script receives the environment `TRX_OP` (`install`, `upgrade`, `remove`), `TRX_ID`, `TRX_VERSION`, `TRX_ARCH`, and `TRX_ROOT` (the core folder). It is not a general shell over the board. The first interpreter is a fixed command list: make a directory, copy a file inside the core folder, write a text file inside the core folder, exit with a status. Anything else waits until the interpreter question is settled. The SHA256 of the `.cor` is the permission to run those commands. How a command is kept inside the core folder is still open (section 11).

## 7 Publishing

A built `.cor` and the index are two repositories. The build stays in the repository that holds the core's sources. For a core in the TRX64 repository, that is the TRX64 CI. For a core anywhere else, that is its maintainer's build (T239 D4: this project does not build someone else's core). The build's artifact is where the publisher gets the file. A release of the source repository may hold a copy. The index does not fetch it.

Publication is a pull request to the index repository. The pull request adds the `.cor` at its `pool/` path and adds or edits the `entries/` file that names it. The bytes the reviewer sees are the bytes the merge commit stores. This is the same pull request for a TRX64 maintainer as for anyone else. A green TRX64 build does not push to the index and does not sign `InRelease`. The index changes when that pull request is merged.

A workflow that copied from a URL after the merge would depend on that URL still serving the same bytes. The release can be deleted, replaced, or unreachable between the check and the copy, and the entry can land without its file. The file in the pull request closes that gap. After the merge, rebuilding `Packages` and `InRelease` reads `pool/` from the repository. Re-running that job does not need the source release.

The official repository is public. A reviewer merges the pull request. That is T239 D8: one central index, entries by reviewed pull request.

GitHub Actions on that repository:

| Event | What it does |
|---|---|
| Pull request adding a `pool/` file and an `entries/` file | Checks the stanza is complete. Hashes the `.cor` at `filename` in the pull request. Refuses a missing file, a size or SHA256 mismatch, a duplicate `id`+`architecture`+`version`, a file that is not a `.cor`, a file GitHub will not store in a repository (100 MB), an `idcode` that is not the architecture's, or a type 9 record whose ustar contains an unknown name. |
| Push to the default branch | Rebuilds each `Packages` and `InRelease` from the `pool/` files already in the commit, signs `InRelease` with the repository signing key, and commits those generated files. It does not download a `.cor`. The signing key is an Actions secret. The public key in `keys/` is the one the client ships. |

A third party who does not want a review here runs the same workflow in their own repository and tells users the URL and the fingerprint. The official index does not list them. The user's source list does.

The empty starting point is an orphan branch `template` of the official index. It has the directory layout, `README.md`, and `.github/workflows/` for the index job, and neither the branch nor its history has a `.cor`. It is not the default branch. GitHub's template button copies the default branch, so it would copy the published pool. A fork copies that pool too, and pull requests from a fork target the official index. The publisher does not use either one.

The workflow file is part of that branch, so copying the branch copies the Actions definition. The publisher does not rewrite it. The README on the branch is the document that names the secret and the repository permissions. What does not travel with the branch, and what the publisher creates again, is the Actions setup of the new repository: Actions enabled, contents permission so the job can commit `Packages` and `InRelease`, and the signing secret. The official secret is not copied.

The publisher does this:

1. Create an empty repository of their own. It is not a fork.
2. Copy only the `template` branch into it and make that the default branch. `git clone --single-branch --branch template` of the official index, then push to the new repository, is enough. The published `.cor` files are not in that history, so they are not copied.
3. Generate a signing key. Commit the public half under `keys/`. Store the private half as the Actions secret named in the template README. Enable Actions and grant the workflow permission to commit, as that README says.
4. Commit their own `.cor` files under `pool/` and the matching `entries/` files, on that default branch. They are the publisher of this repository, so this commit does not wait for a review on the official index. The copied workflow rebuilds `Packages` and `InRelease` and signs `InRelease` with their key.
5. Give users the source line `cor https://raw.githubusercontent.com/<owner>/<repo>/<branch> stable main`. The client retrieves `InRelease`, `Packages`, and each `.cor` from that host over HTTPS. That host is the site. It is GitHub's raw content service for the repository, not a second site the publisher deploys. GitHub Pages is a different host. Using it would publish `pool/` a second time, and a Pages site is capped at 1 GB. A publisher who is not on GitHub puts the same tree on an HTTPS server of their own and names that server's roots when the user adds the source.

Users who add the repository confirm the fingerprint of the key from step 3. The key built into the client stays the official one and does not verify this repository.

## 8 Architectures

A package matches a board by FPGA IDCODE, masked as T115 already masks it (version nibble off). The names in the index:

| Architecture | Part | IDCODE in the index |
|---|---|---|
| `t50` | XC7A50T | `0362c093` |
| `t100` | XC7A100T | `03631093` |

Both values were measured from real bitstreams in T115. The v0.2.1 packer accepts `0362c093` only. A `t100` package is an index row the T50 client shows and will not install. A later architecture is a new name plus an IDCODE in this table, and a new `binary-<arch>` directory. Old clients ignore a `Packages` file for an architecture they do not know.

Partial cores are not an architecture. The index has no `host_key` and no contract version. A full bitstream starts by IPROG and returns to the host menu by the path the large `.cor` already uses.

The v0.2.1 host application does not read the IDCODE back from the FPGA; it compares against the constant `0362c093` (T115). The repository core on a T50 board may use that same constant. A T100 client has to learn its part some other way. That is open (section 11).

## 9 Scenarios

| # | What is true when it passes |
|---|---|
| S1 | A pull request that adds `pool/.../a2600_0.1.0_t50.cor` and an `entries/` file whose size and SHA256 match that file is accepted. A missing file, a bad hash, a duplicate id, or a file that is not a `.cor` fails the check. Deleting the source repository's release after the pull request is opened does not change the result. |
| S1b | A green TRX64 build leaves the index repository unchanged. The index gains the package when a pull request that contains `a2600.cor` under `pool/` and its `entries/` file is merged, including when the author of the pull request maintains the TRX64 repository. |
| S2 | A push to the default branch rebuilds `Packages` and a clearsigned `InRelease`. The signature verifies with `keys/<keyid>.asc`. |
| S3 | The client fetches `InRelease` over HTTPS, verifies the signature and the certificate, and lists every stanza for this IDCODE. A stanza it cannot parse is skipped with a named reason. |
| S4 | An index whose signature is wrong, or a package whose SHA256 differs, leaves `<home>/cores/<id>.cor` unchanged. A download cut in the middle leaves no temporary file. |
| S5 | Installing `a2600` from a source writes `<home>/cores/a2600.cor` and `<home>/cores/a2600/a2600.install` naming that source, runs `postinst`, and does not add a `boot.cfg` line. It does not create `roms/` or `saves/`. A non-zero `postinst` removes the new file and the new `<id>.install`. The user adds the core to the boot menu with the existing file browser when they want it there. |
| S6 | A newer version keeps `saves/` and the `.cfg`. An upgrade interrupted before the rename leaves the old `.cor` startable. The client learned the installed version by reading the manifest of `<home>/cores/<id>.cor`. |
| S6b | A `.cor` copied into `<home>/cores/` with no `<id>.install` is installed and unbound. No source offers an upgrade. The user binds it to one source: the client writes `<id>.install` and does not download. A greater version from that source is then an upgrade. A greater version from any other source is not. |
| S6c | `<id>.install` names source A. Source B publishes the same id at a greater version. The client does not offer it and refuses an install from B. Binding to B rewrites `<id>.install` and leaves the `.cor` bytes as they are. |
| S7 | Remove runs `prerm`, deletes `<home>/cores/<id>.cor` and `<id>.install`, drops a `boot.cfg` line when one points at that path, runs `postrm`, and leaves `.cfg`, `roms/`, and `saves/`. |
| S8 | A `t100` row on a T50 board is visible and refused, with the architecture named. A `t50` row on a T50 board is installable. |
| S9 | A repository whose default branch was copied from the official index's orphan branch `template`, signed by the publisher's own key, is added as a second source after the user confirms that fingerprint. The client fetches `InRelease` and a `.cor` from `raw.githubusercontent.com` for that repository. Its packages are listed beside the official ones. Removing the line hides them and does not delete an installed core. A fork of the official index, and a copy of its default branch, are not this repository. |
| S10 | With no network, a `.cor` copied onto the stick still installs and starts by the existing manual path. |
| S11 | A server certificate outside the roots for that source is refused and nothing is written. |

## 10 Decisions

- **D1 (2026-12-06).** The archive follows T239.4: one official index, the board installs from it, SHA256 of each file, the package written to `<home>/cores/<id>.cor`, manual copy of a `.cor` into that directory still works.
- **D2 (2026-12-06, narrowed the same day).** Every package is a full-bitstream `.cor`. The index has no partial bitstream, no host key, no contract field, and no host update. A `.txu` stays on the flash-update path and is not installed, upgraded, or removed as a core.
- **D3 (2026-12-06).** A board is an architecture named `t50` or `t100`, matched by IDCODE. Further architectures are new rows in section 8.
- **D4 (2026-12-06).** The index is an apt `InRelease` over per-architecture `Packages` files. GitHub Actions rebuilds and signs both on merge. People edit `entries/` only.
- **D5 (2026-12-06).** TLS and the `InRelease` signature are both required for a repository fetch. The official key and the GitHub roots ship in the client. An added repository brings its own key and roots, confirmed by fingerprint.
- **D6 (2026-12-06).** The user can add and remove extra repositories. The official source ships in the client and stays in the list.
- **D7 (2026-12-06, revised the same day).** The client is one program. This plan builds it as the repository core, a FreeRTOS image delivered as a `.cor`. The host menu is the other place that same program could run. It is not built there as well.
- **D8 (2026-12-06, revised the same day).** Maintainer scripts are `.cor` record type 9, a ustar. The release that ships the repository client also changes the host reader so a length-prefixed record type above 8 is skipped. The repository client is the only program that runs type 9. A host that still rejects unknown types cannot open these packages.
- **D10 (2026-12-06, revised the same day).** Installed cores are the `.cor` files directly in `<home>/cores/`. The version is that file's manifest. The boot menu is not the install list. The client keeps no install database apart from one reserved file per core it owns: `<home>/cores/<id>/<id>.install`, naming the `sources.list` line allowed to replace that `.cor`. Another repository is not an upgrade. A `.cor` with no such file is installed and unbound, and no repository may replace it until the user binds one. Binding writes the file and does not download.
- **D9 (2026-12-06, revised the same day).** A third-party repository starts by copying the orphan branch `template` of the official index into a new repository the publisher owns. That branch has no cores. It includes the workflow file; the publisher recreates the Actions secret and permissions, documented in the branch README, and signs with their own key. The client's archive root for a GitHub repository is `https://raw.githubusercontent.com/<owner>/<repo>/<branch>`. That host is where the files are retrieved. A fork, and GitHub's template button on the official default branch, are not how it is started. The client's built-in key does not verify the new repository.
- **D11 (2026-12-06, revised the same day).** The TRX64 CI, and any other core's build, produces the `.cor` and does not push to the index. Publication is a pull request that contains the `.cor` at its `pool/` path and the `entries/` file that names it. A TRX64 maintainer uses that same pull request. The merge commit holds the bytes. The index workflow does not download them.
- **D12 (2026-12-06, revised the same day).** The TLS library is Mbed TLS. wolfSSL is not used: its public license is GPLv2 and this client links the BSD lwIP, which already has the Mbed TLS glue. The entropy source is the T239.4 D7 TRNG. The host client uses the one in the null core. A full-core client carries the same generator in its own gateware. The DRBG is seeded from it before the first handshake. A failed health check writes nothing.

## 11 Open

1. **Script interpreter.** The hooks above have to run in the repository client, because that is the machine which is up during install and remove. Still open: a small fixed command list (section 6), or a shell in that FreeRTOS image, or a hand-off that starts the installed core's application only for `postinst`. `prerm` cannot move into the core being removed.
2. **How a T100 client knows its part.** The v0.2.1 host compares against a compiled-in 50T IDCODE. A T100 repository core needs a reading of the running part, or its own compiled-in constant and a package built only for that part.
3. **Where the official repository lives.** T239 left the GitHub organisation and repository name open. The source line in section 4 is a placeholder until that name exists.
4. **Key rotation.** A new official key means a new `keys/<keyid>.asc` and a client update that holds both keys for one release. The overlap is not specified yet.
5. **How often "daily" is.** The timer in section 4 is a placeholder. The fetch happens on menu open regardless.

## 12 Out

- Partial cores, host keys, and rebuilding someone else's core in this CI (T239 D4 still stands: the maintainer builds).
- Host updates. `.txu`, `.cfw`, and `.ue2` are not index entries. The flash-update path is unchanged by this plan.
- ROMs and other copyrighted machine images in the pool.
- A dependency solver. `Depends` may appear later; the first client ignores it.
- Replacing the manual FTP / USB / SD install path for a `.cor`.
- Signing each package with the maintainer's own key.
