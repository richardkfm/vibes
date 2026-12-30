---
name: github-releases
description: "Use when tagging a version or publishing a release."
version: 1.0.0
author: richardkfm/vibes
license: MIT
metadata:
  hermes:
    tags: [GitHub, Releases, Tags, Versioning]
    related_skills: [github-actions, github-docs, agent-comments, linear-issues, lean-output]
---

<!-- Generated from .claude/skills/github-releases/SKILL.md by scripts/sync_hermes_skills.py. Edit the source and re-run the script. -->
# GitHub Releases

Pushing a tag and publishing a release are public and, in practice,
irreversible: watchers are notified, caches and lockfiles record the tag, and
workflows may publish packages. So find the convention, choose the version,
write the notes and get a yes before the push.

## When to Use

Use when the user invokes /github-releases, asks to release, ship, publish, cut or tag a version, bump the version, write release notes or a changelog entry, make a pre-release or release candidate, or automate releases, even if they only say "tag it" or "ship v2".

## Find the repo's convention

```bash
git fetch --tags --quiet origin
git tag --sort=-v:refname | head -5      # v1.2.3 or 1.2.3? pre-release style?
gh release list --limit 5                # are tags published? drafts waiting?
ls CHANGELOG* HISTORY* NEWS* .github/release.yml 2>/dev/null
grep -rlE 'tags:|release' .github/workflows/ 2>/dev/null
git grep -nF '<last version, without v>' -- ':!*lock*' | head   # version files
```

What exists wins over this skill's defaults:

- **A release tool is configured** (release-please, semantic-release,
  changesets, goreleaser and the like): drive the tool by merging its release
  PR or adding the changeset. A hand-made tag corrupts its state.
- **A workflow fires on tags or `release` events**: read it. It decides whether
  pushing the tag is the whole release, and what else goes out with it.
- **Tag format, titles and signing** continue what is there. If `git cat-file
  -p <last-tag>` shows a signature, sign the new tag too (`-s`, not `-a`).
- **No tags yet**: start at `v0.1.0`, or `v1.0.0` when the project is already
  relied on in production.

## Work out the next version

```bash
last=$(git describe --tags --abbrev=0 origin/DEFAULT_BRANCH)
git log --oneline --no-merges "$last"..origin/DEFAULT_BRANCH
git diff --stat "$last"..origin/DEFAULT_BRANCH
```

Read the diff of the public surface too. Commit subjects under-report breaking
changes.

| Changed since the last tag | Bump |
|---|---|
| Something users rely on was removed, renamed or changed: API, CLI flag, config key, default, output format, minimum runtime | major |
| New capability, existing usage untouched | minor |
| Fixes, performance, docs, internals | patch |

Before 1.0 a breaking change bumps the minor instead. A release candidate
carries a semver suffix (`v2.0.0-rc.1`). If nothing user-visible changed, say
so instead of releasing. State the proposal with its reason in one line:
"v1.5.0: adds `--json` output (#212), nothing breaking".

When the version also lives in files (`package.json`, `pyproject.toml`, a
changelog), change them in a PR and merge it before tagging, so the tag points at
a commit that carries the new version. Use the ecosystem's bump command where one
exists (`npm version 1.5.0 --no-git-tag-version`) to keep lockfiles consistent.

## Write notes people can act on

GitHub's generated notes list merged PR titles. Use them as raw material, and
fetch them without creating anything:

```bash
gh api 'repos/{owner}/{repo}/releases/generate-notes' \
  -f tag_name=v1.5.0 -f target_commitish=DEFAULT_BRANCH \
  -f previous_tag_name=v1.4.2 --jq .body > generated.md
```

Name the last stable tag as `previous_tag_name`, or a final release that
follows release candidates lists only the changes since the last candidate.
Then write `notes.md` for a reader deciding whether to upgrade: two or three
sentences on what the release means for them, breaking changes with what to do
about each, upgrade steps, additions and fixes in user terms, and a link to the
full list. A changelog entry is the same text.

````markdown
Configuration moves from environment variables to one `app.toml`, and Node
18 is no longer supported. Startup is about twice as fast on large projects.

## Breaking changes
- **`app.toml` replaces the `APP_*` environment variables** (#231). Run
  `app migrate-config` once; it writes the file from your environment.
- **Node 20 or newer is required** (#236).

## Upgrade
1. Move to Node 20 or newer.
2. Install 2.0.0 and run `app migrate-config`.
3. Remove the `APP_*` variables from your deployment.

## Added
- `app check --json` for machine-readable output (#240)

## Fixed
- Crash when the cache directory is read-only (#228)

**Full changelog**: https://github.com/OWNER/REPO/compare/v1.4.2...v2.0.0
````

## Confirm before anything public

Before pushing the tag, show the user the version and its reason, the commit it
will point at (short SHA, subject, CI status), what the push sets off according
to the workflow files, and the notes. Then wait for a yes.

Skip the question only when the user has already given both the version and the
instruction to publish ("release v1.5.0 now"). "Prepare a release" or "what
should the next version be?" is neither. In an unattended run without that
go-ahead, stop here and leave the notes file and the exact commands.

## Tag and publish

```bash
git fetch origin
sha=$(git rev-parse origin/DEFAULT_BRANCH)   # the merged bump commit
gh run list --commit "$sha" --json workflowName,status,conclusion
git tag -a v1.5.0 "$sha" -m "v1.5.0"
git push origin v1.5.0
gh release create v1.5.0 --verify-tag --title "v1.5.0" --notes-file notes.md
```

- **CI is green on that exact commit** before the tag exists. If no runs are
  listed for it, check the merged PR's checks.
- **Annotated tag on an explicit SHA.** `git describe` skips lightweight tags,
  and naming the SHA avoids tagging whatever `HEAD` happens to be.
- **Push the one tag by name.** `git push --tags` publishes every local tag.
- **`--verify-tag`** makes `gh` refuse when the tag is not on the remote. Without
  it, `gh` silently creates a lightweight tag on the default branch.
- **`--draft`** when someone should review first or assets come later (`gh
  release upload`); publish with `gh release edit v1.5.0 --draft=false`. Always
  draft first under immutable releases: once published, assets and tag are
  locked, and only the title, notes, pre-release and latest flags can change.
- **`--prerelease`** for candidates and betas. **`--latest=false`** for a fix
  on an older line (v1.9.5 while v2 exists), so "Latest" stays put.

When a workflow creates the release from the tag, stop after the push and do
not run `gh release create` too. Watch the run (`gh run watch <run-id>
--exit-status`), then put the notes in place with `gh release edit v1.5.0
--notes-file notes.md`, plus `--draft=false` if the workflow left a draft.

## A published tag never moves

Clones and package caches keep the old target, so moving or recreating a pushed
tag leaves two different things named v1.5.0. With immutable releases GitHub
refuses, and the tag name cannot be reused even after the release is deleted.

When a release is wrong, fix forward: publish v1.5.1, edit the bad release's
notes to point at it, and yank or deprecate a package through its registry. If
the user asks for a tag to be deleted anyway, explain this first; the decision is
theirs. The one tag meant to move is a floating major tag such as `v1` in a repo
that publishes a GitHub Action.

## Verify

```bash
git ls-remote --tags origin 'v1.5.0*'    # the ^{} line is the commit: equals $sha
gh release view v1.5.0 --json tagName,isDraft,isPrerelease,assets,url
gh release list --limit 3                # "Latest" sits on the right release
gh run list --commit "$sha" --limit 5    # tag-triggered workflows finished green
```

Under immutable releases, `gh release verify v1.5.0` also checks the signed
attestation, and `gh release verify-asset v1.5.0 FILE` one downloaded asset.

Read the rendered notes once. Check that every expected asset is attached and not
empty, and that what the tag set off has landed, such as the new version in its
registry. Report the release URL, and update install instructions or docs that
name a version (`github-docs`).

Comment on shipped issues only if the user wants it or the repo does so already,
because each comment notifies people. Keep it to one quoted sentence, signed with
your own product name and the account owner (`agent-comments` has the rules):

```text
"Released in v1.5.0: https://github.com/OWNER/REPO/releases/tag/v1.5.0"
— Hermes Agent (agent) for Sam
```

## Automate it

Once releases recur, let a tag-triggered workflow build, attach assets and create
the release. Read [references/release-workflow.md](references/release-workflow.md)
when adding or reviewing one, and build it with `github-actions`.

Where `gh release` is unavailable, use `gh api` (`POST
/repos/{owner}/{repo}/releases`) or the release tools of a GitHub MCP server.
Tagging stays plain git.

## Related skills

- `github-actions`: writes, hardens and verifies the release workflow.
- `github-docs`: the version-bump PR, and README or docs that name a version.
- `agent-comments`: the format for comments on shipped issues.
- `linear-issues`: the same when the issues live in Linear.
- `lean-output`: release builds log a lot. Send logs to a file and grep.
