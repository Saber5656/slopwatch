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

1. **`diff/util.ts`** (path predicates `isDocPath`/`isTestPath` are imported from
   `src/core/util/paths.ts`, created by issue 17 — single implementation):
   - `addedLines(patch): string[]` / `removedLines(patch): string[]` — lines starting
     `+`/`-` excluding `+++`/`---` headers
   - comment-line detection per language family (conservative mapping; a line is a
     comment iff its trimmed form starts with a prefix allowed for the extension):
     `//`, `/*`, `*` → `.ts .js .go .rs .java .c .h .cpp`; `#` → `.py .rb .sh .yml .yaml`;
     `<!--` → `.md .html`; extensions outside the mapping → no comment detection
     (never guess)
   - `isWhitespaceOnlyChange(patch): boolean` — concatenate all added lines and all
     removed lines separately, strip ALL whitespace from each aggregate, compare for
     equality (no hunk pairing; deterministic on any unified diff shape)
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
6. All: apply the shared diff rule from DESIGN §8.3 — `patch: null` files participate
   in path/count metrics only and are never classified cosmetic/comment-only
   (line evidence "not verifiable" is conservative); when >50% of files have null
   patches, line-based detections reduce confidence to 0.4 as specified there.
7. Tests: handcrafted patches per pattern + tag-based corpus smoke via
   `fixturesByPattern`: `doc-typo-swarm` ≥60 on doc-only-cosmetic, `scattershot` ≥55 on
   scattershot-files, `narrative-comments` ≥60 on generated-comment-density,
   `checklist-no-tests` diff shape feeding body-diff-mismatch ≥40; every legit fixture
   ≤20 on all four. The known comment-heavy-codebase FP boundary is a documented
   limitation (code comment in `generatedCommentDensity.ts`), not a test gate.

## Acceptance Criteria

- [ ] All four score maps reproduce §8.3 anchors (table-driven)
- [ ] Patch parsing never throws on malformed/binary/null patches (fuzz-ish test with garbage strings)
- [ ] `isWhitespaceOnlyChange` verified on: reindent-only hunk (true), reflowed-text
      hunk (false), add-only hunk (false)
- [ ] Comment detection applies only mapped prefixes per extension (a `#` line in a
      `.ts` patch is NOT a comment — test)
- [ ] Truncation reduces confidence as specified (both `filesTruncated` and >50% null-patch cases)
- [ ] Tag-based corpus guards pass (per requirement 7)

## Validation

```bash
npm test -- signals/diff
```

## Dependencies

- Blocked by: docs/issues/06, 08, 11, 15, 17 (`src/core/util/paths.ts`)

## Non-goals

- AST parsing, language servers, executing patches, code-quality linting (§2.2).

## Design References

- DESIGN.md §8.3 (four specs); ADR-004
