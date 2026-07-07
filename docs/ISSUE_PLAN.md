# slopwatch — v1 Issue Plan

- Status: Approved plan derived from docs/DESIGN.md (2026-07-08)
- Rule: GitHub Issues are generated from docs/issues/NN-*.md. This file is the roadmap
  and dependency source of truth. If they disagree, fix this file first.

## 1. v1 completion statement

v1 is complete when issues **01–42** are closed and validated. At that point:

> A maintainer can run `npx @slopwatch/cli scan repo owner/name` locally and add
> `uses: Saber5656/slopwatch@v1` to a workflow, and in both cases receive a 0–100
> slop score with per-signal evidence for any open PR or issue — deterministically,
> with read-only permissions, without checking out contributor code, and optionally
> sharpened by an OpenAI-compatible LLM judge — from a repository that is MIT-licensed,
> npm-published with provenance, CI-hardened, and documented (README, SECURITY.md,
> CONTRIBUTING.md).

Issues **43–45** (native LLM provider adapters + conformance suite) are the planned
**post-v1 wave** fulfilling the multi-provider goal (ADR-003); they are tracked from
day one but do not gate v1.

## 2. Issue list in recommended execution order

Reference convention: `docs/issues/NN` in any planning or issue document denotes the
single file under `docs/issues/` whose name starts with that two-digit number.

| # | File | Title (GitHub) | Size | Wave |
|---|---|---|---|---|
| 01 | 01-repo-scaffold.md | Scaffold repository: package.json, tsconfig, tsup, layout, LICENSE | M | 0 |
| 02 | 02-lint-format-toolchain.md | Add ESLint (flat config) + Prettier with npm scripts | S | 0 |
| 03 | 03-test-infrastructure.md | Set up vitest, coverage reporting, undici MockAgent helper, fixture conventions | M | 0 |
| 04 | 04-ci-workflow.md | Add hardened CI workflow (lint, typecheck, test, build) | S | 0 |
| 05 | 05-core-domain-types.md | Implement core domain types and report zod schemas | M | 1 |
| 06 | 06-excerpt-sanitizer.md | Implement excerpt sanitizer and secret redaction (`report/sanitize.ts`) | M | 1 |
| 07 | 07-config-schema-loader.md | Implement config schema, discovery, precedence, validation | M | 1 |
| 08 | 08-signal-registry.md | Implement signal registry and SignalDefinition framework | S | 1 |
| 09 | 09-scoring-engine.md | Implement scoring aggregation, verdict bands, aggregate confidence | S | 1 |
| 10 | 10-github-client.md | Implement octokit client factory with throttling, retry, request budget | M | 2 |
| 11 | 11-pr-fetch-normalize.md | Implement PR fetcher/normalizer with size caps and truncation records | M | 2 |
| 12 | 12-issue-fetch-normalize.md | Implement issue fetcher/normalizer | S | 2 |
| 13 | 13-author-context-fetch.md | Implement author context fetcher (profile, history, burst counts) | M | 2 |
| 14 | 14-bulk-target-enumeration.md | Implement bulk open-PR/issue enumeration with filters and pagination | M | 2 |
| 15 | 15-fixture-corpus.md | Build synthetic slop/legit fixture corpus and corpus loader | M | 2 |
| 16 | 16-text-signals-phrases-filler-links.md | Implement text signals: ai-stock-phrases, filler-ratio, link-spam | M | 3 |
| 17 | 17-text-signals-structure-template.md | Implement text signals: structure-formalism, template-noncompliance, checklist-all-checked | L | 3 |
| 18 | 18-metadata-signals.md | Implement metadata signals: account-age, author-history, burst-activity, profile-emptiness | M | 3 |
| 19 | 19-diff-signals.md | Implement diff signals: doc-only-cosmetic, body-diff-mismatch, generated-comment-density, scattershot-files | L | 3 |
| 20 | 20-duplication-signal.md | Implement dup.near-duplicate-in-scan (MinHash over sibling digests) | M | 3 |
| 21 | 21-scan-orchestrator.md | Implement single-target scan orchestrator producing ScanReport | M | 4 |
| 22 | 22-bulk-scan-orchestrator.md | Implement bulk scan orchestrator producing RepoScanReport | M | 4 |
| 23 | 23-signal-calibration.md | Build calibration harness and finalize default weights against corpus | M | 4 |
| 24 | 24-llm-provider-interface.md | Implement LlmProvider interface, registry, and output normalization | S | 5 |
| 25 | 25-openai-compatible-adapter.md | Implement openai-compatible provider adapter | M | 5 |
| 26 | 26-llm-judge-orchestration.md | Implement LLM judge orchestration: prompt envelope, validation, cache, skip semantics | L | 5 |
| 27 | 27-llm-gray-band-cost-controls.md | Implement gray-band mode and bulk LLM budget controls | S | 5 |
| 28 | 28-json-report-renderer.md | Implement JSON renderer, stable serialization, published JSON Schema | S | 6 |
| 29 | 29-markdown-report-renderer.md | Implement Markdown renderer with binding wording and escaping rules | M | 6 |
| 30 | 30-terminal-report-renderer.md | Implement terminal table renderer with color handling | S | 6 |
| 31 | 31-cli-framework.md | Implement CLI entry, global flags, config resolution, exit-code mapping | M | 7 |
| 32 | 32-cli-scan-single.md | Implement `slopwatch scan pr` and `scan issue` commands | M | 7 |
| 33 | 33-cli-scan-repo.md | Implement `slopwatch scan repo` bulk command | M | 7 |
| 34 | 34-action-definition-bundling.md | Add action.yml and bundled action entry with dist-check enforcement | M | 8 |
| 35 | 35-action-event-handling.md | Implement Action event-to-target resolution and input mapping | M | 8 |
| 36 | 36-action-summary-outputs.md | Implement Action job summary, outputs, report file, fail-above | S | 8 |
| 37 | 37-action-selftest-workflow.md | Add scheduled self-test (dogfood) workflow | S | 8 |
| 38 | 38-security-policy-docs.md | Write SECURITY.md with threat model and residual risks | S | 9 |
| 39 | 39-repo-ci-hardening.md | Harden repo: Dependabot, CodeQL, pinning audit, settings checklist | S | 9 |
| 40 | 40-release-pipeline.md | Implement release workflow: npm trusted publishing, provenance, major tag | M | 9 |
| 41 | 41-readme-user-docs.md | Write README and user docs (quickstart, config reference, FAQ) | M | 9 |
| 42 | 42-community-files.md | Add CONTRIBUTING, CODE_OF_CONDUCT, issue/PR templates | S | 9 |
| 43 | 43-llm-provider-conformance-suite.md | Build provider conformance test suite for LlmProvider implementations | M | 10 |
| 44 | 44-anthropic-native-adapter.md | Implement native Anthropic Messages API adapter | M | 10 |
| 45 | 45-gemini-native-adapter.md | Implement native Google Gemini adapter | M | 10 |

Size legend: S ≈ half-day, M ≈ one focused day, L ≈ split-risk watch (still one unit,
but the issue text pre-slices internal steps).

## 3. Dependency table

`→` reads "depends on". Only direct dependencies listed; waves imply the rest.

| Issue | Depends on |
|---|---|
| 01 | — |
| 02 | 01 |
| 03 | 01, 02 |
| 04 | 01, 02, 03 |
| 05 | 01, 03 |
| 06 | 01, 03 |
| 07 | 05 |
| 08 | 05, 06, 07 |
| 09 | 05, 07, 08 |
| 10 | 01, 03, 07 |
| 11 | 05, 10 |
| 12 | 05, 10, 11 |
| 13 | 05, 10 |
| 14 | 05, 10 |
| 15 | 03, 05 |
| 16 | 06, 08, 15 |
| 17 | 06, 08, 10, 11, 15 |
| 18 | 08, 13, 15 |
| 19 | 06, 08, 11, 15, 17 |
| 20 | 08, 14, 15 |
| 21 | 07, 09, 11, 12, 13, 16–19 |
| 22 | 14, 20, 21 |
| 23 | 15, 16–20, 09 |
| 24 | 07, 08 |
| 25 | 24 |
| 26 | 06, 21, 24, 25 |
| 27 | 22, 26 |
| 28 | 05, 21 |
| 29 | 06, 21, 22 |
| 30 | 21, 22 |
| 31 | 07, 16–20, 26, 28–30 |
| 32 | 21, 31 |
| 33 | 22, 31 |
| 34 | 01, 04 |
| 35 | 07, 10, 21, 34 |
| 36 | 28, 29, 35 |
| 37 | 36 |
| 38 | 39, 40 (claims must reference live guardrails) |
| 39 | 04 |
| 40 | 34, 39 |
| 41 | 32, 33, 36 |
| 42 | 38 (SECURITY.md link target) |
| 43 | 24, 25, 26 |
| 44, 45 | 43 |

## 4. Implementation waves

| Wave | Issues | Theme | Parallelizable? |
|---|---|---|---|
| 0 | 01–04 | Foundation | sequential: 01 → 02 → 03 → 04 |
| 1 | 05–09 | Domain, config, plumbing | 05 → 06/07 parallel → 08 → 09 |
| 2 | 10–15 | GitHub input layer + corpus | 11–15 parallel after 10 (15 anytime after 05) |
| 3 | 16–20 | Heuristic signals | 16/17/18/20 parallel; 19 after 17 (`util/paths.ts`) |
| 4 | 21–23 | Orchestration + calibration | 21 → 22, 23 |
| 5 | 24–27 | LLM layer | 24 → 25 → 26 → 27 |
| 6 | 28–30 | Renderers | fully parallel |
| 7 | 31–33 | CLI | 31 → 32/33 parallel |
| 8 | 34–37 | Action | 34 → 35 → 36 → 37 |
| 9 | 38–42 | Security, release, docs | order: 39 → 40 → 38 → 42; 41 after 36 anytime |
| 10 | 43–45 | Post-v1: multi-provider goal | 43 → 44/45 parallel |

## 5. Coverage table (DESIGN.md → issues)

| DESIGN.md section | Covered by |
|---|---|
| §4.2 layout, §4.3 toolchain | 01, 02, 03 |
| §5 trust boundaries | enforced across 06, 10, 26, 34–36, 38 |
| §6 domain model | 05 |
| §7.1–7.2 client/auth/endpoints | 10 |
| §7.3–7.4 PR caps/normalization | 11 |
| §7.5 issue normalization | 12 |
| §7.2/7.6 author context, degradation | 13 |
| §7.2 bulk enumeration | 14 |
| §8.1 framework | 08 |
| §8.2 catalog defaults | 08 (registration), 23 (final weights) |
| §8.3 text signals | 16, 17 |
| §8.3 metadata signals | 18 |
| §8.3 diff signals | 19 |
| §8.4 duplication | 20 |
| §8.5 contributor contract | 42 |
| §9 scoring | 09, 23 |
| §10.1 provider interface | 24 |
| §10.2 openai-compatible | 25 |
| §10.3 orchestration | 26 |
| §10.4 gray-band/cost | 27 |
| §10.5 prompt/injection | 26 |
| §11 configuration | 07 (+35 input mapping) |
| §12 CLI | 31, 32, 33 |
| §13 Action | 34, 35, 36, 37 |
| §14.1 JSON | 28 |
| §14.2–14.3 markdown/wording | 29 |
| §14.5 terminal | 30 |
| §14.4 sanitizer | 06 |
| §15 security model | 38 (doc), 39 (repo hardening), enforced in 06/26/29/34 |
| §16 degradation matrix | 10, 21, 22, 31 |
| §17 testing strategy | 03, 15, 23, 37 + per-issue Validation sections |
| §18 release engineering | 34 (dist-check), 40 |
| §19 docs/community | 38, 41, 42 |
| §2.3 post-v1 provider goal | 43, 44, 45 |

Every DESIGN.md behavior maps to at least one issue; anything discovered unmapped
during implementation is a planning bug → add an issue here first.

## 6. Product-wide validation strategy

1. **Per-issue gates**: every issue file carries Acceptance Criteria + a Validation
   section with exact commands (`npm test`, targeted vitest filters); no issue closes
   without them passing in CI.
2. **Corpus calibration gate** (issue 23, then permanent in CI): heuristics-only on the
   committed corpus must satisfy mean(slop) − mean(legit) ≥ 30; zero legit fixtures ≥
   `likely`; ≥70% slop fixtures ≥ `likely` (DESIGN §17).
3. **Contract tests**: report JSON schema self-check (28); CLI exit-code table (31–33);
   Action event table (35).
4. **Security regression tests**: sanitizer injection corpus (06), prompt-envelope
   property tests (26), zero-write-API assertion — test fails if any non-GET request is
   issued (10).
5. **End-to-end**: self-test workflow (37) scans a pinned historical PR of this repo on
   schedule; release workflow (40) publishes only after full CI on the tag.
6. **Dogfooding**: once 34–36 land, this repository runs slopwatch on its own PRs/issues.

## 7. Deferred v2 items (not issues yet)

Write actions behind a privileged-workflow design; hosted GitHub App; GitLab/GHES;
Marketplace listing; persistent caching; cross-repo reputation; npm unscoped-name
dispute follow-through (research 03 §2-D); report history/trend UI.

## 8. Known unknowns (may spawn issues during implementation)

| Unknown | Trigger to resolve | Likely impact |
|---|---|---|
| Action runtime tier `node20` vs `node24` | verify runner support during issue 34 | one-line action.yml change |
| npm org `slopwatch` availability | owner attempts creation before issue 40 completes | fallback name per ADR-006 |
| GitHub Search API quota for burst signal under bulk scans | measured during issue 13/22 | may demote burst-activity to opt-in |
| Calibration corpus separability (are thresholds achievable?) | issue 23 harness results | weight table update in DESIGN §8.2 |
| `response_format` support variance across OpenAI-compatible servers | issue 25 testing | fallback path already specified (§10.2) |
| Octokit throttling plugin behavior under unauthenticated CLI use | issue 10 tests | may hard-require token for bulk (already the spec) |
