# Issue 01: Repo scaffold

## Title

Scaffold repository: package.json, tsconfig, tsup, layout, LICENSE

## Summary

Create the buildable TypeScript/ESM skeleton of the project exactly as specified in
DESIGN.md §4.2–§4.3: package metadata, compiler and bundler configuration, directory
layout with compiling stub entries, MIT license, and base dotfiles.

## Context

Every other issue assumes this layout and toolchain (ADR-001, ADR-005). The npm package
name is `@slopwatch/cli` (ADR-006); the product name in code is `slopwatch`.

## Scope

- `package.json`, `tsconfig.json`, `tsup.config.ts`, `.gitignore`, `.editorconfig`,
  `.gitattributes`, `LICENSE`
- Stub source files so the build succeeds: `src/index.ts`, `src/cli/index.ts`,
  `src/action/main.ts` (each may export/print a placeholder) — these three are the
  ONLY source files this issue creates
- **Directory** skeleton (directories only, each holding a `.gitkeep`; no placeholder
  source files beyond the three stubs): `src/core`, `src/cli/commands`, `src/action`,
  `test/fixtures/api`, `test/fixtures/corpus/slop`, `test/fixtures/corpus/legit`,
  `test/helpers` — deeper `src/core/*` subdirectories are created by the issues that
  own their modules

## Detailed Requirements

1. `package.json`:
   - `"name": "@slopwatch/cli"`, `"version": "0.0.0"`, `"license": "MIT"`,
     `"type": "module"`, `"engines": {"node": ">=20"}`
   - `"bin": {"slopwatch": "dist/cli.js"}`, `"main": "dist/index.js"`,
     `"types": "dist/index.d.ts"`, `"files": ["dist", "README.md", "LICENSE"]`
   - scripts: `"build": "tsup"`, `"typecheck": "tsc --noEmit"`,
     `"test": "echo \"test infra lands in issue 03\""` (placeholder exiting 0 so the
     Validation commands of this issue all pass; issue 03 replaces it with `vitest run`),
     `"lint"`/`"format"` reserved for issue 02
   - runtime dependencies: none yet (added by later issues per the closed list in DESIGN §4.3)
   - devDependencies: `typescript@^5`, `tsup@^8`
2. `tsconfig.json`: `strict: true`, `target: "ES2022"`, `module: "ESNext"`,
   `moduleResolution: "bundler"`, `noEmit` default (tsup emits), `types: ["node"]`
   (add `@types/node` devDependency), include `src`, `test`.
3. `tsup.config.ts`: use the **array form** `export default defineConfig([libConfig,
   cliConfig, actionConfig])` because the three entries need different options:
   - lib: `entry: ['src/index.ts']`, `dts: true`, `clean: true` (only this first config cleans)
   - cli: `entry: {'cli': 'src/cli/index.ts'}`, `banner: {js: '#!/usr/bin/env node'}`,
     `clean: false`
   - action: `entry: {'action': 'src/action/main.ts'}`, `noExternal: [/.*/]` (bundle all
     deps), `clean: false`
   All three: `format: ['esm']`, `outDir: 'dist'`, and
   `define: { __VERSION__: JSON.stringify(pkg.version) }` (read `package.json` once at
   config top via `createRequire` or fs). Add `src/globals.d.ts` with
   `declare const __VERSION__: string;`.
4. Stubs: `src/cli/index.ts` prints `slopwatch ${__VERSION__}` and exits 0;
   `src/action/main.ts` logs a placeholder line; `src/index.ts` exports `const VERSION = __VERSION__`.
5. `.gitignore`: `node_modules/`, `coverage/`, `*.tsbuildinfo`, `.DS_Store` — **not** `dist/`
   (committed per ADR-001; keep `dist/` out of git until issue 34 introduces the
   dist-check, i.e. do not commit build output in this issue).
6. `.gitattributes`: `dist/** linguist-generated=true`.
7. `.editorconfig` exact content:
   ```ini
   root = true

   [*]
   charset = utf-8
   end_of_line = lf
   insert_final_newline = true
   indent_style = space
   indent_size = 2
   ```
8. `LICENSE`: MIT text, `Copyright (c) 2026 Saber5656`.
9. Commit `package-lock.json`.

## Acceptance Criteria

- [ ] `npm ci && npm run build` succeeds on Node 20 with no warnings from tsup config
- [ ] `node dist/cli.js` prints `slopwatch 0.0.0` and exits 0
- [ ] `dist/cli.js` starts with the `#!/usr/bin/env node` banner
- [ ] `npm run typecheck` passes
- [ ] `npm pack --dry-run` lists only `dist/**`, `README.md`, `LICENSE`, `package.json`
- [ ] The seven Scope directories exist (each with `.gitkeep`) and exactly three stub
      source files are present
- [ ] `.editorconfig` matches the specified content byte-for-byte

## Validation

```bash
npm ci
npm run build && node dist/cli.js
npm run typecheck
npm pack --dry-run
```

## Dependencies

- None (first issue).

## Non-goals

- ESLint/Prettier (issue 02), vitest (issue 03), CI (issue 04), any real logic,
  committing `dist/` (issue 34).

## Design References

- DESIGN.md §4.2 (layout), §4.3 (toolchain); ADR-001; ADR-005; ADR-006 (name)
