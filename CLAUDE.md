# Patchwire (Noesis) - project rules

Self-maintaining API integrations: watch vendor API specs, find affected call sites in customer repos, open verified fix PRs.

## How work runs here
- Main session = RUNNER on Sonnet (`.claude/commands/run.md`). It only dispatches, verifies, records, hands off.
- Workers: `builder` (Sonnet) writes feature code; `mechanic` (Haiku) does mechanical work.
- `reviewer` (Opus) only reviews: tagged tasks, phase gates, and diagnosis after repeated failures.
- Every task prompt is pre-written in `prompts/P<n>/<ID>.md`. State lives in `PROGRESS.md` and `handoff/`.

## Stack lock (deviation needs an approved ADR in docs/adr/)
- pnpm workspaces. `apps/web` React + TypeScript + Vite. `apps/api` Node + Express + TypeScript (strict, ESM). Shared `packages/*`.
- Database: the existing shared Supabase Postgres. Every table `noesis_patchwire_<table>`. RLS on every table, no anon/authenticated policies.
- API connects as `noesis_app` (no BYPASSRLS) and sets `app.user_id` / `app.org_id` with `set_config(..., true)` per transaction. Workers use `noesis_worker`. Roles are shared across Noesis products: create only if not exists.
- Auth: custom email OTP + EdDSA JWT + rotating refresh tokens. Never Supabase Auth.
- Email: nodemailer over SMTP_* env. Jobs: pgmq, pg_cron, Edge Functions (Deno). Vectors: pgvector vector(384), gte-small.
- Hosting: Vercel for web and API; Node container host for long-lived workers (chosen by ADR).

## Databases
- Agents and tests use TEST_DATABASE_URL only (local `supabase start`, which includes pgmq, pg_cron, pgvector).
- Migrations live in `packages/db/migrations/NNNN_name.sql`, forward-only, idempotent where possible.
- Production (`DATABASE_URL`) is touched only by `pnpm db:migrate:prod`, run by the human.

## Commands
- `pnpm -r typecheck` | `pnpm -r test` | `pnpm -r lint` | `pnpm db:migrate` (test DB) | `pnpm db:migrate:prod` (human only)

## Context rules (50% rule)
- No prompt may project past 50% of the context window. At 40% finish the current task and hand off; at 50% hand off now.
- Never paste whole files into chat. Long output goes to `logs/` and you read `tail -n 40`.
- Never hand off with uncommitted edits: commit `WIP(handoff): <ID>`.

## Never
- Supabase Auth; tables without `noesis_patchwire_`; browser-to-Postgres; secrets in git; skipping a `review: true` gate; editing `.env*`.
