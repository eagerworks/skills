# ci-speed

A portable agent skill that makes a project's **GitHub Actions CI as fast as possible without letting it lie**. It measures real run history, splits every job into waiting, setup, and running time at p50 and p95, and turns that into an ordered plan — biggest bucket first. Then, only when asked, it carries out one plan item at a time as its own small PR with before/after numbers from real runs. Stack-aware for Node/TypeScript, Rails, and Python. Works with Claude Code, Cursor, GitHub Copilot, Codex, Amp, and any agentic coding tool that can read markdown files.

Default target: a PR gets its result in **under 1 minute at the median and under 2 minutes at p95**.

## What it covers

- Three rules that outrank speed: the full suite runs before anything reaches the default branch (merge queue); never hide failures (no retries, `continue-on-error`, wider timeouts, or skips); never check less (lint rules and required checks only stay or grow)
- An audit of the last N runs (default 150) via `gh`: waiting / setup / running per job at p50/p95, the PR critical path, cache hit rates, re-runs and other flake signals, and billable minutes
- Budgets for every bucket — waiting < 5 s, setup < 15 s, slowest job < 35 s, lint < 1 s, format < 1 s, typecheck < 5 s, test shard < 30 s, local hooks < 9 s — and a way to fail any job that goes over once it's under
- Fix guides: concurrency cancel on PR branches, warm runners, toolchain images, cache seeding from the default branch so PR caches hit > 95 %, blobless clone, parallel jobs with no required job waiting on another, one job that reports every small failure, merge queue
- Sharding (cores before shards, a throwaway DB per shard, balance from default-branch timings, prove every file ran) and diff-based test selection with a mandatory red-check
- Test hygiene: isolation, random order, and a two-week evidence log that separates caught regressions from change detectors — deletion is always a human's call, and tests for authorization, privacy, migrations, or concurrency are never proposed for deletion
- Stack guides with fast default tools — bun, oxlint, oxfmt, TypeScript 7, `bun test` for Node/TS; bootsnap, parallel tests and per-worker DBs for Rails; uv, ruff, pytest-xdist for Python — each adopted only after a side-by-side run shows parity
- One list of everything that needs an account, a secret, or a bigger bill, with expected monthly cost, and total CI time and cost before and projected after

## How it writes

| Phase | Writes |
|---|---|
| Audit + plan | One file: the report, printed in chat and saved to `docs/ci-speed-audit.md` (overwritten, never committed) |
| Execute (only when you ask for a specific item) | One branch and one PR per item, opened via the `create-pr` skill |

It never changes repo settings, required checks, runner accounts, secrets, or billing, and never merges.

## Layout

```
SKILL.md                         # hub: rules, phases, budgets, gotchas (agent entrypoint)
references/
  audit-workflow.md              # gh commands, bucket math, p50/p95, flake and cache signals, cost
  rules-and-budgets.md           # the three rules and every budget; enforcing a budget
  waiting-and-runners.md         # concurrency cancel, runner choice, warm machines
  setup-and-caching.md           # toolchain images, cache seeding from main, blobless clone
  pipeline-shape.md              # parallel jobs, aggregated checks job, merge queue
  sharding-and-selection.md      # cores, shards, per-shard DBs, selection + red-check
  test-hygiene.md                # isolation, random order, evidence log, protected tests
  local-hooks.md                 # pre-commit / pre-push that match CI
  execution.md                   # phase 3: one item, one PR, before/after, side-by-side
  output-format.md               # the report
  config.md                      # .eagerworks/ci-speed.json schema
  stacks/node-ts.md
  stacks/rails.md
  stacks/python.md
assets/
  ci-speed-audit.md              # report template → docs/ci-speed-audit.md
  ci-speed.example.json          # starter config
  budget-check.yml               # fail a job over its budget
  pr-numbers.md                  # before/after section for each PR
```

## Configuration

Zero configuration required. To change budgets, the number of runs analyzed, the report path, keep an existing tool (with a reason), or turn off test selection, add `.eagerworks/ci-speed.json` — see [`references/config.md`](references/config.md) and [`assets/ci-speed.example.json`](assets/ci-speed.example.json). Every override is disclosed in the report footer.

## Requirements

- GitHub Actions (other CI providers aren't covered in this version)
- An authenticated `gh` CLI with read access to Actions on the repo

## Install

See the [collection README](../../README.md#install). In short:

```bash
npx skills add eagerworks/skills --skill ci-speed
```
