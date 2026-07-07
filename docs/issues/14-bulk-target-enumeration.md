# Issue 14: Bulk target enumeration

## Title

Implement bulk open-PR/issue enumeration with filters and pagination

## Summary

Implement `src/core/github/listTargets.ts`: enumerate open PRs and/or issues of a repo
with `type`/`since`/`limit` filters, returning lightweight refs for the bulk
orchestrator (issue 22).

## Context

`slopwatch scan repo` (issue 33) and the duplication signal's sibling set (issue 20)
depend on a correct, paginated, filterable enumeration.

## Scope

- `src/core/github/listTargets.ts`, fixtures, tests

## Detailed Requirements

1. `listTargets(client, repo, filters: { type: 'pr'|'issue'|'all', since: string|null, limit: number }): Promise<TargetRef[]>`
   with `TargetRef = { type: TargetType, number: number, createdAt: string }`.
2. Endpoints (§7.2): PRs via `GET /repos/{o}/{r}/pulls?state=open&sort=created&direction=desc`;
   issues via `GET /repos/{o}/{r}/issues?state=open&sort=created&direction=desc`
   **filtering out** entries with a `pull_request` key. Paginate `per_page: 100` until
   `limit` refs collected or pages exhausted; `since` (ISO string) filters `created_at >= since`
   and, because results are sorted desc, stops pagination at the first older item.
3. `type: 'all'` merges both lists, sorts by `createdAt` desc, truncates to `limit`.
4. `since` parsing (`'30d'` shorthand → ISO) is the CLI's job (issue 33); this module
   accepts ISO or null only, and validates it (`Invalid since date` error).
5. Fixtures: 2-page PR list, mixed issues list containing PR entries, since-cutoff mid-page.

## Acceptance Criteria

- [ ] PR entries never appear in issue results (fixture proves the filter)
- [ ] `limit` respected exactly; pagination stops early on `since` cutoff (call count asserted)
- [ ] `type: 'all'` interleaves correctly by createdAt desc
- [ ] Empty repo → empty array, no error

## Validation

```bash
npm test -- listTargets
```

## Dependencies

- Blocked by: docs/issues/05, 10

## Non-goals

- Scanning the refs (issue 22), concurrency (22), closed/merged items (v1 scans open only).

## Design References

- DESIGN.md §7.2 (bulk rows), §12.3
