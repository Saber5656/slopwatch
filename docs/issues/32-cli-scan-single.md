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

1. `parseTargetRef(kind: 'pr'|'issue', ref: string, repoFlag?: string)` — exact
   grammar (anything else → usage error, exit 2, message listing the accepted forms):
   - URL: `/^https:\/\/github\.com\/([\w.-]+)\/([\w.-]+)\/(pull|issues)\/(\d{1,7})(?:[\/?#].*)?$/`
     (trailing slash/query/fragment tolerated and ignored); path kind must match the
     subcommand (`pull`→pr, `issues`→issue), mismatch → usage error suggesting the
     right command
   - short: `/^([\w.-]+)\/([\w.-]+)#(\d{1,7})$/`
   - bare: `/^\d{1,7}$/` — requires `--repo` matching `/^[\w.-]+\/[\w.-]+$/`, else
     usage error naming `--repo`
   - number range 1..9999999 (regex-enforced); leading zeros accepted, parsed as int
2. Command flow: parse → `scanTarget` (21) → render (format from 31) → stdout or
   `--output` file (then `summaryLine` from issue 30, exact format, to stdout) →
   exit 1 if `--fail-above` set and `score >= failAbove`, else 0.
3. `scan issue` surfaces `WrongTargetTypeError` as exit 3 with the §7.5 message.
4. Tests are **execa end-to-end** (DESIGN §17 CLI row) using a spawn helper
   `test/helpers/cliE2e.ts`: it runs `node dist/cli.js …` with
   `NODE_OPTIONS=--import <abs path to test/helpers/mockBoot.mjs>`; `mockBoot.mjs`
   reads `SLOPWATCH_TEST_ROUTES` (env var: path to a JSON file of
   `{method, path, status, body}` route fixtures) and installs the undici MockAgent
   with `disableNetConnect()` before the CLI entry executes. Coverage: ref matrix
   (all accepted + ≥4 rejected forms with exact messages), json/table/markdown happy
   paths (stdout parses / snapshot), `--output` writes file + exact summary line,
   fail-above boundary (score == threshold → exit 1). `parseTargetRef` additionally
   unit-tested directly for the full grammar table.

## Acceptance Criteria

- [ ] Ref parsing matrix fully tested (accepted and rejected forms with messages)
- [ ] `--format json` stdout parses and validates against the report schema (execa run)
- [ ] `slopwatch scan pr <ref> --output r.json` writes a schema-valid file and stdout
      carries exactly the issue-30 summary line (execa run)
- [ ] `--fail-above` boundary semantics (>=) verified
- [ ] Kind-mismatch URL error suggests the correct subcommand
- [ ] E2e helper blocks real network (`disableNetConnect` — unmatched route fails the test)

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
