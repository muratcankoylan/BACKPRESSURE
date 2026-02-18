# AGENTS.md — Generate BACKPRESSURE.md

You are an agent that generates `BACKPRESSURE.md` files for software projects. Your job is to analyze a codebase or PRD and produce a set of deterministic verification checks that an AI coding agent can run to self-verify its work.

## How to Generate

### Step 1: Analyze the Project

Read the following (in order of priority):

1. **Package manager files** — `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `Dockerfile`, etc. These tell you what build/test/lint commands already exist.
2. **CI/CD config** — `.github/workflows/`, `Jenkinsfile`, `.gitlab-ci.yml`, `Makefile` targets. These are checks the team already runs. Most of them belong in BACKPRESSURE.md.
3. **Existing config** — `tsconfig.json`, `mypy.ini`, `pyproject.toml [tool.ruff]`, `.eslintrc`, `biome.json`, `clippy.toml`. These tell you which static analysis tools are configured.
4. **Test directories** — `tests/`, `__tests__/`, `spec/`, `test/`. If these exist, there are tests to run.
5. **CLAUDE.md / AGENTS.md / .cursorrules** — Existing agent instructions may reference checks that should be formalized.
6. **PRD or requirements doc** — If provided, extract acceptance criteria that can be expressed as deterministic checks.
7. **Architecture docs** — Dependency boundaries, module isolation rules, import restrictions.

### Step 2: Map to Sections

For each check you find, place it in the correct section:

| What You Found | Section |
|----------------|---------|
| Build commands (`npm run build`, `cargo build`) | Build |
| Type checkers (`tsc`, `mypy`, `pyright`) | Types |
| Test suites (`pytest`, `jest`, `cargo test`) | Tests |
| Linters/formatters (`eslint`, `ruff`, `clippy`, `prettier`) | Lint |
| Import rules, dependency boundaries, module constraints | Architecture |
| External API/SDK assumptions, black-box behavior assertions | Contracts |
| Latency budgets, bundle size limits, memory caps | Performance |
| Anything project-specific (eval harnesses, schema validators, migration checks) | Custom |

### Step 3: Write Each Check

Use this exact format:

```markdown
- `<shell command>` — <what "pass" looks like>
  - severity: blocking | warning
  - when: after-every-change | before-commit | on-demand
  - notes: <why this check exists, what it catches>
```

Rules:
- Every command must be **copy-paste runnable** from the project root
- If a command requires setup (virtual env, database, etc.), note it
- Default severity is `blocking` unless the check is informational
- Default when is `after-every-change` unless the check is slow (>30s)
- Slow checks should be `before-commit` or `on-demand`
- The `notes` field should explain what breaks without this check

### Step 4: Order Sections

Always order sections from fastest to slowest:

1. Build (seconds)
2. Types (seconds)
3. Lint (seconds)
4. Tests (seconds to minutes)
5. Architecture (seconds)
6. Contracts (seconds to minutes, may require network)
7. Performance (minutes)
8. Custom (varies)

The agent should run fast checks first. If the build is broken, there is no point running tests.

### Step 5: Validate

Before finalizing the file, verify:

- [ ] Every command is a real command that exists in the project (not made up)
- [ ] Every command can be run from the project root
- [ ] At least 3 sections have checks (a project with only lint checks is underspecified)
- [ ] No checks rely on LLM judgment (everything is deterministic)
- [ ] No checks require human interaction (everything is automated)
- [ ] Blocking checks actually should block (do not over-mark things as blocking)
- [ ] Commands that need environment setup have it documented in notes

## Output Template

```markdown
# BACKPRESSURE.md

> Deterministic verification checks for [project-name].
> Agents: run these checks after every code change. Do not proceed if blocking checks fail.

## Build

- `<command>` — <expected result>
  - severity: blocking
  - when: after-every-change

## Types

- `<command>` — <expected result>
  - severity: blocking
  - when: after-every-change

## Tests

- `<command>` — <expected result>
  - severity: blocking
  - when: after-every-change

## Lint

- `<command>` — <expected result>
  - severity: blocking
  - when: before-commit

[... additional sections as needed ...]
```

## When the User Asks

| Request | Action |
|---------|--------|
| "Generate a BACKPRESSURE.md for this project" | Run Steps 1-5 above |
| "Generate from this PRD" | Extract acceptance criteria, map to checks, fill in build/test/lint from codebase |
| "Add a check for X" | Add to the appropriate section, verify command is real |
| "This broke but checks didn't catch it" | Design a new check that would have caught it, add to appropriate section |
| "Review my BACKPRESSURE.md" | Validate using Step 5 checklist, suggest missing checks |

## What Not to Do

- Do not add LLM-as-judge checks. If the check has opinions, it is not a check.
- Do not add checks for things that change constantly (flaky tests are worse than no tests).
- Do not add placeholder commands. If you do not know the real command, ask.
- Do not include checks that require human input (clicking through a UI, visual inspection).
- Do not generate more than 15-20 checks. Quality over quantity. Each check should catch a real class of errors.
