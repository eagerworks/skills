# CI Speed — Setup and Caching

Setup = everything before the first project step. Budget: < 15 s. Three levers: don't install the toolchain, don't install dependencies, don't download history.

## Bake the toolchain into the runner image

Installing Node/Ruby/Python and global tools on every run costs seconds to minutes.

- Third-party runners and GitHub larger runners support custom images; build one with the pinned toolchain (`.tool-versions`, `.nvmrc`, `.ruby-version`, `.python-version`) preinstalled → list item (needs account).
- Without a custom image: the `setup-*` actions' built-in tool caches help; make sure the version is pinned exactly so the tool cache hits.

## Get PR cache hits above 95 % — seed from the default branch

GitHub Actions cache scope: a PR run can restore caches created on **its own branch or the base branch**, never another PR's. So if nothing on the default branch writes the cache, every new PR starts cold.

```yaml
on:
  pull_request:
  push:
    branches: [main]   # this run writes the caches every PR restores
```

```yaml
- uses: actions/cache@v4
  with:
    path: node_modules            # cache the installed dir itself, not just the package-manager store
    key: deps-${{ runner.os }}-${{ hashFiles('bun.lock') }}
    restore-keys: deps-${{ runner.os }}-
```

Rules:
- ✅ Key on the lockfile hash; restore-keys for partial hits.
- ✅ **Cache the dependency directory itself** (`node_modules`, `vendor/bundle`, `.venv`) so a hit skips install entirely; skip the install step when the cache hit exactly (`if: steps.cache.outputs.cache-hit != 'true'`).
- ✅ Also cache tool caches that make later steps fast: typecheck `.tsbuildinfo`, `tmp/cache/bootsnap`, rubocop cache, `.ruff_cache`, `.mypy_cache`.
- ❌ Caching on PRs only — they can't share.
- ❌ A key that includes `github.sha` or the run id — never hits.
- Watch the 10 GB per-repo cache limit; old keys are evicted LRU. Keep the number of distinct keys small.

Measure hit rate before and after (`audit-workflow.md` step 7).

## Blobless clone

```yaml
- uses: actions/checkout@v4
  with:
    filter: blob:none     # history without file contents; blobs fetched on demand
    fetch-depth: 0        # only if the job needs history (selection, changelog); otherwise leave default depth 1
```

For jobs that only need the current tree, the default `fetch-depth: 1` is already minimal. Use `filter: blob:none` when a job needs history (diff-based selection needs the merge base) — it's far cheaper than a full clone.

## Avoid repeated setup across jobs

Parallel jobs each pay setup. That's fine when setup is < 15 s. If it isn't, fix setup first — don't collapse parallel jobs into one to save setup (that breaks the "slowest job" budget).
