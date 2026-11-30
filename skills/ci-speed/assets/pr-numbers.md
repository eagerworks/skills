## CI numbers

Plan item #… from `docs/ci-speed-audit.md`.

| | Before (base, n=…) | After (this PR, n=…) | Budget |
|---|---|---|---|
| `<job>` waiting p50 / p95 | | | 5s |
| `<job>` setup p50 / p95 | | | 15s |
| `<job>` running p50 / p95 | | | 35s |
| PR result p50 / p95 | | | 60s / 120s |

- Before: runs … (links or `gh run list` query used)
- After: runs … — first run on a new cache key was cold: …s, excluded from p50/p95
- Budget enforced in this PR: yes / no (why)

## Side-by-side (tool swaps only)

| Old tool rule / check | New tool equivalent | Status |
|---|---|---|
| | | ✅ covered / ❌ gap → kept via … |

## Needs from a human

- [ ] …
