# Repository settings checklist

These settings are **owner-applied** and cannot be changed by agent PRs. Apply them before the first release.

## Security

- [ ] **Private vulnerability reporting** enabled (`Settings → Security → Private vulnerability reporting`).
  - Rationale: SECURITY.md links to this channel for responsible disclosure.
- [ ] **Secret scanning** enabled (`Settings → Security → Secret scanning`).
- [ ] **Push protection** enabled (`Settings → Security → Push protection`).
  - Rationale: Detects accidental secret commits before they reach the default branch.
- [ ] **Default Actions workflow token permissions** set to read-only (`Settings → Actions → General → Workflow permissions`).
  - Rationale: Least privilege for all workflows; individual workflows escalate only the permissions they need.

## Tag rules

- [ ] **Release tags are immutable** — rule `v[0-9]+.[0-9]+.[0-9]+`:
  - No update, no delete for anyone (including workflows).
  - Creation remains allowed for repo admins so the owner can push a release tag.
  - Rationale: Prevents supply-chain tampering with already-published release tags.
- [ ] **Floating major tag is release-workflow only** — rule `v[0-9]+`:
  - Update permitted only for the actor that runs the release workflow.
  - Rationale: Allows the sanctioned major-tag move described in DESIGN §18.1 while blocking everyone else.

## Branch protection

- [ ] **Branch protection on `main`** is active (ruleset or legacy protection).
  - Rationale: Already the repo policy; verify it remains enabled.
