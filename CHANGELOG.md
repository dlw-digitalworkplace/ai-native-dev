# Changelog

All notable changes to the **aind** plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). Each version matches the `vX.Y.Z` GitHub Release that
`deploy.sh` cuts from the `version` in `.claude-plugin/plugin.json` (kept in sync with
`.github/plugin/plugin.json`). Design rationale for each change lives in `design-log/`, cited by
decision ID (e.g. D23).

> Versions before 0.4.0 were reconstructed retroactively from git history and the design log.

## [0.29.1] — 2026-12-07

### Fixed
- **Telemetry `report` took about 2 minutes on Windows.** The Copilot session lookup spawned roughly
  ten processes for every session folder under `~/.copilot/session-state`. It ran on Claude Code too,
  because `report` probed both hosts. With ~100 Copilot sessions on disk, that was ~117 s per phase.
  `report` now reads the running host from its shell environment (`COPILOT_CLI` /
  `COPILOT_AGENT_SESSION_ID`, else `CLAUDECODE`) and opens only that host's store. It still probes both
  stores from a bare terminal, and `AIND_AGENT_HOST` still overrides. The Copilot lookup now matches all
  `workspace.yaml` files in one `awk` pass. Collection drops to ~1–2 s. It returns the same session file
  as before.

## [0.29.0] — 2026-10-19

### Added
- **STE100-style procedural text + project glossary (D58).** The writing guide now asks for active
  voice, one term per concept, and no semicolons in all text. A new *Procedural text* section applies
  a light form of ASD-STE100 Simplified Technical English to step-by-step text only: plan tasks,
  Definition of done, test steps, review fixes and the console `Next:` line. Each step starts with a
  verb, has one instruction, and has 20 words or fewer. Rationale and risks keep normal prose.
  `/aind:onboard` and `/aind:kickstart` now offer to seed a glossary in `.claude/writing-guide.md`
  (created only if you accept), so every agent uses the same term for the same thing.

## [0.28.0] — 2026-09-25

### Added
- **Iterative plan-sparring rounds (D57).** `/aind:plan`'s attended "spar" step (D44) no longer
  stops after one `AskUserQuestion` batch over the drafted assumptions. It now loops: each round
  asks the current question frontier, folds the answers into the plan, then checks only the task
  breakdown, data contracts, AC coverage, and non-goals the answers touched for any newly-askable
  either/or question, and repeats until a round raises nothing new or **4 rounds** have run. Any
  question still open when the loop stops is threaded exactly as before — headless mode, revise
  mode, and the local same-branch flow are unchanged.

## [0.27.0] — 2026-09-25

### Added
- **Plain-language writing guide + `writing.level` (D56).** Every command and agent that writes
  text people read (work-item comments, PR bodies and threads, plan files, console messages) now
  loads a built-in writing guide first: ask first, short sentences, common words, facts vs
  assumptions, and a **Done / Needs you / Next** summary at the end of each run. Output is always
  English. Set the reading level with `writing.level` in `.claude/aind.settings.json` (`plain` |
  `standard` (default) | `technical`), and add project rules (glossary, words to avoid) in an
  optional `.claude/writing-guide.md` (starter in `project-template/writing-guide.md`). New
  `scripts/aind-writing.sh` and `writing/guide.md`. `/aind:onboard` and `/aind:kickstart` ask for the
  level; preflight reports it. `/aind:plan` now writes the plan for two readers — the human who
  approves it and the coder who builds it. The reviewer's read-only Bash hook also allows the
  writing script.

## [0.26.0] — 2026-09-16

### Added
- **Local same-branch flow — `flow.mode: "local"` (D55).** An opt-in flow where the plan and the code
  share **one story branch** and the plan is reviewed **in the working tree** (e.g. VS Code) instead of
  a plan PR — for developers running the flow locally. `/aind:plan` commits `plans/<id>/plan.md` onto a
  `<type>/<id>-<short-name>` branch (no plan PR); `/aind:approve-plan <id>` records approval after an
  interactive confirmation;
  `/aind:implement` continues on that same branch and opens a **single code PR** (plan + code). The code
  PR, cold reviewer, review loop, and `/aind:complete` merge-then-tag are unchanged. Single-tree and
  mutually exclusive with worktrees. Configured by `flow.mode` in `.claude/aind.settings.json` (default
  `"pr"` — the standard two-PR flow, byte-identical to before). New `scripts/aind-flowmode.sh`; new
  `aind-open-code-pr.sh` verbs `start-local` /
  `resume-local`. `/aind:onboard` and `/aind:kickstart` now offer the flow-mode choice.

## [0.25.3] — 2026-09-04

### Fixed
- **Per-phase usage telemetry no longer skips silently in a repo whose path contains a dot or a
  space** (D54, fixes D42). Every phase in a project called `AI.TranslatorAgent` ended with
  `no session events file found for this repo (host may not expose usage) — telemetry skipped`,
  even with `telemetry.enabled: true` — so no token-breakdown attachment and no duration
  accumulation were ever written for that repo. The host *was* exposing usage; `aind-usage.sh`
  simply could not find the file. Two independent bugs in `_claude_file`, each sufficient on its
  own, the second being the fallback that should have absorbed the first:
  - **The transcript-directory slug under-replaced.** It mapped only `:`, `\` and `/` to `-`, but
    the agent host flattens **every** character outside `[a-zA-Z0-9]` to a single `-` (one per
    character — runs are not collapsed, case is preserved). So `…\AI.TranslatorAgent` was looked
    for under a name keeping its dot, which does not exist, and the fast path was skipped. The
    transform now uses the negated-alphanumeric class — deliberately not an enumerated list of
    separators, since a repo with a **space** in its name was equally broken. An over-long slug
    (the host truncates at 200 chars and appends its own hash) is matched on its prefix.
  - **The slug-independent `cwd` fallback only read line 1.** A session's opening record is a
    `mode` record with no `cwd`; the first record carrying one sits a few lines in. The fallback
    now scans a bounded window of records and takes the first `cwd` it finds, so it stays cheap
    across many session files while actually working.
- **The "telemetry skipped" warning is diagnosable instead of misleading.** It asserted
  `host may not expose usage`, pointing at the host for what was a bug in our own resolver. That
  hypothesis is now stated only when neither agent host has a session store at all; otherwise the
  warning names the checkout and the exact directory searched. Still one line.

  Resolution only: the telemetry data model (per-model map shape, attachment format, duration-field
  accumulation, phase mapping) and the Copilot resolver are untouched, and telemetry remains
  strictly best-effort — it still warns and never fails a phase.

## [0.25.2] — 2026-08-28

### Fixed
- **Onboarding no longer offers an unsupported "GitHub Issues / PRs" work-item tracker.** When
  `/aind:kickstart` (and `/aind:onboard`) asked where stories should live, the agent could invent a
  "GitHub Issues / PRs" option — conflating the *code-host* axis (GitHub vs Azure DevOps Repos) with
  the *work-item tracker* axis — then fall back to the `file` backend, contradicting the choice the
  user made. AIND supports exactly two trackers, `ado` (Azure DevOps Boards) and `file` (local
  markdown files); there is no GitHub Issues backend. Both commands now present the tracker as a
  **closed two-option choice** and state explicitly that the tracker is independent of the code host,
  so a GitHub-hosted project is offered only `ado`/`file` (and `file` is the natural pick).

## [0.25.1] — 2026-08-06

### Fixed
- **A status transition no longer leaves two `AIND status` tags on an ADO work item** (D53). When an
  item was intake-**declined** and then **approved** on a re-run, both tags could remain, violating
  the one-status-tag invariant — silently, with no warning. Hardened on both sides of the tag enforcer
  in `aind-tracker.sh` (`_ado_set_state`):
  - **Match/detection:** the enforcer stripped and re-verified AIND-status tags by matching the exact
    punctuation `AIND status - ` (a plain hyphen with spaces), so a stray-format tag — carrying an
    en-dash `–`/em-dash `—` (from a hand-edit in the ADO web UI, pasted text, or an older build) or
    altered spacing — was neither removed nor counted, and the auto-correct safety net never fired.
    The matcher now recognises the reserved `AIND status` prefix tolerant of the dash character and
    surrounding whitespace (dash folding is byte-level under `LC_ALL=C` for Windows/MSYS portability),
    across the strip, verify, and value-read paths.
  - **Write/op-selection:** `_ado_set_tags` now reads the current tags authoritatively (a full
    `az … --output json` that fails loud, not a `--query -o tsv` read that swallowed errors and could
    return empty) and chooses the JSON-Patch op by whether the `System.Tags` field **exists**, not by
    the tag string being non-empty. A read that wrongly came back empty had selected `add`, and an
    `add` on `System.Tags` merges into the existing tags on some builds — creating the duplicate. Both
    jq reads are CRLF-stripped so Windows jq's `\r` can't defeat the field-existence check.

  Together, exactly one status tag survives any transition, regardless of how a stray tag arose or
  what format it is in.

## [0.25.0] — 2026-08-06

### Added
- **`/aind:new-item` can now create work items directly in Azure DevOps Boards** (D52, completes
  D46). Previously the command was file-tracker only — on the ADO tracker it stopped and pointed you
  to the Boards web UI. Now it works on **both** trackers: after the same guided Q&A, the file backend
  scaffolds a markdown item and the ADO backend posts a populated story (title, description,
  acceptance criteria, and any dependencies as predecessor links) with the initial
  `AIND status - Ready for intake` tag, then hands back the story's URL for review. Description and
  acceptance criteria are fed on stdin in one heredoc split by a `---AIND-AC---` marker line, so story
  prose is carried verbatim. Creation still ends at a draft awaiting the human — it never starts the
  flow.
- **`ado.workItemType` setting** (`AIND_ADO_WORKITEM_TYPE`, optional, default `User Story`) — the
  work-item type new ADO stories are created as, for process templates that use
  `Product Backlog Item`, `Issue`, etc.

## [0.24.2] — 2026-08-05

### Fixed
- **Cold subagents (reviewer, dreamer) now get a working shell on GitHub Copilot CLI** (D51, sibling
  of D49/D50). On Copilot, `/aind:implement` ran to the review phase and the cold reviewer returned
  `CANNOT-REVIEW` — *"no Bash/command-execution tool is available in this session"* — so it couldn't
  run `aind-review-pr.sh` to ground the PR, post threads, or leave a verdict (the coder then
  correctly fell to `Needs attention`). Cause: the subagent's `tools:` named the shell as `Bash`, a
  Claude tool name; Copilot's shell alias is `execute`, and Copilot **strictly enforces a subagent's
  `tools:` allowlist** (unlike a top-level command's, which is why only subagents broke). Both
  `agents/reviewer.md` and `agents/dreamer.md` now declare `tools:` as a **cross-host union** —
  `execute, read, search[, edit]` (Copilot) + `Bash, Read, Glob, Grep[, Edit, Write]` (Claude);
  unrecognised names are ignored on each host. The reviewer stays cold (no edit tool on either host).
  Not caused by D50 — that argument fix worked; this is an independent dual-host gap on the D22
  agent-host axis.

## [0.24.1] — 2026-08-05

### Fixed
- **Command arguments now reach the command on GitHub Copilot CLI, not just Claude Code** (D50,
  sibling of D49; live-validated on both hosts). After D49 fixed script *resolution* on Copilot,
  `/aind:implement 1` still failed there — the work item never arrived (`aind-revise-code-pr.sh ""
  status`; body rendered `Work item: ****`). Commands identified the work item with the positional
  macro `$1`, which **only Claude Code substitutes**; Copilot CLI substitutes only `$ARGUMENTS` (the
  raw text after the command name), so every argument-taking command was broken on Copilot. All
  commands now use **`$ARGUMENTS`**: a verbatim swap for single-argument commands (`intake`,
  `approve-plan`, `implement`, `map-states`; `research`/`new-item` already used it — value-identical
  on Claude), and, for the two-positional commands (`plan <id> [attended|headless]`,
  `complete <id> [pr-number]`), **in-shell token extraction** from the single `$ARGUMENTS` string
  (`${A%% *}` = work-item id, second token = pr/mode) so both the one- and two-argument cases work
  on both hosts with no Claude regression. The D49 permission-allowlist prefix
  (`bash -c 'R="$1"; shift;*`) is preserved. `/aind:env-probe` gains an argument-substitution test
  (`[6]`) as the permanent dual-host validator for this axis.

## [0.24.0] — 2026-08-05

### Fixed
- **Plugin scripts now resolve on GitHub Copilot CLI, not just Claude Code** (D49). Every command /
  skill / agent invoked scripts as `bash "${CLAUDE_PLUGIN_ROOT}/scripts/…"`. `${CLAUDE_PLUGIN_ROOT}`
  is a Claude command-string macro — Copilot's shell performs no such substitution and exposes no
  plugin-root variable, so the path collapsed to `/scripts/…` and the agent silently reimplemented
  phases by hand (observed: a plan phase that skipped the PR, threads, and tagging). All ~105 call
  sites now use a **portable, self-locating resolver**: it takes `${CLAUDE_PLUGIN_ROOT}` as a
  positional arg (filled on Claude, empty on Copilot), falls back to `AIND_PLUGIN_ROOT`, then
  locates the install directory. Hooks are unchanged (the hook env injects the variable on both
  hosts). One constant preamble keeps allowlisting to a single permission rule.

### Added
- **`/aind:env-probe`** — a keep-around dual-host diagnostic that reports, from inside a running
  command, how the current host resolves the plugin root and whether the portable resolver works.
  Re-run it on each host after a Claude/Copilot CLI upgrade.

## [0.23.0] — 2026-08-04

### Added
- **Pre-story research command `/aind:research "<topic>"`** (D48). An optional, pre-flow thinking aid
  that researches technical approaches **before a user story exists** and writes the findings as a
  markdown file for the human to review. It **grounds in the codebase first** (read-only — rules,
  skills, real source, pinned toolchain) so the project's actual stack steers the research, while the
  command stays technology-agnostic; uses **web search** (`WebSearch`/`WebFetch`) to act on current
  package versions, docs, and alternatives, citing every source; documents options, **discarded paths
  and why**, trade-offs, risks, and a recommendation; and asks clarifying questions (`AskUserQuestion`)
  for ambiguities or contradictions before going deep. Output is markdown at a configurable location
  (`research.dir` in `.claude/aind.settings.json`, default `.aind/research`, gitignored), one file per
  topic, resolved via the new thin `scripts/aind-research.sh` (`dir` / `path`). Purely additive:
  **no** status, gate, tracker, code-host, or telemetry involvement — it suggests, the human decides
  and authors the story. Sits in the same pre-flow slot as `/aind:onboard` / `/aind:kickstart`.

## [0.22.0] — 2026-07-31

### Changed
- **Documentation overhaul — a proper multi-page docs site + streamlined design docs** (D47). User-facing
  usage docs move off the README and into the GitHub Pages site under `docs/`, now a three-page site
  sharing `docs/assets/aind.css`: **`index.html`** (Home — the existing interactive flow diagram,
  refreshed for the pluggable work-item tracker and given shared navigation), **`getting-started.html`**
  (prerequisites, install, onboard vs kickstart, running the flow, troubleshooting — with a Claude
  Code / GitHub Copilot CLI host chooser), and **`docs.html`** (a left-nav reference documenting every
  command, sub-agent, and skill, plus all `aind.settings.json` / `aind.env` options). All three carry
  a shared top nav (Home · Getting started · Docs).
- **`README.md` trimmed to a lean landing page** — intro, "What it does", "Concepts", and a Docs
  section linking to the hosted site; the repository-layout and implementation-status sections and
  the "scope today" blockquote were removed.
- **Design/decision docs consolidated under `design-log/`.** `design-doc.md` and `STATUS.md` now live
  in `design-log/` (the implementation-status matrix moved from the README into `design-log/STATUS.md`).
  `GETTING-STARTED.md` was removed (its content is now the site's Getting-started page). The stray
  root `implementation-plan-ado-code-host.md` moved into `files/`.
- **`CLAUDE.md`** gains a Documentation convention so the two doc surfaces (internal `design-log/` vs
  the user-facing `docs/` site) stay in sync as features land; `.gitattributes` and the `deploy.sh`
  header updated for the moves. No plugin behavior, flow, status model, or PR contract changed.

## [0.21.0] — 2026-07-31

### Added
- **Pluggable work-item tracker — a local markdown-file backend** (D46). Where work items live is now
  selectable per project via `AIND_TRACKER=ado|file` (default `ado`, so existing projects are
  unaffected), behind a new tracker adapter `scripts/aind-tracker.sh` that mirrors the D36 forge
  adapter. The `file` backend keeps **one markdown file per work item** under a configurable
  `trackerDir` (default `<repo>/.aind/items`, **may be outside the repo**) — for projects with no ADO
  backlog / code-only PAT access. Each item is a machine-owned front-matter block (`state`,
  `dependsOn`, `links`, telemetry) + human-owned `## Description` / `## Acceptance Criteria` /
  `## Comments` sections; the plugin updates metadata and appends signed comments via atomic writes
  and never edits prose (file-per-item + atomic `mv` = no write-contention deadlock, even with the
  file open in an editor). New `project-template/item-template.md`; create stories with
  `aind-tracker.sh new "<title>"`, or the guided **`/aind:new-item`** command (a short Q&A that drafts
  the item file for review — file tracker only). The six work-item scripts (`aind-workitem`, `aind-status`,
  `aind-comment`, `aind-deps`, and the write side of `aind-usage`, plus `aind-links`) become thin
  callers of tracker verbs; `aind-workitem` now emits normalised JSON. `/aind:onboard` and
  `/aind:kickstart` elicit the tracker and write `.tracker`/`.trackerDir` (gitignoring only the in-repo
  default); `aind-preflight` gained a file-tracker branch; `/aind:map-states` and the native-State
  mirror are gated to the ADO tracker. Offline-validated (24-check file-backend suite) and live-validated
  end-to-end on a real no-ADO repo.

## [0.20.0] — 2026-07-30

### Changed
- **Onboarding now produces deep, enforceable rules on the first pass** (D45). `/aind:onboard` was
  drafting shallow, map-only rules ("keep code in the right layer") and leaving the real conventions
  for the human to extract by hand. The command and templates are sharpened — same D18 boundaries
  (evidence-only, suggest-don't-assert, config-layer-only), deeper capture:
  - **Reads existing agent-instruction files first** — `.github/copilot-instructions.md`,
    `.github/instructions/*`, `AGENTS.md`, a root `CLAUDE.md`, `.cursorrules`/`.cursor/rules/*`,
    `.windsurfrules`, `CONTRIBUTING.md` — and folds their conventions into rules (an instruction file
    describing a convention is sufficient evidence for that rule area).
  - **Mandatory representative-source read** (adapted to project type — web app, library, script
    collection, CLI, pipeline, IaC) plus the style-encoding tooling configs, so rules reflect the
    actual code, not just manifests.
  - **A distinct functional/domain reading pass** (the most-missed lens): the core domain abstraction
    and its **extension model**, and **how you add a new unit of the domain** — with a completeness
    guard that requires a functional rule or an explicit reason none exists.
  - **Rules written as directives, not hedged observations** — the *draft* is the suggestion the
    human prunes; each kept rule is a requirement the planner/reviewer enforce. DRAFT banner reworded
    to match.
  - **A stack-agnostic convention checklist** (logging, error handling, naming, folder/module roles,
    abstraction placement, wiring, imports, I/O patterns, state, a unit's public contract, …) framed
    as a prompt to adapt, not a boundary; where tooling already enforces a rule, point to the tool.
  - **Conflict detection with interactive resolution** — a material competing-pattern conflict is
    surfaced during the run via a question (a candidate rule per option), the chosen option becomes
    the rule, and the alternatives are kept as a **Convention decision** note.
  - The same changes are mirrored into `/aind:kickstart` (D31).
- **`project-template/CLAUDE.md` restructured to lead with the project** (D45). Project context +
  rule imports come first; the AIND config is a compact operational layer beneath, with the long
  worktree/telemetry prose replaced by pointers to `aind.settings.sample.json` / GETTING-STARTED — so
  a project's `CLAUDE.md` reads as "how we work in THIS project", not an AIND template.

### Fixed
- **Onboarding no longer fabricates a test capability from a bare runner** (D45). A configured runner
  with no test artifacts (a `dotnet test`-able `.sln` whose only test project is a load test; a
  `"test": "vitest run"` script with no test files) is now stubbed but flagged **UNVERIFIED in the
  skill `description`** (what an agent reads when selecting a skill), not silently asserted as a real
  test suite.
- **Stubbed skills always include the required `name` frontmatter** (D45) — a missing `name` was
  triggering a host "Skill should provide a name" warning. Every generated `SKILL.md` now carries
  `name` (matching its directory) + `description` (+ `allowed-tools` for a command-runner).

## [0.19.0] — 2026-07-30

### Added
- **Native ADO State mirror — adopt the project's existing states** (D43). The AIND status tag can
  now mirror onto the work item's built-in **State** field, so the board reflects the flow. New
  **`/aind:map-states`** discovers the project's actual states + their categories and **adopts** them
  — auto-mapping each AIND status to the state in its universal category (Proposed/InProgress/
  Resolved/Completed) and asking only on genuine ambiguity — writing a `stateMap` into
  `.claude/aind.settings.json`. `aind-status.sh` then moves the native State after each tag write
  (best-effort: the tag stays authoritative, an unmapped status is skipped, and no map = unchanged).
  New `scripts/aind-states.sh`; `/aind:onboard` offers the mapping and `/aind:kickstart` points at it.
- **Plan co-forming — attended sparring vs headless threads, configurable run mode** (D44).
  `/aind:plan` gains an **attended** mode that triages the story (a one-tap fast-track for trivial
  ones), asks the dev's **steer** before drafting, and **spars** the drafted assumptions live (only
  the unresolved items become PR threads) — while the **headless** proceed-on-assumption path is
  byte-identical to before. The mode is **configurable**: an explicit arg (`/aind:plan <id> headless`)
  wins, then `planning.mode` in `aind.settings.json` (or `AIND_PLAN_MODE`), else auto-detect. New
  `scripts/aind-planmode.sh`; `commands/implement.md` gains a micro-plan escalation guard.

## [0.18.1] — 2026-07-29

### Fixed
- **Telemetry head-anchor no longer false-matches a quoted `<command-name>`** (D42). The Claude token
  window anchored to the most recent transcript line containing the bare substring `<command-name>`,
  which also matched any file/command/tool-output *quoting* that string — including `aind-usage.sh`'s
  own comments. On a live plan phase this jumped the anchor forward and silently dropped ~16% of the
  phase's tokens off the front. The anchor now matches the well-formed
  `<command-message>…</command-message>` invocation envelope, which only a real slash-command turn
  carries.

### Changed
- **The phase duration is now head-anchored too** (D42, Claude). Previously `[begin, report]`, it now
  starts at the same command-invocation anchor as the token window, so the command-load/grounding
  turn at the front (a few tens of seconds that ran before `begin` could fire) is no longer dropped.
  Copilot (no invocation tag) stays `begin`-based.
- **`/aind:approve-plan` now records telemetry**, and `/aind:complete` is recorded under a `complete`
  phase (via a `completer` agent) instead of being mislabeled `build` (D42). `_phase_of` gains
  `approver → approve` and `completer → complete`. Telemetry now covers all five ADO-touching phases.

## [0.18.0] — 2026-07-28

### Added
- **Per-phase usage telemetry — raw tokens (work-item attachment) + time (numeric field), no cost**
  (D42). Each ADO-touching phase (`/aind:intake`, `/aind:plan`, `/aind:implement`, `/aind:complete`)
  can record raw usage onto the story's ADO work item: a **per-model, per-token-type** token
  breakdown plus wall-clock time. It stores **raw numbers only — no cost, no rate card, no rendered
  on-item view**; pricing is done entirely offline against the stored data, so history can be
  re-priced anytime and no formula is baked into the flow.
  - Opt in via a `telemetry` block in `.claude/aind.settings.json` (`enabled` + an optional numeric
    `durationField`). New script `scripts/aind-usage.sh` brackets each phase with `begin`/`report`;
    `/aind:onboard` and `/aind:kickstart` ask about it and write the config (+ the `.aind/usage/`
    gitignore line).
  - **Token detail is written as an append-only JSON attachment** per phase-run
    (`aind-telemetry-<id>-<phase>-<agent>-<stamp>.json`) — the durable, machine-readable trace;
    **time** accumulates into the one numeric duration field.
  - A **host-aware collector** covers both agent hosts: Claude Code (full per-model breakdown from the
    session transcript, deduped by message id, reviewer subagent transcripts folded in) and GitHub
    Copilot CLI (output tokens only, single bucket). Measurement is a per-phase timestamp window,
    head-anchored to the command invocation so the command-load turn is counted; transcript discovery
    is worktree-safe (keyed to the main checkout). Best-effort throughout — fully inert until opted
    in, and it never blocks a phase.

## [0.17.0] — 2026-07-23

### Changed
- **Streamlined per-project config into two files, created by onboarding** (D41).
  - **`.claude/aind.settings.json`** — shared project config (ADO org/project, code host, repo,
    integration branch, branch prefixes, **and the worktree settings**), **checked in** so the whole
    team shares it. **`.claude/aind.env`** now holds **secrets + per-user overrides only** (the ADO
    PAT, optional `AIND_ACTOR`) and stays gitignored.
  - `/aind:onboard` and `/aind:kickstart` now **create and fill** both files from guided questions and
    append the `.gitignore` line(s), instead of copying `.sample` files. Onboard gained
    `AskUserQuestion` (it detects the code host + integration branch, and asks for the ADO org/project
    and whether to enable worktrees). The ADO PAT is written as a `<pat>` **placeholder** — the only
    manual step left is pasting the real token.
  - The `AIND_*` environment variables are unchanged as the interface every script reads; only the
    loaders changed. `aind-common.sh` (and `aind-preflight.sh`) source `aind.env` first, then map
    `aind.settings.json` (via `jq`) into any still-unset `AIND_*` var. An already-set environment
    still wins (CI / parent shell).
  - **Worktree opt-in is now `worktree.enabled: true`** inside `aind.settings.json` (was: the mere
    presence of `aind-worktree.config.json`). **Clean break** — the old worktree config file is no
    longer read; existing projects re-run onboard or migrate by hand.
  - New template `project-template/aind.settings.sample.json`; `aind.env.sample` shrinks to
    secrets-only; `aind-worktree.config.sample.json` removed. `project-template/CLAUDE.md`, the
    README, and GETTING-STARTED updated (incl. a migration guide). Live-validated end-to-end on a
    test project (onboard wrote both files + the gitignore line, preflight green, flow ran through).

## [0.16.0] — 2026-07-22

### Added
- **Share `node_modules` (and other heavyweight dirs) across worktrees** (D39). Builds the extension
  the worktree feature (D37) had named but not built, aimed at front-end work where re-installing
  dependencies per worktree is slow and disk-heavy.
  - New optional **`symlinkDirs`** list in `.claude/aind-worktree.config.json`: each repo-relative
    directory is **linked** from a worktree to the same directory in the main checkout on
    `aind-worktree.sh ensure` — a directory **junction** on Windows (`mklink /J`; no admin / no
    Developer Mode, unlike a symlink) and a plain `ln -s` on macOS/Linux. One install serves every
    worktree. A missing target is created empty (+ warned) so a later install-from-worktree populates
    the shared store.
  - **Teardown removes only the link, never the target.** A separate unlink step runs *before* the
    `copyFiles` delete and before `git worktree remove` (in both `remove` and `prune`), using
    `rmdir` (Windows) / `rm` (Unix) on the link — so a `rm -rf` can never follow a junction and delete
    the real shared `node_modules`.
  - **Trade-off is documented, not hidden:** a shared `node_modules` is genuinely shared state (a
    branch that changes deps re-installs into the one store; a concurrent install in one worktree can
    disturb another's build). The docs recommend **pnpm** where per-branch isolation matters and offer
    `symlinkDirs` as the portable mechanic for npm/yarn projects.
  - Generic (a list, like `copyFiles`) — also covers `.next/cache`, a Python `.venv`, build caches.
    **Strict no-op when `symlinkDirs` is absent or empty** (same regression bar as the whole worktree
    feature). `aind-preflight.sh` reports the configured shared dirs and warns when a target isn't yet
    present in the main checkout.
  - Script + docs only: `aind-worktree.sh`, `aind-preflight.sh`, the sample config, and the
    README / GETTING-STARTED / project-template parallel-work sections. Offline-validated;
    live-validation pending.

### Fixed
- **Worktree close-out now returns the session to the main checkout first** (D40). During
  `/aind:implement` the coder's build/test commands leave the shell's (persistent) working directory
  *inside* the worktree; `/aind:complete` / `/aind:approve-plan` then ran from there, so
  `git worktree remove` refused (a process can't delete its own cwd) **and** the integration
  fast-forward was silently skipped (the cleanup script saw the worktree's branch as current, not the
  integration branch) — leaving the local main checkout behind origin. Both close-out commands now
  `cd` to the main checkout as their first step, via a new `aind-worktree.sh main-root` verb (resolves
  the main checkout even from inside a linked worktree). `prune` remains the fallback for a genuinely
  stranded worktree. The `/aind:plan` and `/aind:implement` worktree grounding notes were corrected to
  match (working inside the worktree is fine; close-out handles the return).

## [0.15.0] — 2026-07-17

### Added
- **Merge-conflict detection in the build/review loop** (D38). With parallel worktrees (D37), a code
  PR can go conflicting the moment another PR merges under it; the review loop now detects and clears
  that.
  - The **cold reviewer** checks, every pass, whether the PR still merges cleanly into the integration
    branch and flags a conflict as a **CRITICAL** blocking finding (documented in its summary under the
    synthetic locus `merge:integration`). Detection is a **PR read** — a new forge verb
    `forge_pr_mergeable` normalises GitHub `mergeable` / Azure DevOps `mergeStatus` to
    `MERGEABLE | CONFLICTING | UNKNOWN`, surfaced through `aind-review-pr.sh` in `fetch` and a new
    polling `mergeability` phase — so the reviewer stays cold and read-only (it never runs
    `git merge`/`git rebase`).
  - Because both hosts compute mergeability asynchronously, `UNKNOWN` is **polled briefly, then treated
    as advisory** (non-blocking); only a confirmed `CONFLICTING` blocks, so a transient recompute never
    deadlocks the loop.
  - The **coder** resolves a conflict via a new `aind-revise-code-pr.sh <id> rebase` phase (rebase the
    PR head onto integration; conflicts are left in-tree to resolve in-context), then pushes. Its
    `push` (and the review loop's post-rebase push) is now **force-with-lease-aware** — it detects the
    rebase-diverged remote and force-with-leases only then, fixing the non-fast-forward push failure
    recorded as a lesson during parallel work.

## [0.14.0] — 2026-07-15

### Added
- **Parallel work via opt-in git worktrees** (D37). One clone can now drive multiple stories at
  once — implement one while planning the next — each phase running in its **own git worktree** so
  the branches never collide in a single working tree.
  - **Opt-in by the presence of `.claude/aind-worktree.config.json`** (`worktreeRoot`, default
    `.claude/worktrees`; a `copyFiles` list of the gitignored files **or folders** a fresh worktree
    lacks — `aind.env`, `settings.local.json`, `.env`, `.vscode/`, … — seeded into each new tree).
    With the file absent, everything is a **strict single-tree no-op** (regression bar).
  - **New portable script `scripts/aind-worktree.sh`** (`enabled` / `root` / `path` / `ensure` /
    `ensure-plan` / `list` / `remove` / `prune`) — AIND-owned git plumbing, no dependence on any
    host's native worktree feature. `/aind:plan` → `<id>-plan`, `/aind:implement` → `<id>-impl`;
    `/aind:approve-plan` and `/aind:complete` retire the worktree. The PR scripts gain a one-line
    subprocess-`cd` into the worktree and are otherwise unchanged.
  - **Drive-from-main session model:** each session's cwd stays on the main checkout and *drives* a
    worktree by path (a process can't remove its own cwd worktree). Parallelism comes from opening
    more than one main-checkout terminal, each driving one story. `/aind:implement` pins the worktree
    as the coder's project root, with a main-tree-clean guard so a wrong-tree edit fails loud.
  - **Intake and dreaming stay single-tree by design** — intake creates no PR; dreaming is an
    occasional cross-story flow whose lesson emission uses no checkout (only its synthesis PR touches
    the tree).
  - Two Windows fixes (same family as the existing gotchas): Windows `jq` emits CRLF — strip `\r`
    off every parsed value; `git worktree list` prints native `C:/` paths — normalise the root via
    `cygpath -m` for the prefix filter.
  - `/aind:onboard` and `/aind:kickstart` copy the sample config and document the opt-in; new
    `project-template/aind-worktree.config.sample.json`; `aind-preflight.sh` gains a worktree check
    (jq required, worktree root gitignored).

## [0.13.0] — 2026-07-13

### Added
- **Pluggable code host — Azure DevOps Repos as an alternative to GitHub** (D36). The code, its
  pull requests, and its PR comments can now live in **ADO Repos** instead of GitHub, selected
  per-project by `AIND_CODE_HOST=github|ado` (default `github`). This is a **script-only** change —
  `commands/`, `skills/`, and `agents/` are unchanged, and an existing GitHub project keeps working
  with no config change.
  - **New forge adapter `scripts/aind-forge.sh`** — host-agnostic PR verbs (create / list / view /
    diff / edit-body / comment / thread / thread-list / resolve / reply) that dispatch on
    `AIND_CODE_HOST` to `gh` (GitHub) or `az repos` + the **ADO PR Threads REST API** (ADO), reusing
    the existing `AZURE_DEVOPS_EXT_PAT` (no new credential). Opaque PR/thread tokens keep the
    reviewer/coder prompts host-blind; PR/thread states normalise to one vocabulary
    (`OPEN`/`MERGED`/`CLOSED`, `[OPEN]`/`[RESOLVED]`). ADO PR diffs are computed locally with git.
  - All PR scripts (`aind-open-plan-pr`, `aind-open-code-pr`, `aind-review-pr`, `aind-thread`,
    `aind-revise-plan-pr`, `aind-revise-code-pr`, `aind-complete`, and the dreaming config-PR opener
    in `aind-dream`) are now thin callers of the adapter. `aind_gh_signature` →
    host-aware `aind_pr_signature`; code-PR discovery moved into the adapter.
  - **Native work-item linking** is simpler on ADO (same platform): `az repos pr create --work-items`
    hard-links the PR — no Azure Boards ↔ GitHub app needed.
  - **New config** `AIND_CODE_HOST` and `AIND_ADO_REPO`; `aind-preflight.sh` is host-conditional
    (`gh`/auth for GitHub; `az repos` extension + PAT **Code** scope + repo reachability for ADO).
    `/aind:onboard` detects the code host from the git remote and writes it; `/aind:kickstart` asks
    (GitHub vs ADO Repos) and writes it.

### Fixed
- **ADO inline review threads anchored to a mangled path** (Windows/MSYS). The ADO code host anchored
  plan/code review threads to e.g. `C:/Program Files/Git/plans/47/plan.md` (ADO then reported the
  file missing): Git-Bash/MSYS rewrites any argv that starts with `/` into a Windows path before
  native `jq.exe` sees it. Fixed by building the required leading-slash `filePath` **inside** jq, not
  in the shell. The GitHub path was unaffected.

### Notes
- **Two orthogonal axes now:** the **agent host** (Claude Code vs GitHub Copilot CLI, D22) and the
  **code host** (GitHub vs ADO Repos, D36). Docs updated in lockstep: `design-log/` (D36),
  `design-doc.md`, `README.md`, `GETTING-STARTED.md`, `docs/index.html`, `CLAUDE.md`, and the
  project-template env sample / `CLAUDE.md`.

### Validated
- **Live-validated end-to-end on Azure DevOps Repos** — onboarding, kickstart, intake, and the full
  plan → build → review → complete loop, plus the assumption/review threads landing on the correct
  `plans/<id>/plan.md` lines. GitHub path re-validated (offline unit checks + live).

## [0.12.0] — 2026-07-13

### Added
- **Reviewer read-only contract is now hook-enforced, not just prompt-stated.** A new PreToolUse
  hook (`hooks/check-claude-reviewer.sh`, wired via a second `Bash` entry in `hooks.claude.json`)
  scopes the cold reviewer to an allowlist — it may run only `aind-review-pr.sh` — so a reviewer that
  tries to `git push`, run tests, or otherwise mutate is blocked mechanically. `agents/reviewer.md`
  also declares `disallowedTools: Edit, Write` in its frontmatter. The hook is **fail-open**: if the
  calling agent can't be identified it never blocks anyone, so non-reviewer agents are unaffected.
  *(Load-bearing on the live PreToolUse payload exposing the calling agent; a Copilot-CLI twin is not
  yet built and remains a known cross-host hardening gap.)*
- **Human-directed deviations from the plan are captured on the code PR.** `aind-revise-code-pr.sh`
  gains a `deviation` op that maintains an idempotent `## Directed deviations` block in the code-PR
  body; `/aind:implement` records a human-directed deviation there during revise mode, and the cold
  reviewer reads and verifies that block (treating an unsigned entry as the human's) so a deliberate,
  human-sanctioned departure from the plan is no longer flagged as scope creep.

### Changed
- **The planner now explicitly covers the human-authored story's acceptance criteria.** `commands/plan.md`
  adds an AC-coverage pass and an `AC coverage` section so the plan can't silently narrow the story's
  stated acceptance criteria, with tightened non-goals and either/or assumption-thread phrasing that
  invites an unambiguous reply; `commands/approve-plan.md` ratifies AC coverage at approval.
- **Getting-started guidance now recommends a CI / branch-protection test gate** at story merge
  (`GETTING-STARTED.md`), the project-side complement to the reviewer's coverage/fidelity gate.

## [0.11.1] — 2026-07-09

### Fixed
- **The cold reviewer no longer runs the project's build / lint / test commands** (D35). The
  reviewer has `Bash` access (needed for the `aind-review-pr.sh` mechanics) and is told to read the
  project's `.claude/skills/`, but the prompt never said whether to *run* the build/lint/test
  commands those skills describe — so it improvised and re-ran them on every review pass, redundantly
  duplicating the coder's pre-PR build+tests gate up to 3× per story.
  - `agents/reviewer.md` now states the boundary: the reviewer **reviews by reading the diff** and
    does **not** run build/lint/test/run (new **Constraint §7**, plus clarifiers on the
    skills-reading step and the Bash-usage note). A code-won't-build / test-won't-pass is a
    **finding to report** (`file:line`), not something the reviewer executes.
  - The coder still runs build **and** tests before opening the PR — the objective build-green gate
    lives with the coder (D34) — and a green suite is never the reviewer's evidence regardless (D33),
    so re-running bought nothing and only cost a full cycle each pass.

### Notes
- **Prompt-only change — no scripts touched.** Docs updated in lockstep: `design-log/` (D35) and
  `CLAUDE.md`.

## [0.11.0] — 2026-07-09

### Changed
- **Testing redesigned** (D33, supersedes D8/D9/D14/D15). Testing moves to: the **planner** sets a
  per-story **test strategy**, the **coder authors the tests warm, in-context**, and the **cold
  reviewer** is the independence gate on test quality.
  - **Planner (`commands/plan.md`)** — the *Testing recommendations* section is now a test strategy:
    **whether** to test (gated on the project actually having a test practice, read from its
    skills/rules — no framework ⇒ *no automated tests*, and the coder never bootstraps one per
    story), **at what altitude** (unit/integration/behavioral in the project's own vocabulary), and a
    conditional, additive **must-cover list** of the edge cases/failure modes the ACs don't already
    state, **each with its expected outcome** — dropped when the ACs already pin the behavior down.
    Live verification, where needed, is a single Definition-of-done line a developer clears by hand.
  - **Coder (`commands/implement.md`)** — now **authors the tests** the strategy calls for, covering
    every must-cover case with an assertion tied to the plan's *expected outcome* (never to whatever
    the code returns), and gets the build **and** the tests green before opening the PR. It does not
    pad the suite; fixing a failing test means fixing the code or a genuinely wrong test — never
    weakening a real assertion.
  - **Reviewer (`agents/reviewer.md`)** — gains a **test-quality mandate**: *coverage* (every
    must-cover case has a test) and *fidelity* (each test asserts the spec'd outcome — a green suite
    is never taken as evidence, so an assert-to-bug test is a blocking finding) both **block**;
    tautological / framework-testing / redundant-bulk tests are non-blocking **suggestions**.

### Removed
- The **cold test-writer agent** and its same-branch red→green machinery, and the **live/E2E test
  agent** as a first-class actor (D33). Authoring meaningful *executable* tests before any code
  exists is self-contradictory (the "cold" author ends up designing the code), and running the app is
  a per-project concern — so "how to run the app / E2E" is a project **skill**, never plugin
  machinery. Live verification survives only as an optional Definition-of-done line satisfied by a
  human PR signal.

### Notes
- **Prompt-only change — no scripts touched.** Accepted residual: a diff-reading reviewer *reduces*
  but does not eliminate test-gaming/inflation; **mutation testing** in a project's CI is the
  named-not-built mechanical upgrade a team can add (objective gates are CI's job).
- Docs updated in lockstep: `design-log/` (D33 + D8/D9/D14/D15 marked superseded), `design-doc.md`,
  `README.md`, `CLAUDE.md`, and the flow diagram (`docs/index.html`).

### Validated
- Offline: `claude plugin validate` passes (the one accepted root-`CLAUDE.md` warning), and the
  shipped artifacts carry no decision-ID / design-log references.
- **Live-validated** end-to-end on a real story with a unit-testing practice: the planner produced a
  test strategy + must-cover list, the coder authored the tests in-context, and the cold reviewer's
  coverage/fidelity gate behaved as designed (missing must-cover case → WARNING, assert-to-bug →
  CRITICAL, test nits stayed non-blocking). With this the **whole build phase** (coder + cold
  reviewer + revise loop + testing) is fully live-tested.

## [0.10.1] — 2026-07-08

### Fixed
- **Intake now validates that a story's dependencies are actually _implemented_, not merely
  _named_** (D32). Previously intake read only the story text — rubric criterion O5 checks that
  dependencies/blockers are named or explicitly "none" — but never inspected the **linked**
  predecessor stories, so a well-formed story could pass intake and enter planning while a story
  it depends on was still unbuilt. `/aind:intake` gains a **dependency gate**: it resolves the
  item's ADO **Predecessor** links, checks each linked story's status, and **declines** the story
  if any dependency is not implemented yet.
  - **The gate is orthogonal to the readiness score.** A perfectly-defined story can score **100**
    and still be declined solely because a story it depends on isn't done — the verdict comment
    names the unmet dependencies in a dedicated **Dependencies** section, and the score is untouched.
  - **"Implemented"** = the dependency carries the AIND status `Implementation complete`, or — for a
    dependency not tracked by AIND — a done-like ADO state (Closed / Done / Resolved / Completed).
    An unreadable link (deleted / no access) is treated as unmet (fail-safe).
  - **A story declined only for an unmet dependency needs no text edit** — it becomes ready once the
    dependency lands and the human re-runs `/aind:intake`; the report says so.
  - **New script:** `scripts/aind-deps.sh` (resolves Predecessor links → per-dependency status →
    `DEPS_VERDICT: NONE|MET|UNMET`). `commands/intake.md` gains the gate as step 4. Only
    Predecessor (`Dependency-Reverse`) links gate; Successor/Hierarchy/Related links are ignored.

## [0.10.0] — 2026-07-08

### Added
- **Greenfield onboarding — `/aind:kickstart`** (D31), the sibling of `/aind:onboard` for a **new
  project with no code to scan**. Instead of reading a codebase, it elicits the project's shape
  through a **guided conversation** across three lenses — functional/domain, technical layers,
  cross-cutting concerns — plus operational config (integration branch, ADO/GitHub targets, intended
  tooling), reading any design docs you point it at. It then drafts the *same* `.claude/` config
  onboarding produces: rule files per **decided** area, a wired `CLAUDE.md`, placeholder skills, and
  a seed-rubric + env-sample copy. It **proposes the whole `.claude/` tree for validation before
  writing**, runs preflight, and summarizes next steps.
  - **Warm in-session command, no new scripts** — it reuses onboarding's tooling (`_TEMPLATE.md`,
    `project-template/CLAUDE.md`, the seed-rubric/env copy, `aind-preflight.sh`). Same gate as
    onboard: suggest-don't-assert, GREENFIELD DRAFT files, config-layer only (never the flow).
  - **The one greenfield-specific rule: never fabricate a convention.** Because a new project's
    answers are often decisions not yet made, an undecided point becomes an explicit `TODO` / open
    question in the draft, not an authoritative rule. Skills carry the *intended* command marked
    unverified (the toolchain may not exist yet).
  - **Complementary to onboard:** kickstart bootstraps config *before* code exists; re-run
    `/aind:onboard` once real code lands to reconcile the drafts against the actual codebase.

### Changed
- **Skills are no longer framed as just build/test/run.** Both `/aind:kickstart` and `/aind:onboard`
  now stub the broader set of deterministic dev workflows — build/test/run/lint as the common core
  plus deploy, DB migrations, data seeding, codegen/scaffolding, formatting, starting local
  dependencies, API-client generation, e2e — while keeping the discipline (onboard stubs only what it
  finds in the repo; kickstart stubs only what the user intends).

## [0.9.0] — 2026-07-07

### Added
- **Dreaming phase — continuous improvement loop** (D30, realises D16). The flow now closes the loop
  on improving its own `.claude` config.
  - **Emission** — a new signed script `aind-emit-lesson.sh` (the exhaust twin of `aind-comment.sh`)
    that every authoring agent calls at session end. Each *lessons-learned* record is front-matter
    (work item, agent, phase, a **severity** enum — `observation`/`suggestion`/`correction`/`blocker`
    keyed to how far a human had to step in, a `source`, an optional `area`) plus an **Observation**
    body only (what happened and *why* — never a proposed fix; the remedy is the dreamer's). Records
    write to a dedicated **orphan branch** (`aind/lessons`, `AIND_LESSONS_BRANCH` optional) via
    throwaway-index git plumbing, so an agent emits mid-run without leaving its branch. Wired into
    `/aind:intake`, `/aind:plan`, and `/aind:implement`; **human PR feedback becomes lessons** through
    the planner/coder revise runs (a correction/suggestion sourced to the thread).
  - **Synthesis** — the manual command **`/aind:dream`** (a warm orchestrator) spawns a new cold
    subagent `aind-dreamer` twice: an *analyze* pass clusters the unprocessed lessons and judges each
    on **severity × recurrence × factualness** (a rubric, not a counter; borderline clusters surfaced
    with a confidence label), the **human curates the clusters** (gate 1), and an *author* pass turns
    approved clusters into `.claude` edits that land as **one PR** (gate 2). New mechanics script
    `aind-dream.sh` (`digest`/`start`/`open-pr`/`consume`/`note`); directory-based lesson lifecycle
    (`new/` → `archive/`/`rejected/`).
  - **Scope** is any behavior file under the project's `.claude/` (scope-by-default, not a folder
    allowlist) minus four carve-outs it never edits: the **flow** (status model, gates, operational
    rules), its own **guardrails** (`settings*.json`, enforcement/signing hooks — told from a dev hook
    by purpose, not name), **secrets** (`aind.env`), and anything **outside `.claude/`**. A structural
    problem or generic reusable knowledge (→ the companion standards plugin, D25) is a `aind-dream.sh
    note` parking-lot entry, never a diff.
- New optional config `AIND_LESSONS_BRANCH` (GitHub-side; defaults to `aind/lessons`).

## [0.8.1] — 2026-07-06

### Fixed
- **GitHub PR comments are now signed** (D29). Agent signing was only ever built into the ADO
  comment path (`aind-comment.sh`), so every PR-side post — review summaries, resolvable threads,
  and thread replies — went out unsigned, making a reviewer finding and a coder rebuttal
  indistinguishable when the coder, reviewer, and planner all post under one GitHub identity. A new
  shared `aind_gh_signature <agent>` helper (`aind-common.sh`) is now appended by every PR-posting
  site: `aind-thread.sh`, `aind-review-pr.sh summary|thread|reply` (which gain an explicit `<agent>`
  argument), and `aind-revise-code-pr.sh push` / `aind-revise-plan-pr.sh push|reply` (which sign as
  `coder` / `planner`). The GitHub machine marker is an HTML comment `<!-- AIND-AGENT: <name> -->`
  (invisible when rendered, still greppable); PR bodies remain unsigned by design.

## [0.8.0] — 2026-07-01

### Added
- **Build phase — code-revision loop (steer the coder from the PR).** `/aind:implement` is now
  **mode-aware** (D28): a re-run on a story that already has an open code PR enters **revise mode**.
  It checks out the PR's head branch, prints a **steering digest** (PR comments + review threads),
  applies **only the human-directed** changes — a reviewer suggestion the human picked, a **tiebreak
  verdict**, or a touch-up — replies on each acted thread (**never resolving** — resolution stays the
  human's merge gate), pushes to the **same** PR, and re-runs the code review by default (skippable
  for a trivial touch-up). The `AIND status` tag stays `In implementation` throughout.
- `scripts/aind-revise-code-pr.sh` — `status` (detect an open code PR by marker-search), `begin`
  (check out the head branch + print the steering digest), `push` (push to the same PR + optional
  comment). The twin of `aind-revise-plan-pr.sh`; thread replies reuse `aind-review-pr.sh reply`.

### Changed
- The code-PR marker-search is factored into a shared `aind-common.sh` helper (`aind_find_code_prs`),
  reused by `/aind:complete` (a single MERGED match) and the revision loop (a single OPEN match).
- `/aind:complete` cleanup now also **fast-forwards the integration branch** to include the merge
  when you end up on it with a clean tree (fast-forward only; a diverged local branch is left for a
  manual pull), so your local trunk isn't silently behind (D27 refinement).
- `aind-open-code-pr.sh`'s re-run refusal now points to revise mode instead of "not supported".

### Notes
- Applying **only human-directed** changes keeps the human the decision-maker (suggest-don't-assert):
  the coder does not sweep up undirected suggestions or re-implement freely.
- Scope still stops before merge — `/aind:complete` remains the only terminal step; a plan-level
  problem surfaced during revision is flagged for a human, never silently re-planned.

### Validated
- The code-revision loop — live-validated on a real story: a re-run entered revise mode, applied
  **only** the directed change, replied without resolving, pushed to the same PR, re-reviewed CLEAN,
  and never moved the tag. Offline: 13/13 code-PR selection unit tests (the shared resolver —
  single-MERGED for complete, single-OPEN for revise — plus id-boundary cases).

## [0.7.0] — 2026-07-01

### Added
- **Build phase — merge gate + terminal completion (Phase 4 close-out).** `/aind:complete <id> [pr]`
  closes out the build phase (D27) — the twin of `/aind:approve-plan`. It resolves the story's code
  PR, **verifies it is MERGED (refuses otherwise)**, writes the terminal `Implementation complete`
  tag, posts a signed `coder` completion note, and cleans up the merged code branch. **Merge-then-tag**
  (D13): the tag is only written after a confirmed merge, so a tag-write failure leaves the item
  recoverable rather than falsely complete; branch cleanup runs last so a hygiene hiccup can't corrupt
  status. The command does **not** merge — a human merges in GitHub and this records the result
  (D13 realised as verify-then-tag, not command-merges).
- `scripts/aind-complete.sh` — `verify` (resolve the code PR by searching the work-item id against the
  flow's own markers — a title `(AB#<id>)` or the `AIND-LINKS` work-item URL — requiring a single
  MERGED match, with an explicit `[pr]` override; the coder-generated branch is non-derivable, so the
  PR is found by search, never by reconstructing a name) and `cleanup` (delete the remote branch only
  if still present — a no-op when the merge auto-deleted it — prune the stale remote-tracking ref, and
  remove the lingering local branch, switching off it only when the working tree is clean).

### Notes
- **Scope is `/aind:complete` alone.** A **code-revision loop** — re-entering an already-open code PR
  to apply a wanted suggestion, a rebutted fix, or a human's tiebreak verdict, then pushing to the same
  PR (the twin of the plan-revision loop) — is the next iteration. Until then, the sanctioned interim
  bridge for those cases is a direct edit on the PR branch + push before merge.
- Test authoring (D8/D9) and the dreaming phase (D16) remain deferred; unattended automation +
  auto-merge stay out of manual scope (D6).

### Validated
- `/aind:complete` — live-validated on a real story (AB#19): refuses while the PR is unmerged, then
  once merged flips the tag to `Implementation complete`, posts the note, and cleans up the code
  branch. Offline: 7/7 unit tests on the code-PR selection logic (single-MERGED match, none-merged,
  ambiguous, no-match, body-marker fallback, and the id-boundary case).

## [0.6.0] — 2026-07-01

### Added
- **Build phase — code reviewer (Phase 4).** After `/aind:implement` opens the code PR it now drives
  an **independent code review to a verdict** (D26). A **cold reviewer subagent** (`agents/reviewer.md`,
  `aind-reviewer`, strong-model override) is spawned from inside the command with **only** the
  work-item id + PR number — coldness is structural: it re-grounds from artifacts (the PR diff, the
  merged plan, the project's rules and skills), never the coder's context. It challenges the diff
  against the merged plan **and the full project rule + skill set** (an asymmetry with the coder,
  which obeys only each task's *cited* rules), posts resolvable PR threads for blocking findings plus
  a summary comment, and returns a structured verdict. The **warm coder** fixes or rebuts between
  passes — **up to 3 passes**, early-exit on a clean pass.
- `scripts/aind-review-pr.sh` — PR-review mechanics (`fetch` / `digest` / `summary` / `thread` /
  `resolve` / `reply`), each a single allow-listed command so a fresh subagent context is not
  re-prompted per call. It posts the verdict as a comment (never a GitHub self-approval, which the
  same-user local mode forbids); loop termination is driven by the returned verdict.
- Three-tier severity with a deliberately strict gate: **CRITICAL and WARNING both block**; only
  SUGGESTION is non-blocking (recorded in the PR summary body). An objective/taste split keeps the
  loop from deadlocking on nits, and **scope creep beyond the plan is a finding**.

### Changed
- `/aind:implement` gains the review loop (adds `Task` to its allowed-tools) and now ends at
  **reviewer approval or a human tiebreak**, not at PR creation. The `AIND status` tag stays
  `In implementation` throughout — the code PR owns all review iteration.

### Notes
- **Escalation:** after 3 deadlocked passes a human tiebreak is signalled by a PR summary **and** a
  signed `reviewer` ADO comment; the tag is **not** moved (a disagreement is not a stuck-state). A
  reviewer that cannot ground returns `CANNOT-REVIEW` → the coder raises `Needs attention` (D12).
- Scope still stops before **merge** and the terminal `Implementation complete` write (D13); test
  authoring stays deferred (D8/D9). Acting on a non-blocking suggestion or a human's verdict against
  an already-open code PR (a **code-revision loop**, the twin of the plan-revision loop) is a noted
  next iteration.

### Validated
- The review loop — live-validated on a real story: the **clean-approval** path (`CLEAN` on pass 1,
  tag unchanged, PR ready for a human merge) and the **blocking** path (findings posted as resolvable
  threads, coder fix, re-review). Offline: `aind-review-pr.sh` `digest` parsing and the `fetch`
  link-parse path.

## [0.5.0] — 2026-06-30

### Added
- **Build phase — coding agent.** `/aind:implement <work-item-id>` turns an approved, merged plan
  into a GitHub **code PR** (D24). It is a warm in-session command (authoring, not an independent
  check): a single rule-driven coder whose per-domain conventions come from each task's cited
  `rules/*.md`, with **polish** as its final in-context phase (style/self-consistency only, no
  structural change). It grounds from the merged plan + cited rules + the project's build/run
  skills, generates a `<type>/<id>-<short-name>` branch, and stops at PR creation — the status tag
  stays `In implementation`.
- `scripts/aind-open-code-pr.sh` — the GitHub-flow twin of `aind-open-plan-pr.sh`: `start` (branch
  off the integration branch, with a dirty-working-tree guard) and `open` (push + open the code PR
  carrying the `AIND-LINKS` block incl. the plan-PR URL, and native Boards↔GitHub linking via
  `AB#<id>`).
- Coder hardening habits lifted from prior multi-agent practice: read an existing implementation of
  the same type before writing new code, make data contracts exact on the wire, self-check against
  the Definition of done, and get the project's build green before opening the PR (fail-fast — not
  test authoring).

### Notes
- This first build-phase iteration scopes to **code-PR creation**: no test authoring, and code
  review, the merge gate, and the terminal `Implementation complete` write are the next steps
  (D24). The cold test-writer and the coder's own unit tests stay deferred (D8/D9).
- Generic, reusable developer guidance (SOLID, .NET, house style) is ruled **out** of AIND — it
  belongs in a separate companion **dev-standards plugin** (skills), consumed via the two-layer
  rule-extends-skill pattern and wired by onboarding (D25).

### Validated
- `/aind:implement` — live-validated end-to-end on a real story: the precondition gate stops a
  story that is not `Ready for implementation`; grounding + existing-pattern reuse; the pre-PR
  project build; honest deviation reporting; and code-PR creation with correct links and status
  discipline.

## [0.4.0] — 2026-06-30

### Added
- **Richer plan template** so a plan carries enough for a coding agent to execute without
  re-deriving the planner's decisions, while staying domain-agnostic (D23):
  - **Keep it simple** — explicit non-goals plus the simpler option chosen over a heavier one (a
    guard against over-engineering); dropped when there is nothing real to fence off.
  - **Data contracts** *(conditional)* — only when a change crosses a boundary (API↔client,
    service↔service, module↔module), pins the exact shape both sides must agree on (field names,
    types, nullability, mapping) in the project's own language(s); never fabricated otherwise.
  - **Task breakdown** — a dependency-ordered task list whose tasks **cite the project rule files
    (`.claude/rules/*.md`)** they must obey, rather than being filed under fixed domain buckets.
  - **Considerations** — non-blocking reviewer context (security, performance, edge cases).
  - **Definition of done** — a checklist whose every item traces to a real source (an acceptance
    criterion, a cited rule's "what done looks like" bar, an invariant, or a ratified testing
    recommendation).
- Planner now grounds in the project's **skills** and **`docs/`** (not just rules + code) and
  respects a multi-project / deployment topology where the rules define one.

### Changed
- Planner biases toward the **simplest change that satisfies the acceptance criteria** — no
  speculative abstraction, configurability, or generalization the story doesn't call for.
- Sharpened the **Considerations vs. Assumptions & open questions** boundary: anything a reviewer
  could reasonably want done differently is an open question (→ a resolvable thread / merge gate),
  not a consideration — when in doubt, prefer the open question.
- Revise mode (a `/aind:plan` re-run) keeps the new plan sections honest, not just the assumptions.

### Validated
- `/aind:plan` with the enriched template — live-validated on a real story.
- `/aind:approve-plan` — live-validated end-to-end: refuses while the plan PR is unmerged; once
  merged, sets `Ready for implementation` and runs the plan-branch cleanup.

## [0.3.0] — 2026-06-30

### Added
- **GitHub Copilot CLI as a second host** (D22) — the plugin runs on both Claude Code and Copilot
  CLI from one repo with no behavior fork. A second manifest (`.github/plugin/plugin.json`) and
  per-tool hooks (`hooks.claude.json` / `hooks.copilot.json`) absorb the only incompatibility;
  `commands/`, `skills/`, and `scripts/` are shared unchanged.

### Notes
- On Windows, Git's `bash` must win on PATH over `System32\bash.exe` (the WSL launcher) — prepend
  `C:\Program Files\Git\bin` in the PowerShell `$PROFILE`.

## [0.2.0] — 2026-06-29

### Added
- **Plan phase.** `/aind:plan` delivers an implementation plan as a GitHub **plan PR**
  (`plans/<id>/plan.md`), with assumptions and open questions posted as **resolvable review
  threads** that gate the merge, plus the `AIND-LINKS` artifact-linking block (D5, D10, D17).
- `/aind:approve-plan` close-out — sets `Ready for implementation` and cleans up the plan branch.
- **Plan-revision loop** (D21) — re-running `/aind:plan` on a story that already has an open plan
  PR folds the PR's review feedback into the same PR instead of opening a second one.

## [0.1.0] — 2026-06-26

### Added
- Initial **aind** plugin — the AI-Native Dev flow foundation for Azure DevOps + GitHub.
- **Intake** agent (`/aind:intake`) — scores a story against the readiness rubric, posts a signed
  verdict, and swaps the single `AIND status` tag (D2, D4, D11).
- **Onboarding** agent (`/aind:onboard`) — bootstraps a project's `.claude/` config from its
  codebase via three-lens, evidence-only rule discovery (D18).
- Shared scripted ADO/GitHub mechanics (`scripts/`, surfaced via `skills/`), signing-enforcement
  hooks, and the seed intake rubric.
- `deploy.sh` publishing — a root-structured release-asset zip plus the Pages flow diagram.
