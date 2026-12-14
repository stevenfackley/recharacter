# CLAUDE.md

## What it is
ReCharacter: self-help web app that helps U.S. veterans upgrade less-than-honorable discharges. Builds a mental-health-based petition and exports a ready-to-file packet the veteran files themselves. Live: https://recharacter.us

## Layout
- `src/` - .NET 10 routing service. `ReCharacter.RulesEngine` is a pure, stateless library (discharge facts to review board, form, 15-year DRB deadline, flags) wrapped by `ReCharacter.RoutingApi`.
- `tests/` - .NET tests. `ReCharacter.slnx` is the solution.
- `web/` - Next.js app; owns all state, auth (Keycloak via qavren-auth), AI gateway, packet assembly, Stripe billing. See `web/AGENTS.md`: this Next.js version has breaking changes, read `node_modules/next/dist/docs/` before writing code.
- `web/drizzle/` - plain Postgres migrations for the `recharacter` schema on qavren-db.
- `deploy/` - production compose file, env example, cutover script.
- `docs/` - architecture, development, deploy, legal-posture, domain primer, specs and plans. `DECISIONS.md` logs decisions.
- `compose.dev.yaml` - local Postgres 17 + RustFS (S3).

## Commands (as CI runs them)
- .NET: `dotnet test --nologo` (from repo root)
- Web, in `web/` after `npm ci`: `npm run lint`, `npx tsc --noEmit`, `npm run build`, `npx vitest run src` (unit)
- Integration (needs Postgres + S3): `docker compose -f compose.dev.yaml up -d` from root, then `npm run db:migrate`, `npx vitest run`
- e2e (public): `npx playwright test e2e/public.spec.ts`
- Local dev: copy `web/.env.example` to `web/.env.local`, `npm run dev` (http://localhost:3000). Details in `docs/development.md`.
- CI required checks on main: `Rules engine (.NET)`, `Web (build + unit)`, `Web (owner-scoping integration, Postgres + MinIO)`, `Web (e2e, public)`. The integration job runs RustFS but keeps the MinIO name; do not rename it without updating branch protection.

## Rules
- Legal posture: document assembly and information, never legal advice; the app never represents a veteran. Read `docs/legal-posture.md` before touching user-facing copy or AI tasks.
- Every AI call goes through the single gateway route with a registry of bounded tasks (fixed prompts, schema-validated output). No free-form AI endpoints.
- Every statement is owner-scoped in code (`owner_id = session user`); no RLS. Isolation is proven by two-user integration tests.
- `ai_usage` and `entitlements` are append-only (trigger raises 42501 on UPDATE/DELETE). Only account deletion uses `SET LOCAL recharacter.allow_ledger_delete = 'on'`; tests use `allowLedgerDelete` in `web/tests/helpers.ts`.
- Migrations: never edit an applied file in `web/drizzle/`. Generate new ones with `npm run db:generate` (in `web/`); `.claude/protected-paths` guards existing ones and the drizzle `meta/`.
- Never commit `.env.local`; only `web/.env.example` is tracked.
- S3 is RustFS, not MinIO (MinIO stopped publishing public images).
- Rules engine bugs can make a veteran miss a filing deadline: keep it exhaustively tested.
- Conventional Commits; never commit to `main`; feature branch, PR, squash.

## Deploy
Push to `main` touching `web/**`, `src/**`, `deploy/**` or `deploy.yml` runs `deploy.yml`: build web and routing images (GHCR), migrate qavren-db (`npm run db:migrate`; refuses if `DATABASE_URL_MIGRATE` is unset), SSH deploy to Qavren-Web-Server, smoke the site, run e2e against the live site. Dependabot pushes skip the build. Runbook: `docs/deploy.md`.
