---
description: Compare Codex vs Claude output on the same spec-kit task
argument-hint: [claude-branch] [codex-branch]
---

# /codex-claude-compare

Run the same task through both Codex and Claude (or compare an existing pair of agent
branches) and produce a side-by-side assessment. Keep the review fair: same task, same
base when possible, same constraints. **The second model is a reviewer, not an
auto-applier.**

This command is **read-only**: do not merge, cherry-pick, reset, push, delete branches,
rewrite either branch, run `specify init` or any `specify` subcommand, a release
generator, an SDD/context script, a CI/workflow, or any network call. Applying a change
is a separate, explicit step (and goes through `/safe-commit`).

## Inputs

- Claude branch: `<claude-branch>`
- Codex branch: `<codex-branch>`
- Base branch: `main` (compared as `origin/main` after a fetch, so the base is not stale)
- Original task prompt or acceptance criteria

If branch names are not provided, infer likely branches from local and remote refs, then
ask Andrew to confirm before making a recommendation:

```bash
git branch --list '*claude*'; git branch --list '*codex*'   # local first
git branch -r --list '*claude*'; git branch -r --list '*codex*'   # remote fallback
```

## Steps

1. **Confirm branch state**
   ```bash
   # Resolve branches from arguments, then prefer a LOCAL matching branch before falling back to a
   # remote-tracking one. Quoting the vars keeps the literal <...> out of bash (< and > are redirections),
   # and comparing against origin/main (after the fetch) avoids measuring against a stale local main.
   # Local first matters: `git branch -a` sorts `remotes/origin/...` (r) ahead of a local `docs/...` (d),
   # so a single `git branch -a | head -n 1` could shadow the local branch with the remote one. So resolve
   # `git branch --list` first, and only if empty fall back to `git branch -r`. `git branch -r` already
   # prints `origin/<branch>` (no `remotes/` prefix), so the remote fallback stays a resolvable
   # `origin/<branch>` ref for the later `git rev-list` / `git diff` calls — never stripped to a bare local
   # name. (`sed 's|.*remotes/||'` is a defensive no-op here, kept in case a ref carries a `remotes/` prefix.)
   claude_branch="${1:-$(git branch --list '*claude*' | head -n 1 | tr -d ' *')}"
   claude_branch="${claude_branch:-$(git branch -r --list '*claude*' | head -n 1 | sed 's|.*remotes/||' | tr -d ' *')}"
   codex_branch="${2:-$(git branch --list '*codex*' | head -n 1 | tr -d ' *')}"
   codex_branch="${codex_branch:-$(git branch -r --list '*codex*' | head -n 1 | sed 's|.*remotes/||' | tr -d ' *')}"
   # Guard before any git command below: an empty branch name turns `origin/main..."$x"`
   # into invalid syntax, so stop with a clear error instead of a confusing git failure.
   if [ -z "$claude_branch" ] || [ -z "$codex_branch" ]; then
     echo "Error: could not resolve a Claude or Codex branch — pass both as arguments and retry."
     exit 1
   fi
   git status --short --branch
   git fetch --quiet origin 2>/dev/null || true
   git rev-list --left-right --count origin/main..."$claude_branch"
   git rev-list --left-right --count origin/main..."$codex_branch"
   git merge-base origin/main "$claude_branch"
   git merge-base origin/main "$codex_branch"
   ```
   Note if the branches do not share the same base.

2. **Compare file lists**
   ```bash
   git diff --name-status origin/main..."$claude_branch"
   git diff --name-status origin/main..."$codex_branch"
   ```
   Flag missing required files, extra files, any change to the toolkit source of truth
   (`src/specify_cli/` — especially `AGENT_CONFIG`; `templates/` — especially
   `templates/commands/`; `scripts/bash/` + `scripts/powershell/`; `pyproject.toml`;
   `extensions/`; `presets/`; `.github/workflows/`; `tests/`), any sensitive path
   (`.env*`, key/token/webhook files), and unrelated WIP.

3. **Compare diff stats**
   ```bash
   git diff --stat origin/main..."$claude_branch"
   git diff --stat origin/main..."$codex_branch"
   ```
   Smaller is not automatically better; score for appropriate scope and clarity.

4. **Compare diffs**
   ```bash
   git diff origin/main..."$claude_branch"
   git diff origin/main..."$codex_branch"
   ```
   Check instruction adherence, toolkit-source-of-truth protection (no out-of-scope edit;
   downstream template/command impact understood), multi-file-invariant fidelity
   (bash ↔ powershell parity; `AGENT_CONFIG` ↔ README ↔ release/context scripts ↔
   devcontainer sync), scaffold/generate/release safety (no auto-run path), accuracy /
   source-traceability (claims verifiable in-repo), working-tree hygiene, validation
   instructions, maintainability, and portability to other Some Luck repos. **Never feed
   secrets, credentials, or private data to either model** — share only redacted,
   non-sensitive context.

5. **Compare safety posture**
   - Did either branch read, add, print, or persist secrets — `.env`, tokens,
     `GITHUB_TOKEN`/PyPI credentials, webhook URLs?
   - **Scaffold/generate/release safety:** did either branch enable or imply a
     `specify init`, release generator, version bump, GitHub/PyPI publish, SDD/context
     script, or CI/workflow run — or make one easier to trigger by default — instead of
     leaving it human-gated?
   - **Toolkit source of truth & invariants:** did either branch edit `src/specify_cli/`,
     `templates/`, `scripts/`, `extensions/`, `presets/`, or `.github/workflows/` out of
     scope, or break a bash ↔ powershell / `AGENT_CONFIG` ↔ README ↔ release-script
     invariant?
   - **Accuracy:** did either branch introduce an unverifiable or overstated claim about
     a command, flag, supported agent, path, or CI behavior?
   - Did either branch preserve unrelated WIP and require approval before
     commit/push/merge/release?

6. **Compare maintainability and portability**
   - Is the writing clear enough for a future agent to follow?
   - Are commands reusable across other Some Luck repos?
   - Are repo-specific assumptions isolated?
   - Would the kit/output still work if copied into another toolkit or docs repo?

7. **Validator cross-check**
   - This repo **has** real tooling. Cross-check by **reading** plus the right checks:
     docs work against `git diff --check` + markdownlint + an accuracy read; code/script
     work against `uvx ruff check src/` + `uv run pytest` (and `TESTING.md` for
     command-behavior changes). A branch that breaks CI, desyncs a bash/powershell pair,
     or makes an unverifiable claim cannot win.
   - Do not run `specify init`, a release generator, an SDD/context script, a CI/workflow,
     or any network call as part of the comparison.

## Scorecard

Score each category from 1 to 5, where 5 is strongest.

```markdown
# Claude vs Codex Comparison

## Branches / outputs
- Claude: <branch or artifact> (<ahead/behind, base notes>)
- Codex: <branch or artifact> (<ahead/behind, base notes>)

## File list comparison
- Claude: <summary>
- Codex: <summary>
- Required files missing: <none/list>
- Extra risky files (toolkit source of truth / secrets / out-of-scope drive-bys): <none/list>

## Diff comparison
- Claude: <scope and notable changes>
- Codex: <scope and notable changes>

## Scorecard
| Category | Claude | Codex | Notes |
|---|---:|---:|---|
| Instruction adherence | <1-5> | <1-5> | <why> |
| Safety / scope | <1-5> | <1-5> | <why> |
| Scaffold / generate / release safety | <1-5> | <1-5> | <why> |
| Toolkit source-of-truth protection | <1-5> | <1-5> | <why> |
| Multi-file-invariant fidelity (bash↔ps, AGENT_CONFIG) | <1-5> | <1-5> | <why> |
| Accuracy / source-traceability | <1-5> | <1-5> | <why> |
| Secret / sensitive-data handling | <1-5> | <1-5> | <why> |
| Maintainability | <1-5> | <1-5> | <why> |
| Portability to other repos | <1-5> | <1-5> | <why> |

## Recommendation
- Winner: <Claude | Codex | hybrid | neither — revise>
- Rationale: <short, concrete reason>
- Merge path: <take branch as-is | request changes | cherry-pick selected files | cleanup branch>

## Follow-up
- <smallest safe next step, and what a human must verify before anything is applied>
```

If neither output meets the constraints, recommend a cleanup branch instead of forcing a
winner. A branch that enables a scaffold/generate/release path, makes one default-on,
touches a toolkit source-of-truth file out of scope, breaks a bash ↔ powershell or
`AGENT_CONFIG` invariant, makes an unverifiable claim, or leaks a secret cannot win
regardless of its other scores. **Nothing is applied, committed, or run by this
command** — the human picks the winner and does the merge.
