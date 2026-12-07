# Agent Runtime / WhiteBox · **1.2.3 (beta)**

> 中文: [RELEASE-1.2.3.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.zh-CN.md) · 日本語: [RELEASE-1.2.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.ja.md)

> ⬇️ **Source & downloads**: use the release page — source archives and installers are listed under **Assets** at the bottom.

**Sessions now continue by default, decision reports show every option, and a poisoned event stream can be repaired in one command.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.3-macos-arm64.tar.gz` | macOS arm64 | `107345760f5a45c3ff052eac9fbcc651f6bd6cdaf6f3b7fe90f57ec8b95679df` |
| `deploy-manager-1.2.3-winx64.tar.gz` | Windows x64 | `05d3139c67fb2f577604f14c94be8279f337d45f9ddb383c95b39dbcd28cdf2a` |

> **⚠️ Upgrading from an earlier beta?**
> To keep your corpus / memory (`whitebox/workspace`), install this build with **`--update`**:
>
> ```bash
> dotnet wcm.dll setup --target <your-install-dir> --update --yes
> ```
>
> Do **not** use `--force` / “Overwrite” for upgrades.

## What changed since 1.2.2

### 1) Sessions continue by default

- Closing the TUI (Esc twice / Ctrl+D / `/quit`) **without** `/reset` now records a *running* session pointer; the next launch **resumes that same event stream**.
- If you ran `/reset` before exiting, the next launch opens a **new** stream — exactly as before.
- The pointer gains an explicit `Reset` flag; old `session.xml` files (without it) fall back to the previous `Closed` semantics.

### 2) Decision reports: no more missing options

- The **“Waiting for you”** chapter now takes the **whole** `[NEED-USER]` block (first line **and** the following lines), not just the first line.
- Option recognition now accepts `A/B/C`, `A)`, `（A）`, `1)`, and circled numbers — still “recognize nothing rather than invent”.
- If `next` does not cover an option, the report says so explicitly (`⚠ next does not cover option: C`).
- Options written **above** `[NEED-USER]` are picked up as a fallback from the same turn’s prose.

### 3) Corrupted streams can be repaired

- A control character in tool output (e.g. BEL) used to be serialized as an invalid character reference (`&#x7;`), making the **entire stream unreadable**.
- The writer now sanitizes such references to `U+FFFD` on every persisted channel.
- New command (CLI **and** runtime package):
  ```bash
  dotnet app/cli/AgentRuntime.Cli.dll --repair-stream <file-or-dir>
  # or: dotnet app/tui/AgentRuntime.Tui2.dll --repair-stream <file-or-dir>
  ```
  It backs up (`.bak-<timestamp>-<ms>`), writes atomically, reads the file back, and rolls back on failure. A clean file is left untouched.

### 4) Fixes

- Second `--repair-stream` within the same second no longer crashes (backup names include milliseconds + collision suffix; all exceptions become a `FAIL` receipt).
- Directory mode keeps going when one file fails.

## Verification

- Full test suite: **1453 / 1453**.
- Package-level: tarball digests and sidecar `.sha256` match the table above; bundled `--selftest`, protocol v124, and the repair cases were verified on both platforms.
- **Note on `release-check`**: it proves “package binary == this source `publish`” **on the build machine**. Cross-machine builds are not byte-identical (SDK/path/determinism differences); on the verifier side, compare **digest with the published value** and check **functional equivalence** (`--selftest`, `--protocol-show`, real use cases).

## Links

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-winx64.tar.gz
