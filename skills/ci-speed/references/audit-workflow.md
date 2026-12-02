# CI Speed — Audit Workflow

Phase 1 is read-only with one write: the report. This file is the procedure.

## Allowed vs. forbidden commands

| ✅ Allowed during the audit | ❌ Never during the audit |
|---|---|
| `gh run list`, `gh run view`, `gh api` GETs on runs, jobs, logs, branches, rulesets, caches | Any `gh api` call with `-X POST/PUT/PATCH/DELETE`, `gh run rerun`, `gh workflow run`, `gh cache delete` |
| Reading workflow files, hook config, manifests, lockfiles | Editing them |
| Running the project's lint / format check / typecheck / test **once**, non-interactively, to time them locally (only if `runCommands` is not `false`) | `bin/setup`, installs, migrations, `db:reset`, deploys, anything with `--force` or `--write` |
| `git log`, `git diff`, `git ls-files` | `git commit`, `git push`, branch creation |

Local timings are a sanity check only. The report's numbers come from CI runs.

## 1. Identify the repo and the default branch

```bash
gh repo view --json nameWithOwner,defaultBranchRef,visibility --jq '"\(.nameWithOwner) \(.defaultBranchRef.name) \(.visibility)"'
```

**Read workflows from the default branch, not the working tree.** The local checkout may be on an old feature branch whose workflows differ from what's running:

```bash
git fetch -q origin
git ls-tree --name-only origin/<default>:.github/workflows
git show origin/<default>:.github/workflows/ci.yml
```

## 1b. Required checks — rulesets and classic protection

Required checks can live in **repository rulesets** or in **classic branch protection**; check both. A 404 from the classic endpoint ("Branch not protected") doesn't mean nothing is required.

```bash
gh api repos/{owner}/{repo}/rules/branches/<default> \
  --jq '.[] | select(.type=="required_status_checks") | .parameters.required_status_checks[].context'
gh api repos/{owner}/{repo}/branches/<default>/protection \
  --jq '.required_status_checks.contexts[]?' 2>/dev/null
```

Note `strict_required_status_checks_policy` (ruleset) / `strict` (classic): when false, the merged result isn't tested before it lands.

## 2. Pull the last N runs (default 150)

```bash
gh run list --limit 150 \
  --json databaseId,workflowName,event,headBranch,headSha,status,conclusion,createdAt,startedAt,updatedAt,attempt \
  > /tmp/ci-speed-runs.json
```

Split them:
- **PR feedback** — `event == "pull_request"` (and `pull_request_target` if used).
- **Default branch** — `event == "push"` on the default branch.
- **Merge queue** — `event == "merge_group"`.

Report each group separately; the PR group is what the headline budget measures. If fewer than 30 PR runs exist, say so — p95 on a tiny sample is noise.

## 3. Pull jobs and steps for each run

```bash
for id in $(jq -r '.[].databaseId' /tmp/ci-speed-runs.json); do
  gh api "repos/{owner}/{repo}/actions/runs/$id/jobs?per_page=100&filter=all" --paginate \
    --jq '.jobs[] | {run_id, run_attempt, name, conclusion, runner_name, labels,
                     created_at, started_at, completed_at,
                     steps: [.steps[] | {name, number, started_at, completed_at, conclusion}]}'
done > /tmp/ci-speed-jobs.ndjson
```

Use only `status == completed` runs, and successful jobs for timings. Keep `run_attempt` (`filter=all` returns every attempt) — it's a flake signal (step 6).

The job set changes over the window (jobs get added, renamed, removed). Report per job name with its own n, and compute PR time over the job set the default branch runs **today**.

## 4. Bucket math, per job

| Bucket | Computation |
|---|---|
| **Waiting** | `started_at − created_at` (time the job sat queued for a runner) |
| **Setup** | from `started_at` to the start of the first **project** step — everything before it: `Set up job`, checkout, `setup-node`/`setup-ruby`/`setup-python`/`setup-uv`, cache restore, dependency install |
| **Running** | from the first project step to `completed_at` (includes post-steps like cache save — call them out if large) |

A **project step** runs the repo's own command (`bun lint`, `bin/rails test`, `pytest`, `npm run build` …). When a step name is ambiguous, read the workflow file to classify it, and list your classification in the report so a human can correct it.

Compute p50 and p95 per job per bucket, and for the whole PR:

- **PR time** = earliest `created_at` among the run's required jobs → latest `completed_at` among them. That's "how long until the PR has its result".
- Only **required** checks count toward PR time when they're known (branch protection / rulesets). If they're unreadable, use all jobs and mark the requirement ⚪.

```bash
# p50/p95 helper: pipe a column of seconds in
sort -n | awk '{a[NR]=$1} END {print "p50", a[int(NR*0.5)+1], "p95", a[int(NR*0.95)+1]}'
```

## 5. Find the critical path

Read `needs:` in each workflow. A required job that waits on another required job adds the first one's full time to PR time — that's a finding even when each job is within budget (budget: "no required job waits on another").

## 6. Flake and honesty signals

These are not speed findings but they gate the plan — rule 2 says no retries:

- Runs with `attempt > 1` — someone re-ran CI. Count them; list the jobs that failed on attempt 1 and passed later.
- Same `headSha` with both a failing and a passing run of the same workflow.
- `continue-on-error: true`, `retry`/`nick-fox/retry`-style actions, `--retries`, `--reruns`, `rspec-retry`, `pytest-rerunfailures`, `jest.retryTimes`, raised `timeout-minutes` in history (`git log -p -- .github/workflows`).
- Skipped or focused tests: `.skip`, `xit`, `xdescribe`, `.only`, `skip:`/`pending` in specs, `@pytest.mark.skip` without a linked reason.
- A job that runs on every PR but **isn't a required check** — a PR can merge with it red (rule 1). Making it required is a setting → "needs an account" list.
- `concurrency.cancel-in-progress: true` that also applies to default-branch pushes — count cancelled `push` runs on the default branch.
- Several checks as sequential steps in one job, where the first failure hides the rest (see `pipeline-shape.md`).
- **A green job whose log reports failures.** Read the test step log of a sample of *successful* test jobs, default-branch runs included, and look for the runner's failure summary:

  ```bash
  gh run view --job <job-id> --log | sed 's/\x1b\[[0-9;]*m//g' | grep -E 'Tests? .*failed|[0-9]+ failed|FAIL|failures?:'
  ```

  Strip ANSI colors first, or the grep misses. Any hit is a 🔴 honesty finding that goes first in the plan: every other number in the report assumes a red test makes a red job. Find when it started (the first run with failures in a green job) and how many tests fail on every run vs some runs. Measured on a Next.js app: the integration job had been green for 3 weeks with 3 tests failing every run, because a dependency's exit hook replaced the runner's exit code with 0.

Every one of these is a plan item to **remove** — after the cause of the flake is found.

## 7. Cache effectiveness

For each `actions/cache` (or `setup-*` built-in cache) step, read the step log of a sample of PR runs:

```bash
gh run view <run-id> --log --job <job-id> | grep -E 'Cache (restored|not found)'
```

PR cache hit rate = hits / sampled PR runs. Budget: > 95 %. A low rate almost always means nothing on the default branch writes the key — see `references/setup-and-caching.md`.

Count three states, not two: **exact** (restored key = requested key), **prefix** (restored via `restore-keys`), **miss**. For a build or compiler cache, tabulate the step's duration per state. A wide p50/p95 gap in a build step is usually this split, not the build itself (measured on a Next.js app: exact 8 s, prefix 13 s, miss 40 s). Note what the misses have in common (e.g. every one changed the lockfile).

Also read the repo's cache budget:

```bash
gh api repos/{owner}/{repo}/actions/cache/usage      # active_caches_size_in_bytes vs the 10 GB limit
gh api "repos/{owner}/{repo}/actions/caches?per_page=100" \
  --jq '.actions_caches | group_by(.key|split("-")[0]) | map({prefix: .[0].key|split("-")[0], n: length, mb: ((map(.size_in_bytes)|add)/1e6|floor)})'
```

Near the limit, GitHub evicts least-recently-used entries, default-branch caches included, and PRs start missing. Many entries under one prefix mean PR runs are saving their own copies.

## 8. Cost

Billable minutes per run, by runner type:

```bash
gh api "repos/{owner}/{repo}/actions/runs/<id>/timing" --jq '.billable'
```

Public repositories run on standard GitHub-hosted runners at no charge — say so and report minutes only. If unreadable (private-repo billing scope), compute from job durations (rounded up to the minute per job) × runner multiplier and say it's an estimate. Monthly cost = average minutes per run × runs per month × the published per-minute rate for that runner — cite the rate and date you used. Never invent a price.

## 9. Write the report

Format: `references/output-format.md`. Print it in full in chat, then save the identical text to `docs/ci-speed-audit.md` (or `reportPath`). Create `docs/` if missing. Don't commit.
