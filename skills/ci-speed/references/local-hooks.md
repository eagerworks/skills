# CI Speed — Local Hooks

Budget: < 9 s. The fastest CI failure is the one that never reaches CI.

## What runs where

| Hook | Runs | Scope |
|---|---|---|
| **pre-commit** | format (writing) + lint (fixing) | staged files only |
| **pre-push** | the same check command CI's `checks` job runs | whole repo, check-only |

Pre-push must call **the same command** as CI (e.g. `bun run ci:checks`, `bin/ci-checks`, `make check`) — not a hand-written copy that drifts.

## Why a hook and not a line in AGENTS.md

Agents (and people under pressure) skip steps written in docs. A hook runs whether or not anyone remembers. AGENTS.md should *mention* the hooks; the hook *enforces* them.

## Tools

| Tool | Config | Notes |
|---|---|---|
| hk | `hk.pkl` | Default. Fast, parallel, stashes unstaged changes, built-in steps for common linters |
| lefthook | `lefthook.yml` | Good fallback, especially in Rails repos already using it |
| pre-commit | `.pre-commit-config.yaml` | Python ecosystems already on it; keep it if it meets the budget |
| husky + lint-staged | `.husky/`, `package.json` | Keep only with a measured reason; slower startup |

Example shape (hk — check the field names against the hk docs for the version you pin):

```pkl
amends "package://github.com/jdx/hk/releases/download/vX.Y.Z/hk@X.Y.Z#/Config.pkl"

hooks {
  ["pre-commit"] {
    fix = true
    stash = "git"
    steps {
      ["fmt"]  { glob = "*.{ts,tsx,js,json,md}"; check = "bun fmt --check {{files}}"; fix = "bun fmt {{files}}" }
      ["lint"] { glob = "*.{ts,tsx}";            check = "bun lint {{files}}";        fix = "bun lint --fix {{files}}" }
    }
  }
  ["pre-push"] {
    steps {
      ["ci"] { check = "bun run ci:checks" }
    }
  }
}
```

Pin the exact hk version in the `amends` URL — never a floating tag.

## Rules

- ❌ `--no-verify` documented as the workaround. If the hook is too slow, make it fast.
- ✅ Hooks install automatically (`hk install` / `lefthook install` in the setup script or `prepare` script) and work in linked `git worktree`s.
- Time the hooks on a typical commit and a typical push; report both against the budget.
