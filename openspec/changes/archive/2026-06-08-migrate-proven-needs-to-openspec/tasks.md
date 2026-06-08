## 1. Initialize OpenSpec

- [x] 1.1 Run OpenSpec initialization for Codex and OpenCode.
- [x] 1.2 Keep generated OpenSpec Codex skills under `.codex/skills/`.
- [x] 1.3 Keep generated OpenSpec OpenCode skills under `.opencode/skills/`.

## 2. Replace Legacy Workflow Guidance

- [x] 2.1 Replace proven-needs instructions in `AGENTS.md`.
- [x] 2.2 Replace OpenCode `proven-needs` and `needs-*` skill permissions.
- [x] 2.3 Remove legacy OpenCode skill directories.

## 3. Convert Documentation Artifacts

- [x] 3.1 Convert worktree-management requirements into `openspec/specs/worktree-management/spec.md`.
- [x] 3.2 Add OpenSpec migration proposal, delta spec, design, and tasks.
- [x] 3.3 Update architecture references to OpenSpec while preserving ADR context.
- [x] 3.4 Remove converted legacy feature package files from `docs/features/worktree-management/`.

## 4. Validate

- [x] 4.1 Run `openspec validate --all --strict`.
- [x] 4.2 Run `go test ./...` to verify the documentation migration did not require Go behavior changes.
