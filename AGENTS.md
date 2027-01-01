# AGENTS.md — smgglrs-ai/.github

The org's reusable workflow set: four `workflow_call`-shaped workflows
(`cargo-deny`, `kani-matrix`, `tlc`, `zola-pages`) generalizing the
verification/CI machinery the org's repos used to carry as private
near-duplicates, plus the shared `deny.toml` supply-chain default
(source of truth: smgglrs-ai/org issue 5). This repo has NO CI of its
own — its workflows are called by other repos, never triggered
directly — and consumers pin `vN` tags: when cutting a tag, bump the
`policy-ref` default in the same commit. The workflow files are
load-bearing for every consumer (see README.md's consumer map);
check it before changing semantics.

## The commit gate

Org practice 22 (the owner's 2027-01-01 tool-gating ruling, landed at
smgglrs-ai/org commit `@e8b7581`): every repo's
fmt/clippy/actionlint-class set gates COMMITS via a tracked
`.githooks/` directory; `--no-verify` is forbidden for agent commits.

Setup (once per clone):

```sh
git config core.hooksPath .githooks
```

Gate set: **actionlint on staged `.github/workflows/*.yml`** (this
repo has no CI of its own to mirror — the gate is its own surface).
Fails closed: a missing actionlint blocks the commit with the install
one-liner (v1.7.7).

## The record

No docs/status convention here — the smgglrs-ai/org issue-10 board
comment + commit messages are the round record. Do not invent a
status file.
