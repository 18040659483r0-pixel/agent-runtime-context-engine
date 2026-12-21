# Agent Runtime / WhiteBox · **1.3.8 (beta)**

> 中文: [RELEASE-1.3.8.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.zh-CN.md) · 日本語: [RELEASE-1.3.8.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.ja.md)

> Downloads: release page → Assets.

**TUI2 input hardening: half control sequences dropped, DCS/PM/APC/SOS skipped, ECHO bit self-heal · summary line counts skills read via shell · atomic swap on launch (no more Bad IL range) · 001 startup auto-sync.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.8-macos-arm64.tar.gz | macOS arm64 | a675d3d69f7a4b5a7d10c87f2e3a2a8dc809ba838ff95bd97014085135ac2214 |
| deploy-manager-1.3.8-winx64.tar.gz | Windows x64 | a1a6caf08bc67fa0be96c43b498c8b6b7abd522d36e3223b8426e0140364e06b |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.7 (1.3.7.01 ~ 1.3.7.07 merged)

### 1) TUI2 no longer types into its own input box

- Half-received control sequences (CSI/OSC) are now discarded as a whole; a narrow "swallow tail" (1.5 s window, parameter bytes only) eats the late tail that used to leak into text.
- DCS / PM / APC / SOS terminal replies are skipped whole (terminated by ST); dropped sequences are logged in one line.
- Terminal ECHO bit self-heal: every 200 ms check `c_lflag` ECHO; if something re-enabled it (screen lock / terminal reset), immediately `stty raw -echo` again and log `tty echo re-enabled`.

### 2) Summary line above the input box

- One blank line above, centered.
- Skills shown as `name (fully loaded / partially loaded)` — and the judgement now also counts skills read via shell commands (`sed`/`head`/`cat` in an exec receipt), measured against the file's total line count.
- Carried over from 1.3.7: knowledge gate at the start line, dynamic prefetch quota, remedy weight ladder, violet skill name, protocol v135 & v136.

### 3) Atomic swap on launch — goodbye Bad IL range

- Running binaries are never overwritten in place: new files are written to a temp dir and renamed in (rename is atomic; the old inode stays for the running process).
- `whitebox-s` syncs from the dev tree before launch when no instance uses that config; the dev-tree `whitebox` launcher copies the build output into an isolated run dir `bin/run/net10.0` and launches from there.
- On Windows (001) both instances (`wb-001` on `whitebox\app`, `wbs-001` on `whitebox-s\app`) get a `sync-from-tree.cmd` hook: refresh from the delivery tree at launch, skip when an instance is using the config, never block startup.

## Verification

- macOS arm64: 1615 tests, 0 failed; TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; `release-check` PASS (package byte-identical to a fresh build).
- Windows x64 (001): rebuilt and ran 1601 passed / 14 platform-skipped / 0 failed; TUI2 `--selftest` PASS.
