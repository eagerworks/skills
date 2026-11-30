# Changelog

All notable changes to this skill are documented here. Versions match `metadata.version` in `SKILL.md`'s frontmatter. When a change adds, renames, or removes a config key, or requires creating a new file in the consuming repo, that's called out under **Config** so an upgrade doesn't need to be reverse-engineered from the diff.

## [1.0.0] - 2026-11-30

Initial release.

### Added
- Audits a project's GitHub Actions CI from its last N runs (default 150): waiting / setup / running per job at p50 and p95, PR critical path, cache hit rates, re-runs and other flake signals, and billable minutes.
- Three rules that outrank speed (full suite before merge, never hide failures, never check less) and default budgets for every bucket, with a way to fail a job that goes over (`assets/budget-check.yml`).
- An ordered plan, biggest bucket first, plus one list of everything needing an account, a secret, or a bigger bill with expected monthly cost, and total CI time and cost before and projected after.
- An execute phase that runs only on request: one plan item per branch and PR, opened via `create-pr`, with before/after numbers from real runs and a side-by-side check for every tool swap.
- Stack guides for Node/TypeScript, Rails, and Python.

### Config
- Writes `docs/ci-speed-audit.md` in the audited project (overwritten on re-run, never committed).
- New optional `.eagerworks/ci-speed.json` — `reportPath`, `runsToAnalyze`, `defaultBranch`, `requiredOnly`, `budgets.*`, `stacks`, `tools.keep`, `selection.enabled`, `runCommands`, `testFailureLogPath`. See `references/config.md`.
