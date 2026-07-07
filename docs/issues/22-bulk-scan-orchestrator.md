# Issue 22: Bulk scan orchestrator

## Title

Implement bulk scan orchestrator producing RepoScanReport

## Summary

Implement `src/core/scanRepo.ts`: enumerate targets (issue 14), precompute sibling
digests for the duplication signal, scan with fixed concurrency 4, and assemble a
`RepoScanReport` with per-target error isolation.

## Context

Powers `slopwatch scan repo` (33). Concurrency, sibling-digest sharing, and
partial-failure semantics (§12.4 exit-code 3 / `--allow-partial`) are decided here;
the CLI only maps them.

## Scope

- `src/core/scanRepo.ts`, tests

## Detailed Requirements

1. ```ts
   export async function scanRepo(deps: ScanDeps,
     repo: RepoRef,
     filters: { type: 'pr'|'issue'|'all'; since: string|null; limit: number },
     hooks?: { onProgress?(done: number, total: number, likelyPlus: number): void }
   ): Promise<RepoScanReport>
   ```
2. Pipeline:
   a. `listTargets` (14) → refs
   b. **digest pre-pass**: fetch each target's body cheaply? No — one fetch per target
      total: fetch full targets first (per-target via 11/12, concurrency 4, order-stable
      output), compute `SiblingDigest[]` from the fetched bodies (issue 20), then run the
      signal phase for each already-fetched target with `scanScope: { siblingsDigest }`.
      To keep issue-21 reuse, split `scanTarget` internals: this issue may refactor
      `scan.ts` to expose `scanFetched(deps, target, scanScope)` (fetch phase separated);
      keep `scanTarget` as the compositional wrapper — no behavior change (tests from 21 must stay green).
   c. concurrency: fixed 4 (DESIGN §7.3) via a simple promise-pool utility
      (`src/core/util/pool.ts`, no new dependency)
   d. per-target failure → `errors[]` entry `{ targetRef: 'pr:123'|'issue:45', message }`;
      other targets unaffected
   e. `results` sorted score desc (stable tiebreak: number asc); `filters` echoed into
      the report; progress hook called after each completion with likely+ count
      (`score >= thresholds.likely`)
3. LLM budget note: `llm.maxTargetsPerScan` enforcement is issue 27; this issue
   populates `ScanScope.bulk = { index, total }` (type already defined by issue 21)
   and constructs sibling refs in the canonical `pr:{number}` / `issue:{number}` form
   consumed by issue 20. Bulk scans share one `repoMetaCache` across all targets
   (single repo-meta request per run — interceptor call count asserted).
4. Tests (MockAgent): 6-target mixed repo scan → sorted results, digests shared
   (duplicate pair detected); one target 404s → 5 results + 1 error; progress hook
   sequence; concurrency ≤4 (in-flight counter asserted); determinism — two runs over
   identical fixtures produce identical reports.

## Acceptance Criteria

- [ ] `RepoScanReport` schema-valid; sorted; errors isolated per target
- [ ] Duplication signal fires across the scanned set (integration proof with 20)
- [ ] Refactor keeps all issue-21 tests green unchanged
- [ ] In-flight concurrency never exceeds 4
- [ ] Deterministic across runs (fixture-identical inputs)

## Validation

```bash
npm test -- scanRepo
npm test   # full suite, 21 regressions included
```

## Dependencies

- Blocked by: docs/issues/14, 20, 21

## Non-goals

- CLI flag surface (33), `since` shorthand parsing (33), LLM budgeting (27),
  cross-page caching (non-goal §2.2).

## Design References

- DESIGN.md §12.3, §7.3 (concurrency), §8.4 (scanScope), §16
