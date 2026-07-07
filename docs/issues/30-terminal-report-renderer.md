# Issue 30: Terminal report renderer

## Title

Implement terminal table renderer with color handling

## Summary

Implement `src/core/report/terminal.ts`: human-readable TTY output with verdict
coloring, honoring `--no-color`/`NO_COLOR`, plus the compact one-line summary used
with `--output`.

## Context

Default CLI format on a TTY (§12.2). Must stay dependency-light: hand-rolled ANSI
constants, no chalk (closed dependency list, DESIGN §4.3).

## Scope

- `src/core/report/terminal.ts`, tests

## Detailed Requirements

1. `renderTerminal(report: ScanReport, opts: { color: boolean }): string`:
   header `slopwatch — {repo}#{number} ({type})`; score line `score 62/100 — likely
   (coverage 78%)` colored by verdict (unlikely=green, uncertain=yellow, likely=
   yellow-bold, very-likely=red) when `opts.color`; fixed disclaimer line (plain-text
   variant of §14.3 constant); aligned signal table (columns: SIGNAL, SCORE, WEIGHT,
   NOTE — padEnd alignment, NOTE = first evidence summary, sanitized, ≤60 chars);
   skipped signals one dim line each; truncations footer.
2. `renderTerminalRepo(report: RepoScanReport, opts): string` — aligned summary table
   sorted as given + errors block; no per-target detail (that's `--format markdown`'s job).
3. `summaryLine(report): string` — `slopwatch: {repo}#{n} score {s}/100 ({verdict})`
   for the `--output <file>` stdout echo (§12.2).
4. ANSI codes as local constants; zero new dependencies. All dynamic text passes
   `sanitizeExcerpt` (terminal is also an injection surface — ANSI from titles must
   already be gone, defense in depth).
5. Tests: snapshots with color on/off; alignment with long signal ids; hostile title
   fixture renders without raw ESC bytes (assert `!/(?!\[[0-9;]*m)/` and with
   color off: no ESC at all).

## Acceptance Criteria

- [ ] Color output only when `opts.color` (CLI resolves TTY/NO_COLOR — issue 31)
- [ ] Snapshots stable; no ESC bytes at all with color off
- [ ] Table alignment correct for ids up to 32 chars (fixture)
- [ ] Zero new runtime dependencies

## Validation

```bash
npm test -- report/terminal
```

## Dependencies

- Blocked by: docs/issues/21 (and 22 for repo variant)

## Non-goals

- TTY detection / flag parsing (31), spinners/progress (33 handles progress on stderr).

## Design References

- DESIGN.md §12.2, §12.5, §14.3, §14.4, §14.5
