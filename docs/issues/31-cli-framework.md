# Issue 31: CLI framework and entry

## Title

Implement CLI entry, global flags, config resolution, exit-code mapping

## Summary

Implement `src/cli/index.ts` with commander: program setup, the §12.2 global-flag
surface, environment/config resolution, format auto-detection, and the typed-error →
exit-code mapping of §12.4 — everything the three scan commands (32/33) plug into.

## Context

The CLI is a thin shell: core does the work, this layer maps flags and errors. The
exit-code table is a public CI contract.

## Scope

- `src/cli/index.ts`, `src/cli/context.ts` (flag→deps assembly), tests (execa-level)
- `commander` runtime dependency

## Detailed Requirements

1. Program: name `slopwatch`, version `__VERSION__`, subcommand group `scan`. This
   issue registers **no** public scan subcommands (32/33 add `pr|issue|repo`; until
   then `slopwatch scan pr` is a commander unknown-command usage error → exit 2, which
   matches §12.4). For end-to-end exit-code testing this issue adds one **hidden**
   command `scan _simulate --case <ok|threshold|config-error|not-found|network>`
   (excluded from help via commander `hidden: true`) that throws/returns the
   corresponding typed outcome through the real top-level handler.
2. Global flags exactly per §12.2 table (names, defaults). Implementation notes:
   - format default: `process.stdout.isTTY ? 'table' : 'json'`
   - color: `--no-color` OR `env.NO_COLOR` OR `!isTTY` → false
   - `--token-env NAME`: read `process.env[NAME]`; default `GITHUB_TOKEN`; value never printed
   - `--fail-above` parsed int 0–100 (else usage error, exit 2)
3. `buildCliContext(flags): { deps: ScanDeps, output: OutputOptions }` — assembles
   config via `loadConfig` (07) with flag overrides (`--llm`/`--no-llm` →
   `llm.enabled`; `--llm` without a resolvable `llm.model` → ConfigError per §12.2),
   client via `createGithubClient` (10), registry with all built-in signals +
   deferred llm.judge registered (registration module `src/core/signals/index.ts`
   created here if not already — single place that imports 16–20/26).
   **LLM fail-fast validation** (DESIGN §16): when `llm.enabled` is true after
   overrides, `getLlmProvider(config.llm.provider)` and
   `resolveApiKey(config.llm, process.env)` are called once here — either failing →
   ConfigError, exit 2, before any network scan work.
4. Error mapping (top-level catch): `ConfigError`/commander usage → 2;
   `TargetNotFoundError`, `RateLimitedError`, `WrongTargetTypeError`, network, and any
   unexpected exception → 3 (`LlmProviderError` never escapes the judge by design —
   DESIGN §10.3; if it ever reaches top level it falls in the unexpected bucket);
   threshold exceedance → 1 (set by commands); success → 0. Human-readable message to
   stderr (`slopwatch: <message>`). `--verbose` prints the error name + message chain
   (`cause` messages) each passed through `sanitizeExcerpt` — **never** `error.stack`
   and never raw octokit error objects (DESIGN §12.2 verbose row, §16 logging rule).
5. Logging util `src/cli/log.ts`: info/warn/error to **stderr**, silenced by `--quiet`
   except errors (§12.5).
6. Tests: `--help`/`--version` snapshots (hidden command absent from help);
   unauthenticated warning text when no token env (spawn via execa with scrubbed env);
   exit-code mapping table driven end-to-end through `scan _simulate` via execa
   (cases: ok→0, threshold→1, config-error→2, not-found→3, network→3); unknown
   subcommand (`scan pr` pre-32) → exit 2; format auto-detect resolver unit-tested
   directly (no pty).

## Acceptance Criteria

- [ ] `slopwatch --help` lists all §12.2 flags with the documented defaults (incl. `--verbose`)
- [ ] Exit codes via `scan _simulate` execa runs: ok→0, threshold→1, config-error→2,
      not-found→3, network→3; unknown subcommand→2
- [ ] Logs go to stderr only; `_simulate ok` stdout is empty (report-on-stdout contract
      is validated with real scans in issues 32/33)
- [ ] `--verbose` error output contains no `at ` stack frames and no token value (test
      with a simulated error carrying a fake token in its cause)
- [ ] Token value never appears in stdout/stderr in any tested path
- [ ] `--llm` without model exits 2 with message naming `llm.model`
- [ ] `--llm` with unknown provider id or unset key env exits 2 before any GitHub
      request (MockAgent asserts zero requests)

## Validation

```bash
npm test -- cli/framework
node dist/cli.js --help
```

## Dependencies

- Blocked by: docs/issues/07, 28, 29, 30 (and core registration modules 16–20, 26)

## Non-goals

- Actual scan command logic (32/33); shell completions; interactive prompts.

## Design References

- DESIGN.md §12.1, §12.2, §12.4, §12.5, §16
