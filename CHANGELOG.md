# Changelog

Semantic versioning. Each release lists changes for projects bootstrapped from an earlier template version.

## [4.0.1] — Adapter and MCP portability patch

Adds the Cline and Kilo adapters from the December 2026 headless-runner work, updates Antigravity to the verified SDK path, and lets the MCP server read projects that use the dotted `.ai-system/` and `.ai-context.md` layout. No command semantics or project-owned data change.

**Adapters & documentation**
- `integrations/adapters/cline.md` (new) — bring-your-own-key Cline CLI/VS Code setup, fallback order, and MCP injection.
- `integrations/adapters/kilo.md` (new) — Kilo CLI (opencode fork) setup, config, and MCP injection.
- `integrations/adapters/antigravity.md` — verified against `google-antigravity` 0.1.24; documents the headless GitHub-comment runner and the rules for any headless run.
- `integrations/adapters/opencode.md` — documents interrupted-run recovery (WIP branch, draft PR, checkpoint note) and cross-tool fallbacks.
- `integrations/adapters/mcp.md` — documents CI injection for opencode, Antigravity, Cline, and Kilo runners.

**MCP server**
- `mcp-server/lib/kit.js` — resolves either `ai-system/` or `.ai-system/`, and either `ai-context.md` or `.ai-context.md`.
- `mcp-server/test/mcp-server.test.js` — regression test for the dotted project layout.
- Version metadata aligned to `4.0.1` in `VERSION`, `mcp-server/package.json`, and the server fallback.

**Upgrade**
Run `Execute command: pull-template-update.md`. The change is additive except for the adapter docs and the MCP path resolver, so a normal diff-based merge is enough.

## [4.0.0] — v4 upgrade (includes v3.1 Program Hub & Adapters)

Hardens protocol obedience for small/fast models, introduces index-first navigation, seeds `repair-seeds/` from real production incidents across multiple projects, adds 11 optional stack packs, integrates the cross-project Program Hub and tool adapters, and exposes the kit as an MCP server.

**Obedience hardening**
- `checkpoints/in-progress.md` — added `## Preflight Receipt` (command, tier files loaded, files read with first heading); checked by `audit-drift.md`.
- All 17 `commands/*.md` — rewritten with atomic numbered steps, explicit `Done when:` lines, `chain:` ledger logging in `checkpoints/session-log.md`, and `## Before You Stop` checklists.
- `protocols/small-model-profile.md` — compact <=40-line profile for tight context windows and lightweight models.
- `protocols/verification-rules.md` — mechanically verifies `chain:` ledger lines, preflight receipts, index staleness, and pointer-only adapter shims.
- `evals/` — per-command bad/good transcript evaluation cases for all 17 commands.

**Index-first navigation (token economy)**
- `index/repo-map.md` — enforces one-line-per-directory/key-file format.
- `index/file-summaries.md` (new) — 1–3 line source file summaries with exports and `last-changed` dates.
- `index/state.md` (new) — <30-line live state file (phase, active slice, last green test run, blockers).
- `sync-context.md` and `update-ai-system.md` — regenerate indexes and flag stale summaries whose `last-changed` date trails the file's latest git commit.

**Self-repair & org-derived seeds**
- `repair-seeds/` (new) — 12 genericized failure classes seeded from real incidents across `sotonye-dagogo-dev` projects (Along, Crellab, Transact Store / HarvestHub, HICC / CIS, Homewolves, NLD, Bedroom Chapters, Asset Mgmt, Convorchestrate, Portfolio Website, Signature App, HR ID Card Automata, `.github-workflows`), covering PR-against-`main`, workflow aliases/rate-limits, Vercel monorepo & Fluid CPU, Next.js RSC/hydration, Postgres poolers, ORM drift, auth/volatile tokens, payment/webhook idempotency, provider timeouts, CSS/dark mode tokens, test/CI traps, and Angular SSR.
- `repair-system.md` — upgraded to link `repair-seeds/` by symptom keyword and summarize universal cross-project patterns.
- `fix-build.md` searches `repair-seeds/` before debugging from scratch; `update-ai-system.md` proposes candidate seeds after fixes (owner approves).

**Optional stack packs (`skills/packs/`)**
- 11 optional add-on packs with `PACK.md` + `SKILL.md` skills: `python-data`, `angular`, `spring-boot`, `laravel`, `dotnet`, `docker-k8s`, `aws`, `github-actions`, `django`, `rag-llm`, `security-owasp`.
- `bootstrap-project.md` asks which packs to install and records `Stack Packs:` in `ai-context.md`.

**Program Hub & Tool Adapters (v3.1 + v4)**
- `program-hub-kit/` — cross-project Program Hub (`roadmap.md`, `skill-gap-matrix.md`, `project-registry.md`, `learning-log.md`, `public-posts.md`, `prds/TEMPLATE.md`, `learning/data-kit.md`).
- `commands/update-program.md` — syncs project state up to the hub (never edits `public-posts.md`); `dev-cycle.md` recommends it when a slice finishes.
- `integrations/adapters/` — pointer-only shims (`AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, `cursor-rules.md`) and adapter docs (`opencode.md`, `antigravity.md`, `claude-code.md`, `github-copilot.md`, `cursor.md`, `mcp.md`), verified pointer-only by `audit-drift.md`.

**MCP Server (`mcp-server/`)**
- Stdio MCP server (`@modelcontextprotocol/sdk`) exposing all `ai-system` docs as resources, all 17 commands as prompts, and tools for orientation, commands, skills/packs, symptom-ranked `search_repair_system`, doc search, evals, and deterministic `check_system_health`.

## [3.0.0] — v3 upgrade

Breaks the pattern of "everything is a role or a command" by adding self-invoking, on-demand expertise units and a record of every external resource the system evaluates.

**New subsystems**
- `skills/` — skill catalog (`SKILL.md` + trigger self-invocation), 9 skills: design-token-extraction, lean-debt-audit, rbac-page-scaffold, acid-transaction-review, universal-component-check, integration-wrapper-scaffold, pdf-html-asset-inspection, research, gh-stack (dormant stub).
- `tools/` — `registry.md` seeded with the full §13 evaluation table (35 rows) plus `tools/integrations/` docs for adopted resources (crawl4ai, markitdown, pdf-inspector, awesome-design-md, marketingskills, anthropics/skills, ponytail, excalidraw, recordly, hyperframes, awesome-mcp-servers, ASD-STE100).
- `design-references/` — reference-design library (`DESIGN.md` convention) + TEMPLATE.

**New commands**
- `audit-sources.md` — evaluate a batch of links; append to `tools/registry.md`.
- `visual-review.md` — live-preview comparison against the design system (browsing capability).
- `generate-design-md.md` — extract a reference's design language into `design-references/<name>/DESIGN.md`.
- `pull-template-update.md` — pull-based template update propagation (diff, never silent overwrite).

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

## [2.0.0] — v2 revamp

Zero vendor references, explicit protocols, 12 commands with contracts, interruption-safe checkpoints, 9-point quality gate, freshness metadata, MCP-aware tool-discovery-first, task-complexity tags, supersedes links, auto-regenerable indexes. See `MIGRATION.md` for the v1→v2 path.
