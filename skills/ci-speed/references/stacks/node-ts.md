# CI Speed — Node / TypeScript

Default toolset, each adopted only after a side-by-side run (`../execution.md`):

| Job | Default | Replaces | Budget |
|---|---|---|---|
| Install & scripts | **bun** (`bun install`, `bun run`) | npm, yarn, pnpm | setup < 15 s |
| Lint | **oxlint** via `bun lint` | ESLint | < 1 s |
| Format | **oxfmt** (or Biome) via `bun fmt` | Prettier | < 1 s |
| Typecheck | **TypeScript 7** (native compiler; aliased beside 5.x while typescript-eslint needs it) via `bun check` | `tsc` 5.x | < 5 s |
| Tests | **`bun test`** | Jest, Vitest runner | < 30 s per shard |
| Hooks | **hk** (repo uses mise) or **lefthook** (pinned npm devDependency) — `../local-hooks.md` | husky + lint-staged | < 9 s |

If a tool you need only exists as a canary/preview/nightly, pin that **exact** version (`"some-tool": "2.0.0-canary.20261101.1"`-style), never `@next`/`@latest`/`@canary`.

## package.json scripts

```json
{
  "scripts": {
    "lint": "oxlint",
    "fmt": "oxfmt",
    "check": "tsc --noEmit",
    "test": "bun test",
    "ci:checks": "bun lint; l=$?; bun fmt --check; f=$?; bun check; c=$?; exit $((l | f | c))"
  }
}
```

`ci:checks` runs every check and fails if any failed. ❌ `bun lint && bun fmt --check && bun check` stops at the first failure and hides the rest (`../pipeline-shape.md`).

Pick the exact flags from the pinned versions' `--help`; the point is that CI, hooks, and docs all call these script names.

## Install

- One lockfile: `bun.lock`. Delete `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.yarnrc*`, `.npmrc` entries that only served them — in the removal item, after bun has run on the default branch.
- CI: `bun install --frozen-lockfile`. Cache `node_modules` itself keyed on `bun.lock` (`../setup-and-caching.md`).
- bun runs dependency lifecycle scripts only for its built-in allowlist and `package.json#trustedDependencies` (the root package's own `postinstall` still runs). List every dependency postinstall the repo relies on (`lefthook` hook install, `sharp`/`esbuild` binaries, Prisma engines …), confirm each ran under bun (`bun pm untrusted` lists the blocked ones), and diff the generated outputs against the old package manager in the side-by-side; a missing one fails quietly.
- **Weigh the switch by how often install runs.** When `node_modules` is cached and the install step is skipped on an exact hit, the saving is *install-time difference × miss rate*, not the difference alone. Measured on a Next.js + pnpm app: install ran on 7 of 30 runs; bun linked in ~1.1 s vs pnpm's 4.8 s, with identical resolved versions; and bun blocked two needed install scripts (`@embedded-postgres/*`, `unrs-resolver`). About 1 s per run on average, plus a lockfile migration and a trust list: not worth it yet. Record that as "measured, not worth it" in the report rather than dropping the item silently.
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

## Typecheck — TypeScript 7

TypeScript 7 is the native (Go) compiler, published as the stable `typescript@7.x` package (previously the `tsgo` binary from `@typescript/native-preview`). It runs `tsc --noEmit` with the existing `tsconfig.json`, several times faster.

**First check what else loads `typescript`.** TS 7.0 ships no JavaScript compiler API, so tools that `require("typescript")` can't run on it:

| Consumer | On TS 7 |
|---|---|
| typescript-eslint parser (any ESLint config that lints `.ts`, incl. `eslint-config-next`) | ❌ peer range `<6.1.0`, waits on TS 7.1's API |
| ts-jest, ts-morph, other compiler-API tools | ❌ usually |
| Next.js 16.3+ `next build` type check | ✅ runs TS 7 as a CLI |
| Prisma, Vitest, tsx, esbuild/swc-based tools | ✅ no compiler-API use |

- **Nothing blocks** → make `typescript` itself 7.x; keep the script `tsc --noEmit`.
- **Something blocks** (most often typescript-eslint while ESLint still lints TS) → keep `typescript` on 5.x for those tools and editors, add TS 7 under an alias used only by the typecheck script:

  ```bash
  pnpm add -D -E typescript-7@npm:typescript@7.0.2   # exact version
  ```

  ```json
  { "scripts": { "check": "node node_modules/typescript-7/lib/tsc.js --noEmit" } }
  ```

  - ✅ Call the entry point by path. Both packages ship a `tsc` bin, so `node_modules/.bin/tsc` may point at either one.
  - ❌ `"check": "tsc --noEmit"` with the alias installed: which compiler runs depends on bin linking.
  - ❌ `node node_modules/typescript-7/bin/tsc`: TS 7's bin is an extensionless ESM wrapper Node won't run directly; `lib/tsc.js` is the real entry point.
  - Tell the user it's temporary: when the blocker supports TS 7 (or is removed, e.g. ESLint dropped after an oxlint switch), `typescript` becomes 7.x and the alias goes, as a follow-up item.

**Side-by-side, same commit, both compilers:**

1. Same program: `--listFilesOnly` (outside `node_modules`) gives identical lists.
2. Same errors on the default branch (usually 0 and 0).
3. Planted errors: a throwaway file with one error per family (assignability, missing property, implicit any, strict null, wrong argument type/count, unresolved import, JSX prop type and missing prop, unused `@ts-expect-error`, missing return, async return type) plus one each against generated types the repo relies on (Prisma client, zod schemas, GraphQL codegen). Compare `--pretty false` output by file, position and `TS` code; they must match exactly.
4. Exit code 1 on an error, 0 on a clean tree, through the actual script.
5. A `.tsbuildinfo` written by the other compiler must not hide an error (run the old one, plant an error, run the new one).

Any difference keeps the old compiler for typecheck (rule 3). If `next build` still type-checks with 5.x, say so in the PR: the old compiler keeps checking every PR as a second pass.

- Project references / `incremental` with `.tsbuildinfo` cached from the default branch only if TS 7 alone is still over budget. Measured on a ~400-file Next app: 3–5 s in CI including pnpm startup, so the cache wasn't worth its staleness risk.

## Build — Next.js

- Cache `.next/cache` restore-everywhere / save-on-default-branch (`../setup-and-caching.md` → "Build and compiler caches"). Read the build log per run: `⚠ No build cache found` and `✓ Compiled successfully in <t>` give the cache state and the compile time directly.
- **Before adding a restore key without the lockfile hash, prove Turbopack invalidates on dependency changes**, on the repo's own commit:
  1. Clean `next build`, copy `.next/cache` aside.
  2. Bump a bundled dependency whose version string lands in the output (`@supabase/supabase-js` embeds it; `grep -rlF <version> .next/static/chunks .next/server/chunks`). Restore the saved cache, build. The cache must be used (compile far below cold) and the output must contain only the new version.
  3. Change the `next` version, restore the saved cache, build. It must succeed (Turbopack discards a cache from another Next version; compile time back to cold).
  
  ❌ Don't diff two builds' outputs to prove equivalence: clean builds of the same commit aren't byte-identical (build ID, client reference manifests, chunk names).
- `next build` runs its own type check (with the `typescript` package). It also covers `.next/types` (typed routes), which a `tsc --noEmit` job without `.next` doesn't see. Turning it off (`typescript.ignoreBuildErrors`) checks less (rule 3); it stays unless the typecheck job generates those types first (`next typegen`) and the side-by-side shows the same errors.

## Tests — bun test

- **Test files keep their `vitest` imports** (`import { describe, it, expect, vi } from "vitest"`); bun's runner provides the compatible API, so files don't churn and can be run by either runner during the side-by-side. Note any `vi.*` API the pinned bun lacks.
- **Isolate modules, not processes**: shared workers; reset mocks/timers/env/global state after every file (`afterEach`/`afterAll` in a preload file, `bunfig.toml` `[test] preload`).
- **Random order**: `bun test --randomize` with the seed printed; reproduce with `--seed`.
- **Workers = cores**; shard across jobs only after that (`../sharding-and-selection.md`). Shards pass explicit file lists balanced from default-branch timings (`--reporter=junit` output).
- DOM tests: happy-dom/jsdom preload; one DB per worker for integration tests.
- Side-by-side: same file list, same pass/fail per file, compare counts.

## Delete list (removal item, after the swap is proven)

npm/yarn/pnpm lockfiles and configs, Prettier (+ plugins, `.prettierrc*`, `.prettierignore`), ESLint (+ plugins, `.eslintrc*`/`eslint.config.*`) except any rule still needed, oxlint as a *separate* job if folded, Vitest/Jest runner packages and configs (keep `vitest` only if imports resolve through it in your bun version — verify), husky + lint-staged.
