# Tribunal continuity

**Continuity** — Steps 1→7 run in one session until delivery and release finish or the user scopes out. A tribunal **session** starts when [review-tribunal](SKILL.md) is invoked and ends at Step 7 or an explicit stop.

## While continuity holds

- Step 1 complete → [simple PR check](../review-core/TRIVIAL.md) → Step 2 in the same session.
- Step 2 complete → review-core Steps 3–5 (**light** or **full** per the check) without asking the user to upgrade.
- Revised scorecard → Step 6 delivery → Step 7 release in the same session.
- Show the tribunal checklist from [SKILL.md](SKILL.md); update it as steps complete.

Invocation implies a finished tribunal (scorecard + delivery), not a preview.

## Light vs full

After the pinned diff exists, run the **simple PR check** in [TRIVIAL.md](../review-core/TRIVIAL.md). Record stats and rationale on the scorecard; spawn the critic roster that matches the path.

**Full tribunal** is the default. **Light tribunal** only when the check passes.

Host reminders to pick the “lightest workflow” authorize light tribunal **only** when the simple PR check passes. Otherwise run full tribunal — host hints do not shorten review-core for wide, breaking, or unclear PRs.

## Orchestrator

Coordinate intake, spawn **parallel blind subagents** per path ([review-core Step 1](../review-core/SKILL.md)), adjudicate tribunal, run adversarial validation. On **full** tribunal you are not a substitute for the critic pool (no single-agent ad-hoc review in place of parallel critics).

## Live API

For `github-pr`, read pin, diff, and commits via **`gh` or GitHub MCP** — equivalent [live API](PR-SOURCE.md#pin) routes when both supply the same fields. Then complete **Locate → Choose source** in [PR-SOURCE.md](PR-SOURCE.md). Live API intake alone does not complete Step 1.

## Blocked

Stop only at a real blocker. Name the step, what failed, and what remains.

| Blocker | Not a blocker |
|---------|----------------|
| No live API route can verify pin before and after diff | `gh` denied while MCP supplies pin/diff/commits |
| Pin commit unavailable after PR-SOURCE local routes | Large file count or slow critics |
| User declined worktree/stash when required | |
| Cannot run git reads critics need at pinned `Repo` | |

Do not stop to ask “want the full review?” Partial findings are not a deliverable.