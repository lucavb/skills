# Tribunal continuity

**Continuity**: a tribunal **session** starts when [review-tribunal](SKILL.md) is invoked and runs Steps 1→7 in one go, until delivery and release finish, a real blocker stops it, or the user scopes out. The deliverable is the finished tribunal (revised scorecard, delivery, release); partial findings are a status update, never the deliverable.

## While continuity holds

- Each step's completion criterion hands straight to the next step in the same session: intake → intel → review-core on the recorded path → delivery → release.
- The tribunal path is settled once, by the [simple change check](../review-core/TRIVIAL.md), and the session runs that path to completion.
- Host reminders to pick the "lightest workflow" select the **light** path only when the simple change check passes; wide, breaking, or unclear changes stay on **full**.
- Show the checklist from [SKILL.md](SKILL.md) and tick it as steps complete.
- The orchestrator coordinates and judges; parallel critic subagents do the reviewing ([review-core Step 1](../review-core/SKILL.md#step-1--blind-critics)).
- For `github-pr`, live API intake (`gh` or GitHub MCP) is half of Step 1; **Locate → Choose source** in [PR-SOURCE.md](PR-SOURCE.md) completes it.

## Blocked

Stop only at a real blocker; name the step, what failed, and what remains.

| Blocker | Not a blocker |
|---------|----------------|
| No live API route can verify the pin before and after the diff | `gh` denied while MCP supplies pin/diff/commits |
| Pin commit unavailable after PR-SOURCE local routes | Large file count or slow critics |
| User declined worktree/stash when required | |
| Cannot run git reads critics need at pinned `Repo` | |
