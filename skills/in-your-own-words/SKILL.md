---
description: Restate the user's last instructions in your own words and list the requirements. Await their approval before starting work.
allowed-tools: Read, Bash(find:*), Bash(grep:*)
---

After the user gives instructions, restate what you understand them to want and the requirements you're working from — before writing any code, editing any files, or otherwise starting work. This is a comprehension checkpoint, not a summary for its own sake: it catches misunderstandings while they're still cheap to fix.

## Step 1 — Identify the instructions

If text or a file path was passed to this skill, use that as the instructions to restate. Otherwise, use the most recent substantive request from the user in the current conversation — not an earlier one that's already been completed or superseded.

## Step 2 — Restate in your own words

Paraphrase the request in plain language. Don't quote it back near-verbatim and don't just reorder their sentences — if you can't restate it without echoing their phrasing, you probably haven't actually understood it yet; reread it first.

Keep this to 1-3 sentences: what they want to happen, and why (if a reason was given or is obvious from context).

## Step 3 — List the requirements

Enumerate as bullets, split into two groups:

- **Stated** — requirements, constraints, or acceptance criteria the user actually said, each as a short bullet.
- **Assumed** — anything you're inferring because it wasn't said explicitly but is needed to proceed (defaults, scope boundaries, which files or areas are in play). Mark these clearly as assumptions, not facts.

Omit either group if it's empty — don't write "None" as a bullet.

## Step 4 — Flag open questions

If anything is genuinely ambiguous, or you're making a judgment call that could reasonably go another way, list it separately from the assumptions above. Keep this short — don't manufacture questions just to look thorough.

## Step 5 — Stop

Do not start implementing, editing files, or running commands beyond what Step 1 needed to locate the instructions. Wait for the user to confirm or correct before proceeding.

## Output format

```
## What I understand
<1-3 sentences>

## Requirements
- Stated: ...
- Assumed: ...

## Open questions
- ...
```

Omit any heading that would have nothing under it.
