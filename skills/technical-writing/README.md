# `/technical-writing`

Write and review docs, RFCs, readmes, PR descriptions, and commit messages against one layered standard.

Combines four layers: Diátaxis (pick one mode — tutorial, how-to, reference, or explanation — per document), Google developer style (sentence-level rules: talk to the reader as "you", active voice, sentence-case headings), the Simplified Technical English instruction rules (one instruction per sentence, length caps, direct commands), and Global English syntax (no ambiguous pronouns, no idioms, one name per thing). It also invokes the `unslop` skill on everything it touches, since that skill owns the AI-tell catalog.

Solves for docs that read fine in isolation but drift in voice and structure across a repo — this gives every doc the same backbone instead of reinventing conventions each time.

See [`SKILL.md`](SKILL.md) for the full instructions.

Forked from [`cursor/plugins`](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md) (`pstack` plugin, MIT, © 2026 Lauren Tan) — see [`THIRD_PARTY_NOTICES.md`](../../THIRD_PARTY_NOTICES.md).
