# Issue 18: Metadata signals

## Title

Implement metadata signals: account-age, author-history, burst-activity, profile-emptiness

## Summary

Implement the four author-metadata signals per DESIGN.md §8.3 with strict
skip-on-missing-data semantics and factual-only evidence wording.

## Context

Metadata is powerful but FP-prone (new humans exist). Weights and score maps are fixed;
evidence must follow the §14.3 factual-wording rule ("account created 3 days ago",
never characterizations).

## Scope

- `src/core/signals/metadata/{accountAge,authorHistory,burstActivity,profileEmptiness}.ts`
- Registration + tests

## Detailed Requirements

1. **`meta.account-age`** (`6`, both): map per §8.3 (<7d→80, <30d→55, <90d→30, else 0);
   `accountAgeDays === null` → skip (reason `author profile unavailable`). Confidence 0.95.
2. **`meta.author-history`** (`5`, both): §8.3 verbatim — association ∈
   {FIRST_TIME_CONTRIBUTOR, FIRST_TIMER, NONE} AND `priorItemsInRepo === 0` → 45 else 0;
   `priorItemsInRepo === null` → skip (reason `author history unavailable`). Confidence 0.9.
3. **`meta.burst-activity`** (`7`, both): §8.3 verbatim (≥5→85, 3–4→55, 2→25). The
   <1h sub-rule is exact: `Date(target.createdAt) − Date(author.accountCreatedAt) < 3_600_000 ms`
   → max(score, 70); when `accountCreatedAt` is null the sub-rule is skipped while the
   count rule still applies. `recentItemsInRepo24h === null` → skip (reason
   `search quota unavailable`). Confidence 0.85.
4. **`meta.profile-emptiness`** (`2`, both): followers 0 AND publicRepos ≤1 → 50 else 0;
   nulls → skip. Confidence 0.6.
5. Bot authors (`type: 'Bot'`): all four skip (reason `bot author`) per the shared
   metadata rule in DESIGN §8.3 — allowlisting remains the orchestrator's job; this
   rule only prevents meaningless metadata scoring of bots.
6. Evidence examples (binding tone): `account created 3 days ago`;
   `5 items opened in this repo in the last 24h`; `no prior activity in this repo`.
7. Tests: table-driven maps, every null→skip path, bot skip, corpus smoke (burst-author
   slop fixture ≥60 on burst; 5-day-old legit contributor ≤30 aggregate contribution from
   this group — assert account-age fires 80 but authorHistory/burst stay 0/skip on it).

## Acceptance Criteria

- [ ] Score maps exact per §8.3 (all anchors tested)
- [ ] Every null input path produces the specified skip reason
- [ ] Bot author → 4 skips with reason `bot author`
- [ ] Evidence strings match the factual-wording examples (no adjectives like "throwaway"/"suspicious")

## Validation

```bash
npm test -- signals/metadata
```

## Dependencies

- Blocked by: docs/issues/08, 13, 15

## Non-goals

- Fetching (13), allowlist handling (21), cross-repo reputation (non-goal §2.2).

## Design References

- DESIGN.md §8.3 (four specs), §14.3, §7.6
