# <span data-proof="authored" data-by="ai:claude">Changelog</span>

<span data-proof="authored" data-by="ai:claude">All notable changes to the</span> <span data-proof="authored" data-by="ai:claude">`sf-compound-engineering-plugin`</span> <span data-proof="authored" data-by="ai:claude">will be documented in this file.</span>

<span data-proof="authored" data-by="ai:claude">The format is based on</span> [<span data-proof="authored" data-by="ai:claude">Keep a Changelog</span>](https://keepachangelog.com/en/1.1.0/) <span data-proof="authored" data-by="ai:claude">and this project adheres to</span> [<span data-proof="authored" data-by="ai:claude">Semantic Versioning</span>](https://semver.org/spec/v2.0.0.html)<span data-proof="authored" data-by="ai:claude">.</span>

## [Unreleased]

## [4.1.3] - 2026-12-04

### Changed

- **Commits read the message from stdin.** `/sf-ship mode:commit` passes the message on stdin instead of a shared message file, so parallel sessions stop committing each other's messages.
- **A person decides whether to loosen a new protection.** `/sf-review` keeps a fix that would let a sharing, CRUD/FLS, or validation check accept what the diff makes it refuse as a manual item, with what it would let through.

## [4.1.2] - 2026-11-23

### Changed

- **Citations survive refactors.** `/sf-compound` writes and refreshes citations by file and the class, method, or metadata element that defines the behavior, and judges them against the default branch. `validate-doc-claims.py` flags a cited line past the end of its file.
- **Stale learnings stay visible.** `status: stale` (with `stale_reason` and `stale_date`) is part of `schema.yaml`. Learnings researchers label such docs, and a refresh that settles one clears the mark.

## [4.1.1] - 2026-11-18

### Changed

- **`/sf-debug` fixes every site of the mistake.** Before the first test, the fix looks for other code that repeats the root-cause mistake and fixes each site in the same run. A site where fixing would reverse deliberate behavior is returned as `needs-human`.
- **Multi-guard proof.** When a fixed behavior rests on more than one guard, the test must fail with each guard removed alone (`/sf-debug`, `/sf-work` test-first).
- **Codex peer fallback.** The different-model pass falls back once when the account lacks the requested model, and retries once without the refused effort.

## [4.1.0] - 2026-11-18

### Added

- **Review depth follows the failure, not the line count.** `/sf-review` reads `executable-lines.py` for facts only. A large diff or behavior metadata (Flow, object, permission, profile, sharing) takes the comprehensive pass. A workflow-only diff stays on the workflow. A short diff is `fast` only when a wrong version would fail at that line. Sharing, CRUD/FLS, governor, callout, and public-entry changes stay on the thorough pass.
- **Shared defect classes.** Security, tests, and architecture flag a dropped feature or permission gate, a test that would still pass if the behavior broke, a production seam that exists only for tests, and a behavior rule the plan did not ask for. The last of those stays advisory.
- **Pull-request head check.** A fetched head ref is the reviewed tree only when it resolves to `headRefOid`.
- **Pipeline routing.** `/sf-lfg` sends a request to the skill that owns it before the delivery stages. A diagnosis, a review, or a how-to ends there. A child skill's return continues the next stage in the same turn.
- **Plan trace.** `/sf-plan` traces how the org behaves today before a choice that depends on it, and compares a still-open costly choice (trigger versus before-save Flow, callout versus platform event, sharing) without waiting to be asked.
- **Learning retirement.** A solution doc may set `retire_when` when the guidance holds only while something outside the repo holds. Refresh checks that condition and does not delete the doc.
- **Plain explanation.** `/sf-debug mode:explain` explains the last message, or a file or passage the user did not follow, in chat, without an explainer artifact.

### Changed

- **Review comments.** A judgment call whose facts are all in the repo is decided in the reply before it becomes `needs-human`. Security, sharing, CRUD/FLS, production deploy, billing, migration, and product calls still wait for a person.
- **Check runs.** A check that is both in progress and already concluded stays pending until the check run, the job, the suite, and the workflow run agree on the same head.
- **Different-model pass.** When one is requested, the peer is Claude Opus 5.5 at high, Codex GPT-6 Sol at extra-high, or Grok 4.7 at extra-high, named by that request. An OpenCode peer receives the review brief. A peer that did not run does not count as a skipped review when the local lenses ran.
- **OpenCode install.** The `opus` alias maps to Claude Opus 5.5, and that model is written without a temperature.
- **Tests.** A new Apex or Jest test has to be able to fail for the reason it names, and it goes through the real entry point when that entry point can drive the behavior.

## [4.0.1] - 2026-11-11

### Added

- **Review depth from executable lines.** `/sf-review` counts added and removed lines in Apex, LWC script, `.mjs`, `.cjs`, Visualforce, and Aura script files. Companion metadata beside those sources is ignored. Flow, object, permission, profile, and sharing metadata keep the review on the thorough pass.
- **Repo-owned review criteria.** `/sf-review` pairs each changed file with the nearest `CODING_STANDARDS.md`, falling back to `CLAUDE.md` or `AGENTS.md` only where no standards file governs. The architecture lens applies that pairing and does not grade one file against both.
- **Solution citation check.** `/sf-compound` runs `skills/sf-compound/scripts/validate-doc-claims.py` on a new learning. An absolute path inside the repo is rewritten to a repo-relative citation before it is checked.
- **Small-work planning.** `/sf-plan` answers a one-file Salesforce change in chat and writes `docs/plans/` only when the work needs a durable spec. Brainstorms ask only what the repo and `STRATEGY.md` cannot already settle.
- **PR reply script.** `sf-ship mode:resolve-feedback` posts thread replies through the REST replies endpoint and stops if a pending review appears. Top-level PR comments and review bodies are judged with inline threads.
- **Local preview port.** `/sf-review mode:browser` resolves the dev-server port with `scripts/resolve-port.sh` instead of a hand-copied shell line.
- **Project context at session start.** Inside a Salesforce DX project, `scripts/session-start` appends up to ~500 bytes of facts: project name, API version, package directories, default org and whether it is scratch/sandbox/production, source counts, and the trigger framework detected. Local files only; no network, no tokens read into output.
- **`/sf-know topic:org-context`.** One table of where to get org facts: Salesforce's `salesforce-development` plugin tools when loaded (`validate_soql`, `apex.diagnostics`, `get_metadata_type_fields`, `execute_metadata_action`), then `@salesforce/mcp` (`run_soql_query`, `run_apex_test`), then the `sf` CLI. `sf-generate`, the review lens contract, `sf-plan`, and `sf-deploy mode:setup` now use it.

### Changed

- **Citation check.** An unresolved hex token with no commit cue around it is a note (a session id or a content hash). It does not fail the run. A token the sentence presents as a commit still flags when it does not resolve.
- **Pull request watch.** An eyes reaction is recorded and does not hold the merge-ready wake. The watch judges whether a review of the current head is still coming, waits 15 quiet minutes, extends once to 30 when that reviewer's earlier round actually took longer, then says what it could not confirm. A standing `auto_babysit: false` is read at the handoff. A per-run babysit token overrides it. The pipeline's bounded watch still runs. After handoff, this session stays with the watch until the watch's own stop.
- **Ship gates.** Push waits on the project's own publish or validate requirement for that commit. Creating a branch uses a checkout that does not overwrite ignored files, and it does not stash or delete a collision.
- **Compound bar.** A learning is written only when losing the document would make a later reader repeat the mistake or redo the investigation. Explain puts a static check-yourself section in the artifact and does not stop the run for a quiz.
- **Plan and review.** Implementation follows the plan's contents, not a readiness label. Review collection is bounded per lens, releases finished lenses before follow-on work, keeps a gate finding unless cited evidence refutes it, and raises confidence only for a verified different-model pass.
- **Optimization.** A paired comparison needs a baseline sample for every candidate sample. Progress lines name the finding that changed the decision.
- **Questions use the tool that is loaded.** Skills ask with the blocking question tool already in the current tool list, matched by capability. They do not call a question tool to discover whether one exists.
- **Plans state a holdable objective.** The objective is an outcome a reader can restate without the rest of the plan. Bulk, sharing, and CRUD/FLS constraints stay on their requirement ids. An approach such as "move the lookup into a before-save Flow" is the means, not the objective.
- **Review collection.** Applicable lenses dispatch as one batch and are collected from a terminal result or an on-disk artifact. A missing Salesforce DX login does not skip the local pass. The tests lens mutates Apex only in a worktree whose HEAD matches the reviewed tree.
- **Parallel work.** Independent plan units dispatch together. A shared-workspace wave needs a committed baseline, exclusive files (including `package.xml` and lockfiles), and no worker git commands. Org-only completion (permission-set assignment, a Named Credential secret) is confirmed in the org, not by `git status`.
- **Debug reproduction.** A fix waits on a named check that fails now and will pass once the cause is fixed: an Apex test, a Flow interview, or a `Limits` baseline for a slow transaction.
- **Ship wording.** Commit messages go through `git commit -F` so PowerShell does not parse them. A pull request opening states what is now different for a user of the org. Review findings left unapplied are a checklist in the PR body.
- **Babysit on managed stacks.** Plain trunk drift that GitHub already reports as mergeable and clean does not block. A stale merge-computation flag does not reset the settle clock. Repeated review invariants are counted per head.
- **Compound refresh.** A learning whose guidance is still supported is updated when the code drifted. It is replaced only when that guidance no longer governs. Capture runs at the end of the pipeline, not when the pull request merges.
- **Babysit stacks.** `stack-ready` walks to the next layer once the current one has no actionable backlog, even while CI is still running. Landing still waits until the layer is settled. An unasked merge of the base into the PR head is reported and left in place; the watch does not treat the restarted checks as a new code failure, and it does not merge the base locally.
- **Review dispatch.** A lens subagent receives file paths or inline content, not both. Document review raises a product finding only when the doc stakes an unsettled product position.
- **PR descriptions.** The scope map is written from the full commit range before the opening, and the opening is checked against that map.
- **Handoffs.** A handoff says which decisions were the user's and which were the writing agent's.
- **Optimization.** A kept variant must not regress a named Salesforce limit, and a full Apex test run waits until a cheap `Limits` measurement says the hypothesis is worth it.
- **Skill descriptions** name the sibling skill that owns the adjacent job.
- **Ship babysit reliability.** Draft auto-handoffs stop without superseding an existing watch; ready reports open with a fixed status line plus a remote-record run recap; interactive watches drain review while fork CI awaits approval; dispatched bot comments no longer re-open on self-edits; managed-stack runs take an explicit `posture:target|stack-ready|stack-land`.
- **Current-base readiness.** A pull request is ready only when the live base ref, the merge computation's base, and the test-merge parents agree. A historical base oid may differ after the base branch moves and does not by itself block. A private repository that returns HTTP 404 on the REST ref read falls back to non-interactive `git ls-remote` with the existing `gh` credential helper.
- **Review before ship.** Standalone implementation is not done until `/sf-review` returns a completed pass or the summary carries an explicit skip phrase. A repo that already names its own ship process still uses that process, and still holds the receipt.
- **Commit scope.** Subjects can carry a known plan unit id. `git commit` receives the same path list that was staged. Files that were already dirty stay out unless the user is asked.
- **Plan outcomes.** Plans separate the outcome from the chosen approach, refuse to overwrite an existing plan path, and read product docs at the repo root when they exist.
- **Judgment on prose.** Document review asks only where a real choice remains. Feedback on skill prose is answered by the condition the text already states.
- **Ideation and strategy.** Ideation stays short for a tactical ask and widens only on an explicit go-deep request. Strategy questions open from what the repo already shows.
- **Refresh, dispatch, and debug handoff.** Refresh compares a learning with the skill or instruction file it names. A malformed subagent call is corrected once before an inline fallback. A debug fix does not ask permission to ship its own files, and it does not publish files the user did not offer.
- **Artifact root.** `docs_root` is read from the shared repo config only. Other ordinary keys still prefer the local override file.
- **PR completion gate.** `sf-ship mode:pr` is not done until babysit owns follow-on (or an explicit skip); drafts skip auto-babysit unless forced with a watch-mode token.
- **Commit / PR description lean protocol.** Named-file staging, logical commits, program-altitude framing for multi-PR series already in context, Salesforce deploy/test/risk sections.
- **Handoff create/resume.** Status-first bodies with named pointers; resume recommends from continuity reason without inventing fake choice menus.
- **Work dispatch.** One implementation unit per worker handle; retire after integrate.
- **Explain scout degradation.** Non-capacity launch failures run the scout inline with disclosure.
- **Doc-review decisions.** Same-turn finding context in interactive choice prompts.
- **Compound refresh.** Falsifiable Keep/Update/Consolidate/Replace/Deprecate gates; never deletes protected `docs/solutions/` files.
- **Simplify.** Leaner review dispatch with inline fallback; pre-release compatibility scaffolding and Salesforce vocabulary preserved.
- **Scratch temps.** Per-run throwaways honor `TMPDIR`; durable babysit/handoff state stays under `/tmp/sfce-$(id -u)`.

- `@salesforce/mcp` now starts with `--toolsets orgs,metadata,data,testing,code-analysis,lwc-experts` instead of `all` (60+ tool schemas in every session). `core` is always on.

## [4.0.0] - 2026-09-27

Breaking: the catalog is rebuilt for token cost. Only ten short skill descriptions load per session (down from 68), and a typical review dispatches 2–4 subagents instead of 10–15.

### Changed

- **68 skills → 10.** `sf-plan`, `sf-work`, `sf-generate`, `sf-review`, `sf-debug`, `sf-deploy`, `sf-ship`, `sf-compound`, `sf-lfg`, `sf-know`. Former skills are modes at `skills/<skill>/references/<mode>/guide.md`, loaded only when used. Skill descriptions are capped at 250 characters.
- **61 personas → 9 review lenses** under `skills/sf-review/references/lenses/` (apex, security, flow, lwc, integration, metadata, tests, architecture, doc) sharing one finding contract. `sf-review` dispatches one subagent per applicable lens and passes file paths, not contents. Framework-docs, best-practices, and web researchers merged into `sf-external-researcher`.
- Metadata gate routing and the authoring allowlist now name `sf-generate` / `sf-work` / `sf-ship`.
- `create-agent-skills` moved to `.claude/skills/` (maintainer-only, not shipped).

### Added

- **`sf-deploy`** with guides for validate → quick deploy, retrieve, manifests, destructive changes, Apex tests, orgs, and test data.
- **Deploy gate** (`scripts/sfce-deploy-gate`, PreToolUse on Bash, on by default). Asks before a direct production deploy or a destructive change on a non-scratch org; denies `NoTestRun` on production. Reads local `sf` auth files only. `SFCE_DEPLOY_GATE=0` disables it.
- **Budget lint** (`cli/src/lint/budget.ts`): description ≤ 250 chars, `SKILL.md` ≤ 8KB, lens ≤ 3.5KB.

### Removed

- `sf-sweep`, `sf-retune`, `sf-tend`, `sf-sessions`, `sf-session-extract`, `sf-session-inventory`, `sf-demo-reel`, `sf-slack-research`, `sf-product-pulse`, `sf-update`, `sf-report-bug`, `sf-proof`, `sf-agent-native-audit`. The Tend runtime remains in the CLI.

### Name map

| Before | After |
|---|---|
| `sf-ideate` | `/sf-plan mode:ideate` |
| `sf-brainstorm` | `/sf-plan mode:brainstorm` |
| `sf-strategy` | `/sf-plan mode:strategy` |
| `sf-deepen` | `/sf-plan mode:deepen` |
| `sf-simplify-code` | `/sf-work mode:simplify` |
| `sf-optimize` | `/sf-work mode:optimize` |
| `git-worktree` | `/sf-work mode:worktree` |
| `file-todos` | `/sf-work mode:todos` |
| `sf-handoff` | `/sf-work mode:handoff` |
| `dispatching-parallel-personas` | `/sf-work mode:dispatch` |
| `sf-doc-review` | `/sf-review mode:doc` |
| `sf-polish` | `/sf-review mode:polish` |
| `slds2-uplift` | `/sf-review mode:slds2` |
| `sf-test-browser` | `/sf-review mode:browser` |
| `sf-explain` | `/sf-debug mode:explain` |
| `agentforce-observe` | `/sf-debug mode:agent-observe` |
| `apex-generate` | `/sf-generate type:apex` |
| `apex-trigger-refactor` | `/sf-generate type:trigger-refactor` |
| `flow-generate` | `/sf-generate type:flow` |
| `lightning-page-generate` | `/sf-generate type:lightning-page` |
| `metadata-generate` | `/sf-generate type:metadata` |
| `permission-set-generate` | `/sf-generate type:permission-set` |
| `validation-rule-generate` | `/sf-generate type:validation-rule` |
| `test-factory` | `/sf-generate type:test-data` |
| `prompt-builder` | `/sf-generate type:prompt-template` |
| `mcp-tool-builder` | `/sf-generate type:mcp-tool` |
| `agentforce-develop` | `/sf-generate type:agent` |
| `agentforce-test` | `/sf-generate type:agent-test` |
| `sf-cli` | `/sf-deploy mode:cli` |
| `sf-setup` | `/sf-deploy mode:setup` |
| `sf-commit` | `/sf-ship mode:commit` |
| `sf-commit-push-pr` | `/sf-ship mode:pr` |
| `sf-pr-description` | `/sf-ship mode:pr-description` |
| `sf-release-notes` | `/sf-ship mode:release-notes` |
| `sf-babysit-pr` | `/sf-ship mode:babysit` |
| `sf-resolve-pr-feedback` | `/sf-ship mode:resolve-feedback` |
| `sf-clean-gone-branches` | `/sf-ship mode:clean-branches` |
| `sf-compound-refresh` | `/sf-compound mode:refresh` |
| `compound-docs` | `/sf-compound mode:doc-format` |
| `apex-patterns` | `/sf-know topic:apex` |
| `lwc-patterns` | `/sf-know topic:lwc` |
| `flow-patterns` | `/sf-know topic:flow` |
| `governor-limits` | `/sf-know topic:limits` |
| `security-guide` | `/sf-know topic:security` |
| `integration-patterns` | `/sf-know topic:integration` |
| `graphql-patterns` | `/sf-know topic:graphql` |
| `hosted-mcp-servers` | `/sf-know topic:hosted-mcp` |
| `sf-agent-native-architecture` | `/sf-know topic:agent-native` |

## [3.2.0] - 2026-09-14

### Added — hook layer (opt-in, both features OFF by default)

- **Metadata gate** (`scripts/sfce-metadata-gate`). Denies a file-mutating tool
  call targeting Salesforce metadata when the session holds no authorisation
  grant, and names the authoring skill that owns that path class. Ships
  observe-only: without `SFCE_GATE_ENFORCE=1` it records the decision it would
  have made and allows the call.
- **Skill-entry observer** (`scripts/sfce-skill-observer`). One handler
  normalising both entry paths into one versioned fact, writing to three sinks
  across two failure domains.
- **Bash bypass observer** (`scripts/sfce-bash-observer`). Measures metadata
  written from the shell — which the gate deliberately does not deny — by
  pattern class, never by command text. Also refreshes the grant idle timer.
- **Usage reporter** (`scripts/skill-usage`). Per-skill counts, distinct
  sessions and repositories, with health warnings for an inert gate and for
  entry-path collisions. Never says a skill is unused.
- **Session-start self-check** (`scripts/sfce-gate-selfcheck`). Proves the gate
  actually denies rather than merely parsing, against a throwaway state
  directory, writing nothing to real state.
- `userConfig` options `metadata_gate` and `skill_telemetry`, both default
  false. Nothing is enabled by installing.
- `docs/install-verification.md` first-run round for Claude Code, including the
  out-of-band check for enterprise hook suppression.
- Protocol F defined in `CONTRIBUTING.md`; three documents cited it by name
  with no definition anywhere.

### Fixed

- **The session-start primer never ran when the plugin path contained a space.**
  `hooks/hooks.json` used an unquoted `${CLAUDE_PLUGIN_ROOT}`, which the shell
  split — the primer failed with "No such file or directory" and exited 0.
  Backfill note: the primer has shipped since the hooks layer was introduced,
  so any install under a path with a space has never received it.
- **Re-conversion stranded the primer.** The instructions-file writer returned
  early whenever its marker was present, so an already-converted repository kept
  its original primer forever and wording changes reached new installs only.
- Primer extraction anchored on a named heredoc delimiter instead of position,
  so a heredoc added above the primer can no longer silently become it.


### Fixed

* **CLI `1.0.1`.** `@divings/sf-compound-plugin@1.0.0` was published before the destination-reporting fix landed, so the released binary still warned only about Windsurf and let OpenClaw and Qwen report a project directory they never wrote to. 1.0.1 ships `installRoot()`. A test now pins the version literal in `src/index.ts` to `package.json` so a published binary cannot report a version it is not.

* **Installation paths (DIV-58).** `install` now writes into the directory you run it from instead of back into the plugin, via a new `--output <dir>` flag. Passing a plugin *name* downloads the plugin from GitHub into `$XDG_CACHE_HOME/sfce/plugins` rather than resolving against the working directory, so the advertised one-line install works from any project. Tool auto-detection (`--to all`) now inspects the output directory.
* **npm publish readiness.** `prepublishOnly` build, `publishConfig.access: public`, `engines`, repository `directory`, and a package README added to `cli/package.json` so the first publish succeeds.
* **Package renamed to `salesforce-compound-engineering-plugin`.** The name now matches the repository. Two earlier names did not survive contact with npm: `@divingsbysangam/sf-compound-plugin` named a scope that does not exist (scopes must match an npm username or an org you own, and `divingsbysangam` is the GitHub org), and `@divings/sf-compound-plugin` published successfully but scoped the package to an org name that says nothing about what it installs. The unscoped name is what `bunx` users will actually type.
* **`@divings/sf-compound-plugin` is superseded** at `1.0.1`. It stays on the registry — npm does not remove published versions — and should be deprecated to point at the new name.

### Added

* `BaseConverter.installRoot()` — each converter declares where it actually writes, and `install` reports any destination outside the requested `--output` directory. Windsurf at global scope, OpenClaw and Qwen install user-globally because that is the only place those tools load from.
* `scripts/check-npm-release.mjs` and a **Release check** workflow — fails a push to `main` when the npm registry does not serve the name and version `cli/package.json` declares, or when the READMEs advertise a different package than the manifest. Advisory on pull requests; runs daily.
* `docs/install-verification.md` — clean-environment verification log behind the README install matrix.
* README install matrix with prerequisites, last-verified date, known limitations, and owner per path.

## [3.1.0] - 2026-08-20

First stable (non-beta) release. Skills-first Salesforce compound engineering — not an instruction pack.

### Added

* Workflow skills `sf-handoff`, `sf-babysit-pr`, `sf-explain`, `sf-sweep`, `sf-retune`, `sf-test-browser` (LWC/Aura/Experience route mapping), with scripts/references where this catalog ships them.
* **`/sf-tend` responsibility feeds** — local-first Salesforce feeds with one durable thread per feed, source-backed cards, approval-gated actions, receipts, and reviewed learning.
* **Tend CLI runtime** — `feed`, `card`, `work`, `action`, and `learning` commands with digest-bound stale-action rejection and isolated local state.
* **Cursor Marketplace packaging** — single-plugin `.cursor-plugin/plugin.json` path fields, `assets/logo.svg`, `mcp.json` dual-ship, `scripts/validate-cursor-plugin.mjs`, CI validation, and submission runbook at `docs/solutions/integrations/cursor-marketplace-submission.md`.

### Changed

* Plugin manifests identify **`3.1.0`**. Catalog is **68 skills** + 61 specialist personas.
* **Progressive-disclosure skill layout** — always-loaded `SKILL.md` files stay under 8KB; procedure lives in sibling `references/` (including `sf-babysit-pr` and the rest of the oversized catalog). Salesforce names, `/tmp/sfce-*` scratch, and never-merge babysit contract unchanged.
* `sf-debug` documents `mode:pipeline` for babysit/lfg. `sf-work` requires a writable checkout. `sf-babysit-pr` decodes `gh` output as UTF-8 and dispatches a worker when the host has no skill-invocation primitive.
* `sf-retune` documented as distinct from `sf-update` / `sf-compound-refresh`.
* **Repository & package migration** — canonical repo moved to [`divingsbysangam/salesforce-compound-engineering-plugin`](https://github.com/divingsbysangam/salesforce-compound-engineering-plugin); prior `gellasangameshgupta/salesforce-compound-engineering-plugin` repo superseded. CLI/npm package renamed `@gellasangameshgupta/sf-compound-plugin` → `@divingsbysangam/sf-compound-plugin`. `homepage`/`repository`/author URLs updated across all four manifests.

## \[3.1.0-beta.3] - 2026-06-22

**Agentless, skill-native reshape.** The plugin no longer ships standalone registered agents — formal agent definitions are not a reliable common denominator across Claude, Codex, Cursor, Gemini, Pi, OpenCode, etc. The 60 specialist behaviors are preserved as **persona prompt assets** dispatched as isolated subagents (parallel on Claude Code, inline where unsupported). No quality loss: review still runs many isolated specialist lenses; only the manifest-level agent registration goes away.

### Changed

* **60 agents → 60 personas.** Every `agents/<name>.agent.md` moved to its owning skill at `skills/<owner>/references/personas/<name>.md` (frontmatter trimmed to `name` + `description`; `model`/`tools`/`color`/`scope` dropped). Ownership: `sf-review` (≈40 code-review personas), `sf-doc-review` (8 doc-review personas), `sf-plan` (research + spec-flow personas), plus `sf-debug`, `sf-resolve-pr-feedback`, `sf-product-pulse`, `mcp-tool-builder` (one each). Cross-skill use is by relative path (stable — the whole `skills/` tree ships together).
* **Dispatch convention.** Every workflow skill that dispatched agents (`sf-review`, `sf-doc-review`, `sf-lfg`, `sf-work`, `sf-plan`, `sf-deepen`, `sf-brainstorm`, `sf-polish`, `sf-resolve-pr-feedback`, `sf-debug`, `sf-product-pulse`, `sf-compound`) now loads the persona file and runs it via a general-purpose subagent — parallel with isolated context on Claude Code, applied inline in sequence on harnesses without a subagent primitive.
* **CLI is agentless-safe.** The parser already guards missing `agents/` (returns an empty set), so converters emit no agent files; personas ship to all 11 platforms as ordinary skill files (the CLI copies a skill's whole `references/` subtree). Parser tests updated to assert the agentless invariant (`agents.length === 0`) and that personas travel with skills.
* **Docs re-narrated.** `CLAUDE.md` (Architecture, Frontmatter conventions, "Adding new personas and skills") and `README.md` (Specialist Personas section, Project Structure, conversion-table note) updated to the agentless model.

### Removed

* **`agents/` directory** (60 `*.agent.md` files + `index.md`) — relocated into skill-local `references/personas/`. **Breaking** for any caller that dispatched a persona by registered `subagent_type` (e.g. `sf-apex-governor-guardian`); dispatch now goes through the owning workflow skill.

## \[3.1.0-beta.1] - 2026-06-22

Adopts the skills-first sandwich loop, Salesforce-flavored: humans own the two ends (ideate + polish), the AI runs the middle in the loop.

### Added

* **`/sf-strategy`** — creates and maintains a durable repo-root `STRATEGY.md` (target problem, approach, users, key metrics, tracks). Org-context aware (internal org / consulting engagement / ISV product). Read as grounding by `sf-ideate`, `sf-brainstorm`, and `sf-plan`. Includes `references/interview.md` and `references/strategy-template.md` with Salesforce-specific anti-patterns (build-output metrics, metadata-inventory tracks, licence-as-persona).
* **`/sf-polish`** — the back "bread" of the loop: a stack-aware UI polish pass. Detects the front-end surface (LWC / Aura / Experience Cloud LWR / React-headless) via a profile registry and applies the matching design, WCAG accessibility (gate), and copy lens. New stacks plug in as a registry row. Dispatches `sf-lwc-accessibility-guardian`, `sf-aura-migration-advisor`, and `/slds2-uplift`.
* **`/sf-simplify-code`** — promotes the `sf-code-simplicity-reviewer` agent to a user-facing skill. Behavior-preserving simplification of Apex/LWC with Salesforce guardrails (bulk safety, governor profile, sharing/CRUD/FLS, trigger order of execution must not change).
* **`/sf-product-pulse`** — role-aware, org-required pulse. Business lens (BA/consultant): requirements traceability against BRD/BFRD/FRD/SOW mapped to live org metadata, adoption vs target personas, business-process friction, scope/change. Technical lens (dev/admin): Apex exceptions, governor near-misses, coverage trend, deploy health, limits. Saves to `docs/pulse-reports/`, read-only, no PII.
* **`sf-business-analyst-pulse`** agent — read-only `model: sonnet` business analyst backing the pulse's business lens.

### Changed

* **8-step reframe** — `/sf-ideate` is promoted to a core loop entry point (the front "bread") and `/sf-polish` becomes the back bookend. `/sf-lfg` gains **Stage 0: IDEATE & BRAINSTORM** and **Stage 6: POLISH** (conditional, UI surfaces only); TEST/DEPLOY/COMPOUND renumber to 7/8/9; abort conditions and output updated. README, `CLAUDE.md`, and `skills/index.md` re-narrated around the sandwich; core workflow entry-point count is now nine, plus `/sf-strategy` grounding.
* **Repository & package migration** — canonical repo moved to [`gellasangameshgupta/salesforce-compound-engineering-plugin`](https://github.com/gellasangameshgupta/salesforce-compound-engineering-plugin); the prior `sangameshgupta/sf-compound-engineering-plugin` repo is archived (private). CLI/npm package renamed `@sangameshgupta/sf-compound-plugin` → `@gellasangameshgupta/sf-compound-plugin`. `homepage`/`repository`/author URLs updated across all four manifests.
* **README full refresh** — corrected the install URL (was pointing at the now-private repo), updated counts to the current **60 skills / 60 agents**, replaced the stale "7 Commands" section with the nine workflow entry points, documented the new `sf-strategy` / `sf-polish` / `sf-simplify-code` / `sf-product-pulse` / `graphql-patterns` skills, fixed the Project Structure tree (flat agents, retired `commands/`), and repaired broken tables.

## \[3.0.0-beta.2] - 2026-04-30

Opinionated release: introduces a 7-principles framework, replaces the `agent-script` language reference with three Agentforce lifecycle skills, ports eight generating skills from `forcedotcom/afv-library`, and removes the stale CI workflow.

### <span data-proof="authored" data-by="ai:claude">Added</span>

* **<span data-proof="authored" data-by="ai:claude">`PRINCIPLES.md`</span>** <span data-proof="authored" data-by="ai:claude">— seven principles paraphrased from Karpathy's YC AI Startup School talk, governing every skill and review in the plugin: (1) preserve the quality ceiling, (2) verifiability is the automation lever, (3) stay in the loop (jagged intelligence), (4) the spec is the artifact, (5) taste / judgment / oversight is the human's job, (6) agent-native docs over human-native docs, (7) outsource thinking, not understanding.</span>

* **<span data-proof="authored" data-by="ai:claude">3 Agentforce lifecycle skills</span>** <span data-proof="authored" data-by="ai:claude">(adapted from</span> <span data-proof="authored" data-by="ai:claude">`forcedotcom/afv-library`, Apache-2.0):</span>

  * <span data-proof="authored" data-by="ai:claude">`agentforce-develop`</span> <span data-proof="authored" data-by="ai:claude">— Agent Spec gate,</span> <span data-proof="authored" data-by="ai:claude">`.agent`</span> <span data-proof="authored" data-by="ai:claude">authoring, validate / publish / activate.</span>

  * <span data-proof="authored" data-by="ai:claude">`agentforce-test`</span> <span data-proof="authored" data-by="ai:claude">— preview smoke + Testing Center batch, safety verdict, fix loop.</span>

  * <span data-proof="authored" data-by="ai:claude">`agentforce-observe`</span> <span data-proof="authored" data-by="ai:claude">— STDM session traces with fallback, reproduce-classify-improve.</span>

* **<span data-proof="authored" data-by="ai:claude">8 generating skills</span>** <span data-proof="authored" data-by="ai:claude">(Tier 1 + Tier 2 ports from</span> <span data-proof="authored" data-by="ai:claude">`forcedotcom/afv-library`, Apache-2.0):</span>

  * <span data-proof="authored" data-by="ai:claude">Tier 1:</span> <span data-proof="authored" data-by="ai:claude">`apex-generate`</span> <span data-proof="authored" data-by="ai:claude">(class + tests as one unit),</span> <span data-proof="authored" data-by="ai:claude">`flow-generate`</span> <span data-proof="authored" data-by="ai:claude">(3-step MCP pipeline),</span> <span data-proof="authored" data-by="ai:claude">`validation-rule-generate`,</span> <span data-proof="authored" data-by="ai:claude">`apex-trigger-refactor`,</span> <span data-proof="authored" data-by="ai:claude">`slds2-uplift`.</span>

  * <span data-proof="authored" data-by="ai:claude">Tier 2:</span> <span data-proof="authored" data-by="ai:claude">`metadata-generate`</span> <span data-proof="authored" data-by="ai:claude">(single</span> <span data-proof="authored" data-by="ai:claude">`--type`-dispatched generator consolidating six upstream skills: object / field / app / tab / list-view / lightning-type),</span> <span data-proof="authored" data-by="ai:claude">`lightning-page-generate`</span> <span data-proof="authored" data-by="ai:claude">(FlexiPage or full LEX app orchestration),</span> <span data-proof="authored" data-by="ai:claude">`permission-set-generate`</span> <span data-proof="authored" data-by="ai:claude">(least-privilege defaults).</span>

### <span data-proof="authored" data-by="ai:claude">Changed</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-plan`</span>** <span data-proof="authored" data-by="ai:claude">— now requires a five-field</span> **<span data-proof="authored" data-by="ai:claude">Verification Strategy</span>** <span data-proof="authored" data-by="ai:claude">section (acceptance assertion, bulk threshold, governor boundary, sharing scenario, integration mock) before advancing to</span> <span data-proof="authored" data-by="ai:claude">`/sf-work`. Hand-waved fields fail the gate.</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-review`</span>** <span data-proof="authored" data-by="ai:claude">— codifies non-negotiable gates at the top: security regression, governor regression, test coverage regression, trigger context regression, sharing regression. These abort</span> <span data-proof="authored" data-by="ai:claude">`/sf-lfg`</span> <span data-proof="authored" data-by="ai:claude">rather than routing to warnings.</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-lfg`</span>** <span data-proof="authored" data-by="ai:claude">— abort triggers updated to include missing Verification Strategy and any fired review gate.</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-deepen`</span>** <span data-proof="authored" data-by="ai:claude">— reframed as a spec-tightening pass; cleanly disambiguated from</span> <span data-proof="authored" data-by="ai:claude">`/sf-plan`'s deepen mode.</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-compound`</span>** <span data-proof="authored" data-by="ai:claude">— captures aesthetic and taste learnings alongside bug fixes.</span>

* **<span data-proof="authored" data-by="ai:claude">All seven core workflow skills</span>** <span data-proof="authored" data-by="ai:claude">carry a</span> <span data-proof="authored" data-by="ai:claude">`## Copy-paste-to-agent`</span> <span data-proof="authored" data-by="ai:claude">block at the top (Principle 6).</span>

* **<span data-proof="authored" data-by="ai:claude">`/sf-work`</span>** <span data-proof="authored" data-by="ai:claude">— Step 1 now dispatches to the new generating skills based on the metadata type detected in the plan.</span>

* **<span data-proof="authored" data-by="ai:claude">`skills/index.md`</span>** <span data-proof="authored" data-by="ai:claude">— new "Generating Skills" section between Domain Knowledge and Workflow Support.</span>

* **<span data-proof="authored" data-by="ai:claude">`CLAUDE.md`</span>** <span data-proof="authored" data-by="ai:claude">— adds a</span> <span data-proof="authored" data-by="ai:claude">`## Principles`</span> <span data-proof="authored" data-by="ai:claude">section linking to</span> <span data-proof="authored" data-by="ai:claude">`PRINCIPLES.md`</span> <span data-proof="authored" data-by="ai:claude">and listing all seven.</span>

* **<span data-proof="authored" data-by="ai:claude">`README.md`</span>** <span data-proof="authored" data-by="ai:claude">— adds a Principles callout near the loop diagram, refreshes the Agentforce skill table.</span>

* <span data-proof="authored" data-by="ai:claude">Plugin version bumped to</span> <span data-proof="authored" data-by="ai:claude">`3.0.0-beta.2`</span> <span data-proof="authored" data-by="ai:claude">across all four manifests.</span>

### <span data-proof="authored" data-by="ai:claude">Removed</span>

* **<span data-proof="authored" data-by="ai:claude">`skills/agent-script/`</span>** <span data-proof="authored" data-by="ai:claude">— the language-reference skill is replaced by the three lifecycle-shaped Agentforce skills above. Language details are linked from each new skill's</span> <span data-proof="authored" data-by="ai:claude">`## Inspiration`</span> <span data-proof="authored" data-by="ai:claude">section.</span>

* **<span data-proof="authored" data-by="ai:claude">`.github/workflows/ci.yml`</span>** <span data-proof="authored" data-by="ai:claude">— the V2-era test job has been red since</span> <span data-proof="authored" data-by="ai:claude">`2026-04-16`</span> <span data-proof="authored" data-by="ai:claude">(asserts</span> <span data-proof="authored" data-by="ai:claude">`version: "2.0.0"`</span> <span data-proof="authored" data-by="ai:claude">and a</span> <span data-proof="authored" data-by="ai:claude">`commands/`</span> <span data-proof="authored" data-by="ai:claude">directory, both removed in V3). Removed as a whole rather than rewritten — it was not pulling its weight.</span>

### <span data-proof="authored" data-by="ai:claude">Stats</span>

* <span data-proof="authored" data-by="ai:claude">Skills: 45 →</span> **<span data-proof="authored" data-by="ai:claude">55</span>** <span data-proof="authored" data-by="ai:claude">(+8 generating, +3 Agentforce, −1 agent-script).</span>

* <span data-proof="authored" data-by="ai:claude">Manifests: 4 (unchanged — Claude / Cursor / Codex / marketplace).</span>

* <span data-proof="authored" data-by="ai:claude">Agents: 59 (unchanged).</span>

* <span data-proof="authored" data-by="ai:claude">MCP servers: 2 (unchanged — Context7, Salesforce DX).</span>

### <span data-proof="authored" data-by="ai:claude">Inspiration</span>

* <span data-proof="authored" data-by="ai:claude">Andrej Karpathy, Y Combinator AI Startup School (transcript ID</span> <span data-proof="authored" data-by="ai:claude">`96jN2OCOfLs`) — the seven-principles framework.</span>

* [<span data-proof="authored" data-by="ai:claude">`forcedotcom/afv-library`</span>](https://github.com/forcedotcom/afv-library) <span data-proof="authored" data-by="ai:claude">(Apache-2.0) — Agentforce lifecycle skills and generating skills.</span>

***

## <span data-proof="authored" data-by="ai:claude">[3.0.0-beta.1] - 2026-04-25</span>

<span data-proof="authored" data-by="ai:claude">V3 capability ports: 22 V3 skills and 24 V3 review/research agents added as Salesforce-aware sf-* counterparts.</span>

### <span data-proof="authored" data-by="ai:claude">Added</span>

***

***

* <span data-proof="authored" data-by="ai:claude">Always-on review (4):</span> <span data-proof="authored" data-by="ai:claude">`sf-correctness-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-maintainability-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-testing-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-project-standards-reviewer`.</span>

* <span data-proof="authored" data-by="ai:claude">Conditional review (7):</span> <span data-proof="authored" data-by="ai:claude">`sf-architecture-strategist`,</span> <span data-proof="authored" data-by="ai:claude">`sf-performance-oracle`,</span> <span data-proof="authored" data-by="ai:claude">`sf-performance-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-reliability-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-api-contract-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-data-migrations-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-data-integrity-guardian`.</span>

* <span data-proof="authored" data-by="ai:claude">Doc-review lenses (6):</span> <span data-proof="authored" data-by="ai:claude">`sf-feasibility-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-coherence-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-product-lens-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-scope-guardian-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-security-lens-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-design-lens-reviewer`.</span>

* <span data-proof="authored" data-by="ai:claude">Adversarial (2):</span> <span data-proof="authored" data-by="ai:claude">`sf-adversarial-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-adversarial-document-reviewer`.</span>

* <span data-proof="authored" data-by="ai:claude">Workflow / research (5):</span> <span data-proof="authored" data-by="ai:claude">`sf-previous-comments-reviewer`,</span> <span data-proof="authored" data-by="ai:claude">`sf-issue-intelligence-analyst`,</span> <span data-proof="authored" data-by="ai:claude">`sf-session-historian`,</span> <span data-proof="authored" data-by="ai:claude">`sf-slack-researcher`,</span> <span data-proof="authored" data-by="ai:claude">`sf-web-researcher`.</span>

### <span data-proof="authored" data-by="ai:claude">Changed</span>

* <span data-proof="authored" data-by="ai:claude">Plugin version bumped to</span> <span data-proof="authored" data-by="ai:claude">`3.0.0-beta.1`</span> <span data-proof="authored" data-by="ai:claude">across all four manifests (`.claude-plugin/plugin.json`,</span> <span data-proof="authored" data-by="ai:claude">`.claude-plugin/marketplace.json`,</span> <span data-proof="authored" data-by="ai:claude">`.cursor-plugin/plugin.json`,</span> <span data-proof="authored" data-by="ai:claude">`.codex-plugin/plugin.json`).</span>

* <span data-proof="authored" data-by="ai:claude">Total agent count: 35 → 59. Total skill count: 23 → 45.</span>

### <span data-proof="authored" data-by="ai:claude">Not Ported (out of scope)</span>

* <span data-proof="authored" data-by="ai:claude">Personality reviewer agents tied to non-Salesforce stacks (Rails, frontend race conditions, Ruby gem READMEs, Swift / iOS).</span>

* <br />

* <br />

* <br />

## <span data-proof="authored" data-by="ai:claude">[3.0.0-alpha.1] - 2026-04-25</span>

**<span data-proof="authored" data-by="ai:claude">BREAKING.</span>** <span data-proof="authored" data-by="ai:claude">V3 architecture migration — skills replace commands, agents flatten with</span> <span data-proof="authored" data-by="ai:claude">`<name>.agent.md`</span> <span data-proof="authored" data-by="ai:claude">naming, multi-platform manifests added.</span>

### <span data-proof="authored" data-by="ai:claude">BREAKING CHANGES</span>

***

* **<span data-proof="authored" data-by="ai:claude">All 35 agents flattened.</span>** <span data-proof="authored" data-by="ai:claude">Files moved from</span> <span data-proof="authored" data-by="ai:claude">`agents/{apex,architecture,automation,integration,lwc,research,workflow}/<name>.md`</span> <span data-proof="authored" data-by="ai:claude">to</span> <span data-proof="authored" data-by="ai:claude">`agents/sf-<name>.agent.md`</span> <span data-proof="authored" data-by="ai:claude">(flat layout,</span> <span data-proof="authored" data-by="ai:claude">`.agent.md`</span> <span data-proof="authored" data-by="ai:claude">suffix). Category folders are removed; topical groupings remain in</span> <span data-proof="authored" data-by="ai:claude">`agents/index.md`</span> <span data-proof="authored" data-by="ai:claude">as documentation aids only.</span>

* **<span data-proof="authored" data-by="ai:claude">Agent frontmatter updated to V3 conventions.</span>** <span data-proof="authored" data-by="ai:claude">Fields:</span> <span data-proof="authored" data-by="ai:claude">`name`,</span> <span data-proof="authored" data-by="ai:claude">`description`,</span> <span data-proof="authored" data-by="ai:claude">`model`,</span> <span data-proof="authored" data-by="ai:claude">`tools`,</span> <span data-proof="authored" data-by="ai:claude">`color`. The</span> <span data-proof="authored" data-by="ai:claude">`scope`</span> <span data-proof="authored" data-by="ai:claude">field is retired.</span> <span data-proof="authored" data-by="ai:claude">`model: inherit`</span> <span data-proof="authored" data-by="ai:claude">is the default; research agents keep</span> <span data-proof="authored" data-by="ai:claude">`model: haiku`</span> <span data-proof="authored" data-by="ai:claude">for speed; deep-analysis agents keep</span> <span data-proof="authored" data-by="ai:claude">`model: sonnet`. Tools default to</span> <span data-proof="authored" data-by="ai:claude">`Read, Grep, Glob, Bash`; workflow agents that may write files get the full</span> <span data-proof="authored" data-by="ai:claude">`Read, Edit, Write, Grep, Glob, Bash`</span> <span data-proof="authored" data-by="ai:claude">set.</span>

* **<span data-proof="authored" data-by="ai:claude">Skill frontmatter updated to V3 conventions.</span>** <span data-proof="authored" data-by="ai:claude">Fields:</span> <span data-proof="authored" data-by="ai:claude">`name`,</span> <span data-proof="authored" data-by="ai:claude">`description`,</span> <span data-proof="authored" data-by="ai:claude">`argument-hint`. Skill descriptions enumerate Salesforce-flavored auto-routing trigger phrases.</span>

***

### <span data-proof="authored" data-by="ai:claude">Added</span>

* <span data-proof="authored" data-by="ai:claude">`.cursor-plugin/plugin.json`</span> <span data-proof="authored" data-by="ai:claude">— Cursor manifest for native install in Cursor IDE.</span>

* <span data-proof="authored" data-by="ai:claude">`.codex-plugin/plugin.json`</span> <span data-proof="authored" data-by="ai:claude">— Codex manifest with</span> <span data-proof="authored" data-by="ai:claude">`skills`</span> <span data-proof="authored" data-by="ai:claude">path and</span> <span data-proof="authored" data-by="ai:claude">`interface`</span> <span data-proof="authored" data-by="ai:claude">metadata for native Codex install.</span>

* <span data-proof="authored" data-by="ai:claude">`agents/index.md`</span> <span data-proof="authored" data-by="ai:claude">— V3 flat-layout routing index (rewritten).</span>

* <br />

* <span data-proof="authored" data-by="ai:claude">This</span> <span data-proof="authored" data-by="ai:claude">`CHANGELOG.md`</span> <span data-proof="authored" data-by="ai:claude">file.</span>

### <span data-proof="authored" data-by="ai:claude">Changed</span>

* <span data-proof="authored" data-by="ai:claude">`.claude-plugin/plugin.json`</span> <span data-proof="authored" data-by="ai:claude">version:</span> <span data-proof="authored" data-by="ai:claude">`2.2.0`</span> <span data-proof="authored" data-by="ai:claude">→</span> <span data-proof="authored" data-by="ai:claude">`3.0.0-alpha.1`. Description and keywords updated for multi-platform / skills-first.</span>

* <span data-proof="authored" data-by="ai:claude">`.claude-plugin/marketplace.json`</span> <span data-proof="authored" data-by="ai:claude">catalog and entry version bumped to</span> <span data-proof="authored" data-by="ai:claude">`3.0.0-alpha.1`.</span>

* <span data-proof="authored" data-by="ai:claude">`CLAUDE.md`</span> <span data-proof="authored" data-by="ai:claude">rewritten for V3 architecture. The "Hosted MCP Key Gotchas" section (8 items) and "Protected Artifacts" rules are preserved verbatim.</span>

* <span data-proof="authored" data-by="ai:claude">`README.md`</span> <span data-proof="authored" data-by="ai:claude">updated: BREAKING migration banner, component counts (35 → 59 agents, 23 → 45 skills), workflow diagram clarified that entry points are skills.</span>

### <span data-proof="authored" data-by="ai:claude">Removed</span>

* <span data-proof="authored" data-by="ai:claude">The</span> <span data-proof="authored" data-by="ai:claude">`commands/`</span> <span data-proof="authored" data-by="ai:claude">directory and its 7 files (`sf-brainstorm.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-plan.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-deepen.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-work.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-review.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-compound.md`,</span> <span data-proof="authored" data-by="ai:claude">`sf-lfg.md`). The bodies were preserved in their new skill homes.</span>

* <span data-proof="authored" data-by="ai:claude">The 7 agent category subdirectories (`agents/{apex,architecture,automation,integration,lwc,research,workflow}/`). All agent files were preserved via</span> <span data-proof="authored" data-by="ai:claude">`git mv`</span> <span data-proof="authored" data-by="ai:claude">so blame and history follow.</span>

* <span data-proof="authored" data-by="ai:claude">`scope`</span> <span data-proof="authored" data-by="ai:claude">field from all agent frontmatter (V3 retired this field).</span>

### <span data-proof="authored" data-by="ai:claude">Migration Guide for v2.x Users</span>

<span data-proof="authored" data-by="ai:claude">If you have scripts, docs, or muscle memory tied to v2.x, here's what changes:</span>

| <span data-proof="authored" data-by="ai:claude">v2.x</span>                                                                                                                                                         | <span data-proof="authored" data-by="ai:claude">v3.x</span>                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <span data-proof="authored" data-by="ai:claude">`/sf-plan`</span> <span data-proof="authored" data-by="ai:claude">(command, in</span> <span data-proof="authored" data-by="ai:claude">`commands/sf-plan.md`)</span> | <span data-proof="authored" data-by="ai:claude">`/sf-plan`</span> <span data-proof="authored" data-by="ai:claude">(skill, in</span> <span data-proof="authored" data-by="ai:claude">`skills/sf-plan/SKILL.md`)</span>         |
| <span data-proof="authored" data-by="ai:claude">`agents/apex/apex-trigger-architect.md`</span>                                                                                                                      | <span data-proof="authored" data-by="ai:claude">`agents/sf-apex-trigger-architect.agent.md`</span>                                                                                                                            |
| <span data-proof="authored" data-by="ai:claude">`agents/research/sf-learnings-researcher.md`</span>                                                                                                                 | <span data-proof="authored" data-by="ai:claude">`agents/sf-learnings-researcher.agent.md`</span>                                                                                                                              |
| <span data-proof="authored" data-by="ai:claude">`agents/workflow/sf-spec-flow-analyzer.md`</span>                                                                                                                   | <span data-proof="authored" data-by="ai:claude">`agents/sf-spec-flow-analyzer.agent.md`</span>                                                                                                                                |
| <span data-proof="authored" data-by="ai:claude">Agent frontmatter</span> <span data-proof="authored" data-by="ai:claude">`scope: APEX_ONLY`</span>                                                                  | <span data-proof="authored" data-by="ai:claude">(removed; topical grouping is in</span> <span data-proof="authored" data-by="ai:claude">`agents/index.md`</span> <span data-proof="authored" data-by="ai:claude">only)</span> |
| <span data-proof="authored" data-by="ai:claude">Single-target Claude Code install</span>                                                                                                                            | <span data-proof="authored" data-by="ai:claude">Multi-target install (Claude Code, Cursor, Codex)</span>                                                                                                                      |

**<span data-proof="authored" data-by="ai:claude">For most users</span>**<span data-proof="authored" data-by="ai:claude">: re-install the plugin (`/plugin update sf-compound-engineering`). Slash invocations (`/sf-plan`,</span> <span data-proof="authored" data-by="ai:claude">`/sf-debug`,</span> <span data-proof="authored" data-by="ai:claude">`/sf-review`) work identically. Custom scripts that hard-coded paths under</span> <span data-proof="authored" data-by="ai:claude">`commands/`</span> <span data-proof="authored" data-by="ai:claude">or</span> <span data-proof="authored" data-by="ai:claude">`agents/<category>/`</span> <span data-proof="authored" data-by="ai:claude">need updating — see the table above.</span>

## <span data-proof="authored" data-by="ai:claude">[2.2.0] and earlier</span>
