# Issue 17: Text signals — structure formalism, template compliance, checklist

## Title

Implement text signals: structure-formalism, template-noncompliance, checklist-all-checked

## Summary

Implement the three structure-aware text signals per DESIGN.md §8.3, including repo
template fetching support they depend on (`RepoTemplates` population).

## Context

These signals need repo context (templates) and, for the checklist signal, the PR
diff — the documented cross-category input. Template fetch is optional data (§7.6):
absence skips, never fails.

## Scope

- `src/core/github/fetchRepoTemplates.ts` (populates `SignalContext.repo.templates`)
- `src/core/util/paths.ts` — shared path predicates `isDocPath(path)`
  (`/\.(md|rst|txt)$/` or a `docs?/` path component) and `isTestPath(path)`
  (`/(^|\/)(tests?|specs?|__tests__|docs?)\//` or `.test.`/`.spec.` filename infix),
  created HERE and reused by issue 19
- `src/core/signals/text/structureFormalism.ts`
- `src/core/signals/text/templateNoncompliance.ts`
- `src/core/signals/text/checklistAllChecked.ts`
- Tests (incl. markdown parsing edge cases)

## Detailed Requirements

1. **`fetchRepoTemplates(client, repo, budget)`** → `RepoTemplates` (shape from issue 08):
   best-effort, matching the DESIGN §7.2 templates row exactly — PR template checked in
   order `.github/PULL_REQUEST_TEMPLATE.md` → `PULL_REQUEST_TEMPLATE.md` →
   `docs/PULL_REQUEST_TEMPLATE.md` (first hit wins); `.github/ISSUE_TEMPLATE/`
   directory listing (`issueFormsConfigured` = any `*.yml|yaml` entry), then a
   follow-up `GET /contents/{path}` per `*.md` entry (max 5 templates, listing order)
   because the directory listing itself carries no file bodies. Base64-decode contents;
   each miss → null/empty. Every call consumes one budget unit; budget denial mid-way
   → return what was gathered so far (partial `RepoTemplates`), never throw.
2. **`text.structure-formalism`** (`7`, both): count distinct **marker points** over
   the body, after excluding headings that case-insensitively match headings in the
   repo's own relevant template:
   - headings: ≥3 ATX headings → 1 point; ≥5 → 2 points
   - lists: ≥10 list-item lines AND list-line ratio ≥0.5 → 1 point
   - bold-labels (regex `/^\s*\*\*[^*\n]{2,40}:?\*\*/`): ≥3 lines → 1 point; ≥6 → 2
   - emoji-prefixed structural lines (emoji directly after `#`, `-`, or `*` at line
     start): ≥2 → 1 point; ≥5 → 2
   - summary/changes/testing heading triad present in a body < 1200 chars → 1 point
   Score by total points: 0→0, 1→25, 2→45, 3→60, 4→75, 5→85, ≥6→90 (monotone table;
   the §8.3 anchor example lands on 4 points = 75). Confidence 0.8, 0.4 below 300 chars.
3. **`text.template-noncompliance`** (`7`, both): normalize headings on both sides
   (lowercase, trim, strip trailing colons/`#`). Template selection: PRs → the PR
   template; issues → evaluate against every fetched issue template and use the one
   with the **highest shared-heading ratio** as the comparison template. Detections
   with exact scores, take max of applicable:
   - (a) 60 — comparison template has ≥3 headings AND body shares <20% of them
     (fewer than 3 template headings → detection (a) not applicable)
   - (b) 70 — placeholder survival: any template line that is an HTML comment or
     contains a bracketed instruction (`[e.g.`, `[describe`, `[replace`) appears
     verbatim (post-trim) in the body
   - (c) 50 — forms bypassed: `issueFormsConfigured` is true AND the issue body has no
     `### ` field headings
   Skip (reason `no template found`) when no relevant template/form exists.
   Confidence 0.85. Evidence lines that quote body or template content pass
   `sanitizeExcerpt`.
4. **`text.checklist-all-checked`** (`4`, PR only): per §8.3 — ≥4 `- [x]` (case-insens.
   `[x]`/`[X]`) and zero `- [ ]` → base 40; +30 when a checked line matches
   `/test|spec|doc/i` but no `target.files` path satisfies `isTestPath` (from
   `util/paths.ts` above) — use files even if `filesTruncated` (note lower confidence
   0.6 then). Confidence rule per §8.3.
5. Registration for all three; corpus smoke tests as in issue 16 (owned patterns ≥60,
   legit ≤20 — especially: template-compliant legit PR fixture must stay ≤20 on all three).

## Acceptance Criteria

- [ ] Template fetch degrades silently (miss/budget-denial → partial result, no throw;
      call-count test proves the ≤5 per-file fetch cap)
- [ ] Structure-formalism point table reproduced exactly (table-driven test hitting
      every row 0→0 … ≥6→90)
- [ ] Template-derived headings do not count as formalism markers (test with matching template)
- [ ] Placeholder-survival detection catches an unmodified `<!-- Describe your changes -->` line
- [ ] Multi-template selection picks the best-matching issue template (test with 2 templates)
- [ ] Checklist cross-check with diff works for both truncated and complete file lists
- [ ] Evidence excerpts pass through `sanitizeExcerpt` (behavioral test)
- [ ] Tag-based corpus guards pass (≥60 on `unfilled-template`/`emoji-structure`/
      `checklist-no-tests` for the owning signal; ≤20 on every legit fixture, especially
      `template-compliant`)

## Validation

```bash
npm test -- signals/text
```

## Dependencies

- Blocked by: docs/issues/06, 08, 10, 11, 15

## Non-goals

- Full markdown AST parsing (line-regex level is the spec); issue-forms YAML schema validation.

## Design References

- DESIGN.md §8.3 (three specs), §7.2 (templates row), §7.6
