# Agent Runtime / WhiteBox · **1.3.7 (beta)**

> 中文: [RELEASE-1.3.7.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.7/beta/RELEASE-1.3.7.zh-CN.md) · 日本語: [RELEASE-1.3.7.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.7/beta/RELEASE-1.3.7.ja.md)

> Downloads: release page → Assets.

**Protocol v135/v136: skill standard written into the protocol · knowledge gate at the start line · dynamic prefetch quota · remedy weight ladder · skill name in violet · session summary line.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.7-macos-arm64.tar.gz | macOS arm64 | 0d83195d8bcd5333dc1ec4c67f51ac4895083bfde7ef73e69d8e724057c08856 |
| deploy-manager-1.3.7-winx64.tar.gz | Windows x64 | 09505afe56a6bc41fd568fdda15076ccedfcc6d714448e7d8c9b725b2937b1cb |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.6 (1.3.6.01 ~ 1.3.6.07 merged)

### 1) Knowledge gate: no tool call before any knowledge is loaded

- New `KnowledgeGate`: if a task has **not loaded any knowledge** and the reply wants to call a tool, **that tool call does not run** — the turn is bounced back and the bounce lists L2 candidate ids you can copy.
- Each task is checked **separately**: a prefetch action done for the previous task does not count for this one (the check is "did this task perform a prefetch action", not "was a knowledge event appended" — one id is loaded only once per session).
- At most 3 denials per task, then let through (no deadlock). Enabled only when a knowledge index is configured.
- The "not prefetched yet" reminder now carries copyable candidate ids and the current task's quota.

### 2) Dynamic prefetch quota (adjusted by hit rate)

- Per-task prefetch cap (`knowledge/prefetch-quota.xml`, default 100, clamped 10–100).
- After each task: hit rate **< 50%** ⇒ lower one step (×0.75, ceil); **> 75%** ⇒ raise one step (×1.25, ceil); otherwise unchanged; N/A unchanged.

### 3) Remedy weight ladder

- The remedied item itself goes **straight to the ceiling of its layer** (L4 5 / L3 50 / L2 500 / L1 5000).
- Ancestors rise by **half of the remaining gap per level of distance** (d=1 ⌈gap÷2⌉, d=2 ÷4, d=3 ÷8), capped. Repeated remedies converge but never fill ancestors.
- `WeightDelta` carries `Distance`; `weights-pending.xml` writes `dist` (missing = 0).

### 4) Skill name in violet

- New `StyleRole.Skill` = violet `#A78BFA` (256-color 38;5;141; basic 95).
- The auto-annotator colours `skill.xxx.yyy` (≥2 dots) and does not touch `skill.md`-like file names.

### 5) Protocol v135 — skill standard (clause 31)

- WB-compatible skill standard written into the protocol: mandatory `when_to_use` (the only line injected into the stream) and `maintainer` (single owner, everyone else read-only); create / absorb a user-downloaded skill / how to use it; if every loaded skill is incompatible, offer the user one step to convert them to native mode.

### 6) Protocol v136 — prefetch clause strengthened

- The **first act of every task, before any [TOOL] call**, is to write a `[PREFETCH]` block; calling a tool without loaded knowledge is gated and bounced; the quota is adjusted from past hit rates.

### 7) Session summary above the editor

- Two grey fixed lines above the editor, updated with the session: fully loaded skills (with names) · loaded knowledge count · new pitfalls · new decisions. After `/reset` counts go to `-`.

### 8) Deployment manager: seed weights from the existing knowledge base

- `wcm update` on an older deployment that has a knowledge base but no `knowledge/weights.xml` now computes default weights **from that knowledge base's own nodes** (L1 3000 / L2 300 / L3 30 / L4 3). Existing weights are never overwritten.

### 9) Read-receipt fix and other fixes

- `ContextView.ReadPathOf` now recognises both read-receipt shapes (whole file `read path: …` and ranged `read limit: N` + `path: …`), so a skill whose SKILL.md was read in segments shows as fully loaded.
- Repo-root lookup no longer hardcodes "five levels up" (changed to walk up to `AgentRuntime.slnx`), so tests survive a relocated artifacts path.
- Pitfalls-derived files kept in sync.

### Verification

- Unit tests: **1612 passed / 0 failed**.
- TUI2 `--selftest`: 151 assertions pass.
- Both packages re-published from the same source and byte-compared (`release-check` PASS).
