# uxn-ci

CI/CD toolbox for [Uxn](https://100r.co/site/uxn.html)/[Varvara](https://wiki.xxiivv.com/site/varvara.html) apps — Volvelle utilities and plain uxn ROMs alike. It ships as two reusable GitHub Actions workflows plus a composite action, and the only things it vendors are a Varvara VM and a Drifblim assembler ROM, both sha256-pinned and verified at run time.

## What's vendored

| Path | What | License |
| --- | --- | --- |
| `vendor/uxn/uxncli.c` | The Volvelle console VM (rns fork: 1 MB banks, expansion device) — one ANSI C file, no SDL, builds in seconds with plain `cc` | MIT |
| `vendor/drifblim.rom` | Stock [Drifblim](https://git.sr.ht/~rabbits/drifblim) 100r assembler ROM (metadata-validated build), vendored as data per app.md §276 | MIT |

Both are pinned in `vendor/vendor.json`. The `ci.yml` and `release.yml` workflows re-verify the Drifblim ROM hash on every run; the composite action does the same, so a drifted vendored file fails the build instead of assembling something different.

## The reusable `ci.yml` workflow

Two tiers, one workflow:

- **Make tier** — pass `make-targets` (e.g. `"check test lint"`) and the app's own Makefile owns the build: fixpoint toolchains, vendored forks, test and lint drivers, whatever the app needs. The toolbox puts a freshly built `uxncli` on `PATH`, which is all a zero-install POSIX make build requires. VM or toolchain overrides reach the make steps through `make-env` (multiline `KEY=VALUE`, exported before `make`).
- **Generic tier** — leave `make-targets` empty and pass `entry` (default `rom/main.tal`); the workflow assembles it with the vendored stock Drifblim and reports the resulting size. Note the stock assembler processes only the first `~include` of an assembly: apps with an include tree must use the make tier with their own toolchain.

Optional TAP suites (`test-glob`, a glob of `*-test.tal` files) run through the `@meri-imperiumi/pi-uxn` harness via npm; make-tier apps that already run their own suites through make simply list the target.

### Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `make-targets` | `""` | Make targets to run; empty selects the generic tier |
| `entry` | `rom/main.tal` | Generic-tier entry `.tal` |
| `assembler-rom` | vendored Drifblim | Generic-tier assembler ROM override |
| `make-env` | `""` | Multiline `KEY=VALUE` exported into the build/test steps |
| `rom-path` | `""` | The app's ROM, for metadata validation and artifact upload (make tier; generic tier derives it from `entry`) |
| `check-metadata` | `auto` | `auto`, `volvelle` or `no` — see below |
| `test-glob` | `""` | TAP test glob for the pi-uxn harness |
| `install-command` | `""` | Dependency install command (default: `npm ci` when a lockfile exists) |
| `artifact-name` | `""` | When set, uploads the ROM (plus `.rom.sym` when present) as a named artifact |
| `ci-repo` / `ci-ref` | this repo / `main` | Where the toolbox itself is checked out from |
| `node-version` | `24` | Node for the TAP harness |
| `uxncli-source` | `vendor/uxn` | Directory containing `uxncli.c` (composite action only) |

### Metadata validation (`check-metadata`)

- `auto` — if the ROM carries the metadata prologue (`a0 hb lb 80 06 37` at `|0100`), the block is parsed (the four newline-separated strings plus the tag/value fields) and reported; a metadata-less ROM passes untouched.
- `volvelle` — additionally hard-requires field `56` = `0050` (Varvara 80K), field `57` = `0064` (Volvelle 100K), field `58` (the utility bundle degree, app.md §7.1) and field `a0` (the action-vocabulary manifest). Use this for anything claiming the Volvelle utility bundle shape.
- `no` — skip the step.

### Publishing the ROM as an artifact

Set `artifact-name` and the workflow uploads the located ROM — and its `.rom.sym` when one sits next to it — via `actions/upload-artifact@v4`:

```yaml
jobs:
  ci:
    uses: bergie/uxn-ci/.github/workflows/ci.yml@main
    with:
      make-targets: "rom check test lint vendor"
      rom-path: "rom/edit.rom"
      check-metadata: "volvelle"
      artifact-name: "edit.rom"
```

The artifact then appears on the workflow run summary page, ready to download or fetch from another job with `actions/download-artifact@v4`:

```yaml
  size-report:
    needs: ci
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: edit.rom
      - run: wc -c edit.rom
```

## The reusable `release.yml` workflow

Publishes a release from a Kelvin tag (e.g. `90K` or `v90K`). It verifies the tag against the ROM's own bundle degree (metadata field 58 — a `v90K` tag on a 90K ROM), builds through the optional `make-targets`, packs a **deterministic ustar bundle** (sorted entries, zeroed mtime/uid/gid, no compression — identical trees produce byte-identical archives, app.md §268) and attaches the bundle, its sha256, the bare `.rom` and the `.sym` to a GitHub release.

Caller side:

```yaml
on:
  push:
    tags: ["v*K", "*K"]

jobs:
  release:
    permissions: { contents: write }
    uses: bergie/uxn-ci/.github/workflows/release.yml@main
    with:
      make-targets: "check test"
      bundle-paths: "README.md CHANGELOG.md SPEC_VERSION LICENSE rom vendor"
```

`bundle-paths` lists what goes into the tar (default: the §6.8 disassembly set); paths that don't exist in the app repo are dropped silently, so optional directories like `graphs/` need no extra configuration. Pass `rom-path` when the released ROM isn't the entry's basename (e.g. `rom/edit.rom`); the generic tier derives it from `entry`.

## The composite action (`action.yml`)

For pipelines that want neither reusable workflow: builds `uxncli` from the vendored source onto `PATH` and verifies the vendored Drifblim ROM hash.

```yaml
- uses: bergie/uxn-ci/action@main
```

## Updating the pins

Re-vendoring means replacing the file and recomputing its `sha256` in `vendor/vendor.json`:

```sh
shasum -a 256 vendor/uxn/uxncli.c vendor/drifblim.rom
```

A hash left stale is caught immediately — every workflow run verifies the Drifblim ROM before using it. Keep a one-line justification in each entry (license compatibility with EUPL-1.2); the pin audit is the review point for vendor drift.
