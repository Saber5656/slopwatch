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
   registered in the default registry (module side-effect free — an explicit
   `registerBuiltinProviders()` called by the orchestrator/CLI init).
2. Request (§10.2): `POST {baseUrl}/chat/completions` (baseUrl default
   `https://api.openai.com/v1`, trailing slashes normalized); body
   `{ model, temperature: 0, response_format: {type:'json_object'}, messages }`
   where `messages` come pre-built from issue 26 (`{system, user}` strings in
   `JudgeInput`-derived form — adapter receives them via a `BuiltPrompt` param added to
   `judge()`… **no**: keep the §10.1 signature; the adapter itself calls the shared
   prompt builder from issue 26. To avoid a dependency cycle, `llm/prompt.ts` (26) is a
   leaf module; adapter imports it. If 26 lands later, this issue creates a minimal
   `prompt.ts` stub with the final function signature `buildJudgeMessages(input: JudgeInput): {system: string; user: string}`
   returning placeholder text, which 26 then completes.)
3. Transport: global `fetch` (injected via `deps.fetch` per §10.1 for testability);
   headers `Authorization: Bearer <key>`, `content-type: application/json`;
   `AbortSignal.timeout(cfg.timeoutMs)`.
4. Response: `choices[0].message.content` → `JSON.parse` → `normalizeJudgeOutput` (24).
5. Retry matrix (§10.2, max 1 retry total): network error / 429 / 5xx → retry same
   request; invalid-JSON or schema-reject → retry once appending user-message line
   `Your previous reply was not a single valid JSON object. Reply with exactly one JSON object and nothing else.`;
   400 whose error body mentions `response_format` → retry once without that field.
   Second failure → throw `LlmProviderError` (typed, carries `cause`, no key material).
6. Never log/echo: request body, response body, or key. Debug log: status + latency only.
7. Tests (MockAgent): happy path; 429→retry→ok; invalid JSON→corrective retry→ok;
   response_format 400 fallback; timeout (fake timers) → `LlmProviderError`;
   Ollama-shaped response (no `id`/`usage` fields) still parses.

## Acceptance Criteria

- [ ] Wire format matches §10.2 byte-for-byte on fields listed (snapshot of request body)
- [ ] All five retry/fallback paths tested; total attempts never exceed 2
- [ ] Works against an Ollama-minimal response shape (fixture)
- [ ] `LlmProviderError` messages contain no key material and no response body content

## Validation

```bash
npm test -- openaiCompatible
```

## Dependencies

- Blocked by: docs/issues/24

## Non-goals

- Prompt content (26), streaming, tool/function calling, provider-native JSON schema
  modes, token accounting.

## Design References

- DESIGN.md §10.2; ADR-003; ISSUE_PLAN §8 (`response_format` variance unknown)
