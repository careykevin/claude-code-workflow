---
name: commit
description: Stage the current changes and create a Conventional Commit message derived from the diff. Git only — does not push.
argument-hint: [optional: scope or message hint]
disable-model-invocation: true
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git commit:*)
---

# Commit the changes

Create a commit for the current changes. $ARGUMENTS may set the scope or a message hint. If the current branch is the default or a protected branch, confirm before committing.

## Procedure

1. Read `git status` and `git diff`. Read recent `git log` to match the repo's message style.
2. Stage the changes for this commit. If the working tree mixes unrelated changes, ask which to include rather than staging everything.
3. Write a Conventional Commit message: `<type>(<scope>): <description>` — imperative, lowercase, no trailing period. Mark breaking changes with `!`.
4. Commit. Do not push.
