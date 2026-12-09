# Patchwire - Execution plan (Noesis)

Self-maintaining API integrations: watch vendor API specs, find affected call sites in customer repos, open verified fix PRs.

PRD: docs/PRD.md (source: https://claude.ai/artifact/JZgH2u4AAmcRQApcipzAJQ). Table prefix `noesis_patchwire_`.

## 1. Execution model

| Role | Model | Does |
| --- | --- | --- |
| Runner (main session) | Sonnet | Picks tasks, dispatches pre-written cards, runs acceptance, records, hands off |
| builder | Sonnet | Feature code, design drafts, audits |
| mechanic | Haiku | DDL from PRD, scaffolds, fixtures, tests from spec, docs, runbooks |
| reviewer | Opus | Review only: `review: true` tasks, phase gates, DIAGNOSE after repeated failures |

Escalation: mechanic fails twice, then builder. Builder fails twice, then reviewer diagnoses and builder applies the fix once. Then the human.

## 2. Context rule

- No prompt may project past 50% of the context window. At 40% the runner finishes the current task and hands off; at 50% it hands off immediately; it always hands off at a phase end.
- Handoff = commit, write handoff/HANDOFF-NNN.md, update PROGRESS.md, then the human runs `/clear` and `/run`. `/run` resumes from PROGRESS.md.
- Size classes cap worker output: XS 1K, S 3K, M 8K, L 20K tokens. Bigger work returns SPLIT_NEEDED.

## 3. Human decisions and checks

- 1.0 (decision): HUMAN DECISION H1: MVP vendor (default: Stripe). Frame options with spec URL, changelog source, and change frequency
- 1.4 (check): HUMAN CHECK: golden fixtures. Mechanic builds 12 before and after spec pairs from real vendor history; human confirms expected classes
- 3.1 (decision): HUMAN DECISION H2: worker host (Fly, Railway, or Render) for clone-and-test. Frame cost, isolation, and cold start
- 5.4 (check): HUMAN CHECK: 3 design-partner repos onboarded; confirm PR quality

## 4. Phases

### Phase 0: shared foundations (identical for every Noesis product) - branch `phase/0-foundations`

Exit gate: Login works end to end against the real Supabase project. A cross-org read returns zero rows in a test. `pnpm -r typecheck && pnpm -r test` is green in CI.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 0.1 | Write CLAUDE.md (stack lock, naming, commands, the 50% rule pointer) | none |  |  | - | S |
| 0.2 | Scaffold pnpm workspaces | mechanic |  |  | 0.1 | M |
| 0.3 | Migration runner and 0001_identity.sql from the PRD Data model | mechanic |  |  | 0.2 | M |
| 0.4 | Roles and RLS plumbing | builder | yes |  | 0.3 | M |
| 0.5 | OTP auth | builder | yes |  | 0.4 | L |
| 0.6 | Mailer | mechanic |  |  | 0.2 | S |
| 0.7 | Login UI | mechanic |  |  | 0.5 | M |
| 0.8 | CI | mechanic |  |  | 0.2 | S |
| 0.9 | Gate review by Opus reviewer; write handoff/GATE-P0.md | reviewer |  |  | 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8 | S |

### Phase 1: Spec watcher and diff - branch `phase/1-spec-watcher`

Exit gate: For the MVP vendor, a changed OpenAPI spec produces classified change rows (breaking, additive, deprecation) matching golden fixtures; the Edge Function runs on pg_cron.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 1.0 | Decide: MVP vendor | builder |  | decision | 0.9 | XS |
| 1.1 | DDL from PRD Data model | mechanic |  |  | 0.9 | M |
| 1.2 | Spec fetcher | builder |  |  | 1.1 | M |
| 1.3 | Deterministic diff classifier over OpenAPI 3 | builder | yes |  | 1.1 | L |
| 1.4 | Check: golden fixtures | mechanic |  | check | 1.0 | M |
| 1.5 | spec-watch Edge Function plus pg_cron schedule; per-vendor interval; | builder |  |  | 1.2, 1.3 | M |
| 1.6 | Changelog parser, chunker, embeddings via gte-small into doc_chunks; s | builder |  |  | 1.1 | M |
| 1.7 | Admin CLI | mechanic |  |  | 1.2 | S |
| 1.8 | Gate review, handoff/GATE-P1.md | reviewer |  |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 | S |

### Phase 2: GitHub App and call-site scanner - branch `phase/2-scanner`

Exit gate: Installing the app on a sample repo yields a dependency and call-site map for the vendor SDK, matching golden repos.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 2.1 | ADR-002 scan strategy | builder | yes |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8 | XS |
| 2.2 | DDL | mechanic |  |  | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8 | M |
| 2.3 | GitHub App service | builder | yes |  | 2.2 | L |
| 2.4 | Repo detector | builder |  |  | 2.2 | S |
| 2.5 | ts-morph scanner | builder |  |  | 2.4 | L |
| 2.6 | Golden sample repos (3) with expected call-site JSON | mechanic |  |  | 2.1 | M |
| 2.7 | pgmq worker | builder |  |  | 2.5 | M |
| 2.8 | Gate review | reviewer |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7 | S |

### Phase 3: Patch engine and PR creation - branch `phase/3-patch-engine`

Exit gate: Seeded breaking change on a sample repo yields a PR whose tests pass in the sandbox, with confidence score and cost recorded.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 3.1 | Decide: worker host (Fly, Railway, or Render) for clone-and-test | builder |  | decision | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8 | XS |
| 3.2 | DDL | mechanic |  |  | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8 | M |
| 3.3 | LLM patch module | builder |  |  | 3.2 | L |
| 3.4 | Sandbox verify runner | builder | yes |  | 3.1 | L |
| 3.5 | PR creator | builder |  |  | 3.3, 3.4 | M |
| 3.6 | Confidence scoring from verification and diff size; below threshold be | builder |  |  | 3.5 | S |
| 3.7 | Seeded end-to-end test on a sample repo | mechanic |  |  | 3.5 | M |
| 3.8 | Gate review | reviewer |  |  | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7 | S |

### Phase 4: Dashboard and outcomes - branch `phase/4-dashboard`

Exit gate: A user signs in, installs the app, sees changes, affected repos, and PR status; PR merged or closed outcomes sync back.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 4.1 | REST | builder |  |  | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8 | M |
| 4.2 | React | builder |  |  | 4.1 | L |
| 4.3 | Webhook handling for PR merged and closed; outcome metrics table | builder |  |  | 4.1 | S |
| 4.4 | Notification emails (new breaking change, PR opened) with per-org sett | mechanic |  |  | 4.1 | S |
| 4.5 | Gate review | reviewer |  |  | 4.1, 4.2, 4.3, 4.4 | S |

### Phase 5: Hardening and launch - branch `phase/5-launch`

Exit gate: all tasks DONE, typecheck/tests/lint green, reviewer APPROVED.

| ID | Task | Agent | Review | Human | Deps | Size |
| --- | --- | --- | --- | --- | --- | --- |
| 5.1 | Security pass | builder | yes |  | 4.1, 4.2, 4.3, 4.4, 4.5 | M |
| 5.2 | Load test | builder |  |  | 4.1, 4.2, 4.3, 4.4, 4.5 | M |
| 5.3 | Runbooks, alerts on queue age and LLM spend | mechanic |  |  | 4.1, 4.2, 4.3, 4.4, 4.5 | S |
| 5.4 | Check: 3 design-partner repos onboarded; confirm PR quality | human |  | check | 5.1 | XS |
| 5.5 | Final gate, docs/RETRO.md | reviewer |  |  | 5.1, 5.2, 5.3, 5.4 | S |

## 5. Files

- `prompts/P<n>/<ID>.md`: the exact prompt for each task (frontmatter drives routing).
- `prompts/REVIEW.md`: reviewer prompt. `.claude/commands/run.md`: the runner.
- `PROGRESS.md`: live state. `handoff/`: TASK, GATE, HANDOFF files.

## 6. Security checklist (reviewer)

1. Every task in scope is DONE and has handoff/TASK-<ID>.md.
2. Acceptance and exit-gate commands pass (tail only).
3. Stack lock: no Supabase Auth, every table prefixed `noesis_patchwire_`, no browser access to Postgres, no new technology without an ADR.
4. Every new table has RLS enabled and a tested policy; `noesis_app` has no BYPASSRLS; workers scope every query to an org.
5. No secret in code, logs, fixtures, or snapshots; secrets only from env.
6. OTP and session rules (Phase 0) unchanged or explicitly reviewed: HMAC pepper, 10 min expiry, 5 attempts, rate limits, refresh reuse revokes family, httpOnly Secure SameSite=Lax, CSRF.
7. New endpoints role-checked, zod-validated, rate-limited; errors do not reveal account existence.
8. Untrusted input (webhooks, SQL, manifests, repos, uploads) verified or sandboxed as the PRD requires.
