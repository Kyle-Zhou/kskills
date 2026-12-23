# `/design-doc`

Write a design doc for a proposed change, before any code gets written.

Takes a description of a change (inline, a file path, or the conversation so far) and produces a five-section doc — problem, approach, a system-architecture diagram, a data-flow diagram, and important design-decision callouts — then saves it to a file. Asks where the doc should live if the repo has no existing convention for it.

Solves for designs that get implemented before anyone's agreed on the shape of the change — writing it down first makes the architecture, the data flow, and the expensive-to-reverse decisions explicit and reviewable.

See [`SKILL.md`](SKILL.md) for the full instructions.
