# Issue 03: Test infrastructure

## Title

Set up vitest, coverage reporting, undici MockAgent helper, fixture conventions

## Summary

Install and configure vitest with v8 coverage reporting, create the shared
HTTP-mocking helper every network-adjacent test will use — installed globally so no
test can touch the real network — and establish fixture directory conventions.

## Context

DESIGN.md §17 requires all HTTP be mocked via undici `MockAgent` (no real network in
CI) and ≥85% line coverage on `src/core/**` (threshold *enforcement* activates in
issue 21 when core code exists; reporting is wired here).

## Scope

- `vitest.config.ts`, devDependencies, `test/helpers/mockAgent.ts`,
  `test/helpers/README.md` (fixture conventions), one smoke test

## Detailed Requirements

1. devDependencies: `vitest@^3`, `@vitest/coverage-v8@^3`, `undici@^6` (dev-only here;
   note: octokit brings its own fetch — the helper must intercept the **global
   dispatcher** via `setGlobalDispatcher`).
2. `vitest.config.ts`: `test.environment: 'node'`, `test.include: ['test/**/*.test.ts']`,
   `test.setupFiles: ['test/setup.ts']`, coverage provider `v8`,
   `coverage.include: ['src/core/**']`,
   `coverage.thresholds: { lines: 85, functions: 85, branches: 75 }` — thresholds
   commented-out with a `TODO(issue 21)` marker until real core code exists, plus a
   note in the config explaining when to enable (scan orchestrator issue enables them).
3. `test/setup.ts` (global guard — the "no real network" rule must not depend on tests
   opting in): `beforeEach` installs a fresh net-blocking `MockAgent` via the helper;
   `afterEach` calls `restoreAgent`. Tests obtain the current agent through
   `currentMockAgent()` to add interceptors.
4. `test/helpers/mockAgent.ts` exports:
   - `installMockAgent(): MockAgent` — captures `getGlobalDispatcher()` into module
     state, creates `MockAgent`, `disableNetConnect()`, `setGlobalDispatcher`, stores
     and returns the agent
   - `currentMockAgent(): MockAgent` — returns the installed agent (throws if none)
   - `restoreAgent(agent: MockAgent): Promise<void>` — asserts no pending interceptors
     (`agent.assertNoPendingInterceptors()`), closes, restores the captured original
     dispatcher
   - `mockGithub(agent, { method, path, status, body, headers? })` — sugar for
     `agent.get('https://api.github.com')` interceptors
5. `test/helpers/README.md` documents fixture conventions:
   `test/fixtures/api/<endpoint-kebab>/<case>.json` for recorded REST payloads;
   `test/fixtures/corpus/{slop,legit}/*.json` reserved for issue 15.
6. Smoke test `test/smoke.test.ts`: asserts `VERSION` export exists and that with the
   global setup active (no explicit install call in the test), `fetch('https://example.com')`
   rejects — proving the setup-file guard, not just the helper.

## Acceptance Criteria

- [ ] `npm test` runs vitest and passes (smoke test green)
- [ ] `npm test -- --coverage` produces a v8 report without error
- [ ] A test that performs an unmatched `fetch` fails without any explicit mock setup
      in that test file (global guard proven)
- [ ] Helper and setup files pass lint/format checks

## Validation

```bash
npm test
npm test -- --coverage
npm run lint && npm run format:check
```

## Dependencies

- Blocked by: docs/issues/01 (and 02 for lint compliance)

## Non-goals

- Real fixtures (issues 11–15), corpus (15), coverage threshold enforcement (enabled in 21).

## Design References

- DESIGN.md §17 (testing strategy), §4.3; ADR-005
