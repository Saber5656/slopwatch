# Issue 45: Google Gemini native adapter (post-v1)

## Title

Implement native Google Gemini adapter

## Summary

Implement `src/core/llm/gemini.ts`: an `LlmProvider` with `id: 'gemini'` speaking the
Gemini `generateContent` API natively, passing the conformance suite (43), selectable
via `llm.provider: gemini`.

## Context

Completes the planned native-provider set (ADR-003). Gemini offers an OpenAI-compatible
endpoint (covered by the v1 adapter), but the native API's `responseMimeType:
application/json` gives more reliable JSON output.

## Scope

- `src/core/llm/gemini.ts`, registration, conformance + transport tests, docs rows

## Detailed Requirements

1. Request: `POST {baseUrl}{API_VERSION_PATH}/models/{model}:generateContent` with a
   single committed constant `API_VERSION_PATH = '/v1beta'` in `gemini.ts` (default
   baseUrl `https://generativelanguage.googleapis.com`; check Google's API versioning
   docs at implementation time — if `/v1` is the GA path for `generateContent`, change
   the constant in the same PR and record the checked URL/date in its comment);
   auth header `x-goog-api-key: <key>`;
   body `{ systemInstruction: {parts: [{text: prompt.system}]}, contents: [{role: 'user',
   parts: [{text: prompt.user}]}], generationConfig: { temperature: 0,
   responseMimeType: 'application/json', maxOutputTokens: 1024 } }` — the received
   `BuiltPrompt` strings pass through unmodified.
2. Response: `candidates[0].content.parts[]` text concatenation → `JSON.parse` →
   `normalizeJudgeOutput`. Safety-block (`promptFeedback.blockReason` present or no
   candidates) and empty/non-JSON text are all the **refusal** case of the §10.2
   shared rule: one corrective retry appending the shared `CORRECTIVE_SUFFIX`
   (issue 24) to the user text, then
   `LlmProviderError('gemini: blocked, empty, or non-JSON output')` (blockReason name
   may be included; response content never echoed).
3. Retry matrix = the shared provider retry contract of §10.2 (network/429/5xx one
   same-request retry; refusal/invalid-JSON one corrective retry; ≤2 transport calls
   total; honor `retry-after`, cap 10s). The `response_format` fallback does not apply.
4. Config: `provider: 'gemini'`; `apiKeyEnv` default unchanged; `baseUrl` override honored.
5. No new runtime dependency (plain fetch). Docs: add this adapter's own provider row
   + example config to `docs/dev/provider-authoring.md` and regenerate
   `docs/configuration.md` (self-contained; no ordering assumption vs issue 44 — the
   two adapter issues stay parallel).

## Acceptance Criteria

- [ ] Passes the full conformance suite (43) unmodified
- [ ] Transport tests: happy path, multi-part response, safety-block refusal path,
      429 retry-after, malformed JSON corrective retry
- [ ] `llm.provider: gemini` end-to-end via the judge signal harness
- [ ] No key material in errors/logs; ≤2 transport calls in all scenarios

## Validation

```bash
npm test -- gemini conformance
```

## Dependencies

- Blocked by: docs/issues/43. Post-v1 wave.

## Non-goals

- Vertex AI auth (service accounts/OAuth — API-key path only), streaming,
  Gemini-specific schema-constrained decoding beyond `responseMimeType`.

## Design References

- DESIGN.md §10.1, §10.2, §10.5; ADR-003
