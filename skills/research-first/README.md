# `/research-first`

Don't guess at best practice — look it up, then build it.

Takes a task (inline text, a file path, or the conversation so far) and splits it into mechanical instructions versus judgment calls — UX copy, naming, architecture patterns, security or performance practices — where the requester is trusting the agent to know the right answer. For each judgment call it's not already confident about, it searches the web for reputable, current sources (official docs, maintained style guides, or agreement across independent credible sources) before deciding, then implements the chosen option and reports a short citation trail: the question, the decision, and the source.

Solves for decisions that get made on vibes because asking "do research if you're not sure" is easy to forget to say and tedious to repeat every time. Skips research for anything genuinely settled — it only searches where confidence is actually in doubt. Not a replacement for `/e2e`; it grounds the judgment calls inside whatever task it's given, not a full design-review pipeline.

See [`SKILL.md`](SKILL.md) for the full instructions.
