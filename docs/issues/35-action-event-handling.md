# Issue 35: Action event handling

## Title

Implement Action event-to-target resolution and input mapping

## Summary

Implement the real `src/action/main.ts` + `src/action/inputs.ts`: resolve the scan
target from the event per DESIGN §13.2, fetch default-branch config (§11.4), map
inputs onto config overrides, and run the scan.

## Context

The trust rule B2 (config from default branch, never PR head) and secret handling
(T6) are enforced here. Rendering/outputs are issue 36 — this issue ends with a
`ScanReport` in hand.

## Scope

- `src/action/{main.ts,inputs.ts}`, unit tests with event-payload fixtures

## Detailed Requirements

1. `inputs.ts`: read all §13.1 inputs via `@actions/core`. **Masking is immediate**:
   `core.setSecret(<value>)` is the first statement after reading `github-token` and
   after reading a non-empty `llm-api-key`, before any other logic or logging (T6 —
   masking must not be timing-dependent). The `process.env[apiKeyEnv] = llmApiKey`
   assignment happens later, once config resolution determines `apiKeyEnv`. Parse
   `fail-above` ('' → null, else int 0–100 → invalid: setFailed usage message);
   `llm-enabled` strict `'true'|'false'`. Input overrides are applied through the
   issue-07 `loadConfig` merge path, so the **merged** config is re-validated
   (llm-enabled=true with empty `llm.model` fails here). LLM fail-fast validation
   (mirror of issue 31, DESIGN §16): when LLM ends up enabled, provider lookup +
   `resolveApiKey` run once before the scan — failure (unknown provider, or empty
   `llm-api-key` input with the key env also unset) → `core.setFailed` with the
   config-error message.
2. Event resolution table §13.2 exactly, from `github.context`
   (`@actions/github` dependency): supported events/actions → `{type, number}`;
   `workflow_dispatch`/`schedule` require `target` input matching `/^(pr|issue):\d+$/`.
   Exact failure strings (tests assert them):
   - unsupported event or action:
     `slopwatch: unsupported event '<event>.<action>' (supported: pull_request [opened|edited|synchronize|reopened], issues [opened|edited|reopened], workflow_dispatch, schedule)`
   - missing/malformed target:
     `slopwatch: 'target' input required for <event> (format: pr:<number> or issue:<number>)`
   Repo always from `context.repo` (never from payload head).
3. Config: fetch `config-path` (default `.github/slopwatch.yml`) from the **default
   branch** via the API (issue 10 client + `parseConfig` from 07; default branch from
   `GET /repos`). 404 **on the config contents request only** → defaults; `GET /repos`
   failure → execution error (§16 repo-meta row, `core.setFailed`); config parse error
   → setFailed (config errors must be loud, not silently defaulted). Then apply input
   overrides (`llm-enabled` → `llm.enabled`) per requirement 1.
4. Run `scanTarget` (21). Failure mapping: typed errors → `core.setFailed('slopwatch: <error.message>')`;
   success → return the `ScanReport` from `runAction(): Promise<ScanReport>` (exported
   for testability). Report persistence, outputs, and summary are issue 36's scope —
   this issue writes no files.
5. Tests (payload fixtures under `test/fixtures/events/`): every §13.2 row and action —
   pull_request opened/edited/synchronize/reopened, issues opened/edited/reopened,
   unsupported action (`pull_request.closed` → setFailed with the exact string),
   dispatch with valid/missing/malformed target, `push` event → unsupported; config
   fetched with `ref=<default branch>` (interceptor asserts the query param —
   **the** B2 regression test); PR-head config never requested; input override
   precedence over file config; merged-config revalidation failure (llm-enabled
   without model) → setFailed; `setSecret` called before any log write (spy order test).

## Acceptance Criteria

- [ ] Event table §13.2 fully covered by tests, including both failure rows
- [ ] Config request pins `ref` to the default branch (asserted); no request to head/merge refs
- [ ] `llm-api-key` lands in the env var named by resolved `apiKeyEnv` and is set as secret
- [ ] Malformed `fail-above`/`target` inputs fail with usage messages, not stack traces

## Validation

```bash
npm test -- action/events
```

## Dependencies

- Blocked by: docs/issues/07, 10, 21, 34

## Non-goals

- Summary/outputs/artifact (36), self-test workflow (37), write actions of any kind (ADR-002).

## Design References

- DESIGN.md §13.1, §13.2, §13.3, §11.4; §5 B2; §15.2 T6, T8
