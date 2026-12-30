# Troubleshooting workflow runs

Read this when no run appears after a push, a run fails for a reason that does
not reproduce locally, the push itself is rejected, or a workflow is too slow.

## No run appeared

Likeliest first:

- A `branches:`, `tags:` or `paths:` filter does not match what was pushed.
- The trigger is `workflow_dispatch` or `schedule` and the file is not on the
  default branch yet. To exercise it before merge, add a temporary
  `pull_request` trigger with the publishing steps guarded by `if:`.
- The file is invalid. The Actions tab shows the error; `actionlint` finds it
  faster.
- The PR has a merge conflict. `pull_request` workflows wait until it is
  resolved.
- Actions is disabled for the repo or fork, or a first-time contributor's run
  waits for a maintainer's approval.
- An event policy blocks the trigger, which is the default for
  `pull_request_target` in affected public repositories. See
  `privileged-triggers.md`.
- The push or PR came from a workflow using its own `GITHUB_TOKEN`. Events
  caused by that token start no new runs, and PRs it opens wait for approval.

## Fails in CI, passes locally

Send `gh run view RUN_ID --log-failed` to a file and grep it. For more detail,
`gh run rerun RUN_ID --failed --debug`. The usual differences:

- **Shallow clone.** Checkout fetches one commit and no tags. `git describe` and
  diffs against the base branch need `fetch-depth: 0`.
- **Files that exist only on a laptop**: untracked or ignored files, a local
  `.env`, a warm cache, globally installed tools.
- **`Resource not accessible by integration` (HTTP 403).** The token lacks a
  permission. Add that scope to the job's `permissions`. On a fork PR the token
  is read-only by design.
- **Missing secrets.** An unset secret expands to an empty string, and fork and
  Dependabot PRs receive none of the repository's secrets.
- **Environment.** A different tool version, a case-sensitive file system, a
  missing system package, `CI=true` changing a tool's behaviour.

## Worked before, fails without a change

- **The runner image moved.** `ubuntu-latest` switched to a newer Ubuntu release.
  Compare the image name in the "Set up job" step of a good and a bad run. Name
  the old version to unblock the repo, then fix the incompatibility.
- **An old action needs a retired Node.js version.** Runners no longer ship Node
  20 and use Node 24 for JavaScript actions. Update the action. For an action in
  the same repo, set `runs.using: node24`.
- **`gh actions-lock` reports a moved tag.** Find out why it moved before
  relocking: a repointed release tag can be an attack.

## Push rejected over the `workflow` scope

The token may not change files under `.github/workflows`. Tell the user: `gh auth
refresh -s workflow` for a `gh` login, or the Workflows permission on a
fine-grained token. Do not route around it.

## Slow runs

Measure first:

```bash
gh run view RUN_ID --json jobs \
  --jq '.jobs[] | .name, (.steps[] | [.name, .startedAt, .completedAt] | @tsv)'
```

Then fix the largest item:

- dependency install without a cache: use `cache:` on the setup action
- one long serial job that could be several parallel jobs
- a matrix wider than what the project supports
- superseded runs still running: add `concurrency` with `cancel-in-progress`
- a heavy job running on changes that cannot affect it: add a `paths:` filter,
  but never on a required check, because a skipped one blocks the PR
