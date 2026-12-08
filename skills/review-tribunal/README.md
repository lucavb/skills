# review-tribunal

## Problem

Ad-hoc reviews skip blind critics, tribunal, and adversarial validation. Findings survive without challenge — wrong entrypoints, pre-existing bugs framed as regressions, elegance-only alternatives, and missed cleaner implementations slip through. The same rigor should work before a pull request exists.

## What it does

Enforces a repeatable review pipeline for an open PR, a set of related PRs, or a local Git diff: **targeted intake + intel → review-core (blind critics → tribunal → adversarial validation) → delivery**, under **[continuity](CONTINUITY.md)** through release. Default **full tribunal**; **light** only when the [simple change check](../review-core/TRIVIAL.md) passes. Local reviews end in an evidence-linked scorecard; PR reviews continue through interactive GitHub posting, one pending review per PR.

PR reviews pin each head SHA and read from a clean matching checkout, else an isolated detached worktree, else (with approval) a stash that is restored afterwards. Follow [PR-SOURCE.md](PR-SOURCE.md) for exact pin verification and source safeguards. Your existing checkout is not changed otherwise.

## When to install

Install when you want adversarial review of an open PR or several related PRs, `main...HEAD`, a commit range, or working-tree changes — including “is there a cleaner way?” alternatives findings.

```bash
npx skills add lucavb/skills --skill review-core \
  -a cursor -a claude-code -a codex -a opencode -a zed -g -y
npx skills add lucavb/skills --skill review-tribunal \
  -a cursor -a claude-code -a codex -a opencode -a zed -g -y
```

## Prerequisites

- **review-core** (required sibling skill)
- Agents that support subagent/task spawning (Cursor, Claude Code)
- [Atlassian MCP](https://github.com/atlassian/atlassian-mcp-server) when Jira ticket/AC intake is needed
- **`gh` and/or GitHub MCP** for PR live API intake (pin, diff, commits); **`gh`** for interactive review posting per [GITHUB-REVIEW.md](GITHUB-REVIEW.md); local-diff reviews use Git
- Optional: a `worktrees` skill (not part of this repo) that sets worktree paths and approvals; without it, worktrees go under `$TMPDIR` after approval
