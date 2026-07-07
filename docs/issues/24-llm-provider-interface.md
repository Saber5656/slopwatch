# Issue 24: LLM provider interface

## Title

Implement LlmProvider interface, registry, and output normalization

## Summary

Implement `src/core/llm/provider.ts`: the provider-agnostic contract from DESIGN §10.1
(`LlmProvider`, `BuiltPrompt`, `JudgeInput`, `JudgeOutput`, config types, the
`LlmProviderError` class), a provider registry, and the zod validation/normalization
applied to every provider's output. (Disabled/enabled control flow is issue 26's
concern; this issue only guarantees no provider code runs unless looked up.)

## Context

This interface is the multi-provider contract (ADR-003): post-v1 native adapters
(issues 44–45) implement it unchanged, and the conformance suite (43) tests against it.
Getting the boundary right now is what makes those issues additive.

## Scope

- `src/core/llm/provider.ts`, tests (with a fake provider)

## Detailed Requirements

1. Transcribe DESIGN §10.1 types exactly (`LlmProviderConfig`, `JudgeInput`,
   `JudgeOutput`, `BuiltPrompt`, `LlmProvider` — note `judge(prompt: BuiltPrompt, cfg, deps)`:
   providers are pure transport and never modify the prompt strings); define
   `ResolvedLlmConfig` = ResolvedConfig['llm'] (post-defaults). Define
   `export class LlmProviderError extends Error { constructor(message: string, options?: { cause?: unknown }) }`
   with the documented rule (file header + tests): the message must never contain key
   material or response-body content. Export the shared retry constant verbatim from
   DESIGN §10.2:
   `export const CORRECTIVE_SUFFIX = 'Your previous reply was not a single valid JSON object. Reply with exactly one JSON object and nothing else.'`
2. `judgeOutputSchema` (zod): `slopLikelihood` coerced number → clamped int 0–100;
   `rationale` string → truncated 500 chars; `flags` array → filtered to the §10.1
   fixed vocabulary (unknown entries **dropped**, not errors); `strict()` — unknown
   keys rejected. Export `normalizeJudgeOutput(raw: unknown): JudgeOutput` used by all
   adapters (adapters parse transport JSON; this normalizes semantics — single choke point).
3. Registry: `registerLlmProvider(p: LlmProvider)`, `getLlmProvider(id): LlmProvider` —
   unknown id throws `ConfigError` listing registered ids (§10.1); duplicate id throws.
   Module-level default registry + `createLlmRegistry()` for test isolation.
4. Key resolution helper: `resolveApiKey(cfg: ResolvedLlmConfig, env: NodeJS.ProcessEnv): string`
   — reads `env[cfg.apiKeyEnv]`; missing/empty → `ConfigError`
   `` `LLM enabled but ${cfg.apiKeyEnv} is not set` ``. The key is returned, never logged;
   callers must not place it on any object that outlives the request (code-review note
   in the file header).
5. No HTTP here. A `FakeProvider` test double lives in `test/helpers/fakeLlm.ts`
   (configurable output/error/delay) — exported for issues 26/27/43 tests.

## Acceptance Criteria

- [ ] Types compile exactly as in DESIGN §10.1 (field names/kinds identical, incl. `BuiltPrompt`)
- [ ] `LlmProviderError` exported with the specified shape
- [ ] `normalizeJudgeOutput`: clamps 150→100 and −3→0; truncates 600-char rationale to
      500; drops unknown flags while keeping known ones; rejects missing slopLikelihood
- [ ] Registry: register/lookup/duplicate/unknown paths tested; unknown-id error lists ids
- [ ] `resolveApiKey` errors exactly as specified; key value absent from error message

## Validation

```bash
npm test -- llm/provider
```

## Dependencies

- Blocked by: docs/issues/07, 08

## Non-goals

- HTTP adapter (25), prompt/envelope (26), gray-band (27), conformance suite (43).

## Design References

- DESIGN.md §10.1; ADR-003; §5 B3
