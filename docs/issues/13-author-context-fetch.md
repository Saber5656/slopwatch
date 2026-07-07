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

1. `enrichAuthorContext(client, repo, base: AuthorContext, target: { createdAt: string }, deps: { now(): Date }): Promise<AuthorContext>`
   (no truncation sink — this module records nothing in `limits`; missing data is
   expressed as nulls and surfaces as signal skips):
   - `GET /users/{login}` → `accountCreatedAt` (ISO string, verbatim `created_at`),
     `accountAgeDays` = floor((deps.now() − created_at)/86400s) (injected clock for
     determinism), `followers`, `publicRepos`
   - `GET /search/issues` with `q=repo:{o}/{r} author:{login} created:<{target.createdAt}`
     → `priorItemsInRepo = min(total_count, 1000)` — the `created:<` bound counts only
     items opened **before** the scanned target (DESIGN §6 "earlier"), so no self/later
     subtraction is needed
   - `GET /search/issues` with `q=repo:{o}/{r} author:{login} created:>{ISO(deps.now()−24h)}`
     → `recentItemsInRepo24h = min(total_count, 1000)`
   - All request parameters (login, repo, query terms) are passed via octokit
     route/query parameters (`octokit.request('GET /users/{username}', { username })`,
     `q` via the `q` param) — never string-concatenated into the URL path (DESIGN §5 B1);
     a test uses a hostile login (`a b/../c`) and asserts the request is
     parameter-encoded, not path-spliced
2. Order and budget: profile first, then history, then burst — each guarded by
   `budget.take(label)`; denial or per-call failure (403/429/5xx after plugin retries)
   → that field (and dependent ones) stay `null`; record nothing in truncations
   (signal-level `skipped.reason` covers it, issue 18).
3. Bots: `type === 'Bot'` (or login ending `[bot]`) → skip search calls entirely
   (profile only); metadata signals handle bots via allowlist/config, not here.
4. Search results may be stale/approximate — document in a code comment. Both search
   counts are clamped with `min(total_count, 1000)` as specified in requirement 1.
5. Search-quota known unknown (ISSUE_PLAN §8): while implementing, capture the
   `x-ratelimit-limit/remaining/used` headers of the search responses in a fixture and
   summarize the observed budget in a comment block at the top of
   `fetchAuthorContext.ts` (requests/minute, implication for bulk scans at
   concurrency 4). If the budget makes bulk scans unviable, file a follow-up issue
   proposing burst-signal demotion to opt-in — do not change behavior in this issue.
6. Fixtures: normal user, brand-new account (created 2 days before injected now),
   search 403 (secondary limit), bot login, hostile login for the encoding test.

## Acceptance Criteria

- [ ] All three fetch groups populate the exact `AuthorContext` fields from DESIGN §6
- [ ] `priorItemsInRepo` counts only items created before the target (fixture where the
      author also has later items proves the `created:<` bound)
- [ ] Any individual failure degrades that field to `null`; other fields still populate
- [ ] Bot short-circuit performs exactly 1 request
- [ ] Injected `deps.now` makes `accountAgeDays` deterministic in tests
- [ ] Hostile-login encoding test passes (no path splicing)
- [ ] Budget denial produces nulls without throwing
- [ ] Search rate-limit observation comment block present in `fetchAuthorContext.ts`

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
