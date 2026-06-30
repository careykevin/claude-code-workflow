# Claude Code workflow suite

Personal, repo- and framework-agnostic workflow skills for Claude Code. Each skill is one named step in the lifecycle of a change — composing built-in commands or producing an on-disk artifact. `/goal` supplies the completion gate where a loop needs one. The layer stays thin: skills orchestrate built-ins, they do not reimplement them.

This file covers design, motivation, and use. `CLAUDE.md` holds the guidelines for changing the skills, loaded when you work in this repo.

## Design

- **Define and session skills** (`/spec`, `/breakdown`, `/handoff`) produce on-disk artifacts — under `specs/<slug>/` and `.claude/handoffs/` — that survive sessions and feed later steps.
- **Build skills** (`/ship`, `/tidy`, `/fix`) compose built-in commands (`/code-review`, `/verify`, `/simplify`, `/security-review`) and touch only the working tree.
- **Integration skills** (`/commit`, `/pr`, `/release`) are isolated because they touch external state — git history, the remote, and `gh`. Keeping them separate keeps the rest portable and free of side effects on shared state.
- All skills set `disable-model-invocation: true` and run only on explicit `/` invocation.

Standing rules and definition of done live in `CLAUDE.md`, bootstrapped with the built-in `/init` — no skill needed. `/code-review` reads it.

## Commands

In the order a change moves through them. `/fix` is the entry point for a defect in place of `/spec → /ship`; `/handoff` runs at any point.

| Command | What it does | Tier | Loop |
|---|---|---|---|
| `/spec <slug>` | Capture requirements and acceptance criteria → `spec.md` | define | — |
| `/breakdown <slug>` | Decompose into ordered, verifiable tasks → `tasks.md` (optional) | define | — |
| plan mode | Read-only approach analysis (`/plan` or Shift+Tab); persist to `design.md` if kept | built-in | — |
| `/ship <slug>` | Implement → `/code-review --fix` → `/verify`, repeating | build | `/goal` |
| `/fix <desc>` | Defect entry: reproduce → failing test → patch → `/verify` | build | `/goal` |
| `/tidy` | `/code-review --fix` + `/simplify`; no behavior change | build | — |
| `/commit` | Stage and write a Conventional Commit from the diff | integrate · git | — |
| `/pr` | Title, summary, test plan from the diff; push; open PR | integrate · git, gh | — |
| `/release` | Changelog, tag, release notes since the last tag | integrate · git, gh | — |
| `/handoff` | Resumable session summary → `.claude/handoffs/` | session | — |

`/ship` reads `specs/<slug>/` and works `tasks.md` in order. Skip the define rows and the goal wrapper for trivial single-file changes.

Persist a plan when you want the analysis as an artifact:

```
/plan implement <slug> against specs/<slug>/spec.md     # or Shift+Tab to toggle plan mode
# after approving the plan:
Save the approved plan to specs/<slug>/design.md
```

## Slugs

`<slug>` is a short, path-safe name for the work — a tracker key when you have one (`PROJ-412`), any kebab-case name when you don't (`oauth-refresh`). It is the folder under `specs/<slug>/`. `/spec` reports the slug it used; reuse it for `/breakdown` and `/ship`. For ad-hoc work with no spec, pass a description straight to `/ship` or `/fix` and skip the define rows.

## Naming

A skill shadows a built-in command of the same name. `/tasks`, `/debug`, and `/plan` are built in, so the suite names its task step `/breakdown` and its defect step `/fix`, and uses plan mode directly for the approach step. To namespace the whole suite and remove collision risk as built-ins are added, package it as a plugin; commands then take the form `<plugin>:<name>` (e.g. `flow:ship`).

## Install

```bash
cp -r spec breakdown ship tidy fix commit pr release handoff ~/.claude/skills/
```

For project scope, copy into `.claude/skills/` and commit. To version and sync across machines, keep this directory in a git repo and symlink it into `~/.claude/skills/`, or publish it as a plugin marketplace. List loaded skills with `/skills`.

## Minimal start

The loop engines alone:

```
cp -r ship fix ~/.claude/skills/
```

`/verify` is built in — nothing to install. Drive both under `/goal`:

```
/goal Run /ship <slug>. Complete only when /verify reports PASS. On BLOCKED or SKIP, stop. Max 15 turns.
/goal Run /fix <desc>. Complete only when the regression test passes AND /verify reports PASS. On BLOCKED, stop. Max 12 turns.
```

Add the rest as the work calls for it:
- `/spec`, `/breakdown` — when a change needs an upfront contract or a multi-session task list.
- `/commit`, `/pr`, `/release` — to standardize the git and gh steps.
- `/tidy`, `/handoff` — convenience: pre-PR cleanup and cross-session state.

## Wrapping loops in /goal

`/goal`'s evaluator reads the goal condition and the transcript, not skill bodies, so the condition must name `/verify` explicitly.

Ship:
```
/goal Run /ship <slug>. Complete only when /verify reports PASS. On BLOCKED or SKIP, stop. Max 15 turns.
```

Ship with coverage:
```
/goal Run /ship <slug>. Complete only when new or changed behavior has tests AND
/verify reports PASS. Report the coverage delta. On BLOCKED or SKIP, stop. Max 20 turns.
```

Fix:
```
/goal Run /fix <desc>. Complete only when the regression test passes AND /verify reports PASS. On BLOCKED, stop. Max 12 turns.
```

Enable auto mode alongside `/goal` to remove per-tool prompts. One `/goal` is active per session. Check `/cost` after long runs.

## Operational notes

- `/verify` returns SKIP for changes with no runtime surface (docs, types, config); the loop has no exit gate then — rely on `/code-review` and tests.
- A PASS covers the path exercised, not properties a single run cannot demonstrate (concurrency, load, security invariants); `/ship` reports those as unverified.
- `/verify` does not author tests; coverage comes from the implement or fix step.
- Integration skills never run inside `/ship` or `/fix`; commit, PR, and release are always explicit, separate steps.

## When skills ask

Skills infer what they can and state the assumption. They stop to ask only when a choice is both consequential and unclear:

- `/spec`, `/breakdown` — before overwriting an existing `spec.md` or `tasks.md`, and `/spec` when the work is too vague to name with a slug.
- `/ship`, `/fix` — before editing, when the current branch is the default or a protected branch.
- `/fix` — when the defect cannot be reproduced.
- `/commit` — before committing on the default or a protected branch, or when unrelated changes are mixed in the working tree.
- `/pr` — when the current branch is the base, or the base branch is ambiguous.
- `/release` — when no version is given, or the current branch is not the release branch.

Everything else is inferred — current branch, repo default, the diff — and stated, not asked.

## Built-ins and flags

The built-ins these skills compose, with the flags worth knowing. Authoritative list is `/help`.

Review and verify:
```
/code-review                 scan the diff
/code-review --fix           apply mechanical fixes
/code-review ultra           deeper multi-agent pass (cloud)
/code-review --comment       post findings as PR comments
/security-review             scan the branch for vulnerabilities
/verify                      run the change against the app (PASS / FAIL / BLOCKED / SKIP)
```

Cleanup and analysis:
```
/simplify [path]             reduce complexity; optional path scope
/plan <prompt>               plan mode (read-only); or Shift+Tab to toggle
/diff                        interactive view of uncommitted changes
```

Loops and scale:
```
/goal <condition>            keep working until the condition holds
/goal                        show turns and tokens spent
/goal clear                  stop the active goal
/loop until: <condition>     repeat a step until met
/batch "<change>"            apply a repetitive change across files in parallel worktrees
```

Context and recovery:
```
/compact <focus>             compress the conversation, keep the focus
/rewind                      roll code and conversation back to a checkpoint
/cost                        spend so far
```

## Left to built-ins

Not skills — a built-in covers the work:

- Approach / design analysis → plan mode (`/plan` or Shift+Tab), used live before `/ship` or `/breakdown`.
- Mechanical review fixes → `/code-review --fix`; the skills call it with the flag rather than fixing by hand.
- Large repetitive changes across many files → `/batch` (parallel worktrees).
- Mid-session context compression → `/compact`; `/handoff` is only the cross-session disk artifact.
- Durable project facts and conventions → `CLAUDE.md` / `/memory`.
- Rolling back a wrong path → `/rewind`.

For commit and PR, the first-party `commit-commands@claude-plugins-official` plugin is an alternative to the `/commit` and `/pr` skills if you would rather not maintain them.

## Scope

Single-change loops. The define tier mirrors Spec Kit's `spec → plan → tasks`, with plan mode covering the middle step; use Spec Kit itself when specs must persist in Git, be read outside Claude Code, or pass cross-artifact analysis. For role-segmented, multi-stakeholder delivery, use BMAD-METHOD. Either can own the define artifacts while `/ship` runs the per-task loop.

## Changing the suite

Guidelines for adding or editing skills live in `CLAUDE.md`, loaded when you work in this repo: the thin-layer rule, naming and tier invariants, file conventions, terminology, and the ask-vs-infer principle.
