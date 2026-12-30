# Privileged triggers and fork pull requests

Read this before writing or changing a workflow that uses
`pull_request_target`, `workflow_run` or `issue_comment`, and whenever fork
pull requests are supposed to reach secrets or a write token.

## Why these triggers are different

`pull_request` runs the PR's merge commit, so a fork gets a read-only token and
no secrets. The three triggers above take the workflow file from the default
branch and run it with the base repository's secrets and a token that can have
write access. An outsider causes the event by opening a PR or writing a
comment. That is safe only as long as nothing but default-branch code executes.

## How it goes wrong

A "pwn request" fetches code from the PR and then executes something from it.
"Execute" covers anything the fetched tree controls:

- checkout with `ref: ${{ github.event.pull_request.head.sha }}`,
  `refs/pull/<n>/merge` or `repository:` set to the fork, followed by install,
  build, test or lint. `npm install` runs lifecycle scripts; a Makefile, a
  tool's config file or a plugin list is code too.
- `git fetch` or `gh pr checkout` of the PR in a `run:` step.
- downloading an artifact from the fork's `pull_request` run and running it.
- pasting PR text into a script, which needs no checkout at all.

## Decide in this order

1. **Stay on `pull_request`** and skip the secret-dependent steps for forks:

   ```yaml
   if: >-
     github.event_name != 'pull_request' ||
     github.event.pull_request.head.repo.full_name == github.repository
   ```
2. **Split the work.** An unprivileged `pull_request` workflow runs the fork's
   code and uploads its results as an artifact. A `workflow_run` workflow
   downloads the artifact and only reads it: posts the comment, sets the label.
   It validates what it reads (a PR number is digits only) and passes text
   through a file or `env`, not the command line.
3. **Use `pull_request_target` without any PR code** for jobs that need only the
   event itself: labeling, triage, a welcome comment.
4. **Anything beyond that is the owner's decision.** Describe the risk in the PR
   and wait for it.

## GitHub's guard rails

Each has an opt-out. Do not add one unless the owner says so.

- **`pull_request_target` is blocked by default in affected public
  repositories.** Private and internal ones are not affected. When such a
  workflow does not run, the owner has to allow it in the repository's or
  organization's Actions event policy, which can name single workflow files.
  Policy insights lists the blocked runs.
- **`actions/checkout` refuses fork PR code** under `pull_request_target` and
  `workflow_run` unless `allow-unsafe-pr-checkout: true` is set. It does not see
  `git fetch`, `gh pr checkout` or artifact downloads.
- **The cache is read-only for low-trust triggers.** Saves fail with a warning.
  Setting `cache-mode: write` brings the cache-poisoning risk back.

Also give every job the least `permissions` and only the secrets it needs, and
keep self-hosted runners off workflows an outsider can trigger.

Sources: "Securely using pull_request_target" in GitHub Docs, and "Preventing
pwn requests" from GitHub Security Lab.
