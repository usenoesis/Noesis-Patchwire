# PROGRESS - Patchwire

Current phase: P0   Branch: phase/0-foundations
Context policy: soft 40%, hard 50% of window
Last handoff: none
NEXT ACTION: run /run

| ID | Phase | Title | Agent | Review | Human | Deps | Writes | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1 | P0 | Write CLAUDE.md (stack lock, naming, commands, the 50% rule pointer) | none |  |  | - | `CLAUDE.md`, `docs/adr/001-stack.md` | DONE | Shipped with kit |
| 0.2 | P0 | Scaffold pnpm workspaces | mechanic |  |  | 0.1 | repo root, `apps/*`, `packages/*` | TODO |  |
| 0.3 | P0 | Migration runner and 0001_identity.sql from the PRD Data model | mechanic |  |  | 0.2 | `packages/db/migrations/0001_identity.sql`, `packages/db/run.ts` | TODO |  |
| 0.4 | P0 | Roles and RLS plumbing | builder | yes |  | 0.3 | `packages/db/rls.ts`, `packages/db/migrations/0002_roles_rls.sql`, tests | TODO |  |
| 0.5 | P0 | OTP auth | builder | yes |  | 0.4 | `apps/api/src/auth/*`, tests | TODO |  |
| 0.6 | P0 | Mailer | mechanic |  |  | 0.2 | `apps/api/src/mail/*` | TODO |  |
| 0.7 | P0 | Login UI | mechanic |  |  | 0.5 | `apps/web/src/auth/*` | TODO |  |
| 0.8 | P0 | CI | mechanic |  |  | 0.2 | `.github/workflows/ci.yml` | TODO |  |
| 0.9 | P0 | Gate review by Opus reviewer; write handoff/GATE-P0.md | reviewer |  |  | 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8 | `handoff/GATE-P0.md` | TODO |  |
| 1.0 | P1 | Decide: MVP vendor | builder |  | decision | 0.9 | `docs/adr/002-mvp-vendor.md` | TODO |  |
| 1.1 | P1 | DDL from PRD Data model | mechanic |  |  | 0.9 | `packages/db/migrations/0003_spec.sql` | TODO |  |
| 1.2 | P1 | Spec fetcher | builder |  |  | 1.1 | `apps/worker/src/spec/fetch.ts`, tests | TODO |  |
| 1.3 | P1 | Deterministic diff classifier over OpenAPI 3 | builder | yes |  | 1.1 | `packages/spec-diff/*` | TODO |  |
| 1.4 | P1 | Check: golden fixtures | mechanic |  | check | 1.0 | `packages/spec-diff/fixtures/*` | TODO |  |
| 1.5 | P1 | spec-watch Edge Function plus pg_cron schedule; per-vendor interval; | builder |  |  | 1.2, 1.3 | `supabase/functions/spec-watch/*`, migration | TODO |  |
| 1.6 | P1 | Changelog parser, chunker, embeddings via gte-small into doc_chunks; s | builder |  |  | 1.1 | `apps/worker/src/docs/*` | TODO |  |
| 1.7 | P1 | Admin CLI | mechanic |  |  | 1.2 | `apps/api/src/cli/*` | TODO |  |
| 1.8 | P1 | Gate review, handoff/GATE-P1.md | reviewer |  |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | handoff | TODO |  |
| 2.1 | P2 | ADR-002 scan strategy | builder | yes |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8 | `docs/adr/003-scanner.md` | TODO |  |
| 2.2 | P2 | DDL | mechanic |  |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8 | `packages/db/migrations/0004_repos.sql` | TODO |  |
| 2.3 | P2 | GitHub App service | builder | yes |  | 2.2 | `apps/api/src/github/*` | TODO |  |
| 2.4 | P2 | Repo detector | builder |  |  | 2.2 | `apps/worker/src/scan/detect.ts` | TODO |  |
| 2.5 | P2 | ts-morph scanner | builder |  |  | 2.4 | `apps/worker/src/scan/callsites.ts` | TODO |  |
| 2.6 | P2 | Golden sample repos (3) with expected call-site JSON | mechanic |  |  | 2.1 | `fixtures/repos/*` | TODO |  |
| 2.7 | P2 | pgmq worker | builder |  |  | 2.5 | `apps/worker/src/queue/*` | TODO |  |
| 2.8 | P2 | Gate review | reviewer |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | handoff | TODO |  |
| 3.1 | P3 | Decide: worker host (Fly, Railway, or Render) for clone-and-test | builder |  | decision | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8 | `docs/adr/004-worker-host.md` | TODO |  |
| 3.2 | P3 | DDL | mechanic |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8 | `packages/db/migrations/0005_fixes.sql` | TODO |  |
| 3.3 | P3 | LLM patch module | builder |  |  | 3.2 | `apps/worker/src/patch/*` | TODO |  |
| 3.4 | P3 | Sandbox verify runner | builder | yes |  | 3.1 | `apps/worker/src/sandbox/*` | TODO |  |
| 3.5 | P3 | PR creator | builder |  |  | 3.3, 3.4 | `apps/worker/src/pr/*` | TODO |  |
| 3.6 | P3 | Confidence scoring from verification and diff size; below threshold be | builder |  |  | 3.5 | `apps/worker/src/pr/score.ts` | TODO |  |
| 3.7 | P3 | Seeded end-to-end test on a sample repo | mechanic |  |  | 3.5 | `tests/e2e/patch.spec.ts` | TODO |  |
| 3.8 | P3 | Gate review | reviewer |  |  | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7 | handoff | TODO |  |
| 4.1 | P4 | REST | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8 | `apps/api/src/routes/*` | TODO |  |
| 4.2 | P4 | React | builder |  |  | 4.1 | `apps/web/src/features/*` | TODO |  |
| 4.3 | P4 | Webhook handling for PR merged and closed; outcome metrics table | builder |  |  | 4.1 | `apps/api/src/github/outcomes.ts` | TODO |  |
| 4.4 | P4 | Notification emails (new breaking change, PR opened) with per-org sett | mechanic |  |  | 4.1 | `apps/api/src/mail/*` | TODO |  |
| 4.5 | P4 | Gate review | reviewer |  |  | 4.1, 4.2, 4.3, 4.4 | handoff | TODO |  |
| 5.1 | P5 | Security pass | builder | yes |  | 4.1, 4.2, 4.3, 4.4, 4.5 | `docs/security-review.md` | TODO |  |
| 5.2 | P5 | Load test | builder |  |  | 4.1, 4.2, 4.3, 4.4, 4.5 | `tests/load/*` | TODO |  |
| 5.3 | P5 | Runbooks, alerts on queue age and LLM spend | mechanic |  |  | 4.1, 4.2, 4.3, 4.4, 4.5 | `docs/runbooks/*` | TODO |  |
| 5.4 | P5 | Check: 3 design-partner repos onboarded; confirm PR quality | human |  | check | 5.1 | none | TODO |  |
| 5.5 | P5 | Final gate, docs/RETRO.md | reviewer |  |  | 5.1, 5.2, 5.3, 5.4 | handoff, docs | TODO |  |

Open human decisions: see EXECUTION_PLAN.md section 3.
