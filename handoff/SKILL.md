---
name: handoff
description: Write a resumable summary of the current work to disk before /clear, compaction, or session end — state, decisions and rationale, open threads, next step, and verification recipe.
argument-hint: [optional: task or branch]
disable-model-invocation: true
allowed-tools: Read, Write, Bash(git status:*), Bash(git diff:*), Bash(git log:*)
---

# Hand off the session

Write a resumable summary of the current work to `.claude/handoffs/<date>-<task>.md` (create the directory if absent). $ARGUMENTS names the task or branch; default to the current branch.

## Capture

1. State — done, in progress, not started; reconcile against `git status` and `git diff --stat`.
2. Decisions and rationale — choices made and why, particularly those a fresh session would otherwise reverse.
3. Open threads — known defects, unverified assumptions, items to check.
4. Next step — the single concrete action to take on resume.
5. Verification recipe — build, launch, and test commands for this work.

Write to disk and report the path.
