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

1. Program: name `slopwatch`, version `__VERSION__`, subcommand group `scan` with
   `pr|issue|repo` registered by issues 32/33 (this issue lands the wiring points +
   a hidden `scan noop` used only by tests… **no** — instead: this issue ships with
   stub subcommands that print "not implemented" and exit 3; issues 32/33 replace them).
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
   `TargetNotFoundError`, `RateLimitedError`, `WrongTargetTypeError`, `LlmProviderError`
   escaping to top, network → 3; threshold exceedance → 1 (set by commands); success → 0.
   Human-readable message to stderr (`slopwatch: <message>`), never a stack trace unless
   `--verbose`.
5. Logging util `src/cli/log.ts`: info/warn/error to **stderr**, silenced by `--quiet`
   except errors (§12.5).
6. Tests: `--help`/`--version` snapshots; unauthenticated warning text when no token
   env (spawn via execa with scrubbed env); exit-code mapping table via thrown-error
   simulation; format auto-detect (pipe vs pty — pty via `node-pty`? **no**: unit-test
   the resolver function directly instead of a real pty).

## Acceptance Criteria

- [ ] `slopwatch --help` lists all §12.2 flags with the documented defaults
- [ ] Exit codes: config error→2, not-found→3, threshold→1, ok→0 (execa integration tests)
- [ ] Report on stdout, logs on stderr (piped-run assertion: stdout parses as JSON with logs present on stderr)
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
