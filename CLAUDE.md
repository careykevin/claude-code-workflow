# CLAUDE.md — authoring guide for this skill suite

Personal, portable workflow skills for Claude Code: thin wrappers that compose built-in commands into named lifecycle steps. `README.md` is the usage and design doc; this file is the contributor guide. Keep the two in sync — when a rule here changes, update the README's descriptive version too.

## Repository layout

- `<skill>/SKILL.md` — one folder per skill: `spec`, `breakdown`, `ship`, `tidy`, `fix`, `commit`, `pr`, `release`, `handoff`. The folder name is the command name.
- `README.md` — design, motivation, usage.
- `CLAUDE.md` — this file. Authoring rules. Not installed.

Skills are authored here and run in *other* repos, where they write artifacts to `specs/<slug>/` and `.claude/handoffs/`. Nothing is written into this repo at runtime.

## Working in this repo

- **Install for testing:** `cp -r <skill> ~/.claude/skills/`, or symlink the skill folders. `README.md` and `CLAUDE.md` are not copied — they are development-only.
- **Reload:** edits to an installed `SKILL.md` take effect within the session; a newly added skill folder may need `/reload-skills` or a restart. Confirm with `/skills`.
- **Validate a change:** run the skill on a representative input and check it follows its procedure and writes where expected. Test triggering and behavior with `skill-creator@claude-plugins-official`.
- There is no build step.

## Invariants

- **Thin layer.** Every skill must earn its place by combining built-in commands, orchestrating a multi-step procedure that produces an artifact, or driving a loop. If a skill would only restate one built-in, do not add it — use the built-in.
- **Check built-ins first.** Before adding a skill, confirm no built-in (with flags) already covers the work: plan mode for approach analysis, `/code-review --fix` for mechanical fixes, `/batch` for repetitive multi-file changes, `/compact` / `/memory` / `/rewind` for context and recovery.
- **Tiers.** define (on-disk artifacts), build (working tree), integrate (external: git/gh), session. Integration skills stay isolated — they never run inside a build skill; commit, PR, and release are always explicit, separate steps.
- **Loops are gated externally.** A loop skill does not decide its own completion. It is wrapped in `/goal`, whose condition must name `/verify` — the evaluator reads the transcript, not skill bodies.

## Naming

- A skill shadows a built-in of the same name. Never name a skill after one; run `/help` and check first. Built-ins in use as workflow verbs include `/plan`, `/tasks`, `/debug`, `/simplify`, `/code-review`, `/verify`, `/run`, `/batch`, `/loop`, `/security-review`.
- For a permanent namespace, package the suite as a plugin; commands become `<plugin>:<name>`.

## File conventions

- **Frontmatter:** `name`; `description` (verb-first; state what it does and when to use it); `argument-hint`; `disable-model-invocation: true` (these are deliberate actions); `allowed-tools` scoped to the minimum the skill uses (git skills get only the git verbs they call).
- **Body:** H1 is an imperative title (`# Open a PR`, `# Capture requirements`). The lead line states the action and where output goes. Then a numbered `## Procedure` — or `## Loop` for a loop skill, `## Capture` for handoff. Add `## Constraints` / `## Output` where they help.
- Keep each skill short; the body loads whenever the skill triggers.

## Terminology

slug (not id), defect (not bug), issue (not ticket), change (the unit of work). Artifacts live under `specs/<slug>/` and `.claude/handoffs/`.

## Asking vs inferring

- Infer what is knowable — current branch, repo default, the diff — and state the assumption.
- Ask only when a choice is consequential **and** unclear: overwriting an artifact, acting on a protected or default branch, an unnamed release version, an unreproducible defect.
- No mid-loop questions in goal-driven skills (`/ship`, `/fix`). Any check is a one-time pre-flight before the loop starts.

## Definition of done

A change to a skill or the suite is done when:

- It holds to the invariants — thin, correctly tiered, externally gated.
- The skill loads (`/skills`) and runs its procedure cleanly on a representative input.
- Its name does not shadow a built-in (`/help`).
- `README.md` and this file are consistent with the change.

## Gotchas

- A skill silently overrides a built-in of the same name. A rename into a collision is a real risk — check `/help`.
- `/goal`'s evaluator reads the transcript, not skill bodies. A loop skill's completion depends on the goal string naming `/verify`, never on the skill text alone.
- `/verify` returns SKIP when there is no runtime surface (docs, types, config); the loop then has no exit gate. That is expected, not a failure.
- `disable-model-invocation: true` means a skill runs only on explicit `/`. Omit it only for a skill you want Claude to invoke automatically.

## Candidate steps

Same structure as the rest — ordered procedure in the body, gate in `/goal`, external integration in its own tier: `/bump` (dependency upgrade until tests pass), `/triage` (issue intake → reproduced, labeled, prioritized).
