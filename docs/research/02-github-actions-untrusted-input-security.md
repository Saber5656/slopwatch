# Research: GitHub Actions Security for Untrusted PR/Issue Input

- Date: 2026-07-08
- Status: Normative input to DESIGN.md §5 (Trust Boundaries), §13 (Action spec), §15 (Security Model)
- Method: Web research (searches performed 2026-07-08); GitHub Docs + GitHub Security Lab

## 1. Threat landscape

slopwatch's entire input domain — PR titles, bodies, branch names, file paths, patch
text, issue bodies, usernames — is **attacker-controlled data**. GitHub's own guidance
and Security Lab research establish the canonical failure modes:

1. **Pwn requests**: `pull_request_target` workflows that check out untrusted fork code
   run attacker code with a privileged token and secrets access
   (GitHub Security Lab, "Preventing pwn requests").
2. **Script injection**: interpolating untrusted event fields
   (`${{ github.event.pull_request.title }}` etc.) into `run:` shell steps enables
   command injection. Even branch names can carry payloads
   (e.g., `zzz";echo${IFS}"hello";#` is a valid branch name).
3. **Privilege creep**: default `GITHUB_TOKEN` permissions historically include write;
   best practice is read-only by default, with per-job explicit `permissions:` blocks.
4. **Supply-chain**: unpinned third-party actions and dependencies are a recurring
   compromise vector (Wiz, OpenSSF, GitGuardian guidance: pin actions to full commit
   SHAs, minimal dependency trees).

Sources:

- https://docs.github.com/en/actions/reference/security/secure-use
- https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target
- https://docs.github.com/en/actions/concepts/security/script-injections
- https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/
- https://securitylab.github.com/resources/github-actions-untrusted-input/
- https://www.wiz.io/blog/github-actions-security-guide
- https://openssf.org/blog/2024/08/12/mitigating-attack-vectors-in-github-workflows/
- https://blog.gitguardian.com/github-actions-security-cheat-sheet/

## 2. Design rules derived for slopwatch

These are binding constraints adopted by DESIGN.md (see ADR-004):

| # | Rule | Rationale |
|---|---|---|
| R1 | The Action runs on `pull_request` / `issues` (unprivileged) events by default; `pull_request_target` is **never required** by slopwatch and is documented as unsupported | slopwatch is report-only and needs no secrets or write perms for core operation, so the unprivileged trigger suffices |
| R2 | slopwatch **never checks out or executes PR head code**. All analysis inputs come from the GitHub REST API (metadata, file list, patch text) as inert strings | Eliminates the pwn-request class entirely |
| R3 | All event payload fields are consumed **as data via `process.env` / API responses inside the Node action**, never interpolated into shell steps; the shipped workflow examples must not contain `${{ }}` interpolation of untrusted fields into `run:` | Script-injection prevention, including in our own docs (users copy examples verbatim) |
| R4 | Documented minimum token permissions: `contents: read`, `pull-requests: read`, `issues: read`. The action must function with exactly these | Least privilege; report-only posture makes this possible |
| R5 | Patch text, bodies, and titles are size-capped before processing (see DESIGN.md §7 limits table) | Resource-exhaustion defense: a hostile PR can be arbitrarily large |
| R6 | When the LLM judge is enabled, untrusted content is delimited/quoted, the judge output must match a strict JSON schema, and judge output can only contribute a bounded score component — it can never trigger side effects | Prompt-injection containment (attacker text will contain instructions aimed at the judge) |
| R7 | Our own repository workflows pin third-party actions to full commit SHAs and set top-level `permissions: contents: read` | Supply-chain hygiene for a security-adjacent tool; also what we preach |
| R8 | Secrets (LLM API key) are read from environment variables only, never from config files, never logged, and never included in reports | Key-handling rule; config files are committed to repos |

## 3. Non-obvious consequences

- Because slopwatch runs unprivileged on `pull_request`, it **cannot post labels or
  comments on fork PRs** even if we later wanted to — confirming report-only as the
  natural v1 posture (ADR-002). Write actions would force `pull_request_target` or a
  separate privileged workflow, a v2 design problem.
- Job summaries (`GITHUB_STEP_SUMMARY`) render untrusted markdown; report renderers
  must escape/neutralize contribution-derived text (no raw HTML, wrap excerpts in code
  fences with fence-collision handling) to avoid markdown/HTML injection into the
  summary page.
- Fork PRs get a read-only `GITHUB_TOKEN` automatically; API-based analysis still works
  within rate limits, so the no-checkout design also degrades gracefully for forks.
