# Agent Runtime / WhiteBox · **1.2.6 (beta)**

> 中文: [RELEASE-1.2.6.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.zh-CN.md) · 日本語: [RELEASE-1.2.6.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.ja.md)

> ⬇️ Downloads: release page → Assets.

**The closeout threshold is now configurable (default 80%), the runtime tells the model the real context usage every turn, and the TUI shows the measured number instead of an estimate.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.6-macos-arm64.tar.gz` | macOS arm64 | `1ba59a6151aeef611e847b78854af2385dec97eab09467f174d4511989b26cf8` |
| `deploy-manager-1.2.6-winx64.tar.gz` | Windows x64 | `93182edd48af01e98ef57e0daaee7790410559eee81809340274a1775dec2733` |

> **Upgrading?** Use `--update` to keep corpus/memory; do not overwrite-install.

## Changes since 1.2.5

### 1) Budget threshold is configurable (default 80%)

- New independent config section: `<Policy><ContextBudgetRatio>0.80</ContextBudgetRatio></Policy>` (5%–95%).
- `/budget` shows the last measured prompt / window / percentage and the current threshold.
- `/budget 85`, `/budget 0.85`, `/budget reset` write the config; **the new value applies to the next stream only** (the current stream keeps its value — cache and semantics stay stable).

### 2) The model sees a real reading every turn

- At **new stream**: a `[budget policy]` hint fixes the threshold and states that only the runtime reading is authoritative.
- **Every turn**: one `[budget] last prompt … / window … = …% · threshold …%` system line is placed immediately **before the user input** (the user's text stays verbatim).
- Protocol **v125** adds clause 28: default 80%, `/budget` semantics, and "never estimate".

### 3) TUI shows the measured context

- “Current context total” now uses **provider `usage.prompt`** (same source as the 80% gate) instead of `bytes/4`; Chinese no longer underestimates (e.g. 729k shown vs 863,767 actual = 86.4%).

### 4) Verification

- Full suite **1,459 / 1,459**; protocol **v125** (28 lines / 29,513 chars / 7,379 tokens, budget ≤7,500).
- winx64 verified end-to-end (title, `/budget`, next-stream effect, hints, repair).
- Still **beta**; GA planned for late December.

## Links

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-winx64.tar.gz
