---
description: Pick Claude or Codex as the lead, classify the execution-risk tier, and resolve the accuracy / source-traceability posture before spec-kit work.
argument-hint: [task or file]
---

# /brand-agent-selection

Decide which agent should lead a piece of work in this repo, **classify the task's
execution-risk tier**, and — for anything that writes docs, templates, or code —
**resolve the accuracy / source-traceability posture before drafting**. This command is
advisory and docs-only: it plans and recommends. It does **not** commit, push, merge,
deploy, run `specify init` or any `specify` subcommand, a release generator, an
SDD/context script, a CI/workflow, or any network call.

This repo is **both** a toolkit/template/release repo (so the toolkit-source-of-truth and
scaffold/release axis applies) **and** a docs repo (so the agent-lane axis applies). Both
are below. (The command keeps its shared-kit name `brand-agent-selection`; in spec-kit
the "brand voice" step is replaced by the **accuracy / source-traceability** step.)

## Hard prohibitions (no agent ships or runs these alone)

Regardless of lane, an agent must **never** do the following without an explicit,
in-the-moment, human go-ahead:

- **Any scaffold / generate / release / publish action.** No `specify init` (any flags),
  no `specify` subcommand, no release-package generator, no version bump, no
  `gh release create` / PyPI publish, no SDD or context script run
  (`scripts/bash/*`, `scripts/powershell/*`, `update-agent-context.*`), no CI/workflow
  trigger, no network call. The toolkit *prepares*; running it, generating packages, or
  cutting a release is a separate, human-gated step. (See `CLAUDE.md` → **Never Run**.)
- **Out-of-scope edits to the toolkit source of truth.** Do not quietly edit
  `src/specify_cli/`, `templates/`, `scripts/`, `pyproject.toml`, `extensions/`,
  `presets/`, or `.github/workflows/`, or break a **bash ↔ powershell** /
  **`AGENT_CONFIG` ↔ README ↔ release-script** invariant, outside an explicitly scoped
  ticket. A change there propagates to every scaffolded project and every release.
- **Inaccurate or invented claims.** No fabricated command, flag, supported agent, path,
  or CI behavior; every claim must be traceable to the repo. (See `CLAUDE.md` →
  **Documentation Accuracy & Claims Discipline**.)
- **Exposing secrets.** Never read, print, or persist `.env`, tokens,
  `GITHUB_TOKEN`/PyPI credentials, or webhook URLs (`.env.example` placeholders are
  fine). Detect by path; if a path looks sensitive, do not open it.

If a task appears to require any of the above, stop and ask Andrew before producing.

## Classify the execution-risk tier (do this first)

- **Tier 0 — Kit / meta docs (safe to draft and stage):** the operating kit (`CLAUDE.md`,
  the `AGENTS.md` overlay, `.claude/commands/`) and prose-only doc edits that change no
  toolkit behavior, template, script, schema, or packaging. An agent may prepare a
  PR-sized change and propose a commit. **This kit rollout is Tier 0. Default here.**
- **Tier 1 — Toolkit source-of-truth & substantive docs (draft within a scoped task;
  tool-validated; human review before merge):** edits to `src/specify_cli/`, `templates/`
  (incl. `templates/commands/`), `scripts/bash/` + `scripts/powershell/`,
  `extensions/`, `presets/`, `pyproject.toml`, `.github/workflows/`, `tests/`, or
  substantive `README.md`/`spec-driven.md`/`docs/` changes. An agent may draft and
  validate (ruff, pytest, markdownlint, `TESTING.md` for command-behavior changes), must
  keep the **multi-file invariants** in sync, and must mark the result for human review.
  Editing the release pipeline or `AGENT_CONFIG` is the high-stakes end of this tier —
  extra care and explicit human review.
- **Tier 2 — Scaffold / generate / release / publish / external (human-only; agent
  prepares only):** any `specify init`, release generator, version bump, GitHub/PyPI
  publish, SDD/context-script run, CI/workflow trigger, network call, deploy, or
  push/merge. An agent may **describe and prepare** the steps; **only Andrew acts.**

State the tier in the output. When in doubt, assume the higher tier and stop at the gate.

## Default agent lanes (Claude vs Codex)

- **Claude Code leads:** SDD methodology and design judgment, template/command-template
  wording that shapes downstream UX, README/docs narrative, risk-tier classification,
  release-readiness judgment, PR review, repo handoffs, and final synthesis of competing
  drafts.
- **Codex leads:** mechanical / structural work — the multi-file synchronization the
  upstream `AGENTS.md` describes (keeping `AGENT_CONFIG` ↔ CLI help ↔ README ↔ release
  scripts ↔ context scripts ↔ devcontainer aligned), **bash ↔ powershell parity passes**,
  catalog/schema formatting (`extensions/`, `presets/`), link/anchor audits, and
  cross-file consistency sweeps.
- **Human required (no agent ships or decides alone):** every Tier 2 action above, plus
  any merge/push/deploy and any change to template / CLI / script / workflow substance.

If the work is mixed (e.g. adding an agent, which needs both *judgment* about fit and a
*sync* across six files), **split it**: Codex leads the mechanical sync/parity pass,
Claude leads the design/methodology judgment and the final synthesis. If the lane is
ambiguous, state both readings and ask Andrew before producing.

## Resolve the accuracy & source-traceability posture (for any docs / template / code)

spec-kit is a toolkit, so the pre-draft step is **accuracy**, not brand voice. **Never
guess a fact.**

1. **Identify the claims the task will make.** List the command names, flags, supported
   agents, file paths, scripts, and CI/release behaviors the change will assert.
2. **Trace each to the repo.** Confirm against `README.md`, `AGENTS.md`,
   `pyproject.toml`, `src/specify_cli/` (`AGENT_CONFIG` for agents), `scripts/`,
   `templates/`, `extensions/`, `presets/`, and `.github/workflows/`. If a claim cannot
   be verified in-repo, do not assert it — say so and stop.
3. **Respect the multi-file invariants.** If the change touches one side of a pair
   (bash/powershell, `AGENT_CONFIG`/README/release-scripts), plan the matching side too,
   or flag the gap explicitly.
4. **Pick validation to match the tier.** Tier 0 docs: `git diff --check` + markdownlint
   + accuracy read. Tier 1 code/template/script: ruff + pytest + (for command behavior)
   the `TESTING.md` manual pass. Never substitute a scaffold/generate/release for
   validation.
5. **Prepare for review only.** Produce diffs as reviewable changes. Do **not** scaffold,
   generate, release, or publish — those are human-gated Tier 2 actions.

## How to compare outputs (when both agents run)

- Each agent works on its **own branch**, off the **same base commit** (`origin/main`),
  with the **same task prompt** and constraints. Neither agent edits the other's branch.
- Use `/codex-claude-compare` to score both on instruction adherence, safety/scope,
  scaffold/generate/release safety, toolkit-source-of-truth protection, multi-file-
  invariant fidelity, accuracy/source-traceability, secret handling, maintainability, and
  portability.
- Smaller diffs are not automatically better — score for appropriate scope and clarity.
- The command produces a scorecard and recommendation, but **the human picks the winner
  and does the merge.** A branch that enables a scaffold/generate/release path, touches a
  toolkit source-of-truth file out of scope, breaks an invariant, or makes an
  unverifiable claim cannot win.

## Branch & file conventions (for comparisons)

- Branches: `docs/<task>-claude` and `docs/<task>-codex` for docs/kit work; a descriptive
  branch (with the `-claude` / `-codex` suffix) for any larger scoped change. Same base
  commit, same prompt.
- While comparing, suffix files by agent so both versions coexist: `<name>.claude.md` /
  `<name>.codex.md`.
- Keep both drafts until Andrew chooses. Do not overwrite one agent's draft with the
  other's, and never delete or "tidy" an agent draft as a side effect of another task.

## Cross-lane reuse (directional)

When work reuses something that originated in the other lane, reuse flows in a set
direction — start from the lane that owns the system, then let the other agent adapt it:

- A **mechanical/structural reuse** (re-applying a sync/parity pattern or a catalog/schema
  format) starts from **Codex**, then Claude reviews the design/UX fit.
- A **design/methodology reuse** (re-applying an SDD pattern or template approach to a new
  surface) starts from **Claude**, then Codex normalizes it and runs the consistency /
  parity pass.

This keeps whichever agent owns the underlying work as the origin of truth, while the
receiving agent handles the adaptation.

## When to synthesize

Synthesis is **Claude Code's lane** and is still human-approved. Synthesize when each
draft has distinct strengths and merging clearly beats either alone. Produce the
synthesized result as a new candidate (its own file/branch), show what was taken from
each source, and present it for approval — do not silently replace either source. Promote
to a canonical, unsuffixed file **only after human review**.

## Adapting this kit for a related repo

This is the toolkit/template/release variant of the shared Some Luck operating kit. To
adapt it for a related repo:

1. **Copy** `CLAUDE.md`, the `AGENTS.md` overlay (or a full `AGENTS.md` pointer if none
   exists upstream), and `.claude/commands/` into the target repo.
2. **Keep as-is:** the safe operating model, the hard prohibitions, the approval gate, the
   execution-risk tiers, the default agent lanes, and the comparison conventions.
3. **Update the repo-specific bits:**
   - **Risk axis** — here it is **toolkit-source-of-truth + prepare-vs-scaffold/generate/
     release/publish**. For a creative repo, swap it for the original-IP/style-lock gate;
     for a static brand repo, for its product-claim gate; for a control-plane/pipeline
     repo, for its validation-vs-live-execution gate.
   - **External-action surface** — list that repo's outward actions (here: `specify init`,
     release generators, version bumps, GitHub/PyPI publish, CI/release workflows,
     SDD/context scripts, network fetches). Never assume a dry run exists.
   - **Validation commands** — detect the target repo's actual tooling. Here it is
     markdownlint (`.github/workflows/lint.yml`) + `uvx ruff check src/` +
     `uv run pytest` (`.github/workflows/test.yml`) + `TESTING.md` manual passes — **not**
     "no tooling." Never assume a script exists without checking.
   - **Protected paths** — here: `src/specify_cli/`, `templates/` (incl.
     `templates/commands/`), `scripts/bash/` + `scripts/powershell/`, `pyproject.toml`,
     `extensions/`, `presets/`, `.github/workflows/`, `tests/`. `.claude/` is tracked
     normally (only the per-machine `.claude/settings.local.json` is excluded by the
     global git ignore).
   - **Remote** — confirm whether `origin` is a fork or upstream. Here `origin` is the
     **upstream `github/spec-kit`**, so a push/PR needs a fork Andrew controls; PR base is
     `origin/main`.
4. **Do not** copy single-repo specifics (another repo's schemas, build tooling, or
   workflows) into a repo that does not have them.

## Output format

```markdown
# Agent & Risk-Tier Selection - <task or file>

## Classification
- Work type: <SDD/design or docs narrative judgment vs schema/parity/sync / template-
  formatting / catalog-consistency mechanical work>
- Execution-risk tier: <Tier 0 kit/meta | Tier 1 toolkit-source-of-truth or substantive docs | Tier 2 scaffold/generate/release/external>
- Lead agent: <Claude Code | Codex | split (who does what)>
- Rule applied: <default lane | Andrew override + reason>

## Accuracy & source-traceability posture (if docs/template/code is involved)
- Claims to make: <commands / flags / agents / paths / CI behavior the change asserts>
- Traced to: <README / AGENTS.md / pyproject / src/specify_cli / scripts / workflows | "n/a">
- Multi-file invariants in play: <bash↔powershell, AGENT_CONFIG↔README↔release-scripts, or none>
- Validation planned: <git diff --check + markdownlint | ruff + pytest + TESTING.md | ...>

## Conventions (if running both agents)
- Branch(es): docs/<task>-claude | docs/<task>-codex
- File name(s): <name>.claude.md | <name>.codex.md
- Promotion target (after human review): <name>.md / merged branch

## Approval gates / prohibitions
- <scaffold/generate/release action / out-of-scope toolkit edit / broken invariant /
  unverifiable claim / secret exposure / merge-push-deploy — list any that apply; note the
  fork/upstream caveat if a push/PR is implied>

## Next step for Andrew
- <propose drafting, comparison, synthesis, or promotion — await approval; no
  scaffold/generate/release, no out-of-scope toolkit edit, no unverifiable claim>
```
