# Repository Map

> **Metadata**
>
> - last-updated-by: (set on first update)
> - last-verified-against-code: (set after map review)
> - staleness-policy: auto-regenerable by `sync-context.md` / `update-ai-system.md`.

> **Overview:** One line per directory and key file (`path | purpose | owner module`). Agents must search this index and `index/file-summaries.md` before scanning source files.

---

## Map (One Line Per Directory / Key File)

| Path | Purpose | Owner Module |
| --- | --- | --- |
| `ai-context.md` | 30-second orientation, stack, packs, program link | `ai-system` |
| `ai-system/index/state.md` | Current phase, active slice, last green test, blockers (<30 lines) | `ai-system` |
| `ai-system/index/file-summaries.md` | 1–3 line source file summaries with `last-changed` dates | `ai-system` |
| `[src/]` | `[Application source root — set at bootstrap]` | `[core]` |
| `[tests/]` | `[Test suites — set at bootstrap]` | `[qa]` |

---

## Entry Points

| Purpose | File |
| --- | --- |
| App / server entry | `[e.g. src/index.ts]` |
| Config / env validation | `[e.g. src/config/env.ts]` |
