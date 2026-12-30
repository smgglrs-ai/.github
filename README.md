# smgglrs-ai/.github

The org's reusable workflow set. Four `workflow_call`-shaped workflows
generalizing the verification/CI machinery that each repo currently carries
as private near-duplicates (source of truth: org issue
[smgglrs-ai/org#5](https://github.com/smgglrs-ai/org/issues/5)):

| Workflow | Generalizes | Sources |
|---|---|---|
| [`kani-matrix.yml`](.github/workflows/kani-matrix.yml) | the self-maintaining plan-job Kani matrix (enumerate `#[kani::proof]` by grep, singleton-shard, empty enumeration hard-fails) | tempura `kani.yml`, synthos `verification.yml` |
| [`tlc.yml`](.github/workflows/tlc.yml) | TLC model checking, made strictly more fail-closed | synthos `verification.yml` (the only CI TLC today) |
| [`zola-pages.yml`](.github/workflows/zola-pages.yml) | Zola build + Pages deploy | tempura/zeolite/dashi `pages.yml` (~40-line triplicate) |
| [`cargo-deny.yml`](.github/workflows/cargo-deny.yml) | the supply-chain gate | noren `ci.yml` `deny` job + `deny.toml` |

Plus `deny.toml` at this repo's root: the shared default supply-chain
policy (noren's policy with its repo-specific advisory exceptions removed).

## STATUS: tlc.yml + kani-matrix.yml + cargo-deny.yml adopted; zola-pages has its first consumer

**Consumer map** (evidence thread: [smgglrs-ai/org#5](https://github.com/smgglrs-ai/org/issues/5)):

| Workflow | Consumer | State |
|---|---|---|
| `tlc.yml` | tempura | **WIRED 2026-12-25** — first CI run green (tempura run 51845649977: `Checked 4 specs, 0 failures`; BatchScheduler 8,030,622 generated / 274,614 distinct in 14.5 min on the 2-core runner, counts identical to the laptop pre-check). dashi: reviewed diff posted on org #5, landing pending the repo-dashi lease. synthos: candidate to unify on the shared workflow (its in-repo TLC still runs; the shared one is strictly tighter — its silently-skipped variant cfgs would hard-fail and need declaring). |
| `kani-matrix.yml` | collectives | **WIRED 2026-12-26** (`@v2` — the install-cache race fix pin; org #7's collectives flip; the 9 tp-ring harnesses + 3-entry SKIP table). |
| `zola-pages.yml` | tempura | **WIRED 2026-12-29** (org #9 sweep's R9 rider) — first run green (tempura run 52624238320 on `e65fa46e`: the adidoks-submodule docs build + deploy through the shared workflow, semantics identical to the retired 38-line private copy). dashi/zeolite/org `pages.yml` + noren `deploy-site.yml` remain private. |
| `cargo-deny.yml` | openai-wire, collectives, synthos, zeolite, model-hub | **WIRED on `@v6`** (org #9 sweep → the 2026-12-30 `@v6` bump, this repo commit 9964ba5). All five green on the CURRENT revision, each `advisories ok, bans ok, licenses ok, sources ok` with the container defaulting its toolchain to the 1.101.0 floor: model-hub 52743590758, openai-wire 52743665615, collectives 52743716890, synthos 52743768449, zeolite 52743821414. tempura keeps the SAME four-section fail-closed check via its IN-TREE job for now: the mount constraint DIED with R2's cuda-oxide git-dep conversion (tempura#55, merged `2de320d7`), and the toolchain-age blocker DIED with `@v6` — the remaining flip premise is tempura's OWN `rust-toolchain.toml` pin (nightly-2026-04-03 = 1.96-nightly, below model-hub's rust-version 1.98; the container honors the caller's pin over the floor — observed in synthos's `@v6` run, whose nightly-2026-12-21 override won). The flip rides tempura's toolchain-pin round (org #9 ruling 1, staged + x86_64-certified). noren keeps its in-tree config; konro is the parallel epic's. |

**An unrun workflow remains a vacuous pass**: coverage is claimed only for
wired consumers with an observed run. Each workflow's fail-closed semantics
were dry-run against the reference repos' source trees (validation section
below); `tlc.yml` has additionally now executed green on a GitHub runner.

## Versioning

Callers reference this repo by ref. The tags:

- `@v1` … `@v6` — plain git tags, one per caller-visible change
  (`v2`: the kani-matrix parallel-shard install-cache race fix; `v3`:
  the cargo-deny `policy-ref` fix — see below; `v4`: the cargo-deny
  container-relative config path fix — see below; `v5`: the cargo-deny
  `submodules` input — caller graphs resolving through submodules need
  the submodule present for cargo metadata; `v6`: the cargo-deny
  `rust-version` input — the container's toolchain floor raised to the
  org's 1.101.0, clearing org #10 R2's recorded MSRV blocker — see
  below). Callers pin the tag they were wired against (collectives'
  kani call pins `@v2`) and bump deliberately.
- `@<commit-sha>` — immutable, for callers that want reproducible CI.

The shared-default `deny.toml` for cargo-deny callers is checked out at
the `policy-ref` input (default: the tag the workflow revision ships
in). `github.action_ref` does NOT expose the caller's pin from inside
the callee — it is the ref of the *action a step executes* and is
empty in `run:` steps (the `v3` bug, found by openai-wire's adoption
run 52533473151) — so a caller wanting an exactly-reproducible policy
passes the SAME SHA as both its `uses:` pin and `policy-ref`. When
cutting a new tag, bump the `policy-ref` default in the same commit.

Two more cargo-deny contract notes (both found by the same adoption
run, second red 52534113893): the config path handed to the action
MUST be workspace-RELATIVE — the action runs cargo-deny inside a
Docker container where the runner workspace is mounted at
`/github/workspace`, so runner-side absolute paths do not exist there;
and cargo-deny 0.21 SILENTLY falls back to its empty-default config on
a missing `--config` path (a fail-open quirk worth an upstream issue —
owner-gated), so the workflow hard-fails in its resolve step if the
policy file is absent rather than trusting cargo-deny to notice.

## kani-matrix.yml — the self-maintaining Kani matrix

One call verifies ONE cargo package. The `plan` job enumerates every
`#[kani::proof]` harness under `harness-dirs` by grep and emits a
singleton-shard matrix; the `verify` matrix job runs
`cargo kani --package <package> <kani-args> --harness ...` per shard.

**Why grep:** `cargo kani list` cannot run on workspaces that reject
`--ignore-global-asm` (tempura's gemm→pulp global-ASM dependency). The
grep reads the same source cargo kani compiles, so it is the source of
truth: every harness found lands in exactly one shard and **a new harness
cannot be silently skipped**.

**Fail-closed contract:** empty enumeration, a SKIP entry naming a
nonexistent harness, all-harnesses-skipped, invalid `skip-harnesses`
JSON, a nonexistent harness-dir, and >256 runnable harnesses (GitHub's
matrix limit) each hard-fail the `plan` job, which blocks every shard.

**One harness per shard is deliberate** (tempura run 217): the
gguf/dequant class exceeds 2h per harness on a GH runner, and pairing can
stack two slow harnesses past any budget.

| Input | Required | Default | Notes |
|---|---|---|---|
| `package` | yes | — | cargo package name |
| `harness-dirs` | yes | — | space-separated dirs the grep enumerates |
| `kani-version` | no | `0.67.0` | the tempura/synthos CI pin |
| `kani-args` | no | `-Z unstable-options --ignore-global-asm` | add `-Z stubbing` when the crate uses `#[kani::stub]` |
| `skip-harnesses` | no | `{}` | JSON `{"harness": "recorded reason"}` — skipped LOUDLY; a new harness is never in this set |
| `timeout-minutes` | no | `300` | per-shard timeout |
| `checkout-path` | no | `.` | set for sibling-layout path-deps (tempura: `smgglrs-ai/tempura`) |
| `submodules` | no | `false` | recursive submodule checkout |
| `rust-toolchain` | no | `""` | rustup toolchain to install first (synthos pins a nightly) |
| `extra-checkout-repository` / `extra-checkout-path` | no | `""` | sibling checkout, e.g. `NVLabs/cuda-oxide` |
| `cache-target` | no | `false` | also cache `target/` |

Caching: cargo home + the `~/.kani` toolchain, keyed on the caller's
lockfile + the Kani version (synthos's lockfile-cache semantic, extended
to the toolchain download).

**Caller decides WHEN; this workflow decides WHAT.** The paths-filter
classification (tempura's `changes` job) stays in the caller — it is
repo-specific. A tempura-shaped caller:

```yaml
jobs:
  changes:
    # dorny/paths-filter as in tempura's kani.yml ...
  kani-kernels:
    needs: changes
    if: needs.changes.outputs.tempura-kernels == 'true'
    uses: smgglrs-ai/.github/.github/workflows/kani-matrix.yml@v1
    with:
      package: tempura-kernels
      harness-dirs: kernels/src
      checkout-path: smgglrs-ai/tempura
      extra-checkout-repository: NVLabs/cuda-oxide
      extra-checkout-path: NVLabs/cuda-oxide
  kani-engine:
    needs: changes
    if: needs.changes.outputs.tempura-engine == 'true'
    uses: smgglrs-ai/.github/.github/workflows/kani-matrix.yml@v1
    with:
      package: tempura-engine
      harness-dirs: engine/src
      kani-args: "-Z unstable-options -Z stubbing --ignore-global-asm"
      skip-harnesses: |
        {"page_roundtrip_arbitrary": "CBMC OOMs in propositional reduction; see tempura docs/status UPDATE 4/5"}
      checkout-path: smgglrs-ai/tempura
      extra-checkout-repository: NVLabs/cuda-oxide
      extra-checkout-path: NVLabs/cuda-oxide
```

Note for tempura adoption: its `kani-kernels` job today runs the whole
package in ONE ~100-min job; matrix-verifying it means one shard per
harness (~130 jobs — safe but queue-heavy). That trade-off is tempura's
adoption-time call, not this repo's.

## tlc.yml — TLC model checking

Closes the manual-TLC vacuous-pass gap: tempura and dashi hold TLA+
specs that are checked by hand, so a spec that stops verifying fails no
CI run. This workflow runs them.

Two run-set modes:

- **manifest** (`configs` non-empty): explicit JSON array of
  `"Module:Cfg"` pairs. For variant configs pairing with a base spec and
  for repos with deliberately-broken non-vacuity companions on disk.
- **auto** (`configs` empty): every `*.cfg` runs against its sibling
  `<stem>.tla` unless its name ends with a declared `skip-suffix`.
  Self-maintaining: a NEW cfg with a sibling `.tla` is picked up
  automatically.

**Fail-closed contract** (strictly tighter than synthos's, which silently
skipped `.cfg` files without a sibling `.tla`): zero runnable configs,
missing manifest files, an undeclared cfg without a sibling `.tla`,
invalid `configs` JSON, a nonzero TLC exit (pipefail — synthos's `tee`
could swallow it), `Error:` in a log, or a log missing
`Model checking completed` each fail the job.

| Input | Required | Default |
|---|---|---|
| `spec-dir` | yes | — |
| `configs` | no | `[]` (auto mode) |
| `skip-suffixes` | no | `-large,-balanced,-fast,-minimal` |
| `tla-tools-version` | no | `1.8.0` |
| `workers` | no | `auto` |
| `timeout-minutes` | no | `60` |

Concrete shapes for the three TLA+ repos:

```yaml
# tempura — variant configs pair with a base .tla; auto mode would
# hard-fail on KvTransferLiveness.cfg (no sibling .tla), so use the manifest:
jobs:
  tlc:
    uses: smgglrs-ai/.github/.github/workflows/tlc.yml@v1
    with:
      spec-dir: tla
      configs: '["BatchScheduler:BatchScheduler", "KvTransfer:KvTransfer",
                 "KvTransfer:KvTransferLiveness", "SpeculativeDecoding:SpeculativeDecoding"]'

# dashi — same manifest shape; the deliberately-broken non-vacuity
# companions (DpStepBroken/Lossy/Stutter) stay OUT of the gate:
#   configs: '["DpStep:DpStep", "DpStep:DpStepLiveness", "DpStep:DpStepN3",
#              "DpStep:DpStepN3Liveness", "DpStep:DpStepN3Rich"]'

# synthos — auto mode reproduces its current suffix-skip convention:
#   spec-dir: formal/tla
#   (default skip-suffixes already match)
```

## zola-pages.yml — Zola docs + Pages

Carries the triplicated `pages.yml` semantics verbatim, parameterized on
the only three things that differ. Inputs: `docs-dir` (default `docs`),
`zola-version` (default `0.19.2`), `submodules` (default `true`; zeolite
passes `false`). The caller owns the trigger (`on.push.paths: docs/**`,
`workflow_dispatch`) and MUST grant the Pages permissions
(`contents: read`, `pages: write`, `id-token: write`) and enable Pages
with source "GitHub Actions" — token permissions cannot exceed what the
caller grants. Bounded 15-min job timeouts added (sources had none).

```yaml
# caller repo .github/workflows/pages.yml
on:
  push:
    branches: [main]
    paths: ['docs/**']
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  pages:
    uses: smgglrs-ai/.github/.github/workflows/zola-pages.yml@v1
```

## cargo-deny.yml — the supply-chain gate

noren's `deny` job generalized: the EmbarkStudios action pinned by
commit SHA (`70f8153…` = v2.1.2), checking advisories, bans, licenses and
sources. Inputs: `command` (default noren's `check advisories bans
licenses sources`), `config`, `arguments` (default `--all-features`),
`manifest-path`, `submodules` (default `false`; synthos passes
`recursive`), `policy-ref` (default: the tag this workflow revision
ships in), `rust-version` (default `1.101.0` — see the toolchain note).

**Config resolution:** an explicit `config` input (caller-repo path) is
validated to exist and used; an empty `config` checks out this repo's
`deny.toml` at the SAME ref the caller referenced. The shared default
ships an **empty advisory ignore list** — no vulnerability may be ignored
globally. A repo needing tracked unmaintained-crate exceptions (noren
today) copies the default in-tree, extends `ignore` with one commented
entry per advisory, and passes `config: deny.toml`.

**Toolchain floor (v6):** the action's Docker image is built
`FROM rust:1.85.0-alpine3.20` in *every* release (v2.1.2 through v2.1.5
and current main — bumping the action SHA buys a newer cargo-deny,
never a newer rustc), and an UNPINNED caller's cargo metadata resolves
under that rustc. A dep with `rust-version >= 1.98` (model-hub)
hard-fails the resolve — tempura's in-tree gate hit exactly this
(org #10 R2, issuecomment-8219684112). The workflow's `rust-version`
input (default `1.101.0`, the org floor — the owner's 2026-12-30 "most
recent stable" ruling, org #9) forwards to the action's own
`rust-version` input, which runs `rustup default` inside the container
before cargo-deny; the floor is evidenced installable there (openai-wire
run 52705915782 installs 1.101.0 musl and goes green). A caller repo's
`rust-toolchain.toml` OVERRIDES the floor for the workspace resolve (the
entrypoint's unconditional `rustup show || rustup toolchain install`
installs the repo's pin — same run): the floor covers the unpinned
class; a caller pinning below a dep's MSRV fails on its own pin and
owns the fix. Pass `rust-version: ''` to opt into the raw container
toolchain (1.85.0 — the blocker class).

```yaml
# noren-shaped caller (keeps its in-tree exceptions):
jobs:
  deny:
    uses: smgglrs-ai/.github/.github/workflows/cargo-deny.yml@v1
    with:
      config: deny.toml
# everyone else: no `with:` — the shared default applies.
```

## Concurrency, permissions, and other GitHub caveats

- GitHub may ignore workflow-level `concurrency` in CALLED workflows —
  callers that need supersede behavior should declare their own
  `concurrency` block (both shapes are shown above).
- This repo is **public** (required for the org profile README in
  `profile/`). Reusable workflows in public repos are callable by any
  GitHub repo; they act only on the caller's checkout plus this repo's
  own public content, so nothing is exposed. The org's repos are public
  as well, so workflow YAML here mirrors no private internals.

## Validation state (2026-12-24, laptop)

- `actionlint` 1.7.7: zero diagnostics across all four workflows
  (workflow_call shapes, typed inputs, expression contexts).
- All four parse as YAML; `deny.toml` parses as TOML and keeps noren's
  section semantics minus its advisory exceptions.
- The kani `plan` enumeration script was extracted from the shipped YAML
  and dry-run read-only against tempura: 61 `#[kani::proof]` harnesses in
  `engine/src` + 215 in `kernels/src` (the grep tracks today's tree; the
  last recorded CI count, 25 engine harnesses, predates the MLA/gemma4/
  qwen4/net_transfer work). All fail-closed paths fire: bogus SKIP entry,
  missing dir, invalid JSON, all-skipped each hard-fail; a partial skip
  skips loudly and emits the matrix JSON.
- The TLC resolver was extracted and dry-run against all three TLA+
  repos. tempura auto mode correctly REFUSES
  `KvTransferLiveness.cfg` (variant cfg, no sibling `.tla` — synthos's
  CI silently skips this class); its manifest resolves all 4 runs. dashi
  auto mode refuses the four variant cfgs; its manifest resolves exactly
  the 5 real gates, keeping the deliberately-broken non-vacuity
  companions out. synthos auto mode with default suffixes refuses its
  `-negative/-hetero/-migrate` variants (silently skipped by its own CI
  today); with them declared it resolves 52 runs. Missing manifest
  files, invalid JSON, and zero-runnable each hard-fail.
- The TLC run-loop executed REAL TLC (tla2tools 1.8.0) through the
  shipped bash: tempura's BatchScheduler goes green (134 distinct
  states, no errors); dashi's deliberately-broken DpStepBroken goes red
  — the gate is non-vacuous end-to-end. This run caught and fixed a
  real bug: the loop's final `[ $FAILED -gt 0 ] && exit 1` returned
  failure even on success (synthos's original masked it with a trailing
  echo); it is now an explicit `if`/`exit 1`.
- **No workflow has executed on a GitHub runner. Adoption-pending.**
