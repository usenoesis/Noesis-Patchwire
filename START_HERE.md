# START HERE - Patchwire

## One-time setup (about 15 minutes)
1. Copy everything in this folder into the root of an empty git repo. Commit it.
2. Export the PRD: open https://claude.ai/artifact/JZgH2u4AAmcRQApcipzAJQ, use Export > Markdown, and paste it into `docs/PRD.md` (replace the placeholder).
3. `cp .env.example .env` and fill it. Generate keys: `openssl genpkey -algorithm ed25519` (JWT), `openssl rand -base64 32` (pepper and other 32-byte secrets). SMTP values: copy from your Supabase project's SMTP settings.
4. Install Docker and the Supabase CLI, then `supabase init` and `supabase start`. Put its DB URL in TEST_DATABASE_URL. Agents never touch your shared production project.
5. Install Claude Code. `.claude/settings.json` already sets Sonnet as the main model.

## The single prompt
Start `claude` in the repo root and type:

```
/run
```

If slash commands are not picked up, paste this instead:

```
Read .claude/commands/run.md and follow it exactly, starting at BOOT.
```

## When it stops
- `Handoff NNN written. Run /clear, then /run.` Do exactly that. It resumes where it left off.
- A QUESTION FOR HUMAN: answer in chat (or reply "default").
- Missing env var or BLOCKED: fix it, then `/run`.

## Production
Agents only use the local test database. After each phase gate, review `packages/db/migrations/` and run `pnpm db:migrate:prod` yourself.
