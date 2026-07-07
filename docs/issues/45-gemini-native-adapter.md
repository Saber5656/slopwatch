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

1. Request: `POST {baseUrl}/v1beta/models/{model}:generateContent` (default baseUrl
   `https://generativelanguage.googleapis.com`; verify current stable API version at
   implementation time, record in code comment); auth header `x-goog-api-key: <key>`;
   body `{ systemInstruction: {parts: [{text: prompt.system}]}, contents: [{role: 'user',
   parts: [{text: prompt.user}]}], generationConfig: { temperature: 0,
   responseMimeType: 'application/json', maxOutputTokens: 1024 } }` — the received
   `BuiltPrompt` strings pass through unmodified.
2. Response: `candidates[0].content.parts[]` text concatenation → `JSON.parse` →
   `normalizeJudgeOutput`. Safety-block (`promptFeedback.blockReason` or empty
   candidates) → treat as refusal: corrective retry once, then `LlmProviderError`
   (reason string included, no content echoed).
3. Retry matrix per §10.2 (≤2 transport calls total); honor 429 `retry-after` (cap 10s).
4. Config: `provider: 'gemini'`; `apiKeyEnv` default unchanged; `baseUrl` override honored.
5. No new runtime dependency (plain fetch). Docs rows regenerated as in issue 44.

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
