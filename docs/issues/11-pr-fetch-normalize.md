# Issue 11: PR fetcher and normalizer

## Title

Implement PR fetcher/normalizer with size caps and truncation records

## Summary

Implement `src/core/github/fetchPullRequest.ts`: fetch a PR and its file list, apply
every cap from DESIGN.md §7.3, and produce a `PullRequestTarget` with accurate
truncation flags.

## Context

This is the primary input path. Caps are security controls (threat T3), not
conveniences — every truncation must be observable in the report.

## Scope

- `src/core/github/fetchPullRequest.ts`
- `src/core/util/text.ts` — shared normalization helpers (body rules, title cap, label
  name extraction), created HERE and imported by issue 12's fetcher
- Recorded fixtures under `test/fixtures/api/pulls/…`
- Unit tests

## Detailed Requirements

1. `fetchPullRequest(client, repo: RepoRef, number: number, caps: ResolvedConfig['scan'], out: TruncationSink): Promise<PullRequestTarget>`
   where `TruncationSink = { add(entry: string): void }` feeds `limits.truncations`.
2. Calls (§7.2): `GET /repos/{o}/{r}/pulls/{n}`; then paginated
   `GET /repos/{o}/{r}/pulls/{n}/files` (`per_page: 100`) stopping after `caps.maxFiles`
   files (set `filesTruncated`, sink `files`). Target-core requests (PR + files pages)
   are **exempt from the optional-data request budget** (§7.3/§7.6 — the budget guards
   optional enrichment only); the pagination bound is `maxFiles`, nothing else.
3. Normalization (§7.4): body `\r` stripped, >2 blank lines collapsed, capped at
   `maxBodyChars` (sink `body`); title capped at `caps.maxTitleChars` (default 500,
   sink `title`); HTML comments retained in `body`; `labels` = label names from the
   payload (REST returns `{name}` objects; accept plain strings defensively — helper in
   `util/text.ts`). `linkedIssueNumbers` via
   `/\b(?:close[sd]?|fix(?:e[sd])?|resolve[sd]?)\s+#(\d{1,7})\b/gi` (JS regex; dedupe,
   ascending). `isFromFork` per §7.4 including null `head.repo`.
4. Per-file: map status verbatim; `patch` capped at `maxPatchCharsPerFile`
   (sink `patch:<path>`, set `patchTruncated`); running total capped at
   `maxTotalPatchChars` — the file whose patch would cross the cap has its patch
   truncated to the remaining capacity (`patchTruncated: true`), every later file gets
   `patch: null`, and a single sink entry `total-patch` is recorded.
5. Author subfields beyond login/type are **not** fetched here (issue 13); construct
   `AuthorContext` with nulls + `authorAssociation` from the PR payload.
6. Errors: 404 → `TargetNotFoundError`; rate-limit → propagate `RateLimitedError`.
7. Fixtures: normal PR (2 files), paginated files (150 entries, 2 pages), oversized
   body/patch, fork PR with `head.repo: null`, PR with linked issues in body.

## Acceptance Criteria

- [ ] Every cap in §7.3 relevant to PRs enforced with its exact sink label
- [ ] Pagination stops at `maxFiles` without fetching further pages (interceptor call count asserted)
- [ ] Total-patch boundary case: crossing file truncated to remaining capacity, later
      files `patch: null`, single `total-patch` sink entry (test)
- [ ] `linkedIssueNumbers` extracts `Fixes #12`, `closes #9`, `Resolved #3`; ignores `#"12"`, `fixes#12` (no space) per regex
- [ ] Fork detection cases (same repo / fork / null head.repo) covered
- [ ] Labels extracted from object and string payload forms
- [ ] Target-core requests do NOT consume the optional-data budget (test asserts budget untouched)

## Validation

```bash
npm test -- fetchPullRequest
```

## Dependencies

- Blocked by: docs/issues/05, 10

## Non-goals

- Issue fetching (12), author enrichment (13), diff signal logic (19).

## Design References

- DESIGN.md §7.2, §7.3, §7.4, §7.6; §6 (`PullRequestTarget`, `ChangedFile`)
