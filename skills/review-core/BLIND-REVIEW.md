# Blind critics — roster and prompt shape

Reviewers are **blind**: ticket + diff + intel facts only — no implementer rationale.

The table below is a **roster**, not a mandatory checklist. It shows what is *possible* and usually *worth covering*. Pick the lenses that fit the change; skip what is clearly irrelevant; **spawn more** when a thread needs depth. Divert from the roster when you have a **good reason** (state it briefly in the scorecard).

**Alternatives is a default lens, not optional fluff.** Every review run must include a dedicated alternatives critic unless the diff is truly trivial (rename only, config bump, etc.; note skip on scorecard). For `mode: review`, the alternatives critic is **required** — the user wants to know if there is a cleaner, simpler, or more consistent implementation.

**Operational Reviewer is a separate default critic.** For substantive changes in either mode, spawn its own blind subagent in parallel with the other critics. Skip it only for a truly trivial change and record the reason on the scorecard. Use the dedicated [OPERATIONAL-REVIEWER.md](OPERATIONAL-REVIEWER.md) prompt; do not fold this role into another critic.

**Documented standards is a separate default critic** on the **documented-standards** axis. For substantive changes in either mode, spawn its own blind subagent in parallel with the other critics. Skip it only for a truly trivial change and record the reason on the scorecard. Use [DOCUMENTED-STANDARDS-CRITIC.md](DOCUMENTED-STANDARDS-CRITIC.md); do not fold repo standards or the **smell baseline** into Code quality.

## Roster

| Lens | Focus |
|------|--------|
| **Security** | AuthZ bypass, IDOR, token/identity binding, privilege escalation, blast-radius changes, multi-tenant ambiguity |
| **Code quality** | Clarity, types, error handling, transactions, nesting, dead paths — not repo documented standards (see Documented standards) |
| **Documented standards** | Discovered repo standards + smell baseline; dedicated [DOCUMENTED-STANDARDS-CRITIC.md](DOCUMENTED-STANDARDS-CRITIC.md) |
| **Bug introduction** | Regressions vs base, false branches of new conditions, races, soft-delete / restore asymmetry, silent data inconsistency |
| **Consistency** | Sibling flows, divergent predicates for the same concept, missing events/permissions siblings have |
| **Testing** | Coverage vs AC, mocks that fake success, untested false branches, e2e that never hits the new path |
| **Alternatives** | Simpler or more principled designs; align-with-sibling options; unnecessary branching/abstraction; what to swap now vs defer — not elegance for its own sake |
| **Operational Reviewer** | Production failure paths, connected behavior, realistic load, and the smallest safe fix; use the dedicated prompt |
| **AC / behavior** | Ticket AC vs code; FE-only clauses; wrong-entrypoint risk |
| **Hygiene** | Atomicity, scope, message alignment, history noise, repo log style |

Manifest lists commits → spawn dedicated hygiene critic; see [COMMIT-HYGIENE.md](COMMIT-HYGIENE.md). No commits in manifest → skip; note on scorecard. Working-tree: staged scope only per COMMIT-HYGIENE.md.

Specialized subagents (`security-review`, `bugbot`, explore-heavy consistency) are fine when they sharpen a lens — still **blind**, still severity-tagged.

**Minimum:** ≥2 independent critics with **distinct** lenses. On a non-trivial change, prefer enough lenses that security, bugs/regressions, tests, consistency, and **alternatives** are not all missing without reason.

## Intel (before and during)

Gather enough context to judge correctness — critics and the parent agent both dig:

- Ticket AC, comments, linked tickets, epic scope (FE vs BE ownership)
- Email/URL routing, FE consumers, glossary/error wiring (ask for sibling repo paths; prefer local **Read**)
- Sibling implementations in-repo the change should match or consciously diverge from
- Prior art on the resolved base (is this pre-existing?)
- When metadata references an upstream/downstream PR, shared event/API/schema, or dependency snapshot: linked contract and at least one consumer inspected before semantic or compatibility findings.

Pass useful intel **into** critic prompts as facts (paths, AC text, linked keys, and inspected linked-contract/consumer sources) — not as "the author meant X." If no such reference exists, pass N/A and the reason.

## Prompt skeleton

Use this shape for every reviewer. Replace `{ROLE}`, `{FOCUS}`, `{SOURCE_MANIFEST}`, and `{MODE}`.

```
You are an independent critical reviewer. Your role: {ROLE}.

Mode: {MODE}  (implement | review)
Repo: {FULL_REPO_PATH}
Source manifest:
{SOURCE_MANIFEST}
Ticket: {KEY} — {SUMMARY}
{PASTE DESCRIPTION / AC / LINKED TICKETS}

Changed files: {LIST}

Reference files for comparison (read in repo; do not assume parity is required):
- {SIBLING_OR_REFERENCE_PATHS}

Sibling checkouts (if provided — prefer local Read/Grep for source):
- {LOCAL_SIBLING_PATHS}

Intel already gathered (facts only, not author intent):
- {ROUTING / FE / LINKED TICKETS / PRIOR ART}

Focus your critique on: {FOCUS}

Rules:
- Code exploration: see EXPLORATION.md (Glob/Grep/Read; Shell only for tests/git/gh/installs)
- Gather more intel if needed to judge correctness (sibling flows, FE entrypoints, ticket links).
- Use the linked-contract and consumer facts supplied in Intel for semantic or compatibility findings; remain blind to implementer rationale.
- Do not assume the implementer's approach is correct.
- Severity-tag every finding: blocker / major / minor / nit.
- Cite file paths and line regions where possible.
- If the change looks sound, say so briefly — still list residual risks.
- Judge only observable behavior and code.
- More than one manifest (review set): follow REVIEW-SET.md and tag every finding with its item.
```

For the **Alternatives** lens, also require the critic to survey: sibling flows in-repo, align-with-existing-pattern options, smaller-invariant fixes, and whether the change invents unnecessary branching or abstraction. For each proposal — current approach, alternative, why superior *for this ticket*, swap-now vs defer, residual risk of keeping current. Details: [ALTERNATIVES.md](ALTERNATIVES.md).

Optional: `bugbot` subagent with `Diff: branch changes` and **Custom Instructions** repeating the blind rules and ticket AC.

## Omit from every prompt

- Root-cause narrative from the implementing agent
- "We chose X because Y"
- Anticipated rebuttals or accepted tradeoffs
- Plan-file reasoning

## Aggregate

1. Deduplicate overlapping findings.
2. Discard reviews of the wrong diff / unrelated files.
3. Note which roster lenses were skipped and why (one line is enough).
4. Pass the merged list to the tribunal **without** defending the implementation.
