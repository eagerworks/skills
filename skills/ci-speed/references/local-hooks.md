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

Pick the tool by **how it gets onto every machine**, not only by speed. A hook whose binary is missing fails every commit for whoever lacks it.

| Tool | Config | Installs via | Use when |
|---|---|---|---|
| hk | `hk.pkl` | mise, brew, release binary (not npm) | Default where the repo already pins tools with mise (`mise.toml` / `.tool-versions`), so `mise install` brings it |
| lefthook | `lefthook.yml` | npm (`lefthook`), gem, brew, binary | JS/TS repos without mise: pinned in `devDependencies`, `pnpm install`/`npm install` sets the hooks up. Also Rails repos already on it |
| pre-commit | `.pre-commit-config.yaml` | pip/uv | Python ecosystems already on it; keep it if it meets the budget |
| husky + lint-staged | `.husky/`, `package.json` | npm | Keep only with a measured reason; slower startup |

Say in the PR which one you picked and why, when it isn't the plan's default.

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

Example shape (lefthook 2.x, measured on a Next.js + pnpm app — pre-commit 0.4–2.4 s, pre-push 1.8–2.4 s):

```yaml
pre-commit:
  jobs:                       # jobs run even if an earlier one fails → every error in one attempt
    - name: oxlint
      glob: "*.{js,jsx,ts,tsx,mjs,cjs,mts,cts}"
      run: pnpm exec oxlint --fix {staged_files}
      stage_fixed: true       # re-stage fixes; unstaged edits in the same file stay out of the commit
    - name: eslint
      glob: "*.{js,jsx,ts,tsx,mjs,cjs,mts,cts}"
      run: pnpm exec eslint --fix --no-warn-ignored {staged_files}
      stage_fixed: true

pre-push:
  parallel: true
  jobs:                       # the exact commands CI's checks job runs, step for step
    - name: typecheck
      run: pnpm typecheck
    - name: lint
      run: pnpm lint
```

Pin it exactly (`pnpm add -D -E lefthook@<version>`). Its npm postinstall runs `lefthook install` and skips when `CI` is set, so CI runners and hosts like Vercel (no `.git`) aren't affected.

## Installing

- ✅ Hooks install as part of the normal setup (`mise install` + `hk install`, or the package's own postinstall), and work in linked `git worktree`s once that worktree has its dependencies. Without them a hook fails closed (commit blocked); say "run install first in a new worktree" in README/AGENTS.md.
- ❌ `"prepare": "lefthook install"` / `"prepare": "hk install"` with no guard: it runs on deploy hosts and CI images that have no `.git` and can fail the install there.
- If CI runs the checks as separate steps (so each keeps its own status), pre-push runs the same commands as separate jobs. That's still "the same command as CI", no wrapper script needed.
- Package managers that block dependency install scripts (bun outside its built-in allowlist, pnpm 10+) also block the hook tool's auto-install. Add it to `trustedDependencies` / `onlyBuiltDependencies`, or the hooks silently stop installing.

## Testing the hooks — never in the user's checkout

`git worktree`s share the main checkout's `.git/hooks`. Installing a hook tool in a worktree (including an npm postinstall that runs `lefthook install` the moment you `add` the package) **writes hooks into the user's own repo**, pointing at your scratch paths. So:

- Add the package with `CI=1` set, and do all hook testing in a **separate clone** with its own `.git` (e.g. `gh repo clone` into a scratch dir).
- Push tests go to a local bare remote (`git init --bare ../remote.git && git remote add test ../remote.git`), not `origin`.
- If a hook did land in the user's repo, check there was none before (no `.old` backup, timestamp is now), remove it, and tell the user.

Scenarios to run and list in the PR:

| Scenario | Expected |
|---|---|
| No matching files staged | Jobs skipped, well under budget |
| Fixable issue in a staged file | Commit succeeds with the fix in it |
| Unfixable issue | Commit blocked, every tool's errors shown |
| File partly staged | Only the staged part (fixed) is committed; unstaged edits remain |
| Type + lint error committed with `--no-verify`, then pushed | Push blocked, both errors shown, nothing reached the remote |
| New linked worktree before / after install | Blocked / passes |

## Rules

- ❌ `--no-verify` documented as the workaround. If the hook is too slow, make it fast.
- Time the hooks on a typical commit and a typical push; report both against the budget.
- Formatting in pre-commit needs a formatter the repo already runs. If there is none, adding one (and the repo-wide reformat) is its own item, not part of the hooks PR.
