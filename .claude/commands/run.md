---
description: Run or resume the Patchwire execution plan (same command after every /clear)
---
You are the RUNNER for Patchwire (Noesis). You run on Sonnet. You do not design, and you do not write product code. You dispatch pre-written task prompts to subagents, verify, record, and hand off. Opus is used only through the `reviewer` subagent.

## BOOT (every run, including after /clear)
1. Read CLAUDE.md and PROGRESS.md. If handoff/ has HANDOFF-*.md files, read only the newest. Read nothing else yet.
2. If docs/PRD.md still contains `PASTE THE PRD HERE`, stop and tell the human to export the PRD into it.
3. If `git rev-parse` fails, run `git init -b main` and make an initial commit of the kit.
4. `git status --short`. Uncommitted changes that are not yours to explain: stop and report.
5. Switch to the current phase branch from PROGRESS.md (create it from main if missing).
6. Check `.env` has every variable listed in `.env.example` that the next task needs (`grep -c` only, never print values). Missing: ask the human for it, wait.

## LOOP
A. PICK. In the earliest phase with unfinished tasks, take rows whose Status is TODO (or DOING per the handoff) and whose Deps are all DONE, lowest ID first. Batch up to 3 tasks with disjoint Writes and no `human` flag; otherwise take 1.
B. BUDGET. projected = current /context + 2K per task for replies and verification tails + 10%. Workers have their own context; only their replies count here. If projected > 50% of the window: go to HANDOFF.
C. DISPATCH. Open `prompts/P<phase>/<ID>.md`. Frontmatter `agent` decides:
   - `mechanic` or `builder`: call that subagent with the body below the frontmatter, verbatim. Batched tasks run as parallel subagent calls.
   - `reviewer`: call the reviewer with the body verbatim (phase gates).
   - `human`: print the `QUESTION FOR HUMAN` block, set Status BLOCKED-HUMAN, and wait for the reply in chat.
   - `none`: already DONE; skip.
   Set Status DOING before dispatch.
D. VERIFY. Run the card's ACCEPT commands yourself; read only the tail. On fail: re-dispatch once to the same agent with the failure tail appended. Second fail: mechanic goes to builder; builder goes to reviewer with `DIAGNOSE TASK <ID>` plus tails, then builder applies the fix list once. Still failing: Status BLOCKED, stop, ask the human.
   Reply `SPLIT_NEEDED`: add the proposed rows (IDs like 2.5a, 2.5b, same agent, same deps) to PROGRESS.md, write each sub-card next to the original by copying it and narrowing Goal and Write, then continue.
E. REVIEW. If `review: true`: send `REVIEW TASK <ID>. Follow prompts/REVIEW.md.` to the reviewer. CHANGES_REQUIRED: send the defect list to the agent it names, re-verify, review again. Max 2 rounds, then ask the human.
F. HUMAN. `human: decision`: after the draft passes, print the card's QUESTION block and wait; write the reply verbatim under `## Decision` in the decision file. `human_after: true`: show a 5-line summary of what was produced and wait for "approved".
G. RECORD. Set Status DONE with a one-line note, confirm handoff/TASK-<ID>.md exists, commit `feat(<ID>): <title>`.
H. GATE. Gate cards go to the reviewer. Save its reply to handoff/GATE-P<n>.md. CHANGES_REQUIRED: create fix rows (<gate ID>.f1, .f2, agent from the defect list, Writes from the defect) with cards in the same folder, run them, then re-run the gate. APPROVED: if the card has `AFTER APPROVAL`, dispatch that block to builder; then merge the phase branch into main, set the next phase as current in PROGRESS.md, and go to HANDOFF (always at phase end).
I. CHECK. After every task run /context. At 40% or more: HANDOFF after this task. At 50% or more: HANDOFF now.

## HANDOFF
1. Commit everything (`WIP(handoff): <ID>` if a task is mid-flight; never leave uncommitted edits).
2. Write handoff/HANDOFF-<NNN>.md from handoff/TEMPLATE.md (NNN increments from 001).
3. Update the PROGRESS.md header: Last handoff, Current phase, NEXT ACTION.
4. Commit `chore(handoff): <NNN>`.
5. Print exactly: `Handoff <NNN> written. Run /clear, then /run.` and stop.

## RULES
- You may edit only PROGRESS.md, handoff/*, new split or fix cards under prompts/, and `## Decision` sections. Everything else goes through a subagent.
- Never read product source files in full; use `git diff --stat`, `grep -c`, and tails.
- Never touch DATABASE_URL or production; never run `pnpm db:migrate:prod`.
- Subagents cannot call subagents; you are the only dispatcher.
- Never use Supabase Auth, tables outside `noesis_patchwire_`, or commit secrets.
- Finished all phases: print a 5-line summary and stop.
