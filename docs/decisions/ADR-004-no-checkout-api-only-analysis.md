# ADR-004: Never check out untrusted code — GitHub REST API is the only input channel

- Status: Accepted (2026-07-08)
- Deciders: Fable (conservative security default), grounded in research 02

## Context

Code-focused slop linters (aislop, deslop) require a checkout of the contribution.
In CI, checking out fork-PR code next to any privilege is the canonical GitHub Actions
vulnerability ("pwn requests", GitHub Security Lab). slopwatch's job is *triage* —
judging the contribution's shape and provenance, not executing or linting its code.

## Decision

slopwatch never checks out, clones, or executes contributor code. All inputs arrive as
inert strings via the GitHub REST API (endpoint allowlist: DESIGN.md §7.2): metadata,
bodies, file lists, patch text. The Action requires no `actions/checkout` step and the
documented workflow omits it. Patch text is analyzed lexically only (never evaluated,
never written to disk as files).

## Consequences

- Pwn-request class eliminated; the Action runs safely on unprivileged `pull_request`
  events for fork PRs (with ADR-002).
- Diff signals are limited to what patches expose lexically (no AST/build context) —
  accepted: shape-level signals are the design goal; code-quality linting is explicitly
  out of scope (DESIGN.md §2.2).
- API rate limits become the scaling constraint → caps and request budget
  (DESIGN.md §7.3) and graceful signal skipping (§7.6).
- `GET /pulls/{n}/files` patches cap at ~3000 lines/file server-side; oversized diffs
  are analyzed partially with recorded truncation — acceptable for triage purposes.
