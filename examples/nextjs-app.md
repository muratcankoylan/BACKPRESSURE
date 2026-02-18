# BACKPRESSURE.md — Next.js Application

> Deterministic verification checks for a Next.js 15 app with TypeScript, Tailwind CSS, and Prisma ORM.
> Agents: run these checks after every code change. Do not proceed if blocking checks fail.

## Build

- `npm run build` — exits 0, zero errors
  - severity: blocking
  - when: after-every-change
  - notes: Next.js build catches SSR errors, invalid imports, and missing environment variables that dev mode silently ignores.

## Types

- `npx tsc --noEmit` — zero type errors
  - severity: blocking
  - when: after-every-change
  - notes: Run separately from build because `next build` sometimes swallows type errors with `ignoreBuildErrors`. This check enforces strict types regardless of next.config settings.

- `npx prisma validate` — schema is valid
  - severity: blocking
  - when: after-every-change
  - notes: Catches Prisma schema errors before they cascade into generated client type mismatches.

## Tests

- `npx jest --passWithNoTests --bail` — all tests pass
  - severity: blocking
  - when: after-every-change
  - notes: --bail stops on first failure. --passWithNoTests avoids failing when test files are added but empty.

- `npx playwright test --reporter=list` — all e2e tests pass
  - severity: blocking
  - when: before-commit
  - notes: E2E tests are slow (~2 min). Run before commit, not after every change. If these pass, the critical user flows work.

## Lint

- `npx eslint . --max-warnings=0` — zero errors, zero warnings
  - severity: blocking
  - when: after-every-change
  - notes: --max-warnings=0 prevents warning accumulation. If something is not worth fixing, disable the rule. Do not let warnings pile up.

- `npx prettier --check .` — all files formatted
  - severity: blocking
  - when: before-commit

## Architecture

- `rg "from.*prisma/client" app/` must return zero results — API routes should import from `@/lib/db`, not directly from Prisma client
  - severity: blocking
  - when: after-every-change
  - notes: The db module wraps Prisma with connection pooling and error handling. Direct imports bypass this.

- `rg "'use server'" app/components/` must return zero results — components must not contain server actions
  - severity: blocking
  - when: after-every-change
  - notes: Server actions belong in `app/actions/` or route handlers. Mixing them into components breaks the separation between UI and data mutation.

- `rg "process\.env\." app/components/` must return zero results — components must not access env vars directly
  - severity: blocking
  - when: after-every-change
  - notes: Environment variables should come from a typed config module, not be scattered across components. This catches accidental server-only env var leaks to the client.

## Contracts

- `npx jest tests/contracts/stripe.test.ts --bail` — Stripe SDK contract tests pass
  - severity: blocking
  - when: on-demand
  - notes: Learning tests that verify Stripe checkout session creation, webhook signature verification, and subscription lifecycle. Run when upgrading stripe package.

## Performance

- `npx next-bundle-analyzer` output: no page bundle exceeds 250KB gzipped
  - severity: warning
  - when: on-demand
  - notes: Large bundles kill Core Web Vitals. Check when adding new dependencies.

- `npx lighthouse-ci --config=lighthouserc.json` — performance score >= 90
  - severity: warning
  - when: on-demand
  - notes: Lighthouse CI against local build. Warning because scores fluctuate.

## Custom

- `npx prisma migrate diff --from-schema-datamodel prisma/schema.prisma --to-migrations prisma/migrations --exit-code` — no pending schema changes without migrations
  - severity: blocking
  - when: before-commit
  - notes: Same as alembic check for Python. Catches model changes without corresponding migrations.

- `node scripts/check-env.js` — all required env vars listed in `.env.example` exist in `.env.local`
  - severity: blocking
  - when: after-every-change
  - notes: Prevents runtime crashes from missing environment variables. The script reads .env.example keys and verifies they exist in .env.local.
