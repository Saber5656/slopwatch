# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities via [GitHub private vulnerability reporting](https://github.com/Saber5656/slopwatch/security/advisories). This channel is private and reaches the maintainers directly.

We do not operate a bug bounty program. Expect a confirmation within 5 business days and a triage update as the issue progresses.

## Supported versions

We support only the latest minor release of the current major version. Security fixes are applied to `main` and released as a new patch/minor version.

| Version | Support status |
|---|---|
| `main` / latest `v1.x` release | Supported |
| older major/minor versions | Not supported |

## Security design properties

slopwatch is built to be safe to run against untrusted public contributions. The key properties are:

- **Read-only GitHub access**: The tool only calls read endpoints of the GitHub REST API. It never opens issues, comments, labels, closes, or blocks anything.
- **No code checkout or execution**: Analysis is performed on metadata, bodies, file lists, and patch text returned by the API. Contributor code is never cloned, checked out, or run.
- **Report-only**: Outputs are reports (JSON, Markdown, terminal, Action outputs/job summary). The maintainer remains the decision maker.
- **Opt-in LLM judge with prompt-injection containment**: The LLM judge is disabled by default. When enabled, inputs are wrapped in a prompt envelope with a nonce, the system prompt treats data as data-not-instructions, output is strictly validated, and the LLM contributes only a bounded weight to the final score.
- **No telemetry**: slopwatch does not collect usage data, crash reports, or telemetry of any kind.

For the detailed threat model, see [`docs/security/threat-model.md`](./docs/security/threat-model.md).

## Key and credential handling

- GitHub tokens and LLM API keys are read **only from environment variables** (`GITHUB_TOKEN`, `SLOPWATCH_LLM_API_KEY` by default). They are never read from config files, logs, or reports.
- In the GitHub Action, secrets are registered with `core.setSecret` so GitHub masks them in job logs.
- Report output runs through a redaction pass that removes secret-shaped strings (API keys, bearer tokens, AWS access keys) before rendering.
