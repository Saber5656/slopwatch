# Issue 29: Markdown report renderer

## Title

Implement Markdown renderer with binding wording and escaping rules

## Summary

Implement `src/core/report/markdown.ts` producing the exact §14.2 layout, enforcing the
§14.3 wording rules and §14.4 escaping for every piece of contribution-derived text.

## Context

This output lands in Action job summaries — a rendering surface an attacker can reach
through their PR body (threat T5). The renderer is also the tone of the product:
probabilistic, never accusatory (docs/research/01-ai-slop-problem-and-prior-art.md §3 item 4).

## Scope

- `src/core/report/markdown.ts` (single + repo variants), tests

## Detailed Requirements

1. `renderMarkdown(report: ScanReport): string` — §14.2 layout exactly: H2 title line,
   bold score/verdict + coverage line, the exact `DISCLAIMER_MD` constant from §14.2
   (exported, non-configurable), signal table (non-skipped, sorted score desc;
   Note = first evidence summary), `<details>` for skipped signals (id — reason),
   `<details>` for evidence excerpts (each via `fenceForMarkdown`), footer line with
   version/timestamp/truncations.
2. `renderMarkdownRepo(report: RepoScanReport): string` — §14.2 repo-variant layout:
   header `## slopwatch repo report — {repo}` + filters line, summary table
   (`# | Type | Score | Verdict | Title` — title ≤60 chars) sorted as given, errors
   section when non-empty (one bullet per entry: `{targetRef} — {message}`), then
   per-target `<details>` blocks containing the single-target body for targets with
   verdict ≥ `likely` only (summary stays compact).
3. Escaping — two layers per DESIGN §14.4:
   - `escapeInlineMd(text: string)` (new export here): backslash-escapes
     `` ` `` `* _ [ ] < > | ~` and flattens newlines to spaces
   - EVERY dynamic inline field — repo, number refs, titles, author logins, signal
     notes, skipped reasons, truncation entries, `errors[].targetRef`,
     `errors[].message`, filter echoes — passes `sanitizeExcerpt` **then**
     `escapeInlineMd` before insertion into headings/tables/summaries
   - block-level excerpts use `fenceForMarkdown` (already fence-collision-safe)
   - no raw HTML except the renderer's own fixed `<details><summary>` scaffolding with
     static labels (§14.4 carveout)
4. Wording lint (test-enforced): rendered output for the full corpus never contains the
   product-authored phrases `is AI-generated`, `this is a bot`, `written by AI` (§14.3
   vocabulary test — valid because corpus fixtures are barred from containing these
   exact phrases by the issue-15 authoring rules; add that rule to the corpus README if
   missing); disclaimer present in every render.
5. Determinism: given a report, output is byte-stable (no Date.now inside — timestamp
   comes from the report).

## Acceptance Criteria

- [ ] Snapshot tests for single + repo renders match the §14.2 structure (incl. errors section)
- [ ] Hostile fixture (title with `|`, ` ``` `, `</details><script>`, ANSI, newline) renders
      inert in headings, table cells, AND details summaries (snapshot shows escaped forms)
- [ ] Hostile `errors[].message` and truncation entries render inert (test)
- [ ] Wording-rule test over corpus renders passes
- [ ] `DISCLAIMER_MD` rendered byte-verbatim in both variants

## Validation

```bash
npm test -- report/markdown
```

## Dependencies

- Blocked by: docs/issues/06, 21, 22

## Non-goals

- Job-summary I/O (36), terminal colors (30), localization.

## Design References

- DESIGN.md §14.2, §14.3, §14.4; §15.2 T5
