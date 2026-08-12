# Prompt for opencode: Upgrade `ai-system` to v3

> Paste everything below into your opencode session. It's self-contained: it tells the agent what exists today, what's missing, and exactly what to build. Source repo: `Sotonye0808/ai-system-template`, kit at `ai-system-kit/ai-system/`. Read the full current kit before changing anything — this document assumes the v2 structure (protocols/, agents/, commands/, standards/, planning/, memory/, index/, testing/, checkpoints/, summaries/) as the baseline being extended, not replaced.

---

## 1. Why v3

v2 solved vendor lock-in, context tiering, the quality gate, and interruption-safety. Six gaps remain:

1. **No skills layer.** Everything is a role (`agents/`) or a pipeline (`commands/`) — there's no unit for "narrow, reusable, on-demand expertise" (e.g. how to write a DESIGN.md, how to audit a dependency for lean-ness, how to scaffold an RBAC-aware page) that can be added or swapped without touching a core role file.
2. **No external tool/resource registry.** The operator keeps finding tools, repos, and references worth adopting, with no place for the system to record what was evaluated, what was adopted, and why — so each session re-litigates or forgets.
3. **No live-preview / browsing capability.** Agents can't verify a deployed preview, screenshot a UI, or check a live URL against the design system — everything is static-file reasoning.
4. **No design-quality reference library or asset viewer.** `design-system.md` is a blank template with no mechanism to populate it from real references, and there's no way to browse existing design assets (HTML mocks, images, PDFs) without those assets leaking into the app's real routes.
5. **`standards/engineering-principles.md` is 10 principles short of the operator's actual standard.** RBAC, ACID awareness, a required universal-component catalog, Tailwind-class discipline, icon discipline, structured integration folders, templated/previewable content, an explicit testing pyramid, and compliance/regulatory awareness are all currently undocumented conventions living only in the operator's head.
6. **No update-propagation story.** When the template repo changes, a project that already bootstrapped from v2 has no path to pull the update other than manual copy-paste. Task-queue and checkpoint updates also aren't compliance-linked — an agent can edit `task-queue.md` without touching `checkpoints/in-progress.md`, silently reintroducing the "half-done work with no trace" problem v2 was built to prevent.

---

## 2. What must NOT change

- Vendor neutrality: no file names a specific AI product, vendor, or model. New skills/tools/commands describe *capabilities* ("a browsing-capable tool," "a design-token extraction skill"), never a specific product, except inside `tools/integrations/*.md` and `tools/registry.md`, whose entire job is to name real, specific products — that's the one place concrete names belong.
- File-based state, no external DB assumption.
- The `Directive: ...` parameterization pattern.
- The 4-tier context-budget model (Tier 1 always-read stays small — additions below are explicitly placed in Tiers 3/4).
- The 9-point quality gate as the enforcement backbone — new principles get added *as gate criteria*, not a parallel enforcement path.
- The existing directory contract — everything below is additive (new top-level folders: `skills/`, `tools/`, `design-references/`) or an edit to an existing file, never a rewrite-from-scratch of a working file.

---

## 3. New subsystem: `skills/`

**Pattern source:** the Agent Skills spec used by `coreyhaines31/marketingskills` — a portable, cross-tool skill format (works with Claude Code, Codex, Cursor, Windsurf, and anything else that reads a `SKILL.md`). Adopt the *structure*, not any of that repo's marketing-domain content.

```
ai-system/skills/
├── README.md                      # catalog: skill name, one-line trigger description, tier
└── <skill-name>/
    ├── SKILL.md                   # what it is, when an agent should self-invoke it, how to apply it
    ├── references/                # deeper material loaded only if SKILL.md isn't enough
    └── evals/                     # optional: concrete before/after or pass/fail cases
```

**Contract for `SKILL.md`:** short frontmatter (`name`, `trigger` — the specific situations that should make an agent reach for this without being told), then body. The `trigger` field is what makes this different from a command: commands are explicitly invoked (`Execute command: x.md`), skills are supposed to be *recognized as relevant* mid-task the way `sync-context.md` is invoked at checkpoints today.

**Initial skill set to create for v3** (each gets its own folder per the contract above):

| Skill | Trigger situation | Grounded in |
|---|---|---|
| `design-token-extraction` | A reference URL/site is supplied and design tokens/patterns need capturing | §6 below, `VoltAgent/awesome-design-md` DESIGN.md convention |
| `lean-debt-audit` | Before marking a task complete, or on explicit request | ponytail's over-engineering review pattern, §9 |
| `rbac-page-scaffold` | A new page/route is being created | New engineering principle §11 |
| `acid-transaction-review` | A change touches multi-step writes to persistent storage | New engineering principle §12 |
| `universal-component-check` | UI work is being planned or reviewed | New engineering principle §13 |
| `integration-wrapper-scaffold` | A new third-party service (storage, cache, email, payments, etc.) is being wired in | New engineering principle §17 |
| `pdf-html-asset-inspection` | An uploaded/linked design or reference asset is a PDF or complex HTML doc that needs structured extraction, not just viewing | §7 below, `firecrawl/pdf-inspector` approach |
| `research` | External information needs gathering (design references, tool evaluation, competitive checks) | §14 below — codifies the discipline this session followed: registry-first, primary sources, explicit verdicts, flag what's inaccessible rather than guess |
| `gh-stack` | **Dormant — create the folder and a stub `SKILL.md` now, populate fully only when a stacked-PR workflow is actually adopted.** Covers stacked/dependent branch management (splitting one large change into a reviewable chain of PRs, restacking after a base-branch merge) | Held for when the use-case arrives, per your request — don't build out full content speculatively (this is §8/YAGNI applied to the skills subsystem itself) |

Each `SKILL.md` should be short enough to sit comfortably in Tier 3 (on-demand) — deeper material goes in that skill's `references/`, not inline.

---

## 4. New subsystem: `tools/` — the external resource registry

This is the direct answer to "report to me every tool I've sent and what you gather, and which are applicable and how."

```
ai-system/tools/
├── registry.md              # master table — one row per evaluated resource, kept terse
└── integrations/
    └── <tool-or-resource>.md   # one doc per ADOPTED resource: what it is, how an agent invokes it, cost/context notes, install-or-reference-only
```

**`registry.md` columns** (one row per resource ever evaluated, oldest first, append-only):

`Resource | Source link | Category | What it does (1 line) | Verdict (adopt / reference-only / reject / needs-human-input) | Why | Action taken`

**New command: `commands/audit-sources.md`.** Takes a `Directive:` containing one or more links/resource names. For each:
1. Attempt to inspect it (clone/fetch if a repo, read if already-known).
2. If unreachable (blocked domain, dead link, requires auth) — record verdict `needs-human-input`, reason = "inaccessible," and say so explicitly rather than guessing at content.
3. Summarize what it actually is, in one line, without inflating relevance.
4. Give a verdict against the current `ai-system` structure — most resources should land on `reference-only` or `reject`; `adopt` is reserved for things that change a file this session.
5. Append the row to `registry.md`. If adopted, create the matching `tools/integrations/<name>.md` and note which skill/command/principle now references it.

This command is meant to be re-run every time the operator drops a batch of links — it's the mechanism, not a one-time report.

**Tool-discovery-first behavior:** extend `protocols/entry-protocol.md` with: before doing something by hand that a registered tool does better (browsing a live preview, extracting PDF text, checking a design reference), consult `tools/registry.md` first.

---

## 5. Browsing / live-preview capability

Extend `agents/tester-qa.md` (don't fork a new agent file unless the role genuinely diverges) with an explicit capability section: when a browsing-capable tool is available in the session (checked via `tools/registry.md` / session tool discovery per §4), the QA role may:
- Open a deployed preview or local dev URL and compare rendered output against `design-system.md` tokens and any pulled `design-references/*/DESIGN.md`.
- Spot-check responsive breakpoints and the required universal components (§13) actually render per spec.
- Flag drift as a normal quality-gate finding, not a separate report.

**New command: `commands/visual-review.md`.** Input: a preview/deployment URL (or local dev server address) via `Directive:`. Runs the browsing check above, reports drift against design tokens, does not modify code — same contract shape as `verify-work.md`.

If no browsing-capable tool is registered yet, this command must degrade gracefully: state that browsing isn't available in this session and fall back to static comparison (reading the component code against `design-system.md`) rather than failing silently.

**Concrete candidate tools for `tools/registry.md`** (evaluated this round, see §13 for the full table): `unclecode/crawl4ai` for the actual browsing/scraping backend (LLM-friendly extraction, not a screenshot-only tool) behind `visual-review.md` and `generate-design-md.md`; `webadderallorg/recordly` for capturing a screen recording as evidence when a visual QA finding needs to be shown, not just described; `excalidraw/excalidraw` as an embeddable diagramming surface for architecture sketches and UI-review annotation (agents can generate `.excalidraw` JSON directly, no manual drawing required); `heygen-com/hyperframes` (HTML → video, agent-oriented) as an optional way to turn a static design mock into a walkthrough video for stakeholder review — mark this one lower priority, it's the newest and least proven fit of the four.

---

## 6. Design-quality reference library

**Pattern source:** `VoltAgent/awesome-design-md` — the `DESIGN.md` convention (a plain-markdown design-token/pattern doc per reference site, sibling to `AGENTS.md`).

- New folder: `ai-system/design-references/<name>/DESIGN.md` — pulled or hand-authored reference docs (e.g., a competitor or inspiration site's extracted design language), each tagged with its source and the date pulled.
- `design-system.md` gets one new subsection: **"Reference Library"** — a short index pointing at `design-references/`, explicit that these are *inputs to be reconciled*, not the project's actual source of truth (the token tables in `design-system.md` remain that, per existing §5 of engineering principles).
- **New command: `commands/generate-design-md.md`.** Given a reference URL (via browsing tool if available) or existing markup, extracts colors/typography/spacing/component patterns into a new `design-references/<name>/DESIGN.md` file using the `design-token-extraction` skill (§3). Never overwrites `design-system.md` directly — a human decides what gets promoted from a reference into the project's actual tokens.
- This is Tier 4 (reference — read only when explicitly relevant), so it never bloats default context.

---

## 7. Design asset viewer (dev-only entry point)

A route/page that lets a human (not routine agent work) browse design assets — HTML mocks, images, PDFs — without those assets touching the app's real route table when deployed.

**Spec:**
- Mounted at a distinct, configurable base path (e.g. `/__design/*`), on its own router/middleware branch, never nested under app routes.
- **Gated:** only mountable when an explicit env flag is set (e.g. `ENABLE_DESIGN_VIEWER=true`), defaulting off, and never enabled in a production build regardless of the flag — document this as a hard rule, not a convention.
- Reads a config manifest (per engineering principle §1 — config-driven) listing which local folders/paths it's allowed to serve; never an open filesystem browser.
- Rendering by type: HTML → sandboxed iframe; images → `<img>`; PDF → render pages, and where text/structure extraction is needed (search, indexing, or converting a PDF spec into markdown for an agent to read), use the classify-then-extract approach from `firecrawl/pdf-inspector` (detect text-based vs. scanned, extract with position awareness, convert to markdown) — implement this as a small internal utility or thin wrapper if a suitable package exists in the project's language, not a hard dependency on that specific Rust crate. This capability is also what the `pdf-html-asset-inspection` skill (§3) calls when an agent (not a human) needs to read a design PDF.
- This whole feature is itself governed by the engineering principles below — it's a page like any other: config-driven, admin-scoped, no hardcoded asset lists in code.
- For the extraction side, evaluate `microsoft/markitdown` alongside `firecrawl/pdf-inspector` — `markitdown` converts a wider format range (PDF, DOCX, PPTX, HTML, images-with-OCR, and more) to Markdown in one tool, which may cover the viewer's needs with a single dependency instead of a PDF-only one. Recommendation: let `pull-template-update`/implementation time decide based on the project's actual stack — Python-heavy projects lean `markitdown`, Rust/WASM-friendly ones lean `pdf-inspector`; document the choice in `memory/project-decisions.md` either way.

---

## 8. `standards/engineering-principles.md` — new principles (§11–§24)

Append these as new numbered sections after the existing §10 (renumber §10 "How This Gets Enforced" to §21 and keep it last, updating its table to reference the new sections). Keep the existing style: short statement, a **the test** or **the rule** line, a code example where it clarifies.

**§11 — RBAC via Universal Pages, Not Page Variants.** Pages/routes are built once. Role determines which components render and how they behave, driven by a role-permission config (extends existing §2 metadata-driven pattern) — never a `PageForAdmin` / `PageForUser` fork of the same route.

**§12 — ACID-Aware Data Operations.** Any multi-step write to persistent storage documents its atomicity guarantee and uses a real transaction (or a documented saga/compensation pattern where a single transaction isn't possible). "It usually works" is not a guarantee — partial-failure behavior must be explicit.

**§13 — Universal Component Catalog (required baseline).** Every project maintains, at minimum, single-source components for: Table, Form/Input set, Empty State, Error State, Toast/Notification, Navbar (responsive-first, with collapsibility and dropdowns for overflow content), Logo (variants for the contexts it actually renders in), and a Theme Toggle (light/dark/**system**, not just light/dark). All consume the design tokens from §5 — none redeclare colors/spacing locally. New one-off UI in these categories is a deliberate, logged exception (per existing §4), not the default.

**§14 — Config-Driven Utility Classes.** If a utility-CSS framework (e.g. Tailwind) is in use, recurring utility combinations are lifted into named global/component classes and referenced, not repeated inline across files — same single-source-of-truth logic as §5, applied to class composition.

**§15 — Icons Over Raw SVG/Emoji.** UI uses an icon library/component system. Inline hand-written SVG and emoji-as-icon are avoided in component code.

**§16 — Iteration Over Hand-Typed Repetition.** Repeated or list-like content (including public-facing pages) is driven by iterating arrays/objects sourced from config, not hand-typed per-item markup — this is §1/§2/§3 applied specifically to "don't type the same block out five times with different text."

**§17 — Structured Integration Folders.** Third-party service integrations (object storage/Cloudinary-style CDNs, Redis/cache, email providers, payments, etc.) live in a consistent shape per integration: client wrapper (isolating the SDK per existing §4), config, and types — not scattered calls to a vendor SDK from wherever it's needed.

**§18 — Templated, Previewable Content.** Content sent or published on a schedule/trigger (transactional and marketing emails at minimum) is stored as a template with an admin-facing preview step before send/publish — never string-built inline at send time.

**§19 — Testing Pyramid Requirement.** Unit, integration, and end-to-end tests are all required, proportionally (many unit, fewer integration, fewest e2e) — not e2e-only or untested-only. `testing/test-plan.md` must show coverage across all three tiers; the quality gate (§25, see below) checks this proportionally, not just "tests exist."

**§20 — Compliance & Regulatory Awareness.** Any change touching user data, public-facing content, or accessibility documents which policies/regulations apply (in `project-context.md`, project-specific — this file stays silent on which regulations by default) and confirms the change doesn't violate them. This is a gate criterion for anything in that category, not a blanket requirement on every change.

**§21 — Inherent Pagination.** Any view rendering a list, table, or feed defaults to paginated (or virtualized/infinite-scroll, where that's the better UX fit) retrieval — never an unbounded fetch-all. Page size is config-driven (§1) with a hardcoded fallback. This is a baseline behavior of the Table/List universal component (§13), not something each screen re-implements.

**Example:**
```python
# Bad: fetch-all, paginate client-side after the fact (or not at all)
users = db.query("SELECT * FROM users")

# Good: paginated at the source, page size from config
page_size = config.get("pagination.default_page_size", fallback=25)
users = db.query("SELECT * FROM users LIMIT %s OFFSET %s", page_size, offset)
```

**§22 — Global Destructive-Action Confirmation & Undo.** Any destructive action (delete, bulk-remove, irreversible state change) routes through a single universal confirmation component (§13 territory — don't let each screen build its own confirm dialog), and where the underlying operation allows it, follows a soft-delete/undo pattern (a timed undo toast, a trash/recovery state) rather than immediate hard deletion. Where true immediate hard deletion is unavoidable (e.g. compliance-mandated erasure), the confirmation step says so explicitly instead of implying it's reversible.

**§23 — Audit Trails.** State-changing actions on anything operationally or compliance-significant (per §20) are logged with actor, timestamp, and a before/after or diff — not just a generic "updated" flag. This is the data layer's contribution to §12 (ACID awareness) and §20 (compliance): a transaction can be atomic and still be unauditable if nothing records who changed what.

**§24 — Agent-Extensible Verification CLI.** Where feasible, the project exposes a CLI (or extends an existing one) that an agent can invoke to observe and verify application behavior end-to-end — checking real state instead of reasoning from code alone — and is permitted to extend that CLI itself when a new kind of verification is needed. This directly strengthens the existing quality-gate criterion #7 (self-verification before handoff, `protocols/quality-gate.md`): "should work" stops being acceptable once there's a CLI capable of proving it does. Document the CLI's commands in `system-architecture.md` so agents know it exists before reaching for a manual check.

---

### Documentation style addendum (extends existing §9)

Write `ai-system` docs — and instruct agents to write generated documentation — in a **simplified, single-meaning-word style**: short sentences, one action per verb, no decorative synonyms or embedded subordinate clauses. This is the same discipline behind aviation's ASD-STE100 (Simplified Technical English) standard, applied here for a different reason: it's also the style that keeps agent-authored docs cheap to re-read every session (ties directly to §12's token-economy goal) and free of the vague, padded phrasing that makes AI-written documentation easy to spot. This is a style constraint on §9, not a new numbered principle — apply it when writing or reviewing any `ai-system` file or generated doc.

---

Then update the enforcement table (old §10, now §25) to route each new principle to whichever role/command already owns that kind of check (Architect for §11/§12/§17, Implementer + `universal-component-check` skill for §13/§14/§15/§16/§21/§22, `verify-work.md` for §19/§24, quality gate directly for §18/§20/§23).

---

## 9. Checkpoint / task-queue compliance enforcement

Problem: an agent can edit `planning/task-queue.md` without touching `checkpoints/in-progress.md`, reintroducing exactly the "silently half-done work" failure v2's checkpoint system was built to prevent.

**Concrete violation already present in the current v2 kit:** `commands/plan-feature.md` appends to `planning/task-queue.md` (its own contract says so) but its Execution steps never touch `checkpoints/` or `session-log.md` at all. Fix this specifically, and use it as the model case for the rule below — planning-only work doesn't need a full `in-progress.md` checkpoint (nothing risky/interruptible is happening), but a task-queue mutation with zero trace anywhere is still the exact failure mode being guarded against.

**The rule, refined into two tiers so it doesn't overweight lightweight commands:**
- Any command that starts multi-step, interruptible work (execute-feature, dev-cycle, fix-build, refactor-codebase, audit-drift, cloud-session — already do this) must write/update `checkpoints/in-progress.md`.
- Any command that mutates `planning/task-queue.md` **at all**, even planning-only commands that touch nothing else (plan-feature), must append an entry to `checkpoints/session-log.md` recording what changed and why. This is the minimum trace — cheaper than a full checkpoint, but non-optional.

**Edits:**
- `commands/plan-feature.md` — add a final Execution step: *"Append a `checkpoints/session-log.md` entry recording the tasks added to `planning/task-queue.md` this session."* This closes the concrete gap above.
- `commands/sync-context.md` — add a step: *"If this sync was triggered by, or coincides with, a `task-queue.md` mutation, `checkpoints/in-progress.md` must be written/updated in the same pass. A task-queue edit without a checkpoint update (or, for planning-only commands, a session-log entry) is a compliance violation — log it as one in `session-log.md`, don't silently fix and move on."*
- `protocols/verification-rules.md` (or `quality-gate.md`) — add a concrete check: *task-queue mutated this session ⇒ a checkpoint write or session-log entry exists for this session.* Checkable by comparing file-modified markers against `session-log.md` timestamps, not vibes.
- Add a `last-synced` marker to `task-queue.md`'s metadata header convention so `audit-drift.md` can catch a queue that drifted from its checkpoint without a human having to notice manually.

---

## 10. Command chaining — mandatory, not advisory, and audited against the actual v2 kit

Two distinct things were living under one vague heading in the earlier draft of this plan, and they need to be separated:

1. **Advisory guidance for the human** — a command telling the operator what to run next, and why. This stays advisory; the operator decides.
2. **Mandatory chaining between commands** — a command's own contract obligating it to invoke another command before it's allowed to consider itself complete. This is what you're asking to have enforced, and it needs to be a checkable contract term, not prose buried in an "Execution" numbered list that's easy to silently skip.

### 10.1 What already exists (don't rebuild it)

`execute-feature.md` and `dev-cycle.md` **already** mandate `sync-context.md` — mid-work and again at close. That part is fine as written; the gap is that it's phrased as a numbered step rather than a `Contract` guarantee, so nothing currently checks whether it actually ran. Fix: move it into each command's `Contract` table as an explicit guarantee (*"Invokes `sync-context.md` before completion — checkable in `session-log.md`"*), so `verify-work.md`'s pattern-adherence check and `audit-drift.md` can both catch a skipped invocation, not just trust the prose.

### 10.2 What's actually missing — read against the real command files, not assumed

| Command | Current state (as written today) | Gap | Fix |
|---|---|---|---|
| `execute-feature.md` | Chains to `sync-context.md` only | Never chains to `update-ai-system.md`, even when it just did architecture-affecting work (its own Step 1 explicitly detects this) | Add: *if Step 1 found architecture impact, or the originating task-queue entry was tagged `[L]`/`[XL]`, invoke `update-ai-system.md` in Step 5, not just `sync-context.md`* |
| `dev-cycle.md` | Chains to `sync-context.md` only | Never chains to `update-ai-system.md`, even at a sprint boundary | Add: *if completing this task empties `planning/task-queue.md`'s "Current Sprint" table, invoke `update-ai-system.md` — this is the sprint-end deep sync its own overview already describes, just never wired to actually fire* |
| `refactor-codebase.md` | Updates repo-map/dependency-graph/dev-history manually, runs `verify-work.md` | Never invokes `sync-context.md` **or** `update-ai-system.md`, despite being structural-change-by-definition | Add a final step: *always invoke `update-ai-system.md`* — refactors don't need the conditional logic above, they're architecture-affecting every time by the command's own definition |
| `fix-build.md` | Updates `repair-system.md`, `test-results.md`, `session-log.md` directly | Never invokes `sync-context.md` | Add: *if the fix touched more than one file or a `repair-system.md` pattern was added/changed, invoke `sync-context.md` before clearing `in-progress.md`* |
| `plan-feature.md` | Appends to `task-queue.md`, touches nothing else | Covered in §9 above (session-log trace, not a full chain) | See §9 |
| `resume-session.md` | Runs its own drift check inline (Step 2) | Never invokes `sync-context.md` — it re-implements a lighter version of drift-checking instead of reusing the existing command, and on "major drift" it only proposes a plan rather than escalating | Add: *Step 2's drift check IS a `sync-context.md` invocation, not a bespoke re-implementation — call it directly.* Add: *if Step 3 classifies drift as "major," invoke `update-ai-system.md` before proposing a new plan, not after* |
| `cloud-session.md` | Completion step 3 says "Update all docs per standard procedure" | That phrase isn't checkable — it names no command | Replace step 3 with: *invoke `sync-context.md`; additionally invoke `update-ai-system.md` before writing the handoff summary* — unattended sessions get the deep sync unconditionally, every time, since there's no human available later to notice drift and trigger it manually |
| `bootstrap-project.md` | Terminal — first run only | None applicable | No change |
| `verify-work.md`, `audit-drift.md` | Explicitly read-only/diagnostic by contract ("does not modify code" / "does not modify any files") | None — these should stay recommendation-only, chaining an auto-fix into them would violate their own stated contract | No change — keep these as the deliberately-manual escalation points |

### 10.3 Why not "always invoke update-ai-system, every time, unconditionally"

That would satisfy the letter of the request but works against the token/context economy goal from §12 and the framework's own existing design — `update-ai-system.md` exists specifically as the *heavier* sibling to `sync-context.md`'s lightweight, frequent checks (that split is v2's own design, not something this plan is introducing). Running the full deep sync after every single `dev-cycle.md` task would mean running it many times a day on trivial `[XS]`/`[S]` tasks, which is exactly the unnecessary-token-burn pattern the operator asked this system to avoid. The conditions above (architecture impact, sprint boundary, structural-by-definition commands, major drift, unattended sessions) are the set of triggers where skipping the deep sync is actually risky — everything else stays on `sync-context.md`. If this is too conservative for your taste, the simplest override is dropping the conditionals and making it unconditional on the four commands you named — flag that preference to opencode via a `Directive:` if so, since it's a one-line change to each fix above.

### 10.4 Enforcement — this must be checkable, not just written down

- Add a **"Chains to"** row to every command's `Contract` table (alongside `Guarantees`/`Does NOT`), naming the mandatory downstream command(s) and trigger condition.
- `protocols/verification-rules.md` gets a new check: *for a command whose contract names a mandatory chain, does `session-log.md` show the chained command's entry immediately following this command's own entry?* This is mechanically checkable — no judgment call needed, just log-order.
- `audit-drift.md` gets a new discrepancy category, **"Chain compliance drift"**, alongside its existing five checks — a command ran (per `session-log.md`) without its mandated chain target appearing afterward.
- This enforcement mechanism is written once (in `verification-rules.md` and `audit-drift.md`), then applies uniformly to every command's `Contract` table — new v3 commands (`audit-sources.md`, `visual-review.md`, `generate-design-md.md`, `pull-template-update.md`) must declare their own `Chains to` row using the same convention when they're built, not get a pass because they're new.

### 10.5 The advisory layer stays, separately

Extend `protocols/entry-protocol.md` with the closing-turn requirement from the earlier draft of this plan: state (a) what ran, (b) which gate/compliance checks fired and their result — **including mandatory chains, so a human can see they happened, not just trust it** — (c) the recommended next command/skill/tool when the choice is genuinely the human's to make, and why, (d) if a human decision is required, name exactly what's being asked. This is unchanged from before, just now clearly scoped as the *advisory* half of the picture, not the *enforcement* half.

---

## 11. Template versioning & downstream update propagation

Be honest about feasibility: this is a template *repository*, not a package registry with subscriber tracking — there's no built-in way to push changes to projects that already bootstrapped from an earlier version. The realistic mechanism is **pull-based**, initiated by each project:

- Add root `VERSION` (semver) and `CHANGELOG.md` to the template repo.
- New command: `commands/pull-template-update.md`. Compares the installed kit's recorded version (store it in `ai-context.md`'s metadata at bootstrap time) against the upstream template's `VERSION`. If newer, fetches the changed files, diffs them against the local copy, and proposes a merge — it must never silently overwrite a file that diverges from the version it was bootstrapped from (check `memory/project-decisions.md` for logged local customizations first). Produces a human-reviewable diff, doesn't auto-apply.
- Update `commands/bootstrap-project.md` to record the installed version at bootstrap time so this comparison is possible later.
- **Stretch goal, not core v3:** if broader distribution beyond "clone the template repo" is wanted later, package the kit for versioned install (npm/GitHub Releases) the way `DietrichGebert/ponytail` does — that repo's multi-manifest pattern (`AGENTS.md` + tool-specific manifests like `opencode.json`/`plugin.yaml` alongside it) is also a reasonable model for an *optional*, clearly-labeled `integrations/opencode/` adapter that maps `ai-system` commands to opencode-specific slash-commands without breaking vendor neutrality of the core kit. Don't build this in v3 unless time allows — flag it in `planning/task-queue.md` backlog instead.

---

## 12. Token/context economy — where everything above lives in the tiering model

Nothing in this plan is allowed to grow Tier 1. Placement:

- **Tier 1 (always-read):** one new line each in `ai-context.md` pointing at `skills/README.md` and `tools/registry.md` existing — not their content.
- **Tier 3 (on-demand):** `skills/<name>/SKILL.md` files, `tools/registry.md`, `tools/integrations/*.md`, the new engineering-principles sections (already how that file is tiered today).
- **Tier 4 (explicit reference only):** `skills/*/references/`, `design-references/*/DESIGN.md`, `registry.md` row history beyond the most recent entries.
- `registry.md` rows must stay one line each — anything longer belongs in that resource's `tools/integrations/*.md` file, referenced, not inlined.

---

## 13. Source audit — resources supplied this round

| Resource | Type | Finding | Verdict | Action taken in this plan |
|---|---|---|---|---|
| `coreyhaines31/marketingskills` | GitHub repo | Marketing-domain agent skills using the Agent Skills spec (`SKILL.md` + `references/` + `evals/` + `tools/integrations/*.md`) — the *structure* is domain-agnostic and well-designed | **Adopt (structure only)** | Basis for the entire `skills/` subsystem (§3) and `tools/registry.md` shape (§4) |
| `firecrawl/pdf-inspector` | GitHub repo | Rust lib: classifies PDFs (text/scanned/mixed), extracts position-aware text, converts to Markdown, without OCR; has Python/Node/WASM bindings | **Adopt (approach, not the crate itself unless the project's stack fits)** | Basis for PDF handling in the design-asset viewer (§7) and the `pdf-html-asset-inspection` skill (§3) |
| `microsoft/ai-agents-for-beginners` | GitHub repo (course) | 18-module curriculum: tool use, agentic design patterns, agentic RAG, trustworthy agents, planning/design, multi-agent, metacognition, production deployment, agentic protocols, context engineering, agent memory, browser-use, securing AI agents | **Reference-only** | Informed §5 (browsing capability), §10 (metacognitive "what's next" closing statement), and §20 (securing/compliance awareness) conceptually — no content copied, it's a learning reference, not a drop-in artifact |
| `VoltAgent/awesome-design-md` | GitHub repo | 73 curated `DESIGN.md` files (Stitch/Google convention) extracted from real sites (Shopify, Tesla, Zapier, Intercom, etc.) — plain-markdown design tokens/patterns for agent consumption | **Adopt (convention)** | Basis for `design-references/` and `generate-design-md.md` (§6) |
| `DietrichGebert/ponytail` | GitHub repo | Anti-over-engineering agent layer: a decision ladder (YAGNI → reuse → stdlib → native → dependency → one-line), a `ponytail:` inline debt-comment convention harvested into a ledger, review/audit/debt/gain commands, and a multi-manifest cross-tool distribution pattern (`AGENTS.md` + `opencode.json` + `plugin.yaml` etc.) | **Adopt (patterns)** | Basis for the `lean-debt-audit` skill (§3) and the stretch-goal opencode adapter note (§11); its decision ladder reinforces existing engineering principle §8 (Lean/YAGNI) — no need to duplicate, just cross-reference |
| `http://simplifyingai.co/` | Website | **Inaccessible from this session** — not on the allowed network list | **needs-human-input** | Not evaluated. Paste the relevant content/screenshot if you want it assessed. |
| 8 × `x.com` status links (unicodef1wn, chddaniel, divyansht91162 ×3, dcoderio, mehulmpt, bensenescu, precisox, akintola_steve) | Social posts | **Resolved** — their content was supplied as the resource batch evaluated in the rows below (the free-for-dev / public-apis / awesome-* / agent-framework / visual-tool links, plus the ASD-STE100 and CLI-self-improve tips) | **Evaluated — see rows below** | No further action needed on the links themselves |
| `ripienaar/free-for-dev` | GitHub repo (list) | Curated free-tier SaaS/PaaS/IaaS list for infra needs | **Reference-only** | Point to it from `tools/registry.md` as a sourcing pool for future infra decisions — not something to "adopt" itself |
| `public-apis/public-apis` | GitHub repo (list) | Curated public API directory | **Reference-only** | Same treatment — sourcing pool, not an adoption |
| `awesome-selfhosted/awesome-selfhosted` | GitHub repo (list) | Curated self-hostable software alternatives | **Reference-only** | Sourcing pool for when a project needs a self-hosted alternative to a SaaS dependency |
| `hesreallyhim/awesome-claude-code` | GitHub repo (list) | Curated Claude Code skills/agents/workflows/tooling | **Reference-only, high value** | Worth a periodic re-check via `audit-sources.md` for new command/skill ideas — not adopted wholesale since it's tool-specific by nature and `ai-system` stays vendor-neutral |
| `anthropics/skills` | GitHub repo | Anthropic's own reference implementation of the Agent Skills standard (the same standard `agentskills.io` / `marketingskills` follow) | **Adopt (as canonical spec reference)** | This is the authoritative source for the `SKILL.md` contract used in §3 — cite it in `skills/README.md` as the spec reference, above `marketingskills` (which is just one implementation of the same spec) |
| `punkpeye/awesome-mcp-servers` | GitHub repo (list) | Curated MCP server directory | **Adopt (as sourcing pool)** | Direct feed for `tools/registry.md` when a capability gap (browsing, filesystem, issue-tracker) needs a real MCP server candidate — reference it explicitly in §4's tool-discovery step |
| `Shubhamsaboo/awesome-llm-apps` | GitHub repo (list) | 100+ open-source agent/RAG app examples | **Reference-only** | Inspiration pool, not a structural adoption |
| `x1xhlol/system-prompts-and-models-of-ai-tools` | GitHub repo | Collected/leaked system prompts from various commercial AI coding tools | **Reference-only, use with caution** | Useful for competitive awareness of how other tools structure instructions; do not copy proprietary prompt text verbatim into `ai-system` files — provenance and licensing of leaked material is unclear |
| `composio-community/awesome-codex-skills` | GitHub repo (list) | Curated Codex-specific skills | **Reference-only** | Same role as `awesome-claude-code` — periodic idea-sourcing, not a structural adoption |
| `sindresorhus/awesome` | GitHub repo | Root meta-list of curated lists (the "awesome" ecosystem itself) | **Reference-only** | Noted as the parent index the other `awesome-*` lists belong to — no direct action |
| `sybau.md` (814,300+ char anti-AI-slop design doc) | File, no URL supplied | **Not evaluated — no link or file was actually provided**, only a description | **needs-human-input** | Paste the file or a working link and I'll run it through `audit-sources.md` and check it against `design-system.md`/§6 for anything worth extracting |
| `OpenHands/OpenHands` (now "Agent Canvas") | GitHub repo | Self-hosted control center for running coding agents (OpenHands, Claude Code, Codex, Gemini, any ACP-compatible agent) across local/remote/cloud backends | **Reference-only, worth revisiting** | Relevant to `commands/cloud-session.md`'s async/unattended protocol as a possible operator dashboard — not required for v3, flag in backlog rather than build against it now |
| `mem0ai/mem0` | GitHub repo | A dedicated long-term memory layer for AI agents (retrieval-based, not flat files) | **Reference-only, future consideration** | Would be a real architectural change to `memory/` (introduces a DB dependency, conflicting with v2's file-based-state rule from §2) — worth a deliberate future proposal once `memory/` files actually get too large for flat-file skimming, not a v3 change |
| `crewAIInc/crewAI` | GitHub repo | Multi-agent orchestration framework | **Reference-only** | Conceptual overlap with `ai-system`'s role files, but adopting it as a dependency would reintroduce vendor coupling (§2) — reference for patterns only |
| `microsoft/autogen` | GitHub repo | Multi-agent orchestration framework | **Reference-only** | Same reasoning as crewAI |
| `langflow-ai/langflow` | GitHub repo | Visual, node-based builder for AI workflows | **Reference-only** | Answers your "visual tools" ask conceptually, but as a standalone product rather than something `ai-system` embeds — noted as a candidate if you ever want a visual workflow layer on top of `ai-system`'s commands, not part of v3 |
| `assafelovic/gpt-researcher` | GitHub repo | Autonomous research agent | **Reference-only** | Conceptual input to a possible future `research` skill (e.g. for competitive/design research feeding `generate-design-md.md`) — not built in v3 |
| `unclecode/crawl4ai` | GitHub repo | Open-source, LLM-friendly web crawler/scraper | **Adopt (as browsing backend)** | Concrete tool behind §5/§6's browsing capability — see the addition to §5 |
| `openinterpreter/openinterpreter` | GitHub repo | Coding agent tuned to work well on low-cost/small models | **Reference-only** | Reinforces the existing context-tiering philosophy (Tier system already designed for this) — no structural change needed, cited as validation |
| `infiniflow/ragflow` | GitHub repo | RAG engine | **Reference-only, future consideration** | Same bucket as mem0 — a real DB/retrieval dependency, deliberate future call only |
| `microsoft/markitdown` | GitHub repo | Converts PDF/DOCX/PPTX/HTML/images and more to Markdown in one tool | **Adopt (approach, alternative to pdf-inspector)** | Added as the multi-format alternative in §7 |
| `n8n-io/n8n` | GitHub repo | Visual workflow automation platform, 1500+ integrations | **Reference-only** | Candidate for automating things *around* `ai-system` (e.g. triggering `pull-template-update.md` on a schedule, notifying on registry changes) — external to the kit itself, not built in v3 |
| `webadderallorg/recordly` | GitHub repo | Open-source screen recorder/editor for demos and walkthroughs | **Adopt (as evidence-capture tool)** | Added to §5 for visual-QA evidence capture |
| `heygen-com/hyperframes` | GitHub repo | HTML → video rendering, built for agents | **Adopt (lower priority)** | Added to §5 as an optional design-mock-to-walkthrough-video tool |
| `excalidraw/excalidraw` | GitHub repo | Open-source whiteboard/diagramming tool, agent-generatable | **Adopt** | Added to §5 for architecture sketches and UI-review annotation |
| ASD-STE100 (Simplified Technical English standard) | Standard, no repo | 53 rules, ~900 approved words, one meaning per word, one verb per action — aviation-manual-readability standard | **Adopt (as a style rule)** | Added as a documentation-style addendum to §9/§8 |
| CLI self-improve pattern (give the agent a CLI over the app, lets it extend that CLI) | Practice, no repo | Agent verifies end-to-end via a real CLI instead of reasoning from code, and can grow the CLI's coverage itself | **Adopt** | Became new engineering principle §24 |
| `producthunt.com/products/openseo` | Product page | **Inaccessible from this session** — `producthunt.com` is not on the allowed network list | **needs-human-input** | Paste what it does and I'll assess fit |

This table is the seed content for `tools/registry.md` — `commands/audit-sources.md` should write these exact rows in on first run, then continue appending as you feed it more resources going forward, including the ones above once you've supplied their actual content.

---

## 14. Additional suggestions beyond what was supplied

You asked me to look past the supplied list if anything else could genuinely help. Two things worth flagging, kept intentionally small since scope is already large:

1. **Rollback/undo at the deployment level, not just the data level.** §22 covers undo for a user's own destructive actions. Consider also documenting, in `system-architecture.md`, what the project's actual deployment rollback mechanism is (previous-build promotion, DB migration reversibility, feature-flag kill switch) — this is the same "undo" instinct applied one layer up, and `commands/fix-build.md` should know it exists as an escalation option, not just "fix forward." This is a documentation/process addition, not a new principle — flag it in `system-architecture.md`'s template rather than adding a §25.
2. **A `research` skill, lighter than adopting `gpt-researcher` wholesale.** Several of this round's finds (design references, tool registry entries, competitive DESIGN.md pulls) are all "go find and summarize external information" tasks with the same shape. Rather than a dependency, a `skills/research/SKILL.md` that codifies *how* `ai-system` agents should research (check `tools/registry.md` first, prefer primary sources, always produce a one-line verdict, always flag inaccessible sources instead of guessing — exactly the discipline this session followed) turns a one-off pattern into a reusable skill. Add it to the skill set in §3 alongside `design-token-extraction`.

---

## 15. Deliverable format

Same as v2: a real, navigable directory tree — additive edits to existing files plus new files under `skills/`, `tools/`, `design-references/`. Not a mega-document. Keep the existing metadata-header + overview-blurb convention on every new file. Update `README.md`'s directory contract diagram and command table to include the new folders and commands. Produce a `V2_TO_V3_MIGRATION.md` (sibling to the existing `MIGRATION.md`, don't overwrite it) explaining what's new and what an already-bootstrapped v2 project needs to do to adopt v3 (this is also the first real test case for `pull-template-update.md` from §11 — note in the migration doc whether that command exists yet or is still backlog).

---

## 16. Working method for this opencode session

1. Read the full current kit (you have repo access) — don't paraphrase from this document where the actual file content matters more.
2. Propose the new/changed file list with a one-line purpose each, before writing content, so it can be sanity-checked.
3. Build in this order: `tools/registry.md` + `commands/audit-sources.md` first (seed it with §13's table so nothing supplied this round is lost) → `skills/` subsystem → engineering-principles additions (§8) → checkpoint/task-queue compliance edit (§9) → command-chaining edits across the seven existing files listed in §10.2, plus the `Chains to` contract convention and its enforcement in `verification-rules.md`/`audit-drift.md` (§10.4) → design-reference/viewer/browsing features (§5–§7) → advisory closing-turn edit (§10.5) → versioning/update-propagation (§11) → README/migration doc last.
4. Hold this work to the existing quality gate as you go, including the new criteria you're adding — don't finish the pattern-adherence check with principles that didn't exist yet when you started the session.
5. When done, produce a short summary of what was built, what was explicitly deferred to backlog (per §11's stretch goal), and any assumption you had to make that should be logged to `memory/project-decisions.md`.

---

## 17. What comes back for review

When you hand this back, the compliance audit will check: every new file has correct metadata headers; nothing in `skills/` or `tools/` leaked into Tier 1; the registry table matches §13 exactly as a starting point; the RBAC/ACID/universal-component/testing-pyramid/pagination/undo/audit-trail principles read as enforceable rules (not aspirational prose) and are wired into the enforcement table; the checkpoint/task-queue compliance check in §9 is actually mechanically checkable, not just stated; **every command's `Contract` table has a `Chains to` row where §10 specifies one, and `session-log.md`'s entry ordering actually reflects those chains firing — not just the prose steps saying they should**; and the design-asset viewer is genuinely isolated from production routes. Flag anything you're unsure about rather than guessing at what "compliant" means.
