# Agent Runtime / WhiteBox · **1.4.1 (beta)**

> 中文: [RELEASE-1.4.1.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.zh-CN.md) · 日本語: [RELEASE-1.4.1.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.ja.md)

> Downloads: release page → Assets.

> **Beta.** 1.4.1 previews the five iterations after 1.4.0 — knowledge prefetch rebuilt, tool-queue fixes, the customization boundary, diagnostic logging. It stays a pre-release for a few days before promotion to a full release.

**This beta makes the runtime customizable without giving up defaults that were measured, not guessed: a ToolLimits section, unknown config keys fail closed, a SchemaVersion with a migration hook, a configurable prefetch quota (100 → 50) and closeout-proposal threshold (80% → 60%, protocol v143), an outbound proxy for the network tool, and an opt-in diagnostic log. The knowledge prefetch system was rebuilt around explicit feedback (`[KF]`), runtime prefetch of up to 8 L4 nodes per task, and dynamic candidates.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.4.1-macos-arm64.tar.gz | macOS arm64 | 0e600a5456a8e7599cb2fcb950c215be8af5f3927403a4ec5a47a22118ff89ea |
| deploy-manager-1.4.1-winx64.tar.gz | Windows x64 | 7a30b0792ead42a35afa2bd56ddd2b030cd7837ac731323bc34db35485443481 |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.4.0 (1.4.0.01 ~ 1.4.0.05 merged)

### 1) Knowledge prefetch rebuilt (1.4.0.01)

- **Weight scale ×10**: L4 10~50 (default 25) · L3 100~500 (250) · L2 1000~5000 (2500) · L1 10000~50000 (25000), step 1; version-1 tables migrate automatically.
- **Scoring needs an explicit stance** — only `[KF] +id -id` counts: adopted +1 with a valid evaluation, explicitly not applicable −1, **silence changes nothing** (mentioning an id no longer counts).
- **Runtime base prefetch**: when a task opens, up to 8 L4 nodes are loaded by task-term relevance → weight (`[RUNTIME PREFETCH]`); fewer than 8 is not padded.
- **Dynamic candidates**: 6 task-relevant + 1 never-evaluated + 1 low-weight retry (every 5th task).
- **Quota frozen at 100** (hit-rate auto-tuning retired); new-knowledge protection (floor 20 for the first three valid evaluations); old-knowledge rescue; ancestors +1 when a new L4 attaches.
- Protocol **v141** (`[KF]`) and **v142** (skill ownership also accepted on a `[PREFETCH]` line, a `[KF]` line, or its own line).

### 2) Tool-queue fixes (1.4.0.03)

- The runner keeps a slot for this turn's own calls (at most budget − 1 taken from the queue): a queue of four or more used to push the current turn's call to the back, which looked like "no tool receipt".
- A gate bounce still drains the queue: only this turn's calls are bounced, earlier backlog keeps moving.
- "Continue" (`继续` / `continue` / `next` …) no longer opens a new task lifecycle.

### 3) Customization boundary (1.4.0.04)

- **ToolLimits section** (`<ToolLimits>`): `MaxReadLines`, `AbsoluteMaxReadLines`, `MaxListEntries`, `MaxOutputChars`, `ExecTimeoutSeconds`, `AbsoluteMaxExecTimeoutSeconds`, `MaxApprovalLines`, `MaxReceiptChars`, `MaxCommandEchoChars`. Factory values are the measured optimum — read `docs/CONFIG.md` before changing them; out-of-range values error instead of being silently clamped.
- **Unknown config keys fail closed**: unknown elements/attributes are collected and reported (a typo like `<Modle>` no longer silently falls back to a default); known legacy keys (`<Domains />` under Frozen) are accepted but unused.
- **SchemaVersion + migration hook**: absent means 1; a config newer than this build is an error, not a guess.
- **Prefetch quota 100 → 50 and configurable** (`<Knowledge><PrefetchQuota>`, ceiling 1000).
- **Closeout-proposal threshold 80% → 60% and configurable** (`ContextBudget.ProposeRatio`); **protocol v143** text, doc copy, fingerprint table and assertions all moved with it.
- **Outbound proxy** for the network tool (unset = byte-identical to before).
- New **`docs/CONFIG.md`**: what is tunable, the legal range, and why the defaults should not be touched casually.

### 4) Diagnostic logging (1.4.0.05)

- New `<Logging>` section: `Level` = `off` (default) / `error` / `warn` / `info`, and `File` (relative paths resolve against config.xml). `RuntimeLog` appends host-side diagnostics; **off by default** (byte-identical to the previous build); a write failure never throws; an unrecognized level is an error at config load.

### 5) Version bump and test-suite fix (1.4.1)

- The five places synced 1.4.0.05 → **1.4.1** (`Directory.Build.props`, `DeployManager.cs`, `suite.xml`, `DEPLOY.md / .zh-CN.md / .ja.md`).
- **Skill-read summary fixed** — reading a SKILL.md through a multi-line `exec` command (the path held in a shell variable) was not counted, so the TUI summary showed no skills; the scanner now reads the whole command block and expands simple `NAME=value` assignments.
- New **/quota command**: `/quota` shows the per-task knowledge prefetch quota; `/quota <n>` (10~1000) applies now and saves `<Knowledge><PrefetchQuota>` into config.xml.
- **wcm deploy template filled in**: `config.deploy.xml` now carries `<Knowledge><PrefetchQuota>50</PrefetchQuota>`, `<SchemaVersion>1</SchemaVersion>`, `<Logging><Level>off</Level></Logging>`, `<ToolLimits />` - the optional knobs finally show up in the template.
- Deploy-manager suite: the mock-provider case now passes `--yes` to `wcm config`, and the suite runner redirects the child's stdin. Root cause of the failure: the child inherited the terminal stdin, `Console.IsInputRedirected` was false, `wcm config` asked interactive questions and wrote a stray 0x01 into `config.xml` → the XML save threw → rc=2.

## Verification

- macOS arm64: `dotnet build` 0 errors; 1,667 tests, 0 failed, 0 skipped; TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; deploy-manager suite 22/22 PASS; `release-check` PASS on both packages (packaged binaries byte-identical to a fresh build of this source).
- Windows x64: delivery tree updated to r2343; deployed `app/tui` is 1.4.1 and TUI2 `--selftest` PASS on the Windows machine.