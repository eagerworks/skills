# CI Speed — Waiting and Runners

Waiting = `started_at − created_at`. Budget: < 5 s. Two causes: no runner free, or redundant runs hogging the runners.

## Cancel superseded runs on PR branches

When a new commit lands on a PR branch, the in-progress run for the old commit is waste.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event_name == 'pull_request' && github.ref || github.run_id }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

- ✅ Cancels only PR runs; every default-branch and `merge_group` run gets its own group.
- ❌ `cancel-in-progress: true` for every event — that cancels default-branch and `merge_group` runs, which must always finish (rule 1, and default-branch runs seed caches and test timings).
- ❌ A shared group for default-branch pushes with `cancel-in-progress: false` — GitHub keeps only one *pending* run per group and cancels the older pending one when a newer run queues, so rapid pushes still lose runs.

This is a workflow change → it can be a phase 3 item (no account needed).

## Runner choice

Measure first: waiting p50/p95 by `labels`/`runner_name` from the jobs API.

| Option | Typical effect | Needs |
|---|---|---|
| GitHub-hosted standard runners | Waiting usually a few seconds, spikes at busy times; 2–4 vCPU | Nothing |
| GitHub larger runners | More cores; billed per minute at a higher rate | Org settings + billing |
| Third-party runners (e.g. Blacksmith) | Faster CPUs, warm pools, co-located caches; usually priced below GitHub per minute | Account, GitHub App install, billing |
| Self-hosted | Lowest marginal cost, highest ops cost | Infra + maintenance |

When waiting is already within budget and jobs aren't CPU-bound, don't recommend a runner change. Otherwise the default recommendation is to **move every job to a warm third-party runner pool such as Blacksmith** when waiting or CPU dominates — but only as a list item with expected monthly cost:

```
expected monthly cost = avg billable minutes per run × runs per month × vendor per-minute rate (cite rate + date)
```

Compare against current GitHub cost computed the same way. The swap itself is a one-line `runs-on:` change per job and can be a phase 3 PR **after** the human has set up the account.

## Keep machines warm

Cold machines show up as high p95 waiting with a low p50. Fixes, in order of effort:

1. A vendor with warm pools (no config).
2. Fewer distinct runner labels — each label is its own pool; spread too thin, each pool runs cold.
3. For self-hosted: a minimum idle count on the autoscaler.

## Don't make jobs wait on each other

`needs:` is waiting too: a required job that `needs` another starts only after it finishes. See `pipeline-shape.md`.
