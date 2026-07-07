# Issue 33: CLI bulk scan command

## Title

Implement `slopwatch scan repo` bulk command

## Summary

Implement `src/cli/commands/scanRepo.ts`: repo-wide scans with `--type/--since/--limit`,
progress reporting, `--allow-partial`, and the 1000-target guard.

## Context

The morning-triage workflow (persona 1, DESIGN §3). Bulk exit semantics and the `--yes`
guard protect users from accidental rate-limit burns.

## Scope

- Command module + `--since` shorthand parsing, tests

## Detailed Requirements

1. Args/flags: positional `owner/repo` (validated `^[\w.-]+/[\w.-]+$`);
   `--type pr|issue|all` (default `all`); `--since <ISO|Nd>` (shorthand `^(\d{1,3})d$`
   → now − N days, injected clock; invalid → usage error); `--limit N` per DESIGN
   §12.3: must parse as an integer in 1..1000 (non-integer, `0`, negative, `NaN`,
   `> 1000` → usage error exit 2 with the constraint in the message); values in
   501..1000 additionally require `--yes` (usage error naming the guard otherwise);
   `--allow-partial` (§12.4).
2. Requires an authenticated client: no token → ConfigError (exit 2) with message
   `bulk scans require a GitHub token (set GITHUB_TOKEN or use --token-env)` (§16 row 1).
3. Flow: `scanRepo` (22) with progress hook → stderr lines
   `scanned {done}/{total} ({likelyPlus} likely+)` (suppressed by `--quiet`) → render
   repo report (format rules as in 32; `--output` echoes `summaryLineRepo` from issue
   30) → exit rules (§12.4 exactly): `errors[]` non-empty AND (no `--allow-partial` OR
   `results.length === 0`) → 3; otherwise threshold check vs **max** result score → 1/0.
4. `--fail-above` with zero results and zero errors (empty repo) → exit 0 with an
   empty-report render.
5. Tests (execa e2e via the issue-32 helper): since-shorthand matrix (`30d`, `007d`,
   `30x`✗, ISO pass-through, invalid ISO✗); token guard; partial-failure exits —
   without `--allow-partial` → 3, with it and ≥1 result → threshold rules, with it and
   0 results → 3; limit matrix (`0`✗, `-5`✗, `1.5`✗, `abc`✗, `1001`✗ always,
   `600` without `--yes`✗, `600 --yes`✓, `100`✓); progress lines on stderr only.

## Acceptance Criteria

- [ ] Full limit matrix passes (all nine cases in requirement 5)
- [ ] Exit-code semantics for partial failures match §12.4 exactly, including the
      all-targets-failed + `--allow-partial` → 3 case
- [ ] `--output` stdout echo is exactly `summaryLineRepo` (issue 30 format)
- [ ] Progress appears on stderr and never in stdout payload
- [ ] JSON output validates against `repo-scan-report.schema.json`

## Validation

```bash
npm test -- cli/scanRepo
```

## Dependencies

- Blocked by: docs/issues/22, 31

## Non-goals

- Watch mode, incremental rescans, CSV export (all v2 candidates).

## Design References

- DESIGN.md §12.1–§12.5, §16; §7.3 (concurrency)
