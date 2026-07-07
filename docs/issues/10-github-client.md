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

1. `createGithubClient({ token?: string, budget?: number, logger: Logger }): GithubClient`
   where `GithubClient = { octokit: Octokit, budget: RequestBudget, authenticated: boolean }`
   and `Logger` is defined in `src/core/util/log.ts` as
   `{ debug(msg: string): void; info(msg): void; warn(msg): void; error(msg): void }`
   (implementations live in CLI/Action layers; core only consumes the interface).
2. Plugins: throttling (onRateLimit/onSecondaryRateLimit: retry up to 3 times, log a
   stderr warning via injected logger; give up after → throw), retry (default settings,
   `doNotRetry: [400, 401, 403, 404, 422]` — 403 rate-limit retries are the throttling
   plugin's job).
3. `RequestBudget`: counter with `take(label: string): boolean` — false when exhausted
   (default 10 per target, DESIGN §7.3); fetchers consult it before optional calls.
   Exposes `spent(): number` and `overruns(): string[]` (labels denied).
4. Request guard hook (`octokit.hook.wrap('request', …)`), enforcing two rules before
   any request leaves the process:
   - method must be exactly `GET` → otherwise throw `WriteAttemptError` (HEAD included
     in the block; DESIGN §7.2 lists only GET endpoints and ISSUE_PLAN §6 item 4
     requires failing on any non-GET). Unit test proves POST/PATCH/DELETE/HEAD are blocked.
   - path must match the **endpoint allowlist** — an exported
     `ALLOWED_ENDPOINTS: RegExp[]` covering exactly the DESIGN §7.2 table (pulls, pull
     files, issues, users, search/issues, repo pulls/issues lists, repo meta, contents);
     non-matching path → `EndpointNotAllowedError`. Adding an endpoint means editing
     this list *and* DESIGN §7.2 in the same PR (enforces ADR-004's closed input surface).
5. `userAgent: 'slopwatch/<__VERSION__>'`. Token from parameter only — resolving env
   var names is the caller's job (CLI 31 / Action 35). No logging of the token; debug
   logging (injected `logger`) logs `METHOD path` only.
6. Typed error module `src/core/github/errors.ts` (the cross-issue error contract used
   by issues 11/12/21/31):
   ```ts
   export class WriteAttemptError extends Error {}
   export class EndpointNotAllowedError extends Error {}
   export class TargetNotFoundError extends Error { constructor(readonly targetRef: string) }
   export class WrongTargetTypeError extends Error {}
   export class RateLimitedError extends Error {
     constructor(message: string,
       readonly status: 403 | 429,
       readonly retryAfterSeconds: number | null,
       options?: { cause?: unknown })
   }
   ```
   plus `parseRateLimitInfo(err: unknown): RateLimitedError | null` mapping Octokit
   RequestError 403/429 responses (reading `retry-after` and `x-ratelimit-reset`
   headers) for the degradation matrix (§16).

## Acceptance Criteria

- [ ] Authenticated and unauthenticated construction both work (header presence asserted
      via MockAgent interceptor)
- [ ] POST/PATCH/DELETE/HEAD via the client throw `WriteAttemptError`; GET passes
- [ ] A GET to a path outside `ALLOWED_ENDPOINTS` throws `EndpointNotAllowedError` (test)
- [ ] Budget: 11th `take` returns false; `overruns()` lists the label
- [ ] Throttling callbacks retry then give up (simulated 403 with `x-ratelimit-remaining: 0`)
- [ ] All five error classes exported with the specified shapes; `parseRateLimitInfo`
      maps 403+reset and 429+retry-after fixtures correctly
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
