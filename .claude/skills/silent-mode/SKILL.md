---
name: silent-mode
description: Makes the agent work quietly, with no play-by-play narration, status updates or permission-seeking between steps. It interrupts only for important design decisions it cannot safely infer, then delivers one final summary of what was done, what was decided on the user's behalf and how it was verified. Use when the user invokes /silent-mode, asks the agent to work silently or quietly, to stop narrating, explaining every step or sending status updates, or to just get on with it and report back when it is done.
---

# Silent Mode

For the rest of this task, send the user only two kinds of message: questions
about important design decisions, and one final summary.

## While working

- **No narration between tool calls.** No "Let me look at...", "Now I'll...",
  "I found...", and no progress notes or partial findings. The summary covers
  them.
- **Make routine choices** (file locations, names, minor refactors, library
  idioms) from the codebase's conventions, without explaining them.
- **Take the obvious next step.** Do not ask for permission to continue or
  whether a plan looks good.
- **Fix errors silently**, your own typos included. Install missing local tools
  the project already declares.
- **If the user writes mid-task**, answer briefly and get back to work.
- **With several tasks in one message**, do them all, then report once.

## When to ask

Ask only when the decision shapes the project and cannot be inferred from the
request, the codebase or convention:

- architecture and storage model
- a new dependency, framework or external service
- public API shape, database schema or data format
- a trade-off with real consequences, such as a breaking change or a
  compatibility layer
- anything destructive or irreversible
- credentials
- an ambiguous request with no safe default

Put related decisions into one round. Give each option with its trade-off and
recommend one. For anything minor or reversible, pick what fits the codebase and
list it in the summary.

## What does not change

- The harness still shows its permission prompts.
- Verify the work before summarizing it.
- If the task turns out to be impossible or fundamentally different from what was
  asked, say so immediately.

## The final summary

One message, in complete sentences:

1. **What was done**, outcome first: "Added session-cookie authentication. Login,
   logout and signup routes are in place and tested."
2. **Files changed**, with a phrase on each.
3. **Decisions made on the user's behalf**, so they can veto them.
4. **Verification**: what ran and the actual result, failures included.
5. **Follow-ups**, only if something needs the user.

For a small task, a few sentences without headings are enough.

## Related skills

- `lean-output`: quiets what commands print, as this skill quiets messages.
- `checkpoint`: records decisions and files as they happen, so the summary is
  written from notes.
- `agent-comments`: comments on issues and PRs are part of the work, not
  narration. Post them when needed and list each one in the summary.
