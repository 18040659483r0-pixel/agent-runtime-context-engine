# Agent Runtime / WhiteBox · **1.3.3 (beta)**

> 中文: [RELEASE-1.3.3.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.zh-CN.md) · 日本語: [RELEASE-1.3.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.ja.md)

> ⬇️ Downloads: release page → Assets.

**Read the registered skill before acting, keep every instance's state inside its own `state/` directory, and give each instance its own remote tool-face endpoint.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.3-macos-arm64.tar.gz` | macOS arm64 | `6c62c685508ae069d7eb80d35a11ad500052262c9a5c323f4f82282d36e399dd` |
| `deploy-manager-1.3.3-winx64.tar.gz` | Windows x64 | `f709becb504af555f06b681abc3482ce31a35624c2297e198e8e0d7e24521b63` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.2

### 1) Protocol v130 — check the registered skills before acting

- Rule 29 (Skill knowledge) now says: **read the skill registry before acting**; if a registered skill covers the job, use it and follow it.
- You must name the skill you are about to read **in the `[PLAN]` line**, so the user can cancel or pick another one before you proceed.
- The skill registry file is **read-only by default**: updating it is the user's decision; propose a change instead of writing it unasked, so a skill's concrete version cannot drift without the user knowing.
- Protocol measures: 30 lines / 30,862 chars / 7,716 tokens (budget raised 7,700 → 7,800, measured first).

### 2) Instance state stays inside the instance — nothing is written to HOME

- New `InstanceState`: the instance state root is the `state/` folder next to the instance's `config.xml` (if no config has been read yet it falls back to a folder in the system temp area, **never to HOME**).
- Every default location that used to be `~/.agentruntime/...` now resolves under `state/`: watermark, snapshot, focus, tail, draft, handover, truncated-approval previews, truncated tool results, UI settings (`tui.xml`), pre-authorizations, crash dump + crash log, session pointer, remote endpoints, font preference, exit trace, input trace, sandbox profile, worker home.
- The closeout tool reads the session pointer from the repo's `state/session.xml` first, then the instance state root.

### 3) Remote tool-face endpoint named after the instance

- Entering remote control now **requires an instance name**: `remote_control_mode{state:on,instance:<name>}`.
- On entry the endpoint is created as `state/remote-tool/face-<name>.sock` (plus `.token` / `.xml` / `.audit.log`); on exit it stops immediately and the files are removed.
- **No instance name ⇒ the tool refuses** (the call does not run). The earlier start-up switch `--instance` / `WB_INSTANCE` was withdrawn.
- Only one WB runtime could answer on the shared `face.sock` before; with per-name endpoints two instances on the same machine no longer overwrite each other.

### 4) Capability slots (additional capabilities, off by default)

- Three capability plug kinds (OCR / speech / web retrieval / image reading / document parsing …) with a `capability.xml` manifest per package; directory set by `<Capabilities><Directory>` (default `capabilities`), **off by default** — nothing is scanned while disabled.
- Tool `capability{verb,id}` (list / info / enable / disable) stays in the tool face even with every capability disabled; per-provider state file (default `state/capabilities.xml`).
- A `[CAP]` prompt section reports which capabilities are on (or a short "none" line).

### 5) Fixes

- Instance state root was a process-wide static; it is now per call-flow (AsyncLocal), and the sandbox profile cache is keyed by path — this removes the intermittent parallel-test flakiness ("zone stack" / sandbox tests).

## Verification

- Unit tests: macOS **1,527 passed / 4 known environment-only failures** (macOS `/var` symlink scope test, 2 security-gateway tests, UTF-8 locale test); Windows x64 (by 001): **0 failed, 1,517 passed, 14 skipped** (platform-specific skips).
- `Tui2 --selftest` PASS · `wcm selftest` 17/17 PASS · `release-check` PASS on both packages (packaged TUI2 byte-identical to this source build).
- Protocol: **v130**; 30 lines / 30,862 chars / 7,716 tokens.

## Upgrading

```bash
dotnet wcm.dll update --target <install-dir> --dry-run
dotnet wcm.dll update --target <install-dir> --yes
```

> Note: runtime state files now live under `<install-dir>/state/` (not `~/.agentruntime/`). Old files in `~/.agentruntime/` are not moved automatically.