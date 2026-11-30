# CI Speed — Pipeline Shape

## Lint, typecheck, build, and tests run in parallel

```yaml
jobs:
  checks:   # lint + format + typecheck + small checks, one job
  build:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
```

- ✅ No `needs:` between required jobs. PR time = the slowest job, not the sum.
- ❌ `test` that `needs: [lint]` "to save minutes" — it adds lint's full time to every PR. Spend the minutes; budget the time.
- A deploy/preview job may `needs` the checks — it isn't a required check.

## Fold the small checks into one job that lists every failure

Lint, format, typecheck, and other sub-second checks each paying 10–15 s of setup is waste. Put them in one job, but **every step runs and the job reports all failures**, not just the first:

```yaml
checks:
  steps:
    - uses: actions/checkout@v4
    - # setup …
    - name: lint
      id: lint
      run: bun lint
      continue-on-error: true      # only to keep running; the final step fails the job
    - name: format
      id: format
      run: bun fmt --check
      continue-on-error: true
    - name: typecheck
      id: typecheck
      run: bun check
      continue-on-error: true
    - name: report
      if: always()
      run: |
        failed=""
        [ "${{ steps.lint.outcome }}" = failure ] && failed="$failed lint"
        [ "${{ steps.format.outcome }}" = failure ] && failed="$failed format"
        [ "${{ steps.typecheck.outcome }}" = failure ] && failed="$failed typecheck"
        [ -z "$failed" ] || { echo "::error::failed:$failed"; exit 1; }
```

This is the one acceptable use of `continue-on-error` — the job still fails. A task runner that runs everything and aggregates (`hk check`, `lefthook run`, `make -k`) is equally fine. If the folded job turns red, the check summary must name every failing sub-check.

Folding must never drop a check from what's required (rule 3): if `lint` was a required status check and is now a step in `checks`, `checks` must become required in the same change — list the required-check update for the human.

## Merge queue

```yaml
on:
  pull_request:
  merge_group:
```

The `merge_group` run executes the full suite (no selection, all shards). Required checks must report on `merge_group` events too, or the queue stalls. Enabling the queue is a repo setting → "needs an account" list.

## Matrix hygiene

- Don't matrix over OS/version combinations the project doesn't ship to; each cell costs minutes and waiting.
- `fail-fast: false` on test shards so one red shard doesn't cancel the others and hide their failures.
