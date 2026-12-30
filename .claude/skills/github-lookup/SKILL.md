---
name: github-lookup
description: Searches GitHub for existing repos that already solve a planned project or major feature before any code is written, then recommends one of five paths (depend on a repo, contribute the missing piece upstream, fork it, inline parts of its code, or build from scratch). Use when the user invokes /github-lookup, proposes building a new tool, library, service, CLI, bot or other project from scratch, asks whether something already exists or which library to use for a use case, or wants alternatives to a package. Also use before starting any nontrivial build the user has not already tied to a specific approach, even if they never ask for a search.
---

# GitHub Lookup

Before building a new tool, library, service or major feature, check what already
exists. A search takes minutes; a parallel implementation has to be written and
then maintained.

Skip this for small self-contained changes, and when the user has already chosen
the approach ("build this from scratch", "fork X and add Y").

## 1. Search

Use the plain name of the problem, then two or three synonyms:

```bash
gh search repos "CONCEPT" --sort=stars --limit=10 --archived=false
gh search repos "SYNONYM" --language=python --sort=stars --limit=10
```

Add a web search ("open source CONCEPT", "CONCEPT alternative") for projects that
GitHub ranks poorly. Without `gh`, use whatever GitHub search is available.

- **No results is not proof of absence.** Drop the language filter and try other
  names first.
- **GitHub leaves forks out of search results.** The live successor of a dead
  project is often a fork; add `--include-forks=true`.

## 2. Vet the best three to five

```bash
gh repo view OWNER/REPO --json stargazerCount,pushedAt,isArchived,licenseInfo,latestRelease
gh run list -R OWNER/REPO --limit 5      # does CI pass?
```

- **Maintenance**: pushed within about six months, recent release, not archived.
- **Adoption**: other people rely on it. Stars show popularity, not upkeep.
- **Responsiveness**: maintainers answer issues and PRs.
- **Weight**: no heavy or contested dependency tree.
- **Package**: the version on PyPI or npm matches the repo.
- **Fit**: a rough percentage of the need it covers.

**Settle the license before recommending fork or inline:**

| License | Meaning |
|---|---|
| Permissive (MIT, Apache-2.0, BSD) | Copying is fine with attribution: keep the license file and credit the source |
| Copyleft (GPL, AGPL) | Can force the same license onto the user's project. Flag it and let the user decide |
| None | No permission granted. Use it as a reference only |
| Several in one repo | Check the license of the specific files |

## 3. Recommend one path

| Match | Path |
|---|---|
| About 90% or better, maintained | **Depend** on it. If a piece is missing, **contribute** it **upstream** instead of keeping a parallel copy |
| Partial, license permits | **Fork** when most of the repo is wanted, **inline** specific files when only a part is |
| None, or ruled out by license or upkeep | **Build**, and state why in one line |

Present the shortlist with stars, last push, license and fit, then one
recommendation, and let the user choose. The paths differ in long-term cost.

> Found `acme/feedparse` (4.1k stars, pushed last month, MIT). It covers all but
> Atom 0.3 feeds. I recommend **depending** on it and opening an upstream issue for
> Atom 0.3. A fork is not worth maintaining for one format. OK?

## Related skills

- `silent-mode`: search silently, then ask about the recommendation once.
- `frugal-context`: grep a candidate repo before reading its files.
- `github-actions`: when the thing to build is CI, look for an existing action
  here first.
- `github-docs`: writes the PR description for an upstream contribution.
- `agent-comments`: how to sign an issue comment or reply to a maintainer.
