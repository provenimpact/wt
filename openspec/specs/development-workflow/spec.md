# Development Workflow Specification

## Purpose

This repository uses OpenSpec artifacts as the source of truth for current
behavior, proposed changes, workflow skills, and validation expectations.

## Requirements

### Requirement: OpenSpec is the development workflow source of truth
The repository SHALL use OpenSpec artifacts as the source of truth for current behavior and proposed changes.

#### Scenario: Current behavior is needed
- **WHEN** an agent needs current behavior requirements
- **THEN** it reads `openspec/specs/`

#### Scenario: New work is proposed
- **WHEN** an agent starts new non-trivial work
- **THEN** it creates or continues an OpenSpec change under `openspec/changes/`

### Requirement: Codex and OpenCode use OpenSpec tooling
The repository SHALL provide OpenSpec workflow skills for Codex and OpenCode.

#### Scenario: Codex workflow skills are inspected
- **WHEN** the repository is initialized for Codex
- **THEN** `.codex/skills/` contains OpenSpec workflow skills

#### Scenario: OpenCode workflow skills are inspected
- **WHEN** the repository is initialized for OpenCode
- **THEN** `.opencode/skills/` contains OpenSpec workflow skills

### Requirement: Legacy proven-needs workflow is retired from active guidance
The repository SHALL retire proven-needs from active agent instructions and OpenCode skill permissions.

#### Scenario: Agent instructions are read
- **WHEN** an agent reads `AGENTS.md`
- **THEN** it receives OpenSpec workflow guidance instead of proven-needs instructions

#### Scenario: OpenCode permissions are read
- **WHEN** OpenCode reads `opencode.json`
- **THEN** only OpenSpec workflow skills are allowed

### Requirement: Architecture and ADR context is preserved
The repository SHALL preserve architecture and ADR context during the workflow migration.

#### Scenario: Architecture context is needed
- **WHEN** an agent needs implementation architecture context
- **THEN** `docs/architecture.adoc` remains available
- **AND** it points to OpenSpec as the current behavior source

#### Scenario: Decision context is needed
- **WHEN** an agent needs technology decision context
- **THEN** the accepted ADRs remain available under `docs/adrs/`

### Requirement: CLI behavior is unchanged by workflow migration
The repository SHALL keep Go CLI behavior unchanged during the OpenSpec workflow migration.

#### Scenario: Migration is validated
- **WHEN** the workflow migration is complete
- **THEN** OpenSpec validation passes
- **AND** the Go test suite passes without requiring behavior changes
