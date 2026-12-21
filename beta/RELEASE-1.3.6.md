# Agent Runtime / WhiteBox · **1.3.6 (beta)**

> 中文: [RELEASE-1.3.6.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.zh-CN.md) · 日本語: [RELEASE-1.3.6.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.ja.md)

> Downloads: release page → Assets.

**Protocol v134: skill registry injected one entry at a time · prefetch repaired (L2/L3 ids expand to L4) · SHIFT+TAB skill registry list with per-row colors · focus reset fix.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.6-macos-arm64.tar.gz | macOS arm64 | c2a89cd5d54cd6505d0fdf7b5ffc8a113e6cd97a1087f842a3496d8db316857b |
| deploy-manager-1.3.6-winx64.tar.gz | Windows x64 | 1a50425e29d8b969fb64ae6eed513196b419879342098eafe29ffc4924b3fe69 |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.5 (merged 1.3.5.01 ~ 1.3.5.04)

### 1) Top band no longer shows the previous session's numbers after reset

- `/reset` and `/start` now clear the "last sent composition" cache (`SentContext`).
- Before this process sends its first turn, the stack regions, the context total and the cache-hit rate all show `-` instead of falling back to a preview estimate.
- New trilingual string `ContextTotalNone`.

### 2) Skill registry injected one entry at a time (protocol v133)

- At session start, every entry in `runtime-skill-knowledge.md` is injected as one hint line: `[技能] <id> · <name> — 何时读：<when_to_use> · 地址：<entrypoint>`.
- **A skill's description enters the context once per session**; the runtime remembers the injected ids and only adds new (or unseen) entries at the end of later turns. Cleared on reset / start.
- All 11 skills got a `when_to_use` line; new shared parser `AgentRuntime.Core/Skill/SkillRegistry.cs`.
- New config field `local_copy_note`: only SecureLink / RemoteToolFace run from a `-local` copy (D-0080).

### 3) SHIFT+TAB context view: skill registry list and colors

- The skill section is now a **skill registry list** — one row per skill: `序号. id · name — when_to_use · address · state`.
- Three states: `名录已装载` (description injected) / `已全量装载` (the SKILL.md was actually read) / `尚未装载`.
- Colors: state in a grey bracket (like `think N tok`), knowledge ids in the intent color (`[[attentionstrong]]`), trailing bracket (timestamp) grey (`[[dim]]`).

### 4) Protocol v134: the prefetch mechanism actually starts

- Clause 5 now says: write a `[PREFETCH]` block when a task starts — **L4 ids are the most precise, but an L2/L3 id works too** (the runtime expands it to its L4 children).
- Selection accepts L2/L3 ids and expands them along the knowledge tree to L4.
- If a task has not prefetched yet, the runtime appends one hint per task telling the model how.
- Why: there were zero `[PREFETCH]` and zero `[KN]` events in the streams — the entrance never fired. L4 ids are not in the resident prefix (drill-down stops at L2), so the model could not write them. Weights (1668 L4 entries, all default 3, floor 1) were never the problem.

### 5) Prefetch hit rule relaxed

- After a prefetch, a turn counts as a **hit** when the reply names the id **or mentions that entry's title** (e.g. "坑 455", extracted from the installed body's first line).
- Neither ⇒ still a miss. Two regression tests added.

### 6) Focus reset fix

- `SessionLifecycle.ClearFocus` no longer sets `Focus.Cleared = true` permanently (only `/start` used to clear it).
- So after `/reset`, continuing without `/start` keeps the focus working; regression test added.