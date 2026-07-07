# Issue 16: Text signals — stock phrases, filler ratio, link spam

## Title

Implement text signals: ai-stock-phrases, filler-ratio, link-spam

## Summary

Implement three lexical signals over title+body per DESIGN.md §8.3, including the
curated stock-phrase dataset, with corpus-backed tests.

## Context

These are the highest-volume text detectors. Score maps and confidence rules are fixed
in the design; the phrase list is a maintained dataset with an explicit inclusion bar
(avoid merely-formal politeness — FP note in §8.3).

## Scope

- `src/core/signals/text/aiStockPhrases.ts` (+ `stockPhrases.ts` dataset)
- `src/core/signals/text/fillerRatio.ts`
- `src/core/signals/text/linkSpam.ts`
- Registration entries + unit tests (0 / mid / high per signal, per §8.5)

## Detailed Requirements

1. **`text.ai-stock-phrases`** (`defaultWeight: 8`, appliesTo both): implement exactly
   the §8.3 spec — case-folded matching over `title + '\n' + body`; dataset ~60 entries
   grouped `assistant-voice` / `hype-boilerplate` / `process-narration`, each entry
   `{ phrase: string, group: string }`, matched as substrings on word boundaries;
   `options.extraPhrases: string[]` (zod schema for options) appended at runtime.
   Score map and confidence rule verbatim from §8.3. Evidence: up to 5
   `{summary: 'stock phrase ("…") ×N', excerpt}` entries via `sanitizeExcerpt`.
2. **`text.filler-ratio`** (`8`, both): specific-token detectors exactly as listed in
   §8.3 (inline code, fenced blocks, file paths regex, `#\d+` refs, same-repo URLs,
   hex ≥7, stack-trace lines `at …(…:\d+:\d+)` or `File "…", line \d+`, semver strings).
   Word count via whitespace split. Score/confidence map verbatim (≥120 words + 0
   tokens → 85; ≤0.5/100 → 60; ≥2/100 → 0; linear interpolation between anchors,
   rounded; <120 words → score 0, confidence 0.3).
3. **`text.link-spam`** (`4`, both): external URL extraction (markdown + bare); exclude
   `github.com/{ctx repo owner}/{repo}` and `options.allowedHosts` (default:
   `docs.github.com`, `developer.mozilla.org`, `stackoverflow.com`). Metric/score per
   §8.3 (≥3/100 words → 70; shortener list `bit.ly, t.co, tinyurl.com, goo.gl` → +20;
   tracking params `utm_` → +20 → treat the §8.3 "+10 crypto/promo keyword adjacency"
   as +10 with keyword list `airdrop, casino, betting, forex, crypto giveaway`; cap 100).
4. All three: pure sync functions; body already normalized/capped upstream; no network.
5. Tests: per-signal unit cases + corpus smoke — signal must score ≥60 on its matching
   slop fixtures and ≤20 on all legit fixtures **for the patterns it owns** (per-signal
   FP guard, e.g. ESL-formal legit fixture stays ≤20 on ai-stock-phrases).

## Acceptance Criteria

- [ ] Score maps reproduce §8.3 anchors exactly (table-driven tests)
- [ ] Phrase dataset ≥60 entries; contains zero pure-politeness entries
      ("thank you", "best regards" absent — reviewed against §8.3 FP note)
- [ ] `options.extraPhrases` extends matching (test)
- [ ] Corpus FP guard passes (legit ≤20 per signal)
- [ ] Evidence excerpts pass through `sanitizeExcerpt` (spy/behavioral test)

## Validation

```bash
npm test -- signals/text
```

## Dependencies

- Blocked by: docs/issues/06, 08, 15

## Non-goals

- Structure/template signals (17); language detection; ML.

## Design References

- DESIGN.md §8.3 (three specs), §8.1, §8.5; docs/research/01-ai-slop-problem-and-prior-art.md §3 item 2
