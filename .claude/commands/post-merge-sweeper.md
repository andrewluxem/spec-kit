---
description: Post-merge branch cleanup and origin/main sync verification for spec-kit
argument-hint: [merged branch name]
---

# /post-merge-sweeper

After a PR merges, bring the local repo back to a clean, in-sync state and tidy up the
merged branch — **without disturbing unrelated in-flight work**. This command verifies
state, syncs `main` from `origin`, and recommends cleanup. It does **not** force-update,
reset, delete anything, run `specify init` / a release generator / an SDD or context
script / a CI workflow, or mutate any external service without explicit approval.

Note: `origin` is the **upstream `github/spec-kit`**, not a Some Luck fork. A merge here
normally lands on a fork Andrew controls; "verify the merge" means confirming the merge
commit is present on whatever base you actually track. Never delete or push to an
upstream remote branch.

If a branch name is passed as an argument, treat it as the merged branch; otherwise
infer it from the current branch.

## 1. Verify the merge

Confirm the work actually landed before cleaning anything up.

```bash
# Resolve the merged branch from the command argument, defaulting to the current branch.
# Quoting "$branch" keeps the literal <...> out of bash, where < and > are redirections.
branch="${1:-$(git branch --show-current)}"
# Guard FIRST, before any fetch / PR lookup: never sweep an empty branch or `main`.
# This aborts immediately instead of running git fetch / gh pr view and failing later at step 5.
if [ -z "$branch" ] || [ "$branch" = "main" ]; then
  echo "ERROR: No valid branch to sweep (empty or 'main'). Aborting."
  exit 1
fi
# Resolve the git dir so the temp file works even when run from a subdirectory.
git_dir="$(git rev-parse --git-dir)"
sweeper_branch_file="$git_dir/sweeper-branch"
echo "$branch" > "$sweeper_branch_file"   # persist across the separate bash blocks below
git fetch --prune origin
# If gh is available, confirm the PR is merged. Use if/else so a failed `gh pr view`
# (network, auth, or PR-not-found) is not misreported as "gh not available".
if command -v gh >/dev/null 2>&1; then
  gh pr view "$branch" --json state,mergedAt,mergeCommit 2>/dev/null \
    || echo "gh present but PR view failed — verify merge manually"
else
  echo "gh not available — verify merge manually"
fi
```

- Do not proceed past this step unless the PR shows merged (or the merge commit is
  visible on the base you track). If it is not merged, **stop** — there is nothing to
  sweep.

## 2. Switch to main

```bash
# Guard the switch: if it fails (e.g. uncommitted changes on tracked files), abort before
# any later step (git pull --ff-only, cleanup) runs on the wrong branch.
git switch main || { echo "ERROR: Failed to switch to main. Aborting."; exit 1; }
```

- If the working tree is dirty with unrelated WIP (a modified `src/specify_cli/*`,
  `templates/*`, or `scripts/*`), do not stash or discard it. Stop and report.

## 3. Pull (fast-forward only)

```bash
git pull --ff-only origin main
```

- `--ff-only` guarantees no merge commit and no surprise history rewrite. If it refuses
  to fast-forward, **stop** and report — something diverged and needs human eyes. Do not
  force.

## 4. Confirm clean status

```bash
git status --short --branch
git log --oneline -3
```

- Confirm `main` now contains the merge (`main...origin/main`, nothing ahead/behind) and
  the tree is clean.

Scan for stray conflict markers a merge may have left behind. This is a **detection step
only** — it reads the tree, it does not edit, stage, or revert:

```bash
# Detection only — `git grep` searches tracked files, so it never reads untracked secret
# files. The `|| echo` keeps the no-match (clean) case from returning a non-zero exit under
# `set -e`. Each marker is anchored to the start of the line (and the separator must be a
# line of exactly seven `=`) so Markdown setext underlines — and this playbook's own example
# regex — are not flagged as false positives.
git grep -nE "^<<<<<<<|^=======$|^>>>>>>>" -- . || echo "no conflict markers found"
```

- If any markers are found, **stop** and report the affected files. Do not "fix" them as
  part of the sweep — surface them for a human. A conflict inside `src/specify_cli/`,
  `templates/`, `scripts/`, or `.github/workflows/` (the toolkit source of truth) is
  especially important to escalate, not auto-resolve.

## 5. Confirm the merged branch is fully contained

```bash
# Each step runs in its own shell, so re-derive the git dir and re-read the branch persisted in
# step 1 rather than `git branch --show-current` (which now resolves to main, since step 2 switched).
sweeper_branch_file="$(git rev-parse --git-dir)/sweeper-branch"
branch="${1:-$(cat "$sweeper_branch_file" 2>/dev/null)}"
if [ -z "$branch" ] || [ "$branch" = "main" ]; then
  echo "ERROR: no valid branch to sweep (empty or 'main') — stop, do not delete anything"
  exit 1
fi
git merge-base --is-ancestor "$branch" main && echo "branch fully merged into main" \
  || echo "WARNING: $branch not fully merged — do NOT delete"
```

## 6. Local branch cleanup recommendation

Only if steps 1 and 5 both confirm the merge, recommend deletion. Re-read the branch
persisted in step 1 and guard it again (a fresh shell does not share variables, and you
are now on `main`), then clean up the temp file:

```bash
sweeper_branch_file="$(git rev-parse --git-dir)/sweeper-branch"
branch="${1:-$(cat "$sweeper_branch_file" 2>/dev/null)}"
if [ -z "$branch" ] || [ "$branch" = "main" ]; then
  echo "ERROR: no valid branch to sweep (empty or 'main') — do not delete anything"
elif git merge-base --is-ancestor "$branch" main; then
  # Re-verify containment HERE, not only in step 5: a fresh shell shares no state, so confirm the
  # branch is fully merged into main before the delete recommendation is ever printed.
  echo "Recommended cleanup (run only after Andrew approves):"
  echo "  git branch -d $branch   # safe delete; refuses if not merged. Never use -D here."
else
  echo "WARNING: $branch is not fully merged into main — do NOT delete."
fi
rm -f "$sweeper_branch_file"          # sweep finished — remove the temp file
```

- Do not run the delete unless Andrew explicitly approves it.
- If `-d` refuses, respect it. Do not escalate to `-D`. Report and ask.
- **Preserve unrelated branches.** Other `docs/*` and comparison branches are in-flight
  work — leave them exactly as they are. Delete only the branch that was just merged.
- Deleting a remote branch is an outward action and depends on the remote. Because
  `origin` is the upstream `github/spec-kit`, do **not** delete branches there; only a
  fork Andrew controls is a valid target, and only if asked:
  `git push <fork-remote> --delete <branch>`. Confirm first.

## 7. Optional integrity check

This repo **has** real tooling (ruff, pytest, markdownlint, CI), but a post-merge sweep
does not need to run it — confirm `main` is healthy by reading state:

```bash
git diff --check          # whitespace / conflict markers on the merged tree
git status --short --branch
```

- If you want a deeper check after a code merge, `uvx ruff check src/` and
  `uv run pytest` mirror CI (may need `uv sync`/network — ask first). Do **not** run
  `specify init`, a release generator, an SDD/context script, or a CI/workflow trigger as
  a "check."

## 8. Handoff summary

Report:

- Confirmation the merge landed (with the merge/squash commit hash) on the base you
  track, and the fork/upstream caveat if relevant.
- `main` clean and in sync, HEAD after fast-forward.
- Which branch was swept and whether it was deleted (or why not), and whether remote
  deletion happened or was skipped (and why — upstream remote is not a delete target).
- The list of unrelated branches preserved.
- The `git diff --check` result, if run.
- Any blocker that stopped the sweep, and any human-only follow-up (a release, a publish,
  a scaffold run) — Andrew owns every release/publish/scaffold trigger.
