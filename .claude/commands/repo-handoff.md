---
description: Snapshot spec-kit repo state for a clean session handoff
---

# /repo-handoff

Produce a concise, accurate snapshot of the repository's current state so another
session (human or agent) can pick up safely — without re-deriving repo state.

This command is **read-only**. It inspects state and writes a Markdown report to the
chat. It does not stage, commit, push, run `specify init` or any `specify` subcommand, a
release generator, a version bump, a GitHub/PyPI publish, an SDD/context script, a
CI/workflow run, or any network call, and it does not modify any file. Never print
secrets, `.env` contents, tokens, `GITHUB_TOKEN`/PyPI credentials, or webhook URLs while
gathering state.

## Steps

1. **Branch and tree state**
   ```bash
   git status --short --branch
   git diff --stat
   ```

2. **Base status** — how the current branch relates to the base. This repo has a single
   remote (`origin`), so the PR base is `origin/main`. Note that `origin` is the
   **upstream `github/spec-kit`**, not a Some Luck fork — a push/PR would need a fork.
   ```bash
   git fetch --quiet origin 2>/dev/null || true
   git log --oneline -1 origin/main
   git rev-list --left-right --count origin/main...HEAD 2>/dev/null   # behind / ahead
   ```

3. **Recent commits** on the current branch.
   ```bash
   git log --oneline -8
   ```

4. **Open PRs and in-flight branches** — only if `gh` is available; otherwise note that
   and skip.
   ```bash
   # if/else so a failed `gh pr list` (auth/network) is not misreported as "gh not available".
   if command -v gh >/dev/null 2>&1; then
     gh pr list --state open --limit 10 || echo "gh present but PR list failed — skipping PR list"
   else
     echo "gh not available — skipping PR list"
   fi
   git branch -vv
   ```
   Note any in-flight branches (`docs/*`, comparison branches) that should be left alone.

5. **Files changed** — staged and unstaged, by path. Do not dump full diffs into the
   handoff; summarize what changed and why. Group by purpose: operating kit (`CLAUDE.md`,
   the `AGENTS.md` overlay, `.claude/commands/`), **toolkit source of truth**
   (`src/specify_cli/`, `templates/` incl. `templates/commands/`, `scripts/bash/` +
   `scripts/powershell/`, `pyproject.toml`, `extensions/`, `presets/`,
   `.github/workflows/`, `tests/`), and repo docs (`README.md`, `AGENTS.md` body,
   `spec-driven.md`, `docs/`, `CHANGELOG.md`).

6. **Toolkit-risk surface (report, do not act)** — flag any local changes to the toolkit
   source of truth: anything under `src/specify_cli/` (especially `AGENT_CONFIG` in
   `__init__.py`), `templates/` (especially `templates/commands/`), `scripts/bash/` or
   `scripts/powershell/`, `pyproject.toml`, `extensions/`, `presets/`, or
   `.github/workflows/`. These fan out to every scaffolded project and every release —
   the high-blast-radius areas. Flag any sign that a **bash ↔ powershell parity** invariant
   or an **`AGENT_CONFIG` ↔ README ↔ release-scripts** invariant has drifted out of sync.

7. **Validation** — run the checks relevant to the change and record real results (not
   assumptions).
   - Docs/kit-only: `git diff --check`, `git status --short --branch`, `git diff --stat`,
     and (if the tool is available offline) `markdownlint-cli2` over the kit Markdown —
     CI lints `**/*.md` except `extensions/**`.
   - Code/template/script work: note whether `uvx ruff check src/` and `uv run pytest`
     apply, and whether `TESTING.md` manual command testing is needed. Do **not** run a
     scaffold/release to "verify."
   - Note explicitly whether any **scaffold / generate / release / publish** action was
     deliberately **not** taken (`specify init`, a release generator, a version bump, a
     GitHub/PyPI publish, an SDD/context script run, a CI/workflow trigger, a push/PR/
     merge) — these stay human-approved.

8. **Known blockers** — anything stopping a clean commit/merge: unrelated WIP in the
   tree, an out-of-scope toolkit-source-of-truth edit, a desynced bash/powershell pair,
   missing approval, or a task that would need a scaffold/generate/release step. Note the
   **fork caveat** if a push/PR is implied (`origin` is upstream).

9. **Preserved WIP** — list any changed or untracked files present before this task or
   intentionally left untouched, and note unrelated in-flight branches. Keep this
   path-only; do not inspect sensitive files. (`.claude/settings.local.json` is excluded
   by the global git ignore and will not appear — that is expected.)

## Output format

Produce one Markdown block, ready to paste into the next session:

```markdown
# Handoff — spec-kit — <YYYY-MM-DD HH:MM>

## Branch
- Current: <branch>
- Base: origin/main (<short-sha> "<subject>")
- Remote: origin = github/spec-kit (UPSTREAM, not a fork — push/PR needs a fork)
- Ahead / behind origin/main: <N ahead, M behind>

## Working tree
- <clean | files staged/unstaged, listed by path and tagged in-scope vs unrelated-WIP>

## Recent commits
- <short-sha> <subject>
- ...

## Open PRs / in-flight branches
- #<n> <title> (<branch>) — <status/checks>   (or: gh not available)
- Leave untouched: <unrelated docs/* or comparison branches>

## Files changed this session
- <path> — <one-line what/why>

## Toolkit-risk surface
- <src/specify_cli / templates / scripts / pyproject / extensions / presets /
  workflows touched, bash↔powershell or AGENT_CONFIG drift, or none>

## Validation
- <command> → <result>
- Scaffold/generate/release actions deliberately NOT taken: <list, or none required>

## Known blockers
- <blocker>   (or: none)

## Preserved WIP
- <path / branch> — <why it was left alone>   (or: none observed)

## Next safest PR-sized task
- <one concrete, scoped, validation-only task>

## Copy/paste prompt for next session
> <a ready-to-use prompt that restates the repo, branch, task, constraints,
>  the never-run (no scaffold/generate/release/publish) / no-secret / toolkit-source-of-
>  truth-protection / accuracy boundary, the fork caveat, and the approval gate
>  (agent edits; Andrew approves commit/push/merge/release)>
```

## Rules

- Report real command output. If a check was skipped, say it was skipped and why.
- Never include secret values, `.env` contents, tokens, or webhook URLs in the handoff.
- Keep the "next task" PR-sized, in-scope, and validation-only. Do not propose unrelated
  cleanup or any scaffold / generate / release / publish step.
- Keep every claim accurate and traceable to the repo (`CLAUDE.md` → **Documentation
  Accuracy & Claims Discipline**) — do not invent a command, flag, script, or supported
  agent.
