---
name: humanize-language
description: Rewrites text so it reads like a person wrote it, stripping AI tells, formulaic structure, hedging and marketing sheen while keeping the meaning intact. Use when the user invokes /humanize-language, asks to humanize, naturalize or de-AI a text or to "make this sound less like ChatGPT", asks why their writing sounds robotic, generic or AI-generated, or wants any draft (email, blog post, docs, README, PR description, LinkedIn post, cover letter) to sound more natural, warmer or more like them. Also use on the agent's own prose whenever the user asks for writing that people will actually read.
---

# Humanize Language

The goal is writing that a specific person plausibly wrote, with a point of view.
It is not to fool detectors or to hide that an agent wrote something.

## Process

1. **Read the whole draft.** Write one sentence for yourself: what is this for, who
   reads it, and what should they do or feel afterwards?
2. **Find the stance.** Name the one or two things the author means, and rebuild
   the text around them. Swapping words sentence by sentence still sounds
   generated.
3. **Cut what does not serve that sentence.** Usually 10 to 30% goes, mostly
   openings, transitions and summaries.
4. **Fix structure before wording**: order of points, prose or bullets.
5. **Remove the tells** below, then add what is missing.
6. **Read it back in the author's voice.** Rewrite any sentence you would not say
   aloud to the reader.

Preserve the meaning strictly. Do not add claims, change facts or shift the level
of commitment ("we will" and "we hope to" differ). If the original is ambiguous on
a point that matters, flag it.

## Tells to remove

**Structure**
- An intro that announces the topic, three parallel points, a conclusion that
  repeats the intro. Put the strongest point first and drop the summary.
- Bullets that are full sentences making an argument. Merge them into prose.
- Triads in every paragraph ("fast, reliable, and scalable").
- Headers on short pieces.

**Phrases**
- "It's important to note that", "It's worth mentioning": just say the thing.
- "In today's fast-paced world", "In the ever-evolving landscape of": delete the
  sentence.
- "Whether you're a beginner or an expert": pick the actual audience.
- "delve", "tapestry", "landscape", "realm", "navigate", "unlock", "leverage",
  "robust", "seamless", "elevate", "foster", "crucial", "pivotal", "myriad".
- "In conclusion", "Overall", "Ultimately" as openers.
- "not only X but also Y", and "it's not X, it's Y" as a dramatic turn.
- "truly", "incredibly", "effortlessly".

**Rhythm**
- Sentences of uniform length. Let a long one build, then use a short one.
- More than one or two em dashes per page.
- Paragraphs that all have three or four sentences.

**Stance**
- Stacked hedges ("may potentially"). One hedge is honest, two are evasion.
- Weighing both sides and concluding "it depends". Say what the author recommends.
- Inflated praise ("Great question!", "This is a fantastic start").

## What to add

- **Specifics.** The actual tool, the actual number. If you do not know them, ask.
  Invented details are worse than vague ones.
- **A first-person moment** where the format allows it: what the author tried,
  noticed or got wrong. Only if it is true.
- **Looser form.** A sentence that starts with "And", a fragment, an aside. No
  manufactured typos or slang.
- **The author's register.** If the conversation holds samples of their writing,
  match the vocabulary and sentence habits.

These lists are for English. In other languages, look for the local equivalents.

## Output

Return the rewritten text, then two to four lines on the biggest changes and why.
Respect length limits and the conventions of the platform.

**Before:**
> In today's fast-paced digital landscape, effective communication is crucial.
> It's important to note that our new tool not only streamlines workflows but also
> fosters collaboration, enabling teams to unlock their full potential.

**After**, using a detail the user supplied:
> Our new tool cuts the busywork out of handoffs. The review queue that used to
> take a day now clears in an hour.

## Related skills

- `github-docs`: decides what a README or PR description has to cover. Run the
  finished text through this skill, and keep every fact, command and section.
- `agent-comments`: humanize only the wording inside the quotation marks. Never
  remove the marks or the tag that names the agent.
