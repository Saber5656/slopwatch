# Research: The AI Slop Problem and Prior Art

- Date: 2026-07-08
- Status: Informative (feeds DESIGN.md sections: Goals, Signal Catalog, Positioning)
- Method: Web research (searches performed 2026-07-08) + npm registry queries

## 1. Problem evidence

The "AI slop" problem — mass-produced, low-quality AI-generated contributions
(pull requests, issues, vulnerability reports) overwhelming volunteer maintainers —
is well documented and worsening as of mid-2026:

| Project / Org | Event | Date | Relevance |
|---|---|---|---|
| curl | Ended its 6-year HackerOne bug bounty after AI-generated submissions flooded the security queue; confirmed-vulnerability rate fell from >15% to <5%; ~1 in 5 2025 submissions was outright AI slop; each bogus report cost a 7-person volunteer team 30 min – several hours | 2026-01 | Canonical incident; motivates per-item triage cost as the core metric slopwatch reduces |
| curl | Paused all HackerOne reports 2026-07-01 → 2026-08-03 ("summer of bliss") | 2026-07 | Shows the problem persists even after policy changes |
| Godot | Banned AI-authored code and agent-generated PRs in contribution guidelines | 2026-07 | Ban-based policy; slopwatch offers a detection-based alternative |
| Ghostty | Restricted AI-generated contributions to pre-approved issues and existing maintainers | 2026-01 | Policy middle-ground; detection tooling complements it |
| Flathub | Banned AI submissions across all submission types | 2026-05 | |
| QEMU / NetBSD / GNOME extensions | Policies declining contributions where AI use is known or suspected | 2025 | "Suspected" is exactly what slopwatch scores |
| Node.js | Imposed a minimum HackerOne Signal score to cut low-quality reports | 2025–2026 | Precedent for threshold-based, score-driven triage |
| HackerOne | Beta-testing AI classifiers that auto-close obvious AI slop | 2026 | Platform-level analog of slopwatch's scoring |
| GitHub community | Open discussion "Exploring Solutions to Tackle Low-Quality Contributions" (community discussion #185387) | 2025–2026 | Maintainer demand for tooling, not just policy |

Key framing from curl's maintainer Daniel Stenberg: AI slop is "DDoSing open source" —
agentic tooling removed the effort-based backpressure that used to rate-limit
low-quality submissions. Also notable: slop quality is *improving* (from nonsense to
plausible-but-wrong), which means pure surface-pattern detection will decay over time;
a layered approach (metadata + text + diff + optional LLM judge) is more durable.

Sources:

- https://www.bleepingcomputer.com/news/security/curl-ending-bug-bounty-program-after-flood-of-ai-slop-reports/
- https://thenewstack.io/curl-fights-a-flood-of-ai-generated-bug-reports-from-hackerone/
- https://thenewstack.io/curls-daniel-stenberg-ai-is-ddosing-open-source-and-fixing-its-bugs/
- https://cybernews.com/security/curl-stops-accepting-bug-reports-for-july/
- https://gist.github.com/bagder/07f7581f6e3d78ef37dfbfc81fd1d1cd (curl's public catalog of real slop reports)
- https://www.theregister.com/ai-and-ml/2026/07/01/godot-says-bye-bye-ai-bans-vibe-coded-contributions/5265344
- https://www.axios.com/2026/03/10/ai-agents-spam-the-volunteers-securing-open-source-software
- https://github.com/orgs/community/discussions/185387

## 2. Prior art

| Tool | Form | Approach | Actions on detection | Gap slopwatch addresses |
|---|---|---|---|---|
| peakoss/anti-slop | GitHub Action | Rule-based: PR size, title format, description requirements, template compliance | **Auto-closes** PRs | Auto-close is high-stakes on false positives; PR-only; no issue support; no score/report contract |
| aislop | CLI/linter | 50+ deterministic code-level rules (narrative comments, swallowed exceptions, dead code) across 7 languages; no LLM | Lint findings | Analyzes checked-out *code*, not contribution metadata; requires checkout (unsafe on untrusted PRs in CI); not a triage tool |
| dabit3/deslop | CLI | Diff pattern scanner for AI code patterns | Findings list | Same: code-focused, checkout-based, PR-only |
| AI Citric-Sheep Watchdog | Marketplace Action | Analyzes PR changes for AI-generated code | **Comments on PR** | Public accusation UX; no issues; no structured report |
| vibecheck-slop-stopper | Action + CLI | AI-generated code detection | varies | Code-focused |
| Statistical slop detector | Action | Shannon-entropy / statistical analysis | varies | Single-signal; opaque scoring |
| GitHub Models triage (GitHub blog) | Workflow recipes | LLM labeling/triage of issues via GitHub Models | Labels | Requires trusting an LLM on attacker-controlled text with write perms; recipe, not a product |
| HackerOne AI classifier | Platform feature | ML classifier | Auto-close | Platform-locked (HackerOne only) |

Sources:

- https://github.com/peakoss/anti-slop
- https://github.com/topics/ai-slop-detection
- https://github.com/dabit3/deslop
- https://github.com/marketplace/actions/ai-citric-sheep-watchdog
- https://github.blog/open-source/maintainers/how-github-models-can-help-open-source-maintainers-focus-on-what-matters/

## 3. Implications for slopwatch design

1. **Differentiation is the combination**: (a) PR **and** issue coverage, (b) report-only
   posture (maintainer stays the decision maker), (c) no checkout of untrusted code —
   metadata/diff via API only, (d) deterministic heuristics by default with opt-in,
   provider-agnostic LLM judge, (e) stable machine-readable report schema usable from
   both CLI and Action.
2. **Borrow proven signals**: template compliance, description quality gates, and PR
   shape checks (anti-slop) are validated ideas; adopt them as *scored signals* rather
   than pass/fail gates.
3. **Expect signal decay**: slop is getting more plausible. The signal registry must be
   versioned and configurable so rules can be re-weighted/added without breaking the
   report contract; the LLM judge is the hedge against surface-pattern decay.
4. **False-positive ethics matter**: multiple incidents show real humans get accused
   (e.g., The Register, 2026-02: bot shaming a developer over a rejected PR). Wording in
   reports must be probabilistic ("signals consistent with...") and never accusatory.
   This drives the report-only default (ADR-002) and the report wording rules in
   DESIGN.md §14.
5. **Scoring precedent**: Node.js's minimum-Signal threshold shows maintainers accept
   numeric gates they can tune. slopwatch exposes a 0–100 score with configurable
   thresholds instead of a hidden binary verdict.
