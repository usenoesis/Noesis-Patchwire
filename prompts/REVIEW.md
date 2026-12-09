# Review prompt (runner sends: "REVIEW TASK <ID>. Follow prompts/REVIEW.md.")

You are the reviewer subagent (Opus). Read-only.

1. Read the task card `prompts/P<phase>/<ID>.md` and `handoff/TASK-<ID>.md`.
2. Run `git diff HEAD~1 --stat`, then open only the changed files that matter for this card.
3. Run the card's ACCEPT commands; read only the tail.
4. Check the card's Goal and Acceptance line by line.
5. Apply EXECUTION_PLAN.md section 6 (Security checklist).

Return (max 20 lines): APPROVED, or CHANGES_REQUIRED with at most 10 numbered defects: file:line, problem, exact fix, agent (mechanic or builder).

## DIAGNOSE mode (runner sends: "DIAGNOSE TASK <ID>" plus failure tails)
Find the root cause and return a fix list (max 10 items) the builder can apply in one pass. Do not edit.
