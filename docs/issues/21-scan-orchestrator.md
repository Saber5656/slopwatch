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
   export interface ScanDeps { client: GithubClient; registry: SignalRegistry;
     config: ResolvedConfig; logger: Logger; now: () => Date; }
   export async function scanTarget(deps: ScanDeps,
     ref: { type: TargetType; repo: RepoRef; number: number },
     scanScope?: ScanScope): Promise<ScanReport>
   ```
2. Pipeline order (each step timed into `durationMs` total):
   a. fetch repo meta (default branch, description) — 1 budget unit, cached per repo in deps
   b. fetch target (11/12) with `TruncationSink` collecting `limits.truncations`
   c. **allowlist check** (§11.2): author login in `allowlist.users` (exact,
      case-insensitive) or any label in `allowlist.labels` → short-circuit report:
      score 0, verdict `unlikely`, confidence 1, `signals: []`,
      truncations += `allowlisted:<user|label>`; return
   d. enrich author context (13), fetch templates (17's fetcher) — budget-guarded
   e. build `SignalContext` (scanScope passed through when provided)
   f. `registry.evaluateAll(ctx)` → heuristic results
   g. run deferred signals via the issue-08 hook, passing the interim aggregate
      (hook signature: `(interim: {score, verdict}) => Promise<SignalResult[]>`);
      no deferred registrations → no-op
   h. final `aggregate()` over heuristic + deferred results; assemble `ScanReport`
      (`llm` block: `{enabled: config.llm.enabled}` — provider/model/skippedReason
      filled by issue 26's deferred signal through a typed side-channel on its result)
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
