# Changelog

Semantic versioning. Each release lists changes for projects bootstrapped from an earlier template version.

## [4.2.1] - Runner browser awareness

The MCP environment report now exposes Playwright MCP only through `AI_SYSTEM_BROWSER_MCP`. The browser field is unavailable with the variable unset. When UI files changed and the browser is available, the report directs the agent to run the UI quality gate in live mode on localhost. The UI protocol and tool registry document runner-started Playwright MCP. Version metadata is 4.2.1.

## [4.2.0] - Design flow integration

Ten third-party design resources were reviewed, distilled in our own words, and released as an optional `design` pack plus a source index. A new always-present UI quality gate protocol makes interface checks a first-class part of the quality gate. No command is renumbered. No quality criterion is added. A 4.1.0 project still passes `check_system_health`.

**Design sources (new)**
- `tools/integrations/design-sources.md` + `design-sources.json` (new) - the ten pinned repositories with commit SHA, license, copyright line, what we use, what we skipped, and the install command for the full source. `design-sources.json` is the provenance map the MCP search resolves against.
- `tools/registry.md` - one row per source: eight `adopt (distilled)` and two `reference-only`.

**Optional pack `skills/packs/design/` (new, pack 12)**
- `ui-quality-gates` - Floor (never ships), Reflex (waivable on the record, three waivers become a house style), Finish (reported, never blocking), Ledger (note only), with a static fallback when no browser exists.
- `interface-review` - six domains (accessibility, layout, writing, typography, color, motion) with exact values, a severity ladder, a 15-finding cap, escalation triggers, and a fix ladder.
- `design-md-synthesis` - write a `DESIGN.md` in the classic or the Stitch-compatible format; extraction from a live site is allowed only for the user's own sites or with permission.
- `diagram-authoring` - 9-node/12-arrow budget, six connector rules, 4px grid, accessible SVG contract, and rules for architecture, ER, sequence, and PR explainer diagrams.
- `landing-and-slides` - page-kind budgets, honesty bans, motion continuity, and fixed-stage deck rules (optional, low priority).
- `data/` - six small JSON files (thresholds, motion, typography, layout, charts, palettes) plus `topics.json`. Every record carries provenance back to the source index. `ATTRIBUTION.md` carries license texts, copyright lines, the archify NOTICE, and the changed notes for both Apache-2.0 sources.

**DESIGN.md convention**
- `design-references/TEMPLATE/DESIGN.md` - keeps every classic section, adds a Formats block, a section mapping table, and a complete Stitch-format body (frontmatter plus six numbered headings). The `format:` metadata key declares which one is used.
- `skills/design-token-extraction/references/design-md-convention.md` - same mapping table and the rule that either format is valid.
- `commands/generate-design-md.md` - accepts a `format:` part (`classic` default, `stitch`); step 3 and the stop checklist check the declared format. No step renumbered.

**UI quality gate (new protocol)**
- `protocols/ui-quality-gate.md` (new) - when the gate applies (CSS, HTML, TSX-like paths), two modes (live with a browser, static fallback), the four status words, and five static check areas: contrast math, token use, focus order in markup, reduced motion, responsive rules. No third-party names.
- Linked without renumbering: `protocols/quality-gate.md` criterion 9, `commands/verify-work.md` steps 1 and 3, `commands/plan-feature.md` step 3.
- Agent duties added: `agents/planner.md` (breakpoints, accessibility targets, gate mode), `agents/implementer.md` (build to tokens, run static checks before handoff), `agents/reviewer.md` (run the gate, cite `file:line` and the exact value), `agents/tester-qa.md` (cover contrast, focus order, reduced motion, breakpoints).

**MCP server (4.2.0)**
- `get_design_guidance` (new tool) - returns the reference files for a design topic from `topics.json`; unknown topic returns the topic list; missing pack returns `available: false`.
- `search_design_data` (new tool) - searches the six data files by kind and query, with provenance (repo, pinned SHA, license, source path) on every match.
- `detect_environment` - adds a `ui` flag and `uiFiles` list for changed CSS/HTML/TSX-like paths, plus a note pointing at the UI gate protocol.
- `check_system_health` - warns when the v4.2.0 files are missing. Warnings only, so a 4.1.0 project still passes.
- 3 new tests (18 in total).

**Upgrade**
Run `Execute command: pull-template-update.md`. New files are added (protocol, source index, pack). Existing files that you edited need a normal merge. The pack is optional: a project without it keeps working, and both design tools answer `available: false`.

## [4.1.0] - Environment readiness and writing standard

Agents sometimes ended a task with "I could not run the build or tests because packages were not installed", even when the change was large. This release makes the framework fix that instead of accept it, and it adds a written style standard. No command is renumbered. No project-owned data changes.

**Environment readiness (new)**
- `protocols/environment-readiness.md` (new) - how to pick a change tier (0 to 3), restore packages from the lockfile, recover from install failures, run gates from cheap to expensive, and report each gate as `passed`, `failed`, `not-applicable (reason)`, or `blocked (cause, attempts)`. Restoring packages from a lockfile is stated clearly as NOT a dependency change. It works in headless sessions and does not need a human.
- `testing/qa-profile.md` (new) - project facts for checks (restore command, gate commands, needed secrets or services). Agents read it first and write back what they learn.
- Wired into existing steps, with no renumbering: `cloud-session.md` (contract, inputs, steps 2, 3, 4, checklist), `execute-feature.md`, `dev-cycle.md`, `fix-build.md`, `verify-work.md`, `plan-feature.md`, `agents/planner.md` (QA plan, concrete requests), `agents/tester-qa.md`, `agents/implementer.md`, `protocols/quality-gate.md` (criterion 7: missing packages are not a reason to skip), `protocols/entry-protocol.md`, `protocols/context-tiering.md`, `protocols/small-model-profile.md` (same 40 lines), `checkpoints/in-progress.md` (environment readiness line).

**Writing standard (new)**
- `standards/writing-standard.md` (new) - ASD-STE100 style rules and a ban on em dashes, for framework docs and for generated text (summaries, logs, pull request text, commit messages).
- `quality-gate.md` criterion 9 and `audit-drift.md` step 3 check it.
- All 529 em dashes in the framework's markdown were replaced mechanically with a spaced hyphen. Sentences were NOT rewritten. Fix long sentences when you edit a file (see the checker below).

**MCP server (4.1.0)**
- `detect_environment` (new tool) - read-only facts: headless or not, stacks (Node with npm, pnpm, yarn, bun; Python; Java; .NET; PHP; Go; Rust), restore command from the lockfile, whether packages are installed, gate commands, the change tier, and a suggested plan.
- `check_writing_standard` (new tool) - em dashes (must be zero), sentence length, complex words. Heuristic. It cannot check the full ASD-STE100 dictionary.
- `check_system_health` - warns when the v4.1 files are missing and when em dashes are present. Warnings only, so a 4.0.x project still passes.
- 7 new tests (15 in total).

**Upgrade**
Run `Execute command: pull-template-update.md`. New files are added. Existing files that you edited need a normal merge. Fill `testing/qa-profile.md` for your project, or let the first agent session detect and write it.

## [4.0.1] - Adapter and MCP portability patch

Adds the Cline and Kilo adapters from the December 2026 headless-runner work, updates Antigravity to the verified SDK path, and lets the MCP server read projects that use the dotted `.ai-system/` and `.ai-context.md` layout. No command semantics or project-owned data change.

**Adapters & documentation**
- `integrations/adapters/cline.md` (new) - bring-your-own-key Cline CLI/VS Code setup, fallback order, and MCP injection.
- `integrations/adapters/kilo.md` (new) - Kilo CLI (opencode fork) setup, config, and MCP injection.
- `integrations/adapters/antigravity.md` - verified against `google-antigravity` 0.1.24; documents the headless GitHub-comment runner and the rules for any headless run.
- `integrations/adapters/opencode.md` - documents interrupted-run recovery (WIP branch, draft PR, checkpoint note) and cross-tool fallbacks.
- `integrations/adapters/mcp.md` - documents CI injection for opencode, Antigravity, Cline, and Kilo runners.

**MCP server**
- `mcp-server/lib/kit.js` - resolves either `ai-system/` or `.ai-system/`, and either `ai-context.md` or `.ai-context.md`.
- `mcp-server/test/mcp-server.test.js` - regression test for the dotted project layout.
- Version metadata aligned to `4.0.1` in `VERSION`, `mcp-server/package.json`, and the server fallback.

**Upgrade**
Run `Execute command: pull-template-update.md`. The change is additive except for the adapter docs and the MCP path resolver, so a normal diff-based merge is enough.

## [4.0.0] - v4 upgrade (includes v3.1 Program Hub & Adapters)

Hardens protocol obedience for small/fast models, introduces index-first navigation, seeds `repair-seeds/` from real production incidents across multiple projects, adds 11 optional stack packs, integrates the cross-project Program Hub and tool adapters, and exposes the kit as an MCP server.

**Obedience hardening**
- `checkpoints/in-progress.md` - added `## Preflight Receipt` (command, tier files loaded, files read with first heading); checked by `audit-drift.md`.
- All 17 `commands/*.md` - rewritten with atomic numbered steps, explicit `Done when:` lines, `chain:` ledger logging in `checkpoints/session-log.md`, and `## Before You Stop` checklists.
- `protocols/small-model-profile.md` - compact <=40-line profile for tight context windows and lightweight models.
- `protocols/verification-rules.md` - mechanically verifies `chain:` ledger lines, preflight receipts, index staleness, and pointer-only adapter shims.
- `evals/` - per-command bad/good transcript evaluation cases for all 17 commands.

**Index-first navigation (token economy)**
- `index/repo-map.md` - enforces one-line-per-directory/key-file format.
- `index/file-summaries.md` (new) - 1–3 line source file summaries with exports and `last-changed` dates.
- `index/state.md` (new) - <30-line live state file (phase, active slice, last green test run, blockers).
- `sync-context.md` and `update-ai-system.md` - regenerate indexes and flag stale summaries whose `last-changed` date trails the file's latest git commit.

**Self-repair & org-derived seeds**
- `repair-seeds/` (new) - 12 genericized failure classes seeded from real incidents across `sotonye-dagogo-dev` projects (Along, Crellab, Transact Store / HarvestHub, HICC / CIS, Homewolves, NLD, Bedroom Chapters, Asset Mgmt, Convorchestrate, Portfolio Website, Signature App, HR ID Card Automata, `.github-workflows`), covering PR-against-`main`, workflow aliases/rate-limits, Vercel monorepo & Fluid CPU, Next.js RSC/hydration, Postgres poolers, ORM drift, auth/volatile tokens, payment/webhook idempotency, provider timeouts, CSS/dark mode tokens, test/CI traps, and Angular SSR.
- `repair-system.md` - upgraded to link `repair-seeds/` by symptom keyword and summarize universal cross-project patterns.
- `fix-build.md` searches `repair-seeds/` before debugging from scratch; `update-ai-system.md` proposes candidate seeds after fixes (owner approves).

**Optional stack packs (`skills/packs/`)**
- 11 optional add-on packs with `PACK.md` + `SKILL.md` skills: `python-data`, `angular`, `spring-boot`, `laravel`, `dotnet`, `docker-k8s`, `aws`, `github-actions`, `django`, `rag-llm`, `security-owasp`.
- `bootstrap-project.md` asks which packs to install and records `Stack Packs:` in `ai-context.md`.

**Program Hub & Tool Adapters (v3.1 + v4)**
- `program-hub-kit/` - cross-project Program Hub (`roadmap.md`, `skill-gap-matrix.md`, `project-registry.md`, `learning-log.md`, `public-posts.md`, `prds/TEMPLATE.md`, `learning/data-kit.md`).
- `commands/update-program.md` - syncs project state up to the hub (never edits `public-posts.md`); `dev-cycle.md` recommends it when a slice finishes.
- `integrations/adapters/` - pointer-only shims (`AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, `cursor-rules.md`) and adapter docs (`opencode.md`, `antigravity.md`, `claude-code.md`, `github-copilot.md`, `cursor.md`, `mcp.md`), verified pointer-only by `audit-drift.md`.

**MCP Server (`mcp-server/`)**
- Stdio MCP server (`@modelcontextprotocol/sdk`) exposing all `ai-system` docs as resources, all 17 commands as prompts, and tools for orientation, commands, skills/packs, symptom-ranked `search_repair_system`, doc search, evals, and deterministic `check_system_health`.

## [3.0.0] - v3 upgrade

Breaks the pattern of "everything is a role or a command" by adding self-invoking, on-demand expertise units and a record of every external resource the system evaluates.

**New subsystems**
- `skills/` - skill catalog (`SKILL.md` + trigger self-invocation), 9 skills: design-token-extraction, lean-debt-audit, rbac-page-scaffold, acid-transaction-review, universal-component-check, integration-wrapper-scaffold, pdf-html-asset-inspection, research, gh-stack (dormant stub).
- `tools/` - `registry.md` seeded with the full §13 evaluation table (35 rows) plus `tools/integrations/` docs for adopted resources (crawl4ai, markitdown, pdf-inspector, awesome-design-md, marketingskills, anthropics/skills, ponytail, excalidraw, recordly, hyperframes, awesome-mcp-servers, ASD-STE100).
- `design-references/` - reference-design library (`DESIGN.md` convention) + TEMPLATE.

**New commands**
- `audit-sources.md` - evaluate a batch of links; append to `tools/registry.md`.
- `visual-review.md` - live-preview comparison against the design system (browsing capability).
- `generate-design-md.md` - extract a reference's design language into `design-references/<name>/DESIGN.md`.
- `pull-template-update.md` - pull-based template update propagation (diff, never silent overwrite).

**Standards**
- `engineering-principles.md`: new §11–§24 (RBAC-as-config, ACID-awareness, universal component catalog, utility-class discipline, icons, iteration, integration folders, templated/previewable content, testing pyramid, compliance awareness, pagination, destructive-action confirm/undo, audit trails, agent-extensible verification CLI); old §10 enforcement becomes §25; documentation-style addendum (simplified single-meaning-word style).

**Compliance enforcement**
- Checkpoint/task-queue coupling: `plan-feature.md` now always traces task-queue mutations to `session-log.md`; `sync-context.md` flags task-queue-edit-without-trace as a compliance violation; `task-queue.md` gains a `last-synced` marker; `audit-drift.md` checks both.
- Mandatory command chaining: `Chains to` contract row on every command; `execute-feature`/`dev-cycle`/`refactor-codebase`/`fix-build`/`resume-session`/`cloud-session` wired to `update-ai-system.md`/`sync-context.md` at the right triggers; `verification-rules.md` and `audit-drift.md` mechanically check chain order.
- Advisory closing-turn reporting added to `entry-protocol.md`.

**Tiering**
- Tier 1 unchanged in size except two pointer lines. `skills/`, `tools/`, `design-references/` sit in Tiers 3/4.

**Versioning**
- Root `VERSION` + `CHANGELOG.md`; `bootstrap-project.md` records the installed version in `ai-context.md`.

## [2.0.0] - v2 revamp

Zero vendor references, explicit protocols, 12 commands with contracts, interruption-safe checkpoints, 9-point quality gate, freshness metadata, MCP-aware tool-discovery-first, task-complexity tags, supersedes links, auto-regenerable indexes. See `MIGRATION.md` for the v1→v2 path.
