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
   b. one fetch per target total: this issue refactors `scan.ts` into two exported
      halves with `scanTarget` preserved as their composition (all issue-21 tests must
      stay green unchanged):
      - `fetchTarget(deps, ref): Promise<{ target: Target; truncations: string[] }>` —
        issue-21 steps a–b (repo meta via cache + target fetch); typed errors
        (`TargetNotFoundError`, `RateLimitedError`, …) propagate from here
      - `scanFetched(deps, fetched: {target, truncations}, scanScope?): Promise<ScanReport>` —
        issue-21 steps c–h unchanged (allowlist short-circuit, author/template optional
        enrichment, signal phase, deferred phase, aggregation, report assembly
        including the passed-in truncations)
      Bulk flow: fetch all targets (concurrency 4, order-stable), compute
      `SiblingDigest[]` from the fetched bodies (issue 20, canonical refs), then run
      `scanFetched` per target with `scanScope: { siblingsDigest, bulk: {index, total} }`.
   c. concurrency: fixed 4 (DESIGN §7.3) via a simple promise-pool utility
      (`src/core/util/pool.ts`, no new dependency)
   d. per-target failure (either half) → `errors[]` entry
      `{ targetRef: 'pr:123'|'issue:45', message }`; other targets unaffected
   e. `results` sorted score desc (stable tiebreak: number asc); report `filters` =
      `{ ...inputFilters, state: 'open' }` (v1 enumerates open items only — the
      `state` field is fixed here to satisfy the `RepoScanReport` schema);
      progress hook fires after each target **settles** (success or error):
      `done` = settled count, `likelyPlus` counts successful results with
      `score >= thresholds.likely` (errors never count)
3. LLM budget note: `llm.maxTargetsPerScan` enforcement is issue 27; this issue
   populates `ScanScope.bulk = { index, total }` (type already defined by issue 21)
   and constructs sibling refs in the canonical `pr:{number}` / `issue:{number}` form
   consumed by issue 20. Bulk scans share one `repoMetaCache` across all targets
   (single repo-meta request per run — interceptor call count asserted).
4. Tests (MockAgent): 6-target mixed repo scan → sorted results, digests shared
   (duplicate pair detected); one target 404s → 5 results + 1 error, progress hook
   still fired 6 times with `done` reaching 6 and `likelyPlus` counting successes only;
   concurrency ≤4 (in-flight counter asserted); determinism — two runs over identical
   fixtures with a fixed injected `deps.now` produce identical reports after
   normalizing the `durationMs` fields to 0 (the only sanctioned volatile field).

## Acceptance Criteria

- [ ] `RepoScanReport` schema-valid (incl. `filters.state: 'open'`); sorted; errors
      isolated per target
- [ ] Duplication signal fires across the scanned set (integration proof with 20)
- [ ] `fetchTarget`/`scanFetched` split exported with the specified contracts; all
      issue-21 tests green unchanged
- [ ] Progress hook settles-semantics verified (fires on errors too; likelyPlus
      successes-only)
- [ ] In-flight concurrency never exceeds 4
- [ ] Deterministic across runs (fixed clock; durationMs-normalized comparison)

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
