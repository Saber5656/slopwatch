# ADR-002: v1 is report-only (no write actions on GitHub)

- Status: Accepted (2026-07-08)
- Deciders: repository owner (explicit selection, 2026-07-07: "スコア/レポート出力のみ")

## Context

On detection, comparable tools label, comment, or auto-close (peakoss/anti-slop closes
PRs; Citric-Sheep comments). Every write action amplifies false-positive harm: a human
contributor publicly tagged as suspected-AI is the worst outcome for an adoption-stage
tool (documented incidents of bot-driven public shaming exist —
docs/research/01-ai-slop-problem-and-prior-art.md §3 item 4).
Separately, write actions on fork PRs require privileged triggers
(`pull_request_target`) whose misuse is the leading GitHub Actions vulnerability class
(research 02 §1).

## Decision

v1 performs **zero write API calls**. Outputs are: reports (JSON/Markdown/terminal),
CLI exit codes, Action outputs and job summary, and an optional failing check via
`fail-above` (which the maintainer opts into and controls).

## Consequences

- The Action runs on unprivileged `pull_request`/`issues` events with a read-only
  token; the pwn-request class is structurally excluded (with ADR-004).
- False positives cost a maintainer a glance, not a contributor's reputation.
- Triage automation (auto-label queues) is deferred; users can build it themselves from
  Action outputs — the score/verdict outputs are the extension point.
- v2 write-mode, if ever added, needs its own privileged-workflow security design; this
  ADR does not authorize it.
