---
name: repo-map
description: Builds and maintains a compact cached map of the repository (an annotated tree with module one-liners, entry points, and conventions, kept in .repo-map.md) so navigating a big codebase costs one small read instead of a fresh exploration every session. Use when the user invokes /repo-map, asks for a map, overview, tour or visualization of the repo structure or how the codebase is organized, or at the start of work in a large unfamiliar repository. Also use whenever a .repo-map.md already exists, reading it before any other exploration.
---

# Repo Map

A map of about 100 lines, read once per session, answers "where would X be?"
without exploring the tree again.

## Use an existing map

If `.repo-map.md` exists at the repo root, read it first and go straight to the
paths it names. Explore live only where it has no answer, and add what you learn.

The header records the commit it was built at. If `git rev-list --count
SHA..HEAD -- DIR` shows more than a handful of commits in the area you need, or
git does not know the SHA, check that area live.

## Build the map

Get the skeleton from git, not from file contents:

```bash
# Directory shape with file counts
git ls-files | cut -d/ -f1-2 | sort | uniq -c | sort -rn | head -40
# Entry points and manifests
git ls-files | grep -E '(^|/)((main|index|app|cli)\.[a-z]+|package\.json|pyproject\.toml|Cargo\.toml|go\.mod)$' | head -40
# Languages
git ls-files | grep -oE '\.[A-Za-z0-9]+$' | sort | uniq -c | sort -rn | head -15
```

Then read only the manifests and the top-level README, and write
`.repo-map.md`, 150 lines at most:

```markdown
# Repo map, built at a3f8d2c, 2026-08-16

## What this is
Python API service for user management. FastAPI, SQLAlchemy, Postgres.
Run with `uvicorn app.main:app`, tests with `pytest -q`.

## Layout
- `app/api/` (42 files): HTTP layer; routes in `routes/`, one file per resource
- `app/core/` (28 files): domain logic; start at `core/engine.py`
- `app/db/` (15 files): migrations and query builders; schema in `db/schema.sql`
- `web/` (83 files): React frontend, talks only to `app/api`
- `tools/` (7 files): one-off scripts, safe to ignore for product work

## Entry points
- server: `app/main.py` → `core/engine.py`
- CLI: `tools/cli.py`
- tests: `pytest -q` from the root; e2e in `web/e2e/` needs a running server

## Conventions and gotchas
- errors go through the `core/errors.py` helpers
- `app/legacy/` is frozen: bug fixes only
- migrations must be backwards-compatible (zero-downtime deploys)
```

Record where things live and where to start reading, not how they work. In a
monorepo, list each workspace with its purpose and who uses it. In a data
project, say where pipelines are scheduled and where artifacts go.

## Maintain it

- **Fix a wrong or missing line as soon as you notice it**, and update the SHA in
  the header (`git rev-parse --short HEAD`). Commit it with the change that
  prompted it. Rebuild only when the structure has really shifted.
- **Prune as you add.** Explanations for people belong in the README.
- **If the repo is not the user's to add files to**, keep the map untracked:
  `echo .repo-map.md >> "$(git rev-parse --git-path info/exclude)"`.
- **The code wins.** Verify every change against the real files, and correct the
  map when it disagrees.

## Show it to the user

When the user wants to see the structure, render the same data as a Mermaid
diagram of the top-level modules and their dependencies, or as an ASCII tree
where Mermaid does not render. Send large diagrams as a file.

## Related skills

- `frugal-context`: search inside the directory the map points to.
- `checkpoint`: note the map's path and SHA in the state file.
- `lean-output`: cap the listings used to build the map.
- `github-docs`: for structure that people need explained in the README.
