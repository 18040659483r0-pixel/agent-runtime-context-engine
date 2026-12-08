# Agent Runtime / WhiteBox · **1.2.7 (beta)**

> 中文: [RELEASE-1.2.7.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.zh-CN.md) · 日本語: [RELEASE-1.2.7.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.ja.md)

> ⬇️ Downloads: release page → Assets.

**The deployment manager now has a real update command — and a rollback path that never leaves you with a build that will not start.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.7-macos-arm64.tar.gz` | macOS arm64 | `5d251d94ce6b30aa01ced39f15e086cbcd605a10f3f6da3ed2da110d03350227` |
| `deploy-manager-1.2.7-winx64.tar.gz` | Windows x64 | `0965ef3abb729e8e18422031ef9f1556d67505a2ff62473a49af04db2661b664` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions. Do not overwrite-install.

## Changes since 1.2.6

### 1) `wcm update` is a first-class command

- `wcm update --target <dir> [--yes] [--dry-run]` (equivalent to `setup --update`).
- Replaces `app/tui`, `app/cli`, `tools/closeout/bin` and the system closeout declarations; keeps `whitebox/workspace`, `config.xml`, `state/api_key`, `requirements-user`.
- Refuses while WhiteBox is running (**rc=3, no files touched**); `--dry-run` prints the plan without writing.
- Binaries are swapped through a staging directory (`.new` → `.old` → swap), not deleted in place.

### 2) Rollback is automatic and explicit

- Every update first snapshots the current binaries **and** the system closeout declarations under `state/rollback/<version>-<time>/` (last 3 kept).
- `wcm rollback --target <dir> [--list] [--to <id>]` returns to a previous local version.
- After the swap, the new build must pass `--selftest`; if it fails, the manager **rolls back automatically** (rc=4). `--no-verify` skips the check.
- If a replacement step fails, the update aborts (rc=3); the snapshot remains and `wcm rollback` can restore the previous version.
- The running-instance guard applies to rollback too.

### 3) Version and help are truthful

- Version is read from the runtime's ProductVersion first; a stale `state/.deploy-manager` no longer misleads (`unknown` is shown when unreadable).
- Every subcommand accepts `--help` without side effects (`doctor --help` no longer diagnoses the default install).

### 4) Runtime 1.2.7

- Version bump only; protocol remains **v125**; behaviour is unchanged from 1.2.6.
- Tests: **1,459 / 1,459**; update/rollback scenarios verified end-to-end on macOS and Windows x64; provider round-trip covered offline by the project's mock.

## Upgrading and rolling back

```bash
dotnet wcm.dll update   --target <existing-install-dir> --yes
dotnet wcm.dll rollback --target <existing-install-dir> --list
dotnet wcm.dll rollback --target <existing-install-dir> --yes
```
