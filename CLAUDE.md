# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## Status

Early scaffold of the `acfatah/ui` rewrite: no commits yet, and the layout
comes from the Vite+ monorepo starter. Expect it to change; check the tree
before trusting anything below about specific packages.

## Toolchain

Everything runs through **Vite+** (`vp`), a single CLI wrapping Vite,
Rolldown, Vitest, tsdown, Oxlint, Oxfmt and Vite Task. `AGENTS.md` holds the
upstream Vite+ agent notes; the key points:

- **Package manager is Bun** (pinned in `devEngines`, auto-downloaded). Use
  `vp install`, not `npm`/`pnpm`.
- **Built-ins vs scripts:** `vp <name>` runs a built-in; `vp run <name>` runs
  a `package.json` script or `vite.config.ts` task. They can differ (e.g.
  `vp dev` vs `vp run dev`), so check `package.json` first.
- **Run TS files** with `vpx <file>`. Don't add `tsx` or `ts-node`.
- **Imports:** lint enforces `vite-plus/prefer-vite-plus-imports`, so import
  from `vite-plus` (`vite-plus`, `vite-plus/pack`, `vite-plus/test/...`)
  rather than `vite`, `vitest` or `tsdown` directly.
- **Docs** are local at `node_modules/vite-plus/docs`.
- **Versions** of `vite` and `vite-plus` come from the root `catalog`;
  reference them as `"catalog:"` in workspace packages.

## Commands

```bash
vp install            # after pulling, before starting
vp check              # format (oxfmt) + lint (oxlint, type-aware) + type check
vp check --fix        # same, applying fixes
vp test               # run tests
vp run ready          # full gate: check, then every package's test and build
vp run -r test        # test all workspace packages
vp run -r build       # build all workspace packages
vp run dev            # dev server for apps/website (website#dev)
vp run <pkg>#<task>   # run one package's script, e.g. website#build
```

Single test: pass a file or name filter through to Vitest, e.g.
`vp test tests/MyButton.test.ts` or `vp test -t "renders"`, from the package
directory. See `vp test --help`.

The pre-commit hook (`.vite-hooks/pre-commit`, installed by `vp config` on
`prepare`) runs `vp staged`, which applies `vp check --fix` to staged files.

## Layout

Bun workspaces: `packages/*`, `apps/*`, `tools/*` (`tools/` doesn't exist
yet). Root `vite.config.ts` holds shared lint, fmt, staged and task-cache
config.

- **`apps/website`**: Vite app, still the starter's vanilla-TS counter
  page. `build` runs `tsc && vp build`.
- **`packages/utils`**: a verbatim copy of `sxzz/tsdown-templates` (Vue,
  React, Solid, Svelte, ...), not a real package yet. It keeps its own
  pnpm workspace, ESLint and Prettier config, which conflict with this
  repo's Bun + Oxlint/Oxfmt setup. Its `vue/` template shows the intended
  library pattern: `tsdown.config.ts` via `vite-plus/pack` with
  `dts: { vue: true }`, and Vitest browser-mode tests (Playwright,
  Chromium) with a `playground/` for `vp dev`.
