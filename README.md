# Skills

Small, composable skills for coding agents — Claude Code, Conductor, Cursor, and Codex.

### Quick install

```bash
node scripts/install.js
```

See the [full install docs below](#install).

## Glossary

- [`/diagram-plan`](#diagram-plan) - Turn a plan into Mermaid diagrams.
- [`/architect`](#architect) - Keep architecture and data-flow diagrams synced with the codebase.
- [`/diff-viewer`](#diff-viewer) - Review uncommitted changes side-by-side in a local browser UI.
- [`/e2e`](#e2e) - Deliver a feature end-to-end: design, review, plan, implement, test, review.
- [`/in-your-own-words`](#in-your-own-words) - Repeat back what you think the user wants, before doing it.
- [`/design-doc`](#design-doc) - Write a design doc for a proposed change, before any code gets written.
- [`/unslop`](#unslop) - Cut AI tells out of any piece of writing.
- [`/technical-writing`](#technical-writing) - Write and review docs, RFCs, PR descriptions, and commit messages to one layered standard.
- [`/research-first`](#research-first) - Research best-practice judgment calls against real sources, then implement the chosen option.

## Skill Details

### [`/diagram-plan`](skills/diagram-plan/README.md)

Turns a plan into Mermaid diagrams. Pass a plan as inline text or a file path; outputs whichever diagram types are actually useful (flowchart, sequence, ER, state), each with a one-sentence explanation.

Solves for plans that are hard to picture in prose — a diagram makes the shape of a change obvious before any code gets written. No implementation, no extra prose — just the diagrams.

### [`/architect`](skills/architect/README.md)

Scans the codebase and keeps system architecture and data-flow diagrams synchronized with the code. Writes them into a dedicated section at the bottom of `README.md` using `<!-- architecture-start -->` / `<!-- architecture-end -->` markers.

Solves for architecture docs that drift from reality — re-running updates the diagrams in place instead of leaving stale ones behind.

### [`/diff-viewer`](skills/diff-viewer/README.md)

Starts a local, zero-dependency web server showing uncommitted changes side-by-side — old on the left, new on the right, red/green highlights, light/dark toggle. The sidebar is a collapsible directory tree (like GitHub's PR view) split into Staged Changes and Changes sections, like an IDE's source control panel.

Solves for reviewing your own diffs somewhere roomier than a terminal. Opens automatically in your default browser, binds to `127.0.0.1` only, and only ever runs one instance per repo — launching it again replaces the previous instance instead of stacking up background processes.

<picture>
  <img alt="Diff viewer showing a side-by-side code diff with a collapsible file tree sidebar" src="skills/diff-viewer/media/screenshot.png">
</picture>

*Screenshot: Browser view of side-by-side diff with a collapsible file-tree sidebar, split into Staged and Changes sections.*

### [`/e2e`](skills/e2e/README.md)

Takes requirements through the full delivery cycle: writes a design doc, sends it to parallel subagents for review, triages their feedback, writes a finalized plan (invoking `/diagram-plan` for diagrams), implements it, adds a conservative set of E2E/integration tests around the happy path and key failure points, then runs a final review (`/code-review` if available, otherwise a simple review subagent).

Solves for non-trivial features that deserve real design review before code gets written — not a fit for quick fixes.

### [`/in-your-own-words`](skills/in-your-own-words/README.md)

Takes the user's most recent instructions (or inline text/a file path) and restates them in plain language, then lists the requirements split into what was actually said versus what's being assumed, plus any open questions. No implementation — it's a checkpoint before work starts, meant to catch misunderstandings while they're still cheap to fix.

### [`/design-doc`](skills/design-doc/README.md)

Takes a description of a change (inline, a file path, or the conversation so far) and produces a five-section doc — problem, approach, a system-architecture diagram, a data-flow diagram, and important design-decision callouts — then saves it to a file. Asks where the doc should live if the repo has no existing convention for it.

Solves for designs that get implemented before anyone's agreed on the shape of the change — writing it down first makes the architecture, the data flow, and the expensive-to-reverse decisions explicit and reviewable.

### [`/unslop`](skills/unslop/README.md)

Scans text against a numbered catalog of AI-writing patterns, then rewrites — AI vocabulary ("delve", "crucial"), em dashes used as punctuation, chatbot phrases, vague attributions, forced triads, abstract metaphor nouns, and more — while preserving meaning and the intended tone. Rule numbers are stable ids that other skills (like `/technical-writing`) cite directly, so a removed rule leaves a gap rather than renumbering the rest.

### [`/technical-writing`](skills/technical-writing/README.md)

Combines four layers: Diátaxis (pick one mode — tutorial, how-to, reference, or explanation — per document), Google developer style (sentence-level rules: talk to the reader as "you", active voice, sentence-case headings), the Simplified Technical English instruction rules (one instruction per sentence, length caps, direct commands), and Global English syntax (no ambiguous pronouns, no idioms, one name per thing). It also invokes the `unslop` skill on everything it touches, since that skill owns the AI-tell catalog.

Solves for docs that read fine in isolation but drift in voice and structure across a repo — this gives every doc the same backbone instead of reinventing conventions each time.

### [`/research-first`](skills/research-first/README.md)

Splits a task into mechanical instructions versus judgment calls — UX copy, naming, architecture patterns, security or performance practices — where the requester is trusting the agent to know the right answer. For each judgment call it's not already confident about, searches the web for reputable, current sources before deciding, then implements the chosen option and reports a short citation trail: the question, the decision, and the source.

Solves for decisions that get made on vibes because asking "do research if you're not sure" is easy to forget to say and tedious to repeat every time. Skips research for anything genuinely settled.

---

## Install

### Prerequisites
Node.js 18+

### Install all skills

**User-wide (all projects):**
```bash
node scripts/install.js
```

**Current project only:**
```bash
node scripts/install.js --project
```

### Install a single skill
```bash
node scripts/install.js diagram-plan
node scripts/install.js architect --project
```

### Target a specific agent

```bash
# Claude Code (default)
node scripts/install.js --target claude

# Conductor (same as Claude Code — Conductor runs Claude Code)
node scripts/install.js --target conductor

# Cursor
node scripts/install.js --target cursor

```

Flags can be combined:
```bash
node scripts/install.js architect --target cursor --project
```

### Updating

Re-run the same install command. Files that haven't changed are skipped; changed ones are overwritten. No manual cleanup needed.

### Usage per agent

| Agent | How to invoke |
|---|---|
| Claude Code | `/diagram-plan`, `/architect`, `/diff-viewer`, `/e2e`, `/in-your-own-words`, `/design-doc`, `/unslop`, `/technical-writing`, `/research-first` |
| Conductor | `/diagram-plan`, `/architect`, `/diff-viewer`, `/e2e`, `/in-your-own-words`, `/design-doc`, `/unslop`, `/technical-writing`, `/research-first` |
| Cursor | Type `@diagram-plan`, `@architect`, `@diff-viewer`, `@e2e`, `@in-your-own-words`, `@design-doc`, `@unslop`, `@technical-writing`, or `@research-first` in chat |

---

## Adding a skill

1. Create `skills/<name>/SKILL.md`
2. Add frontmatter with `description` and `allowed-tools` (Claude Code syntax — the installer transforms it per target)
3. Write the instructions in the body
4. Run `node scripts/install.js`

### SKILL.md template

```markdown
---
description: One-line description of what this skill does
allowed-tools: Read, Bash(find:*), Bash(grep:*)
---

Instructions for Claude to follow when this skill is invoked...
```

---

## How it works

Skills are plain markdown files. The installer copies them to the right location for each agent, transforming agent-specific frontmatter as needed:

| Target | Install location | Format |
|---|---|---|
| `claude` | `~/.claude/commands/` or `.claude/commands/` | `.md` with Claude frontmatter |
| `conductor` | `~/.claude/commands/` or `.claude/commands/` | `.md` with Claude frontmatter |
| `cursor` | `~/.cursor/rules/` or `.cursor/rules/` | `.mdc` with Cursor frontmatter |

No servers to start. No config to edit manually. The skill content is agent-agnostic — only the delivery format changes.

**Note:** `diff-viewer` bundles a `server.js` and `public/` assets alongside its `SKILL.md`. The installer above only copies `SKILL.md` into the flat `commands`/`rules` directories, so those bundled files won't be carried over by `node scripts/install.js`. For now, run `/diff-viewer` from within this repo (e.g. via the `.claude-plugin` plugin, which references `skills/diff-viewer/SKILL.md` directly), or install it manually by copying the whole `skills/diff-viewer/` folder into `.claude/skills/diff-viewer/`.
