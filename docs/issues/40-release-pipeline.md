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

1. Trigger: `push: tags: ['v*.*.*']`. Jobs (least privilege **per job**):
   - `verify`: `permissions: {contents: read}` — full CI equivalent (lint, typecheck,
     test, build, dist-check, schemas-check); version guard step:
     `test "v$(node -p "require('./package.json').version")" = "$GITHUB_REF_NAME"`
     (normalizes the leading `v`)
   - `publish` (needs verify): `permissions: {contents: read, id-token: write}`;
     setup-node with `registry-url: https://registry.npmjs.org`;
     `npm publish --provenance --access public` (trusted publishing — the repo must
     contain no npm token secret; fails loudly if the publisher isn't configured)
   - `post-release` (needs publish): `permissions: {contents: write}`;
     **stable tags only** (`if: ${{ !contains(github.ref_name, '-') }}`): move the
     floating major tag (`git tag -f v1 && git push -f origin v1` — the §18.1
     sanctioned tag-scoped force-push; prerelease tags like `v0.1.0-rc.1` never move
     it), then `gh release create "$GITHUB_REF_NAME" --generate-notes`
     (prereleases get `--prerelease`)
2. `docs/dev/release-runbook.md`: ordered steps — version bump PR (`npm version --no-git-tag-version`,
   update dist/schemas, merge) → **owner gates** before first release (each explicitly
   checkboxed): (a) **final package-name confirmation** (ADR-006 / DESIGN §18.4 —
   `@slopwatch/cli` vs fallback; owner decision recorded in the runbook), (b) npm
   org/scope creation + availability check, (c) trusted-publisher configuration on
   npmjs.com (owner-manual; agents present steps only) → owner pushes the release tag
   (permitted by the issue-39 tag rules: creation is admin-allowed) → verify provenance
   badge on npm + `npm view @slopwatch/cli` → smoke `npx @slopwatch/cli --version`.
3. Workflow follows repo conventions (pinned SHAs, minimal permissions, concurrency
   guard `release-${{ github.ref }}`).
4. Failure paths documented in the runbook: publish failed after tag (delete nothing;
   fix forward with a patch tag), OIDC misconfig symptoms.

## Acceptance Criteria

- [ ] `actionlint` passes on `release.yml` (real syntax/expression lint, not `gh workflow view`)
- [ ] An rc tag (`v0.0.1-rc.0`) run: `verify` green including the version guard, then
      `publish` fails **only** at the OIDC/trusted-publishing step (expected before the
      owner gates), and `post-release` does not run (needs-chain) — proving wiring
      without publishing
- [ ] `post-release` stable-only condition present (`!contains(github.ref_name, '-')`);
      its live execution is validated on the first owner-gated real release (runbook step)
- [ ] Runbook covers all three owner gates (name confirmation, org creation, trusted
      publisher) with exact npmjs.com navigation steps
- [ ] No npm token secret is referenced by any workflow or script (Validation grep on
      `.github/`, `package.json`, `scripts/`)

## Validation

```bash
grep -rn "NODE_AUTH_TOKEN\|NPM_TOKEN" .github/ package.json scripts/ 2>/dev/null; echo "exit=$? (expect 1 = no matches)"
brew install actionlint 2>/dev/null || true
actionlint .github/workflows/release.yml
```

## Dependencies

- Blocked by: docs/issues/34, 39

## Non-goals

- Marketplace listing (v2 §2.3), changelog automation (release notes generation suffices),
  npm dispute filing (post-v1, research 03 §2-D).

## Design References

- DESIGN.md §18 (all); ADR-006; research 03; §15.2 T7
