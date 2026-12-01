# cog-tui-minimal

An independent, lightweight C11 terminal UI for Cog.

## Boundary

- Require no changes to the Cog project.
- Use only published Cog APIs intended for UI clients; never include private
  Cog headers, compile Cog source files into this project, or patch Cog.
- Keep this repository's code, dependencies, configuration, tests, and build
  artifacts independent. Record unsupported API needs as scope limitations.

## Workflow

- Start with [README.md](README.md) and [docs/VALIDATION.md](docs/VALIDATION.md)
  for the implemented scope and verification workflow. Track decisions, tasks,
  and verification in tix.
- Use `software-blueprint` for an explicit project blueprint or designated
  project planning stage. Draft changed headers or contracts before
  implementation and trace affected success and failure paths. For major
  contract changes, make separate drafting, scenario tracing, and consistency
  review passes. Resolve contract gaps and edge cases before implementation.
- Use CMake, CTest, strict warnings, header self-containment checks, contract
  tests, integration tests, and appropriate sanitizer checks.
- Keep ownership explicit, avoid application-owned global mutable state, and
  use static const dispatch tables where state-machine dispatch is needed.
- Keep build trees and logs inside this checkout in `build/` or `build-*/`.
- When isolated worktrees are needed, place them beside this repository under
  `../cog-tui-minimal-worktrees/`; use `codex/` branch names.

## UI direction

- Keep dependencies and feature scope small. Use readline for prompt editing.
- For terminal rendering or input changes, verify prompt editing during
  asynchronous output and terminal restoration on exit.
