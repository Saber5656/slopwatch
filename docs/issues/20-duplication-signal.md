# Issue 20: Duplication signal

## Title

Implement dup.near-duplicate-in-scan (MinHash over sibling digests)

## Summary

Implement the bulk-scan near-duplicate detector per DESIGN.md §8.4: shingling, MinHash
signatures, Jaccard estimation against sibling digests, and the digest computation
shared via the input layer.

## Context

Mass-produced campaigns reuse bodies across issues/PRs. This is the only cross-item
signal; single-target scans skip it. Digests are computed once per target in the bulk
orchestrator (issue 22) and passed in via `SignalContext.scanScope`.

## Scope

- `src/core/signals/duplication/minhash.ts` (pure primitives)
- `src/core/signals/duplication/nearDuplicate.ts` (the signal)
- Registration in `src/core/signals/index.ts` at its §8.2 catalog position
- Tests with known-similarity vectors + corpus cases (per §8.5: 0 / mid / high)

## Detailed Requirements

1. `minhash.ts`:
   - `shingles(text: string, k = 5): string[]` — lowercase, whitespace-tokenized words,
     k-word joined shingles
   - `fnv1a64(s: string): bigint` — standard FNV-1a 64-bit
   - `minhashSignature(shingles, perms = 128): Uint32Array` — permutation
     `hᵢ = ((aᵢ·h + bᵢ) mod P) & 0xffffffff` computed in BigInt with `P = 2n**61n − 1n`
     (Mersenne prime); the 128 `(aᵢ, bᵢ)` pairs are **literal committed constants** in
     `minhash.ts` (generated once offline with a seeded PRNG, odd `aᵢ`, documented in a
     header comment) — never generated at runtime
   - `estimateJaccard(a, b): number` — matching positions / 128
2. `computeSiblingDigest(target): SiblingDigest` (`{ ref, minhash, wordCount }` — shape
   fixed in issue 08): `minhash: null` when body < 40 words. `ref` is the canonical
   trusted form `pr:{number}` / `issue:{number}` constructed from the target's numeric
   fields by the bulk orchestrator (issue 22) — never derived from body/title text, so
   it is safe to interpolate into evidence summaries.
3. Signal **`dup.near-duplicate-in-scan`** (`6`, both): skip reasons — no `scanScope`
   → `single-target scan`; own wordCount < 40 → `body too short to compare`; siblings
   with `minhash: null` are excluded from comparison, and if no comparable sibling
   remains (all null, or only self) → skip `no comparable siblings`. Otherwise
   max Jaccard vs comparable siblings (excluding self by ref): ≥0.9→90, ≥0.75→65,
   ≥0.6→35, else 0 (§8.4). Evidence: up to 3 `{summary: 'similar to <ref> (~NN%)'}`
   using the canonical ref form. Confidence 0.85.
4. Determinism: fixed permutation constants committed in source; same input → same
   signature across runs/platforms (test asserts a known signature prefix).
5. Tests: identical bodies → ≥0.95 estimate; ~75% overlapping shingle sets → 0.6–0.85
   band; disjoint → <0.2; threshold mapping table; every skip path (single-target,
   short body, no comparable siblings); corpus: the `near-duplicate` tagged pair scores
   ≥65 (high), a constructed ~60%-overlap sibling scores 35 (mid), unrelated corpus
   bodies score 0 (§8.5 coverage).

## Acceptance Criteria

- [ ] Deterministic signatures (committed constants; cross-run equality test)
- [ ] Jaccard estimates within ±0.1 of exact Jaccard on 3 constructed cases
- [ ] Skip semantics for single-target and short bodies exactly as specified
- [ ] Near-duplicate corpus pair scores ≥65 on this signal in a simulated scanScope

## Validation

```bash
npm test -- duplication
```

## Dependencies

- Blocked by: docs/issues/08, 14, 15 (scanScope wiring arrives with 22 — tests simulate it)

## Non-goals

- Cross-scan persistence, fuzzy code-diff similarity, LSH banding (linear scan is fine ≤1000 targets).

## Design References

- DESIGN.md §8.4; §12.3 (bulk cap 1000)
