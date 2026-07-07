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
- `src/core/signals/text/structureFormalism.ts`
- `src/core/signals/text/templateNoncompliance.ts`
- `src/core/signals/text/checklistAllChecked.ts`
- Tests (incl. markdown parsing edge cases)

## Detailed Requirements

1. **`fetchRepoTemplates(client, repo, budget)`** → `RepoTemplates` (shape from issue 08):
   best-effort `GET /contents` for `.github/PULL_REQUEST_TEMPLATE.md` (fallback
   `PULL_REQUEST_TEMPLATE.md`, `docs/PULL_REQUEST_TEMPLATE.md`) and directory listing of
   `.github/ISSUE_TEMPLATE/` (`issueFormsConfigured` = any `*.yml|yaml` present; collect
   `*.md` bodies). Base64-decode contents; each miss → null/empty, one budget unit per call.
2. **`text.structure-formalism`** (`7`, both): metrics per §8.3 — ATX heading count,
   list-item line ratio, `**Label:**` bold-label lines (regex `^\s*\*\*[^*\n]{2,40}:?\*\*`),
   emoji-prefixed headings/bullets (unicode Emoji_Presentation at line-start after
   `#|-|*`), summary/changes/testing heading triad. Headings that (case-insensitively)
   match headings present in the repo's own template are excluded from the marker count.
   Score: 0 markers→0; scale so the §8.3 anchor example ≈75; ≥6 distinct markers→90.
   Confidence 0.8, 0.4 below 300 chars.
3. **`text.template-noncompliance`** (`7`, both): the three §8.3 detections with exact
   scores (a=60 headings <20% shared; b=70 unmodified placeholder/HTML-comment lines
   surviving — compare against template lines verbatim; c=50 forms bypassed — no `### `
   field headings while `issueFormsConfigured`). Take max; skip (reason
   `no template found`) when no relevant template. Confidence 0.85.
4. **`text.checklist-all-checked`** (`4`, PR only): per §8.3 — ≥4 `- [x]` (case-insens.
   `[x]`/`[X]`) and zero `- [ ]` → base 40; +30 when a checked line matches
   `/test|spec|doc/i` but `target.files` has no path matching
   `/(^|\/)(tests?|specs?|__tests__|docs?)\//` or `.test.`/`.spec.` — use files even if
   `filesTruncated` (note lower confidence 0.6 then). Confidence rule per §8.3.
5. Registration for all three; corpus smoke tests as in issue 16 (owned patterns ≥60,
   legit ≤20 — especially: template-compliant legit PR fixture must stay ≤20 on all three).

## Acceptance Criteria

- [ ] Template fetch degrades silently (miss → skip semantics downstream, no throw)
- [ ] Template-derived headings do not count as formalism markers (test with matching template)
- [ ] Placeholder-survival detection catches an unmodified `<!-- Describe your changes -->` line
- [ ] Checklist cross-check with diff works for both truncated and complete file lists
- [ ] Corpus FP guards pass

## Validation

```bash
npm test -- signals/text
```

## Dependencies

- Blocked by: docs/issues/06, 08, 11, 15 (and 10 for template fetch)

## Non-goals

- Full markdown AST parsing (line-regex level is the spec); issue-forms YAML schema validation.

## Design References

- DESIGN.md §8.3 (three specs), §7.2 (templates row), §7.6
