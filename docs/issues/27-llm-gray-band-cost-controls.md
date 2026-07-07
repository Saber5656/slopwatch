# Issue 27: LLM gray-band mode and cost controls

## Title

Implement gray-band mode and bulk LLM budget controls

## Summary

Implement the cost-control layer of DESIGN §10.4: `mode: 'gray-band'` (judge only when
heuristics are inconclusive) and `llm.maxTargetsPerScan` for bulk scans, with exact
skip reasons.

## Context

Default posture must make LLM adoption cheap enough to leave on. The deferred-signal
hook (issues 08/21) exists precisely so this issue can gate on the interim aggregate.

## Scope

- Gray-band gate inside the deferred-signal path (extend `judge.ts` from 26)
- Bulk budget in `scanRepo.ts` (22)
- Tests

## Detailed Requirements

1. Gray-band gate (single + bulk): with `mode: 'gray-band'`, run the judge only when
   the interim heuristic aggregate score ∈ `[thresholds.uncertain − 5, thresholds.veryLikely + 5]`
   (defaults → [20, 80]); outside → skipped with reason exactly
   `outside gray band (mode=gray-band)`. `mode: 'always'` bypasses the gate.
2. Bulk budget: in `scanRepo`, when `llm.enabled`, order LLM-eligible targets by interim
   heuristic score descending and allow at most `llm.maxTargetsPerScan` (default 30)
   judge invocations; excess targets → skipped reason `llm budget exhausted (maxTargetsPerScan=N)`.
   Implementation note: bulk flow runs heuristic phase for all targets first (structure
   from issue 22), ranks, then executes deferred signals with a shared countdown token;
   final aggregation per target afterwards — document the two-phase flow in code.
3. Re-aggregation correctness: final score must equal `aggregate(heuristics ∪ llm.judge)`
   — never a hand-merged adjustment (aggregate is stateless per issue 09).
4. Config: both knobs already in schema (07); this issue only consumes them.
5. Tests: interim 10 → skipped (reason string exact); interim 50 → judged; boundary 20
   and 80 → judged (inclusive); `always` mode judges interim 5; bulk with 5 gray-band
   targets and budget 3 → top-3 by interim score judged, other 2 carry budget reason;
   cache (26) + budget interplay: cache hit does not consume budget.

## Acceptance Criteria

- [ ] Band boundaries inclusive and derived from configured thresholds (custom-threshold test)
- [ ] Exact skip-reason strings as specified (report-visible contract)
- [ ] Bulk budget selects highest interim scores; countdown shared across concurrency
- [ ] Cache hits don't consume budget
- [ ] Final scores identical to a from-scratch aggregate over all signal results

## Validation

```bash
npm test -- grayBand
npm test   # 21/22/26 regressions
```

## Dependencies

- Blocked by: docs/issues/22, 26

## Non-goals

- Per-token cost accounting; provider rate-limit coordination; persistent budget state.

## Design References

- DESIGN.md §10.4; §9.1 (stateless aggregate); §12.3
