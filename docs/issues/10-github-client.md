# Issue 10: GitHub API client

## Title

Implement octokit client factory with throttling, retry, request budget

## Summary

Implement `src/core/github/client.ts`: authenticated/unauthenticated Octokit
construction with the throttling and retry plugins, a per-target request budget, and a
test that structurally forbids write requests.

## Context

The GitHub REST API is slopwatch's only input channel (ADR-004); rate-limit correctness
and read-only discipline (B4) are enforced here once for all fetchers.

## Scope

- `src/core/github/client.ts`
- Runtime deps: `@octokit/rest`, `@octokit/plugin-throttling`, `@octokit/plugin-retry`
- Unit tests via MockAgent helper (issue 03)

## Detailed Requirements

1. `createGithubClient({ token?: string, budget?: number }): GithubClient` where
   `GithubClient = { octokit: Octokit, budget: RequestBudget, authenticated: boolean }`.
2. Plugins: throttling (onRateLimit/onSecondaryRateLimit: retry up to 3 times, log a
   stderr warning via injected logger; give up after → throw), retry (default settings,
   `doNotRetry: [400, 401, 403, 404, 422]` — 403 rate-limit retries are the throttling
   plugin's job).
3. `RequestBudget`: counter with `take(label: string): boolean` — false when exhausted
   (default 10 per target, DESIGN §7.3); fetchers consult it before optional calls.
   Exposes `spent(): number` and `overruns(): string[]` (labels denied).
4. Read-only guard: a request hook (`octokit.hook.wrap('request', …)`) that throws
   `WriteAttemptError` for any method other than GET/HEAD. This is the "zero write
   calls" assertion (ISSUE_PLAN §6.4) — a unit test proves POST/PATCH/DELETE are blocked.
5. `userAgent: 'slopwatch/<__VERSION__>'`. Token from parameter only — resolving env
   var names is the caller's job (CLI 31 / Action 35). No logging of the token; debug
   logging (injected `logger`) logs `METHOD path` only.
6. `parseRateLimitInfo(err)` helper mapping 403/429 into a typed `RateLimitedError`
   (carries `retryAfterSeconds | null`) for the degradation matrix (§16).

## Acceptance Criteria

- [ ] Authenticated and unauthenticated construction both work (header presence asserted
      via MockAgent interceptor)
- [ ] POST via the client throws `WriteAttemptError` (test), GET passes
- [ ] Budget: 11th `take` returns false; `overruns()` lists the label
- [ ] Throttling callbacks retry then give up (simulated 403 with `x-ratelimit-remaining: 0`)
- [ ] No token value appears in any log line (assert on captured logger output)

## Validation

```bash
npm test -- github/client
```

## Dependencies

- Blocked by: docs/issues/01, 03, 07 (logger/config types only if needed)

## Non-goals

- Any endpoint-specific fetching (11–14); persistent caching (v1 non-goal §2.2).

## Design References

- DESIGN.md §7.1, §7.3 (budget row), §16; §5 B4; ADR-004
