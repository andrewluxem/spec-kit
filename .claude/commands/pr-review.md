---
description: Structured, toolkit/release-aware review of a branch or PR diff for spec-kit
argument-hint: [PR number or branch]
---

# /pr-review

Review a diff (a local branch vs `origin/main`, or a GitHub PR) like a careful
maintainer of a **toolkit / template / release** repo, where the blast radius is a bad
edit **propagating to every project `specify init` scaffolds and every published
release**, an accidental **scaffold / generate / release / publish** path, a broken
**bash ↔ powershell** or **`AGENT_CONFIG` ↔ README ↔ release-script** invariant, an
**inaccurate claim** about a command/flag/agent, or a leaked credential. Prefer concrete
findings over summaries.

This command is **read-only**: do not apply fixes, push, commit, merge, approve/
request-changes in GitHub, run `specify init` or any `specify` subcommand, a release
generator, an SDD/context script, a CI/workflow, or any network call. Never print
secrets, `.env` contents, tokens, or webhook URLs. If a diff appears to contain a secret,
flag it — do not reproduce its value.

## Steps

1. **Identify the PR and branch**
   ```bash
   # Resolve the PR/branch from the command argument, defaulting to the current branch.
   # Quoting "$pr" keeps the literal <...> out of bash, where < and > are redirections.
   pr="${1:-$(git branch --show-current)}"
   git status --short --branch
   git fetch --quiet origin 2>/dev/null || true   # refresh remote-tracking refs before any local fallback comparison
   git diff --stat
   # if/else so a missing PR is not misreported as a missing gh CLI.
   if command -v gh >/dev/null 2>&1; then
     gh pr view "$pr" --json number,title,state,headRefName,baseRefName,author,url 2>/dev/null \
       || echo "PR not found - use local branch comparison"
   else
     echo "gh unavailable - use local branch comparison"
   fi
   ```
   Always note which base you compared against (`origin/main`).

2. **Changed files**
   ```bash
   gh pr diff "$pr" --name-only 2>/dev/null \
     || git diff --name-only origin/main...HEAD
   ```
   Group by purpose: operating kit (`CLAUDE.md`, `AGENTS.md` overlay, `.claude/commands/`),
   **toolkit source of truth** (`src/specify_cli/` — especially `AGENT_CONFIG`;
   `templates/` — especially `templates/commands/`; `scripts/bash/` + `scripts/powershell/`;
   `pyproject.toml`; `extensions/`; `presets/`; `.github/workflows/`; `tests/`), and repo
   docs (`README.md`, `AGENTS.md` body, `spec-driven.md`, `docs/`, `CHANGELOG.md`).

3. **CI and checks**
   ```bash
   gh pr checks "$pr" 2>/dev/null || echo "checks unavailable / none configured"
   ```
   This repo **has** CI (`lint.yml` markdownlint, `test.yml` ruff + pytest on 3.11–3.13,
   `codeql.yml`). Treat red/missing required checks as a real gate, not an afterthought.

4. **Scope creep and unrelated WIP**
   - Compare the task/PR title to the changed files.
   - Flag drive-by changes to the toolkit source of truth (`src/specify_cli/`,
     `templates/`, `scripts/`, `pyproject.toml`, `extensions/`, `presets/`,
     `.github/workflows/`, `tests/`) that weren't part of the stated change; broad
     rewrites; and any unrelated WIP swept in.
   - Do not fix anything during review.

5. **Secrets and sensitive data**
   - Check paths for `.env*` (allow `.env.example`), key/token/credential/webhook files,
     and any `GITHUB_TOKEN`/PyPI credential.
   - No token, key, or webhook URL in the diff. Scan with the secret patterns from
     `/safe-commit` (added lines only).
   - If a changed path looks sensitive, do not open it. Mark the PR as blocked until a
     human verifies.

6. **Toolkit-source-of-truth & invariant safety (a central gate for this repo)**
   - Confirm any change to `src/specify_cli/`, `templates/`, `scripts/`, `extensions/`,
     `presets/`, or `.github/workflows/` is intentional and scoped — it propagates to
     every scaffolded project and every release.
   - Confirm the **multi-file invariants** hold: a `scripts/bash/*.sh` change has a
     matching `scripts/powershell/*.ps1` change (and vice-versa); an `AGENT_CONFIG`
     change (`src/specify_cli/__init__.py`) is reflected in CLI help/docstrings, README,
     the release scripts (`.github/workflows/scripts/`), **both** `update-agent-context`
     scripts, and the devcontainer — per the upstream `AGENTS.md` checklist.
   - Flag any change that desyncs a pair, or that silently alters template/command output
     downstream consumers depend on.

7. **Scaffold / generate / release safety**
   - Confirm the diff does not add an auto-running `specify init`, release generator,
     version bump, GitHub/PyPI publish, SDD/context-script, or CI/workflow step, and does
     not make one easier to trigger by default. The toolkit *prepares* scaffolding and
     releases; it must not gain a path that *runs* them unattended.

8. **Accuracy & source-traceability**
   - Confirm every factual claim in changed docs/templates (command names, flags,
     supported agents, paths, CI behavior) is **traceable to the repo** — not invented.
     Cross-check against `README.md`, `AGENTS.md`, `pyproject.toml`, `src/specify_cli/`,
     and the scripts. Flag any unverifiable or overstated claim.

9. **Tests & docs follow-through**
   - For a behavior change to a slash command, confirm the PR followed `TESTING.md`
     (manual test results table) and updated `tests/` where applicable.
   - For an agent/feature addition, confirm README and `CHANGELOG.md` were updated.

10. **Correctness, validation quality & idiom**
    ```bash
    gh pr diff "$pr" 2>/dev/null || git diff origin/main...HEAD
    ```
    - Reads like the surrounding code/docs; bash and powershell stay at parity; Markdown
      renders and passes `.markdownlint-cli2.jsonc`.
    - Decide whether the validation matches the risk. Docs work needs `git diff --check`
      plus markdownlint and an accuracy read; code/script work needs ruff + pytest and,
      for command-behavior changes, the `TESTING.md` manual pass. Confirm the PR did
      **not** validate by running a scaffold / generate / release / publish action —
      those are human-approved, not validation steps.

## Output format

```markdown
# PR Review - <PR title or branch>

## Recommendation
- <approve | request changes | comment only | blocked>   (does not merge)

## Findings
- <severity> - <path:line if available> - <issue and why it matters>

## Scope and hygiene
- Changed files: <summary>
- Scope creep: <yes/no + details>
- Unrelated WIP: <yes/no + details>
- Toolkit source-of-truth touched: <none | which, in/out of scope>
- Secret / credential risk: <yes/no + details>

## Toolkit & invariant safety
- bash ↔ powershell parity: <ok | desynced + details>
- AGENT_CONFIG ↔ README ↔ release/context scripts ↔ devcontainer sync: <ok | gaps | n/a>
- Downstream template/command impact: <none | described>

## Scaffold / generate / release safety
- Auto-run scaffold / generate / release / publish path introduced or made default-on: <none | details>

## Accuracy & source-traceability
- Unverifiable / overstated claims: <none found | findings>

## Tests & docs
- TESTING.md manual pass (if behavior changed): <done | missing | n/a>
- tests/ updated: <yes/no/n-a>   |   README/CHANGELOG updated: <yes/no/n-a>

## CI and validation
- CI/checks: <status>
- Validation quality: <sufficient/insufficient + why>
- Confirmed no scaffold/generate/release action used as validation: <yes/no>

## Notes for Andrew
- <approval caveats, merge blockers, fork/upstream caveat, or follow-up tasks>
```

Lead with findings. If there are no findings, say that clearly and call out any
remaining toolkit-source-of-truth, invariant, scaffold/release-safety, or accuracy gaps.
**Verdict only — do not merge.**
