## Context

The repository previously used a proven-needs workflow with feature artifacts in
`docs/features/worktree-management/`, active agent instructions in `AGENTS.md`,
and OpenCode permissions for `proven-needs` and `needs-*` skills. OpenSpec 1.4.1
is installed and supports Codex and OpenCode initialization.

The Go CLI implementation is already built and tested. This migration changes
documentation workflow artifacts only.

## Goals / Non-Goals

**Goals:**

- Make OpenSpec the active workflow for future development.
- Initialize Codex and OpenCode OpenSpec skills.
- Convert worktree-management behavior into a valid OpenSpec current spec.
- Preserve architecture and ADR context that explains the Go, Cobra, Bubbletea,
  and git CLI decisions.
- Validate with `openspec validate --all --strict`.

**Non-Goals:**

- Change `wt` command behavior, flags, output conventions, or git operations.
- Rewrite historical state logs.
- Replace accepted ADRs with OpenSpec documents.

## Decisions

### Use one canonical worktree-management capability spec

The old proven-needs package split stories, requirements, design, and tasks.
OpenSpec current behavior is represented as
`openspec/specs/worktree-management/spec.md`. Requirements are grouped by the
12 original user stories, with scenarios covering the legacy WT requirement IDs.

Alternative considered: port all 51 legacy WT requirements as separate OpenSpec
requirements. That would preserve IDs one-to-one, but it would produce a noisy
spec and would not match the scenario-oriented OpenSpec style as well.

### Keep architecture and ADRs under docs

`docs/architecture.adoc` and `docs/adrs/` remain useful long-lived context. The
architecture document now points at OpenSpec specs and the migration change
instead of the old feature package. Accepted ADR files are unchanged.

Alternative considered: moving ADRs into OpenSpec. OpenSpec specs are better for
behavioral requirements and change deltas; ADRs are already stable
architecture records.

### Retire old OpenCode skills

The OpenSpec initializer adds OpenSpec skills but may also generate command
shortcuts. The migration keeps only the generated OpenSpec skill directories,
removes the proven-needs and `needs-*` OpenCode skill directories, and replaces
the OpenCode skill allow-list with the generated OpenSpec skill names.

Alternative considered: keeping old skills installed but not permitted. That
would leave stale workflow material in the repository and increase the chance of
future agents following the wrong process.

Alternative considered: keeping generated OpenCode command shortcuts. They are
not needed for this repository's active workflow, so they are omitted to keep the
OpenCode configuration limited to skills.

## Risks / Trade-offs

- Loss of one-to-one legacy WT requirement headings: legacy WT IDs are kept in
  source annotations so traceability remains available.
- Historical state-log entries still mention proven-needs: they are retained as
  history, not active workflow guidance.
- Git metadata for this worktree may be unavailable: validation relies on
  filesystem inspection, OpenSpec validation, and Go tests rather than Git diff.

## Migration Plan

1. Run `openspec init --tools codex,opencode --force .`.
2. Replace `AGENTS.md` with OpenSpec workflow guidance.
3. Replace OpenCode skill permissions with OpenSpec skill permissions.
4. Remove legacy OpenCode skill directories.
5. Add `openspec/specs/worktree-management/spec.md`.
6. Add this migration change with proposal, delta spec, design, and tasks.
7. Update architecture references to point at OpenSpec artifacts.
8. Remove the converted `docs/features/worktree-management/` package.
9. Validate with `openspec validate --all --strict` and `go test ./...`.

## Open Questions

None.
