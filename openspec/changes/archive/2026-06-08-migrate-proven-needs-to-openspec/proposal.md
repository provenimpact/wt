## Why

The repository still instructed agents and OpenCode to use the legacy
proven-needs workflow even though the target workflow is OpenSpec. Migrating the
documentation source of truth avoids split guidance and lets Codex and OpenCode
validate future changes with the OpenSpec CLI.

## What Changes

- Replace project agent instructions with OpenSpec workflow guidance.
- Replace OpenCode skill permissions and installed skill files with OpenSpec
  Codex/OpenCode skills.
- Convert the worktree-management feature package into a current OpenSpec
  capability spec.
- Preserve architecture and ADR context while updating architecture references
  from the legacy feature package to OpenSpec artifacts.
- Keep Go CLI behavior unchanged; this is a documentation and workflow
  migration.

## Capabilities

### New Capabilities
- `development-workflow`: OpenSpec-based project workflow and validation rules.

### Modified Capabilities
- `worktree-management`: Existing behavior is imported into
  `openspec/specs/worktree-management/spec.md` without requirement changes.

## Impact

Affected files are documentation, OpenSpec artifacts, Codex/OpenCode workflow
files, and OpenCode permissions. Go source files and runtime CLI behavior are
out of scope.
