# Issue 37: Action self-test workflow

## Title

Add scheduled self-test (dogfood) workflow

## Summary

Add `.github/workflows/selftest.yml`: a scheduled + manually dispatchable workflow that
runs the local action against a pinned historical PR of this repository and sanity-checks
the outputs — the only test that exercises the real GitHub API end to end.

## Context

DESIGN §17 requires a non-required dogfood path. Unit tests mock everything; this
catches API-shape drift and bundle/runtime regressions.

## Scope

- `.github/workflows/selftest.yml` only

## Detailed Requirements

1. Triggers: `schedule` (weekly, `cron: '17 3 * * 1'`), `workflow_dispatch` with
   optional `target` input (`default: 'pr:1'`).
2. Job (permissions `contents: read, pull-requests: read, issues: read`):
   - checkout (pinned SHA) — checking out **our own repo at our own ref** is fine
     (trusted); this is not the untrusted-checkout pattern
   - `uses: ./` with `github-token: ${{ github.token }}` and
     `target: ${{ inputs.target || 'pr:1' }}` — dispatch honors the input; `schedule`
     (no inputs context) falls back to the literal `pr:1` (this repository's docs PR;
     if renumbered, update both the input default and the fallback literal)
   - assertion step (bash): outputs `score` is an int 0–100, `verdict` non-empty,
     `report-path` file exists and `jq -e '.schemaVersion == 1'` passes
3. Non-required: not referenced by branch protection; failures notify via the standard
   workflow-failure UI only.
4. LLM stays disabled (no secrets in this workflow — self-test covers the heuristic path).
5. Workflow file passes the repo's pinning/permissions conventions (issue 04 style).

## Acceptance Criteria

- [ ] `workflow_dispatch` run succeeds on the default target with all assertions green
- [ ] Weekly schedule present; workflow has read-only permissions and no secrets
- [ ] Assertion step proven able to fail: dispatch once from a temporary branch whose
      assertion is impossible (`score > 100`), observe the run fail, delete the branch
      (exact commands in Validation)

## Validation

```bash
# happy path (after the workflow lands on the default branch):
gh workflow run selftest.yml
run_id=$(gh run list --workflow=selftest.yml --limit 1 --json databaseId -q '.[0].databaseId')
gh run watch "$run_id" --exit-status

# negative proof via temporary branch:
git checkout -b selftest-negative-proof && \
  sed -i '' 's/-le 100/-le -1/' .github/workflows/selftest.yml && \
  git commit -am "test: selftest negative proof (temporary)" && git push -u origin selftest-negative-proof
gh workflow run selftest.yml --ref selftest-negative-proof
nrun=$(gh run list --workflow=selftest.yml --branch selftest-negative-proof --limit 1 --json databaseId -q '.[0].databaseId')
gh run watch "$nrun" --exit-status; echo "exit=$? (expect nonzero)"
git push origin --delete selftest-negative-proof && git checkout - && git branch -D selftest-negative-proof
```

## Dependencies

- Blocked by: docs/issues/36

## Non-goals

- Testing LLM mode in CI (needs secrets — deliberate omission), required-check status,
  scanning third-party repos (rate-limit + courtesy).

## Design References

- DESIGN.md §17 (Action row), §13.2 (dispatch target), research 02 §2 (R7)
