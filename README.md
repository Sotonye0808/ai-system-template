# AI-Assisted Development System (`ai-system`) — v4.0.1

## Overview

A vendor-neutral, model-agnostic framework for AI-assisted software development. Provides structured documentation, command-driven workflows, obedience-hardened protocols, cross-project repair seeds, optional stack packs, and an MCP server so any AI coding tool — CLI, IDE extension, API loop, or autonomous agent — works consistently.

## Philosophy

- **No lock-in.** Roles are functions, not tools. Core `ai-system/` never names a specific AI product, vendor, or model; tool-specific shims live strictly in `integrations/adapters/`.
- **Obedience-hardened.** Preflight receipts, atomic `Done when:` steps, `chain:` ledger lines, `Before You Stop` checklists, a <=40-line `small-model-profile.md`, and per-command `evals/` keep fast/small models on track.
- **Token-economic (index-first).** Agents read `index/state.md` (<30 lines), `index/repo-map.md`, and `index/file-summaries.md` before opening source files.
- **Self-repairing from real incidents.** `repair-seeds/` captures 12 cross-project failure classes from real production, DB, auth, payment, UI, and CI/CD incidents; `fix-build.md` searches seeds before debugging from scratch.
- **Optional stack packs.** 11 add-on packs in `skills/packs/` extend expertise per language/infra without bloating core; with zero packs installed, core works identically.
- **Interruption-safe & closed-loop.** Checkpoint tracking (`in-progress.md`, append-only `session-log.md`) and a 9-point QA gate prevent half-done or unverified handoffs.
- **File-based state + MCP exposable.** Everything lives in plain Markdown in git, and `mcp-server/` exposes the entire kit over stdio MCP.

## Repository Layout

```
ai-system-template/
├── VERSION                         # 4.0.1
├── CHANGELOG.md                    # Release history
├── MIGRATION.md                    # v1 → v2 migration
├── V2_TO_V3_MIGRATION.md           # v2 → v3 migration
├── V3_TO_V4_MIGRATION.md           # v3 → v4 migration
├── ai-system-kit/                  # Copy into each project repo
│   ├── ai-context.md               # 30-second project orientation (root of project)
│   ├── integrations/
│   │   ├── adapters/               # Pointer-only tool shims (AGENTS.md, CLAUDE.md, etc.) + docs
│   │   └── examples/               # Non-normative integration examples
│   └── ai-system/
│       ├── protocols/              # entry-protocol, context-tiering, small-model-profile, quality-gate, escalation, verification
│       ├── agents/                 # Role definitions (Planner, Architect, Implementer, Reviewer, Tester-QA, Historian)
│       ├── commands/               # 17 atomic command pipelines with Contracts, Chains, Done-when & Stop lines
│       ├── evals/                  # Bad/good transcript evals for every command
│       ├── skills/                 # 9 core skills + optional skills/packs/<pack>/ (11 packs)
│       ├── repair-seeds/           # 12 cross-project genericized failure seeds + README index
│       ├── repair-system.md        # Project error knowledge base linking repair-seeds/
│       ├── tools/                  # External resource registry (registry.md + integrations/)
│       ├── standards/              # Engineering principles (§1–§25 + STE style addendum)
│       ├── design-references/      # Tier 4 DESIGN.md library + TEMPLATE
│       ├── index/                  # state.md (<30 lines), repo-map.md, file-summaries.md, dependency-graph.md
│       ├── planning/               # project-plan.md & task-queue.md
│       ├── memory/                 # project-decisions.md, lessons-learned.md, architecture-history.md
│       ├── testing/                # test-plan.md & test-results.md
│       ├── checkpoints/            # in-progress.md (Preflight Receipt) & session-log.md (Chain Ledger)
│       └── summaries/              # dev-history.md
├── program-hub-kit/                # Copy ONCE into a cross-project Program Hub repo
└── mcp-server/                     # Stdio MCP server exposing resources, prompts, tools & health checks
```

## Getting Started

### 1. Add `ai-system` to a Project

1. Copy `ai-system-kit/ai-context.md` and `ai-system-kit/ai-system/` into your project root.
2. Optionally copy the pointer-only adapter shim(s) you use from `ai-system-kit/integrations/adapters/` (`AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, `cursor-rules.md`).
3. Run bootstrap:
   ```
   Execute command: bootstrap-project.md
   Directive: [describe your project — stack, architecture, and desired stack packs]
   ```
4. Run your daily loop or feature pipeline:
   ```
   Execute command: dev-cycle.md
   Execute command: execute-feature.md
   ```

### 2. Expose as an MCP Server

```bash
cd mcp-server
npm install
npm test
node index.js --root /path/to/your-project
```

See [mcp-server/README.md](mcp-server/README.md) and [ai-system-kit/integrations/adapters/mcp.md](ai-system-kit/integrations/adapters/mcp.md) for client configuration examples.

### 3. Optional Cross-Project Program Hub

Copy `program-hub-kit/` **once** into a dedicated hub repository (see [program-hub-kit/README.md](program-hub-kit/README.md)), link it in each project's `ai-context.md`, and run `Execute command: update-program.md` when slices finish.

## Context Tiering

| Tier | Token Budget | Files | When |
| --- | --- | --- | --- |
| 1 — Always Read | ~1.5k | `ai-context.md`, `context-tiering.md`, `quality-gate.md`, `escalation-rules.md` (or `small-model-profile.md`) | Every session |
| 2 — Task Scope | ~3k | `index/state.md`, `task-queue.md`, role file, `system-architecture.md`, `repair-system.md` | When task is known |
| 3 — On Demand | ~5k | `index/repo-map.md`, `index/file-summaries.md`, `repair-seeds/README.md`, `skills/`, `skills/packs/`, `tools/` | When domain is touched |
| 4 — Reference | ~1.5k | `evals/`, `repair-seeds/<file>.md`, `design-references/`, `memory/architecture-history.md`, `session-log.md` | Explicitly needed |

## License

This system is provided as a reference architecture for AI-assisted development. Use, modify, and distribute freely.
