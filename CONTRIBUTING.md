# Contributing to slopwatch

Thanks for helping make slopwatch a useful triage aid for OSS maintainers.

## Development setup

```bash
npm ci
npm run lint
npm run typecheck
npm run test
npm run build
```

All commands must pass before a PR is ready for review.

## Project map

- `src/core/types.ts` — domain models and zod mirror schemas.
- `src/core/scan.ts` — single-target and bulk scan orchestrator.
- `src/core/config/` — configuration schema, discovery, and precedence rules.
- `src/core/github/` — GitHub REST API client, fetchers for PRs, issues, authors, and target lists.
- `src/core/signals/` — deterministic heuristic signal implementations and registry.
- `src/core/scoring/` — score aggregation, verdict bands, and confidence.
- `src/core/llm/` — provider-agnostic LLM judge interface, OpenAI-compatible adapter, and prompt envelope.
- `src/core/report/` — JSON, Markdown, terminal renderers and excerpt sanitizer.
- `src/core/util/` — text, limit, and redaction helpers.
- `src/cli/` — command-line entry and scan commands.
- `src/action/` — GitHub Action entry, input mapping, summary, and outputs.
- `test/` — unit, integration, and fixture-based tests.

## Signal contract

New signal = one file exporting a `SignalDefinition`, registered in `registry.ts`,
plus: catalog table row in this file, a per-signal spec (including score map and
false-positive notes) in §8.3, fixture-corpus cases exercising 0/mid/high scores, and
unit tests.

## Pull request expectations

- Keep PRs small and focused on one concern.
- All tests, lint, and type checks must be green.
- Do not add new runtime dependencies without a design-doc update; the runtime dependency list is closed (DESIGN §4.3).
- Link the issue your PR closes (`Fixes #123`).
- If you used AI assistance, disclose it honestly. Assisted contributions are welcome; mass-produced or unreviewed contributions are not.

## Code of conduct

This project follows the [Contributor Covenant Code of Conduct](./CODE_OF_CONDUCT.md).
