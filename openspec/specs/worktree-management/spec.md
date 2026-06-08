# Worktree Management Specification

## Purpose

The `wt` CLI helps developers create, inspect, remove, and switch between git
worktrees using predictable sibling directories, interactive terminal selectors,
shell integration, and context-aware completion. This specification preserves
the behavior previously documented in the proven-needs worktree-management
feature package.

## Requirements

### Requirement: Interactive worktree selection
The `wt` CLI SHALL provide an interactive fuzzy-search selector for existing linked worktrees when invoked without a subcommand.

Source: US-001; legacy requirements WT-001 through WT-005.

#### Scenario: Selector lists existing worktrees
- **WHEN** the user runs `wt` with no arguments in a repository with linked worktrees
- **THEN** an interactive fuzzy-search selector is displayed
- **AND** each entry includes the branch name and a relative path

#### Scenario: Selected worktree emits directory-change instruction
- **WHEN** the user selects a worktree in the interactive selector
- **THEN** the command outputs a directory-change instruction for the selected worktree directory

#### Scenario: No linked worktrees are available
- **WHEN** the user runs `wt` with no arguments in a repository without linked worktrees
- **THEN** the command displays a message indicating no worktrees are available
- **AND** the message suggests creating one

#### Scenario: Selector cancellation is silent
- **WHEN** the user cancels the selector
- **THEN** the command exits without producing output

### Requirement: Create worktrees
The `wt` CLI SHALL create git worktrees from branch names using the repository worktrees directory convention.

Source: US-002; legacy requirements WT-006 through WT-011.

#### Scenario: Create a worktree for a new branch
- **WHEN** the user runs `wt create <branch>` and no local or remote branch with that name exists
- **THEN** the system creates a new branch from the main worktree HEAD
- **AND** the system creates a worktree for that branch
- **AND** the command outputs the new worktree path

#### Scenario: Create a worktree for an existing branch
- **WHEN** the user runs `wt create <branch>` and that branch already exists
- **THEN** the system checks out the existing branch in a new worktree
- **AND** the command outputs the new worktree path

#### Scenario: Duplicate worktree is refused
- **WHEN** the user runs `wt create <branch>` for a branch that already has a worktree
- **THEN** the command displays an error
- **AND** no duplicate worktree is created

### Requirement: Remove worktrees
The `wt` CLI SHALL remove linked git worktrees by explicit name or by interactive selection.

Source: US-003; legacy requirements WT-012 through WT-017.

#### Scenario: Remove named worktree
- **WHEN** the user runs `wt remove <name>` for an existing linked worktree
- **THEN** the system removes the git worktree and its directory
- **AND** the command displays a confirmation message

#### Scenario: Select worktree to remove
- **WHEN** the user runs `wt remove` without a name argument
- **THEN** the command displays an interactive selector for choosing a worktree to remove

#### Scenario: Dirty worktree requires force
- **WHEN** the specified worktree has uncommitted changes and the user does not provide `--force`
- **THEN** the command warns the user
- **AND** the command refuses to remove the worktree

#### Scenario: Force removes dirty worktree
- **WHEN** the specified worktree has uncommitted changes and the user provides `--force`
- **THEN** the system removes the worktree

#### Scenario: Missing worktree removal reports not found
- **WHEN** the user runs `wt remove <name>` and the specified worktree does not exist
- **THEN** the command displays an error indicating the worktree was not found

### Requirement: List worktrees
The `wt` CLI SHALL list worktrees for the current repository with branch, path, and main-worktree status.

Source: US-004; legacy requirements WT-018 and WT-019.

#### Scenario: Multiple worktrees are listed
- **WHEN** the user runs `wt list` in a repository with multiple worktrees
- **THEN** the command displays all worktrees for the repository
- **AND** each entry includes branch name, path, and main worktree indicator

#### Scenario: No additional worktrees are listed
- **WHEN** the user runs `wt list` and only the main worktree exists
- **THEN** the command displays a message indicating no additional worktrees exist

### Requirement: Switch to worktrees
The `wt` CLI SHALL output directory-change instructions for existing worktrees selected by name.

Source: US-005; legacy requirements WT-020 and WT-021.

#### Scenario: Switch to named worktree
- **WHEN** the user runs `wt switch <name>` for an existing worktree
- **THEN** the command outputs a directory-change instruction targeting that worktree directory

#### Scenario: Switch target is missing
- **WHEN** the user runs `wt switch <name>` and no matching worktree exists
- **THEN** the command displays an error
- **AND** the command lists available worktrees

### Requirement: Show worktree status
The `wt` CLI SHALL summarize worktree status with branch names, clean or dirty state, remote divergence, and main-worktree status.

Source: US-006; legacy requirements WT-022 and WT-023.

#### Scenario: Status shows all worktrees
- **WHEN** the user runs `wt status` in a repository with multiple worktrees
- **THEN** the command displays a summary for each worktree
- **AND** each entry includes branch name, clean or dirty state, ahead and behind counts, and main worktree indicator

#### Scenario: Dirty worktree is marked
- **WHEN** any worktree has uncommitted changes
- **THEN** the status output marks that worktree as dirty

### Requirement: Use repository worktree directory convention
The `wt` CLI SHALL store linked worktrees in a predictable sibling directory and resolve repository context from any worktree.

Source: US-007; legacy requirements WT-007, WT-024, and WT-025.

#### Scenario: Worktree directory is a sibling of the main repository
- **WHEN** the system computes the worktree location for repository `<repository-name>`
- **THEN** it uses a directory named `<repository-name>-worktrees` located as a sibling to the main repository directory

#### Scenario: Command runs from a linked worktree
- **WHEN** the user invokes any `wt` command from inside an existing linked worktree
- **THEN** the system resolves the main repository
- **AND** the command operates on the worktrees for that repository

#### Scenario: First create makes worktrees directory
- **WHEN** the worktrees directory does not exist and the user creates a worktree
- **THEN** the system creates the worktrees directory automatically

### Requirement: Provide shell integration
The `wt` CLI SHALL provide shell integration that changes the user's shell directory when a worktree is selected or created.

Source: US-008; legacy requirements WT-026 through WT-028.

#### Scenario: Init outputs shell function
- **WHEN** the user runs `wt init <shell>` for a supported shell
- **THEN** the command outputs shell function code for that shell

#### Scenario: Bash Zsh and Fish are supported
- **WHEN** the user runs `wt init bash`, `wt init zsh`, or `wt init fish`
- **THEN** the command outputs valid shell-specific function code

#### Scenario: Shell wrapper changes directory
- **WHEN** the shell function receives a directory-change instruction from the `wt` binary
- **THEN** it changes the current shell directory to the target worktree path

### Requirement: Sanitize worktree directory names
The `wt` CLI SHALL sanitize branch names only when computing flat worktree directory names.

Source: US-009; legacy requirements WT-029 through WT-034.

#### Scenario: Unsafe branch characters become hyphens
- **WHEN** the system computes a directory name for a branch
- **THEN** every character outside `[a-zA-Z0-9-.]` is replaced with `-`

#### Scenario: Consecutive hyphens are collapsed
- **WHEN** sanitization produces consecutive `-` characters
- **THEN** the system collapses them into a single `-`

#### Scenario: Leading and trailing hyphens are trimmed
- **WHEN** sanitization produces a leading or trailing `-`
- **THEN** the system trims that `-` from the directory name

#### Scenario: Branch with slash gets flat directory
- **WHEN** the user runs `wt create fix/bug-123`
- **THEN** the system creates the worktree directory as `fix-bug-123` within the worktrees directory

#### Scenario: Git operations use original branch name
- **WHEN** the system creates or displays a worktree for branch `fix/bug-123`
- **THEN** git operations use `fix/bug-123` as the branch name
- **AND** only the directory path uses the sanitized name

#### Scenario: Empty parent directories are cleaned after removal
- **WHEN** removing a worktree leaves empty parent directories under the worktrees directory
- **THEN** the system removes those empty parent directories

### Requirement: Select branches interactively for worktree creation
The `wt` CLI SHALL support interactive branch selection when creating a worktree without an explicit branch argument.

Source: US-010; legacy requirements WT-035 through WT-042.

#### Scenario: Create without branch opens branch selector
- **WHEN** the user runs `wt create` with no branch argument
- **THEN** the command displays an interactive fuzzy-search selector listing available local and remote branches

#### Scenario: Branches with worktrees are disabled
- **WHEN** the branch selector lists a branch that already has a worktree
- **THEN** that branch is shown dimmed with a marker
- **AND** that branch cannot be selected

#### Scenario: Local branch filter
- **WHEN** the user runs `wt create --local` without a branch argument
- **THEN** the branch selector lists only local branches

#### Scenario: Remote branch filter
- **WHEN** the user runs `wt create --remote` without a branch argument
- **THEN** the branch selector lists only remote branches

#### Scenario: Explicit branch bypasses selector
- **WHEN** the user runs `wt create <branch>`
- **THEN** the direct branch creation flow runs without launching the interactive selector

#### Scenario: Base reference creates new branch
- **WHEN** the user runs `wt create <branch> --base <ref>`
- **THEN** the system creates the new branch from the specified base reference
- **AND** the system creates a worktree for the new branch

#### Scenario: New branch selection asks for base
- **WHEN** the user creates a new branch through the interactive selector
- **THEN** the command displays a second interactive selector for choosing the base branch

#### Scenario: Interactive create cancellation is safe
- **WHEN** the user cancels either the branch selector or the base branch selector
- **THEN** the command exits without creating a worktree

### Requirement: Provide shell completion
The `wt` CLI SHALL provide shell completion scripts and context-aware completions for branch and worktree arguments.

Source: US-011; legacy requirements WT-043 through WT-047.

#### Scenario: Create completion suggests available branches
- **WHEN** shell completion is invoked after `wt create`
- **THEN** the system suggests local and remote branch names
- **AND** branches that already have worktrees are excluded

#### Scenario: Switch completion suggests worktrees
- **WHEN** shell completion is invoked after `wt switch`
- **THEN** the system suggests existing worktree branch names

#### Scenario: Remove completion suggests linked worktrees
- **WHEN** shell completion is invoked after `wt remove`
- **THEN** the system suggests existing linked worktree branch names
- **AND** the main worktree is excluded

#### Scenario: Completion command emits scripts
- **WHEN** the user runs `wt completion bash`, `wt completion zsh`, or `wt completion fish`
- **THEN** the command outputs a shell-specific completion script

#### Scenario: Unsupported completion shell reports supported shells
- **WHEN** the user runs `wt completion <shell>` with an unsupported shell
- **THEN** the command displays an error listing Bash, Zsh, and Fish as supported shells

### Requirement: Rank fuzzy selector matches
The `wt` CLI SHALL rank and highlight fuzzy selector matches using scored match quality.

Source: US-012; legacy requirements WT-048 through WT-051.

#### Scenario: Match scoring rewards useful boundaries
- **WHEN** the user filters an interactive selector
- **THEN** the system scores matches by rewarding first-character matches, separator-boundary matches, camelCase-boundary matches, and adjacent character matches
- **AND** the system penalizes large gaps between matched characters

#### Scenario: Filtered results are sorted by score
- **WHEN** multiple selector entries match the filter pattern
- **THEN** the matching entries are sorted by descending match score

#### Scenario: Matched characters are highlighted
- **WHEN** selector entries match the filter pattern
- **THEN** the matched characters are visually highlighted in each displayed entry

#### Scenario: Empty filter preserves original order
- **WHEN** the selector filter is empty
- **THEN** all entries are displayed in their original order without scoring
