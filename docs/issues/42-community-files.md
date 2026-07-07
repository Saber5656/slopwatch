# Issue 42: Community files

## Title

Add CONTRIBUTING, CODE_OF_CONDUCT, issue/PR templates

## Summary

Add the contributor-facing files: CONTRIBUTING.md (dev setup + the signal contract),
Contributor Covenant CoC, structured issue forms, and a PR template — designed so this
repo's own triage benefits from the same anti-slop hygiene the tool promotes.

## Context

DESIGN §8.5 promises the signal contract lives in CONTRIBUTING.md. Issue forms with
required fields are themselves a slop defense (and what `text.template-noncompliance`
rewards) — dogfooding in document form.

## Scope

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/{bug.yml,signal-proposal.yml,question.yml,config.yml}`,
  `.github/PULL_REQUEST_TEMPLATE.md`

## Detailed Requirements

1. `CONTRIBUTING.md`: dev setup (`npm ci`, build/test/lint commands from issue 01–03);
   project map (one paragraph per src/core subdir, mirroring DESIGN §4.2); **signal
   contract** section restating §8.5 verbatim (file, registration, catalog row,
   fixtures 0/mid/high, tests, FP notes required); PR expectations (small, one concern,
   tests green, no new runtime deps without a design update — §4.3 closed list);
   AI-assistance disclosure request (honest stance: assisted fine, mass-produced not —
   phrased per §14.3 tone).
2. `CODE_OF_CONDUCT.md`: Contributor Covenant 2.1 verbatim with contact = repository
   owner's GitHub profile contact.
3. Issue forms (YAML): `bug.yml` (version, surface CLI/Action, repro, expected/actual —
   all `required: true`), `signal-proposal.yml` (proposed id matching the §8.1 regex,
   category, detection sketch, FP analysis — required), `question.yml` (minimal),
   `config.yml` disabling blank issues + linking security reporting to SECURITY.md.
4. `PULL_REQUEST_TEMPLATE.md`: summary, linked issue (`Fixes #`), test evidence
   checklist, dist/docs regeneration checklist (mirrors CI gates: dist-check, schemas,
   config-docs).
5. All files English; links relative; forms schema-valid (GitHub renders them —
   verified on a draft PR).

## Acceptance Criteria

- [ ] All five file groups present and rendering correctly on GitHub (forms show as forms)
- [ ] Signal contract matches DESIGN §8.5 (no drift in the required checklist)
- [ ] Blank issues disabled; security contact routes to SECURITY.md
- [ ] PR template checklist items each map to an existing CI gate (no aspirational items)

## Validation

```bash
# push branch, open draft PR, verify template + forms render; then:
npx markdown-link-check CONTRIBUTING.md
```

## Dependencies

- Soft: 38 (SECURITY.md link target). No hard blockers.

## Non-goals

- Governance/maintainer docs (single-owner project), DCO/CLA machinery.

## Design References

- DESIGN.md §8.5, §19, §14.3; §4.3 (closed dependency list)
