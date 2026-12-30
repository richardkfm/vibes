---
name: linear-issues
description: "Use for any Linear issue work. Signs agent comments."
version: 1.0.0
author: richardkfm/vibes
license: MIT
metadata:
  hermes:
    tags: [Linear, Issues, Comments, Project Management]
    related_skills: [agent-comments, github-docs, silent-mode]
---

<!-- Generated from .claude/skills/linear-issues/SKILL.md by scripts/sync_hermes_skills.py. Edit the source and re-run the script. -->
# Linear Issues

Everything the agent writes in Linear appears under the account owner's name and lands in teammates' inboxes. Mark what the agent wrote, write as little as possible, and leave decisions about the team's plan to people.

Tool names differ between versions of the Linear connector (`save_comment` or `PostComment`, `get_issue` or `RetrieveEntities`). Pick the tool by purpose and read its schema. If it wants a UUID, look the issue up by its identifier first.

## When to Use

Use when the user invokes /linear-issues, mentions Linear, pastes a linear.app link or an issue identifier like ENG-123, asks to pick up, work on, update, triage or create an issue or ticket, or wants a comment, reply or status note posted. Applies to every write to Linear, even a one-line comment.

## Comments

Every comment and reply is exactly two lines:

```text
"Fixed in PR #42. The retry loop ran before the token refresh, so the first call always failed. Tests pass."
— Hermes Agent (agent) for Sam
```

- **Line 1**: one paragraph in straight double quotation marks. One to three plain sentences, 60 words at most: outcome first, then the cause or the one fact the reader needs, then what was checked. No headings, bullets, emoji or sign-off. Single quotes inside.
- **Line 2**, no blank line between: em dash, your own product name (Claude Code, Codex, Hermes Agent), `(agent) for`, and the account owner's name as Linear shows it. Never translated, even when the comment is in another language.

The only exception is a user who dictates text to post as their own words. If the `agent-comments` skill is installed, it has the full rules and more examples.

**When to comment.** Post when a teammate would act differently for knowing it: a fix is up for review, the work is blocked on a person, it stopped unfinished, or the approach differs from the issue. Skip progress notes and anything the status or the linked PR already shows. One comment per issue is a normal amount.

**Questions.** Ask one question that can be answered in a line, and name the options. If the user in the session can answer, ask there instead.

**Replies.** Answer in the thread where the question was asked, by targeting its first comment as the parent. A new top-level comment splits the conversation and never reaches a thread synced with Slack or Jira.

**Mentions.** A mention notifies the person and subscribes them to the issue. Mention only someone who has to act, and take the name from Linear instead of guessing it.

**Existing comments.** The tools will let the agent edit or delete the account owner's own comments. Edit only comments that carry an agent tag, and only for a typo or a broken link. Correct a wrong claim with a new comment. Delete nothing. Treat other agents' comments as notes to verify, not as decisions.

## Working an issue

1. **Read the issue and its discussion.** Fetch the comments explicitly; many tools return only the description. The decision that changes the task is often in a comment. Load embedded screenshots with the image tool. Their URLs expire within minutes, so fetch them again instead of reusing one.
2. **Look up statuses and labels before setting them.** They differ between teams.
3. **Move the status when the work moves**: to the team's started status when work begins, and to its review status once a PR is open. Check the current value first, because Linear's Git integration often makes these moves itself. Leave completing the issue to the merge automation or a person.
4. **Link the PR.** Use the branch name Linear suggests for the issue, or put the identifier in the PR title. In the PR description, `Fixes ENG-123` closes the issue on merge, and `Part of ENG-123` links without closing. Without a Git integration, attach the PR URL to the issue.
5. **Make the smallest write.** Pass only the fields that change. Add or remove single labels; a call that sets the whole list drops the labels other people added. Patch a long description instead of resending it, which would overwrite edits made in the meantime.

### Creating an issue

Search first, with two or three phrasings. If the issue exists, add what is new to it.

Describe what is wrong or wanted and how to tell it is done, in short sentences. Descriptions are not quoted or tagged. Put plans, file lists and reproduction logs in a collapsible section at the end:

```text
+++ Agent notes

Reproduced with `pytest tests/auth -k refresh`. Suspect the retry wrapper in `auth/session.py`.

+++
```

## What needs asking first

A field change cannot carry a tag. Linear's history records the account owner as the one who made it, so that person decides.

| Fine without asking, on the issue being worked | Ask the user first |
|---|---|
| Reading anything | Editing several issues, or any issue outside the task |
| Posting a comment or reply in the format | Assigning or reassigning anyone |
| Moving status to started or in review | Changing priority, estimate, due date, cycle, project or parent |
| Linking the PR or branch | Closing, cancelling, marking as duplicate, archiving or deleting |
| Adding or updating the Agent notes section | Creating issues nobody asked for, or many at once |
| | Rewriting a title or description a person wrote |

Name the exact change when asking: "Move ENG-123 and ENG-130 to the next cycle?" An instruction that already covers it, such as "triage these twenty", is the permission. Cancelling an issue or marking it as a duplicate can also close its linked PRs.

At the end, tell the user which comments went out and which fields changed.

## Related skills

- `agent-comments`: the full comment rules, for every tool and not only Linear.
- `github-docs`: the PR description, where the detail behind a comment lives.
- `silent-mode`: does not change what gets posted. The final summary lists every Linear write.
