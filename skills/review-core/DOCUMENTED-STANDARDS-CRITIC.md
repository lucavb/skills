# Documented standards critic

Prompt contract for a **separate, blind subagent** on the **documented-standards** axis. Spawn it in parallel with other critics for substantive changes in either mode. Portable prompt guidance — not a registered runtime agent. Skip only a truly trivial change and record why on the scorecard.

## Build the prompt

Use the shared prompt skeleton in [BLIND-REVIEW.md](BLIND-REVIEW.md), not this file alone. Set `{ROLE}` to **Documented standards** and `{FOCUS}` to the role below. Include the complete source manifest (including `Standards sources`), ticket/AC, changed files, and intel facts; omit implementer rationale. Paste [EXPLORATION.md](EXPLORATION.md) into the prompt.

Also include:

- The `Standards sources` list from the manifest (read those files in `Repo` via exploration rules).
- The full **smell baseline** and **Binding rules** from [DOCUMENTED-STANDARDS.md](DOCUMENTED-STANDARDS.md#smell-baseline) — paste in full; the subagent has no other access.
- The **Critic brief** from [DOCUMENTED-STANDARDS.md](DOCUMENTED-STANDARDS.md#critic-brief).

## Role prompt

```text
Apply the documented-standards axis: conformance to discovered repo standards plus the smell baseline. Read every path on Standards sources before judging. Repo overrides suppress baseline smells where documented standards endorse the pattern.
```

## Output contract

- Every finding carries `Axis: documented-standards` and a severity (`blocker` / `major` / `minor` / `nit`).
- Documented breaches cite standard file + rule; baseline hits name the smell and quote the hunk.
- If nothing meets the bar, say so and list residual convention risks.
- Review set: follow [REVIEW-SET.md](REVIEW-SET.md) — tag each finding with its item; end with `Items covered` and `Items clean`.