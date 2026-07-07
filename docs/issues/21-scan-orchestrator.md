# Issue 21: Single-target scan orchestrator

## Title

Implement single-target scan orchestrator producing ScanReport

## Summary

Implement `src/core/scan.ts`: the pipeline that turns a target reference into a
complete `ScanReport` — fetch, allowlist check, signal evaluation, (deferred-signal
hook), aggregation, and report assembly. Also enable the coverage thresholds reserved
in issue 03.

## Context

This is the integration point of everything in waves 1–3 (DESIGN §4.1) and the module
the CLI, Action, and bulk orchestrator all call. LLM involvement happens only through
the deferred-signal hook (issues 26/27) — this issue wires the hook, not the LLM.

## Scope

- `src/core/scan.ts`, `src/index.ts` export, integration-style tests (MockAgent)
- Enable vitest coverage thresholds (issue 03 TODO)

## Detailed Requirements

1. Export:
   ```ts
   export interface RepoMeta { description: string | null; defaultBranch: string; }
   export interface ScanScope {
     siblingsDigest: SiblingDigest[];
     bulk?: { index: number; total: number };   // set by issue 22
   }
   export interface ScanDeps {
     client: GithubClient; registry: SignalRegistry;
     config: ResolvedConfig; logger: Logger; now: () => Date;
     repoMetaCache?: Map<string, RepoMeta>;     // key "owner/name"; bulk scans share one
   }
   export async function scanTarget(deps: ScanDeps,
     ref: { type: TargetType; repo: RepoRef; number: number },
     scanScope?: ScanScope): Promise<ScanReport>
   ```
2. Pipeline order (each step timed into `durationMs` total):
   a. fetch repo meta (`RepoMeta` via `GET /repos/{o}/{r}`) — consulted from
      `deps.repoMetaCache` first, stored on fetch; repo meta is **mandatory input**
      (used by signals and config), so its fetch failure is a target-level execution
      error (DESIGN §16 row), not a skip; not budget-guarded (target-core class)
   b. fetch target (11/12) with `TruncationSink` collecting `limits.truncations`
   c. **allowlist check** (§11.2): author login in `allowlist.users` (exact,
      case-insensitive) or any label in `allowlist.labels` → short-circuit report:
      score 0, verdict `unlikely`, confidence 1, `signals: []`,
      truncations += `allowlisted:<user|label>`; return
   d. enrich author context (13), fetch templates (17's fetcher) — budget-guarded
   e. build `SignalContext` (scanScope passed through when provided)
   f. `registry.evaluateAll(ctx)` → heuristic results
   g. run deferred signals via `registry.evaluateDeferred(ctx, interim)` (issue 08),
      where `interim = {score, verdict}` from an `aggregate()` pass over the heuristic
      results; no deferred registrations → returns `[]` (no-op)
   h. final `aggregate()` over heuristic + deferred results; assemble `ScanReport`.
      The `llm` report block is derived directly from available data:
      `enabled = config.llm.enabled`; when enabled, `provider = config.llm.provider`
      and `model = config.llm.model` (they are config values); `skippedReason` = the
      `skipped.reason` of the `llm.judge` entry in the results when present.
      When the aggregate reports `activeCount === 0`, append `no-active-signals` to
      `limits.truncations` (DESIGN §9.1 edge case)
3. `generatedAt` from `deps.now()`; `tool.version` from `__VERSION__`. Report must pass
   `assertScanReport` (self-check in dev/test builds only, `process.env.NODE_ENV !== 'production'`).
4. Error semantics (§16): target fetch errors propagate typed
   (`TargetNotFoundError`, `RateLimitedError`, `WrongTargetTypeError`); optional-data
   failures never propagate (already handled per 13/17).
5. Integration tests (MockAgent end-to-end, no real network): normal PR scan produces a
   valid report with all applicable signals present; allowlisted user short-circuits
   (zero signal evaluation — spy); issue scan omits PR-only signals; rate-limited author
   context → metadata signals skipped but report completes; deferred hook receives
   interim aggregate.
6. Enable the coverage thresholds in `vitest.config.ts` (85/85/75 per issue 03).

## Acceptance Criteria

- [ ] End-to-end MockAgent scan (PR and issue) returns schema-valid reports
- [ ] Allowlist short-circuit exactly as specified (including truncations tag format)
- [ ] All-signals-disabled config produces score 0 / `uncertain` / confidence 0 with
      `no-active-signals` recorded in `limits.truncations` (test)
- [ ] Signals list contains every applicable enabled signal (skipped included), none omitted
- [ ] Typed errors propagate; optional-data failure keeps the scan alive
- [ ] Coverage thresholds active and met (`npm test -- --coverage` gates ≥85% lines on src/core)

## Validation

```bash
npm test -- scan
npm test -- --coverage
```

## Dependencies

- Blocked by: docs/issues/07, 09, 11, 12, 13, 16, 17, 18, 19

## Non-goals

- Bulk scanning (22), LLM execution (26/27), rendering (28–30), CLI/Action wiring (31–36).

## Design References

- DESIGN.md §4.1, §6 (invariants), §7.6, §9, §11.2 (allowlist), §16
