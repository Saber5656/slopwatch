# Issue 38: Security policy documentation

## Title

Write SECURITY.md with threat model and residual risks

## Summary

Publish the project's security posture: SECURITY.md (reporting channel, supported
versions, hardening claims) and a user-facing distillation of the DESIGN §15 threat
model including honest residual risks.

## Context

slopwatch is a security-adjacent tool whose users are exactly the audience that reads
SECURITY.md before adopting. Claims must match implementation (report-only, no-checkout,
read-only) — this file is also a marketing surface for the trust properties.

## Scope

- `SECURITY.md` (repo root), `docs/security/threat-model.md`

## Detailed Requirements

1. `SECURITY.md` sections:
   - Reporting: GitHub private vulnerability reporting (the repo enables it in issue 39);
     no bug bounty (set expectations explicitly — cite the curl context, research 01)
   - Supported versions: latest minor of the current major only
   - Security design properties (each linking to the threat model doc): read-only
     GitHub access, no code checkout/execution, report-only, LLM opt-in with
     prompt-injection containment, no telemetry
   - Key handling: env-only, never in config/logs/reports
2. `docs/security/threat-model.md`: T1–T10 table from DESIGN §15.2 translated for
   users (what slopwatch defends against, what it cannot), plus **residual risks**
   stated plainly: adversarial evasion of heuristics (T4), LLM judge manipulation
   bounded but not eliminated (T1), score misuse for contributor harassment (T10 —
   restate the §14.3 ethics stance and report-only rationale).
3. Cross-references resolve (relative links checked); wording follows §14.3 rules
   (probabilistic, non-accusatory).
4. English, concise (< 200 lines total across both files).

## Acceptance Criteria

- [ ] SECURITY.md present with all four sections and accurate claims (cross-checked
      against DESIGN §15 and ADRs 002/004)
- [ ] Threat-model doc covers all ten threats with user-relevant framing + residual risks
- [ ] All relative links valid (`npx markdown-link-check` or manual verification noted)
- [ ] No claim exceeds what is actually implemented and enabled at the time this issue
      closes (Dependabot/CodeQL/private reporting via issue 39, provenance via issue 40 —
      both are dependencies of this issue)

## Validation

```bash
npx markdown-link-check SECURITY.md docs/security/threat-model.md
```

## Dependencies

- Blocked by: docs/issues/39 (private vulnerability reporting + Dependabot/CodeQL must
  exist before SECURITY.md claims them), docs/issues/40 (npm provenance claim).
  Content source is DESIGN §15.

## Non-goals

- Repo settings changes (39), embargo/CVE process definition (premature pre-1.0).

## Design References

- DESIGN.md §15 (all), §14.3; ADR-002; ADR-004; research 01 §1
