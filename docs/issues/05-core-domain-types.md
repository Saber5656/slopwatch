# Issue 05: Core domain types

## Title

Implement core domain types and report zod schemas

## Summary

Create `src/core/types.ts` with the exact interfaces from DESIGN.md §6 and
`src/core/report/schema.ts` with zod schemas for `ScanReport`/`RepoScanReport`,
including the documented invariants.

## Context

The domain model is the contract every module compiles against and the report schema
is a public API (G6). DESIGN.md §6 is authoritative — transcribe, don't improvise.

## Scope

- `src/core/types.ts` (all types from DESIGN §6, exported)
- `src/core/report/schema.ts`: `scanReportSchema`, `repoScanReportSchema`, and
  `targetSchema` (zod validation of `PullRequestTarget | IssueTarget`, used by the
  fixture-corpus loader, issue 15) — all `strict()`; this is the schema home per
  DESIGN §4.2/§6; `report/json.ts` (issue 28) is the renderer
- `src/index.ts` re-exports types + schemas
- Unit tests

## Detailed Requirements

1. Transcribe every interface/type in DESIGN.md §6 verbatim (names, fields, unions,
   comments trimmed to essentials). Add `zod` to dependencies (first entry from the
   closed list, DESIGN §4.3).
2. zod schemas enforce invariants: scores `int().min(0).max(100)`; confidences
   `min(0).max(1)`; weights `min(0)`; `schemaVersion: z.literal(1)`; `signals` array
   items validate `SignalResult` including the `skipped` shape with a refinement:
   when `skipped` is present, `score === 0 && confidence === 0`; `evidence` max
   length 5; `evidence[].excerpt` max 240 chars; ISO-8601 check via
   `z.string().datetime()`. `repoScanReportSchema` composes `scanReportSchema` for
   `results[]` and validates `errors[]`/`filters` shapes.
3. Export helpers `assertScanReport(x: unknown): ScanReport` and
   `assertRepoScanReport(x: unknown): RepoScanReport` (parse + typed return) used
   later by renderers/tests.
4. Type-level parity tests for **both** report types: `z.infer<typeof scanReportSchema>`
   assignable to `ScanReport` and vice versa (compile-time; pattern
   `type _check = Expect<Equal<A, B>>` or `satisfies` assertions); same for
   `RepoScanReport`.
5. No runtime logic beyond validation helpers.

## Acceptance Criteria

- [ ] All DESIGN §6 types exist with exact names and field sets
- [ ] `assertScanReport` accepts a valid fixture and rejects: score 101, confidence 1.2,
      negative weight, skipped entry with non-zero score, 6 evidence entries,
      300-char excerpt, unknown top-level key (each a distinct test)
- [ ] `assertRepoScanReport` accepts a valid fixture and rejects an invalid nested
      result and an unknown top-level key
- [ ] Compile-time parity checks present for both report types (mismatch breaks `npm run typecheck`)
- [ ] `targetSchema` accepts valid PR and issue targets and rejects a PR target with a
      missing `files` array and an issue target carrying PR-only fields
- [ ] `zod` is the only new runtime dependency

## Validation

```bash
npm run typecheck && npm test -- types
```

## Dependencies

- Blocked by: docs/issues/01, 03

## Non-goals

- Config schema (issue 07), JSON rendering/serialization order (issue 28),
  JSON Schema artifact generation (issue 28).

## Design References

- DESIGN.md §6 (domain model), §14.1; ADR-005
