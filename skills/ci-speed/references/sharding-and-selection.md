# CI Speed — Sharding and Test Selection

## Buy cores before shards

Each shard pays setup and waiting. Before adding shards:

1. Use every core on one machine: **workers = cores** (`nproc`). Bun/Vitest/Jest workers, `pytest -n auto`, Rails `parallelize(workers: :number_of_processors)` / `parallel_tests`.
2. Move to a bigger runner (more cores) if the job is CPU-bound — usually cheaper in wall time than a second shard's setup. Bigger runner = billing → list item.
3. Only then split across machines.

## Each shard gets its own throwaway database

Shared DB state between workers or shards makes tests silently wrong or flaky.

- Per **worker**: one DB per worker (`myapp_test_1`, `myapp_test_2` … / `PYTEST_XDIST_WORKER` / `TEST_ENV_NUMBER`).
- Per **shard**: each shard job starts its own DB service container; nothing persists between runs.
- Load schema, don't run migrations, per worker (`db:schema:load`, `prisma db push`, fixtures) — it's faster and deterministic. A separate check still runs migrations from scratch once, so migrations stay tested.

## Split by measured time, not file count

- **Split any test file that takes > 20 s** — one huge file sets the floor for its shard.
- **Balance shards from file times recorded on the default branch.** Every full run on the default branch writes per-file timings (JUnit XML, `--durations`, `.test_durations`, knapsack report) and uploads them as a cache/artifact; PR runs read the latest.
- Greedy balance: sort files by time descending, assign each to the currently lightest shard.
- Fallback when no timings exist yet: split by file count, and say so.

## Prove the shards together ran every file

A sharding bug that drops files makes CI green by checking less. Add a final job (needs all shards, runs even if one failed):

```bash
# every shard uploads the list of files it ran; this job compares the union with the full list
sort -u shard-*/ran.txt > ran.txt
<list all test files> | sort > all.txt
diff all.txt ran.txt || { echo "::error::shards skipped files"; exit 1; }
```

This job is required. It's the only `needs:` allowed on a required check and it's tiny.

## Test selection on PRs (optional, after everything above)

Run only the tests the diff can reach. Rules:

1. **PR feedback only.** `merge_group` and default-branch runs always run everything (rule 1).
2. **Inputs that rerun everything** are listed explicitly in the workflow and in the report. At minimum: lockfiles and manifests, CI config (`.github/**`), test setup/helpers/fixtures/factories, DB schema and migrations, build/tsconfig/linters config, env templates, and any file the selector can't map.
3. **How it maps** — per stack: module graph (`vitest --changed`, `bun test` with a dependency map, `jest --findRelatedTests`), Ruby file→spec conventions plus `Crystalball`-style coverage maps, `pytest-testmon`. Coverage-based maps must be refreshed from default-branch runs.
4. **The red-check — mandatory before selection ships.** In the PR that adds selection, make a real breaking change in a source file the selector should map, push it, and confirm the selected tests go **red**. Then make a breaking change in a file from the "rerun everything" list and confirm the **full** suite runs and goes red. Revert both, and record the two run URLs in the PR description. Without both red runs, selection doesn't ship.

Selection that can't pass the red-check is worse than no selection: it reports green on broken code.
