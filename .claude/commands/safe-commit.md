---
description: Scope-, secret-, and toolkit-source-of-truth-checked staging and commit for spec-kit
argument-hint: [optional commit subject]
---

# /safe-commit

Stage and commit deliberately, with explicit path-scope, secret, and toolkit-source-of-
truth checks. In a toolkit/template/release repo a sloppy `git add -A` can sweep in a
touched template, an edited CLI or workflow script, a leaked token, or unrelated WIP —
and changes there propagate to every scaffolded project and every release. This command
exists to make that impossible by accident. It stages and proposes — it **does not
push**, it **does not commit until Andrew approves**, and it **never** runs `specify
init`, a release generator, a version bump, a GitHub/PyPI publish, an SDD/context
script, or a CI/workflow to "verify" a change. If a commit subject is passed as an
argument, use it as the starting point for the message.

## 1. Pre-commit checks

```bash
git status --short --branch
git diff --stat
git diff --cached --stat
git diff --cached --name-only
```

- Confirm you are on the intended branch, **not `main`**. If on `main`, stop and
  create/switch to a feature branch first (`docs/…` for documentation work, or a
  descriptive branch for any scoped change).
- Confirm the working tree contains only changes related to this task. If there is
  unrelated WIP (a modified `src/specify_cli/*.py`, an edited `templates/` or `scripts/`
  file, a touched workflow), do **not** absorb it — stage by path (step 3) and leave the
  rest alone.
- Confirm any already-staged files belong to this task. If staged files are unrelated,
  stop and ask before changing the index.

## 2. Secret & sensitive-data checks (without printing contents)

Detect risk by **path and pattern**, never by printing file contents.

```bash
# Are any secret-like, credential, or runtime files staged or modified? (names only)
# `cut -c4-` strips the 3-char `git status --short` status prefix (e.g. " M ", "?? ", "A  ")
# so the path starts at the line beginning — otherwise the anchored patterns
# (`(^|/)\.env…`) would miss a root-level `.env` whose path is preceded by that prefix.
# A trailing `grep -ivE '\.env\.example$'` drops the legitimate `.env.example` placeholder
# (POSIX ERE has no negative lookahead) while still flagging real `.env` / `.env.local` and
# key/token/credential/webhook files. The pipeline's exit status is the last grep's, so a
# no-match still falls through to the `|| echo`.
git status --short | cut -c4- | grep -iE '(^|/)\.env($|\.)|secret|credential|\.pem|id_rsa|api[_-]?key|access[_-]?token|github[_-]?token|gh[_-]?token|pypi|webhook' \
  | grep -ivE '(^|/)\.env\.example$' \
  || echo "no secret-like filenames"

# Scan only the ADDED lines of the staged diff for high-signal key patterns (matches are
# redacted to a count). `grep -E '^\+([^+]|$)'` keeps added lines but drops the `+++` file
# header, so REMOVING a leaked secret is never flagged as introducing one. `|| true` keeps a
# zero-match grep (exit 1) from failing the step under `set -e`.
count=$(git diff --cached | grep -E '^\+([^+]|$)' | grep -ciE 'AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|sk-[A-Za-z0-9_-]{20,}|-----BEGIN [A-Z ]*PRIVATE KEY-----|xox[baprs]-|gh[pousr]_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{82}|pypi-AgEI[A-Za-z0-9_-]{16,}|eyJ[A-Za-z0-9_-]{20,}\.[A-Za-z0-9_-]{20,}' || true)
echo "$count suspicious secret patterns in staged diff (investigate if > 0)"
```

- If anything suspicious appears, **unstage it and stop**. Do not print the matched
  lines. Ask Andrew.
- `gh[pousr]_` / `github_pat_` catch every GitHub token type (this repo's release flow
  uses `GITHUB_TOKEN`); `pypi-AgEI…` catches a PyPI upload token; `AIza…` catches
  Google API keys; the `eyJ…` pattern catches JWT/API tokens; `sk-[A-Za-z0-9_-]` catches
  Anthropic/OpenAI keys (including newer dashed project keys, `sk-proj-…`). None of these
  belong in committed source — they live in the environment / CI secrets, never in the
  repo. The filename filter is the first line of defense; the staged-diff scan is the
  backstop for a secret value pasted into an otherwise-innocent file. Treat any hit as a
  blocker until a human confirms. (`.env.example` placeholders are allowed.)

## 3. Staged file review

Stage only the files this task should change, by explicit path:

```bash
git add PATH [PATH ...]          # substitute real paths; never blind `git add -A` when other WIP exists
git diff --cached --stat
git diff --cached --name-only
```

- **`.claude/` is tracked normally here** (it is not in `.gitignore`). A plain
  `git add .claude/commands/<file>.md` works — no `git add -f` is needed. The per-machine
  `.claude/settings.local.json` is excluded by the user's global git ignore, so it will
  not appear and must never be staged.
- Confirm every staged path belongs to this task. Anything unexpected → unstage and
  investigate.

## 3a. Path-scope guard (toolkit source of truth)

Check paths, not contents. Refuse to proceed if any of these are staged unless changing
them is the **explicit, scoped task**:

```bash
git diff --cached --name-only | grep -E '^(src/specify_cli/|templates/|scripts/|extensions/|presets/|\.github/workflows/)' \
  && echo "NOTE: toolkit source-of-truth staged — this fans out to every scaffolded project and every release. Confirm this is the explicit, scoped task, and keep bash↔powershell and AGENT_CONFIG↔README↔release-scripts invariants in sync." \
  || echo "no toolkit source-of-truth files staged (kit/docs only)"

git diff --cached --name-only | grep -E '^(pyproject\.toml$|uv\.lock$|requirements.*\.txt$)' \
  && echo "WARNING: packaging / dependency file staged — stop unless this is the explicit scoped task" \
  || echo "no packaging/dependency files staged"
```

- `src/specify_cli/` (especially `AGENT_CONFIG` in `__init__.py`), `templates/`
  (especially `templates/commands/`), `scripts/bash/` + `scripts/powershell/`,
  `extensions/`, `presets/`, and `.github/workflows/` are the **source of truth that
  propagates downstream**. They belong in a commit only when changing them is the
  explicit, approved task; otherwise unstage and stop. When you do change one, keep the
  paired files in sync (a bash-script change pairs with the powershell one; an
  `AGENT_CONFIG` change pairs with README, the release scripts, the context scripts, and
  the devcontainer — see the upstream `AGENTS.md` checklist).
- `pyproject.toml` and any lock/requirements file are packaging/supply-chain sensitive.
  If they appear, unstage and stop unless that is the explicit task.
- This operating-kit rollout is **docs-only**: `CLAUDE.md`, the `AGENTS.md` overlay, and
  `.claude/commands/*.md`. It must not stage anything under the paths above.

## 4. Diff review

```bash
git diff --cached          # read the actual staged changes
git diff --check           # whitespace / conflict markers
```

- Read the staged diff in full. Confirm no secret value, no token, and no webhook URL
  slipped in, and that no toolkit source-of-truth file was caught out of scope.
- Confirm the change keeps the **accuracy / source-traceability discipline**
  (`CLAUDE.md`): every command, flag, agent name, path, or CI claim is traceable to the
  repo, not invented. (These are internal engineering-kit docs, not published brand
  content, so the portfolio no-em-dash *content* convention does not gate them — do not
  add an em-dash gate here; match the repo's Markdown house style.)

## 5. Validation

Run what fits the change and record real results:

- Docs/kit-only (this rollout): `git diff --check` (whitespace / conflict markers) plus,
  if the tool is available offline, `markdownlint-cli2 "**/*.md" "#extensions/**"` — CI
  lints the kit Markdown. Honor `.markdownlint-cli2.jsonc` (ATX headings, asterisk
  emphasis, indent 2, one top-level `#`, fenced-code languages). Say so; do not invent a
  build/test you did not need.
- Code/template/script changes (not this rollout): `uvx ruff check src/` and
  `uv run pytest` mirror CI; slash-command-behavior changes also need the manual testing
  in `TESTING.md`. Note that the test scaffolding there is a human-gated step.
- **Never** validate by running a live action: no `specify init`, no release generator,
  no version bump, no GitHub/PyPI publish, no SDD/context script, no CI/workflow trigger,
  no network fetch, no push/PR/merge.

## 6. Commit message guidance

- Prefer a clear, descriptive subject. Conventional Commits are welcome (`docs:`,
  `feat:`, `fix:`, `chore:`, `refactor:`); the repo's own history uses Conventional
  Commits with scopes (e.g. `fix(scripts): …`) — either is fine as long as it states the
  change.
- Subject ≤ ~72 chars, present tense, describes the change not the process.
- Body (optional): why the change exists and anything a reviewer should know.
- End the body with the required co-author trailer:
  `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`

Propose the full message — do not run `git commit` yet.

## 7. Approval gate

Present to Andrew:

- The staged file list and `git diff --cached --stat`.
- The validation results (and confirmation that no scaffold/generate/release/publish
  action was taken).
- Confirmation that the scope, secret, toolkit-source-of-truth, and accuracy guards
  passed.
- The proposed commit message.

**Wait for explicit approval.** Only then run `git commit`. Do **not** push — pushing is
a separate, explicitly-approved step, and note that `origin` is the upstream
`github/spec-kit`, so a push/PR needs a fork Andrew controls.
