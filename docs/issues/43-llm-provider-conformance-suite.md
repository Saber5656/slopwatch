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

1. Suite cases (each provider must pass all):
   - happy path: valid transport response → normalized `JudgeOutput` (clamped, truncated,
     flag-filtered via issue-24 `normalizeJudgeOutput` — asserts the adapter routes
     through it rather than reimplementing)
   - malformed transport JSON → exactly one corrective retry (provider-appropriate) →
     success or `LlmProviderError`
   - HTTP 429 / 5xx → one retry → `LlmProviderError` carrying no response-body content
   - timeout via `AbortSignal` → `LlmProviderError` within `timeoutMs + tolerance`
   - key discipline: error messages/stack contain neither the key nor `Authorization` header value
   - envelope fidelity: the `BuiltPrompt` system and user strings arrive at the
     transport **byte-identical** (nonce markers intact — providers are pure transport
     and must not re-wrap, strip, or append; DESIGN §10.1)
   - attempt ceiling: total transport calls ≤ 2 in every scenario
2. Runner design: provider-agnostic via an injected `mockTransport` capture
   (MockAgent for HTTP providers); scenario data shared from `test/conformance/fixtures/`.
3. Refactor `openaiCompatible` tests: transport-specific tests stay; contract-level
   assertions move to/dedupe with the suite (openai-compatible becomes conformance
   consumer #1 — proves the runner works).
4. `docs/dev/provider-authoring.md`: how to implement a provider (interface, registry,
   normalization requirement, conformance invocation, closed-dependency-list note) —
   the doc issues 44/45 follow.

## Acceptance Criteria

- [ ] Suite runs against `openai-compatible` and passes without weakening any existing assertion
- [ ] All seven case groups implemented and individually reportable (named tests)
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
