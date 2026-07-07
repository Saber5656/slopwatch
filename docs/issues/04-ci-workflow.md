# Issue 04: CI workflow

## Title

Add hardened CI workflow (lint, typecheck, test, build)

## Summary

Create `.github/workflows/ci.yml` running lint, format check, typecheck, tests, and a
build job on every PR and push to `main`, following the repo's own security guidance
(pinned SHAs, least privilege).

## Context

This repo must practice what slopwatch preaches: research 02 §2 R7 requires pinned
third-party actions and read-only default permissions. CI is the gate every subsequent
issue's Validation section relies on.

## Scope

- `.github/workflows/ci.yml` only.

## Detailed Requirements

1. Triggers: `pull_request` (all branches), `push` to `main`.
2. Top level (block style — flow style breaks with `${{ }}`):

   ```yaml
   permissions:
     contents: read
   concurrency:
     group: ci-${{ github.ref }}
     cancel-in-progress: true
   ```

3. Jobs (all `runs-on: ubuntu-latest`):
   - `checks`: matrix `node-version: ['20.x', '24.x']`; steps: checkout → setup-node
     (matrix version, `cache: npm`) → `npm ci` → `npm run lint` → `npm run format:check` →
     `npm run typecheck` → `npm test`.
   - `build`: steps: checkout → setup-node (`node-version: '20.x'`, `cache: npm`) →
     `npm ci` → `npm run build` → placeholder step
     `run: echo "dist-check activates in issue 34"` (the real
     `git diff --exit-code dist/` lands with issue 34).
4. Every `uses:` is pinned to a **full commit SHA** with the version as a trailing
   comment, e.g. `uses: actions/checkout@<full-sha> # v4`. Implementer must look up the
   current stable SHAs from the official repos at implementation time.
5. No secrets referenced anywhere; no `pull_request_target`.

## Acceptance Criteria

- [ ] CI runs on a test PR and all jobs pass
- [ ] Both Node 20 and Node 24 matrix legs pass
- [ ] `permissions` and `concurrency` blocks present exactly as specified
- [ ] Every `uses:` reference is a full 40-hex-char commit SHA — the negative audit
      below returns nothing (this rejects `@v4`, `@main`, `@master`, `@latest`, and
      short SHAs alike)

## Validation

```bash
# local approximation
npm ci && npm run lint && npm run format:check && npm run typecheck && npm test && npm run build
# pinning audit: every third-party `uses:` must carry a full 40-hex SHA (PINNING-OK = pass)
grep -hE '^\s*(-\s*)?uses:' .github/workflows/*.yml | grep -vE 'uses:\s*\./' \
  | grep -vE '@[0-9a-f]{40}(\s+#.*)?$' || echo PINNING-OK
# remote verification (after pushing the branch):
gh pr create --draft --title "ci: verify workflow" --body "CI verification" || true
gh pr checks --watch
```

## Dependencies

- Blocked by: docs/issues/01, 02, 03

## Non-goals

- CodeQL/Dependabot (issue 39), release workflow (issue 40), dist-check enforcement (issue 34),
  self-test workflow (issue 37).

## Design References

- DESIGN.md §17, §15.2 T7; docs/research/02 §2 (R7)
