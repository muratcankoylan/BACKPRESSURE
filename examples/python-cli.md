# BACKPRESSURE.md — Python CLI Tool

> Deterministic verification checks for a Python CLI tool distributed via PyPI, using Click and rich for output.
> Agents: run these checks after every code change. Do not proceed if blocking checks fail.

## Build

- `pip install -e ".[dev]"` — installs without errors
  - severity: blocking
  - when: after-every-change

- `python -m py_compile src/cli/main.py` — compiles without syntax errors
  - severity: blocking
  - when: after-every-change
  - notes: Fast syntax check. Catches import errors and syntax issues before running the full test suite.

## Types

- `mypy src/ --strict` — zero errors
  - severity: blocking
  - when: after-every-change
  - notes: CLI tools often pass strings around loosely. Strict mypy prevents type confusion between user input (str) and internal types.

## Tests

- `pytest tests/unit/ -x -q` — all unit tests pass
  - severity: blocking
  - when: after-every-change

- `pytest tests/integration/ -x -q` — all integration tests pass
  - severity: blocking
  - when: before-commit
  - notes: Integration tests run actual CLI commands via subprocess. Slower but catches argument parsing bugs that unit tests miss.

- `pytest tests/ --cov=src --cov-report=term-missing --cov-fail-under=85` — coverage >= 85%
  - severity: warning
  - when: on-demand

## Lint

- `ruff check src/ tests/` — zero errors
  - severity: blocking
  - when: after-every-change

- `ruff format --check src/ tests/` — all files formatted
  - severity: blocking
  - when: before-commit

## Architecture

- `rg "import click" src/` results must only appear in `src/cli/` — Click dependency is isolated to the CLI layer
  - severity: blocking
  - when: after-every-change
  - notes: Core logic must not depend on the CLI framework. This allows testing business logic without Click and enables future API or library interfaces.

- `rg "print\(" src/core/` must return zero results — core logic must not print to stdout
  - severity: blocking
  - when: after-every-change
  - notes: Output formatting belongs in the CLI layer. Core functions return data; the CLI layer decides how to display it. This prevents broken pipe errors and enables structured output (JSON, YAML).

## Contracts

- `pytest tests/contracts/test_config_formats.py -x` — config file parsing contract tests pass
  - severity: blocking
  - when: on-demand
  - notes: Learning tests that verify TOML/YAML/JSON parsing behavior. Covers edge cases like empty files, missing keys, and type coercion. Run when upgrading parser libraries.

## Performance

- `hyperfine --warmup 3 "python -m cli --help"` — help command completes in < 500ms
  - severity: warning
  - when: on-demand
  - notes: CLI startup time directly affects user experience. If --help takes more than 500ms, there is a heavy import somewhere that should be lazy-loaded.

## Custom

- `python -m cli --version` — outputs version string matching `pyproject.toml` version
  - severity: blocking
  - when: before-commit
  - notes: Version mismatch between CLI output and package metadata is a common release bug.

- `python -c "from cli import __version__; print(__version__)"` — imports without error and prints version
  - severity: blocking
  - when: after-every-change
  - notes: Verifies the package is importable as a library, not just as a CLI. Catches circular imports.

- `check-wheel-contents dist/*.whl` — wheel contains expected files, no extra junk
  - severity: blocking
  - when: on-demand
  - notes: Run after `python -m build`. Catches missing package data files and accidentally included test files. Install with `pip install check-wheel-contents`.
