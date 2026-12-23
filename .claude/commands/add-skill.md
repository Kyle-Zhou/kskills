---
description: Add a new skill to this repo — SKILL.md, README.md, plugin.json, and top-level README updates
allowed-tools: Read, Write, Edit, Bash(find:*), Bash(ls:*), Bash(node:*), Bash(npm:*)
---

This command only makes sense inside the `skill-workflow` repo itself — it wires a new skill into this repo's own structure (`skills/`, `.claude-plugin/plugin.json`, top-level `README.md`, `scripts/install.js`). Don't try to run it, or copy it, into another project.

Given a skill name and what it should do, do all of the following, in order. A skill isn't "added" until every doc below is updated — not just its own `SKILL.md`.

## Step 1 — Pick the name and confirm scope

Use kebab-case for the skill name (matches existing: `diagram-plan`, `architect`, `diff-viewer`, `e2e`). If the user's instructions don't make clear what the skill does, who invokes it, and when, ask before writing anything — this content drives Steps 2-5 word-for-word.

## Step 2 — Create `skills/<name>/SKILL.md`

```markdown
---
description: <one-line description, imperative, matches plugin.json later>
allowed-tools: <minimal tool list this skill actually needs, Claude Code syntax>
---

<Instructions for the agent to follow when this skill is invoked. Steps as ## headings, concrete enough that two different runs produce consistent output. State the output format explicitly in its own section if the skill produces structured output. State explicitly what the skill must NOT do — e.g. "do not implement", "do not ask a checklist of questions" — if that's a real risk.>
```

Look at `skills/architect/SKILL.md` or `skills/diagram-plan/SKILL.md` for the level of specificity expected: named steps, explicit output format, explicit non-goals.

## Step 3 — Create `skills/<name>/README.md`

```markdown
# `/<name>`

<One-line pitch, same tense/style as other skill READMEs.>

<1-2 paragraphs: what it does mechanically (inputs, outputs, side effects), then what problem it solves for and any constraint worth calling out (e.g. "no implementation", "asks before overwriting", single-instance behavior).>

See [`SKILL.md`](SKILL.md) for the full instructions.
```

If the skill ships files besides `SKILL.md` (a server, assets, scripts — like `diff-viewer`), add a note here that `scripts/install.js` only copies `SKILL.md` into the flat `commands`/`rules` directories, so those extra files need manual handling. Match the wording of the equivalent note at the bottom of the top-level README's Install section.

## Step 4 — Register the skill in `.claude-plugin/plugin.json`

Append to the `skills` array (keep existing entries in their current order):

```json
{
  "name": "<name>",
  "description": "<same one-line description as SKILL.md's frontmatter>",
  "path": "skills/<name>/SKILL.md"
}
```

## Step 5 — Update the top-level `README.md`

Three separate edits, all required:

1. **Glossary** (under `## Glossary`) — append one line, same order as `plugin.json`:
   ```
   - [`/<name>`](#<name>) - <short one-liner, imperative, no trailing period, matches siblings>
   ```

2. **Skill Details** (under `## Skill Details`) — append a subsection, same order, before the `---` that precedes `## Install`:
   ```markdown
   ### [`/<name>`](skills/<name>/README.md)

   <Same mechanical-description paragraph from the skill's own README.>

   <Same "solves for..." paragraph from the skill's own README.>
   ```
   Reuse the exact wording from Step 3's README rather than re-deriving it — they should read as the same text.

3. **Usage per agent table** (under `## Install` → `### Usage per agent`) — add the new skill to every row, keeping existing order:
   ```
   | Claude Code | `/diagram-plan`, `/architect`, `/diff-viewer`, `/e2e`, `/<name>` |
   | Conductor | `/diagram-plan`, `/architect`, `/diff-viewer`, `/e2e`, `/<name>` |
   | Cursor | Type `@diagram-plan`, `@architect`, `@diff-viewer`, `@e2e`, or `@<name>` in chat |
   ```

## Step 6 — Verify

Run `node scripts/install.js <name> --project` and confirm it reports `installed` (or `already up to date` on a rerun) with no errors. Run `npm test` only if `scripts/install.test.js` hardcodes skill names (check first — it currently uses synthetic fixtures, not the real `skills/` directory, so it normally needs no change).

## Step 7 — Report

List every file created or edited (`SKILL.md`, `README.md`, `plugin.json`, top-level `README.md`, and any install-test change) and confirm Step 6 passed.
