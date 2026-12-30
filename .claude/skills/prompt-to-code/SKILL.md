---
name: prompt-to-code
description: Turns a system prompt (agent instructions, persona, custom GPT or assistant config) into working code, a runnable app or agent where deterministic rules become schemas, tools, validators and orchestration and only genuine judgment stays in a much smaller prompt. Use when the user invokes /prompt-to-code, has a system prompt, custom GPT, assistant config or long block of LLM instructions and wants to "turn it into code", build an app, agent or bot from it, productionize it or make it reliable, or asks why their giant prompt keeps getting ignored or behaves inconsistently, even if they never use the word "code".
---

# Prompt to Code

Treat the prompt as a spec. Everything a function can check becomes code that
cannot be ignored. The prompt keeps only what needs a model: judgment, tone and
open-ended language work.

## Match the scope to the request

- **"Wrap this prompt in code"**: one script with a prompt file, the API call,
  schema validation and retries. Do not invent orchestration.
- **"Build an app from this GPT"**: all steps below, plus the interface that fits
  (CLI, HTTP endpoint, simple web UI).
- **"Why does my prompt keep getting ignored?"**: step 1 only. Report which rules
  belong in code and recommend a migration, before writing any.

## 1. Sort the prompt

Put every line into one bucket and show the user the result as a short table
before writing code:

| Bucket | Looks like | Becomes |
|---|---|---|
| **Identity and tone** | "You are a friendly support agent" | Stays in the small prompt |
| **Output rules** | "Respond only in JSON with fields x, y" | Schema, structured output, validation |
| **Workflow** | "First ask A, then check B, then do C" | Orchestration: states, steps, branches |
| **Routing** | "If billing, do X; if a bug, do Y" | Classifier step or explicit router |
| **Tool descriptions** | "You can look up orders" | Real tools with typed parameters |
| **Guards** | "Never reveal internal notes", "max 500 words" | Input and output validators |
| **Reference data** | Pasted FAQ, policies, price lists | Data files or retrieval |
| **Examples** | Sample dialogues | Test cases, plus a few kept as few-shot |

Flag contradictions and dead rules. Code forces a decision that the prompt let its
author avoid.

## 2. Decide what stays

Ask of each rule: **could a function check it?**

- "Always include a disclaimer": code appends it.
- "Ask for the account ID before discussing billing": a state machine or a required
  tool parameter.
- "Be warm but professional": stays in the prompt.

If the workflow has distinct stages (classify, gather, resolve, summarize), give
each its own short prompt, called by code.

## 3. Build it

Use the stack and model provider the project already has. With neither, default to
Python and the Anthropic SDK, or the Claude Agent SDK for an agent with many tools.
Take model IDs and API patterns from current documentation, not from memory.

```
project/
├── prompts/          # small per-stage prompts, as text files
├── schemas.py        # Pydantic models for every structured output
├── tools.py          # tool implementations and typed definitions
├── guards.py         # input and output validators
├── pipeline.py       # orchestration
├── data/             # reference data taken out of the prompt
└── tests/
```

- **Structured output**: request the schema through the API's structured output or
  tool use, then validate it. Do not parse free text with regex.
- **Tools**: what the prompt said about a capability becomes the tool's
  `description`.
- **Guards** run on every call. On a violation, retry once with the reason
  ("response was 812 words, limit is 500"), then fall back deterministically:
  truncate, refuse or escalate.
- **Access control is code.** "Never reveal internal notes" is safe only when the
  model never receives them.

## 4. Turn the examples into tests

Run the pipeline on each sample input and assert what can be checked: schema,
routing, guard behavior, required fields. Do not assert exact wording. Add a test
for every guard and every branch, and stub the model where the test is about code.

## 5. Report

Tell the user which rules are now enforced in code (with file references), what
remains in the prompt and why, the prompt size before and after, and which
contradictions need their decision. Do not resolve a real ambiguity silently.

## Related skills

- `github-actions`: run the tests on every change.
- `web-ux-design`: audit the web UI if the app gets one.
