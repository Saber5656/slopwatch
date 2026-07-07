# Issue 40: Release pipeline

## Title

Implement release workflow: npm trusted publishing, provenance, major tag

## Summary

Implement `.github/workflows/release.yml` per DESIGN §18: tag-triggered test/build/
publish with npm Trusted Publishing (OIDC) + provenance, floating `v1` tag update, and
GitHub Release creation — plus the owner-gate checklist from ADR-006.

## Context

This is the supply-chain-critical path (T7). No npm token secrets: OIDC only. The
package name has an unresolved external conflict — the owner gate (ADR-006, research 03)
is part of this issue's definition of done.

## Scope

- `.github/workflows/release.yml`, `docs/dev/release-runbook.md`

## Detailed Requirements

1. Trigger: `push: tags: ['v*.*.*']`. Jobs:
   - `verify`: full CI equivalent (lint, typecheck, test, build, dist-check, schemas-check)
   - `publish` (needs verify): `permissions: {contents: write, id-token: write}`;
     setup-node with `registry-url: https://registry.npmjs.org`;
     `npm publish --provenance --access public` (no `NODE_AUTH_TOKEN` — trusted
     publishing; fails loudly if the publisher isn't configured);
     assert published version == tag (guard step comparing `package.json` vs
     `GITHUB_REF_NAME`)
   - `post-release` (needs publish): force-move `v1` (`git tag -f v1 && git push -f origin v1`
     — the §18.1 sanctioned tag-scoped force-push), `gh release create` with generated notes
2. `docs/dev/release-runbook.md`: ordered steps — version bump PR (`npm version --no-git-tag-version`,
   update dist/schemas, merge) → **owner gates** before first release: npm org/scope
   creation + availability check (ADR-006 fallback decision point), trusted-publisher
   configuration on npmjs.com (owner-manual; agents present steps only) → push tag →
   verify provenance badge on npm + `npm view @slopwatch/cli` → smoke `npx @slopwatch/cli --version`.
3. Workflow follows repo conventions (pinned SHAs, minimal permissions, concurrency
   guard `release-${{ github.ref }}`).
4. Failure paths documented in the runbook: publish failed after tag (delete nothing;
   fix forward with a patch tag), OIDC misconfig symptoms.

## Acceptance Criteria

- [ ] Dry validation: workflow parses (`gh workflow view`), a `v0.0.1-rc.0` pre-tag on a
      fork/test run reaches the publish step and fails only at OIDC (expected before owner gate)
- [ ] `v1` tag move + GitHub Release steps proven on the rc run (release created, tag moved)
- [ ] Runbook covers both owner gates with exact npmjs.com navigation steps
- [ ] No `NPM_TOKEN`/`NODE_AUTH_TOKEN` anywhere in the repo (grep)

## Validation

```bash
grep -rn "NODE_AUTH_TOKEN\|NPM_TOKEN" . --exclude-dir=node_modules   # empty
gh workflow view release.yml
```

## Dependencies

- Blocked by: docs/issues/34, 39

## Non-goals

- Marketplace listing (v2 §2.3), changelog automation (release notes generation suffices),
  npm dispute filing (post-v1, research 03 §2-D).

## Design References

- DESIGN.md §18 (all); ADR-006; research 03; §15.2 T7
