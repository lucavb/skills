# review-core

## Problem

Blind review, tribunal, and adversarial validation were duplicated across `review-tribunal` and `ticket-to-pr-pipeline` — same process, forked docs, drifting rules.

## What it does

Shared adversarial review engine: **blind parallel critics** (including separate Operational Reviewer and **documented-standards** critics by default for substantive changes — repo standards plus Fowler **smell baseline** — a required alternatives lens for review mode, and a **hygiene** critic when the manifest lists commits) → **tribunal** (Hold / Reject / Defer) → **adversarial re-validation**.

Not usually installed alone. Parent skills set `mode`:

- `review` — findings return to review-tribunal for local reporting or GitHub delivery; several PRs can be reviewed as one set with per-PR attribution
- `implement` — findings become code fixes on the branch (via ticket-to-pr-pipeline)

## When to install

In [lucavb/skills](https://github.com/lucavb/skills), **local review** means this skill (direct run) or review-tribunal with `local-diff`. Edits belong in this repo’s `skills/review-core/`, not downstream installs.

Install directly for a blind local review, or as a **dependency** of review-tribunal or ticket-to-pr-pipeline.

Published on [skills.sh](https://skills.sh/lucavb/skills/review-core). Pair with a parent skill; the [repository catalog README](https://github.com/lucavb/skills/blob/main/README.md#which-skill) has install commands and agent flags. Pin the git ref your team trusts (for example via `skills-lock.json`).

## Prerequisites

- Agents that support subagent/task spawning (Cursor, Claude Code)
- Caller provides ticket/AC context (or N/A) and an exact diff source manifest

PR parents may use a temp-dir detached worktree for pin reads — [WORKTREES.md](WORKTREES.md).
