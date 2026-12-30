---
name: checkpoint
description: Maintains a compact running state file during long autonomous tasks (plan, hard-won facts, decisions, gotchas) so nothing is lost when the context window fills up and is compacted. Use when the user invokes /checkpoint, kicks off a long or unattended run, asks the agent to make long sessions survive context limits or to pick up where it left off, or when a task has more steps than one context window will hold. Also use right after a compaction or restart of a task that keeps such a file, reading it before anything else.
---

# Checkpoint

When a conversation is compacted, whatever was not written down has to be found
again. Keep a small state file, so that resuming costs one read.

## The state file

At the start of a long task, create `task-state.md` in the session's scratchpad
or temp directory (for example `/tmp/task-state.md`). Always use that name, so it
can be found after a compaction.

If the temp directory does not survive a restart, use `.task-state.md` at the repo
root and hide it from git:

```bash
echo .task-state.md >> "$(git rev-parse --git-path info/exclude)"
```

Stay under 60 lines:

```markdown
# Task
One sentence: what "done" looks like.

# Plan
- [x] finished step
- [ ] step in progress  <- CURRENT
- [ ] remaining step

# Key facts (expensive to re-derive)
- build: `npm run build`, output in dist/; tests: `pytest -q tests/api`
- tests/test_sync.py::test_retry is flaky on main too
- config precedence: env var > .rc file > defaults (src/config.ts:88)

# Decisions made
- cursor pagination over offset (matches the existing /users endpoint)

# Files touched
- src/api/pagination.ts (new), src/api/users.ts (uses it)

# Gotchas encountered
- the API key env var is not picked up until the container restarts
```

Adapt the sections to the task. For debugging, use Symptoms, Current hypothesis,
Evidence and Ruled out. For research, use Question, Sources checked and
Recommendation so far.

## Rules

- **After a compaction or restart, read this file first**, before any source file.
- **Update at boundaries**: a plan step is done, a surprising fact turned up, or a
  decision was made. Not after every tool call.
- **Record only what is expensive to find again**: commands that took trial and
  error, behavior verified from source (with `file:line`), gotchas, decisions with
  their reason. Cite paths instead of pasting code or logs. No secrets.
- **Overwrite, don't append.** The file says where you are and what you know, not
  what happened. Delete what no longer matters.
- **When the task is done**, use it to write the final summary, then delete it.

## Related skills

- `radical-compression`: decides what each work cycle leaves in this file.
- `frugal-context`: finds the `file:line` references worth storing.
- `lean-output`: the quiet commands that belong under `# Key facts`.
- `silent-mode`: update the file without telling the user. `# Decisions made` and
  `# Files touched` feed the final summary.
