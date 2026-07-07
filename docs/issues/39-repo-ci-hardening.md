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
   third-party actions to full SHAs; add
   `docs/dev/repo-settings-checklist.md` documenting **owner-applied** settings (agents
   don't change repo settings): private vulnerability reporting ON, secret scanning +
   push protection ON, Actions default token permissions read-only, tag protection for
   `v*` (compatible with the release workflow's `v1` force-move — use a ruleset
   allowing the release workflow's app/actor), branch protection on `main` (already
   ruleset-protected per repo policy — verify).
4. No release workflow changes here (40 depends on this issue's conventions).

## Acceptance Criteria

- [ ] Dependabot opens grouped PRs (observed after merge or config-validated via schema)
- [ ] CodeQL runs green on a PR and appears in the Security tab
- [ ] Pinning audit: `grep -rEn "uses:.*@(v[0-9]+|main|master)\b" .github/workflows/` → empty
- [ ] Settings checklist complete, each item marked owner-action with rationale

## Validation

```bash
grep -rEn "uses:.*@[0-9a-f]{40}" .github/workflows/ | wc -l   # equals total uses count
gh api repos/{owner}/{repo}/code-scanning/analyses | head    # after first CodeQL run
```

## Dependencies

- Blocked by: docs/issues/04

## Non-goals

- OpenSSF Scorecard badge chasing (v2), signing commits, release workflow (40).

## Design References

- DESIGN.md §15.2 T7; research 02 §2 R7; §18 (settings the release depends on)
