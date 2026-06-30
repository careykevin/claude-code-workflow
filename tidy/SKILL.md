---
name: tidy
description: Review and simplify the current uncommitted changes without altering behavior. Use before /commit or /pr.
disable-model-invocation: true
allowed-tools: Read, Edit, Grep, Glob, Bash(git diff:*), Bash(git status:*)
---

# Tidy the diff

Clean up the current uncommitted changes without altering behavior. If there are no uncommitted changes, say so and stop.

## Procedure

1. `/code-review --fix` on the changed files — applies mechanical fixes; resolve any remaining blocking findings by hand.
2. `/simplify` — reduce complexity while preserving observable behavior.
3. Re-read `git diff`; confirm no functional change. Defer behavior-changing fixes to `/ship` or `/fix`.
4. Report what changed and what was deferred.
