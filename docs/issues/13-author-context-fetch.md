# Issue 13: Author context fetcher

## Title

Implement author context fetcher (profile, history, burst counts)

## Summary

Implement `src/core/github/fetchAuthorContext.ts` enriching a target's `AuthorContext`
with profile age/stats and repo-scoped history counts, with strict budget-aware
degradation to nulls.

## Context

Metadata signals (issue 18) consume this. All fields are **optional data** (§7.6):
failures degrade to `null`, never fail the scan. The search API has separate, tight
rate limits — a known unknown (ISSUE_PLAN §8) this issue must measure and document.

## Scope

- `src/core/github/fetchAuthorContext.ts`, fixtures, tests

## Detailed Requirements

1. `enrichAuthorContext(client, repo, base: AuthorContext, target: {createdAt}, out): Promise<AuthorContext>`:
   - `GET /users/{login}` → `accountAgeDays` = floor((now − created_at)/86400s) computed
     from an injected `now: Date` (determinism), `followers`, `publicRepos`
   - `GET /search/issues?q=repo:{o}/{r}+author:{login}` → `total_count` minus 1 (self)
     → `priorItemsInRepo` (floor 0)
   - `GET /search/issues?q=repo:{o}/{r}+author:{login}+created:>={ISO(now−24h)}` →
     `recentItemsInRepo24h`
2. Order and budget: profile first, then history, then burst — each guarded by
   `budget.take(label)`; denial or per-call failure (403/429/5xx after plugin retries)
   → that field (and dependent ones) stay `null`; record nothing in truncations
   (signal-level `skipped.reason` covers it, issue 18).
3. Bots: `type === 'Bot'` (or login ending `[bot]`) → skip search calls entirely
   (profile only); metadata signals handle bots via allowlist/config, not here.
4. Search results may be stale/approximate — document in code comment; do not treat
   `total_count` > 1000 specially (cap at 1000).
5. Fixtures: normal user, brand-new account (created 2 days before injected now),
   search 403 (secondary limit), bot login.

## Acceptance Criteria

- [ ] All three fetch groups populate the exact `AuthorContext` fields from DESIGN §6
- [ ] Any individual failure degrades that field to `null`; other fields still populate
- [ ] Bot short-circuit performs exactly 1 request
- [ ] Injected `now` makes `accountAgeDays` deterministic in tests
- [ ] Budget denial produces nulls without throwing

## Validation

```bash
npm test -- authorContext
```

## Dependencies

- Blocked by: docs/issues/05, 10

## Non-goals

- Scoring the data (issue 18); cross-repo reputation (v1 non-goal §2.2).

## Design References

- DESIGN.md §7.2 (author rows), §7.6; §6 (`AuthorContext`); ISSUE_PLAN §8 (search quota unknown)
