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
   `{ prTemplate: string | null, issueTemplates: string[], issueFormsConfigured: boolean }`;
   `SiblingDigest` placeholder type re-exported from types.ts — concrete digest fields
   defined by issue 20 (`{ ref: string, minhash: Uint32Array | null, wordCount: number }`)).
2. `createRegistry()` returning:
   - `register(def: SignalDefinition): void` — duplicate id throws; id must match
     `/^(text|meta|diff|dup|llm)\.[a-z0-9-]+$/`
   - `list(): readonly SignalDefinition[]` — registration order
   - `evaluateAll(ctx: SignalContext): Promise<SignalResult[]>` — for each registered
     signal: skip-with-reason when (a) config `enabled: false` → reason `disabled by config`,
     (b) `!appliesTo.includes(ctx.target.type)` → signal **omitted entirely** (not a skip;
     per DESIGN §6 invariant only *applicable* signals appear), (c) evaluate() throws →
     `skipped: {reason: 'signal error: <Error.message>'}` (never rethrow);
     weight = config override ?? defaultWeight; enforce result invariants (int score
     0–100 clamp, evidence ≤ 5) defensively
3. Deterministic: `evaluateAll` runs sequentially in registration order (signals are
   CPU-cheap; parallelism is not worth nondeterministic evidence ordering). `llm.judge`
   is *not* special-cased here — the orchestrator (issue 21/26/27) controls its invocation
   via a dedicated registration hook `registerDeferred(def)` executed after a first
   aggregation pass; provide that hook now with tests using a fake deferred signal.
4. Export `defaultCatalogOrder: string[]` constant (§8.2 table order) used by issues
   16–20 registration module and asserted in tests.

## Acceptance Criteria

- [ ] Duplicate/invalid ids rejected with clear messages
- [ ] Disabled-by-config yields skipped entry; non-applicable yields omission (both tested)
- [ ] A throwing signal produces `skipped: {reason: 'signal error: …'}` and other signals still run
- [ ] Weight override from config is reflected in results
- [ ] `evaluateAll` output order equals registration order across 5 runs (determinism test)

## Validation

```bash
npm test -- registry
```

## Dependencies

- Blocked by: docs/issues/05

## Non-goals

- Any concrete signal (16–20), aggregation math (09), gray-band logic (27).

## Design References

- DESIGN.md §8.1, §8.2 (order), §6 (invariants)
