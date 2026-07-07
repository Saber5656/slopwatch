# ADR-003: Hybrid detection; provider-agnostic LLM layer; OpenAI-compatible adapter first

- Status: Accepted (2026-07-08)
- Deciders: repository owner (2026-07-07 hybrid; 2026-07-08 "MVPはOpenAI互換API一本、Issueはマルチプロバイダをゴールに分解")

## Context

Detection options: deterministic heuristics only (free, offline, evadable), LLM-only
(accurate on text, costly, key management, injection surface), or hybrid. Slop is
getting more plausible over time (curl maintainer observation, research 01 §1), so
pure surface heuristics decay; but a default that requires an API key would kill
frictionless adoption in CI.

## Decision

1. **Hybrid**: deterministic signal catalog is the default and always runs;
   the LLM judge is opt-in (`llm.enabled: false` by default) and enters scoring as one
   bounded-weight signal (`llm.judge`).
2. **Provider-agnostic contract now**: `LlmProvider` interface + registry ship in v1
   (DESIGN.md §10.1); everything downstream depends only on the interface.
3. **One adapter in v1**: `openai-compatible` (configurable baseUrl/model/key-env),
   which covers OpenAI, OpenRouter, Gemini's OpenAI-compatible endpoint, Ollama, vLLM.
4. **Native adapters (`anthropic`, `gemini`) and a provider conformance suite are
   planned post-v1 issues** (docs/issues/43–45) — the multi-provider goal is decomposed
   and tracked, not deferred into vagueness.
5. Cost control default: `gray-band` mode — the judge only runs when heuristics are
   inconclusive (DESIGN.md §10.4).

## Consequences

- Zero-config, zero-key operation stays first-class (CI-friendly, offline testable).
- Adding a provider is additive: implement interface + pass conformance suite; no
  scoring or report changes.
- The OpenAI-compatible lowest-common-denominator forgoes provider-native structured
  output; strict zod validation + one corrective retry compensates (DESIGN.md §10.2).
- Prompt-injection containment is a permanent obligation of the layer (DESIGN.md §10.5, T1).
