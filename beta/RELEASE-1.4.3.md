# Agent Runtime / WhiteBox · **1.4.3**

> 中文: [RELEASE-1.4.3.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.3/beta/RELEASE-1.4.3.zh-CN.md) · 日本語: [RELEASE-1.4.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.3/beta/RELEASE-1.4.3.ja.md)

> Downloads: release page → Assets.

> **Stable release.** 1.4.3 rolls up the thirteen iterations after 1.4.2 (1.4.2.01 ~ 1.4.2.13) — a prefetch quota that is a tunable formula with a small-library floor, knowledge-tree regrowth, weight-table re-laying with value-range checks, the work board carried across sessions, and a closeout numbering fix.

This release makes the two things that decide whether a long session stays useful — **how many rules get preloaded** and **how the knowledge tree is rebuilt** — measurable and user-tunable, instead of hard-wired numbers and one-way growth.

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.4.3-macos-arm64.tar.gz | macOS arm64 | 287a5d519d4b53fc9dfd8ead197ed90e2b8cebf705330ed2a20a8158c17a4b76 |
| deploy-manager-1.4.3-winx64.tar.gz | Windows x64 | 26b7a62144d66f0ba902fba39b366be22bea713659b7c5355bad3fb28bbb8c30 |

**Upgrading?** `dotnet wcm.dll update --target YOUR-DIR --yes` keeps workspace / config / key / user extensions. Nothing in your workspace is rewritten by the update.

## Changes since 1.4.2 (1.4.2.01 ~ 1.4.2.13 merged)

### 1) Prefetch quota is a formula you can tune (1.4.2.01 ~ 1.4.2.03, 1.4.2.10 ~ 1.4.2.12)

- **Factory default is no longer a hard number**: the quota starts at 0/0 and grows with the library, recomputed by closeout from two named knobs you can set with `/quota` — `context-tasks` (default 10) and `prefetch-coverage` (default 50; 1 ~ 100). Quota = `ceil(L3 count × coverage ÷ context tasks)`.
- **An explicit `PrefetchQuota` wins over the formula**: what you set in `config.xml` is what takes effect, and the quota ledger records it.
- **Small-library floor**: with 1 ~ 13 L3 rules the runtime still preloads at least 1 (a library with L3 rules is never queried with a quota of 0); from 14 rules up the plain formula applies, and it is asserted to stay strictly below 75 % of the L3 count.
- The hit-rate auto-adjust code was dead and is gone; the deployment template's 50 drops to 5.

### 2) Knowledge-tree regrowth (1.4.2.02, 1.4.2.05)

- **`--kn-regrow`** rebuilds the tree bottom-up (L4 → L3 → L2 → L1) as an 18-state transaction: fail-closed precheck, per-file verified backup, staging candidate, atomic commit with derived-layer rebuild, whole-run rollback and resume from checkpoint.
- **Weight table re-laid for the live library** (`--kn-weights`, table version 3); loading a table now checks each value against its layer's range, so an old header paired with a new-scale value is refused instead of silently rescaled; new `CompareWithTree`.
- **Initial weight is half of the layer** (50 %: 5000 / 500 / 50 / 5); the context view's weight tag shows the percentage inside the layer (one implementation).

### 3) The work board survives the session boundary (1.4.2.08, 1.4.2.09)

- **`reset` keeps the white board (R4) and the draft (R5)** instead of clearing them; protocol item 9 says so, and protocol text moves 147 → **148**.

### 4) TUI2 and closeout (1.4.2.07, 1.4.2.11, 1.4.2.13)

- **Copy no longer swallows soft wraps**: the renderer marks each visible line with whether it is a continuation from terminal wrapping, so copying no longer inserts phantom newlines.
- Decision text is drawn in a deeper teal.
- **Closeout's L4 numbering now takes "largest id already in the library for that short name + 1"** instead of the item's ordinal in the source file — source-file renumbering can no longer collide or skip ids.

### 5) Test isolation

- New `InstanceState.Scoped(root)`: overrides the state root for the current call flow only, and restores it on dispose. `SandboxFenceTests` now uses its own temporary root — previously, running the suite in parallel let a test read the process-wide root another test had just set, and deleting that test's temp directory blew up the neighbour (`DirectoryNotFoundException` / `UnauthorizedAccessException`).

## Verification

- macOS arm64: `dotnet build` 0 errors; **1,711 tests, 0 failed, 0 skipped** (two full parallel runs); TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; deploy-manager suite **22/22 PASS**; `release-check` PASS on both packages (in-package TUI2 matches a fresh source build byte for byte).
- Windows x64: `release-check` PASS on the win-x64 package; the win-x64 delivery tree is synced to 1.4.3 (source + `whitebox/app/{tui,cli}`), and the new binary is exercised in an isolated directory on the Windows machine without touching the two running instances.