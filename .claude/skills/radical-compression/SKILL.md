---
name: radical-compression
description: Radically compresses working state after each completed cycle of work. Distills what the cycle proved into three to five lines (verdict, hard-won facts, next step), discards everything else, and carries only that residue forward. Use when the user invokes /radical-compression, asks to keep the session tight or lean, or at the start of long multi-cycle tasks (debug loops, migrations, review rounds, PR and CI babysitting) that would otherwise bloat the context window. Also use when a long session is visibly filling up with logs, failed attempts and dead ends.
---

# Radical Compression

Automatic compaction squashes proof and noise alike, in the middle of a task.
Compress yourself at the end of every cycle instead, while you still know what
matters.

## When

A cycle ends when a unit of work reaches a verdict: a test run finishes, a
hypothesis is confirmed or ruled out, a plan step completes, a CI round comes
back, a review comment is resolved. Compress before starting the next one, even
when the session does not feel long yet.

## How

Reduce the whole cycle to at most five lines:

1. **Verdict**: what the cycle established, in one sentence.
2. **Residue**: only facts that were expensive to earn, such as the command that
   finally worked, the `file:line` of the proof, or a gotcha.
3. **Next**: the one thing the next cycle does.

With a `checkpoint` state file, the verdict ticks off the current step under
`# Plan` (or rewrites it if the approach failed), *Next* becomes the step marked
CURRENT, and residue goes under `# Key facts` or `# Gotchas encountered`.

**Example.** A debugging cycle read three files, grepped 14 matches and ran the
suite twice. It leaves this:

```text
Verdict: test_refresh_token fails because the clock tolerance (30s) is below the skew (45s)
Residue: src/auth/refresh.py:23 raises TokenExpiredError; run `pytest -q tests/test_auth.py`
Next: raise the tolerance to 60s
```

Several dead ends fit on one line:

```text
Ruled out: network, disk, DB health. The fault is in the app's connection pool.
```

## Rules

- **Replace the last cycle's notes.** Only durable facts accumulate, and those get
  pruned too.
- **Give a dead end one line or none.** Keep it only if you might check it again.
- **Never carry raw output forward.** Note the path of the log and grep it if it
  matters later.
- **Work from the compressed lines.** Do not go back through the history to feel
  sure. If a fact is missing, looking it up is a step in the new cycle.
- **Write the final report from the verdicts**: what was done, what was decided,
  how it was verified.

## Related skills

- `checkpoint`: the state file these lines are stored in.
- `lean-output`: keeps logs in files, so a path is enough to carry.
- `silent-mode`: compress without telling the user.
