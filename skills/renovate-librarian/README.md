# renovate-librarian

## Problem

Renovate dashboards stack grouped PRs, rate limits, pending checks, and majors. Agents batch-verify, skip the ledger, or land bumps without changelog legwork — then claim the queue is clear when only part of it was tested.

## What it does

- **Inventory** — full-command **baseline** (repair and separate commit before laps when fixable), dashboard read, **ledger** with a disposition for every row
- **Lap** — research → apply → fix → verify → commit per update; **pipeline** the next research while the current lap verifies
- **Automation** — scripted apply/verify/commit; halts on **red**; agent keeps research, **verdict**, and fix design
- **Close out** — combined validation and a report of landed vs remaining work

## When to install

```bash
npx skills add lucavb/skills --skill renovate-librarian
```

When you want every dashboard entry accounted for and every applied bump verified at its own commit — not once at the tip.

## Prerequisites

- GitHub MCP or authorized read-only GitHub access (`gh` is a common fallback)
- Package manager and the repo's documented check commands
- [writing-commit-messages](../writing-commit-messages/README.md) before each commit