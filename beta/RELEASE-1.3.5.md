# Agent Runtime / WhiteBox · **1.3.5 (beta)**

> 中文: [RELEASE-1.3.5.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.zh-CN.md) · 日本語: [RELEASE-1.3.5.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.ja.md)

> Downloads: release page → Assets.

**Protocol v132: original + custom wording for intent/result · `/original` toggle · think always on, one block per turn · four-layer scaled knowledge weights synced along the full ancestor chain · drill-down pointers restored.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.5-macos-arm64.tar.gz | macOS arm64 | df816951a4e711a4df54e4575dec812da36fe1aca2925d62ad09fb7eb9dd1038 |
| deploy-manager-1.3.5-winx64.tar.gz | Windows x64 | 314c5000124e1e14929ff4e35f9a264843b9291e1ade50bdab1d943d83836bac |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.4

### 1) Intent / result split into original and custom layers (protocol v132)

- Protocol clauses 21/22 now ask for two intent lines — `[PLAN-RAW]` (the model's own words, never re-styled by SOUL or other head files) and `[PLAN-CUSTOM]` (customizable wording, default plain language) — and two result lines, `[RESULT-RAW]` / `[RESULT-CUSTOM]`. Old `[PLAN]` / `[RESULT]` remain as compatibility aliases on the raw side.
- TUI2 card: each turn renders intent and result. The original lines are **hidden by default**; `/original on|off` (bare `/original` toggles) shows them and redraws the card immediately.

### 2) think always on, per-turn blocks, token count

- Think level is no longer limited to the first user turn: continuation and runtime-notice turns also carry `reasoning_effort`.
- Each turn's think summary is its own block in that turn's section (no longer concatenated at the top of the card); the typing animation follows per event anchor.
- Each think block ends with a grey bracket `think N tok` — upstream `reasoning_tokens` when reported, otherwise estimated from the original reasoning length.

### 3) Decision-report footer: new tokens split

- `+N new tokens（uncached input X + output Y）` — the footer previously printed one combined number that did not line up with the context total in the Tab band.

### 4) Knowledge drill-down pointers restored

- Resident L1 lines now carry `下钻：L2-…` (their direct children); loading a non-L4 node by id appends `next: L3-…` / `next: L4-…` (one level, no recursion). This is what lets the model name exact L4 ids for `[PREFETCH]`.

### 5) Four-layer knowledge weights, scaled per layer, synced along the ancestor chain

- One `knowledge/weights.xml` for L1~L4; **each layer is 10× the one below**: L4 1–5 (default 3) · L3 10–50 (30) · L2 100–500 (300) · L1 1000–5000 (3000); step is always 1.
- A hit / miss / remedy on an L4 node propagates ±1 to **all** of its ancestors (L3/L2/L1, possibly several) — `KnowledgeTree.Ancestors`. Same append-only `weights-history.xml`.
- Prefetch cap raised from 8 to 100 per task.
- Top band no longer shows `this task N tok` (the Tab band context total and the decision-report footer cover it).

## Verification

- `dotnet build` clean; `dotnet test` 1588/1588 on macOS (a sandbox-fence case is occasionally flaky under parallel run and passes alone); TUI2 `--selftest` PASS.
- `release-check` PASS for both packages (packaged TUI2 byte-identical to a fresh build of the source).
- deploy-manager test suite: D1–D8 PASS on the macOS package.
