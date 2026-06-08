<!-- openspec:start -->
## Development Workflow
This project uses OpenSpec for spec-driven development.

Current behavioral specifications live in `openspec/specs/`. Proposed or in-flight
work lives in `openspec/changes/` with `proposal.md`, delta specs, `design.md`,
and `tasks.md`.

Use the OpenSpec Codex/OpenCode skills or CLI workflow for changes:

1. Create or continue a change under `openspec/changes/`.
2. Keep requirement deltas in `openspec/changes/<change>/specs/`.
3. Preserve architectural context in `docs/architecture.adoc` and decisions in
   `docs/adrs/`.
4. Validate before handoff with `openspec validate --all --strict`.
<!-- openspec:end -->
