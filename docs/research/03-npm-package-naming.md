# Research: npm Package Naming Conflict

- Date: 2026-07-08
- Status: Normative input to ADR-006 (npm distribution naming) and DESIGN.md §18 (Release Engineering)
- Method: npm registry queries executed 2026-07-08

## 1. Findings

| Check | Command / URL | Result (2026-07-08) |
|---|---|---|
| Unscoped name `slopwatch` | `npm view slopwatch --json` | **Taken.** v0.0.1, published 2026-01-10 by `gabrielduartem <gabrielqduarte@gmail.com>`, description "Coming soon", 1 file, 80 bytes unpacked — a placeholder/name reservation, unrelated to this project |
| Scoped package `@slopwatch/cli` | `GET registry.npmjs.org/@slopwatch%2fcli` | 404 — package name free |
| npm user/org `slopwatch` | `GET registry.npmjs.org/-/user/org.couchdb.user:slopwatch` | 401 (endpoint requires auth) — **inconclusive**; org-name availability must be verified in the npm UI when the org is created |

## 2. Options considered

| Option | Install UX | Risk / cost |
|---|---|---|
| A. npm scope `@slopwatch/*` (e.g. `@slopwatch/cli`) | `npx @slopwatch/cli` | Requires creating npm org `slopwatch` (availability unverified until attempted); clean namespace for future packages (`@slopwatch/core`) |
| B. Personal scope `@<owner>/slopwatch` | `npx @saber5656/slopwatch` | Always available; weaker branding; migration churn if renamed later |
| C. Alternative unscoped name (`slop-watch`, `slopwatch-cli`) | `npx slopwatch-cli` | Brand fragmentation vs repo name; typosquat-adjacent confusion with the parked `slopwatch` package |
| D. npm name dispute for `slopwatch` | `npx slopwatch` | npm has an open-source name-dispute policy covering placeholder squatting ("Coming soon", 80 bytes, no activity qualifies as a candidate), but resolution is slow and uncertain; cannot gate v1 on it |

## 3. Recommendation (adopted by ADR-006)

- Design and documents use **Option A: `@slopwatch/cli`** as the package name.
- Org creation and any account operations are performed **manually by the repository
  owner** (agents do not manage credentials); if the `slopwatch` org name turns out to
  be unavailable, fall back to Option B without any code changes (name is confined to
  `package.json`, docs, and release workflow).
- Option D (dispute) may be pursued in parallel post-v1; if won, publish `slopwatch` as
  an alias package that re-exports `@slopwatch/cli`.
- The GitHub Action is unaffected: it is consumed as `uses: Saber5656/slopwatch@v1`
  (repository reference, not npm).

## 4. Open item (user gate)

Final package name must be confirmed by the repository owner at release time
(tracked as a known unknown in docs/ISSUE_PLAN.md; release issue includes a
"confirm npm org/scope availability" acceptance criterion).
