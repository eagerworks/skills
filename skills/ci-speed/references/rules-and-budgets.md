# CI Speed — Rules and Budgets

## The three rules

### 1. The full suite runs before anything reaches the default branch

PR feedback may be narrowed (selection, see `sharding-and-selection.md`); what merges may not. The full suite runs in one of:

- ✅ a **merge queue** — the workflow listens to `merge_group` and the queue is required on the default branch;
- ✅ a required check on the PR that always runs the full suite (acceptable when there's no queue yet — slower, but honest).

```yaml
on:
  pull_request:
  merge_group:       # full suite runs here before merge
  push:
    branches: [main] # also seeds caches and records test timings
```

Turning the merge queue on is a repo setting → it goes on the "needs an account / secret / bill" list, not done by the skill.

### 2. Never hide failures

| ❌ Hides a failure | ✅ What to do instead |
|---|---|
| `continue-on-error: true` on a check | Fix the check or make it non-required with a stated reason the human approves |
| Retry actions, `--retries`, `rspec-retry`, `pytest-rerunfailures`, `jest.retryTimes` | Find the race / shared state / network call; see `test-hygiene.md` |
| Raising `timeout-minutes` | Find why it's slow; the timeout is a guard, not a budget |
| `.skip`, `xit`, `@pytest.mark.skip`, deleting the test | Fix it; deletion is a human's call with evidence |

A check that needs a retry has a bug. The audit counts re-runs (`run_attempt > 1`) as evidence.

### 3. Never check less

Lint rules and required checks only stay or grow. Concretely:

- A tool swap (ESLint → oxlint, Prettier → oxfmt/Biome, flake8 → ruff) lists every rule the new tool doesn't cover. Each gap is either closed (equivalent rule turned on, or the old tool kept for just those rules) or kept — never silently dropped.
- When the new linter offers more rules than the old config used, **turn on every rule you can** that the codebase passes or can be auto-fixed to pass.
- Folding several jobs into one is fine; the folded job must still report every failure (no fail-fast between its steps).

## The budgets

| Bucket | Default | Why this number |
|---|---|---|
| PR result | p50 < 60 s, p95 < 120 s | Under a minute, people wait for it instead of context-switching |
| Waiting | < 5 s | Queue time is pure waste; a warm runner pool removes it |
| Setup | < 15 s | Toolchain in the image + cache hit + blobless clone fits easily |
| Slowest required job | < 35 s | With setup < 15 s, leaves ~20 s of actual work per job; parallel jobs, not one long one |
| Lint | < 1 s | Native linters (oxlint, ruff) lint large repos in well under a second |
| Format | < 1 s | Same for native formatters, checking not writing |
| Typecheck | < 5 s | Native compiler (TypeScript 7) or incremental cache |
| Test shard | < 30 s | Shards are cheap once each has its own DB; add shards, not time |
| Local hooks | < 9 s | Above ~10 s people and agents bypass hooks |

Budgets are defaults. A repo overrides them in `.eagerworks/ci-speed.json` with a reason; the report footer discloses every override.

When a budget is unreachable for a measured reason (e.g. a Rails boot that takes 6 s alone), the report says so and states the achievable number — it never hides the miss.

## Enforcing a budget ("keep it fast")

Once a bucket is under budget, **fail any job that exceeds it**, so it stays fast. This is the opposite of a timeout: it fails *early* on regression instead of waiting longer.

- ✅ A final step that compares elapsed time to the budget and exits non-zero over it — `assets/budget-check.yml`.
- ✅ Per-command budgets in the command itself where the tool supports it.
- ❌ `timeout-minutes` set to the budget. A timeout kills the job without saying which part regressed, and the instinct when it fires is to raise it.
- Keep `timeout-minutes` as a coarse safety net (e.g. 10× budget) so a hung job doesn't burn an hour.

Add enforcement for a bucket only after it's under budget on real runs at p95 — enforcing a budget the job doesn't meet yet just turns CI red.
