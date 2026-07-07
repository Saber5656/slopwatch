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
   headers `x-api-key: <key>`, `anthropic-version: <pinned stable version — verify
   current at implementation time and record in code comment>`, `content-type: application/json`;
   body `{ model, max_tokens: 1024, temperature: 0, system: <system string>,
   messages: [{role: 'user', content: <user string>}] }` — system/user strings from the
   shared prompt builder (26), unmodified (conformance envelope-fidelity case).
2. Response: concatenate `content[]` blocks of `type: 'text'` → `JSON.parse` →
   `normalizeJudgeOutput` (24). Refusal/empty content → corrective retry (same §10.2
   semantics: one retry with the corrective suffix), then `LlmProviderError`.
3. Retry matrix identical to §10.2 (network/429/5xx one retry; malformed-JSON one
   corrective retry; total transport calls ≤ 2). Respect `retry-after` header when
   present (cap 10s).
4. Config: works with existing schema — `provider: 'anthropic'`, `apiKeyEnv` default
   unchanged (`SLOPWATCH_LLM_API_KEY`); `baseUrl` override honored (proxies/gateways).
5. No new runtime dependency (plain fetch, per closed list §4.3).
6. Docs: add provider row + example config to `docs/dev/provider-authoring.md` and
   `docs/configuration.md` (regenerate).

## Acceptance Criteria

- [ ] Passes the full conformance suite (43) unmodified
- [ ] Transport tests: happy path, multi-block text response, 429 with retry-after,
      refusal → corrective retry → error
- [ ] `llm.provider: anthropic` end-to-end via the judge signal (26 harness + FakeTransport)
- [ ] No key material in errors/logs; ≤2 transport calls in all scenarios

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
