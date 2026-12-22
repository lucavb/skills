# Review worktrees (`DETACHED_WORKTREE`)

**Single source of truth** for isolated, read-only review checkouts when the parent sets `Source mode` to `DETACHED_WORKTREE` on the [source manifest](SKILL.md). [PR-SOURCE.md](../review-tribunal/PR-SOURCE.md) intake and release follow this file.

**Carve-out:** tribunal PR source selection follows this file, not other installed `worktrees` skills.

## Scope

Read-only review isolation for review-tribunal and review-core. Stash, checkout mutation, `.gitignore` edits, and orchestrator lanes stay in their own rules — see [PR-SOURCE.md § Stash](../review-tribunal/PR-SOURCE.md#stash) when a worktree is not feasible.

## Path

Resolve the temp root from `${TMPDIR:-/tmp}`. Place each worktree **outside** the main repository:

```text
{temp}/review-{repo_basename}-{n}
```

`repo_basename` is the directory name of the main checkout. Increment `n` (starting at `1`) until the path does not exist.

## Pre-approved create

When the verified pin commit object is available locally, run:

```bash
git worktree add --detach {path} {verified_pin_sha}
```

Record `{path}` on the manifest as `Repo` and `Source restore`. Tell the user the path in the session summary or intake note.

**Completion criterion:** `git -C {path} rev-parse HEAD` equals the verified pin; `{path}` lies under the pre-approved prefix above and outside the main repository.

## Pre-approved remove

After review delivery or abandonment, for each worktree this review created:

1. `git -C {path} status --porcelain --untracked-files=all` is empty and `git -C {path} rev-parse HEAD` equals the pin.
2. Run `git worktree remove {path}`.
3. Name the path and outcome in the release report.

If the worktree is dirty or `HEAD` moved, report the state and leave it for the user.

**Completion criterion:** every created worktree is removed per the steps above, or reported as retained with a stated reason.

## Review sets

One intake may create multiple worktrees (one per PR). Use distinct `{n}` per path. Record each path on that PR's manifest.