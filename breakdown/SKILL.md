---
name: breakdown
description: Decompose an approved spec into an ordered list of small, independently verifiable tasks, and persist to specs/<slug>/tasks.md. Optional; use for multi-session features.
argument-hint: [slug]
disable-model-invocation: true
allowed-tools: Read, Write, Grep, Glob
---

# Break down the work

Decompose $ARGUMENTS into tasks and write `specs/<slug>/tasks.md`. Read `specs/<slug>/spec.md` first, and analyze the approach in plan mode before decomposing.

Requires `specs/<slug>/spec.md`. If the slug is missing or ambiguous, or no spec exists for it, ask which slug to use — or run `/spec` first — before decomposing. If `specs/<slug>/tasks.md` already exists, ask whether to update or replace it.

## Procedure

1. Break the work into tasks small enough to implement and verify in one pass.
2. Order them so each builds on completed, verifiable state; note dependencies.
3. For each task, state the acceptance check — the test or `/verify` path that confirms it.
4. Keep tasks behavior-oriented rather than file-oriented where possible.

## Output

`specs/<slug>/tasks.md`: numbered tasks, each with its acceptance check and dependencies. `/ship` consumes this list.
