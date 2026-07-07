# Issue 25: OpenAI-compatible adapter

## Title

Implement openai-compatible provider adapter

## Summary

Implement `src/core/llm/openaiCompatible.ts`: the v1 (and only MVP) `LlmProvider`,
speaking the OpenAI Chat Completions wire format against a configurable `baseUrl`,
with the retry/fallback behavior fixed in DESIGN §10.2.

## Context

One adapter must cover OpenAI, OpenRouter, Gemini-compat, Ollama, vLLM (ADR-003) —
hence: no provider-specific extensions, tolerant response parsing, and the
`response_format` fallback for servers that reject it.

## Scope

- `src/core/llm/openaiCompatible.ts`, MockAgent tests

## Detailed Requirements

1. `export const openAiCompatibleProvider: LlmProvider` with `id: 'openai-compatible'`;
   registered in the default registry via an explicit `registerBuiltinProviders()`
   (called by CLI/Action init; module import stays side-effect free).
2. The adapter is **pure transport** (DESIGN §10.1): it receives a `BuiltPrompt` and
   maps it onto the wire format without modifying either string. It never imports the
   prompt builder (that is issue 26's module) and never sees the nonce.
3. Request (§10.2): `POST {baseUrl}/chat/completions` (baseUrl default
   `https://api.openai.com/v1`, trailing slashes normalized); body
   `{ model, temperature: 0, response_format: {type:'json_object'}, messages:
   [{role:'system', content: prompt.system}, {role:'user', content: prompt.user}] }`.
4. Transport: `deps.fetch` (§10.1, injected for testability);
   headers `Authorization: Bearer <key from env[cfg.apiKeyEnv]>`,
   `content-type: application/json`; `AbortSignal.timeout(cfg.timeoutMs)`.
5. Response: `choices[0].message.content` → `JSON.parse` → `normalizeJudgeOutput` (24)
   — normalization is never reimplemented locally.
6. Retry matrix (§10.2, max 1 retry total — named scenarios, each a test):
   - S1 network error → retry same request → ok
   - S2 429 → retry → ok (honor `retry-after` when present, cap 10s)
   - S3 5xx → retry → still failing → `LlmProviderError`
   - S4 invalid JSON → corrective retry (append user-message line
     `Your previous reply was not a single valid JSON object. Reply with exactly one JSON object and nothing else.`) → ok
   - S5 schema-reject → corrective retry → still failing → `LlmProviderError`
   - S6 400 whose error body mentions `response_format` → retry once without that field → ok
   - S7 timeout → `LlmProviderError`
7. Never log/echo: request body, response body, or key. Debug log: status + latency only.
8. Tests (MockAgent): scenarios S1–S7 with per-scenario transport-call counts asserted
   (≤2 everywhere); Ollama-shaped minimal response (no `id`/`usage` fields) parses;
   request-body snapshot against a **fixed BuiltPrompt fixture** (deterministic — no
   nonce is involved at this layer).

## Acceptance Criteria

- [ ] Wire format matches §10.2 (request-body snapshot with fixed BuiltPrompt fixture)
- [ ] Scenarios S1–S7 each tested; transport attempts never exceed 2 (asserted per scenario)
- [ ] BuiltPrompt strings arrive at the transport byte-identical (pass-through test)
- [ ] Works against an Ollama-minimal response shape (fixture)
- [ ] `LlmProviderError` messages contain no key material and no response body content

## Validation

```bash
npm test -- openaiCompatible
```

## Dependencies

- Blocked by: docs/issues/24

## Non-goals

- Prompt content and the prompt builder module (both owned by issue 26), streaming,
  tool/function calling, provider-native JSON schema modes, token accounting.

## Design References

- DESIGN.md §10.2; ADR-003; ISSUE_PLAN §8 (`response_format` variance unknown)
