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
