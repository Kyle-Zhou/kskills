---
description: Write a design doc for a proposed change — problem, approach, architecture/data-flow diagrams, and key decisions — and save it to a file
allowed-tools: Read, Write, Bash(find:*), Bash(grep:*), Bash(git log:*), Bash(git diff:*)
---

Write a design doc for a proposed change and save it to a file. Use this before implementing anything non-trivial — it's the document other people (or other skills, like `/e2e`) review before code gets written.

## Step 1 — Understand the change

Take the input as given: inline description, a requirements file path, or the conversation so far. If the target area, scope, or goal is genuinely ambiguous, ask one clarifying question — otherwise proceed on reasonable assumptions and state them in the doc.

Inspect the codebase enough to ground the doc in what already exists: relevant modules, existing patterns, naming conventions, anything the change will touch or replace. Use `find`, `grep`, and `Read` — don't invent components that don't exist.

## Step 2 — Write the doc

Produce exactly these five sections, in this order. No extra sections, no restating the brief.

### 1. Problem

Why this change is happening. 2-4 sentences: what's broken, missing, or costly today, and the concrete symptom that motivated the change. Skip generic framing — name the actual pain.

### 2. Approach

1-2 sentences. Pick whichever framing reads more naturally for this specific change — don't use both:

- **How we're solving it** — lead with the mechanism ("We add a queue between X and Y so that...")
- **What we're changing** — lead with the change itself, then how it resolves the problem ("Replace the synchronous call in X with... which removes the blocking wait that causes...")

### 3. System architecture (high-level diagram)

A `flowchart TD` Mermaid diagram scoped to this change: the components it touches or introduces, and how they relate to the rest of the system. Label arrows with the mechanism (HTTP, SQL, event, function call) when it matters. Use real names from the codebase — never generic labels like `ComponentA`. This is scoped to the change, not the whole codebase (see `/architect` for a full-codebase version).

### 4. Data flow (high-level diagram)

A `flowchart LR` Mermaid diagram tracing the specific flow this change adds or alters, end to end — from trigger (request, event, user action) through to its final effect (response, write, side effect). Use real function/endpoint names, not placeholders.

### 5. Important callouts (design decisions)

Bullet list of decisions worth flagging — only ones that are non-obvious or expensive to reverse later (data shapes, API boundaries, auth, backward compatibility, naming other code will depend on). For each: the decision, a one-line rationale, and the alternative considered if there was a real one. Leave this section short rather than padding it with obvious or trivially-reversible choices.

## Step 3 — Save the doc

Check for an existing convention (`docs/`, `design-docs/`, or `plans/` directory). If there's no obvious one, ask the user where the doc should live. Write it to a markdown file there, named for the change (kebab-case, e.g. `design-docs/queue-based-retries.md`).

## Step 4 — Report

Report the file path and a one-sentence summary of the problem and approach. Don't restate the whole doc.
