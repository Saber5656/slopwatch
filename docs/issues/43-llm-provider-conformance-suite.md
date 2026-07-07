# Issue 43: LLM provider conformance suite (post-v1)

## Title

Build provider conformance test suite for LlmProvider implementations

## Summary

Create a reusable conformance suite that any `LlmProvider` implementation must pass —
the executable contract that makes native adapters (44, 45) safe, additive
contributions.

## Context

ADR-003 defers native adapters but commits to the interface. A conformance suite turns
"implements the interface" into verifiable behavior: output normalization, error
taxonomy, timeout handling, and injection-envelope pass-through are identical across
providers.

## Scope

- `test/conformance/llmProvider.conformance.ts` (exported runner:
  `runProviderConformance(makeProvider: () => {provider, mockTransport})`)
- Wire the existing `openai-compatible` adapter through it (regression baseline)
- `docs/dev/provider-authoring.md`

## Detailed Requirements

1. Transport double (`test/conformance/fetchMock.ts`, exported for 44/45):
   `createFetchMock(): FetchMock` where
   `FetchMock = { fetch: typeof fetch; enqueue(r: {status, body} | Error | 'timeout'): void; calls(): { url, method, headers, body }[] }`
   — injected as `deps.fetch`; `'timeout'` returns a promise that only rejects via the
   caller's `AbortSignal` (tests use vitest fake timers advanced past `cfg.timeoutMs`;
   no wall-clock tolerance involved).
2. Suite cases (each provider must pass all; behavioral, black-box):
   - C1 happy path: valid response → `JudgeOutput`
   - C2 normalization behavior: response with `slopLikelihood: 150`, 600-char rationale,
     and an unknown flag → clamped 100 / truncated 500 / flag dropped (behavioral
     equivalence with issue-24 `normalizeJudgeOutput`; adapters *should* import it —
     the suite verifies behavior, a reviewer verifies the import)
   - C3 invalid content JSON: HTTP success, extracted text is not a JSON object → one
     corrective retry whose user string equals
     `original + '\n' + CORRECTIVE_SUFFIX` (byte-checked) → success or `LlmProviderError`
   - C4 refusal: HTTP success, extracted text empty (provider-appropriate fixture,
     e.g. safety block) → same corrective-retry path as C3 (DESIGN §10.2 refusal rule)
   - C5 HTTP 429 / 5xx → one same-request retry → `LlmProviderError` carrying no
     response-body content
   - C6 timeout via fake timers → `LlmProviderError`
   - C7 key discipline: across all scenarios, captured stdout/stderr and every thrown
     error (message + cause chain) contain neither the key value nor the auth header
     value; `calls()` shows the key only inside the designated auth header
   - C8 envelope fidelity: first-attempt `BuiltPrompt` system and user strings arrive
     at the transport **byte-identical**; the only sanctioned mutation anywhere is the
     C3/C4 corrective suffix (DESIGN §10.1)
   - C9 attempt ceiling: total transport calls ≤ 2 in every scenario
3. Runner: `runProviderConformance(makeProvider: () => { provider: LlmProvider; fetchMock: FetchMock; fixtures: ProviderFixtures })`
   where `ProviderFixtures` supplies provider-shaped response bodies for C1–C4
   (each adapter brings its own wire shapes); shared scenario logic lives in the suite.
4. Refactor `openaiCompatible` tests: transport-specific tests stay (e.g. the S6
   `response_format` fallback, which is openai-compatible-specific and NOT a
   conformance case); contract-level assertions move to/dedupe with the suite
   (openai-compatible becomes conformance consumer #1 — proves the runner works).
5. `docs/dev/provider-authoring.md`: how to implement a provider (interface, registry,
   normalization requirement, shared retry contract incl. `CORRECTIVE_SUFFIX`,
   conformance invocation, closed-dependency-list note) — the doc issues 44/45 follow.

## Acceptance Criteria

- [ ] Suite runs against `openai-compatible` and passes without weakening any existing assertion
- [ ] All nine cases C1–C9 implemented and individually reportable (named tests)
- [ ] `FetchMock` exported and used by the suite for capture/enqueue/timeout without
      wall-clock sleeps (fake timers)
- [ ] Authoring doc walks a new provider from file creation to green conformance
- [ ] Suite is import-stable for external use in-repo (no test-file-relative hacks)

## Validation

```bash
npm test -- conformance
```

## Dependencies

- Blocked by: docs/issues/24, 25, 26. Post-v1 wave (does not gate v1).

## Non-goals

- New adapters (44/45), live-API integration tests, benchmark/quality comparisons of models.

## Design References

- DESIGN.md §10.1, §10.5; ADR-003 (consequence: additive providers)
