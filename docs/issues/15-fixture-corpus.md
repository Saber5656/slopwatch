# Issue 15: Fixture corpus

## Title

Build synthetic slop/legit fixture corpus and corpus loader

## Summary

Create the labeled corpus (`test/fixtures/corpus/{slop,legit}/*.json`) of synthetic
`Target` objects that signal tests (16–20) and the calibration gate (23) run against,
plus a typed loader.

## Context

DESIGN §17 requires ≥20 fixtures per class and defines the separability gate. The
corpus is the product's empirical anchor — signals are judged against it, so diversity
matters more than volume. Synthetic-only: no real usernames, repos, or copied text
(privacy + license hygiene).

## Scope

- ≥20 slop + ≥20 legit fixture files, a `corpus/README.md`, and
  `test/helpers/corpus.ts` loader

## Detailed Requirements

1. Fixture file = JSON: `{ "label": "slop"|"legit", "expectHint": "high"|"low"|"mid",
   "notes": string, "target": Target }` where `target` validates against a zod schema
   for `Target` (loader enforces; reuse types from issue 05). PR fixtures include
   realistic `files[]` with patch text.
2. Slop coverage (each pattern ≥2 fixtures): assistant-voice PR body; emoji-header
   over-structured body; unfilled-template body; all-checked checklist + no tests in
   diff; doc-only typo swarm PR; scattershot micro-edits PR; narrative-comment diff;
   burst-author metadata (recentItemsInRepo24h: 6, accountAgeDays: 3); near-duplicate
   issue pair; link-spam issue.
3. Legit coverage (traps for false positives, each ≥2): terse human one-line fix with
   real diff; ESL formal-but-genuine bug report with stack trace; new contributor
   (age 5 days) with a specific, coherent patch; maintainer-written verbose RFC issue;
   template-compliant PR with genuine checked checklist AND test files in diff;
   bot-authored dependabot-style PR (`type: 'Bot'`).
4. `loadCorpus(): Promise<CorpusEntry[]>` — reads both dirs, validates, throws on any
   invalid fixture (CI catches schema drift).
5. `corpus/README.md`: authoring rules above + "no real-world text" rule + how
   `expectHint` is used by calibration (23).

## Acceptance Criteria

- [ ] ≥20 slop and ≥20 legit fixtures, all loading and schema-valid
- [ ] Every pattern listed in requirements 2–3 present (README maps pattern → files)
- [ ] Loader test: corpus loads; a deliberately broken fixture (in-test, not committed) rejects
- [ ] No fixture contains a real GitHub username, real repo slug, or text copied from real PRs/issues (spot-check + README attestation)

## Validation

```bash
npm test -- corpus
```

## Dependencies

- Blocked by: docs/issues/05 (types), 03

## Non-goals

- Calibration thresholds (23), signal implementations (16–20), recorded REST payloads
  (those live in `test/fixtures/api`, issues 11–14).

## Design References

- DESIGN.md §17 (corpus row), §6; research 01 §1 (pattern grounding)
