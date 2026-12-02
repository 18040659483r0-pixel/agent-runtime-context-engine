# Agent Runtime / WhiteBox · **1.2.1**

> 中文: [RELEASE-1.2.1.zh-CN.md](RELEASE-1.2.1.zh-CN.md) · 日本語: [RELEASE-1.2.1.ja.md](RELEASE-1.2.1.ja.md)

> ⬇️ **Source & downloads**: use the release page — source archives and installers are listed under **Assets** at the bottom.

**Questions are visible again, focus survives a reset, and three Windows path bugs are gone.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.1-macos-arm64.tar.gz` | macOS arm64 | `87e7315281990f2e7220f7aa2d0dc5a98053a648cce82fca41e752b2e2e5aebe` |
| `deploy-manager-1.2.1-winx64.tar.gz` | Windows x64 | `9d11a6f09333d8594df00f8dd9a1911405d5f8683e119058ab432eea8a37258f` |

> **⚠️ Upgrading from an earlier beta?**
> To keep your corpus / memory (`whitebox/workspace`), install this build with **`--update`**:
>
> ```bash
> dotnet wcm.dll setup --target <your-install-dir> --update --yes
> ```
>
> Do **not** use `--force` / “Overwrite” for upgrades.

## What changed since 1.2.0

### 1) A question asked with `[NEED-USER]` is now visible on the card

- **Symptom**: the agent asked a question, but the card only showed “intent / result”; the question itself never appeared.
- **Cause**: the question was collected into the lifecycle (`Decisions`) but the TUI2 card never rendered it. A report
  without a `material:` section therefore left nothing to read.
- **Fix**: the card now renders a **“Waiting for you”** block — the question verbatim (multi-line indented), the options it
  recognises, and a one-line reply hint. If it reports `[NEED-USER]` without a question, an explicit warning is shown.

### 2) Focus no longer dies after closeout → reset (without restarting)

- **Symptom**: `/closeout` then `/reset`, keep using the same process → `[FOCUS]` tags never take effect again;
  restarting fixes it.
- **Cause**: reset marks `Focus.Cleared = true` in memory (“this session is cleared”); `start` never reset that flag, so the
  focus service kept returning an empty state for the whole new session.
- **Fix**: `start` clears `Focus.Cleared / Explicit` before rebuilding modules (reset's clearing semantics unchanged).

### 3) Windows path-separator fixes

- `WindowResolver` compares the base tree with platform-normalised separators/case — previously every window on Windows
  was judged “outside the base tree”.
- `OffloadingEventSink` recognises `\` when reading back an offloaded result — the escape hatch no longer goes dead.
- `FrozenCorpusCli.IsSelfProduced` recognises `\` — build/test output directories are no longer treated as sources.

### 4) Test-suite platform normalisation

- Hand-written JSON strings replaced by the project serialiser; POSIX-only cases are explicitly skipped on Windows
  (14 cases: gate server, seatbelt, `$LC_ALL`, background `sleep`, POSIX shell truncation, `pwd && cat`, mac ledger replay).
- `R1b` name gate excludes the runtime output directory `whitebox/` (framework `*.deps.json` / `runtimeconfig.json`).

## Verification (Windows side, before release)

- winx64: **1402 passed / 0 failed / 14 skipped / 1416** (twice, stable); same build: `selftest` PASS, `--protocol-show` v121,
  `--anim-probe` PASS, `wcm selftest` 17/17.
- macOS: **1416 / 1416**; macOS package D1–D7 + D9 PASS; Windows package D1 + D9 PASS;
  `release-check` byte-for-byte PASS on both packages (mac `bc128d3a…`, win `832b8c94…`).
