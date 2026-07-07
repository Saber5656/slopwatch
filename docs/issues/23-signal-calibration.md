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

1. Harness: load corpus (15); for each entry build a `SignalContext` directly (no
   network — corpus targets are complete), run registry + aggregate with default config
   (LLM disabled), collect `{file, label, score, verdict, perSignal}`.
2. Gate assertions (DESIGN §17, exact):
   - `mean(slop) − mean(legit) ≥ 30`
   - zero legit entries with `score ≥ thresholds.likely` (50)
   - `≥ 70%` of slop entries with `score ≥ thresholds.likely`
3. Diagnostic output on failure: per-signal mean by class + the top offending fixtures,
   printed via the helper (so weight tuning is informed, not guesswork).
4. If the gate fails with §8.2 defaults: adjust weights (and only weights — score maps
   are fixed by §8.3) minimally; update the §8.2 table in the same PR; record
   before/after metrics in `docs/research/04-calibration-results.md`. If it passes
   unchanged, still write the research note with the achieved margins.
5. The test runs in normal CI (`npm test`) permanently — future signal/corpus changes
   must keep the gate green.

## Acceptance Criteria

- [ ] Calibration test exists, runs in CI, and passes
- [ ] Achieved metrics recorded in docs/research/04-calibration-results.md
      (mean separation, legit-FP count, slop-recall %)
- [ ] Code `defaultWeight`s, DESIGN §8.2 table, and research note all agree
- [ ] Diagnostic report prints per-signal class means when the gate fails (verified by
      temporarily sabotaging a weight locally — not committed)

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
