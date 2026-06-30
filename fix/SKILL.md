---
name: fix
description: Reproduce, isolate, patch, and verify a defect, regression-test first. Use for defects rather than new features. Distinct from the built-in /debug, which diagnoses Claude Code itself.
argument-hint: [defect description or slug]
disable-model-invocation: true
allowed-tools: Read, Edit, Write, Grep, Glob, Bash
---

# Fix a defect

Resolve the defect described by $ARGUMENTS.

Before editing, if the current branch is the default or a protected branch, ask whether to create a working branch first.

## Procedure

1. Reproduce. Establish the exact conditions that trigger the defect and confirm you can observe it. If you cannot reproduce it, ask for steps or the failing input before continuing.
2. Write a failing test that captures the defect (regression-first): it must fail without the fix.
3. Isolate the root cause. Trace from symptom to the responsible code; state the cause before patching.
4. Patch the cause, not the symptom.
5. Run the regression test (now passing) and `/verify` to confirm no new breakage.
6. Keep the change minimal and scoped to the defect.

## Constraints

Do not commit or push — that is `/commit` and `/pr`. Under `/goal`, set the condition to: regression test passes AND `/verify` reports PASS.
