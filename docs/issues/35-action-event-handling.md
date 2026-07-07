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

1. `inputs.ts`: read all §13.1 inputs via `@actions/core`; `github-token` →
   `core.setSecret` immediately; `llm-api-key` (when set) → `core.setSecret` +
   `process.env[cfg.llm.apiKeyEnv] = value` **after** config resolution determines
   `apiKeyEnv`; parse `fail-above` ('' → null, else int 0–100 → invalid: setFailed
   usage message); `llm-enabled` strict `'true'|'false'`. LLM fail-fast validation
   (mirror of issue 31, DESIGN §16): when LLM ends up enabled, provider lookup +
   `resolveApiKey` run once before the scan — failure → `core.setFailed` with the
   config-error message.
2. Event resolution table §13.2 exactly, from `github.context`
   (`@actions/github` dependency): supported events/actions → `{type, number}`;
   `workflow_dispatch`/`schedule` require `target` input matching `/^(pr|issue):\d+$/`;
   unsupported event or malformed target → `core.setFailed` with the §13.2 message text.
   Repo always from `context.repo` (never from payload head).
3. Config: fetch `.github/slopwatch.yml` (or `config-path` input) from the **default
   branch** via the API (issue 10 client + `parseConfig` from 07; get default branch
   from `GET /repos`); 404 → defaults; parse error → setFailed (config errors must be
   loud, not silently defaulted). Then apply input overrides
   (`llm-enabled` → `llm.enabled`).
4. Run `scanTarget` (21). Failure mapping: typed errors → `core.setFailed`
   (§12.4-consistent message text); success → hand `ScanReport` to the issue-36
   renderer boundary (`runAction(): Promise<ScanReport>` exported for testability;
   interim: write JSON to `${RUNNER_TEMP}/slopwatch-report.json`).
5. Tests (payload fixtures under `test/fixtures/events/`): each §13.2 row (pull_request
   opened, issues opened, dispatch with/without target, push → unsupported); config
   fetched with `ref=<default branch>` (interceptor asserts the query param —
   **the** B2 regression test); PR-head config never requested; input override
   precedence over file config; secrets registered before any logging.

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

- Blocked by: docs/issues/21, 34 (and 07/10 modules)

## Non-goals

- Summary/outputs/artifact (36), self-test workflow (37), write actions of any kind (ADR-002).

## Design References

- DESIGN.md §13.1, §13.2, §13.3, §11.4; §5 B2; §15.2 T6, T8
