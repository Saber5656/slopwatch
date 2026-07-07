# Issue 02: Lint and format toolchain

## Title

Add ESLint (flat config) + Prettier with npm scripts

## Summary

Introduce eslint (typescript-eslint, flat config) and prettier so every later issue
lands consistently formatted, lint-clean code.

## Context

DESIGN.md §4.3 fixes the tools; CI (issue 04) will enforce them.

## Scope

- `eslint.config.js`, `.prettierrc.json`, `.prettierignore`
- devDependencies + npm scripts
- Reformat/lint-fix the issue-01 stubs if needed

## Detailed Requirements

1. devDependencies: `eslint@^9`, `typescript-eslint@^8`, `prettier@^3`,
   `eslint-config-prettier`.
2. `eslint.config.js` (flat): global `ignores: ['dist/', 'coverage/', 'schemas/']`
   first; `typescript-eslint` recommendedTypeChecked config applied to `src/**` and
   `test/**` with `parserOptions.projectService: true`; last entry
   `eslint-config-prettier`. Rules delta: `"@typescript-eslint/no-floating-promises": "error"`,
   `"no-console": ["error", { allow: ["error", "warn"] }]` for `src/core/**` only
   (CLI/action files exempt via a scoped config block).
3. `.prettierrc.json`: `{ "singleQuote": true, "printWidth": 100, "trailingComma": "all" }`.
   `.prettierignore`: `dist/`, `coverage/`, `package-lock.json`.
4. Scripts: `"lint": "eslint ."`, `"lint:fix": "eslint . --fix"`,
   `"format": "prettier --write ."`, `"format:check": "prettier --check ."`.
5. Repository code after this issue passes both `lint` and `format:check`.
6. `package-lock.json` updated by the devDependency installs and committed; a clean
   `npm ci` must succeed from the lockfile.

## Acceptance Criteria

- [ ] `npm run lint` exits 0 on the current tree
- [ ] `npm run format:check` exits 0 on the current tree
- [ ] A file containing `const x: any = 1` under `src/core/` fails `npm run lint`
      (verified manually, not committed)
- [ ] `console.log` in `src/core/` fails lint; in `src/cli/` passes
      (verified manually, not committed)
- [ ] `dist/` and `coverage/` are excluded from lint and format checks (ignores block present)

## Validation

```bash
rm -rf node_modules && npm ci   # lockfile integrity
npm run lint && npm run format:check
npm run build && npm run typecheck
```

## Dependencies

- Blocked by: docs/issues/01

## Non-goals

- CI wiring (issue 04); custom rule authoring; markdown/YAML linting.

## Design References

- DESIGN.md §4.3; ADR-005
