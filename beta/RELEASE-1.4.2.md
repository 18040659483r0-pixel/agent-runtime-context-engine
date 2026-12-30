# Agent Runtime / WhiteBox · **1.4.2**

> 中文: [RELEASE-1.4.2.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.2/beta/RELEASE-1.4.2.zh-CN.md) · 日本語: [RELEASE-1.4.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.2/beta/RELEASE-1.4.2.ja.md)

> Downloads: release page → Assets.

> **Stable release.** 1.4.2 rolls up the ten iterations after 1.4.1 (1.4.1.01 ~ 1.4.1.10) — the knowledge-weight governance redesign, the staged repair pipeline for stale rules, and three-language public docs.

**This release rebuilds how the knowledge library keeps itself useful. The runtime now preloads rules (L3) rather than raw evidence (L4); weights move on a ten-fold per-layer scale with step 1 / 10 / 100 / 1000; only two kinds of runtime event may change a weight (a missing rule, and a rule you followed that still failed); a node carries a status separate from its weight; and a low-weight rule drops into a staged repair pipeline — work package, verdict, backup-guarded application, scenario paper, scoring.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.4.2-macos-arm64.tar.gz | macOS arm64 | 424a432a2704c6b2258731888437de5cf9c836f336338c74702478414e9729a0 |
| deploy-manager-1.4.2-winx64.tar.gz | Windows x64 | 28c1d53c8b0bc8bf193dfff257d74ed80d517885ff23b0952ea06ae16ccf81ed |

**Upgrading?** `dotnet wcm.dll update --target YOUR-DIR --yes` keeps workspace / config / key / user extensions. Nothing in your workspace is rewritten by the update.

## Changes since 1.4.1 (1.4.1.01 ~ 1.4.1.10 merged)

### 1) Knowledge weights: ten-fold scale, L3 as the runtime unit (1.4.1.05, 1.4.1.08)

- **Per-layer scale widened to ten-fold**: L4 1~10 (default 5) · L3 10~100 (55) · L2 100~1000 (550) · L1 1000~10000 (5500); the feedback step follows the layer (1 / 10 / 100 / 1000). Existing weight tables (version 2) migrate automatically, piecewise-linear inside each layer.
- **L3 is now the knowledge unit the runtime consumes**: the built-in prefetch picks up to 8 rules per task; L4 evidence is no longer loaded by default and is reached by `[KN]` on demand.
- **Weight event ledger** (`knowledge/weight-events.xml`): only two events move a weight — an error where a rule that existed was not loaded (up), and a rule that was loaded and followed yet still failed (down). Cached per task + rule + kind, so a retry never double counts. Each event records before / delta / after for L3, L2 and L1.
- **Node status, separate from weight** (`knowledge/node-status.xml`): Draft / Active / NeedsReview / Retired, default Active; prefetch takes Active only.
- **Low-weight queue** (`--kn-governance`): lists the L3 rules below weight 30 together with every L4 under them (read-only).
- **Two-library standard spec**: the knowledge definition rises to SpecVersion 2, effective from 1.4.1.

### 2) Repairing stale rules in three stages (1.4.1.06, 1.4.1.07, 1.4.1.09, 1.4.1.10)

- **Work package** (`--kn-remediate`): the L3 rule plus all its L4 evidence and its weight history (read-only).
- **Applying a verdict** (`--kn-apply-verdict`): revise / retire / keep. It backs up first, rebuilds the derived layer, rolls the whole change back if validation goes red, and writes a diff report. `--kn-batch N` runs in batches with a checkpoint, so an interrupted run resumes and skips what is already done.
- **Scenario paper** (`--kn-simulate`): questions built from the evidence's scene lines plus the candidate rule, with the answers sealed in a separate file that never enters the paper, plus a verdict skeleton pre-filled with keep.
- **Scoring** (`--kn-score`): coverage of the answer's key tokens by the response (threshold 0.30), rolled up per rule, report written to `simscore-DATE.xml`.

### 3) Protocol v145: prefetch says L3

- Protocol item 5 now states that the runtime preloads up to 8 related **L3** rules and that L4 is loaded by `[KN]`. Version 144 → **145**; the text fingerprint is registered and the size assertions moved (32 lines / 35,658 chars / 8,915 token).

### 4) Name quotas and three-language public docs (1.4.1.01 ~ 1.4.1.04)

- **`/quota NAME VALUE`** manages four caps (number-l4, turn-task, idle-task, minute-task) from one table shared by the user and the remote AI.
- **Seven directories now ship READMEs in English, 中文 and 日本語**; new **`wb-cli verify`** runs build → full unit tests → TUI self-test as one command.

### 5) Deployment manager

- Filling in a weight table for an existing workspace now writes the new ten-fold scale (version 3), and the seed template matches.
- The deploy-manager test suite's D4 assertion now accepts the relative key path the deployer writes on purpose (so the whole install directory can be moved).

## Verification

- macOS arm64: `dotnet build` 0 errors; **1,700 tests, 0 failed, 0 skipped**; TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; deploy-manager suite **22/22 PASS**; `release-check` PASS on both packages (in-package TUI2 matches a fresh source build byte for byte).
- Windows x64: `release-check` PASS on the win-x64 package; the Windows delivery tree is synced to 1.4.2 and the deployed TUI2 `--selftest` passes on that machine.
