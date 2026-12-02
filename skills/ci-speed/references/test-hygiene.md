# CI Speed — Test Hygiene

Fast tests that lie are worse than slow ones. This file covers keeping them honest while they get faster.

## Isolate modules, not processes

A fresh process per test file is safe but slow. Prefer running files in shared workers and isolating **state**:

- Reset module-level state, mocks, timers, env vars, and globals after every file (`afterAll`/`afterEach`, `teardown`, fixtures with scope).
- Each worker owns its DB (see `sharding-and-selection.md`); wrap tests in transactions or truncate after each file.
- No network in unit tests — stub at the boundary.
- No wall-clock dependence — freeze time.

## Run in random order to flush out leaks

Leaks between tests hide when order is fixed. Turn on random order with a printed seed so a failure is reproducible:

| Stack | Random order |
|---|---|
| bun | `bun test --randomize` (prints the seed; re-run with `--seed`) — check `bun test --help` on your version |
| Vitest | `sequence: { shuffle: true }` |
| RSpec | `config.order = :random` + `Kernel.srand config.seed` |
| Minitest | random by default; keep it |
| pytest | `pytest-randomly` |

A test that fails only in some orders is a leak — fix the leak, never pin the order.

## Fewer tests, on evidence

Some tests only detect change (they fail on every intended edit and never on a real bug — e.g. snapshot-of-everything, asserting private call sequences, copy-pasted implementation). They cost time and teach people to update tests blindly.

**Two-week evidence log.** For two weeks, every time a test failure is fixed, log one line:

```
date | test file | PR | caught regression | change detector | note
```

- *Caught regression* — the test failed because the code was actually wrong.
- *Change detector* — the code was right; the test had to be updated to match.

Logging happens in the execute phase only when the user asks for it (a file such as `docs/ci-speed/test-failure-log.md`, path in config). After two weeks:

- Files with only change-detector entries (and several of them) are **listed in the report with the log lines as evidence**. A human decides to delete them; the skill never deletes on its own.
- Name the *pattern* that made them change detectors and propose a line for `AGENTS.md` banning it (e.g. "don't snapshot full rendered pages; assert on the behavior").

**Never propose deleting** tests for authorization, privacy / personal data, migrations, or concurrency — even with a change-detector record. Their failures are rare by design.

## Flakes

A flaky test is a bug in the test or the code. Process:

1. Reproduce: run the file in a loop with random order and the failing seed.
2. Classify: shared state, order dependence, time, network, async race, resource exhaustion (too many workers for the DB pool).
3. Fix the cause. Record the cause in the PR.

❌ Retries, quarantine tags, raising the timeout. Rule 2.

**A flaky concurrency test may be catching a real race.** Before touching the test, run the code it covers concurrently against the real database many times (e.g. 200 simultaneous first requests, a fresh DB each round) and count raw errors. Measured with Prisma: an `upsert` with an empty `update: {}` isn't atomic, and concurrent creates threw unique-constraint errors (`P2002`) in 9–106 of 200 attempts. If the count is above zero, fix the code (e.g. catch the unique violation and re-read the row), then:

- add deterministic unit tests for the fix (the race itself is timing-dependent and a fast machine rarely loses it);
- make the integration race test loop (e.g. 50 rounds with a DB reset), so it catches the unfixed code on most runs instead of a few;
- confirm 0 errors over the same stress run.

## The test job must fail when a test fails

Prove it before trusting any test-job number, and in any PR that changes how tests start (runner, DB service, setup files, dependencies that register exit hooks):

1. Plant a failing test, run it through the exact CI command (`pnpm test:integration`, `bin/rails test`, `pytest` …), and check `echo $?` is non-zero.
2. Break a dependency the tests need (a DB that can't start, a port already taken) and check the command exits non-zero too.

If the job exits 0, find what overwrites the exit code before anything else. A common cause in Node: a dependency registers an exit handler (`async-exit-hook`, `process.on('beforeExit')`) that calls `process.exit(0)` after the runner set `process.exitCode`. Fix it at the source (upgrade, patch, or replace the dependency); never wrap the command in `|| true`-style scripts that grep the output for "failed".

**Fixing the exit code turns hidden failures red.** List every test the honest job now fails and, for each, decide from the repo's own docs whether the test or the code is out of date:

- the test is out of date (the behavior changed on purpose, the docs say so) → update its fixtures and assertions to the documented behavior in the same PR, keep every concurrency and one-row assertion, and add a test for the new rule if none covers it;
- the code is wrong → it's a bug fix, in its own PR, merged first.

Never delete or skip them to land the fix. Land a race fix before the exit-code fix, or the newly honest job goes red intermittently. Making the job a required check is a setting: put it under **Needs from a human**.
