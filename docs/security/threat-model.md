# Threat model

slopwatch analyzes public pull requests and issues for signals consistent with mass-produced content. This document translates the v1 design threat table into user-facing terms, including the residual risks we cannot fully eliminate.

## Threat table

| ID | What slopwatch defends against | What it cannot promise | How the design addresses it |
|---|---|---|---|
| T1 | Prompt injection in PR/issue bodies steering the LLM judge | LLM manipulation is bounded, not eliminated | Prompt envelope + nonce, data-not-instruction system prompt, strict output schema, bounded weight in aggregation |
| T2 | Unsafe workflow examples copied from documentation | Users ignoring the sanctioned pattern | The only documented Action workflow uses `pull_request`/`issues` events with read-only permissions and a pinned action SHA; no `pull_request_target` or checkout step |
| T3 | Resource exhaustion from oversized bodies, patches, or file lists | Hard caps on inputs | Size caps and truncation for bodies, titles, file lists, and patch text; unbounded reads are never performed |
| T4 | Adversarial evasion of known slop signals | Deterministic signals can be gamed | Layered signal categories plus optional LLM hedge; the signal catalog is designed to be extended |
| T5 | Report/markdown injection via malicious excerpts | — | Excerpt sanitization strips control characters, ANSI escapes, zero-width characters, and secret-shaped strings; dynamic content is escaped before insertion |
| T6 | Secret exfiltration via logs, reports, or prompts | Misconfigured runner logging outside the tool | Env-only secrets, `core.setSecret` in the Action, redaction pass in the renderer |
| T7 | Supply-chain compromise of the tool itself | — | Minimal dependency set, lockfile, pinned CI actions, Dependabot and CodeQL monitoring, npm provenance on publish |
| T8 | Config poisoning from a PR modifying `.github/slopwatch.yml` | — | The Action loads config from the repository's default branch only, not from a PR head ref or fork |
| T9 | Token misuse if a user passes a write-capable token | Tokens with excessive scopes supplied by the user | The tool performs zero write API calls; documented workflows request only read permissions |
| T10 | Abuse of scores to harass contributors | Manual reposting of reports by users | Report-only design with no automated comments/labels/closes; probabilistic, non-accusatory wording and a fixed disclaimer |

## Residual risks

Even when slopwatch is configured correctly, these risks remain:

- **Adversarial evasion (T4)**. A motivated submitter can avoid known surface signals. Scores are probabilistic, not proof of AI generation or bad faith.
- **LLM judge manipulation (T1)**. The containment bounds the impact of a successful prompt injection, but it cannot guarantee the judge is never influenced.
- **Score misuse (T10)**. A slopwatch report can be quoted out of context to target a contributor. The tool itself has no write path and always renders a disclaimer stating that a human should review before acting.

## Ethics stance

slopwatch is a triage aid, not an enforcement mechanism. Use it to prioritize human review, not to publicly shame, auto-close, or penalize individual contributors.
