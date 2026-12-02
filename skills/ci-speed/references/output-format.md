# CI Speed — Report Format

The report is printed in full in chat and saved verbatim to `docs/ci-speed-audit.md` (template: `assets/ci-speed-audit.md`). Sections, in order:

## 1. Header

Repo, default branch, date, runs analyzed (n per group: PR / default branch / merge queue), date range, stacks detected.

## 2. Headline

```markdown
| Metric | p50 | p95 | Budget | Status |
|---|---|---|---|---|
| PR result (required checks) | 4m12s | 7m50s | 60s / 120s | ❌ |
```

Plus one sentence: which bucket is biggest and what item 1 is.

## 3. Buckets per job

```markdown
| Job | Runs | Waiting p50/p95 | Setup p50/p95 | Running p50/p95 | Required | Needs |
|---|---|---|---|---|---|---|
| test (shard 1) | 148 | 3s / 41s | 52s / 1m30s | 2m40s / 3m55s | yes | lint |
```

Below it: totals by bucket across the PR critical path ("waiting 18 %, setup 34 %, running 48 %"), and the step-classification notes (which steps you counted as setup).

## 4. Honesty findings

Retries, re-run counts (`attempt > 1`), `continue-on-error`, skipped/focused tests, raised timeouts, required checks missing from `merge_group`. Each with evidence (file:line, run URL). These become plan items too — rule 2 says they go.

## 5. Plan

Ordered by the bucket they cut, biggest first; honesty items placed where their fix lands (fixing a flake often removes a retry that inflates p95).

```markdown
| # | Item | Bucket | Evidence | Expected saving (PR p50 / p95) | Effort | Needs human? | Status |
|---|---|---|---|---|---|---|---|
| 1 | Seed dependency cache from main | Setup | PR cache hit 12 % (n=40); setup p50 52s | −35s / −70s | S | no | — |
| 2 | Move jobs to warm runners | Waiting | waiting p95 41s | −5s / −35s | S | yes — account | — |
```

Expected savings are estimates and say how they were derived. Status is updated with PR links in phase 3.

## 6. Needs an account, a secret, or a bigger bill

One list, so the human can approve it in one go:

```markdown
| Item | Why | What the human does | Expected monthly cost | vs. today |
|---|---|---|---|---|
| Blacksmith runners | waiting p95 41s, CPU-bound tests | create account, install GitHub App | ~$X (minutes × rate, rate as of <date>) | today ~$Y on GitHub-hosted |
| Merge queue on main | rule 1 | enable in branch rules, require `checks`, `test`, `shards-complete` | $0 | — |
```

## 7. Totals: before and projected after

```markdown
| | Before | Projected after |
|---|---|---|
| PR result p50 / p95 | 4m12s / 7m50s | ~55s / ~1m50s |
| CI minutes per month | 18,400 | ~9,100 |
| CI cost per month | ~$Y | ~$Z |
```

The report always ends with this table.

## 8. Footer

Disclosures: config overrides (`budgets`, `tools.keep`, `selection.enabled: false` …), anything ⚪ unverifiable (branch protection unreadable, billing unreadable) with the exact question for a human, and local command timings if run.
