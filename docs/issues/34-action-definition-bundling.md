# Issue 34: Action definition and bundling

## Title

Add action.yml and bundled action entry with dist-check enforcement

## Summary

Create the repo-root `action.yml` exactly per DESIGN §13.1, make the bundled
`dist/action.js` (plus `dist/cli.js`, lib) a committed artifact, and activate the CI
dist-check job reserved in issue 04.

## Context

Actions execute repo content at a ref (ADR-001): the bundle must be committed and
provably in sync with sources. This issue changes the repo's dist policy from
"untracked" (issue 01) to "committed + enforced".

## Scope

- `action.yml`, `.gitignore` change (stop ignoring nothing — dist was never ignored;
  ensure committed), CI `dist-check` activation, `@actions/core` dependency,
  minimal `src/action/main.ts` that reads inputs and fails gracefully
  ("event handling lands in issue 35")

## Detailed Requirements

1. `action.yml` verbatim from DESIGN §13.1 (names, descriptions, defaults, branding,
   `runs: {using: node20, main: dist/action.js}`). Before finalizing, check GitHub's
   current runner support for `node24` (ISSUE_PLAN §8 unknown): if GA on
   github.com runners, use `node24` and update DESIGN §13.1 in the same PR; otherwise
   keep `node20` and leave a dated code comment.
2. Bundling: confirm tsup `noExternal` yields a single self-contained ESM file that
   runs under the Actions node runtime (`node dist/action.js` locally with stub env);
   `@actions/core` added to dependencies (closed-list update already anticipated by
   DESIGN §4.3).
3. Commit `dist/` (all three build outputs) — first commit of build artifacts; verify
   `.gitattributes` `linguist-generated` applies.
4. CI: replace the issue-04 placeholder with
   `npm run build && git diff --exit-code dist/ schemas/` in the `build` job.
5. Interim `main.ts`: reads `github-token` input via `@actions/core`, calls
   `core.setSecret(token)`, then `core.setFailed('slopwatch action wiring lands in issue 35')`
   — proves the bundle boots under `node20` with the toolkit included.
6. Local smoke doc: `docs/dev/action-local-run.md` — how to run the bundle with
   `GITHUB_EVENT_PATH`/`GITHUB_EVENT_NAME`/`INPUT_*` env stubs (used by 35–37 tests too).

## Acceptance Criteria

- [ ] `action.yml` matches DESIGN §13.1 field-for-field (runtime tier decision documented)
- [ ] `node dist/action.js` with stub env exits via `setFailed` cleanly (no module errors)
- [ ] CI dist-check fails when `dist/` is stale (verified once by pushing a doc-only
      change to a draft PR after touching src without rebuild, then fixed)
- [ ] `dist/action.js` contains no `require("…")` of unbundled packages
      (`grep -E "require\(|from '" dist/action.js` review — self-contained)

## Validation

```bash
npm run build && git status --short dist/   # clean after commit
node dist/action.js   # with stub env per docs/dev/action-local-run.md
```

## Dependencies

- Blocked by: docs/issues/01, 04

## Non-goals

- Event/payload logic (35), summary/outputs (36), Marketplace metadata (v2 §2.3).

## Design References

- DESIGN.md §13.1, §18.2; ADR-001; ISSUE_PLAN §8 (node runtime unknown)
