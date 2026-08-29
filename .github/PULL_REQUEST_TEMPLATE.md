## Summary

Briefly describe the change and what issue it closes.

Fixes #

## Test evidence

- [ ] `npm run lint` passes
- [ ] `npm run typecheck` passes
- [ ] `npm run test` passes
- [ ] `npm run build` passes
- [ ] `npm run dist-check` passes (if `dist/` or action bundle changed)
- [ ] `npm run schemas` passes and generated schemas are committed (if schema changed)
- [ ] I have verified the change locally against a representative fixture or test case

## Regeneration checklist

Check the items that apply to this PR:

- [ ] `dist/` is rebuilt and matches source (`npm run build && git diff --exit-code dist/`)
- [ ] JSON schemas are regenerated and committed (`npm run schemas`)
- [ ] Config docs are regenerated and committed (`npm run docs:config`) if `src/core/config/schema.ts` changed
- [ ] No new runtime dependencies added (or a design-doc update is included)

## Notes

Any additional context for reviewers.
