# Issue 08: Signal registry and framework

## Title

Implement signal registry and SignalDefinition framework

## Summary

Implement `src/core/signals/registry.ts`: the `SignalDefinition`/`SignalContext`
contracts from DESIGN.md §8.1, deterministic ordered registration, config-driven
enable/weight resolution, and skip semantics.

## Context

All 16 catalog signals plug into this. Determinism (stable order, pure evaluation) is
what makes reports reproducible and testable.

## Scope

- `src/core/signals/registry.ts` (+ `src/core/signals/types.ts` if split aids clarity)
- Unit tests with synthetic signals

## Detailed Requirements

1. Transcribe `SignalContext`, `SignalDefinition` from DESIGN §8.1 (`RepoTemplates`:
   `{ prTemplate: string | null, issueTemplates: string[], issueFormsConfigured: boolean }`).
   `SiblingDigest` is **fixed here** as
   `{ ref: string, minhash: Uint32Array | null, wordCount: number }` (exported from
   this module; issue 20 implements digest *computation* against this shape, it does
   not redefine it).
2. `createRegistry()` returning:
   - `register(def: SignalDefinition): void` — duplicate id throws; id must match
     `/^(text|meta|diff|dup|llm)\.[a-z0-9-]+$/`
   - `list(): readonly SignalDefinition[]` — registration order
   - `evaluateAll(ctx: SignalContext): Promise<SignalResult[]>` — for each registered
     signal: skip-with-reason when (a) config `enabled: false` → reason `disabled by config`,
     (b) `!appliesTo.includes(ctx.target.type)` → signal **omitted entirely** (not a skip;
     per DESIGN §6 invariant only *applicable* signals appear), (c) evaluate() throws →
     `skipped: {reason: 'signal error: ' + sanitizeExcerpt(message, {maxLen: 120})}`
     (never rethrow; the message may echo attacker-controlled text, so it passes the
     issue-06 sanitizer before entering the report);
     weight = config override ?? defaultWeight; enforce result invariants defensively:
     score clamped to integer 0–100, confidence clamped to 0–1, evidence truncated to
     5 entries, and any result carrying `skipped` forced to `score: 0, confidence: 0`
     (DESIGN §6 invariants)
3. Deterministic: `evaluateAll` runs sequentially in registration order (signals are
   CPU-cheap; parallelism is not worth nondeterministic evidence ordering). `llm.judge`
   is *not* special-cased here — deferred signals are a first-class registry concept
   with this contract (consumed by issues 21/26/27):
   ```ts
   export interface DeferredSignalDefinition extends Omit<SignalDefinition, 'evaluate'> {
     evaluate(ctx: SignalContext,
              interim: { score: number; verdict: Verdict }):
       Promise<Omit<SignalResult, 'weight'>> | Omit<SignalResult, 'weight'>;
   }
   ```
   - `registerDeferred(def: DeferredSignalDefinition): void` — same id rules/duplicate
     checks as `register`, shared id namespace with regular signals
   - `evaluateDeferred(ctx: SignalContext, interim): Promise<SignalResult[]>` — runs
     deferred definitions in registration order with the SAME skip semantics, config
     enable/weight resolution, error sanitization, and invariant enforcement as
     `evaluateAll`; returns `[]` when none registered
   - provide tests using a fake deferred signal (asserts it receives `interim` and its
     result passes the invariant enforcement path)
4. Export `defaultCatalogOrder: string[]` constant (§8.2 table order) used by issues
   16–20 registration module and asserted in tests.

## Acceptance Criteria

- [ ] Duplicate/invalid ids rejected with clear messages (shared namespace with deferred)
- [ ] Disabled-by-config yields skipped entry; non-applicable yields omission (both tested)
- [ ] A throwing signal produces a sanitized, length-capped `skipped.reason` and other
      signals still run (test includes an ANSI/secret-shaped payload in the thrown message)
- [ ] Invariant enforcement: out-of-range score/confidence clamped; skipped results
      forced to score 0 / confidence 0; >5 evidence truncated (each tested)
- [ ] Weight override from config is reflected in results
- [ ] `evaluateAll` output order equals registration order across 5 runs (determinism test)
- [ ] `evaluateDeferred` receives the interim aggregate and applies identical semantics

## Validation

```bash
npm test -- registry
```

## Dependencies

- Blocked by: docs/issues/05, 06 (error-reason sanitization), 07 (`ResolvedConfig`)

## Non-goals

- Any concrete signal (16–20), aggregation math (09), gray-band logic (27).

## Design References

- DESIGN.md §8.1, §8.2 (order), §6 (invariants)
