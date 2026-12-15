# renovate-librarian

## Problem

Renovate dashboards stack grouped PRs, rate limits, pending checks, and majors. Agents batch-verify, skip the ledger, or land bumps without changelog legwork — then claim the queue is clear when only part of it was tested.

## What it does

- **Inventory** — full-command **baseline** (repair and separate commit before laps when fixable), dashboard read, **ledger** with a disposition for every row
- **Research gate** — queue-wide changelog and metadata evidence on the **ledger** before the first apply; **green** checks alone do not close a lap
- **Lap** — apply → fix → verify → commit per update after that entry's research is **ready**; minor/patch bumps still cite release lines
- **Automation** — scripted mechanics only after each lap's gate is **ready**; halts on **red**; agent keeps research, **verdict**, and fix design
- **Close out** — combined validation and a report of landed vs remaining work

## When to install

When you want every dashboard entry accounted for, every applied bump researched and verified at its own commit — not once at the tip.

Published on [skills.sh](https://skills.sh/lucavb/skills/renovate-librarian). Install commands and agent flags are in the [repository catalog README](https://github.com/lucavb/skills/blob/main/README.md). Pin the git ref your team trusts (for example via `skills-lock.json`).

## Prerequisites

- GitHub MCP or authorized read-only GitHub access (`gh` is a common fallback)
- Package manager and the repo's documented check commands
- [writing-commit-messages](../writing-commit-messages/README.md) before each commit