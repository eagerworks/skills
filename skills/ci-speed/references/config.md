# CI Speed — Configuration

`.eagerworks/ci-speed.json`, at the project root, is **entirely optional**. With no config the skill uses the defaults below and writes the report to `docs/ci-speed-audit.md`.

## Resolution order

`.eagerworks/ci-speed.json` → statements in `AGENTS.md`/`CLAUDE.md` (e.g. "system specs run nightly, not on PRs") → built-in defaults. A later source only fills in what an earlier one didn't set.

## Schema

All fields optional.

```jsonc
{
  // Where the report is written, relative to the repo root. Overwritten on every run.
  "reportPath": "docs/ci-speed-audit.md",

  // How many recent workflow runs to analyze.
  "runsToAnalyze": 150,

  // Branch that merges land on. Default: the repo's default branch from `gh repo view`.
  "defaultBranch": "main",

  // Only count required checks toward PR time. If required checks are unreadable,
  // all jobs count and the report says so.
  "requiredOnly": true,

  // Budgets in seconds. Every override is disclosed in the report footer.
  "budgets": {
    "prP50": 60,
    "prP95": 120,
    "waiting": 5,
    "setup": 15,
    "slowestJob": 35,
    "lint": 1,
    "format": 1,
    "typecheck": 5,
    "testShard": 30,
    "localHooks": 9,
    "splitTestFileOver": 20
  },

  // Override stack detection (rarely needed).
  "stacks": ["node-ts", "rails", "python"],

  // Keep an existing tool instead of the default replacement. A reason is required
  // and is printed in the report — "we like it" is not a measured reason.
  "tools": {
    "keep": [
      { "tool": "eslint", "reason": "eslint-plugin-internal rules have no oxlint equivalent" }
    ]
  },

  // Diff-based test selection on PRs. false ⇒ never proposed.
  "selection": { "enabled": true },

  // Whether the audit may run lint/format/typecheck/test once locally to time them.
  "runCommands": true,

  // Where the two-week test-failure evidence log lives (execute phase, on request).
  "testFailureLogPath": "docs/ci-speed/test-failure-log.md"
}
```

A copyable starter is in `assets/ci-speed.example.json`.
