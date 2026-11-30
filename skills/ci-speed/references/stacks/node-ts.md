# CI Speed — Node / TypeScript

Default toolset, each adopted only after a side-by-side run (`../execution.md`):

| Job | Default | Replaces | Budget |
|---|---|---|---|
| Install & scripts | **bun** (`bun install`, `bun run`) | npm, yarn, pnpm | setup < 15 s |
| Lint | **oxlint** via `bun lint` | ESLint | < 1 s |
| Format | **oxfmt** (or Biome) via `bun fmt` | Prettier | < 1 s |
| Typecheck | **TypeScript 7 native compiler (`tsgo`)** via `bun check` | `tsc` | < 5 s |
| Tests | **`bun test`** | Jest, Vitest runner | < 30 s per shard |
| Hooks | **hk** | husky + lint-staged | < 9 s |

If a tool you need only exists as a canary/preview/nightly, pin that **exact** version (`"@typescript/native-preview": "7.0.0-dev.20261101.1"`-style), never `@next`/`@latest`/`@canary`.

## package.json scripts

```json
{
  "scripts": {
    "lint": "oxlint",
    "fmt": "oxfmt",
    "check": "tsgo --noEmit",
    "test": "bun test",
    "ci:checks": "bun lint && bun fmt --check && bun check"
  }
}
```

Pick the exact flags from the pinned versions' `--help`; the point is that CI, hooks, and docs all call these script names.

## Install

- One lockfile: `bun.lock`. Delete `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.yarnrc*`, `.npmrc` entries that only served them — in the removal item, after bun has run on the default branch.
- CI: `bun install --frozen-lockfile`. Cache `node_modules` itself keyed on `bun.lock` (`../setup-and-caching.md`).
- `actions/setup-node` with `cache: npm|pnpm|yarn` caches the package manager's **store**, not `node_modules` — the install step still runs every time. A high hit rate on that cache doesn't mean setup is solved.
- A `postinstall` that generates code (e.g. `prisma generate`) belongs in the cache key (`hashFiles('prisma/schema.prisma')`) when caching `node_modules`, or the cached client goes stale.
- Monorepos: bun workspaces from `package.json#workspaces`; keep turbo/nx only if their task cache measurably helps.

## Lint — oxlint

- oxlint reads the existing **`.oxlintrc.json`**; if the repo only has ESLint config, generate one with the official migration tool and diff the rules (side-by-side).
- **Turn on every rule you can**: enable each category (correctness, suspicious, pedantic, style, …) where the codebase passes or `oxlint --fix` makes it pass; leave off only rules with a stated reason.
- Rules oxlint lacks (typed rules in some versions, custom/internal ESLint plugins): list them. Keep ESLint running *only those rules* until covered — rule 3.

### The switch, step by step

1. **List what ESLint actually enforces**, not what the config looks like: `npx eslint --print-config <a .tsx file> | jq '.rules'`, keeping only non-`off` entries.
2. **Migrate**: `npx @oxlint/migrate@<pinned> eslint.config.mjs --js-plugins=false --details`. `--details` lists the rules it couldn't migrate; `--js-plugins=false` keeps those in ESLint instead of emulating them.
3. **Re-enable categories.** The migration sets `"categories": { "correctness": "off" }` to match ESLint exactly. Turn on `correctness`, `suspicious`, and `perf` for every plugin the app uses (`typescript`, `unicorn`, `oxc`, `react`, `nextjs`, `jsx-a11y`, `import`, `vitest`, `promise` …), then set to `"off"` only the rules with existing hits — each is new coverage to fix later, not a check removed.
4. **Hand ESLint only the leftovers** with `eslint-plugin-oxlint`: append `...oxlint.buildFromOxlintConfigFile("./.oxlintrc.json")` to `eslint.config.mjs` so ESLint turns off every rule oxlint runs. Confirm with `--print-config` that only the leftovers remain.
5. **Diff findings on the same commit, both directions.** oxlint's ports can be *stricter* than the ESLint original (e.g. `react/purity` flagging `new Date()` in render where `react-hooks/purity` stayed silent). Don't weaken the rule: add a line-level `// oxlint-disable-next-line <rule> -- pre-existing, found when switching to oxlint; fix in a follow-up` at each existing site (in JSX: `{/* … */}`) and list them in the PR.
6. **Plant violations.** Write a throwaway file with one violation per rule family (core, TS, React hooks, Next, a11y) and run the old config (`git show origin/<default>:eslint.config.mjs > old.mjs`, `eslint -c old.mjs`) and the new pair on it. Everything the old one reports, the new one must report. ESLint 10 dropped the `unix` formatter — parse the default output.
7. **Check that each leftover rule can fire.** A rule ESLint keeps may be dormant (e.g. `@next/next/no-location-assign-relative-destination` only fires on references it resolves as globals, so without browser `globals` it catches 1 of 5 forms). Parity with the old config is the bar; a dormant rule is a separate follow-up, not part of the switch.
8. **Weigh expensive leftovers.** `react-hooks/config` and `react-hooks/gating` run the React Compiler over every file (~1.7 s on a mid-size app) and only validate compiler options and `"use memo if(...)"` directives. If the repo uses neither, turning them off checks nothing less — say so in the PR and let the owner decide.
9. **Run both linters and report both**, never `oxlint && eslint .` (an oxlint failure would hide ESLint's results): `"lint": "oxlint; o=$?; eslint .; e=$?; exit $((o | e))"`. Existing `eslint-disable` comments for migrated rules are honored by oxlint; set ESLint's `reportUnusedDisableDirectives: "off"` since most now target rules ESLint no longer runs.

## Format

- oxfmt or Biome as a Prettier-compatible formatter. Side-by-side: run both on the repo and diff outputs; an initial reformat lands as its own commit and goes in `.git-blame-ignore-revs`.

## Typecheck — TypeScript 7 / tsgo

- `tsgo --noEmit` with the existing `tsconfig.json`. Side-by-side: both compilers on the same commit must report the same errors (introduce a type error to confirm both catch it).
- Project references / `incremental` with `.tsbuildinfo` cached from the default branch.

## Tests — bun test

- **Test files keep their `vitest` imports** (`import { describe, it, expect, vi } from "vitest"`); bun's runner provides the compatible API, so files don't churn and can be run by either runner during the side-by-side. Note any `vi.*` API the pinned bun lacks.
- **Isolate modules, not processes**: shared workers; reset mocks/timers/env/global state after every file (`afterEach`/`afterAll` in a preload file, `bunfig.toml` `[test] preload`).
- **Random order**: `bun test --randomize` with the seed printed; reproduce with `--seed`.
- **Workers = cores**; shard across jobs only after that (`../sharding-and-selection.md`). Shards pass explicit file lists balanced from default-branch timings (`--reporter=junit` output).
- DOM tests: happy-dom/jsdom preload; one DB per worker for integration tests.
- Side-by-side: same file list, same pass/fail per file, compare counts.

## Delete list (removal item, after the swap is proven)

npm/yarn/pnpm lockfiles and configs, Prettier (+ plugins, `.prettierrc*`, `.prettierignore`), ESLint (+ plugins, `.eslintrc*`/`eslint.config.*`) except any rule still needed, oxlint as a *separate* job if folded, Vitest/Jest runner packages and configs (keep `vitest` only if imports resolve through it in your bun version — verify), husky + lint-staged.
