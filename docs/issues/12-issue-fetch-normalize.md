# Issue 12: Issue fetcher and normalizer

## Title

Implement issue fetcher/normalizer

## Summary

Implement `src/core/github/fetchIssue.ts` producing an `IssueTarget` with body/title
normalization, caps, and the PR-misreference guard.

## Context

Issues are the second target type (owner scope decision). Same body pipeline as PRs,
no file/diff handling.

## Scope

- `src/core/github/fetchIssue.ts`, fixtures, tests (imports `src/core/util/text.ts`
  created by issue 11 — no helper files are created or modified here)

## Detailed Requirements

1. `fetchIssue(client, repo, number, caps, out): Promise<IssueTarget>` calling
   `GET /repos/{o}/{r}/issues/{n}`.
2. Reuse the shared normalization helpers from `src/core/util/text.ts` (created by
   issue 11; single implementation, no copy): body rules §7.4/§7.5, title cap, label
   name extraction.
3. Guard (§7.5): payload containing a `pull_request` key → throw
   `WrongTargetTypeError('targetRef refers to a pull request; use scan pr')`.
4. `AuthorContext` skeleton as in issue 11 (nulls + association).
5. Errors identical to issue 11. Fixtures: plain issue, issue-that-is-a-PR, oversized body,
   labels as objects (REST returns `{name}[]`) and as strings (defensive).

## Acceptance Criteria

- [ ] Valid issue normalizes with caps + truncation sink entries as specified
- [ ] PR-payload guard throws `WrongTargetTypeError` with the exact message
- [ ] Shared normalization helpers used by both fetchers (no duplicated body logic —
      verified by import, not copy)
- [ ] 404 → `TargetNotFoundError`

## Validation

```bash
npm test -- fetchIssue
```

## Dependencies

- Blocked by: docs/issues/05, 10, 11

## Non-goals

- Bulk listing (14), author enrichment (13).

## Design References

- DESIGN.md §7.2, §7.3, §7.5, §7.6; §6 (`IssueTarget`)
