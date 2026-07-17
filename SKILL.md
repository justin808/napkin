---
name: napkin
description: Capture a durable repository lesson automatically after strong evidence such as a user correction that should govern future work, the same avoidable failure recurring, or a verified non-obvious repository constraint that would change future work. Do not trigger at session startup, during routine completion or read-only analysis, for transient status, or after a one-off failure. Also use when the user explicitly asks to record, update, or migrate durable repository memory.
---

# Napkin

Capture high-signal repository lessons without turning ordinary tasks into a memory-maintenance workflow.

## Workflow

1. Require strong evidence: a user correction that should govern future work, the same avoidable failure observed at least twice, or a verified non-obvious repository constraint likely to change future work. Do not infer a lesson from one failure.
2. Determine whether capture was explicit or implicit:
   - Explicit: the user invoked Napkin or directly asked to record durable memory. Follow the repository's normal write and publication workflow.
   - Implicit: write only when the active task already authorizes repository edits and the lesson can join that same branch and publication step. Never create a branch, commit, push, pull request, issue, message, or other external write solely for implicit capture. If no authorized change is already in progress or it has already been published, report the proposed lesson and destination without editing.
3. Capture at most one lesson per task. Skip silently when no trigger is met; do not perform a startup or routine closeout scan.
4. Search the nearest applicable `AGENTS.md`, established runbooks, and existing lesson files for duplicates or contradictions.
5. Use the narrowest durable location:
   - Put required agent behavior in the closest applicable `AGENTS.md`.
   - Put explanatory operational guidance in an established repository runbook.
   - If neither exists, create `.agents/napkin/<short-slug>.md` with one lesson per file.
6. Update an existing lesson instead of creating a duplicate. Remove or supersede a lesson only when current evidence shows it is wrong.
7. State only the narrow rule supported by the evidence; do not invent stricter scope, timing, or exceptions. Keep the change concise and report the exact destination. When the active task is read-only or the lesson would introduce an unobserved policy, do not edit; report the proposed lesson instead.

## Lesson Format

For `.agents/napkin/<short-slug>.md`, use:

```markdown
# One-line lesson

Date: YYYY-MM-DD

Why it matters: Brief evidence or context.

Do instead: Concrete repeatable action.
```

## Migration

When explicitly asked to migrate an older `.claude/napkin.md`, `.codex/napkin.md`, or `.Codex/napkin.md`, evaluate each entry independently. Move mandatory rules to `AGENTS.md`, move useful operational context to an established runbook, and discard stale, duplicated, or one-off notes. Do not migrate automatically.
