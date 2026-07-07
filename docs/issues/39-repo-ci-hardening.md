# Issue 39: Repository and CI hardening

## Title

Harden repo: Dependabot, CodeQL, pinning audit, settings checklist

## Summary

Add the supply-chain and analysis guardrails from DESIGN §15.2 T7: Dependabot config,
CodeQL workflow, an actions-pinning audit, and a documented checklist of GitHub
settings for the owner to apply.

## Context

The repo preaches CI hygiene (research 02); it must demonstrably practice it before
the release pipeline (40) exists.

## Scope

- `.github/dependabot.yml`, `.github/workflows/codeql.yml`,
  `docs/dev/repo-settings-checklist.md`, pinning audit fix-ups

## Detailed Requirements

1. `dependabot.yml`: weekly `npm` (grouped minor+patch into one PR, majors separate)
   and weekly `github-actions` ecosystems; commit-message prefix `chore(deps)`.
2. `codeql.yml`: `javascript-typescript` language matrix; triggers: PR to main + weekly
   schedule; `permissions: {actions: read, contents: read, security-events: write}`;
   actions pinned by SHA (repo convention).
3. Pinning audit: verify every workflow (`ci.yml`, `selftest.yml`, `codeql.yml`) pins
   **third-party** actions to full SHAs (local `uses: ./` references are exempt); add
   `docs/dev/repo-settings-checklist.md` documenting **owner-applied** settings (agents
   don't change repo settings): private vulnerability reporting ON, secret scanning +
   push protection ON, Actions default token permissions read-only, two tag rules —
   (a) release tags `v[0-9]+.[0-9]+.[0-9]+`: immutable once created (no update/delete
   for anyone including workflows; **creation** stays allowed for repo admins — that is
   how the owner triggers a release), (b) floating major tag `v[0-9]+`: update
   permitted only for the release workflow's actor (the §18.1 sanctioned force-move) —
   and branch protection on `main` (already ruleset-protected per repo policy — verify).
4. No release workflow changes here (40 depends on this issue's conventions).

## Acceptance Criteria

- [ ] `dependabot.yml` validates against the official schema and contains the grouping
      + weekly-interval keys (exact commands in Validation; observing actual grouped
      PRs is a post-merge follow-up note, not a gate)
- [ ] CodeQL: latest workflow run concluded `success` and ≥1 analysis is listed by the
      code-scanning API (commands in Validation)
- [ ] Pinning audit passes: every third-party `uses:` carries a full 40-hex commit SHA
      (the Validation pipeline prints `PINNING-OK`, meaning the negative grep matched
      nothing; local `uses: ./` exempt)
- [ ] Settings checklist complete, each item marked owner-action with rationale
      (both tag rules present)

## Validation

```bash
# pinning audit (third-party only; PINNING-OK = pass)
grep -hE '^\s*(-\s*)?uses:' .github/workflows/*.yml | grep -vE 'uses:\s*\./' \
  | grep -vE '@[0-9a-f]{40}(\s+#.*)?$' || echo PINNING-OK
# dependabot config schema + required keys
npx --yes check-jsonschema --builtin-schema vendor.dependabot .github/dependabot.yml
grep -E 'interval:\s*"?weekly|groups:' .github/dependabot.yml
# codeql health (after the workflow has run once on a PR)
gh run list --workflow=codeql.yml --limit 1 --json conclusion -q '.[0].conclusion'   # "success"
gh api repos/{owner}/{repo}/code-scanning/analyses -q 'length'                       # >= 1
```

## Dependencies

- Blocked by: docs/issues/04

## Non-goals

- OpenSSF Scorecard badge chasing (v2), signing commits, release workflow (40).

## Design References

- DESIGN.md §15.2 T7; research 02 §2 R7; §18 (settings the release depends on)
