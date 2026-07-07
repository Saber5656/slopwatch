# Issue 19: Diff signals

## Title

Implement diff signals: doc-only-cosmetic, body-diff-mismatch, generated-comment-density, scattershot-files

## Summary

Implement the four PR-only diff-shape signals per DESIGN.md §8.3, analyzing patch text
lexically (never executing or writing it to disk — ADR-004).

## Context

Diff signals are slopwatch's differentiator versus body-only classifiers. They operate
on `ChangedFile[]` from issue 11, tolerate truncation (reduced confidence), and share a
small patch-parsing utility.

## Scope

- `src/core/signals/diff/util.ts` (added-line iterator, file classifiers)
- `src/core/signals/diff/{docOnlyCosmetic,bodyDiffMismatch,generatedCommentDensity,scattershotFiles}.ts`
- Registration + tests

## Detailed Requirements

1. **`diff/util.ts`**:
   - `addedLines(patch): string[]` — lines starting `+` excluding `+++` headers
   - `isDocPath(path)` per §8.3 (`\.(md|rst|txt)$` or `docs?/` component)
   - `isTestPath(path)` (shared with issue 17 — extract to one place)
   - `commentPrefixes` heuristic per §8.3 (`// # /* * <!-- --` after trim) with a
     conservative language gate by extension (`.ts .js .go .rs .java .c .h .cpp .py .rb .sh .yml .yaml .md .html`)
   - `isWhitespaceOnlyChange(patch)` — every +/− line pair differs only in whitespace
2. **`diff.doc-only-cosmetic`** (`6`): classification + the two §8.3 patterns with exact
   scores (75 claim-mismatch doc-only; 65 typo-swarm ≥5 files ≤3 line changes each).
   Claims regex per §8.3. Confidence 0.8 / 0.5 when `filesTruncated`.
3. **`diff.body-diff-mismatch`** (`7`): four claim detectors + four shape checks with
   §8.3 additive scores (cap 100, 0 when no claims). "code files" = not doc, not test.
   Confidence 0.75.
4. **`diff.generated-comment-density`** (`5`): §8.3 verbatim (ratio >0.5 over ≥20 added
   lines in code files → 60; narrative regex ≥3 → +25; cap 100). Confidence 0.7.
5. **`diff.scattershot-files`** (`4`): §8.3 verbatim (≥8 files ≥4 top-level dirs, mean
   churn <6 → 55; ≥12 files ≥6 dirs → 75). Top-level dir = first path segment (root
   files count as dir `.`). Confidence 0.8.
6. All: `patch: null` files participate in path/count metrics but not line metrics;
   when >50% of files have null patches, line-based signals (3,4) reduce confidence to 0.4.
7. Tests: handcrafted patches per pattern + corpus smoke (doc-only slop fixture ≥60 on
   doc-only-cosmetic; terse legit fix ≤20 on all four; comment-heavy legit codebase case
   documented as accepted-FP boundary in a test comment).

## Acceptance Criteria

- [ ] All four score maps reproduce §8.3 anchors (table-driven)
- [ ] Patch parsing never throws on malformed/binary/null patches (fuzz-ish test with garbage strings)
- [ ] Truncation reduces confidence as specified (both `filesTruncated` and >50% null-patch cases)
- [ ] Corpus FP guards pass

## Validation

```bash
npm test -- signals/diff
```

## Dependencies

- Blocked by: docs/issues/06, 08, 11, 15

## Non-goals

- AST parsing, language servers, executing patches, code-quality linting (§2.2).

## Design References

- DESIGN.md §8.3 (four specs); ADR-004
