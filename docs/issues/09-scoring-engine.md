# Issue 09: Scoring engine

## Title

Implement scoring aggregation, verdict bands, aggregate confidence

## Summary

Implement `src/core/scoring/aggregate.ts` and `src/core/scoring/verdict.ts` exactly per
DESIGN.md §9: confidence-weighted mean, configurable verdict bands, coverage-weighted
aggregate confidence, and the no-active-signals edge case.

## Context

This is pure math with a stability contract: given identical SignalResults and config,
outputs are identical. Golden tests lock the behavior (§17).

## Scope

- `src/core/scoring/aggregate.ts`, `src/core/scoring/verdict.ts`
- Golden unit tests

## Detailed Requirements

1. `aggregate(signals: SignalResult[], thresholds: ResolvedConfig['thresholds'])` returns
   `{ score: number, verdict: Verdict, confidence: number, activeCount: number }`.
2. Active signal = not skipped AND weight > 0. Formulas exactly per §9.1/§9.3:
   `score = round(Σ(wᵢcᵢsᵢ)/Σ(wᵢcᵢ))`; `confidence = Σ(wᵢcᵢ)/Σ(wᵢ)` over active signals,
   rounded to 2 decimals. IEEE754 note: sum in declaration order; do not sort.
3. No active signals → `{ score: 0, verdict: 'uncertain', confidence: 0, activeCount: 0 }`;
   caller (issue 21) records `no-active-signals` in `limits.truncations`.
4. `toVerdict(score, thresholds)`: `< uncertain` → `unlikely`; `< likely` → `uncertain`;
   `< veryLikely` → `likely`; else `very-likely`.
5. Golden tests (exact expected integers), minimum set:
   - single signal (s=80,c=1,w=10) → 80 / very-likely (default bands)
   - dilution case from §9.1 note: (s=90,c=1,w=8) + three (s=10,c=1,w=8) → 30 / uncertain
   - confidence weighting: (s=100,c=0.5,w=10)+(s=0,c=1,w=10) → 33
   - skipped and weight-0 signals excluded (same result with/without them)
   - custom thresholds `{uncertain:10, likely:30, veryLikely:60}` change verdicts only
   - aggregate confidence: w=10,c=0.9 + w=10,c=0.4 → 0.65

## Acceptance Criteria

- [ ] All golden tests pass with exact expected values
- [ ] Pure functions: no imports besides types; no Date/random/IO
- [ ] Property test (preconditioned on `activeCount > 0`): score always within
      [min(sᵢ), max(sᵢ)] of active signals; verdict monotone in score

## Validation

```bash
npm test -- scoring
```

## Dependencies

- Blocked by: docs/issues/05, 07 (`ResolvedConfig['thresholds']` type), 08 (types only)

## Non-goals

- Calibration/weight tuning (issue 23), gray-band re-aggregation control flow (27) —
  though `aggregate` must be safely callable twice (stateless), which the orchestrator relies on.

## Design References

- DESIGN.md §9.1, §9.2, §9.3
