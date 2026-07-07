# Issue 28: JSON report renderer

## Title

Implement JSON renderer, stable serialization, published JSON Schema

## Summary

Implement `src/core/report/json.ts` (stable-key-order serialization of
`ScanReport`/`RepoScanReport`) and the build step that publishes
`schemas/scan-report.schema.json` generated from the zod schemas.

## Context

JSON is the machine contract (G6). Stable key order makes stored reports diffable
(DESIGN §14.1); the published JSON Schema lets third parties validate without our code.

## Scope

- `src/core/report/json.ts`, `scripts/generate-schemas.ts`, npm script `schemas`,
  `schemas/` output committed
- Tests

## Detailed Requirements

1. `renderJson(report: ScanReport | RepoScanReport, opts?: { pretty?: boolean }): string`
   — validates via the zod schema first (throws on internal inconsistency), serializes
   with a fixed key order equal to the interface declaration order in DESIGN §6
   (implement with an explicit key-order map, not object-spread luck); `pretty` = 2-space
   indent (CLI default), otherwise compact single line.
2. Output invariants: trailing newline exactly one; no ANSI; numbers as JSON numbers
   (confidence 2-decimal rounding happens at aggregation, not here).
3. `scripts/generate-schemas.ts`: uses `zod-to-json-schema` (devDependency — permitted
   by the DESIGN §4.3 dev-dependency rule; runtime closed list untouched) to emit both
   §14.1 artifacts — `schemas/scan-report.schema.json` and
   `schemas/repo-scan-report.schema.json` — with `$id`
   `https://github.com/Saber5656/slopwatch/blob/main/schemas/<name>.schema.json`;
   npm script `"schemas": "tsx scripts/generate-schemas.ts"` (add `tsx` devDependency)
   and a CI step (append to issue-04 workflow) `npm run schemas && git diff --exit-code schemas/`.
4. Tests: **two fixtures** — one full `ScanReport`, one full `RepoScanReport` —
   snapshot each (pretty + compact); key-order stability (serialize → parse →
   serialize idempotent, both types); each fixture validates against its own generated
   JSON Schema via `ajv` (devDependency, test-only).

## Acceptance Criteria

- [ ] Byte-identical output across two runs for the same report (test, both report types)
- [ ] Both generated schema files committed and CI-checked for drift
- [ ] ScanReport fixture validates against scan-report.schema.json; RepoScanReport
      fixture against repo-scan-report.schema.json (ajv)
- [ ] Invalid report object (score 200) throws before serialization

## Validation

```bash
npm test -- report/json
npm run schemas && git diff --exit-code schemas/
```

## Dependencies

- Blocked by: docs/issues/05, 21

## Non-goals

- Markdown/terminal formats (29/30); schema versioning strategy beyond `schemaVersion: 1`.

## Design References

- DESIGN.md §14.1, §6; G6
