# Issue 07: Config schema and loader

## Title

Implement config schema, discovery, precedence, validation

## Summary

Implement the full configuration system of DESIGN.md §11: zod schema with built-in
defaults, YAML file discovery, precedence merging, and path-accurate error reporting.

## Context

Config is trusted input (B2) but must fail closed on malformed data; exit-code 2
semantics (§12.4) start here. The Action reuses this module with an API-fetched file
body (issue 35), so loading from a string must be first-class.

## Scope

- `src/core/config/schema.ts` (zod), `src/core/config/load.ts`
- `yaml` runtime dependency
- Unit tests (valid/invalid matrices, precedence)

## Detailed Requirements

1. `schema.ts`: zod schema exactly matching DESIGN §11.2 (keys, defaults, types),
   `strict()` at every object level **except** `signals.<id>.options`, which is
   `z.record(z.unknown()).optional()` — options are intentionally free-form here and
   validated later by each signal's own options schema at registry setup (DESIGN §11.2).
   Signal override map keys validated against a `knownSignalIds: readonly string[]`
   parameter (injected, so the config package does not import signal implementations);
   unknown id → issue-listing error. Thresholds refinement:
   `0 < uncertain < likely < veryLikely <= 100`. `llm.model` refinement: non-empty when
   `llm.enabled === true`. Export `ResolvedConfig` (all defaults applied) and `defaultConfig`.
2. `load.ts` exports:
   - `parseConfig(source: string, origin: string, knownSignalIds): ResolvedConfig` —
     YAML 1.2 parse (`yaml` package), size guard `Buffer.byteLength(source, 'utf8') <= 65536`
     (bytes, not chars — multibyte YAML must not bypass the cap), zod parse; errors
     throw `ConfigError` with message `config error at <dot.path>: <detail> (<origin>)`
   - `discoverConfigPath(cwd, explicitPath?): string | null` — order per DESIGN §11.2:
     explicit → `$SLOPWATCH_CONFIG` → `.github/slopwatch.yml` → `slopwatch.yml`.
     **Fail-closed rule**: when `explicitPath` or `$SLOPWATCH_CONFIG` is set but the
     file does not exist → `ConfigError` (the operator named a config; silently
     defaulting would mask it). Only discovery-location misses fall through to defaults.
   - `loadConfig({ cwd, explicitPath?, overrides?, knownSignalIds }): ResolvedConfig` —
     parse file (or defaults when discovery finds none), deep-merge programmatic
     `overrides` (deep partial, used by CLI flags/Action inputs) with overrides winning,
     then **re-run the full schema parse on the merged object** so overrides cannot
     bypass threshold ordering, strict keys, signal-id, or `llm.model` validation
3. `ConfigError` class carries `exitCode = 2`.
4. Tests: default load (no file) equals `defaultConfig`; each invalid case from AC;
   precedence (file sets weight 5, override sets 9 → 9); invalid override rejected
   post-merge (override sets `thresholds.likely: 10` under default uncertain 25 → error);
   `$SLOPWATCH_CONFIG` honored; `$SLOPWATCH_CONFIG` pointing to a missing file → error;
   65 537-byte config rejected (multibyte content measured in bytes);
   `signals.<id>.options` with arbitrary keys accepted at this layer.

## Acceptance Criteria

- [ ] Valid example from DESIGN §11.2 parses to expected `ResolvedConfig`
- [ ] Rejections with path-accurate messages for: unknown top-level key, unknown signal id,
      `thresholds: {likely: 20, uncertain: 30}`, `llm.enabled: true` with empty model,
      non-integer weight, config > 64 KiB (byte-measured)
- [ ] Post-merge re-validation rejects invalid overrides (test present)
- [ ] `loadConfig` never touches the network; discovery miss → defaults; explicit
      path/env miss → `ConfigError`
- [ ] `yaml` and `zod` are the only runtime deps used

## Validation

```bash
npm test -- config
```

## Dependencies

- Blocked by: docs/issues/05

## Non-goals

- CLI flag parsing (issue 31), Action input mapping (issue 35), default-branch config
  fetch (issue 35 uses issue 10's client + `parseConfig`).

## Design References

- DESIGN.md §11 (all), §12.4 (exit 2), §5 (B2)
