# `ci-speed` audits read-only and changes CI only one requested item at a time, each as its own PR

- **Date:** 2026-11-30

## Context

`ci-speed` has two jobs that pull in opposite directions. Its audit is like `loop-engineering-audit`: it reads run history and config and should not touch anything. But the point of the skill is to make CI faster, and a report alone leaves the hard part — changing workflows, caches, test setup, and tools — to someone else. Every other skill in this repo is read-only by default; the one deliberate exception, `create-pr`, is scoped to a skill whose whole job is producing the PR (`docs/decision-records/2026-09-07--create-pr-write-posture.md`).

CI changes are also unusually easy to get wrong in a way nobody notices: a retry, a dropped lint rule, a shard that silently skips files, or a test selection that never fails all make CI faster *and* green while checking less. Bundling several such changes into one PR makes the before/after numbers meaningless and the regression hard to find. And several of the biggest wins — a third-party runner vendor, larger runners, a merge queue, required checks — are account settings or spending decisions, not code.

## Decision

1. **The audit and plan are read-only with exactly one write**: the report, printed in chat and saved to `docs/ci-speed-audit.md` (overwritten, never committed) — the same posture as `loop-engineering-audit` (`docs/decision-records/2026-08-28--audit-report-saved-to-docs.md`).
2. **The execute phase runs only when the user asks for a specific plan item.** Finishing an audit is never license to start changing CI.
3. **One plan item → one branch → one PR**, opened via `create-pr`, with before/after numbers from real CI runs and, for any tool swap, a side-by-side list of what the new tool misses. Items are never bundled.
4. **Accounts, secrets, repo settings, and billing are never changed by the skill.** They go on one "needs an account, a secret, or a bigger bill" list with expected monthly cost; the skill may prepare the matching workflow change.
5. **Three rules outrank speed and bound every write**: the full suite runs before merge, failures are never hidden (no retries, `continue-on-error`, wider timeouts, or skips), and checks never decrease. Test deletion is always a human's decision, and tests for authorization, privacy, migrations, or concurrency are never proposed for deletion.

## Consequences

- `ci-speed` is a second scoped exception to the repo's read-only default, following `create-pr`'s precedent rather than loosening the default: the write is gated on an explicit, item-level request.
- A team can run the audit freely and share the report without any risk to CI.
- Getting from the audit to fast CI takes several small PRs instead of one big one — slower to land, but each has its own numbers and can be reverted alone.
- The biggest wins (runner vendor, merge queue) wait on a human, so the "projected after" totals depend on those approvals; the report says which items they hinge on.
- If a future version wants to run several items unattended, this record must be revisited rather than quietly widened.

## Related

- `skills/ci-speed/SKILL.md` → "Phases and Mutation Posture" and Critical Gotchas.
- `skills/ci-speed/references/execution.md` — the per-item procedure.
- `docs/decision-records/2026-09-07--create-pr-write-posture.md` — the precedent for a scoped write exception.
- `docs/decision-records/2026-08-28--audit-report-saved-to-docs.md` — the one-write report precedent.
