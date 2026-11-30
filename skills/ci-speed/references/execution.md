# CI Speed — Execution (Phase 3)

Phase 3 runs **only when the user asks for a specific plan item** ("do item 2", "set up the cache seeding"). One item at a time.

## Per item

1. **Confirm the item** — quote its row from `docs/ci-speed-audit.md` (number, bucket, expected saving). If there's no audit yet, run phase 1 first.
2. **Branch** from the default branch: `ci/<short-item-slug>`. Never reuse another item's branch.
3. **Make only this change.** If you notice another problem, add it to the report as a new item — don't fix it here.
4. **Side-by-side for any tool swap.** Before removing the old tool, run old and new on the same commit and list everything the new one misses:

   ```markdown
   | Old tool rule / check | New tool equivalent | Status |
   |---|---|---|
   | eslint `no-floating-promises` | oxlint `typescript/no-floating-promises` | ✅ covered |
   | eslint `import/no-cycle` | — | ❌ gap → kept via … |
   ```

   For linters, compare in both directions on the same commit: findings the new tool adds (stricter ports — handle with documented line-level exceptions, never by weakening the rule) and planted violations the old tool catches that the new one must also catch. The stack guides have the exact procedure.

   For test-runner swaps: same set of test files ran, same pass/fail per file, same count of assertions where the runner reports it. Any gap keeps the old tool for that part, or blocks the swap (rule 3).

5. **Before/after numbers from real runs.**
   - *Before*: p50/p95 for the affected job and PR time from the audit (or a fresh pull of the last N default-branch-based PR runs).
   - *After*: the PR branch's own runs. Push enough runs to be meaningful — at least 5, re-pushing an empty commit if needed (`git commit --allow-empty`) — and report n. Note that the first run on a new cache key is cold; report it separately.
   - Use `assets/pr-numbers.md`.

6. **Enforce the budget** for the bucket if it's now under budget at p95 (`assets/budget-check.yml`). If not, say so and don't enforce yet.
7. **Open the PR with the `create-pr` skill** — title `ci: <item>`, the numbers table, the side-by-side table if any, and a **Needs from a human** section for anything that requires an account, secret, setting, or bill.
8. **Update the audit report's plan row** with the PR link and status. Don't commit the report.

## Never

- Bundle two items into one PR.
- Change repo settings, branch protection, required checks, rulesets, runner vendor accounts, secrets, or billing. Prepare the workflow change and list the setting for the human.
- Add retries, `continue-on-error` (except the aggregate pattern in `pipeline-shape.md`), skips, or wider timeouts.
- Delete tests (see `test-hygiene.md`).
- Merge the PR.

## Tool removals

"Delete npm, yarn, pnpm, Prettier, ESLint, Jest…" happens **after** the replacement has merged and run on the default branch for a while, as its own item: remove configs, scripts, dependencies, and lockfiles of the old tool; update `AGENTS.md`/`README` commands. Keep any part a measured reason kept.
