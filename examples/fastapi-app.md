# BACKPRESSURE.md — FastAPI Application

> Deterministic verification checks for a FastAPI backend with PostgreSQL, SQLAlchemy, and Alembic migrations.
> Agents: run these checks after every code change. Do not proceed if blocking checks fail.

## Build

- `pip install -e ".[dev]"` — installs without errors, all dependencies resolve
  - severity: blocking
  - when: after-every-change
  - notes: Catches dependency conflicts early. If this fails, nothing else will work.

## Types

- `mypy src/ --strict` — zero errors
  - severity: blocking
  - when: after-every-change
  - notes: FastAPI relies heavily on type hints for request/response validation. Type errors here often mean broken Pydantic models at runtime.

- `pyright src/` — zero errors
  - severity: warning
  - when: before-commit
  - notes: Pyright catches some things mypy misses. Not blocking because mypy is primary.

## Tests

- `pytest tests/unit/ -x -q` — all tests pass
  - severity: blocking
  - when: after-every-change
  - notes: -x stops on first failure for fast feedback. Unit tests should run in under 10 seconds.

- `pytest tests/integration/ -x -q --timeout=60` — all tests pass
  - severity: blocking
  - when: before-commit
  - notes: Integration tests hit the database. Slower, so run before commit, not after every change.

- `pytest tests/ --cov=src --cov-fail-under=80` — coverage >= 80%
  - severity: warning
  - when: on-demand
  - notes: Coverage gate. Warning, not blocking, because new features temporarily drop coverage before tests are written.

## Lint

- `ruff check src/ tests/` — zero errors
  - severity: blocking
  - when: after-every-change
  - notes: Ruff is fast enough to run constantly. Catches import ordering, unused imports, style issues.

- `ruff format --check src/ tests/` — all files formatted
  - severity: blocking
  - when: before-commit

## Architecture

- `python -c "import ast, sys; [ast.parse(open(f).read()) for f in sys.argv[1:]]" src/api/*.py` — all API files parse without errors
  - severity: blocking
  - when: after-every-change
  - notes: Catches syntax errors in API route files before trying to start the server.

- No direct imports from `src/db/models.py` in `src/api/` files. API layer must use schemas, not ORM models directly.
  - severity: blocking
  - when: after-every-change
  - notes: Prevents leaking database implementation details into API responses. Check with: `rg "from src.db.models import" src/api/` — must return zero results.

## Contracts

- `pytest tests/contracts/test_database.py -x` — all database contract tests pass
  - severity: blocking
  - when: on-demand
  - notes: Learning tests that verify SQLAlchemy + PostgreSQL behavior. Run when upgrading SQLAlchemy or PostgreSQL versions. Tests things like: JSON column serialization, timezone handling, cascade delete behavior.

- `pytest tests/contracts/test_auth.py -x` — all auth provider contract tests pass
  - severity: blocking
  - when: on-demand
  - notes: Learning tests for external auth provider (OAuth2). Verify token validation, refresh flow, scope behavior.

## Performance

- `pytest tests/perf/test_latency.py -x` — p95 response time < 200ms for core endpoints
  - severity: warning
  - when: on-demand
  - notes: Runs a small load test against the dev server. Warning because local performance varies.

## Custom

- `alembic check` — no pending migrations (models match database schema)
  - severity: blocking
  - when: before-commit
  - notes: Catches when someone modifies a SQLAlchemy model without creating a migration.

- `python scripts/validate_openapi.py` — OpenAPI spec is valid and matches route definitions
  - severity: blocking
  - when: before-commit
  - notes: Ensures API documentation stays in sync with implementation.
