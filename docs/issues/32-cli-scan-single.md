# Issue 32: CLI single-target scan commands

## Title

Implement `slopwatch scan pr` and `scan issue` commands

## Summary

Implement `src/cli/commands/scanPr.ts` and `scanIssue.ts`: ref parsing (URL /
`owner/repo#N` / bare number + `--repo`), single-target scan via core (21), rendering
per resolved format, `--output`, and `--fail-above`.

## Context

First user-visible feature. Ref parsing must be strict and helpful — bad refs are the
most common first-touch error.

## Scope

- Both command modules + `src/cli/refParse.ts`, execa tests with MockAgent env

## Detailed Requirements

1. `parseTargetRef(kind: 'pr'|'issue', ref: string, repoFlag?: string)`:
   accepted forms — `https://github.com/{o}/{r}/pull/{n}` (pr),
   `https://github.com/{o}/{r}/issues/{n}` (issue), `{o}/{r}#{n}`, bare `{n}` with
   `--repo {o}/{r}`; anything else → usage error (exit 2) with the three accepted forms
   in the message. URL kind mismatch (pull URL to `scan issue`) → usage error
   suggesting the right command.
2. Command flow: parse → `scanTarget` (21) → render (format from 31) → stdout or
   `--output` file (then `summaryLine` to stdout) → exit 1 if `--fail-above` set and
   `score >= failAbove`, else 0.
3. `scan issue` surfaces `WrongTargetTypeError` as exit 3 with the §7.5 message.
4. Tests (execa + MockAgent via env-injected `GITHUB_API_URL`? — no: core client fixed
   to api.github.com per §7.2; instead spawn tests set `setGlobalDispatcher` in-process
   by invoking the command module's `run()` directly, and reserve execa for pure
   flag/exit behavior with a mocked module boundary): ref matrix (all accepted + 4
   rejected forms), json/table/markdown happy paths, `--output` writes file + summary
   line, fail-above boundary (score == threshold → exit 1).

## Acceptance Criteria

- [ ] Ref parsing matrix fully tested (accepted and rejected forms with messages)
- [ ] `--format json` stdout parses and validates against the report schema
- [ ] `--output r.json && cat r.json` round-trips; stdout carries only the summary line
- [ ] `--fail-above` boundary semantics (>=) verified
- [ ] Kind-mismatch URL error suggests the correct subcommand

## Validation

```bash
npm test -- cli/scanSingle
```

## Dependencies

- Blocked by: docs/issues/21, 31

## Non-goals

- Bulk scanning (33), multi-ref invocation, closed targets.

## Design References

- DESIGN.md §12.1, §12.2, §12.4; §7.4/§7.5 (errors)
