# AIND plugin — working notes (CLAUDE.md)

Context for working **on** the AIND plugin itself. (Not to be confused with
`project-template/CLAUDE.md`, which is the template a *consuming* project copies into its own
`.claude/`.)

## What this repo is

The design **and** implementation of an **AI-Native Dev (AIND)** flow: a multi-agent pipeline
that takes an Azure DevOps (ADO) user story → readiness intake → implementation plan (GitHub PR)
→ build → review, with a cross-cutting "dreaming" improvement loop. This repo is itself a
**plugin for both Claude Code and GitHub Copilot CLI** (manifests: `.claude-plugin/plugin.json` for
Claude, `.github/plugin/plugin.json` for Copilot; name `aind`) that ships the flow's commands,
skills, scripts, hooks, and the seed rubric. A consuming project installs the plugin and layers its
own `.claude/` (rules, edited rubric, project skills) on top. The two hosts share one behavior layer
— only the manifest + hook format differ per host (D22).

## Design docs (read these first for the "why")

- **`design-log/STATUS.md`** — **where things stand right now** (what's built/validated, what's
  next, plus the at-a-glance **implementation-status matrix**). This file (`CLAUDE.md`) holds only
  **stable rules**; anything fluid lives in `design-log/STATUS.md`. **Rule: for current status or
  next steps, read `design-log/STATUS.md` — do not add status prose here, and update
  `design-log/STATUS.md` (not this file) as work lands.**
- **`design-log/design-doc.md`** — how the flow works (actors, phases, status model, glossary).
- **`design-log/`** — the decisions **D1–D48**, **one file per decision** (`D<N>-<slug>.md`) with an
  index at `design-log/README.md`. This is the source of truth for *why* things are the way they
  are. Key ones to know: D4 (single `AIND status` tag invariant),
  D5 (plan PR + resolvable assumption threads), D6 (manual/local v0 scope; automation descoped),
  D10 (separate plan PR, `/plans/<id>/plan.md`), D11 (two-layer hybrid rubric), D13 (merge-then-tag),
  D16 (dreaming phase), D17 (AIND-LINKS), D18 (onboarding agent). A new decision is a **new file**
  (`D47-…`), never an edit to a shared log — so parallel feature PRs don't collide on it.
- **`docs/plans/`** — the planned-feature backlog, one subfolder per feature, each a standalone PR
  (`docs/plans/README.md` indexes them).
- **`docs/` site** — the **user-facing docs**, published via GitHub Pages: `index.html` (the
  interactive flow diagram / Home), `getting-started.html` (setup + first run), `docs.html`
  (reference: commands, agents, skills, config), sharing `docs/assets/aind.css`.
- **`README.md`** — the lean GitHub landing page (points at the `docs/` site).

## Repo layout

```
.claude-plugin/plugin.json   manifest (name: aind)
commands/   onboard, kickstart, research, new-item, intake, plan, approve-plan, implement, complete, dream   (human entry points; namespaced /aind:*)
skills/     aind-workitem, aind-status, aind-comment, aind-plan-pr, aind-preflight
scripts/    bash mechanics over az + gh + curl/jq (the deterministic layer); aind-forge.sh = the GitHub/ADO code-host adapter (D36); aind-tracker.sh = the ADO-Boards/file work-item tracker adapter (D46); aind-usage.sh = per-phase usage telemetry (D42); aind-research.sh = pre-story research findings paths (D48); aind-writing.sh = prints the effective writing guide (D56)
hooks/      hooks.claude.json + check-claude-comment.sh (Claude); hooks.copilot.json + check-copilot-comment.{ps1,sh} (Copilot)  — signing enforcement, per-tool format
.github/plugin/plugin.json   Copilot CLI manifest (-> hooks.copilot.json); Claude uses .claude-plugin/plugin.json
rubric/intake-rubric.seed.md                            (D11 core; onboarding copies to project)
writing/guide.md    default writing guide for human-facing text, read at runtime (D56; project adds .claude/writing-guide.md)
project-template/  CLAUDE.md, aind.settings.sample.json, aind.env.sample, writing-guide.md, rules/_TEMPLATE.md   (what a project copies in)
agents/     reviewer.md (cold code-PR reviewer, D26); dreamer.md (cold lessons synthesiser, D30)
docs/       index.html + getting-started.html + docs.html + assets/aind.css   (the user-facing site, GitHub Pages)
design-log/ D<N>-<slug>.md decisions + README.md index + design-doc.md (how-it-works) + STATUS.md (current status)
```

## Current status (2026-07-28)

- **Per-phase usage telemetry — raw tokens (work-item attachment) + time (numeric field), no cost
  (D42, 2026-07-28, live-validated — intake single-tree + implement in worktree mode; anchor/label
  fixes 2026-07-29 from a log-based drift study).** Each ADO-touching phase
  (`/aind:intake`, `/aind:plan`, `/aind:approve-plan`, `/aind:implement`, `/aind:complete`) records **raw usage only** onto
  the work item — a **per-model, per-token-type** token breakdown + wall-clock time — with **no cost,
  no rate card, no rendered on-item view** (pricing is done entirely offline against the stored data,
  a separate story, so history can be re-priced anytime). Opt-in via a `telemetry` block in
  `.claude/aind.settings.json` (`enabled` + optional numeric `durationField`). Each phase brackets its
  work with `aind-usage.sh begin`/`report`; measurement is by **timestamp window** over the agent
  host's on-disk per-session events, so attribution is per-phase even when phases share a session. A
  **host-aware collector** (aind-forge-shaped, on the *agent*-host axis): Claude reads
  `~/.claude/projects/<slug>/<session>.jsonl` → dedupes by `message.id`, folds in the
  `<session>/subagents/*.jsonl` (so a build total includes the reviewer), reduces to a per-model map
  from `message.model`+`message.usage`; Copilot reads `~/.copilot/session-state/<session>/events.jsonl`
  → a single `copilot` bucket with **output tokens only** (its logs carry no per-message model or
  input/cache). **Truth = the token breakdown as an append-only JSON attachment per phase-run**
  (`aind-telemetry-<id>-<phase>-<agent>-<stamp>.json`, `wit/attachments` REST + an `AttachedFile`
  relation); **time = the numeric `durationField`** (queryable). New script `aind-usage.sh`
  (`_attach_upload`/`_attach_link` + the `_field_accumulate` from aind-status.sh's tag PATCH; `/fields/…`
  and `/relations/-` built inside jq for the MSYS trap); `.aind/usage/` gitignored. Best-effort/never
  blocks a phase; inert unless enabled — the tokens+time twin of the D30 lessons exhaust. Rejected an
  earlier single-token-total field (opaque + a false cost proxy: cache-reads were ~97% of tokens but
  ~61% of cost) and a rendered on-item table (token/UI clutter) in favour of raw-in-attachment +
  offline pricing. Config/packaging side of the D1–D15 line; the flow, status model, gates, and PR
  contract are untouched.
- **Config streamlined into two files, created by onboarding (D41, 2026-07-23, live-validated
  end-to-end).** Per-project config split: **`.claude/aind.settings.json`** (shared,
  checked in — ADO org/project, code host, repo, integration branch, branch prefixes, and the
  `worktree` block) + **`.claude/aind.env`** (gitignored — PAT + optional `AIND_ACTOR` only). The
  `AIND_*` env vars stay the interface; only the loaders changed (`aind-common.sh` +
  `aind-preflight.sh` source `aind.env` then jq-map the settings JSON into any unset `AIND_*` var,
  CRLF-stripped, already-set-`AIND_ADO_ORG` still short-circuits). **Worktree opt-in is now
  `worktree.enabled: true`** in the settings file (was file-presence); `aind-worktree.sh` reads the
  nested `.worktree.*` keys; **clean break** — the old `aind-worktree.config.json` is no longer read.
  `/aind:onboard` (gained `AskUserQuestion`) and `/aind:kickstart` now **create and fill** both files
  (PAT as a `<pat>` placeholder — never a real secret) and append the gitignore lines idempotently,
  instead of dropping `.sample` copies. New `project-template/aind.settings.sample.json`; `aind.env.sample`
  shrunk to secrets; `aind-worktree.config.sample.json` deleted; `project-template/CLAUDE.md`, README,
  GETTING-STARTED updated. Script + docs + templates only; the flow, status model, gates, and PR
  contract are untouched. Distinct config/packaging-side change; same spirit as D36/D37.
- **Share `node_modules` across worktrees — `symlinkDirs` (D39, 2026-07-22, offline-validated;
  live-validation pending).** Builds the large-dir-sharing extension D37 named-not-built, for
  front-end work where re-installing per worktree is slow/heavy. New optional **`symlinkDirs`** list
  in `.claude/aind-worktree.config.json`: on `aind-worktree.sh ensure`, each repo-relative dir is
  **linked** from the worktree to the same dir in the main checkout — a **directory junction** on
  Windows (`MSYS_NO_PATHCONV=1 cmd /c mklink /J`; no admin / no Developer Mode, unlike a `mklink /D`
  symlink; same-volume only, which holds inside the repo) and `ln -s` on Unix. A missing target is
  `mkdir`'d empty (+ warned) so install-from-worktree writes *through* the junction into the one
  shared store. **The load-bearing correctness point is teardown:** the `copyFiles` teardown uses
  `rm -rf`, which *through a junction would delete the real `node_modules` in the main checkout* — so
  `symlinkDirs` has its **own** unlink step (`aind_wt_unlink_dirs`) that runs **before** the copyFiles
  delete and before `git worktree remove`, in **both `remove` and `prune`**, removing only the **link**
  (`cmd /c rmdir` on Windows removes a junction without following it; `rm` the symlink on Unix) —
  **never `rm -rf`**. Iterated from the config list, not `test -L` probing (junctions are unreliable
  to detect on MSYS). **Shared state is a documented trade-off** (a branch changing deps re-installs
  into the shared store; a concurrent install in one worktree can disturb another's build) — docs
  **recommend pnpm** where per-branch isolation matters and offer `symlinkDirs` as the portable
  mechanic for npm/yarn. Generic list (also `.next/cache`, `.venv`, …). **Strict no-op when
  `symlinkDirs` is absent/empty** (regression bar). Script + docs only: `aind-worktree.sh`,
  `aind-preflight.sh` (reports shared dirs, warns on a not-yet-present target), the sample config,
  README/GETTING-STARTED/project-template. Windows `cmd` calls guarded with `MSYS_NO_PATHCONV=1`
  (leading-slash argv family). Requirements/design record folded into Appendix A of
  `files/implementation-plan-worktrees.md`. Distinct axis from D22 (agent host) and D36 (code host);
  same working-tree-layout axis as D37.
- **Worktree close-out returns the session to the main checkout first (D40, 2026-07-22,
  offline-validated).** Refines D37's drive-from-main teardown. The coder grounding runs build/test
  with `cd "<worktree>"` and the host shell's cwd **persists**, so `/aind:implement` ends parked
  *inside* the worktree; running `/aind:complete` / `/aind:approve-plan` from there made
  `git worktree remove` refuse (own-cwd lock — visible) **and** silently skipped the integration
  fast-forward (the cleanup script saw the worktree's code branch as `HEAD`, not integration → local
  main left behind origin while the terminal tag still succeeded). Both close-out commands now `cd` to
  the main checkout as their first step via a new **`aind-worktree.sh main-root`** verb (resolves main
  from inside a linked worktree). Fix is **agent-executed** by necessity: only moving the parent
  session shell frees the OS lock and re-points the cleanup's git ops at main — a subprocess `cd`
  can't. `/aind:plan` + `/aind:implement` grounding notes corrected (the old "cwd stays on main" claim
  was false in a persistent shell). `prune` stays the fallback for a genuinely stranded worktree.
- **Merge-conflict detection + rebase resolution in the review loop (D38, 2026-07-16, live-validated
  2026-07-17).** Parallel worktrees (D37) let a code PR go **conflicting** the moment
  another PR merges under it; the loop now sees and clears that. **Detection is a PR read, not a run**
  (keeps the reviewer cold/read-only per D35): new forge verb `forge_pr_mergeable` normalises
  `gh mergeable` / ADO `mergeStatus` to `MERGEABLE|CONFLICTING|UNKNOWN`; surfaced through
  `aind-review-pr.sh` in `fetch` and a new polling `mergeability` phase (both hosts compute it
  **asynchronously**, so `UNKNOWN` is polled briefly then treated as **advisory, non-blocking** — only
  a confirmed `CONFLICTING` blocks). The reviewer flags a `CONFLICTING` PR as a **CRITICAL** finding
  in its **summary** (no `file:line`, so not an inline thread) under the synthetic locus
  `merge:integration`. **Resolution** (fixes recorded lesson 57-coder): `aind-revise-code-pr.sh` gains
  a `rebase` phase (fetch integration, rebase the PR head, leave conflicts in-tree for the coder) and
  its `push` is now **force-with-lease-aware** (detects a rebase-diverged remote via
  `git merge-base --is-ancestor` and force-with-leases only then; plain fast-forward otherwise).
  `/aind:implement` wires this into the `CHANGES_REQUESTED` branch of the review loop and the
  Stuck-state note. **Kept reactive, not proactive** (no pre-emptive rebase before every push).
  Offline-validated (script `bash -n`; mergeStatus mapping + force-push guard exercised in a throwaway
  repo) then **live-validated end-to-end** on a real conflicting PR (reviewer flagged `CONFLICTING`,
  coder rebased + force-with-lease-pushed, re-review returned `CLEAN`). Distinct axis from D22 (agent
  host) and D36 (code host).
- **Parallel work via AIND-owned git worktrees (D37, 2026-07-15, built on `feat/worktree-parallelism`,
  offline-validated; live-validation pending).** Opt-in by the presence of
  `.claude/aind-worktree.config.json` (`worktreeRoot` default `.claude/worktrees`; a `copyFiles` list
  of gitignored files — `aind.env`, `settings.local.json`, project `.env` — copied into each fresh
  worktree). Every PR-creating path runs in its own **per-phase** worktree keyed `<id>-<phase>`
  (`/aind:plan`→`<id>-plan`, `/aind:implement`→`<id>-impl`); `/aind:approve-plan` and `/aind:complete`
  retire them. **`/aind:dream` is intentionally single-tree** (occasional cross-story flow, not
  per-story parallel work; its lesson emission uses no checkout, only its synthesis PR touches the
  tree — run it standalone from a clean main checkout). **Session model = drive-from-main:** the session cwd stays on the main checkout and
  *drives* a worktree by path (a process can't remove its own cwd worktree — Windows-hard); parallelism
  = multiple main-checkout terminals, each driving one story. New portable script `aind-worktree.sh`
  (`enabled`/`root`/`path`/`ensure`/`ensure-plan`/`list`/`remove`/`prune`); the PR scripts gain a
  one-line subprocess-`cd` into the worktree (session cwd untouched) and teardown folds into the
  existing `cleanup` paths. **Strict single-tree no-op when the config file is absent** (regression
  bar). **Two Windows gotchas handled** (same family as the existing ones): jq emits **CRLF** → strip
  `\r` off every parsed value; `git worktree list` prints **native `C:/`** paths vs our MSYS `/tmp` →
  normalise the root via `cygpath -m` for the prefix filter. Coder grounding (pin `$WT` as project
  root, cd-per-shell, worktree-rooted file ops, main-tree-clean guard) is the load-bearing mitigation
  of drive-from-main. `node_modules`/large-dir sharing is deferred to the project (pnpm). Offline
  smoke test green (18/18: opt-in toggle, create+copyFiles, reuse, list, main-untouched,
  self-removal guard, no-force teardown, prune). **Requirements/design record in
  `files/implementation-plan-worktrees.md`.** Distinct axis from D22 (agent host) and D36 (code host).
- **Pluggable code host — GitHub OR Azure DevOps Repos (D36, 2026-07-13, live-validated).** Code,
  PRs, and PR comments can live on either host, selected per-project by `AIND_CODE_HOST=github|ado`
  (+ `AIND_ADO_REPO`). Script-only change: a **forge adapter** (`scripts/aind-forge.sh`) dispatches
  every PR/comment/thread verb to `gh` or `az repos` + the ADO PR Threads REST API (reusing the ADO
  PAT); `commands/`, `skills/`, `agents/` are unchanged. **Terminology:** this "code host" axis is
  **distinct** from D22's "second host" (the *agent* host, Claude vs Copilot) — two orthogonal axes.
  `aind_gh_signature` → host-aware `aind_pr_signature`; onboard detects the host from the git remote,
  kickstart asks. Live-validated end-to-end on ADO Repos (plan→build→review→complete). Full plan in
  `implementation-plan-ado-code-host.md`.
- **Dual-host: runs on Claude Code AND GitHub Copilot CLI (D22, 2026-06-30).** One behavior layer
  (commands/skills/scripts); a second manifest (`.github/plugin/plugin.json`) + per-tool hooks
  (`hooks.claude.json` / `hooks.copilot.json`) absorb the only incompatibility. Copilot needs Git's
  `bash` on PATH (Windows) — see the Copilot lesson below. Claude side re-validated (intake, WI 18,
  under the renamed hooks); Copilot intake E2E being confirmed.
- **Greenfield onboarding — `/aind:kickstart` built & live-validated (D31, 2026-07-08).**
  The greenfield twin of `/aind:onboard`: for a **new project with no code to scan**, it elicits
  the project's shape through a **guided conversation** (three lenses — functional/domain, technical
  layers, cross-cutting concerns — plus operational config, reading any design docs pointed at), then
  drafts the *same* `.claude/` config onboarding produces. Warm in-session command (it authors; per
  the warm/cold line), reusing onboarding's tooling — `_TEMPLATE.md`, `project-template/CLAUDE.md`,
  the seed-rubric/env copy, `aind-preflight.sh` — so it added **no new scripts** (`commands/kickstart.md`
  only). Same gate as onboard (suggest-don't-assert, GREENFIELD DRAFT files, config-layer only), with
  one greenfield rule: **never fabricate a convention** — an undecided point becomes a visible `TODO`,
  not a rule. Proposes the whole `.claude/` tree for validation before writing. Skills are stubs
  carrying the *intended* build/test/run command marked unverified (no toolchain yet). Complementary
  to onboard: kickstart bootstraps before code, `/aind:onboard` reconciles the drafts once code exists.
  Skills are framed as **deterministic dev workflows** — build/test/run/lint as the common core plus
  deploy/migrate/seed/codegen/format/e2e where intended — not just build/test/run (same broadening
  applied to `/aind:onboard`). **Live-validated** in a session run; shipped in v0.10.0.
- **Intake dependency gate — built (D32, 2026-07-08), live-validation pending (v0.10.1).** Intake
  now validates that a story's *dependencies are implemented*, not just *named* (the O5 rubric
  criterion only checks naming). New script `aind-deps.sh` resolves the item's ADO **Predecessor**
  links, classifies each linked story `IMPLEMENTED`/`NOT IMPLEMENTED`/`UNKNOWN` (implemented = AIND
  `Implementation complete` tag, or a done-like ADO state for a non-AIND dependency), and emits
  `DEPS_VERDICT: NONE|MET|UNMET`. `commands/intake.md` gains this as **step 4**, a *command-level*
  gate (not a rubric criterion): an `UNMET` verdict **declines** the story **without touching the
  readiness score** — a flawless story can score 100 and still be declined for an unbuilt
  dependency, with the unmet stories named in a **Dependencies** comment section. Offline-validated
  (jq picks only `Dependency-Reverse`; helpers unit-checked); live-validate next against a story with
  a linked, unfinished predecessor.
- **Plan phase = implemented & live-exercised.** **Intake is live-validated** end-to-end
  (fail→fix→pass, signed comments, tag transitions, scoring, table output). **Onboarding
  (`/aind:onboard`) is validated.** **Planner create-path validated** (plan PR + assumption
  threads), now with the **enriched plan template (D23)** — Keep-it-simple/non-goals, conditional
  data contracts, a dependency-ordered task breakdown whose tasks cite the project's `rules/*.md`
  (not hardcoded domains), a Considerations section, and a sourced Definition-of-done checklist;
  live-validated on a real story (AB#19), where the simplicity bias visibly held (the planner
  declined an unrequested shared-nav-config refactor and logged it as a non-goal). **`/aind:approve-plan`
  is live-validated:** it correctly refuses while the plan PR is unmerged and, once merged, sets
  `Ready for implementation` and runs the plan-branch cleanup. **Plan-revision loop built (D21):**
  a re-run of `/aind:plan` on a story with an open plan PR enters revise mode — reads the PR's
  comments/threads and folds them into the same PR (`aind-revise-plan-pr.sh`). Revise path is
  implemented; confirm live next.
- **Role packaging settled (D19→D20, 2026-06-26).** Intake and the planner were briefly trialed as
  cold subagents (D19) then **reverted to in-session slash commands** (D20): live testing showed the
  subagent friction (permission re-prompts from fresh contexts, command→Task→subagent indirection,
  cold re-grounding cost) wasn't worth it for roles that author artifacts a human reviews. Per-role
  model is handled by **choosing the session model per invocation** (`claude --model …` / `/model`) —
  natural since the two phases are gated apart. Cold subagents stay reserved for the independent
  build-phase checks.
- **Build phase — coder built (D24, 2026-06-30).** The coding agent is the **warm in-session command
  `/aind:implement`** (per D20 — it authors, it is not an independent check): a **single** rule-driven
  coder (per-domain conventions come from each task's cited `rules/*.md`, D23), with **polish as its
  final in-context phase** (D7, no structural change). It grounds from the merged plan + cited rules +
  project build/run **skills** (D18 — dev skills are the project's, not the plugin's); its new plugin
  script is `aind-open-code-pr.sh` (the GitHub-flow twin of `aind-open-plan-pr.sh`). The coder
  **generates** its branch as `[type]/<id>-<short-name>`; the PR stays the only handle (D17).
  `commands/implement.md` + the script are written and **live-validated** end-to-end.
- **Build phase — code reviewer built & live-validated (D26, 2026-07-01).** Phase 4 review is
  now implemented as a **cold reviewer subagent** (`agents/reviewer.md`, `name: aind-reviewer`,
  strong-model override) driven from **inside `/aind:implement`**: after the code PR is opened the
  command spawns the reviewer (via `Task`, passing only the work-item id + PR number — coldness is
  structural), the **warm coder** fixes or rebuts findings, and it re-spawns **up to 3 passes**. The
  reviewer challenges the diff against the merged plan **and the full project rule + skill set** (an
  asymmetry with the coder, which obeys only each task's *cited* rules), with a deliberately strict
  **CRITICAL+WARNING-block** gate (only SUGGESTION is non-blocking; an objective/taste split keeps the
  loop from deadlocking on nits). It posts resolvable PR threads + a summary and **never authors
  fixes** (no `Edit`/`Write`, never commits/pushes). Tag stays `In implementation` throughout; a
  3-pass deadlock escalates to a human (PR summary + a signed `reviewer` ADO comment, tag unchanged);
  a reviewer that can't ground returns `CANNOT-REVIEW` → the coder raises `Needs attention` (D12). New
  plugin script: `aind-review-pr.sh` (`fetch`/`digest`/`summary`/`thread`/`resolve`/`reply`). **Scope
  ends at reviewer-approval or human-tiebreak** — no merge, no terminal tag.
  **Reviewer does not run build/lint/test (D35, 2026-07-09, prompt-only fix).** The reviewer had
  `Bash` (for `aind-review-pr.sh`) and was told to read the project skills, but the prompt never
  said whether to *run* their build/lint/test commands — so it improvised and re-ran them every
  pass, duplicating the coder's pre-PR A6 gate up to 3×. `agents/reviewer.md` now states the
  boundary (Constraint §7 + skills-step/Bash-line clarifiers): the reviewer **reviews by reading the
  diff**; a code-won't-build / test-won't-pass is a *finding to report* (`file:line`), not something
  it executes. The coder still runs build+tests (the objective gate lives with it, D34); a green
  suite is never the reviewer's evidence anyway (D33).
- **Build phase — merge gate + terminal completion built & live-validated (D27, 2026-07-01).**
  The build phase closes out with the human-run command **`/aind:complete <id> [pr]`** — the twin of
  `/aind:approve-plan`. It **verifies the code PR is MERGED (refuses otherwise)**, writes the terminal
  `Implementation complete` tag, posts a signed `coder` completion note, and cleans up the merged code
  branch — in that order (**merge-then-tag**: a tag-write failure leaves the item recoverable, never
  false-complete; cleanup last so a hygiene hiccup can't corrupt status). It does **not** merge — the
  human merges in GitHub and this records the result (D13 realised as *verify-then-tag*, not
  command-merges; matches approve-plan). The code PR is found by **search on the work-item id** (title
  `(AB#<id>)` / `AIND-LINKS` marker; explicit `[pr]` override; refuses on none-merged/no-match/ambiguous),
  since the coder-generated branch is non-derivable (D17). Branch cleanup is tuned for
  auto-delete-on-merge: remote deleted only if present, stale ref pruned, lingering local branch
  removed (switching off it only when the tree is clean). New plugin script: `aind-complete.sh`
  (`verify`/`cleanup`). Merge stays a human act in GitHub; `/aind:complete` records it.
- **Build phase — code-revision loop built & live-validated (D28, 2026-07-01).** `/aind:implement`
  is now **mode-aware** (the twin of the plan-revision loop D21): a re-run on a story with an **open
  code PR** enters **revise mode** — you *steer the coder from the PR*. It checks out the PR's head
  branch, prints the **steering digest** (PR comments + review threads via `aind-review-pr.sh digest`),
  applies **only the human-directed** changes (a picked reviewer suggestion, a **tiebreak verdict**, a
  touch-up — never undirected suggestions or a free re-implement; suggest-don't-assert), replies on
  each acted thread (**never resolves** — the human's gate), pushes to the same PR, and by default
  re-enters the review loop (skippable for a trivial touch-up). Tag stays `In implementation` (a
  revision is more PR iteration). New script `aind-revise-code-pr.sh` (`status`/`begin`/`push`); the
  code-PR marker-search is factored into `aind-common.sh` (`aind_find_code_prs`) and shared with
  `aind-complete.sh`; `aind-open-code-pr.sh`'s re-run refusal now points to revise mode. **Scope stops
  before merge** — `/aind:complete` is still the only terminal step; a plan-level problem is flagged
  for a human, never silently re-planned.
- **Dreaming phase — built (D30, 2026-07-07), live-validation pending.** The continuous-improvement
  loop is implemented. **Emission:** every authoring agent calls `aind-emit-lesson.sh` at session end
  (the exhaust twin of `aind-comment.sh`) — one record with front-matter (work item, agent, phase, a
  **severity** enum `observation`/`suggestion`/`correction`/`blocker` keyed to how far a human had to
  step in, a `source`, an optional `area`) + an **Observation** body only (what + why, never a
  proposed fix — the remedy is the dreamer's). Records write via **throwaway-index git plumbing** (no
  checkout) onto a dedicated **orphan branch** `aind/lessons` (`AIND_LESSONS_BRANCH` optional, default
  `aind/lessons`) that never merges into integration. Human PR feedback becomes lessons through the
  planner/coder *revise* runs (already read the threads → emit a `correction`/`suggestion` sourced to
  the thread) — realising D16's deferred human-override capture without a gate prompt. **Synthesis:**
  the manual command **`/aind:dream`** (warm orchestrator) spawns the cold `aind-dreamer` **twice** —
  an *analyze* pass clusters unprocessed lessons and judges each on **severity × recurrence ×
  factualness** (a rubric, not a counter; borderline clusters surfaced with a confidence label, not
  dropped); the **human curates the clusters** (Gate 1); an *author* pass turns approved clusters into
  `.claude` edits → **one PR** (Gate 2). Lifecycle is directory-based (`new/` → `archive/`/`rejected/`
  on the lessons branch). **Scope = any behavior file under the project's `.claude/`** (rules, skills,
  rubric, project agents, project dev scripts/hooks) — scope-by-default, **not** a hardcoded folder
  allowlist — with four carve-outs it must **never** edit (→ parking-lot instead): the **flow** (status
  model, gates, AIND operational rules), its own **guardrails** (`settings*.json`, enforcement/signing
  hooks — told from a dev hook by *purpose*, not name), **secrets** (`aind.env`), and anything
  **outside `.claude/`** (product code). A structural problem or generic knowledge (→ the D25 standards
  plugin) is a `aind-dream.sh note` parking-lot entry (`.aind/parking-lot.md`), never a diff. New scripts:
  `aind-emit-lesson.sh`, `aind-dream.sh` (`digest`/`start`/`open-pr`/`consume`/`note`); new agent
  `aind-dreamer`; `aind-common.sh` gains `aind_lessons_branch`/`aind_lessons_ref`/`aind_lessons_push`.
  Offline-validated (plumbing leaves the working tree untouched); **live-validate next** on a testbed
  where a `lint` skill runs an uninstalled eslint (probe: agent emits the defect → `/aind:dream`
  proposes the skill fix).
- **Testing — redesigned (D33, 2026-07-09), supersedes D8/D9/D14/D15; live-validated.**
  The cold test-writer, its same-branch red→green machinery, and the live/E2E agent are **removed
  from the design**. Testing is now: the **planner** records a per-story **test strategy** (whether —
  gated on the project having a test practice, read from its skills/rules — at what altitude, and a
  conditional additive **must-cover list** with expected outcomes, folded into Testing recommendations
  + Definition of done); the **coder authors the tests warm, in-context**; and the **cold reviewer**
  is the independence gate (coverage + fidelity **blocking**, meaningfulness/anti-inflation as
  non-blocking suggestions — the must-cover list is the objective/taste boundary). Live verification
  survives only as an optional Definition-of-done line satisfied by a human PR signal (no agent, no
  E2E CI gate — running the app is a project **skill**). Accepted residual: a diff-reading reviewer
  reduces but doesn't eliminate test-gaming/inflation — **mutation testing** in the project's CI is
  the named-not-built mechanical upgrade. **Docs *and* prompts done (v0.11.0):** `agents/reviewer.md`
  (test-quality mandate — coverage/fidelity block, green suite is never evidence), the planner
  (`commands/plan.md`) test-strategy output, `commands/implement.md` + `commands/approve-plan.md`
  (coder authors tests; approve ratifies the strategy). **Live-validated** on a real story: the
  planner's strategy + must-cover list, the coder-authored tests, and the reviewer's coverage/fidelity
  gate all behaved as designed. **With this, the whole build phase (D24 + D26 + D28 + D33) is now
  fully live-tested.**
- **Deferred by design:** GitHub Actions automation + service identity (D6);
  the dreamer's cross-repo path into the companion standards plugin (D25 — a parking-lot note for now).

## Architecture invariants that constrain how you work

- **Suggest, don't assert.** Agents propose; humans decide (intake D2, onboarding D18, dreamer D16).
- **Config layer vs. flow.** Agents may shape the `.claude` config; they must never change the
  flow (status model, gates, D1–D15). Onboarder bootstraps config from the codebase; dreamer
  evolves it from exhaust — both human-gated, both barred from the flow.
- **Cold vs. warm.** **Cold** roles are the independent **checks** — reviewer and
  dreamer: a separate invocation re-grounded from artifacts only, so their judgment isn't
  contaminated by the work they're checking → these are **subagents** in `agents/`. **Warm** roles
  are human-facing **authoring/entry** roles with nothing to stay independent *from* (a human
  reviews their output): intake, the planner, **and the coder** run **in-session as slash commands**
  (`/aind:intake`, `/aind:plan`, `/aind:implement`); polish runs in the coder's context as that
  command's final phase (D24). Per-role model for a command
  is set by choosing the **session** model per invocation (the phases are gated apart anyway), not
  by a subagent. *(D19 briefly made intake/planner cold subagents; D20 reverted them — independence,
  not model selection, is what justifies coldness, and these two don't need it. See design-log.)*
- **Commands are thin.** Judgment + orchestration only; all deterministic ADO/GitHub mechanics live
  in `scripts/` and are reused via `skills/`. "What can be scripted should be scripted."
- **Rubric is data, command is procedure.** `/aind:intake` is criteria-agnostic: it reads the
  project rubric's **Objective**/**Judgment** sections and scores whatever it finds. Never hardcode
  criteria in the command.

## Hard-won operational lessons (don't re-learn these)

**ADO work-item comments are an HTML rich-text field, not markdown.**
- `aind-comment.sh` runs `md_to_html()` (an awk converter) over a markdown subset: headings,
  `-`/`1.` lists, `**bold**`, `` `code` ``, paragraphs, and **pipe tables**. Stay in that subset;
  nested lists and links don't render. (User confirmed `<table>` renders in ADO.)
- **ADO strips HTML comments**, so the agent-signature marker is a `display:none` span
  (`<span style="display:none">AIND-AGENT: <name></span>`) — invisible when rendered, still
  greppable in stored text. Don't switch it back to an HTML comment.
- **Windows/MSYS UTF-8 gotcha:** multibyte chars (the em-dash in the signature) get mangled if
  passed as an inline `curl -d` argument. Always send the body via a **temp file + `--data-binary`**
  and `Content-Type: …; charset=utf-8`. Capture HTTP status + ADO `.message` so failures are
  legible.

**Setting the `AIND status` tag (D4: exactly one).**
- **Never** write tags with `az boards work-item update --fields "System.Tags=…"` — on at least
  one `az` build that emits a JSON-Patch **`add`** which *merges* into existing tags (leaves two
  AIND status tags). `aind-status.sh` writes via **REST PATCH with `op: replace`** (curl + PAT),
  using `add` only when the item has no tags yet (field absent). Reads still use `az`.
- Tag matching is **normalized** (strip `\r`, lowercase, collapse whitespace) so UI casing/spacing
  and `az.cmd` CRLF can't leave a stale tag. The script **verifies** post-write and auto-corrects +
  warns if ≠1 AIND tag.

**Config / env (two-file model, D41).**
- Per-project config is **two files** under `.claude/`, both auto-loaded (walk-up from `$PWD`):
  **`aind.settings.json`** (shared, checked in — ADO org/project, code host, repo, branches, branch
  prefixes, and the `worktree` block) and **`aind.env`** (gitignored — the PAT + optional
  `AIND_ACTOR`). The `AIND_*` env vars are still the interface every script reads; the JSON is just
  storage mapped in by the loader.
- `aind-common.sh` **sources `aind.env` first** (secrets / per-user overrides win) then **jq-maps
  `aind.settings.json`** into any still-unset `AIND_*` var (`.ado.org`→`AIND_ADO_ORG`, etc.); values
  are CRLF-stripped. An already-set `AIND_ADO_ORG` short-circuits the whole load (CI/parent override).
  `aind-preflight.sh` mirrors this inline (it deliberately does *not* source `aind-common.sh`, to
  avoid `set -e`). **No manual `source` needed** anywhere — don't reintroduce that into docs.
- **Worktree opt-in = `worktree.enabled: true` in `aind.settings.json`** (not a separate file's
  presence anymore). `aind-worktree.sh` reads the nested `.worktree.*` keys. Clean break (v0): the
  old `aind-worktree.config.json` is no longer read.
- **Onboard/kickstart create+fill both files** (PAT as a `<pat>` placeholder — never write a real
  secret) and append the gitignore lines idempotently; they no longer just drop `.sample` copies.

**Work-item tracker (D46).**
- **All work-item mechanics go through `aind-tracker.sh`** — never call `az boards` or the ADO `wit`
  REST API directly from a work-item script. Verbs (`tracker_fetch`, `tracker_get_state`/`set_state`,
  `tracker_comment`, `tracker_deps`, `tracker_attach`, `tracker_field_accumulate`, `tracker_link_pr`,
  `tracker_url`, `tracker_new`) dispatch on `AIND_TRACKER` (`ado` default | `file`) to `_ado_*` /
  `_file_*`. A caller sources the tracker (which sources `aind-common.sh`), calls `tracker_require`,
  then uses verbs. This is a **third axis** distinct from D22 (agent host) and D36 (code host).
- **`file` backend = one markdown file per item** (`<AIND_TRACKER_DIR>/<id>.md`, default
  `<main-checkout>/.aind/items`, may be outside the repo). Key off the **main checkout**
  (`git --git-common-dir`), never `$PWD` — same worktree trap as D42. The no-deadlock guarantee is
  structural: file-per-item + a **machine-owned flat-scalar front-matter block** (only the adapter
  rewrites it; no YAML parser) vs **human-owned `##` sections** (Description/Acceptance read-only,
  Comments append-only) + **atomic temp-then-`mv`** writes (never holds the file open). Don't add
  nested front-matter or a YAML dependency; don't let the adapter edit prose.
- **`tracker_set_state`/`tracker_comment` are fatal on failure; the telemetry verbs
  (`tracker_attach`, `tracker_field_accumulate`) must be best-effort** — their internal `_ado_api` /
  `_file_fm_set` calls (which `aind_die`→`exit`) run inside a `( … )` subshell so a failure warns and
  returns non-zero instead of aborting the phase (same discipline as D42).
- **File-backend signing holds by routing** (every comment goes through `tracker_comment`, which
  signs with a real `<!-- AIND-AGENT: <name> -->` — markdown, no `display:none` span), not the ADO
  PreToolUse URL hook (which has no file-write analogue). Don't reintroduce the HTML carrier for files.
- **The ADO PR→item link stays in `aind-forge.sh`** (`az repos pr work-item add`); `tracker_link_pr`
  is a no-op on ADO and records the URL in the item's `links:` for the file backend.

**Code host / forge (D36).**
- **All PR/comment/thread mechanics go through `aind-forge.sh`** — never call `gh` or `az repos`
  directly from a PR script. The verbs (`forge_pr_create/list/meta/field/diff/edit_body`,
  `forge_comment`, `forge_thread`, `forge_thread_list`, `forge_comment_list`, `forge_resolve`,
  `forge_reply`) dispatch on `AIND_CODE_HOST` to `_gh_*` / `_ado_*`. A PR script sources the forge
  (which sources `aind-common.sh`), calls `forge_require`, then uses verbs. `aind-preflight.sh` may
  probe `gh`/`az repos` directly — it's the one legitimate exception.
- **Keep PR/thread tokens opaque** across the script↔command/agent boundary. The `thread=<id>` in a
  digest is a GitHub GraphQL node id on one host and an ADO `threadId` on the other — commands/agents
  must pass it back verbatim, never parse it. Don't reintroduce a host-specific field into a prompt.
- **PR state is normalised** to `OPEN`/`MERGED`/`CLOSED` and thread state to `[OPEN]`/`[RESOLVED]` by
  the adapter (GitHub already uses these; ADO `active/completed/abandoned` and `active/fixed/closed`
  are mapped). Callers compare against the normalised values.
- **Mergeability is a normalised forge verb, and `UNKNOWN` is asynchronous, not a verdict.**
  `forge_pr_mergeable` maps `gh` `mergeable` (already `MERGEABLE|CONFLICTING|UNKNOWN`) and ADO
  `mergeStatus` (`succeeded→MERGEABLE`, `conflicts|failure→CONFLICTING`, `queued|notSet→UNKNOWN`) to
  one vocabulary. **Both hosts compute it lazily** — right after a push it's `UNKNOWN` until the host
  recomputes — so `aind-review-pr.sh mergeability` **polls** while `UNKNOWN` and the loop treats a
  lingering `UNKNOWN` as advisory (only a confirmed `CONFLICTING` blocks). Don't gate on `UNKNOWN`.
- **A rebase's push must be `--force-with-lease`, and only when history actually diverged.** Resolving
  a merge conflict rebases the PR head onto moved integration (rewrites history), so a plain
  `git push` is rejected non-fast-forward (the recorded 57-coder lesson). `aind-revise-code-pr.sh
  push` now fetches `origin/<branch>` and uses `--force-with-lease` **only** when
  `git merge-base --is-ancestor origin/<branch> HEAD` is false (diverged); otherwise a plain
  fast-forward push. Scoped to the coder-owned branch + the lease guard = safe. The `/aind:implement`
  review loop's own post-rebase push likewise uses `git push --force-with-lease`.
- **Windows/MSYS leading-slash argv rewrite (bit us once).** Never pass a native `.exe` (jq, curl,
  az) an argument that *starts with* `/` on Git-Bash: MSYS rewrites it to a Windows path
  (`/plans/x` → `C:/Program Files/Git/plans/x`). The ADO inline-thread `filePath` requires a leading
  `/`, so build that slash **inside** jq (`filePath:("/" + $p)`), never in the shell. Same family as
  the UTF-8-via-`--data-binary` and `git show <branch>:<path>` colon gotchas above.
- **ADO PR carrier is spike-defaulted:** the signature marker is a `display:none` span and the
  `AIND-LINKS` block an HTML comment (validated to work on ADO); revisit those two carriers if ADO's
  markdown sanitisation ever changes.

**Plugin loading & commands.**
- `claude --plugin-dir <repo-root>` loads this single plugin for the session.
- Commands are **namespaced**: `/aind:onboard`, `/aind:intake`, etc. — bare `/onboard` won't
  resolve. Validate structure with **plain `claude plugin validate <path>`** (expect **exit 0 with
  one warning** — see next bullet).
- **Known & accepted validation warning — don't re-investigate.** Validation reports:
  *"CLAUDE.md at the plugin root is not loaded as project context. To ship context with your plugin,
  use a skill instead."* This is **expected and deliberately accepted**: this repo *is* the plugin
  (manifest at the repo root), so the root `CLAUDE.md` doubles as committed, in-repo **dev-notes**
  (auto-loaded only when working *in* this repo) — it is **not** consumer-shipped context, and a
  plugin's root `CLAUDE.md` is never loaded for consumers regardless, so the warning is a false
  positive for this layout. Consequence: **`--strict` will fail on it** — that's by design, not a
  regression, so use plain `validate`. *Considered and declined* (2026-06-26): moving the plugin
  under a subdir (`aind/`) to split plugin-root from repo-root — correct but not worth the churn;
  and renaming to `CLAUDE.local.md` — rejected because `.local` is the personal/gitignored
  convention, wrong for committed shared notes.

**Signing enforcement.**
- **PR comments are signed too — not just ADO comments.** Every GitHub PR comment/thread/reply
  goes through a plugin script that appends the agent signature via `aind_gh_signature <agent>`
  (in `aind-common.sh`): `aind-thread.sh` (planner assumptions / reviewer findings),
  `aind-review-pr.sh summary|thread|reply` (reviewer + coder — these take an explicit `<agent>`
  arg), and `aind-revise-code-pr.sh push` / `aind-revise-plan-pr.sh push|reply` (hardcode `coder` /
  `planner`, since each is single-author). Same rationale as ADO signing: in local mode the coder,
  reviewer, and planner post under **one** GitHub identity, so the signature is what tells them
  apart. GitHub renders markdown and **preserves HTML comments**, so the machine marker there is a
  real `<!-- AIND-AGENT: <name> -->` (greppable, invisible when rendered) — *not* the display:none
  span ADO needs (ADO strips HTML comments). Unlike ADO, there is **no PreToolUse hook** enforcing
  the PR path yet — signing holds because every PR-comment site already routes through these
  scripts; a raw `gh pr comment` would bypass it. PR **bodies** (open-plan-pr / open-code-pr) are
  deliberately left unsigned — they're the artifact, authored once, and carry the `AIND-LINKS` marker.
- All ADO comments must go through `aind-comment.sh` (it signs). The `PreToolUse` hook
  (`hooks/check-claude-comment.sh`, wired via `.claude-plugin/plugin.json`'s `hooks` field) blocks
  raw comment calls (`…/_apis/wit/workItems/<id>/comments`, `az devops invoke … comments`). Logic is
  unit-tested; live harness enforcement is best confirmed in a `--plugin-dir` session.
- **Copilot CLI uses a separate hook** (`hooks/check-copilot-comment.ps1`/`.sh` via
  `hooks/hooks.copilot.json`, referenced by `.github/plugin/plugin.json`): different schema
  (`version:1`/`preToolUse`, `bash`+`powershell` keys), different I/O (reads `toolArgs` JSON on
  stdin, returns a `permissionDecision` JSON; it does **not** use exit-code 2). Same enforcement
  intent. Each tool loads only its own hook file — they don't collide.

**Copilot CLI (second host) — what's the same, what differs.**
- **Install:** `copilot plugin install <owner>/<repo>` (or a local path — local installs are
  **snapshots**, so re-install after changes). Commands register **namespaced** (`/aind:intake`)
  exactly as in Claude; the manifest is read directly. Confirmed live on Copilot CLI 1.0.65.
- **Manifest split:** Copilot reads `.github/plugin/plugin.json` (preferred over `.claude-plugin/`);
  Claude reads `.claude-plugin/plugin.json`. Each points its own `hooks` field at its own hook file.
  **Keep the two manifests' non-hook fields in sync** when you edit one.
- **`${CLAUDE_PLUGIN_ROOT}` works only in the *hook* env under Copilot — NOT in the command→shell
  path (D49).** In **hooks** (`hooks.copilot.json`) Copilot injects it alongside
  `PLUGIN_ROOT`/`COPILOT_PLUGIN_ROOT` — those references are fine, leave them. But it is **not** an
  environment variable at all: on Claude it's a **command-string macro** the Bash tool substitutes
  into the command text (a bare `$CLAUDE_PLUGIN_ROOT` inside bash reads empty even mid-command; the
  braced `${CLAUDE_PLUGIN_ROOT}` is what gets replaced); on Copilot the **shell tool is PowerShell**,
  which does **no** such substitution and exposes **no** plugin-root variable (only
  `COPILOT_AGENT_SESSION_ID`/`COPILOT_CLI`/`COPILOT_CLI_BINARY_VERSION`/`COPILOT_LOADER_PID`). So a
  raw `bash "${CLAUDE_PLUGIN_ROOT}/scripts/x.sh"` collapses to `bash "/scripts/x.sh"` on Copilot and
  the agent silently hand-reimplements the phase. **All command/skill/agent script calls therefore
  use the D49 portable resolver** — `bash -c 'R="$1"; shift; [ -d "$R/scripts" ] || R="${AIND_PLUGIN_ROOT:-}";
  … self-locate …; "$R/scripts/aind-<name>.sh" "$@"' _ "${CLAUDE_PLUGIN_ROOT}" <args>` — which takes
  the macro as a positional arg (filled on Claude, empty on Copilot → self-locates the install dir).
  The preamble is **byte-identical everywhere** (heredocs attach to the outer `bash -c`; redirects go
  *inside* it, never after the closing quote — a bare `>/dev/null` outside is mis-parsed by PowerShell
  as `Out-File C:\dev\null`). Verify a host with **`/aind:env-probe`** (its test `[4]` *is* the
  shipping preamble). *(The prior note "works under Copilot" was hook-only and wrongly generalised.)*
- **Command arguments use `$ARGUMENTS`, NOT positional `$1`/`$2` (D50, sibling of D49).** The
  positional macro `$1` is **Claude-only** — Copilot CLI substitutes only `$ARGUMENTS` (the raw text
  after the command name), so a command that keyed the work item off `$1` arrived empty on Copilot
  (observed: `/aind:implement 1` ran `aind-revise-code-pr.sh "" status`, body rendered `Work item:
  ****`). Every command now identifies its argument via **`$ARGUMENTS`**. For single-argument
  commands it's a verbatim swap (`$ARGUMENTS` ≡ `$1` on Claude → no regression). For the two
  two-positional commands (`/aind:plan <id> [attended|headless]`, `/aind:complete <id> [pr-number]`)
  a naïve swap would break the 2-arg case on *both* hosts, so they derive tokens **in-shell** from
  the single `$ARGUMENTS` string (which carries all args identically on both hosts): the resolver
  adds `A="$1"; shift;` after the D49 `R="$1"; shift;` prefix (allowlist prefix preserved) and uses
  `${A%% *}` for the id, the second token for pr/mode, with a `<id>` prose placeholder defined once
  at the top. **Do not reintroduce `$1`/`$2` as the argument carrier.** The load-bearing distinction:
  inside the resolver `R="$1"`/`A="$1"` are bash's *own* positionals (never touch them); only the
  *macro* `$1` outside the single-quoted `bash -c` was the Claude-ism. `/aind:env-probe` test `[6]`
  is the dual-host validator for this axis (mirrors `[4]` for plugin-root).
- **The *right* `bash` must WIN on PATH (Windows) — non-negotiable.** Copilot's shell tool is
  **PowerShell**; if Git's `bash` doesn't resolve, the model either **reimplements the scripts in
  PowerShell** (silently breaking the single-`AIND status` tag invariant + comment signing — observed:
  duplicate tags, unsigned comment via ad-hoc `az`/REST) or **gives up mid-run** ("no bash/ADO access").
  - **Two traps, both hit live:** (1) the Git installer puts only `Git\cmd` (has `git`, not `bash`) on
    PATH; (2) Windows ships **`C:\Windows\System32\bash.exe` (the WSL launcher)** which **shadows Git's
    bash** and errors `No such file or directory` when no WSL distro exists. Because `System32` is on
    the **machine** PATH (searched before user PATH), **appending `Git\bin` to the user PATH does NOT
    win** — Git's bash must come *first*.
  - **Fix that actually works:** **prepend** `C:\Program Files\Git\bin` in the PowerShell `$PROFILE`
    (`$env:PATH = "C:\Program Files\Git\bin;" + $env:PATH`), so every new shell (and `copilot` launched
    from it) resolves Git's bash first. Verify with **`(Get-Command bash).Source`** → must be Git's
    bash, not `System32\bash.exe`. (A session-level prepend works too; a permanent *user-PATH append*
    does not, and disabling the WSL app-execution alias alone doesn't remove the System32 launcher.)
  - **Fresh terminal required** after any PATH/profile change — Windows Terminal/VS Code cache env at
    host launch, so a new *tab* isn't enough. When Git's bash wins, scripts run and signing/tagging
    behave exactly as on Claude.
- **Trust a live `copilot` over docs.** This port corrected stale docs repeatedly (commands
  "unsupported", no `CLAUDE_PLUGIN_ROOT`, hook format) — every time, installing and running was the
  corrective. Validate empirically, not by searching.

**Permissions / allowlisting (avoid prompt spam).**
- **Invoke every script as a single command — never a pipeline.** Feed multi-line input to
  `aind-comment.sh` with a **direct heredoc** attached to the resolver's outer `bash -c` (the inner
  script inherits fd 0) — **not** `cat <<'EOF' | bash …`. A pipeline makes the harness check *each
  side* separately, so the `cat` half can't be covered by the script allow-rule and the call
  re-prompts forever. The single D49 `bash -c '…'` resolver command is matched by one rule.
- **Permissions come from the project Claude runs in, not the plugin.** A consuming project (or this
  repo, when testing here) silences the prompts by adding to its **own** `.claude/settings.local.json`:
  `"Bash(bash -c 'R=\"$1\"; shift;*)"` — one rule covers **all** script calls, because every D49
  resolver call shares that byte-identical preamble prefix (this is *why* the preamble must stay
  identical everywhere — see the dual-host note above; it is a scoped prefix match, not a blanket
  `bash -c` allow). The rule is matched *pre-expansion* and is machine-independent. The plugin cannot
  ship allow-rules into a consumer's settings; document the rule (or have `/aind:onboard` write it)
  instead.

**Rubric guard (no silent fallback).**
- `/aind:intake` runs `aind-rubric-check.sh .claude/intake-rubric.md` first and **stops without
  touching the work item** if the rubric is missing (exit 2), empty (3), or has no objective
  criteria (4). The plugin seed is a copy-at-onboarding template, **not** a runtime fallback.

**Lessons stream / dreaming plumbing (D30).**
- **Emission must never disturb the agent's session.** `aind-emit-lesson.sh` (and `aind-dream.sh`
  `consume`/`note`) write to the `aind/lessons` branch **without checking it out** — they build the
  new tree in a throwaway `GIT_INDEX_FILE`, `git commit-tree` it onto the branch tip, `update-ref`,
  and push (helpers `aind_lessons_ref`/`aind_lessons_push` in `aind-common.sh`). This is deliberate:
  a coder can emit mid-implementation and stay on its feature branch, working tree untouched. Don't
  "simplify" this to a `git checkout aind/lessons` — that would yank the agent off its branch.
- **The lessons branch is an orphan** — no shared history with the code, so it can never merge into
  or diff against integration. `aind_lessons_ref` resolves it remote-first (a fresh clone/other
  machine may have emitted since), then local. A rejected push means a concurrent emit raced it →
  the script fails so the caller re-runs (records are never silently lost).
- **Lifecycle is directory-based, not a status field:** `.aind/lessons/new/` → `archive/` (folded
  into a dream PR) or `rejected/` (curated out). Un-actioned lessons stay in `new/` on purpose — the
  pool for future pattern detection. Don't add a `status:` front-matter field (it would be a second,
  drift-prone source of truth).
- **MSYS colon gotcha (dev only):** reading a file from the branch as `git show "<branch>:<path>"`
  gets mangled by Git-Bash on Windows when the ref has slashes before the `:` (`aind/lessons:…` →
  `aind\lessons;…`). The scripts avoid this by resolving to a **SHA first** and using `<sha>:<path>`
  — do the same in any ad-hoc check.

**Usage-telemetry plumbing (D42, `aind-usage.sh`).**
- **The only place token counts exist is the agent host's on-disk per-session events file** — the
  bash scripts never see the model's tokens. Locations are undocumented internals, so `aind_collect_usage`
  isolates all path derivation in two backends: Claude `~/.claude/projects/<slug>/<session>.jsonl`
  (slug = the **main-checkout** path with **every** non-`[a-zA-Z0-9]` char → one `-`; falls back to
  matching each session's recorded `.cwd` to the main checkout if the slug transform drifts) + its
  `<session>/subagents/*.jsonl`;
  Copilot `~/.copilot/session-state/<session>/events.jsonl` (matched via `workspace.yaml`
  `git_root`/`cwd`). Resolve `$HOME` from **`USERPROFILE`** (MSYS `$HOME` can be a mapped drive).
- **The slug class is EXHAUSTIVE — negated alphanumeric, never a list of separators (D54, bit us).**
  The host's own rule is `path.replace(/[^a-zA-Z0-9]/g,"-")`: **one `-` per character**, runs are
  **not** collapsed (`C:\` → `C--`), case is preserved, and a **dot or space inside the repo name is
  flattened exactly like a separator** — so `AI.TranslatorAgent` lives under `…-AI-TranslatorAgent`
  and `AI Sales Agents` under `…-AI-Sales-Agents`. An earlier class of just `:` `\` `/` therefore
  resolved **nothing** for those repos, and telemetry was skipped for every phase in them, silently
  (best-effort warns and returns 0). Don't "fix" this by adding the one character you just hit.
  A slug over **200 chars** is truncated by the host and given a hash suffix we can't recompute →
  matched on its 200-char **prefix**, with the `cwd` scan behind that.
- **The `cwd` fallback must scan a BOUNDED WINDOW of records, not line 1 (D54, bit us).** A session's
  opening record is a `mode` record with **no `cwd`**; the first record carrying one sits a few lines
  in (measured at lines 3–13 across 47 live transcripts), so a `head -n1 | jq '.cwd'` fallback matched
  nothing, always — which is why the slug bug above had no safety net. It reads the first
  `_CLAUDE_CWD_SCAN_LINES` (40) records instead. Keep it bounded: it runs per candidate session file
  and transcript lines are individually large. This scan is also the only net under non-ASCII paths
  (the host counts UTF-16 units, `sed` here substitutes per byte) and under the hashed long slug.
- **A telemetry miss must name where it looked, not blame the host (D54).** The old warning asserted
  "host may not expose usage" and sent a real investigation after the host instead of our resolver.
  That hypothesis is now printed **only** when neither host has a session store at all; otherwise the
  warning names the checkout + the searched slug dir. Keep it one line.
- **`aind-common.sh` sets `-e`, so `report` does `set +e` before ever calling the resolver** — a
  resolver returning non-zero (a legitimate "no match") would otherwise kill the phase. An offline
  test that sources the script must `set +e` too, or call it as `if _claude_file; then …`.
- **Worktree gotcha (bit us on `/aind:plan`): key discovery off the MAIN checkout (`_main_root`),
  never `$PWD`/`git --show-toplevel`.** Claude keys the transcript's project folder to the session's
  *launch* cwd — always the main checkout under drive-from-main — but `/aind:plan` and `/aind:implement`
  let the shell `cd` into a per-phase worktree, so at `report` time `$PWD` is the worktree. Slugging
  `$PWD` (or matching against the worktree's `git --show-toplevel`) then looks under a
  `…-worktrees-<id>-<phase>` slug that doesn't exist → "no session events file found" → no attachment
  (the marker still resolves, because it was already main-rooted, so you get a *silent* miss: empty
  `.aind/usage/` but nothing written). `_claude_file`/`_copilot_file` use `_main_root` (git-common-dir
  → main) for both the slug and the `.cwd`/`git_root` match, so discovery works from inside a worktree.
- **Two summation rules that are load-bearing:** Claude streaming writes **repeat a `message.id`**, so
  aggregation **dedupes by `message.id`** (keying an id-less line by its uuid/timestamp so distinct
  lines aren't collapsed); and **subagent transcripts are NOT rolled into the parent** usage, so they
  are summed in separately (a build total therefore includes the reviewer passes). Claude carries
  `message.model` per message → a per-model breakdown; Copilot events carry no per-message model or
  input/cache → a single `copilot` bucket, **output tokens only**.
- **Attribution is a timestamp window, and there are two of them.** `begin` stamps a marker at
  `<main-checkout>/.aind/usage/<id>-<agent>.json` — rooted at the **main checkout** (via
  `git --git-common-dir`) so `begin` (session on main) and `report` (session may have cd'd into a
  worktree) agree; `report` consumes the marker on read (so a stale marker can't widen a later window).
  On Claude **both** the **token** window and the **duration** are **head-anchored** (not `begin`-based):
  a slash command's first turn (reading the command + grounding context — a full cache-read) fires
  *before* it can run the `begin` bash step, so both windows start at the timestamp of the most recent
  invocation in the transcript at/before `report` (`_claude_anchor_lo` sets `USAGE_ANCHOR`; `report`
  reuses it for the duration start). **The anchor matches the well-formed `<command-message>…</command-message>`
  envelope, NOT a bare `<command-name>` substring** — a phase that reads a file/command/tool-output
  merely *quoting* the string `<command-name>` (this script's own comments do) would otherwise be taken
  for an invocation and jump the anchor forward, silently truncating the window (observed on a live
  plan phase: a `Read` of `aind-usage.sh` cost ~16% of that phase's tokens before the envelope fix).
  Copilot has no invocation tag, so both windows use `begin`. The trailing post-`report` narration turn
  is still unmeasured (report can't see its own future) — a log-based drift study over two real stories
  put it at ~5% of output / ~9% of raw tokens (a closing full-context cache-read) and ~18% of active
  time; only a `Stop`/`SessionEnd` hook could close that residual.
- **ADO attachment = the token-breakdown truth; a numeric field = time.** `_attach_upload` POSTs to
  `{org}/{project}/_apis/wit/attachments?fileName=…` then `_attach_link` adds an `AttachedFile`
  relation via a work-item JSON-Patch. As with `aind-status.sh`/`aind-forge.sh`, the `/fields/…` and
  **`/relations/-`** paths are built **inside jq**, never as a shell arg — a leading-slash argv is
  rewritten to a Windows path by MSYS. One append-only attachment **per phase-run** (ADO attachments
  are immutable blobs, so a "kept-current" file would force a fragile read-modify-write).
- **Session discovery must not spawn processes per session folder (bit us: ~2 min per `report`).**
  On Windows a process spawn costs tens of ms. The old `_copilot_file` ran grep/sed/tr/cygpath for each
  of ~100 Copilot sessions, and ran even on Claude because `report` probed both hosts. Now `report`
  reads the host from env (`COPILOT_CLI`/`COPILOT_AGENT_SESSION_ID` first, then `CLAUDECODE`) and opens
  only that store. The Copilot match is one `awk` pass over all `workspace.yaml` files. Keep new
  lookups O(1) in processes, not O(sessions).
- **Best-effort, never blocks a phase, inert unless `telemetry.enabled`** — same discipline as the
  lessons emitter above; a missing marker / no session file / missing creds / ADO hiccup all WARN and
  return 0.
- **Windows MAX_PATH + jq (dev/test only):** `jq` is a native `.exe` bound by the ~260-char path
  limit, while MSYS `ls`/`cat` are not. A Claude transcript path is `~/.claude/projects/<slug>/…` where
  the slug is the *full cwd* dashed — fine for a normal checkout, but a deeply-nested **test** cwd can
  push the transcript path past 260 chars and `jq` then reports "No such file or directory" on a file
  that plainly exists. Run offline telemetry tests from a short path.

## Conventions for editing & testing

- **Language:** Bash scripts wrapping `az` + `gh` + `curl`/`jq` (portable to the future Linux/CI
  automation phase). Deps: `az` (+ azure-devops ext), `gh`, `git`, `curl`, `jq`.
- **`jq` is required** and is often **not** installed on the dev box — `aind-preflight.sh` flags it.
- After adding scripts, set the exec bit for fresh clones: `git update-index --chmod=+x scripts/*.sh hooks/*.sh`.
- **Can't hit live ADO/GitHub from a dev session** — verify with: `bash -n` (syntax), offline unit
  tests of the awk/bash logic (e.g. feed `md_to_html` sample markdown; feed the hook sample
  tool-call JSON; run `aind-rubric-check.sh` against fixtures). This is how intake's fixes were
  validated before the user's live runs.
- Keep the plugin **portable** — no project-specific values (org/repo/account) in code or docs;
  use `<placeholders>`. Config comes from env / `.claude/aind.env`.
- **No design-log references in shipped artifacts.** The design log is **not** part of the plugin
  — a consuming project loads the commands/skills/agents but never sees `design-log/`. So
  everything that ships or is copied into a project — `commands/`, `skills/`, `agents/`,
  `scripts/`, `hooks/`, the rubric seed, and `project-template/` — must be **self-contained**:
  **never** cite a decision ID (`D4`, `D19`, …) or the literal `design-log` in them (prose,
  frontmatter `description`, code comments, or user-facing strings alike). Keep the decision's
  *substance* (e.g. "exactly one AIND status tag per item"), drop the citation. Decision
  references live **only** in the repo's own dev docs: `design-log/` (including its `design-doc.md`
  and `STATUS.md`) and this `CLAUDE.md`. **This bars them from the `docs/` site too** — the
  user-facing pages explain *how*, never *why*, and carry no decision IDs (the one exception is the
  Home flow diagram's existing per-node "governing decisions" panel). Quick guard before publishing:
  `grep -rnE 'design-log|\bD[0-9]+\b' commands skills agents scripts hooks rubric project-template`
  should return nothing.
- **Documentation has two surfaces — keep the user-facing one current in the same PR.**
  *Internal decision/design docs* (for maintainers): `design-log/` — the `D<N>` decision files,
  `design-log/design-doc.md` (how the flow works), `design-log/STATUS.md` (fluid status + the
  implementation-status matrix) — and this `CLAUDE.md`. *User-facing usage docs* (for consumers):
  `README.md` (a lean landing page) + the `docs/` site (`index.html` = the Home flow diagram,
  `getting-started.html`, `docs.html`, sharing `docs/assets/aind.css`). When a change is
  user-visible, update the site in the **same** PR:
  - a new/changed/removed **command, agent, or skill** → `docs/docs.html` (Commands / Agents / Skills);
  - a new/changed **config key** → `docs/docs.html` Config **and** the
    `project-template/aind.settings.sample.json` / `aind.env.sample`;
  - changed **prerequisites / install / flow steps** → `docs/getting-started.html`;
  - changed **phases, gates, or the status model** → the `docs/index.html` flow-diagram node data.
  Keep `README.md` lean — no status/progress/repo-layout/implementation-status prose (that lives in
  `design-log/STATUS.md`).
- **Design log is one file per decision (`design-log/D<N>-<slug>.md`).** Adding a decision = adding a
  **new file** and one row to `design-log/README.md`'s index — never editing a shared monolith, so
  concurrent feature PRs don't conflict on it. New numbers (D43+) are assigned **in merge order**
  (assign at merge time, not when the PR is opened, so two open PRs don't both claim D43). A
  decision that supersedes/amends an earlier one adds a new file and marks the old file's **Status**
  line (e.g. `Superseded by D44`) — the only edit to an existing decision file.
- **Each feature PR bumps the `version` and adds its `CHANGELOG.md` entry**, so every merge is
  directly deployable via `deploy.sh` (semver: **minor** for a feature, **patch** for a fix; keep
  Keep-a-Changelog form). Bump **both** manifests together (`.claude-plugin/plugin.json` +
  `.github/plugin/plugin.json`). This is the one shared file the per-decision/design-log split did
  **not** de-conflict — two open PRs both touch `version`/`CHANGELOG.md` — but PRs land
  **sequentially**, so the second just rebases and re-bumps. See the publishing note below.
- **Script invocation:** commands/skills call scripts as `bash "${CLAUDE_PLUGIN_ROOT}/scripts/x.sh"`
  (not direct exec) so the plugin runs even when a zip/clone drops the executable bit. Keep new
  calls in that form.
- **Publishing (`deploy.sh`):** publishes to a public GitHub repo for remote loading — a
  root-structured `aind.zip` from `HEAD` (`git archive`) as a **Release asset**, and the `docs/`
  site (Home diagram + getting-started + docs, served from `<branch>/docs`) to **Pages**. Load with
  `claude --plugin-url …/releases/latest/download/aind.zip`. The zip is a snapshot — re-deploy
  after changes; bump `plugin.json` `version` for a new release tag. `aind.zip` is gitignored.

