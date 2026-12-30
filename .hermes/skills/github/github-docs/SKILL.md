---
name: github-docs
description: "Use when opening a PR or changing documented behavior."
version: 1.0.0
author: richardkfm/vibes
license: MIT
metadata:
  hermes:
    tags: [GitHub, Documentation, README, Pull Requests]
    related_skills: [agent-comments, humanize-language, github-actions, github-releases, linear-issues]
---

<!-- Generated from .claude/skills/github-docs/SKILL.md by scripts/sync_hermes_skills.py. Edit the source and re-run the script. -->
# GitHub Docs

The README and docs describe the project as it is now. The PR description
explains one change to whoever approves it or finds it later in `git blame`.
Who reviews the change and who is affected by it decide which one carries the
weight and how much to write.

For a plainly contained diff (a typo, a comment, formatting), skip steps 1 and
2: it gets a title and one or two lines in any repo.

Where `gh pr` is unavailable, use `gh api` (`-F body=@FILE` reads a body from a
file) or the GitHub MCP tools.

## When to Use

Use when the user invokes /github-docs, asks to open a PR, write its description, update the README or document a change, and whenever the agent is about to open or update a PR or has changed behavior, setup or configuration that a README describes, even if nobody mentions documentation.

## 1. Solo or team repo

If the user has said who reviews their PRs, that settles it. Otherwise check
once per session:

```bash
# HEAD is required: without a revision, a non-interactive shortlog reads stdin
git shortlog -sne --no-merges --since="6 months ago" HEAD
git ls-files | grep -iE '(^|/)(codeowners|contributing|pull_request_template)'
# Type {owner} and {repo} literally; gh fills them in
gh api 'repos/{owner}/{repo}' --jq '{owner: .owner.type, fork: .fork, default: .default_branch}'
# Substitute the default branch for main
gh api 'repos/{owner}/{repo}/branches/main' --jq .protected
gh api 'repos/{owner}/{repo}/rules/branches/main' --jq '[.[].type]'
```

It is a **team repo** if any of these holds:

- More than one person committed recently. Bots and agent identities count as
  whoever runs them.
- A CODEOWNERS file, PR template or CONTRIBUTING file exists.
- An Organization owns it, or the PR goes from a fork to someone else's repo.
- The default branch is protected, or its rules include `pull_request`.

Otherwise it is a **solo repo**. When the evidence conflicts, treat it as a
team repo.

## 2. Size the blast radius

```bash
git diff --stat origin/main...HEAD           # what changed against the default branch
git grep -n 'CHANGED_NAME'                   # users of a changed name in this repo
gh search code 'CHANGED_NAME' --owner ORG    # users in the organization's other repos
```

Answer two questions the line count cannot: who consumes what changed, and
does reverting the commit undo it? An applied migration, a published package,
deleted data or a variable renamed in a deployed environment outlive a revert,
which makes the change wide whatever its size.

| Radius | The diff touches | Solo repo | Team repo |
|---|---|---|---|
| **Contained** | Internals behind an unchanged interface, tests, comments, formatting | Commit message; one or two lines if there is a PR | Title plus one to three lines, no headings |
| **Visible** | Something a user or caller can observe (a new flag, endpoint, default, a fixed bug) while nothing existing breaks | README and docs in the same change; PR body of two to four lines | Three-heading PR description; README only if it describes the behavior |
| **Wide** | Something others depend on: public API, shared library, config keys or env vars, CI and build, schema, dependencies, auth, deploy config. Or anything a revert does not undo | README plus an upgrade note where users will see it; PR body states the break in its first line | Three headings with Risk expanded into Blast radius, Migration, and Rollout and rollback; README and config docs updated |

Size by the riskiest hunk: a one-line env var rename is wide, a 600-line
refactor behind an unchanged interface is contained. When torn between two
rows, take the larger.

## 3. Write the PR description

Without a PR, the commit message carries the what and why; go to step 4.

**With a PR template**, fill in its layout; `--body-file` and the API do not
insert it, so read the file. Keep its headings and order, tick only checkboxes
that are true, and write "n/a" with the reason under a heading that does not
apply. A wide change appends the wide sections the template lacks.

**Without a template**, a team PR uses three headings. This one is titled `Fix
last search page being dropped`:

```markdown
## What and why
Search returned an empty last page when the result count was an exact
multiple of the page size (#412). `page_count` used floor division; it now
rounds up.

## How it was verified
- New `test_last_page_exact_multiple` fails on main and passes here.
- `pytest tests/search -q`: 87 passed.
- Not checked against production data.

## Risk
Only `search/pagination.py` changes behavior. Revert to roll back.
```

- **Contained, or any solo repo**: no headings. A typo fix gets the body
  `Comment only; no behavior change.`, not a skeleton with one line under each
  heading.
- **Wide**: read [references/wide-change.md](references/wide-change.md) before
  replacing `## Risk` with `## Blast radius`, `## Migration` and `## Rollout and
  rollback`. It lists what reviewers need for each kind of wide change. When
  such a change affects no one, keep the headings at one line each.

Write for a reviewer who has seen none of the session:

- **Why before what.** Do not list files. Name one only to steer attention:
  "Start with `billing/proration.py`; the other 14 files are the mechanical
  rename."
- **Evidence, not assurances.** State what ran, what it showed and what was not
  run. "All tests pass and the change is fully backward compatible" is an
  assurance.
- **No session narration**, and no "as discussed". Keep a rejected alternative,
  in one line, only when the reviewer would otherwise propose it.
- **A title that states the outcome** in the repo's commit style (`git log
  --oneline -10`). On squash-merge repos it becomes the commit subject.

```bash
gh pr create --draft --title "TITLE" --body-file /tmp/pr-body.md
gh pr edit NUMBER --body-file /tmp/pr-body.md    # after pushes that change scope
```

- Keep the body file outside the working tree. An inline `--body` loses its
  backticks to the shell and turns `\n` into literal text.
- Open a draft unless the user asked for a ready PR. Code owners are requested
  once it is marked ready, and that is the user's call.
- Edit the description when later commits change the scope, the verification or
  the risk.

## 4. Update the README and existing docs

Solo repo: on every change to behavior, setup or usage. Team repo: only when
user-facing behavior, setup or usage changed. Put the docs in the same commit
or PR as the code, and find every place that describes what changed:

```bash
git grep -n -i 'OLD_NAME_OR_FLAG'   # README, docs/, .env.example, sample configs, CI, help text
```

- **Edit the section that covers the topic**; add one only when none fits. If
  there is no README, write a short one: what this is, a quick start that runs
  from a fresh clone, configuration with defaults, one or two examples.
- **Run what you write.** Run every command, check that paths exist, compare
  flags and defaults against `--help` or the code. Say what could not be run.
- **Match what is there**: heading levels, tables or lists, tone. Leave
  unrelated sections alone.
- **Describe the present.** No "New" or "Recently added". History belongs in
  the commit, the PR and `CHANGELOG.md` if the repo keeps one.

A solo repo that gains a `--timeout` flag gets one row in its options table,
not a "What's new" section:

```diff
 | `--depth N` | `2` | How many links deep to follow |
+| `--timeout SECS` | `10` | Give up on a URL after this many seconds |
```

## 5. Comments on the PR

A comment, review or reply posted through a person's account looks like theirs.
Keep it to one to three sentences, in double quotation marks, with a tag line
naming the agent (your own product name) and the account owner:

```text
"Fixed in a1b2c3d. The page count now rounds up, and the new test fails on main."
— Hermes Agent (agent) for Sam
```

`agent-comments` has the full rules. The PR description is not quoted or
tagged.

## 6. Keep out of all of it

- Reasoning, apologies, self-assessment and sales talk: "this should hopefully
  work", "seamless", exclamation marks, emoji the repo's docs do not use.
- Secrets and internals: tokens, connection strings, internal hostnames,
  customer data, absolute local paths. PR text is emailed to watchers, and
  editing it later recalls nothing. Use placeholders such as
  `postgres://USER:PASSWORD@HOST/db`.

## Related skills

- `agent-comments`: comments, reviews and replies on the PR or its issue.
- `humanize-language`: run the finished text through it.
- `github-actions`: a workflow change is always wide.
- `github-releases`: release notes are the third place documentation goes.
- `linear-issues`: the issue comment links to the PR instead of repeating it.
