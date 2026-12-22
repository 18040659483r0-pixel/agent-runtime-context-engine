# Agent Runtime / WhiteBox · **1.3.9 (beta)**

> 中文: [RELEASE-1.3.9.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.9/beta/RELEASE-1.3.9.zh-CN.md) · 日本語: [RELEASE-1.3.9.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.9/beta/RELEASE-1.3.9.ja.md)

> Downloads: release page → Assets.

**The decision library becomes a runtime citizen: SHIFT+TAB shows both libraries as trees, decision entries are counted per layer (L1–L4), uncovered gaps live in their own record file, and `/think` is written back to config.xml so a restart keeps the level · protocol v137 (decision library + `[UNCOVERED]`) · a versioned two-library standard spec ships inside the package.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.9-macos-arm64.tar.gz | macOS arm64 | e91d082f2dbf0254a5fd9423f93336f1863b342f968701f20ac847346572c491 |
| deploy-manager-1.3.9-winx64.tar.gz | Windows x64 | dacf1125e0005f833818b3af7a462767efaa82f1aee3f1d7eb0753b30fa3886e |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.8 (1.3.8.01 ~ 1.3.8.14 merged)

### 1) Protocol v137 — clause 32: the decision library at the decision point

- The decision library has the same shape as the knowledge library (L1 → L2 → L3 → L4; read by id, never in bulk).
- Before choosing a branch consult it: if an entry settles the choice, follow it and name the entry on the `[DECISION]` line (`src=L3-xxxx`).
- If nothing settles the branch, do **not** guess: register the gap on its own line —
  `[UNCOVERED] D-PENDING | scene: … | options: A=… / B=… | missing: <layer>` — and ask.

### 2) Two-library standard spec ships with the package (`tools/closeout/library-specs.xml`)

- One versioned list, one entry per library (kind / spec version / WB version range / node pattern / rules). Spec **v1 covers WB 1.3.9 only**; anything earlier shows "unknown" and is not an error.
- The closeout check **"two-library standard spec"** is **block-level**: if the spec is missing or does not match, the closeout reports red and says so — "if left unfixed the WB engine cannot use full functionality (no reference for the old-to-new conversion); experience degrades".
- Packaged with the installer (deployment manager's three lists), so `wcm update` delivers it and `wc rollback` restores it.

### 3) SHIFT+TAB — both libraries as trees

- **Knowledge list**: expands L1 → L2 → L3 → L4 with indentation; a prefetched L4 brings its ancestors (L3, L2) along. Weight numbers after each node are **grey** again.
- **Decision library**: expands L1 → L2 → L3 → L4 as well; a referenced entry brings its ancestors and its descendants down to L4.
- The whole decision block is highlighted in a new **water blue** role, separate from the knowledge library's blue.
- **Uncovered-gap records** (`uncovered-records.xml`): `[UNCOVERED]` lines are stored with an id (`U-0001` …); the block is listed right below the decision library. When the user states a preference and a new decision mentions `U-xxxx`, that record is removed — no repeated asking.

### 4) Counting and `/think`

- "decision entries used" (grey line above the input box, and the same number in the context view) now counts **L1/L2/L3/L4 as-is** — no folding of L4 onto L3.
- `/think` **persists**: it writes `<ReasoningEffort>` to `config.xml` (top level + the active provider entry), so the next start begins at the chosen level; `/think off` removes the element (do not send the field).

### 5) Fix: `[[` inside model-authored text

- A stray `[[dim]]` in a thinking block used to pair with the runtime's own closing marker and grey out everything after it. Model text (thinking / intent / result) is now escaped before it enters the markup (`Markup.EscapeRoleMarkers`, a zero-width split of `[[`) — display unchanged, no more leaking styles.

### 6) Decision tree chain check — reachability by arrows only (1.3.8.01)

- The closeout check on the decision-tree chain had two defects: reachability was computed from "arrows ∪ the reverse `源` field", so an L3 line missing its `→ L4` still passed; and the arrow regex matched only the first id on a line (a line listing 4 ids counted as 1).
- Now reachability follows **arrows only** (the `源` field still takes part in the single-parent / layer-order checks but no longer contributes reachability), and **every** id after an arrow is read.
- Nine missing arrows in the shipped decision library were added; a negative case (deleting the two targets of L2-0002) turns red immediately ("unreachable from L1: 4") and recovers when restored.

### 7) Task report: decision trail and uncovered sections (1.3.8.04)

- `TaskLifecycle` gains `UsedDecisions` (entries cited by the bypass decisions) and `Uncovered` (`[UNCOVERED]` registration lines); the lifecycle aggregator collects both from Decision / Uncovered events.
- The task report now draws two additional sections after "waiting for your decision" — "decision trail (entries used)" and "uncovered gaps (registered)" — only when the data is present; two new tests cover both.

## Verification

- macOS arm64: 1630 tests, 0 failed (run with `xUnit.ParallelizeTestCollections=false`; a few tests are parallel-flaky); TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; deploy-manager suite 22/22 PASS; `release-check` PASS on both packages (packaged binaries byte-identical to a fresh build of this source).
- Windows x64: 1615 passed / 14 skipped / 1 failed — the single failure (`FrozenContentSourceLockTests`) passes when run alone, is untouched since r1596 (2026-12-14) and unrelated to this change; TUI2 `--selftest` PASS on the 1.3.9 build.
