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
   the §8.3 spec — case-folded matching over `title + '\n' + body`; dataset ≥60 entries
   grouped `assistant-voice` / `hype-boilerplate` / `process-narration`, each entry
   `{ phrase: string, group: string }`, matched as substrings on word boundaries;
   `options.extraPhrases: string[]` (zod schema for options) appended at runtime.
   Seed list (include verbatim, then extend each group to ≥20 following the inclusion
   bar below):
   - assistant-voice: `as an ai`, `i hope this helps`, `certainly!`, `great question`,
     `i'd be happy to`, `let me know if you need`, `feel free to reach out`,
     `i have thoroughly tested`, `as requested, i have`, `here is the updated`,
     `i apologize for any confusion`, `hope this pr finds you well`
   - hype-boilerplate: `comprehensive solution`, `seamlessly integrates`,
     `robust and scalable`, `delve into`, `best practices in mind`,
     `significantly improves`, `enhanced for clarity`, `production-ready solution`,
     `cutting-edge`, `leverages the power of`, `meticulously crafted`, `battle-tested`
   - process-narration: `let's break down`, `here's a breakdown of`,
     `first, we need to`, `in this pr, i have`, `the following changes were made`,
     `step-by-step explanation`, `to summarize the changes`, `key changes include`,
     `this ensures that`, `it is worth noting that`, `as you can see`,
     `in conclusion,`
   Inclusion bar (restated in a dataset file header comment): a phrase qualifies only
   if it is characteristic of generated filler, NOT merely formal politeness —
   `thank you`, `best regards`, greetings, and apology-only phrases are excluded; every
   addition must keep the corpus legit fixtures (esp. tag `esl-formal`) at ≤20 on this
   signal. Score map and confidence rule verbatim from §8.3. Evidence: up to 5
   `{summary: 'stock phrase ("…") ×N', excerpt}` entries via `sanitizeExcerpt`.
2. **`text.filler-ratio`** (`8`, both): specific-token detectors exactly as listed in
   §8.3 (inline code, fenced blocks, file paths regex, `#\d+` refs, same-repo URLs,
   hex ≥7, stack-trace lines `at …(…:\d+:\d+)` or `File "…", line \d+`, semver strings).
   Word count via whitespace split. Score/confidence map verbatim (≥120 words + 0
   tokens → 85; ≤0.5/100 → 60; ≥2/100 → 0; linear interpolation between anchors,
   rounded; <120 words → score 0, confidence 0.3).
3. **`text.link-spam`** (`4`, both): external URL extraction (markdown + bare); exclude
   `github.com/{ctx repo owner}/{repo}` and `options.allowedHosts` (default:
   `docs.github.com`, `developer.mozilla.org`, `stackoverflow.com`). Score per §8.3:
   density ≥3 external links/100 words → 70; **+20 once** if any link is a shortener
   (`bit.ly`, `t.co`, `tinyurl.com`, `goo.gl`) OR carries tracking params (`utm_`);
   **+10 once** for promo-keyword adjacency — a keyword from
   `airdrop, casino, betting, forex, crypto giveaway` on the same line as a link or
   within ±120 chars of any link; cap 100.
4. All three: pure sync functions; body already normalized/capped upstream; no network.
5. Tests: per-signal unit cases + corpus smoke using the issue-15 pattern tags via
   `fixturesByPattern`: `text.ai-stock-phrases` scores ≥60 on every fixture tagged
   `assistant-voice`; `text.filler-ratio` ≥60 on tag `filler-generic`;
   `text.link-spam` ≥60 on tag `link-spam`; each of the three scores ≤20 on **every**
   legit fixture (FP guard; the `esl-formal` trap is the key case for ai-stock-phrases).

## Acceptance Criteria

- [ ] Score maps reproduce §8.3 anchors exactly (table-driven tests)
- [ ] Phrase dataset ≥60 entries including the full seed list; contains zero
      pure-politeness entries ("thank you", "best regards" absent — inclusion-bar test
      asserts these exact strings are not in the dataset)
- [ ] `options.extraPhrases` extends matching (test)
- [ ] Tag-based corpus smoke passes (≥60 on owned tags; ≤20 on all legit fixtures)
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
