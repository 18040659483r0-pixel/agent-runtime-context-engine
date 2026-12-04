# Agent Runtime / WhiteBox · **1.2.2 (beta)**

> 中文: [RELEASE-1.2.2.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.zh-CN.md) · 日本語: [RELEASE-1.2.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.ja.md)

> ⬇️ **Source & downloads**: use the release page — source archives and installers are listed under **Assets** at the bottom.

**The runtime can now be handed over to an external operator — with the local model stopped, input locked, and every action visible line by line.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.2-macos-arm64.tar.gz` | macOS arm64 | `cb70318ddc57e521ec8bcf9ba72fbfd5b6d3e042e0c06fac8be39cb9423beb24` |
| `deploy-manager-1.2.2-winx64.tar.gz` | Windows x64 | `d2d619efd9290688c3047f0fb06acfb4a86512026d3486b3a6935450b098b964` |

> **⚠️ Upgrading from an earlier beta?**
> To keep your corpus / memory (`whitebox/workspace`), install this build with **`--update`**:
>
> ```bash
> dotnet wcm.dll setup --target <your-install-dir> --update --yes
> ```
>
> Do **not** use `--force` / “Overwrite” for upgrades.

## What changed since 1.2.1

### 1) Controlled mode: the runtime can be handed over — safely

- **What**: a new `remote_control_mode` tool (agent-only). `state=on` opens the local IPC face **and suspends the local model**
  (no new turns, input locked); only remote requests and receipts are shown, line by line.
- **Exit**: a human presses `⌘ESC` (macOS) / `Ctrl+ESC` (Windows), or `Esc` twice; exit closes the face and resumes the local model.
- **Why**: while the local model is running, an external request must not interleave with it. The mode makes the two ownerships mutually exclusive.
- **Visible**: TUI2 shows only `RUNTIME …` lines in this mode; local `you >`, intent/result cards and the decision report are hidden and restored on exit.

### 2) Runtime remote tool face (local IPC)

- External skills submit real tool names (`read` / `exec` / `web_fetch` …) to `~/.agentruntime/remote-tool/face.sock`
  (4-byte length frame + XML), get a receipt keyed by request id, and see `RUNTIME 远程工具指令` / `RUNTIME 工具回执` in TUI2.
- Ten tools are exposed (`read list write edit exec` + five network tools); `index` / `scope` / `remote_control_mode` are not.
- Error codes are a closed set (`GATE_CLOSED`, `LOCAL_TURN_ACTIVE`, `BAD_REQUEST`, `BAD_TOKEN`, `UNKNOWN_TOOL`,
  `TOOL_NOT_EXPOSED`, `INVALID_ARGS`, `POLICY_DENIED`, `SCOPE_DENIED`, `TOOL_FAILED`, `INTERNAL`).

### 3) Execution scope is judged by the runtime

- New `<RemoteFace>` config: `RestrictPaths/AllowedRoots` and `RestrictCommands/AllowedCommands`.
- File tools must stay under an allowed root; `exec` is checked by program name; an enabled restriction with an empty list **denies all**
  (fail-closed). Out-of-range returns `SCOPE_DENIED`; missing arguments return `INVALID_ARGS` (not a fake scope rejection).
- Default is permissive (existing security rules only), so current workflows do not break.

### 4) Font size in TUI2

- `Ctrl + wheel` / `Ctrl + ↑/↓` (or `/font +|-`) steps the size; each step is recorded and echoed as a `RUNTIME 字号` line.
- On Windows Terminal the current profile's `font.size` is written to `settings.json` (one `.wb-backup`; only that field, no reformat);
  classic console uses `SetCurrentConsoleFontEx` with read-back verification. macOS is intentionally not implemented.

## Verification

- macOS: **1438 / 1438** tests; TUI2 `--selftest` PASS; `wcm selftest` 17/17.
- Windows x64 (independent export): **0 failed / 1424 passed / 14 skipped / 1438**; `--selftest` PASS; `wcm selftest` 17/17.
- Protocol **v124** (27 lines / 28,785 chars / 7,197 tokens).
- `release-check` byte-for-byte PASS on both packages; deploy-manager tests: macOS D1–D7 + D9 PASS, Windows D1 + D9 PASS.
