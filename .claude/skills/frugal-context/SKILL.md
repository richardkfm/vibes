---
name: frugal-context
description: Reads and searches a codebase economically so exploration does not eat the context window. Greps before reading, reads slices instead of whole files, and never re-reads what is already in context. Use when the user invokes /frugal-context, asks to save tokens or context, says sessions run out of context too fast, or at the start of any autonomous task that involves exploring an unfamiliar or large codebase, including monorepos and repos with very long files.
---

# Frugal Context

Every file you read is paid for again on each later model call. Look things up
in the cheapest way that answers the question.

## Search funnel

Stop at the first step that answers the question:

1. **Find the file.** Glob `**/auth*`, or `git ls-files | cut -d/ -f1-2 | sort -u
   | head -40` for the layout.
2. **List the files that mention it.** `rg -l 'symbol' src/`, with `--type py` to
   filter by language.
3. **See the usage.** `rg -n 'symbol' -C 2 -m 5 src/`, at most five matches per
   file.
4. **Read a slice.** About 50 lines around the line number from step 3.
5. **Read the whole file** only when it is short (under about 200 lines) or the
   task is about the file as a whole, such as a schema or a config.

Always give `rg` a path (`.` or a directory). Without one it searches stdin when
stdin is a pipe, which is how many agent harnesses run commands, and the call
hangs until it times out.

## Rules

- **Do not re-read what is in context.** After an edit, the tool's output
  confirms the change. Re-read only after a compaction.
- **Follow an import only when the task needs it.** "The fix touches it" is a
  reason; "might be relevant" is not.
- **Batch independent lookups** into one parallel round.
- **Treat docs and configs the same way.** Grep for the section or key first.
- **Use go-to-definition or symbol search** where a language server or `ctags` is
  available: one definition instead of twenty hits.
- **Cite `path/to/file.ts:123`** and describe the behavior in a sentence instead
  of pasting code.

## Useful searches

```bash
# Definitions
rg -n '(def|class)\s+NAME\b' --type py .
rg -n '(function|const|let|class)\s+NAME\b|\bNAME\s*[=:]' --type ts --type js .
rg -n '^\s*(pub(\([a-z]+\))?\s+)?(async\s+)?(fn|struct|enum|trait)\s+NAME\b' --type rust .
rg -n '^func\s+(\([^)]*\)\s+)?NAME\b' --type go .

# Environment variables
rg -l 'os\.environ|process\.env|getenv' .

# Entry points
git ls-files | grep -E '(^|/)(main|app|index|cli|__main__)\.[a-z]+$' | head -30
```

## When breadth is needed

For a rename or an audit, plan from counts and file lists (`rg -c`, `rg -l`), then
open files one at a time as you change them. For a large research sweep where only
the conclusion matters, delegate to a subagent if the harness has them.

## Exception

If you are guessing about code you chose not to read, stop and read it. Save on
how you look things up, never on whether you verify what the change depends on.

## Related skills

- `lean-output`: the same thrift for command output.
- `repo-map`: if the repo has a `.repo-map.md`, read it before searching.
- `checkpoint`: keep the `file:line` references you found.
