# Napkin

Napkin is an event-driven agent skill for capturing recurring repository lessons. It activates automatically only after strong evidence and does not run at session start, scan during routine completion, or create files during read-only tasks.

## Install

**Codex**

```bash
git clone https://github.com/justin808/napkin.git ~/.agents/skills/napkin
```

**Claude Code**

```bash
git clone https://github.com/justin808/napkin.git ~/.claude/skills/napkin
```

Restart the client after installation if the skill does not appear.

## Use

No manual invocation is required. Napkin may activate after:

- A user correction that should govern future work.
- The same avoidable failure occurs at least twice.
- A verified, non-obvious repository constraint would change future work.

You can still invoke it directly when a correction or confirmed approach should survive beyond the current task.

**Codex**

```text
$napkin Capture this recurring lesson: run bin/ci before opening a PR.
```

**Claude Code**

```text
/napkin Capture this recurring lesson: run bin/ci before opening a PR.
```

Napkin first checks for an existing durable home:

- Required agent behavior goes in the closest applicable `AGENTS.md`.
- Explanatory operational guidance goes in an established repository runbook.
- Otherwise, one focused lesson is stored in `.agents/napkin/<short-slug>.md`.

Existing `.claude/napkin.md`, `.codex/napkin.md`, or `.Codex/napkin.md` files are migrated only when explicitly requested.

## Design boundaries

- Automatic activation is limited to strong evidence; no startup or routine closeout scans.
- Implicit capture may join an already-authorized repository change, but it never creates or publishes standalone Git or GitHub work.
- Capture at most one lesson per task and skip silently when no trigger is present.
- Store recurring, evidence-backed lessons, not session logs.
- Update duplicates and delete lessons that prove wrong.
- Never store secrets, transient task status, or conclusions from a one-off failure.

## License

MIT
