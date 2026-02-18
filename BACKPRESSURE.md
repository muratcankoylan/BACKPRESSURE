# BACKPRESSURE.md

> Deterministic verification checks for this repository.
> Agents: run these checks after every content change. Do not merge if blocking checks fail.

## Lint

- `npx markdownlint-cli2 "**/*.md"` — zero errors on all Markdown files
  - severity: blocking
  - when: before-commit
  - notes: Ensures consistent Markdown formatting across README, examples, and specs

## Links

- `npx markdown-link-check README.md` — all links resolve (no 404s)
  - severity: warning
  - when: before-commit
  - notes: External links may temporarily fail; verify manually if this warns

## Structure

- Every file in `examples/` must follow the section order defined in README.md (Build, Types, Tests, Lint, Architecture, Contracts, Performance, Custom)
  - severity: blocking
  - when: after-every-change
  - notes: Examples are the reference implementation of the format. If they deviate from the spec, the spec is not credible.

- `AGENTS.md` and `SKILL.md` must both reference the same format spec from README.md
  - severity: blocking
  - when: after-every-change
  - notes: These files generate BACKPRESSURE.md for other projects. If they diverge from the format, generated files will be inconsistent.

## Content

- README.md must contain all of: The Problem, The Format, The Workflow, Agent Integration, Key Principles
  - severity: blocking
  - when: after-every-change
  - notes: These sections are the core value proposition. Removing any of them breaks the repo's utility.

- Every example file must include at least 3 sections with concrete, runnable commands (not placeholders)
  - severity: blocking
  - when: after-every-change
  - notes: Examples with placeholder commands teach nothing. Every command must be copy-paste runnable for the stated project type.

## Contracts

- The check format (command, expected result, severity, when, notes) must be consistent between README.md, AGENTS.md, SKILL.md, and all example files
  - severity: blocking
  - when: after-every-change
  - notes: This is the core contract of the repo. If the format drifts between files, adopters will get confused.
