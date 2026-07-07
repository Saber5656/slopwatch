# ADR-001: Single npm package + repo-root GitHub Action with committed dist

- Status: Accepted (2026-07-08)
- Deciders: repository owner (form-factor decision), Fable (structure)

## Context

v1 ships both a CLI and a GitHub Action sharing one core engine (owner decision,
2026-07-07). Options for structuring the repository:

1. npm workspaces monorepo (`packages/core`, `packages/cli`, `packages/action`)
2. Single package exposing library + CLI bin, with `action.yml` at the repo root and a
   bundled `dist/action.js` committed to the repo

GitHub Actions are consumed directly from the repository at a tag — the JavaScript an
Action runs must exist in the repo at that ref (no npm install at consumption time).
The standard pattern (actions/typescript-action) is a committed, dependency-bundled
`dist/`.

## Decision

Option 2: one package `@slopwatch/cli` with three build entries (`src/index.ts` library,
`src/cli/index.ts` bin, `src/action/main.ts` bundled action), `action.yml` at the repo
root, `dist/` committed and enforced by a CI `dist-check` job
(`npm run build && git diff --exit-code dist/`).

## Consequences

- One version number, one lockfile, one release pipeline; no cross-package version
  management for implementation agents to get wrong.
- Committed `dist/` adds diff noise; mitigated by the dist-check job making staleness
  impossible and by marking `dist/**` as `linguist-generated` in `.gitattributes`.
- Library consumers install CLI deps too (commander etc.); acceptable at this scale —
  revisit (split `@slopwatch/core`) only if a real embedding consumer appears (v2).

## Alternatives rejected

- Monorepo (option 1): heavier config surface, cross-package versioning, and more
  guess-prone for lower-capability implementation agents; benefits not needed at v1 scale.
- Docker-based action: slower cold start, larger maintenance surface, unnecessary since
  the tool is pure Node.
