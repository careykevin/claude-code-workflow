---
name: pr
description: Open a pull request from the current branch — title, summary, and test plan from the branch diff, push, and create via the gh CLI. Git and gh.
argument-hint: [optional: base branch or context]
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash(git diff:*), Bash(git log:*), Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*)
---

# Open a PR

Prepare a pull request for the current branch. $ARGUMENTS may set the base branch or add context; default to the repository's default branch. If the current branch is the base branch, stop and ask — there is nothing to open a PR from. If the base is ambiguous (the repo has more than one long-lived branch), confirm it before opening.

## Procedure

1. Check for an existing PR (`gh pr view`). Read the full diff against the base (`git diff <base>...HEAD`) and the branch commits.
2. Draft:
   - Title — imperative; conventional-commit style if the repo uses it.
   - Summary — what changed and why; link the issue if there is one.
   - Test plan — the actual verification path; cite `/ship`, `/fix`, or `/verify` if run this session.
   - Risk / out of scope.
3. Show the draft; wait for confirmation.
4. Push the branch and run `gh pr create`. Return the PR URL.

Do not fabricate a test plan. If the change was not verified, state that in the PR.
