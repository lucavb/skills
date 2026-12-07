# Agent instructions

**Skill repo** — this workspace is [lucavb/skills](https://github.com/lucavb/skills). Authoritative skill sources are `skills/<name>/` (`SKILL.md` plus sibling reference files).

## Source of truth

Skill behavior, review rules, and install docs change **here** in this repository. Installs at `~/.claude/skills`, `~/.agents/skills`, client monorepos, and plugin caches are **downstream** copies. Refresh them with `git push` and `npx skills add` / `npx skills update`, not by editing those paths when the user wants the skill itself updated.

Before proposing a new skill or porting an external template, list what already exists: [README.md](README.md) § Which skill? and `skills/**/SKILL.md`.

## Navigation

| Leading word | Location |
|--------------|----------|
| Which skill | [README.md](README.md) |
| Local review | [skills/review-core/SKILL.md](skills/review-core/SKILL.md) (direct), or [skills/review-tribunal/](skills/review-tribunal/) (`local-diff` delivery) |
| Review stack | [skills/review-core/](skills/review-core/) + [skills/review-tribunal/](skills/review-tribunal/) — no `code-review` skill in this repo |
| Skill docs style | `writing-for-agents` (when authoring or editing skills here) |