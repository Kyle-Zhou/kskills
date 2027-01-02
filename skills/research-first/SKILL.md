---
description: Before implementing a task that hinges on a best-practice judgment call (UX, naming, architecture, security, performance), research reputable current sources instead of reciting memorized training data, then implement the chosen option with citations
allowed-tools: Read, Write, Edit, Bash(find:*), Bash(grep:*), WebSearch, WebFetch
---

Take a task as given (inline text, a file path, or the conversation so far). Some tasks contain a mechanical instruction — do exactly this, change exactly that. Others contain a judgment call the requester is trusting you to get right: the best UX copy, the right naming convention, the accepted security practice, the idiomatic pattern for a library. For those, ground the decision in real sources before acting instead of defaulting to whatever sounds plausible.

## Step 1 — Identify the judgment calls

Read the task and separate it into parts:

- **Mechanical** — explicit, unambiguous instructions (exact text given, exact file named, exact value specified). Nothing to research here.
- **Judgment calls** — anything where the task names a goal or a vibe ("best UX for this", "idiomatic way to do X", "the secure way to handle Y") rather than a specific answer, and more than one plausible option exists.

If the whole task is mechanical, skip straight to Step 5 — this skill has nothing to add.

## Step 2 — Decide what actually needs research

For each judgment call, ask: would a person who does this professionally recognize this as settled, stable practice, or does it vary by context, change often, or rely on a primary source you can't actually cite? Flag it for research only if the honest answer is "I'm not certain this is still right" or "this is the kind of claim that should have a source." Don't research things that are genuinely settled and stable — that wastes a search on a question that was never in doubt.

## Step 3 — Research the flagged items

For each flagged judgment call, use `WebSearch`/`WebFetch` to check it against current, reputable sources: official documentation, maintained style guides (platform HIG, Nielsen Norman Group, MDN, language/framework maintainers), or, lacking an authoritative single source, agreement across multiple independent credible ones. Skip thin SEO content and year-old blog posts that just restate the same claim without evidence. Note it plainly if sources disagree, and say which one is more authoritative or more applicable to this codebase's context.

## Step 4 — Decide and record the reasoning

For each researched item, pick the option that fits this specific codebase and audience — not necessarily the single most popular answer if context points elsewhere — and write one line: the decision, and the source(s) that informed it. Keep this terse; it's a citation trail, not an essay.

## Step 5 — Implement

Make the change using the decisions from Step 4 (and the mechanical parts from Step 1 unchanged). Follow the codebase's existing conventions for structure, naming, and style. If the task was a question rather than a change request, skip implementation and give the recommendation instead.

## Output format

```
## Researched
- <question> → <decision> (source: <source>)
- ...

## Implemented
<one or two sentences on what changed, or the file(s) touched>
```

Omit the "Researched" section if Step 1 found nothing to research.

## Non-goals

- Don't research claims you can already back with a real, current source from memory — only search where you're actually unsure.
- Don't turn this into a full design-review pipeline — for non-trivial features needing a design doc, subagent review, and a test plan, use `/e2e` instead; this skill only grounds the judgment calls inside whatever task it's given.
- Don't pad the output with a transcript of the search process — report the decision and its source, not the search itself.
