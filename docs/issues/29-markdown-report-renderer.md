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
   bold score/verdict + coverage line, fixed disclaimer blockquote (exported constant
   `DISCLAIMER_MD`, non-configurable), signal table (non-skipped, sorted score desc;
   Note = first evidence summary), `<details>` for skipped signals (id — reason),
   `<details>` for evidence excerpts (each via `fenceForMarkdown`), footer line with
   version/timestamp/truncations.
2. `renderMarkdownRepo(report: RepoScanReport): string` — header with repo + filters,
   summary table (target, score, verdict, title ≤60 chars sanitized) sorted as given,
   errors section when non-empty, then per-target `<details>` blocks containing the
   single-target body for targets with verdict ≥ `likely` only (summary stays compact).
3. Escaping: every target/author/title/evidence string passes `sanitizeExcerpt`; table
   cells additionally escape `|` and newlines; no raw HTML except the literal
   `<details><summary>` scaffolding we emit ourselves.
4. Wording lint (test-enforced): rendered output for the full corpus never contains the
   phrases `is AI-generated`, `this is a bot`, `written by AI` (§14.3 vocabulary test);
   disclaimer present in every render.
5. Determinism: given a report, output is byte-stable (no Date.now inside — timestamp
   comes from the report).

## Acceptance Criteria

- [ ] Snapshot tests for single + repo renders match the §14.2 structure
- [ ] Hostile fixture (title with `|`, ` ``` `, `</details><script>`, ANSI) renders inert
      (snapshot shows escaped/fenced forms)
- [ ] Wording-rule test over corpus renders passes
- [ ] Disclaimer constant rendered verbatim in both variants

## Validation

```bash
npm test -- report/markdown
```

## Dependencies

- Blocked by: docs/issues/06, 21 (and 22 for RepoScanReport shape)

## Non-goals

- Job-summary I/O (36), terminal colors (30), localization.

## Design References

- DESIGN.md §14.2, §14.3, §14.4; §15.2 T5
