# Issue 36: Action summary and outputs

## Title

Implement Action job summary, outputs, report file, fail-above

## Summary

Implement `src/action/summary.ts` and finish `main.ts`: write the markdown report to
the job summary, set the three outputs, persist the JSON report, and apply the
`fail-above` threshold per DESIGN §13.3.

## Context

This is the maintainer-facing surface of the Action. The job summary renders untrusted
content — it must go through the issue-29 renderer (already injection-hardened), never
ad-hoc string building.

## Scope

- `src/action/summary.ts`, `main.ts` completion, tests

## Detailed Requirements

1. Summary: `core.summary.addRaw(renderMarkdown(report)).write()` — no additional
   interpolation of report fields into raw strings; if the rendered markdown exceeds
   the step-summary limit (1 MiB), truncate to the summary table + a note (implement a
   `fitForSummary(md, maxBytes)` helper that never cuts inside a fence).
2. Outputs (§13.1): `score` (string int), `verdict`, `report-path` — JSON written via
   `renderJson(report, {pretty: true})` to
   `path.join(process.env.RUNNER_TEMP, 'slopwatch-report.json')`. `RUNNER_TEMP` is
   always set on GitHub-hosted runners (§13.3 exact location); the `os.tmpdir()`
   fallback exists **only** for local smoke runs and logs a warning when used.
3. `fail-above`: when set and `score >= threshold` →
   `core.setFailed('slop score {score} >= threshold {threshold}')` (§13.3 exact text);
   otherwise succeed. Infrastructure failures use the issue-35 mapping
   (`core.setFailed('slopwatch: <error.message>')`).
4. README example escape-hatch note (content lands in 41; this issue exports the
   `fitForSummary` helper and exact output names it documents).
5. This issue modifies Action source: rebuild and commit `dist/` in the same PR
   (dist-check from issue 34 enforces it).
5. Tests: summary file written via `GITHUB_STEP_SUMMARY` temp file (toolkit picks it
   up); outputs asserted via `GITHUB_OUTPUT` file parsing; fail-above boundary
   (equal → failed); oversized markdown truncation preserves fence integrity
   (property test with hostile excerpts); report file schema-validates.

## Acceptance Criteria

- [ ] End-to-end (stub env + MockAgent): pull_request fixture → summary written,
      3 outputs set, JSON file valid, exit success
- [ ] fail-above equal-boundary fails with the exact message text
- [ ] Summary truncation never splits a code fence (hostile fixture)
- [ ] No direct string concatenation of report fields into summary (code review + grep
      for `addRaw(` usages — single call site)

## Validation

```bash
npm test -- action/summary
npm run build && git diff --exit-code dist/
# full local smoke (env stubs per docs/dev/action-local-run.md):
GITHUB_EVENT_NAME=workflow_dispatch \
GITHUB_EVENT_PATH=test/fixtures/events/dispatch.json \
GITHUB_REPOSITORY=Saber5656/slopwatch \
RUNNER_TEMP=$(mktemp -d) \
GITHUB_STEP_SUMMARY=$(mktemp) \
GITHUB_OUTPUT=$(mktemp) \
INPUT_GITHUB-TOKEN=dummy INPUT_TARGET=pr:1 \
node dist/action.js   # expected: fails at the GitHub API call unless mocked — proves wiring
```

## Dependencies

- Blocked by: docs/issues/28, 29, 35

## Non-goals

- Artifact upload (documented as a user-side `actions/upload-artifact` step in 41);
  PR comments/labels (ADR-002).

## Design References

- DESIGN.md §13.1, §13.3, §14.2; §15.2 T5
