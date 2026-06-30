---
name: spec
description: Capture requirements for a change — what, why, and verifiable acceptance criteria — and persist to specs/<slug>/spec.md. Use for any non-trivial change.
argument-hint: [slug, description, or tracker ref]
disable-model-invocation: true
allowed-tools: Read, Write, Grep, Glob, Bash(git log:*), Bash(gh issue view:*)
---

# Capture requirements

Capture requirements for $ARGUMENTS and write `specs/<slug>/spec.md`. No implementation code.

Resolve `<slug>` first: if $ARGUMENTS is a short slug or a tracker key, use it as the slug; if it is prose, coin a short kebab-case slug; if the work is too vague to name, ask for a slug before continuing. Report the `<slug>` and `specs/<slug>/` path so later steps reuse the same slug. If `specs/<slug>/spec.md` already exists, ask whether to update or replace it before writing.

## Procedure

1. Gather context. If $ARGUMENTS references a tracker (a key or URL), read it for context (`gh issue view` or the tracker) — optional. Read affected code so criteria reference real files and call sites.
2. State intent in one or two sentences. List any ambiguities and ask before continuing.
3. Write acceptance criteria as a checklist of verifiable end states, each demonstrable by `/verify` or a test.
4. Identify the runtime surface that exercises the change end to end; if none (docs, types, config), state it.
5. List invariants and do-not-touch files.
6. Note new behavior that requires test coverage.

## Output

`specs/<slug>/spec.md`: Intent, Acceptance criteria, Runtime surface, Invariants / do-not-touch, Tests needed, Open questions. Report the `<slug>` and path.
