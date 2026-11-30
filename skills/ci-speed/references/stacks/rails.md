# CI Speed — Rails

Rails boot time sets a floor: measure `time bin/rails runner 'nil'` and state it. Budgets that the boot floor makes unreachable are reported with the achievable number, not hidden.

| Job | Default | Notes |
|---|---|---|
| Install | `ruby/setup-ruby` with `bundler-cache: true` | Caches `vendor/bundle` keyed on `Gemfile.lock`; seed from the default branch |
| Boot | **bootsnap** | Cache `tmp/cache/bootsnap` keyed on `Gemfile.lock` + Ruby version |
| Lint | **rubocop** with its result cache (`~/.cache/rubocop_cache`) cached in CI; `rubocop --server` locally | Only lint changed files on pre-commit; whole repo in CI |
| Format | rubocop layout cops (or `syntax_tree`/`standard` if already used) | Same job as lint |
| Typecheck | Sorbet (`srb tc`) or Steep if present | Don't introduce one as a speed item |
| JS assets | follow `node-ts.md` for the JS side | Cache `public/assets`/`tmp/cache/assets` only if precompile runs in tests |
| Tests | Minitest `parallelize(workers: :number_of_processors)` or RSpec with **parallel_tests** / turbo_tests | Workers = cores |
| Hooks | **hk** or lefthook | lefthook is fine where already used |

## Database per worker

```ruby
# test/test_helper.rb (Minitest) — Rails creates test-0, test-1 … databases per worker
parallelize(workers: :number_of_processors)
```

```bash
# RSpec with parallel_tests: one DB per TEST_ENV_NUMBER
bin/rails parallel:create parallel:load_schema
bundle exec parallel_rspec spec/
```

- `config/database.yml` test DB name includes `<%= ENV['TEST_ENV_NUMBER'] %>`.
- Load `db/schema.rb`/`structure.sql`, don't migrate, per worker. A separate quick job runs `db:migrate` from empty once to keep migrations tested (that job is **not** a deletion candidate — migrations are protected).
- Postgres service container: `fsync=off`, `synchronous_commit=off`, `full_page_writes=off` via `POSTGRES_INITDB_ARGS`/command flags — test-only, throwaway data.

## Sharding across jobs

- Record per-file timings on default-branch runs (`parallel_tests --runtime-log`, `knapsack`/`knapsack_pro` report, JUnit via `rspec_junit_formatter`).
- PR shards read the latest timings and split greedily; final job proves every spec file ran (`../sharding-and-selection.md`).
- Split any spec file > 20 s (system specs usually).

## System tests

Usually the slowest bucket. Before sharding them: headless Chrome via Cuprite/Ferrum or a preinstalled browser in the image; no `sleep`; `Capybara.default_max_wait_time` not raised (that's a wider timeout — rule 2).

## Random order

RSpec: `config.order = :random` and `Kernel.srand config.seed`. Minitest is random by default — keep it.

## Side-by-side cases

- Moving RSpec to parallel_tests: same file list, same example count, same failures on a seeded run.
- rubocop config changes: `rubocop --format offenses` before/after — offense counts may only stay or grow for enabled cops.
