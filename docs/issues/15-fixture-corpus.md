# Issue 15: Fixture corpus

## Title

Build synthetic slop/legit fixture corpus and corpus loader

## Summary

Create the labeled corpus (`test/fixtures/corpus/{slop,legit}/*.json`) of synthetic
`Target` objects that signal tests (16–20) and the calibration gate (23) run against,
plus a typed loader with a machine-readable pattern-tag vocabulary.

## Context

DESIGN §17 requires ≥20 fixtures per class and defines the separability gate. The
corpus is the product's empirical anchor — signals are judged against it, so diversity
matters more than volume. Synthetic-only: no real usernames, repos, or copied text
(privacy + license hygiene).

## Scope

- ≥20 slop + ≥20 legit fixture files, `test/fixtures/corpus/README.md`, and
  `test/helpers/corpus.ts` loader

## Detailed Requirements

1. Fixture file = JSON:
   ```json
   {
     "label": "slop" | "legit",
     "patterns": ["assistant-voice", "..."],
     "expectHint": "high" | "low" | "mid",
     "notes": "why this fixture exists",
     "target": { ... },
     "repoContext": { "description": "...", "defaultBranch": "main",
                      "templates": { "prTemplate": null, "issueTemplates": [], "issueFormsConfigured": false } }
   }
   ```
   - `patterns` (REQUIRED, ≥1): machine-readable tags from the fixed vocabulary below —
     signal tests select their fixtures by tag instead of guessing filenames
   - `repoContext` (OPTIONAL): when present, tests/calibration build `SignalContext.repo`
     from it; when absent the loader supplies the neutral default shown above
     (template-noncompliance fixtures MUST provide `templates`)
   - `expectHint` is **diagnostic-only** metadata: the calibration gate (23) asserts on
     labels alone; hints only annotate its failure report
   - `target` validates against `targetSchema` — a zod schema for
     `PullRequestTarget | IssueTarget` exported from `src/core/report/schema.ts`
     (added by issue 05)
2. Pattern vocabulary (fixed; README lists it verbatim; loader rejects unknown tags):
   slop side — `assistant-voice`, `emoji-structure`, `unfilled-template`,
   `checklist-no-tests`, `doc-typo-swarm`, `scattershot`, `narrative-comments`,
   `burst-author`, `near-duplicate`, `link-spam`, `filler-generic`, `empty-profile`;
   legit side — `terse-human`, `esl-formal`, `new-but-specific`, `verbose-maintainer`,
   `template-compliant`, `bot-author`.
3. Slop coverage (each tag above ≥2 fixtures carrying it; one fixture may carry several
   tags): assistant-voice PR body; emoji-header over-structured body; unfilled-template
   body (with matching `repoContext.templates`); all-checked checklist + no tests in
   diff; doc-only typo swarm PR; scattershot micro-edits PR; narrative-comment diff;
   burst-author metadata (`recentItemsInRepo24h: 6`, `accountAgeDays: 3`);
   near-duplicate issue pair; link-spam issue; ≥120-word body with zero
   repo-specific tokens (`filler-generic`); `followers: 0, publicRepos: 0` author
   (`empty-profile`).
4. Legit coverage (false-positive traps, each tag ≥2): terse human one-line fix with
   real diff; ESL formal-but-genuine bug report with stack trace; new contributor
   (age 5 days, empty profile) with a specific, coherent patch; maintainer-written
   verbose RFC issue; template-compliant PR (with `repoContext.templates`) and genuine
   checked checklist AND test files in diff; bot-authored dependabot-style PR
   (`type: 'Bot'`).
5. `loadCorpus(): Promise<CorpusEntry[]>` — reads both dirs, validates (zod: label,
   patterns ⊆ vocabulary, target via `targetSchema`, optional repoContext shape),
   throws on any invalid fixture (CI catches schema drift). Export
   `fixturesByPattern(entries, tag)` helper for signal tests.
6. `test/fixtures/corpus/README.md`: authoring rules, the tag vocabulary, the
   "no real-world text" rule, the banned-phrase rule (fixture bodies must not contain
   the §14.3 banned phrases `is AI-generated` / `this is a bot` / `written by AI` —
   the renderer wording-lint test depends on it), and how `expectHint` annotates
   calibration diagnostics.

## Acceptance Criteria

- [ ] ≥20 slop and ≥20 legit fixtures, all loading and schema-valid
- [ ] Every slop tag and every legit tag has ≥2 fixtures (loader test iterates the vocabulary)
- [ ] Unknown pattern tag or invalid target rejected by the loader (in-test fixture, not committed)
- [ ] Template-related fixtures carry `repoContext.templates`; loader default applied otherwise (test)
- [ ] No fixture contains a real GitHub username, real repo slug, or text copied from
      real PRs/issues (spot-check + README attestation)

## Validation

```bash
npm test -- corpus
```

## Dependencies

- Blocked by: docs/issues/03, 05 (types + `targetSchema`)

## Non-goals

- Calibration thresholds (23), signal implementations (16–20), recorded REST payloads
  (those live in `test/fixtures/api`, issues 11–14).

## Design References

- DESIGN.md §17 (corpus row), §6, §8.1 (`SignalContext.repo`); research 01 §1 (pattern grounding)
