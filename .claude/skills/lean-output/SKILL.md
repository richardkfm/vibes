---
name: lean-output
description: Keeps command and tool output small, because every byte a command prints lands in the context window and costs tokens. Prefers quiet flags, caps anything that can scroll, and routes verbose logs to a file that is grepped instead of dumped. Use when the user invokes /lean-output, asks to save tokens or context, complains that output is too long or noisy, or at the start of any long autonomous run involving builds, tests, linters, package installs or CI logs. Also use as soon as a command has flooded the context with output.
---

# Lean Output

One verbose test run can cost more context than an hour of conversation. Decide
how much a command may print before running it.

## Rules

1. **Use the quiet form first.** See the table below.

2. **Cap anything that can scroll**: `| tail -50` for failures, which usually
   print last, `| head -50` for listings.

   A pipeline returns `tail`'s exit status, not the command's, so a failing
   build piped to `tail` looks green. When pass or fail matters, use a log file
   or `set -o pipefail`.

3. **Send big logs to a file**, then grep it. Search the file again instead of
   running the build again.

   ```bash
   npm run build > /tmp/build.log 2>&1; echo "exit=$?"
   grep -n -i -m 20 'error\|fail' /tmp/build.log
   ```

4. **Ask for the verdict** when that is all you need: `cmd > /dev/null 2>&1; echo
   $?`, `grep -c PATTERN FILE`, `wc -l FILE`.

5. **Test one hypothesis with one narrow command** instead of dumping state
   "just in case". After an edit, `git diff --stat` shows the scope.

6. **Rerun only the failing test**, by its full path:
   `pytest tests/api/test_auth.py::test_login`.

7. **Never print a bare `env`.** It pulls secrets into the transcript. Use `env |
   grep -i PREFIX`.

8. **Report the finding, not the output.** Cite the file and line.

## Quiet forms

```bash
# Python
pytest -q -x --tb=short
mypy . 2>&1 | tail -30
ruff check --output-format=concise .
black --check --diff . 2>&1 | head -20
pip install --quiet PACKAGE

# JavaScript and TypeScript
npm ci --no-audit --no-fund --loglevel=error
npm test --silent                          # also: yarn --silent, pnpm --silent
tsc --noEmit 2>&1 | tail -20
eslint --quiet . 2>&1 | tail -20           # errors only
npx vitest run --reporter=dot
npx jest --silent

# Rust
cargo check --quiet
cargo test --quiet 2>&1 | tail -30
cargo clippy --quiet --no-deps 2>&1 | tail -20

# Go
go vet ./... 2>&1 | tail -20
go test ./... 2>&1 | tail -30

# JVM and make
mvn -q test
gradle -q test
make 2>&1 | tail -30

# Git, CI and infrastructure
git log --oneline -20
gh run view RUN_ID --log-failed > /tmp/ci.log 2>&1
terraform plan -no-color -detailed-exitcode > /tmp/plan.log 2>&1; echo "exit=$?"  # 0 none, 1 error, 2 changes
kubectl get pods -o name
docker ps --format '{{.Names}}'
helm list --short
```

## Exception

If capped output hides the actual error, widen the window until you can see it.
A wrong answer saves nothing.

## Related skills

- `frugal-context`: the same thrift for reading files.
- `checkpoint`: record the quiet commands that work for this project.
- `radical-compression`: carries a log's path across cycles, not its contents.
- `github-actions`: when the fix belongs in the CI workflow itself.
