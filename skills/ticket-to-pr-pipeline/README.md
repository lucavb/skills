# ticket-to-pr-pipeline

## Problem

Ad-hoc ticket fixes skip structured review. Agents improvise each time — missing blind review, skipping adversarial validation, shipping regressions, or merging without comparing alternatives. The process varies per ticket instead of being predictable.

## What it does

Enforces a repeatable pipeline: **intake → plan (with alternatives) → user-approved build → review-core → branch, commit, PR**. After plan approval, **continuity** keeps phases 2–5 in one session — see [CONTINUITY.md](CONTINUITY.md).

## When to install

Install when you give agents Jira tickets or bugs and want the full flow — especially when you care about adversarial review before merge.

Published on [skills.sh](https://skills.sh/lucavb/skills/ticket-to-pr-pipeline). Install **review-core** and **ticket-to-pr-pipeline** together; the [repository catalog README](https://github.com/lucavb/skills/blob/main/README.md#which-skill) has install commands and agent flags. Pin the git ref your team trusts (for example via `skills-lock.json`).

## Prerequisites

- **review-core** (required sibling skill)
- [Atlassian MCP](https://github.com/atlassian/atlassian-mcp-server) for Jira ticket intake
- `gh` CLI for pull request creation
- Agents that support subagent/task spawning (Cursor, Claude Code)
