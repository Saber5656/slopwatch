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
- `src/core/report/schema.ts`: `scanReportSchema`, `repoScanReportSchema` (zod, `strict()`)
- `src/index.ts` re-exports types + schemas
- Unit tests

## Detailed Requirements

1. Transcribe every interface/type in DESIGN.md §6 verbatim (names, fields, unions,
   comments trimmed to essentials). Add `zod` to dependencies (first entry from the
   closed list, DESIGN §4.3).
2. zod schemas enforce invariants: scores `int().min(0).max(100)`; confidences
   `min(0).max(1)`; `schemaVersion: z.literal(1)`; `signals` array items validate
   `SignalResult` including `skipped` shape; `evidence` max length 5;
   `evidence[].excerpt` max 240 chars; ISO-8601 check via `z.string().datetime()`.
3. Export helper `assertScanReport(x: unknown): ScanReport` (parse + typed return) used
   later by renderers/tests.
4. Type-level parity test: `satisfies`-based check that `z.infer<typeof scanReportSchema>`
   is assignable to `ScanReport` and vice versa (compile-time; see pattern
   `type _check = Expect<Equal<A, B>>` or `satisfies` assertions).
5. No runtime logic beyond validation helpers.

## Acceptance Criteria

- [ ] All DESIGN §6 types exist with exact names and field sets
- [ ] `assertScanReport` accepts a valid fixture and rejects: score 101, confidence 1.2,
      6 evidence entries, 300-char excerpt, unknown top-level key (each a distinct test)
- [ ] Compile-time parity check present (mismatch breaks `npm run typecheck`)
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
