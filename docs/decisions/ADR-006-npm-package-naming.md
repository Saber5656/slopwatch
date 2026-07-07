# ADR-006: npm distribution name — `@slopwatch/cli` (unscoped name is squatted)

- Status: Accepted (2026-07-08) — with an owner gate before first publish
- Deciders: Fable (conservative decision per discovery); final name confirmation
  reserved to the repository owner at release time

## Context

`npm view slopwatch` (2026-07-08) shows the unscoped name is taken by an unrelated
placeholder: v0.0.1, published 2026-01-10, maintainer `gabrielduartem`, description
"Coming soon", one 80-byte file. Full evidence and option analysis:
docs/research/03-npm-package-naming.md.

## Decision

- `package.json` name: **`@slopwatch/cli`**. All docs/examples use `npx @slopwatch/cli`.
- The npm org `slopwatch` is created **manually by the repository owner** (agents do
  not perform account/credential operations); its availability is unverifiable without
  auth and is a release-time check (release issue acceptance criterion).
- Fallback if the org name is unavailable: owner's personal scope
  (`@<owner>/slopwatch`) — a `package.json`/docs-only change by design (the name
  appears nowhere in code).
- Optional post-v1: npm name dispute for unscoped `slopwatch`; if granted, publish it
  as a thin alias of `@slopwatch/cli`.
- The GitHub Action reference `Saber5656/slopwatch@v1` is unaffected by npm naming.

## Consequences

- v1 is not blocked on a dispute process with uncertain timelines.
- `npx @slopwatch/cli` is slightly less memorable than `npx slopwatch`; README leads
  with the Action (primary surface) so CLI naming friction is secondary.
- Constraint on implementers: the package name must not be hardcoded outside
  `package.json` (report `tool.name` stays `slopwatch`, the product name).
