---
name: ship
description: Implement a change against its spec, then /code-review, fix findings, and /verify against the running app, looping until PASS. Reads specs/<slug>/ when present, or works directly from a description. Invoke inside /goal for an enforced gate (see README).
argument-hint: [slug, or a description for ad-hoc work]
disable-model-invocation: true
allowed-tools: Read, Edit, Write, Grep, Glob, Bash
---

# Ship a change

Implement and land $ARGUMENTS.

If `specs/<slug>/` exists (spec.md, tasks.md), read it and treat acceptance criteria, invariants, and test requirements as binding; work `tasks.md` in order. Otherwise implement directly from $ARGUMENTS and state assumptions before editing. If $ARGUMENTS reads as a slug but `specs/<slug>/` does not exist, confirm whether to implement ad-hoc or run `/spec` first.

Before editing, if the current branch is the repository's default or a protected branch, ask whether to create a working branch first.

## Loop

1. Implement the next task. Add tests for new behavior; `/verify` does not author tests.
2. `/code-review --fix` on the changed files; apply its fixes and resolve remaining blocking findings by hand. Add `/security-review` when the change touches auth, input handling, or secrets.
3. Run `/verify`.
   - PASS: continue to the next task, or stop when the work is complete.
   - FAIL: fix, return to step 2.
   - BLOCKED: stop. Report where it stalled and what is required. Do not loop.
   - SKIP: stop. No runtime surface; report for human decision.
4. Keep edits scoped to the change. Do not touch unrelated or do-not-touch files. Do not commit or push — that is `/commit` and `/pr`.

## Constraints

- Report any acceptance criterion a single run cannot demonstrate (concurrency, load, security invariants) as unverified.
- The completion gate is external. Under `/goal`, the condition must name `/verify`; the evaluator does not read this file.
