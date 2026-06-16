# CLAUDE.md — Repo-Local Agent Operating Kit

This file is the repo-local operating contract for AI coding agents (Claude Code,
Codex, or any assistant) working in this repository. It is **docs-only guidance**. It
does not change the toolkit's behavior, CLI, templates, scripts, workflows, or
packaging; it exists to make agent work here predictable, safe, and easy to review.
`AGENTS.md` carries spec-kit's own upstream agent-integration guide; a short **Some Luck
overlay** at the top of that file points back to this contract. The `.claude/commands/`
directory holds the slash-command playbooks that operationalize the rules below.

This repo — **spec-kit** (the GitHub **Spec Kit** / **Specify CLI** toolkit) — is a
**Python toolkit, template, and release repo for Spec-Driven Development (SDD)**. It
ships:

- the **`specify` CLI** (`src/specify_cli/` — `__init__.py` holds `AGENT_CONFIG`, the
  single source of truth for supported agents; plus `agents.py`, `extensions.py`,
  `presets.py`), built with `uv` / `hatchling`, Python `>=3.11`;
- the **SDD templates** (`templates/`, especially `templates/commands/` — the slash
  commands scaffolded into every downstream project: `specify`, `plan`, `tasks`,
  `analyze`, `clarify`, `implement`, `checklist`, `constitution`, …);
- the **cross-platform workflow scripts** (`scripts/bash/*.sh` and
  `scripts/powershell/*.ps1` — `create-new-feature`, `setup-plan`,
  `check-prerequisites`, `update-agent-context`, `common`);
- the **extension and preset systems** (`extensions/`, `presets/`, including
  `catalog*.json`);
- the **release pipeline** (`.github/workflows/` + `.github/workflows/scripts/` —
  package generation, version bumping, GitHub-release creation, release notes);
- the **docs** (`docs/` docfx site, `spec-driven.md`, `README.md`) and a **pytest
  suite** (`tests/`).

The blast radius of a mistake here is **not** a broken local page. It is:

- a bad edit to a **template, command template, workflow script, CLI behavior, or
  packaging rule** that propagates to **every downstream project scaffolded by
  `specify init`** and to **every published release package** — a wide, public,
  hard-to-recall surface;
- an accidental **release, version bump, `gh release create`, package build, or PyPI
  publish** that ships to a broad public user base;
- an accidental **scaffold / generate / network run** — `specify init` writes **outside
  this repo** (into a target project dir) and fetches over the network; the release
  generators and `update-agent-context.*` rewrite or emit files; CI/release workflows
  trigger publishing.

Treat the **toolkit source of truth** (CLI, templates, scripts, workflows, packaging)
and the line between *prepare/validate* and *scaffold / generate / release / publish*
as the things you are protecting.

---

## The Two Boundaries That Govern Everything Here

Almost every rule below is a consequence of these two boundaries. When a task pushes on
either, stop and ask.

1. **Toolkit source-of-truth vs accidental edit / propagation.** `src/specify_cli/`,
   `templates/` (especially `templates/commands/`), `scripts/bash/` +
   `scripts/powershell/`, `pyproject.toml`, `extensions/`, `presets/`, and
   `.github/workflows/` (+ `.github/workflows/scripts/`) are the **source of truth that
   fans out** to every project `specify init` scaffolds and to every release artifact.
   A one-line change here is not local — it ships to everyone downstream. Change these
   only on an explicitly scoped task. **This kit rollout touches none of them.**

2. **Prepare / validate vs scaffold / generate / release / publish.** The normal agent
   output here is a **reviewable diff** plus **read-validation**. Running `specify init`,
   the release-package generators, a version bump, `gh release create` / PyPI publish,
   the SDD workflow scripts, `update-agent-context.*`, or a CI/release workflow are
   **separate, human-gated actions** — most of them networked, outward-facing, or
   irreversible. Editing a template is safe to *prepare*; *running* the toolkit,
   generating packages, or cutting a release is not.

Acting on either boundary's far side requires explicit, in-the-moment approval from
Andrew. When in doubt, what you produce is a **reviewable change for a human** — say so
and stop.

---

## Documentation Accuracy & Claims Discipline

spec-kit is a developer toolkit, so its "claims discipline" is about **accuracy and
source-traceability**, not marketing tone. Anything an agent writes here — kit docs,
prose, examples, a command/flag reference, a path, a CI claim — must be **traceable to
the actual repo**, never invented or assumed:

- **Verify before you state.** Command names, CLI flags, supported agents, file paths,
  script names, and CI/release behavior must match what is really in `README.md`,
  `AGENTS.md`, `pyproject.toml`, `src/specify_cli/`, `scripts/`, `templates/`,
  `extensions/`, `presets/`, and `.github/workflows/`. The upstream `AGENTS.md` makes
  this its central lesson ("verify the actual CLI tool name before adding to
  `AGENT_CONFIG`") — hold the same bar.
- **Don't invent tooling.** Never fabricate a build/test/lint command, a flag, a script,
  or a supported agent that you have not confirmed exists. If you cannot verify a claim
  in-repo, say so and stop — do not guess.
- **No overstatement.** Do not promise behavior the toolkit does not have, or describe a
  template/command as doing something it does not. Describe what the code/templates
  **actually do**.
- These are internal engineering-kit docs, not published brand pages, so the SLP
  portfolio no-em-dash *content* convention does not gate the kit itself. Match the
  repo's existing Markdown house style instead (see **Validation**).

---

## Safe Operating Model

Human-led, agent-assisted:

- **Human decides strategy.** Andrew chooses the goal, scope, merge timing, and whether
  anything is scaffolded, generated, released, published, or leaves the machine.
- **Agents prepare narrow, reviewable changes.** Claude Code, Codex, and other
  assistants inspect, edit, validate, and explain — keeping diffs PR-sized and
  traceable to the repo.
- **Validation verifies by the repo's real tooling, read-first.** Unlike a docs-only
  repo, spec-kit **has** real tooling (ruff, pytest, markdownlint, CI). For a docs/kit
  change the applicable checks are markdownlint + `git diff --check` + a scope read; for
  code/template/script changes the applicable checks are ruff/pytest/manual command
  testing (`TESTING.md`). Never run the toolkit, a generator, or a release as a
  "validation" shortcut.
- **Andrew approves commit, push, merge — and every scaffold / generate / release /
  publish.** Agents may stage changes and propose messages; they do not write to
  history, to a remote, to PyPI, to a GitHub release, or to any project outside this
  repo on their own.
- **Handoffs preserve context** so the next human or agent continues without
  rediscovering the branch, WIP, validation, and blockers.

No exceptions. The human runs, or explicitly authorizes, any action that writes to
history, to a remote, to a release channel, or to a scaffolded project / external
service.

---

## Hard Rules

- **Protect the toolkit source of truth.** Do not edit `src/specify_cli/`, `templates/`
  (especially `templates/commands/`), `scripts/bash/` or `scripts/powershell/`,
  `pyproject.toml`, `extensions/`, `presets/`, `.github/workflows/`, or `tests/` as a
  side effect of another task. A change there propagates to every scaffolded project and
  every release — it belongs only in an explicitly scoped, reviewed change.
- **Keep multi-file invariants in sync.** spec-kit's design ties files together: adding
  or changing an agent touches `AGENT_CONFIG` (`__init__.py`), the CLI help/docstrings,
  `README.md`, the release scripts, **both** `update-agent-context.sh` **and** `.ps1`,
  and the devcontainer (see the upstream `AGENTS.md` checklist). The bash and PowerShell
  scripts must stay at parity. If a scoped task changes one side, change every paired
  side — or flag the gap. (This kit rollout changes none of them.)
- **Never inspect or expose secrets / private data.** Never read, print, `cat`, echo, or
  expose `.env`, `.env.*`, API keys, tokens, `GITHUB_TOKEN`/`GH_TOKEN`, PyPI/Trusted-
  Publishing credentials, or webhook URLs. `.env.example`-style placeholders are fine.
  Detect risk by **path and pattern**; if a path looks sensitive, do not open it —
  report it. There is no committed secret today; keep it that way.
- **No scaffold, generate, release, publish, or external action.** Do not run
  `specify init`, the release-package generators, a version bump, `gh release create`,
  a PyPI publish, the SDD workflow scripts, `update-agent-context.*`, or any
  CI/workflow/network call — not even "to verify." See **Never Run**.
- **Stay in scope.** Touch only the files the task names. This kit is **docs-only**:
  `CLAUDE.md`, the `AGENTS.md` overlay, and `.claude/commands/*.md`. Report unrelated
  problems — do not fix them in the same change.
- **No unrelated WIP.** Never stash, reset, revert, `clean`, or absorb someone else's
  uncommitted or untracked work. Stage only your own files, by path. If unrelated WIP
  blocks the task, report it as a blocker.
- **No commit / push / merge / release without approval.** Agents may stage changes and
  propose commit messages; Andrew approves every commit, push, PR, comment, merge,
  release, publish, and deploy. Approval for one does not extend to the next.
- **Accuracy over guessing.** Every claim the kit makes about spec-kit must be traceable
  to the repo (see **Documentation Accuracy & Claims Discipline**). If unsure, verify or
  say you could not.
- **If the base branch, remote, stack, or risk profile is unclear, stop and report.** Do
  not guess. See **Base Branch & Remote** — note especially that `origin` here is the
  **upstream `github/spec-kit`**, not a Some Luck fork.

---

## Never Run (the hard-stop list)

Do **not** execute any of the following without an explicit, specific, in-the-moment
instruction from Andrew that names the exact action:

- **`specify init` (any flags, including `--offline`).** It scaffolds a project, writes
  **outside this repo** into a target directory, may install agent command dirs, and
  (without `--offline`) fetches templates over the network. It is never a validation
  step.
- **`specify check`, `specify extension …`, `specify preset …`** and any other CLI
  subcommand that probes tools, fetches catalogs, or mutates state.
- **The release pipeline.** No version bump, no `gh release create`, no tag push, no
  package build/publish, no PyPI publish, no running of `.github/workflows/release.yml`,
  `release-trigger.yml`, or anything in `.github/workflows/scripts/`
  (`create-release-packages.sh` / `.ps1`, `create-github-release.sh`,
  `update-version.sh`, `get-next-version.sh`, `generate-release-notes.sh`,
  `simulate-release.sh`, `check-release-exists.sh`).
- **The SDD workflow scripts.** Do not run `scripts/bash/*.sh` or
  `scripts/powershell/*.ps1` (`create-new-feature`, `setup-plan`,
  `check-prerequisites`, `update-agent-context`, `common`) — they create branches and
  write/rewrite files, including agent-context files.
- **Package / environment setup.** No `uv sync`, `uv venv`, `uv pip install -e .`, `pip
  install`, or build (`hatchling`, `uv build`) without an explicit ask — these install
  or produce artifacts.
- **Any CI / workflow trigger** — `gh workflow run`, `gh release`, the docs publish
  (`docs.yml` / docfx), CodeQL, or the stale bot.
- **Any network or external API call** that fetches catalogs, templates, or releases, or
  that spends a token / hits a remote from this repo.
- `git push`, PR creation/merge, or any history rewrite, unless explicitly asked.

When in doubt, it goes on this list. Describe what you *would* run and let Andrew run it.

---

## Safe Commands (read-only / offline)

These are fine to run without asking:

- `git status`, `git log`, `git diff`, `git branch -vv`, `git remote -v`, `git show`
  (of non-secret files).
- Reading any Markdown / text / source file in the repo (`README.md`, `AGENTS.md`,
  `spec-driven.md`, `pyproject.toml`, `src/specify_cli/*`, `templates/*`, `scripts/*`,
  `extensions/*`, `presets/*`, `.github/workflows/*`, `docs/*`, `tests/*`).
- The docs-safe validation checks below.

This repo **does** have real Python tooling (ruff, pytest), Markdown lint, and CI.
Running ruff/pytest is read-only and safe in principle, but it is **not needed for a
docs/kit change** and may require `uv sync` / network — so treat any tool-install or
network step as **ask-first**. Never substitute a toolkit run, a generator, or a release
for validation.

---

## Validation

Pick the checks that match the change, and record **real** results (not assumptions).

**Docs / kit changes (this rollout).** The kit's Markdown is linted by CI
(`.github/workflows/lint.yml` runs `markdownlint-cli2` over `**/*.md`, excluding
`extensions/**`), so `CLAUDE.md`, `AGENTS.md`, and `.claude/commands/*.md` **are**
linted. The applicable checks:

```bash
git diff --check                 # whitespace / conflict markers
git status --short --branch
git diff --stat
git diff --cached --name-only
```

Plus, where the tool is already available (it may need a network fetch via `npx` — ask
first if so), the same lint CI runs:

```bash
markdownlint-cli2 "**/*.md" "#extensions/**"
```

Honor the repo's config (`.markdownlint-cli2.jsonc`): ATX headings (`#`), asterisk
emphasis (`*italic*`, `**bold**`), `indent: 2` for nested lists, **one** top-level `#`
per file, no duplicate sibling headings, and a language on every fenced code block.
MD013 (line length) is disabled — long lines are allowed — but match the surrounding
wrap width for readability.

**Code / template / script / workflow changes (NOT this rollout — for reference).** The
repo's real tooling, mirrored from CI (`test.yml`):

```bash
uvx ruff check src/              # Python lint
uv sync --extra test && uv run pytest    # test suite (3.11–3.13 in CI)
```

For anything that affects a slash command's behavior, follow `TESTING.md` — manual
testing through an AI agent against a scaffolded test project. **That scaffolding is a
human-gated step**, not something an agent runs unprompted.

**Validate by reading**, always: the change is traceable to the repo, every claim is
accurate, no secret/credential slipped in, no toolkit-source-of-truth file was touched
out of scope, and the multi-file invariants (bash↔powershell parity, `AGENT_CONFIG` ↔
README ↔ release scripts) are respected.

`.claude/` is **tracked normally** here — it is not in `.gitignore`. Stage with a plain
`git add .claude/commands/<file>.md`; no `git add -f` is needed. The per-machine
`.claude/settings.local.json` is excluded by the user's global git ignore and must never
be staged.

---

## Standard Workflow

Every change follows the same loop. Do not skip steps.

1. **Inspect** — `git status --short --branch` and `git diff --stat`. Know the branch,
   the working tree, and what is already changed before touching anything.
2. **Plan** — state the smallest PR-sized change and which files it touches. Name the
   risk tier (see `/brand-agent-selection`) and whether any toolkit source-of-truth file
   is involved.
3. **Edit** — make only those changes, matching the existing file style. Keep paired
   files (bash↔powershell, `AGENT_CONFIG`↔README↔release scripts) in sync when in scope.
4. **Validate** — run the checks that match the change (docs: markdownlint +
   `git diff --check`; code: ruff/pytest per `TESTING.md`) and read the output against
   accuracy, scope, and the multi-file invariants.
5. **Staged diff** — `git add` the intended files by path, then review `git diff
   --cached` and `git diff --cached --stat`. Confirm nothing unexpected is staged
   (no secret, no toolkit source-of-truth file, no unrelated WIP).
6. **Approval** — present the staged diff and proposed commit message. Wait for Andrew.
7. **Commit / push** — only after explicit approval, and only the approved scope.
   Scaffolding, generation, and releases remain separate, human-gated steps. Note that
   pushing requires a fork Andrew controls (see **Base Branch & Remote**).

---

## Forbidden Actions

Do not, unless the task explicitly says so and Andrew approves:

- Commit, push, open/merge a PR, comment, cut a release, publish a package, or deploy.
- Run `specify init`, any `specify` subcommand, a release generator, a version bump,
  `gh release create`, a PyPI publish, an SDD workflow script, `update-agent-context.*`,
  or any CI/workflow/network call.
- Modify `src/specify_cli/`, `templates/`, `scripts/`, `pyproject.toml`, `extensions/`,
  `presets/`, `.github/workflows/`, or `tests/` as a side effect of another task, or
  break a bash↔powershell / `AGENT_CONFIG`↔README↔release-script invariant.
- Add code, dependencies, a lockfile, configs, build tooling, or CI workflows that the
  task did not call for.
- Read or expose any secret, credential, token, or webhook URL.
- Run destructive git or filesystem commands (`git reset --hard`, `git clean -fd`,
  `git push --force`) without explicit, task-specific approval. Prefer `trash` over `rm`.

---

## Default Agent Lanes (Claude vs Codex)

spec-kit's split is **methodology / design judgment & cross-surface consistency vs
mechanical / structural toolkit work**:

- **Claude Code leads:** SDD methodology and design judgment, template and command-
  template wording that shapes downstream UX, README/docs narrative, risk-tier
  classification, release-readiness judgment, PR review, handoffs, and final synthesis
  of competing drafts.
- **Codex leads:** mechanical / structural work — the multi-file synchronization the
  upstream `AGENTS.md` describes (keeping `AGENT_CONFIG` ↔ CLI help ↔ README ↔ release
  scripts ↔ context scripts ↔ devcontainer aligned), **bash ↔ powershell parity
  passes**, catalog/schema formatting (`extensions/`, `presets/`), and link/anchor
  audits.
- **Human required (no agent ships or decides alone):** every `specify init` / scaffold
  / generate, every release / version bump / publish, every push / PR / merge / deploy,
  every change to template / CLI / script / workflow substance, and any network or
  external action.

If the work is mixed, **split it**: Codex leads the mechanical/parity/sync pass, Claude
leads the methodology/design judgment and the final synthesis. If the lane is ambiguous,
state both readings and ask Andrew. See `/brand-agent-selection`.

---

## Comparing Claude Code and Codex Outputs

This repo can run parallel agent builds (e.g. `docs/<task>-claude` vs
`docs/<task>-codex`) to compare how each agent handles the same task. To keep
comparisons fair:

- Each agent works on its **own branch**, named for the agent, off the **same base
  commit** (`origin/main`), with the **same task prompt** and constraints. Neither agent
  edits the other's branch.
- While comparing, suffix files by agent so both versions coexist: `<name>.claude.md` /
  `<name>.codex.md`.
- Use `/codex-claude-compare` to score both on instruction adherence, safety/scope,
  scaffold/generate/release safety, toolkit-source-of-truth protection, multi-file-
  invariant fidelity (bash↔powershell parity, `AGENT_CONFIG` sync), accuracy/source-
  traceability, validation quality, maintainability, and cross-repo portability.
- Smaller diffs are not automatically better — score for appropriate scope and clarity.
- The command produces a scorecard and recommendation, but **the human picks the winner
  and does the merge.** A branch that enables a scaffold/generate/release path, touches a
  toolkit source-of-truth file out of scope, breaks a bash↔powershell invariant, or makes
  an unverifiable claim cannot win.

---

## Unrelated WIP

- If the working tree already has uncommitted changes you did not make, **do not absorb
  them** into your commit. Stage only your own files by path.
- Do not stash, revert, or "tidy" someone else's WIP to get a clean tree. Work around it.
- If unrelated WIP blocks the task, report it as a blocker and ask how to proceed.

---

## Command Playbooks

| Command | Purpose |
|---|---|
| `/repo-handoff` | Read-only snapshot of repo state for a clean session handoff. |
| `/safe-commit` | Scope-, secret-, and toolkit-source-of-truth-checked staging + commit (asks before committing). |
| `/post-merge-sweeper` | Post-merge branch cleanup and `origin/main` sync verification. |
| `/pr-review` | Structured, toolkit/release-aware review of a branch or PR diff. |
| `/codex-claude-compare` | Compare Codex vs Claude output on the same task. |
| `/brand-agent-selection` | Pick the lead agent + risk tier, and resolve the accuracy/source-traceability posture before work. |

---

## Base Branch & Remote

- **Base branch:** `main`. The PR base is `origin/main`.
- **Remote:** the single remote `origin` is **`https://github.com/github/spec-kit.git`**
  — the **upstream public project**, *not* a Some Luck fork. This matters: **pushing or
  opening a PR requires a fork Andrew controls**, since pushing to `origin` (upstream)
  is not available here. Treat any push/PR as a human-gated step that first needs a fork
  remote configured. Do not push to `origin`.
- This kit is prepared as a **local docs-only branch** (`docs/agent-operating-kit`). It
  is staged for review only — no commit, push, PR, or merge happens without Andrew.

If the base branch, remote, stack, or risk profile is ever unclear, **stop and report** —
do not guess.

---

## Cross-Repo Reuse

This kit is meant to travel. When copying it into another Some Luck repo:

- Keep the safe operating model, the two governing boundaries, the hard rules, the
  approval gate, the default agent lanes, and the comparison conventions.
- Update only the repo-specific bits: the **risk axis** (here: toolkit-source-of-truth +
  prepare-vs-scaffold/generate/release/publish; elsewhere it may be original-IP/
  style-lock, validation-vs-live-execution, or a product-claim gate), the **external-
  action surface** (here: `specify init`, release generators, version bumps, GitHub/PyPI
  publish, CI/release workflows, SDD/context scripts — never assume a dry run exists),
  the **validation commands** (detect the target repo's real tooling; here it is
  markdownlint + ruff + pytest, not "no tooling"), and the **protected paths** (here:
  `src/specify_cli/`, `templates/`, `scripts/`, `pyproject.toml`, `extensions/`,
  `presets/`, `.github/workflows/`, `tests/`).
- **Adapt, do not clobber, an existing `AGENTS.md`.** Here `AGENTS.md` is spec-kit's own
  upstream agent-integration doc; this kit *preserves* it and only prepends a bounded
  overlay pointer. Never overwrite repo-specific guidance that is already correct.
- **Mind the remote.** Here `origin` is the upstream `github/spec-kit`, not a fork —
  confirm the push/PR target before any outward step. Do not copy single-repo specifics
  (another repo's schemas, build tooling, or webhooks) into a repo that does not have
  them.
