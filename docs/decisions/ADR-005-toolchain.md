# ADR-005: Toolchain — Node >=20 ESM, TypeScript strict, tsup, vitest, zod, commander, octokit, npm

- Status: Accepted (2026-07-08)
- Deciders: repository owner (TypeScript/Node, 2026-07-07); Fable (specific tools)

## Context

Implementation will be executed by lower-capability agents; the toolchain must be
mainstream (well-represented in training data), low-config, and produce three outputs:
library, CLI bin, single-file Action bundle.

## Decision

| Concern | Choice | Why this over alternatives |
|---|---|---|
| Runtime | Node `>=20`, ESM-only | Actions `node20` runtime floor; dual CJS/ESM adds failure modes with no consumer demand |
| Language | TypeScript 5.x `strict` | owner decision; strictness catches agent mistakes early |
| Build | tsup | one config, three entries, esbuild speed; `noExternal` bundles the action entry (ncc not needed) |
| Tests | vitest (+ v8 coverage) | ESM-native, fast, familiar API |
| HTTP mocking | undici `MockAgent` | intercepts global fetch/octokit transport without monkey-patching |
| Validation | zod | config + LLM output + report schema from one tool; JSON-schema generation |
| CLI | commander | most common; boring is a feature for agents |
| GitHub API | @octokit/rest + throttling + retry plugins | rate-limit correctness comes from maintained plugins, not hand-rolled code |
| Action toolkit | @actions/core, @actions/github | canonical |
| Package manager | npm + committed lockfile | zero contributor setup; no corepack/pnpm version drift |
| Lint/format | eslint flat config (typescript-eslint) + prettier | standard |

This dependency list is **closed** (DESIGN.md §4.3 / T7): adding any runtime dependency
requires a design-doc update in the same PR.

## Consequences

- Weak agents can lean on abundant prior art for every tool named.
- esbuild-based builds skip type-checking → CI runs `tsc --noEmit` as a separate job step.
- Node 24 action runtime (`node24`) may be preferable by release time — tracked as a
  known unknown (ISSUE_PLAN §8); switch is a one-line `action.yml` change gated on
  runner support verification.
