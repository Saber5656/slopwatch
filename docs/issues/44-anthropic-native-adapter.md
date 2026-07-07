# Issue 44: Anthropic native adapter (post-v1)

## Title

Implement native Anthropic Messages API adapter

## Summary

Implement `src/core/llm/anthropic.ts`: an `LlmProvider` with `id: 'anthropic'` speaking
the Anthropic Messages API natively, passing the conformance suite (43), selectable via
`llm.provider: anthropic`.

## Context

First native adapter of the multi-provider goal (ADR-003). Users on Anthropic models
currently need an OpenAI-compat proxy; native support removes that hop and uses the
API's system-prompt field properly.

## Scope

- `src/core/llm/anthropic.ts`, registration in `registerBuiltinProviders()`,
  conformance + transport tests, provider docs row

## Detailed Requirements

1. Request: `POST {baseUrl}/v1/messages` (default baseUrl `https://api.anthropic.com`);
   headers `x-api-key: <key>`, `anthropic-version: 2023-06-01` (a known-good stable
   value used as the committed default; check the Anthropic versioning docs at
   implementation time and, if a newer stable header value exists, update the constant
   + fixtures in the same PR with the checked URL/date in a comment),
   `content-type: application/json`;
   body `{ model, max_tokens: 1024, temperature: 0, system: prompt.system,
   messages: [{role: 'user', content: prompt.user}] }` — the received `BuiltPrompt`
   strings pass through unmodified (conformance envelope-fidelity case).
2. Response: concatenate `content[]` blocks of `type: 'text'` → `JSON.parse` →
   `normalizeJudgeOutput` (24). **Refusal is defined behaviorally** (DESIGN §10.2
   shared rule): HTTP success whose concatenated text is empty OR fails JSON parsing →
   one corrective retry appending the shared `CORRECTIVE_SUFFIX` (issue 24) to the
   user content, then `LlmProviderError('anthropic: empty or non-JSON output')` —
   no reliance on specific `stop_reason` values.
3. Retry matrix = the shared provider retry contract of §10.2 (network/429/5xx one
   same-request retry; refusal/invalid-JSON one corrective retry; total transport
   calls ≤ 2; honor `retry-after`, cap 10s). The `response_format` fallback does not
   apply (openai-compatible-specific).
4. Config: works with existing schema — `provider: 'anthropic'`, `apiKeyEnv` default
   unchanged (`SLOPWATCH_LLM_API_KEY`); `baseUrl` override honored (proxies/gateways).
5. No new runtime dependency (plain fetch, per closed list §4.3).
6. Docs: add provider row + example config to `docs/dev/provider-authoring.md` and
   `docs/configuration.md` (regenerate).

## Acceptance Criteria

- [ ] Passes the full conformance suite (43) unmodified, using the suite's `FetchMock`
      with Anthropic-shaped `ProviderFixtures`
- [ ] Adapter-specific transport tests: multi-block text response concatenation, 429
      with retry-after honored
- [ ] `llm.provider: anthropic` end-to-end through the judge signal (issue-26 harness
      with this adapter registered and the suite's `FetchMock` as `deps.fetch`)
- [ ] Neither key material nor response-body content in errors/logs (C7 + `LlmProviderError` rule)

## Validation

```bash
npm test -- anthropic conformance
```

## Dependencies

- Blocked by: docs/issues/43. Post-v1 wave.

## Non-goals

- Anthropic-specific tool use/structured-output features (lowest-common-denominator
  JudgeOutput contract stands); streaming; model recommendations.

## Design References

- DESIGN.md §10.1, §10.2 (retry semantics reused), §10.5; ADR-003
