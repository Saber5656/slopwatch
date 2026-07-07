# Issue 23: Signal calibration

## Title

Build calibration harness and finalize default weights against corpus

## Summary

Build the permanent calibration test (DESIGN §17 gate) that scores the whole corpus
with heuristics only, then — if the gate fails — adjust default weights once,
synchronizing code, DESIGN §8.2 table, and this repo's docs.

## Context

The §8.2 weight table is explicitly pre-calibration. This issue turns "the numbers feel
right" into a reproducible, CI-enforced separation gate and is the sanctioned moment to
change defaults (any later change needs a DESIGN.md update per §8.2).

## Scope

- `test/calibration/calibration.test.ts` (+ `test/calibration/report.ts` helper)
- Possible one-time updates to `defaultWeight` values + DESIGN.md §8.2 table
- `docs/research/04-calibration-results.md` documenting the outcome

## Detailed Requirements

1. Harness: load the corpus via `loadCorpus()` (issue 15, ≥20 fixtures per class); for
   each entry build a `SignalContext` directly (no network): `repo` from the entry's
   `repoContext` (loader default when absent), and `scanScope.siblingsDigest` computed
   over the **whole corpus** with `computeSiblingDigest` (issue 20) so the duplication
   signal participates (the `near-duplicate` pair must fire). Run registry + aggregate
   with default config (LLM disabled), collect `{file, label, score, verdict, perSignal}`.
2. Gate assertions (DESIGN §17, exact):
   - `mean(slop) − mean(legit) ≥ 30`
   - zero legit entries with `score ≥ thresholds.likely` (50)
   - `≥ 70%` of slop entries with `score ≥ thresholds.likely`
3. Diagnostic report helper (`test/calibration/report.ts`): on gate failure prints
   per-signal mean by class + the top-5 offending fixtures with their `expectHint` and
   per-signal breakdown. The helper is unit-tested directly: feed it a synthetic
   failing dataset fixture and snapshot the rendered report (no "sabotage" step needed).
4. If the gate fails with §8.2 defaults, tune weights with this bounded procedure
   (weights only — score maps are fixed by §8.3): greedy coordinate steps of ±2 per
   signal within [1, 40], choosing the step that most improves the failed gate metric,
   max 10 iterations, stop at the first weight set passing all three gates; if 10
   iterations do not converge, stop and record the best result as a known unknown for
   owner review. Update the §8.2 table in the same PR; record before/after metrics and
   each step in `docs/research/04-calibration-results.md`. If the gate passes
   unchanged, still write the research note with the achieved margins.
5. The test runs in normal CI (`npm test`) permanently — future signal/corpus changes
   must keep the gate green.

## Acceptance Criteria

- [ ] Calibration test exists, runs in CI, and passes
- [ ] Duplication signal is active in the harness (near-duplicate pair scores ≥65 on it
      inside the calibration run)
- [ ] Achieved metrics recorded in docs/research/04-calibration-results.md
      (mean separation, legit-FP count, slop-recall %)
- [ ] Code `defaultWeight`s, DESIGN §8.2 table, and research note all agree
- [ ] Diagnostic report helper has its own snapshot test against a synthetic failing dataset

## Validation

```bash
npm test -- calibration
```

## Dependencies

- Blocked by: docs/issues/09, 15, 16, 17, 18, 19, 20

## Non-goals

- Changing signal score maps or adding signals; LLM-in-the-loop calibration;
  real-world (non-synthetic) corpus collection (v2 candidate).

## Design References

- DESIGN.md §8.2 (weights), §9.1, §17 (gate); ISSUE_PLAN §8 (separability unknown)
