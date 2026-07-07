# Issue 41: README and user documentation

## Title

Write README and user docs (quickstart, config reference, FAQ)

## Summary

Replace the two-line README with the full user-facing documentation set: Action + CLI
quickstarts, generated config reference, permissions rationale, LLM setup, and the
false-positive/ethics FAQ.

## Context

README is the adoption surface and — per threat T2 — a security artifact: every
copyable example must follow the sanctioned patterns (§13.4). The config reference is
generated from the zod schema so docs can't drift.

## Scope

- `README.md`, `docs/configuration.md` (generated core + prose),
  `scripts/generate-config-docs.ts`, README example lint test
- Edits required by the generation pipeline: `.describe()` annotations in
  `src/core/config/schema.ts`, npm script in `package.json`, config-docs drift step
  appended to `.github/workflows/ci.yml`

## Detailed Requirements

1. README structure (English): what/why (one paragraph, link research 01) → Action
   quickstart (structurally identical to the §13.4 sanctioned example — same events,
   permissions block, no checkout — with `<full-commit-sha>` replaced by the **real**
   SHA of the current release tag so the block is copy-paste-runnable) →
   CLI quickstart (`npx @slopwatch/cli scan pr <url>`; token env note) → how scoring
   works (signal categories, verdict bands, link to DESIGN) → LLM opt-in (config +
   secret + privacy note §15.3 + gray-band default) → outputs (JSON schema link,
   Action outputs table) → FAQ: false positives (what to do, §14.3 stance), "why is my
   PR flagged", report-only rationale (ADR-002), no-telemetry statement → license.
2. `scripts/generate-config-docs.ts`: walk the zod config schema → markdown table
   (key, type, default, description from `.describe()` annotations — add annotations to
   the schema in this issue) into `docs/configuration.md` between generation markers;
   npm script `docs:config`; CI drift check (append to the schemas step in ci.yml).
3. Example lint test (`test/docs/readmeExamples.test.ts`): an exported lint function
   `lintWorkflowExample(yaml: string): string[]` checks fenced `yaml` blocks for:
   `pull_request_target` anywhere; **any** `${{` expression inside `run:` step strings
   (values must be passed via `env:` — covers event fields, branch names, and every
   other untrusted source, DESIGN §5 B1); unpinned third-party `uses:` (same negative
   pattern as issue 39). The test runs it over all README yaml blocks (expect zero
   findings) AND over an in-test bad-snippet fixture (expect findings — the negative
   case never touches README).
4. Badges: CI, CodeQL, npm version (post-release), license. No coverage badge services
   (third-party script exposure).
5. All GitHub-permission claims cross-checked against §13.4 permissions block.

## Acceptance Criteria

- [ ] README complete per structure above; both quickstarts copy-paste-runnable
      (Action example carries a real, current SHA)
- [ ] `docs/configuration.md` generated, CI-drift-checked, and covering every config key
- [ ] Example lint: zero findings on README blocks; ≥3 findings on the bad-snippet
      fixture (`pull_request_target`, `${{ }}`-in-run, unpinned uses — one each)
- [ ] Privacy note present in the LLM section; no-telemetry stated

## Validation

```bash
npm run docs:config && git diff --exit-code docs/configuration.md
npm test -- docs
npx markdown-link-check README.md
```

## Dependencies

- Blocked by: docs/issues/32, 33, 36 (features it documents)

## Non-goals

- Docs website/GitHub Pages (v2), translations, CHANGELOG (release notes cover it).

## Design References

- DESIGN.md §13.4, §14.3, §15.3, §19; §15.2 T2; ADR-006 (naming in examples)
