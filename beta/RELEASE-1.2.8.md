# Agent Runtime / WhiteBox · **1.2.8 (beta)**

> 中文: [RELEASE-1.2.8.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.zh-CN.md) · 日本語: [RELEASE-1.2.8.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.ja.md)

> ⬇️ Downloads: release page → Assets.

**Intent and result now show the remote model's own words — the runtime no longer rewrites them into a 120-character plain-language sentence.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.8-macos-arm64.tar.gz` | macOS arm64 | `18bd4e9abb21094e31b385b5e798ea94c443bec266bef1718afdf0597abeb7e5` |
| `deploy-manager-1.2.8-winx64.tar.gz` | Windows x64 | `f4ba9810f26b7c999d6b8cfe9e355c2652313e7a83af90ccc94acab6dbccf82d` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.2.7

### 1) Intent / result: the model's own words

- `[PLAN]` and `[RESULT]` stay; the UI shows them **verbatim**.
- Protocol clauses 21/22 no longer require a "plain-language sentence", "as a programmer explaining to a non-programmer", or a 120-character rewrite.
- If the model omits them, the UI shows the raw prose/tool result instead of inventing a summary.
- Live card refresh is unchanged: intent/operations/result update while the turn is running.

### 2) Decision report unchanged

- `[REPORT]` still uses the 1.2.7 numbered layout; this release does not change report rendering.

### 3) Deployment manager refinements (included)

- A replacement-stage failure now rolls back automatically (rc=5).
- `wcm rollback --dry-run` prints the plan without writing.
- If the pre-update snapshot cannot be created (disk/permissions), the update refuses before touching any file.

### 4) Protocol v126

- 28 lines / 29,447 characters / 7,362 tokens.
- Full suite **1,459 / 1,459**; deployment suite **20 / 20**; winx64 verified before release.

## Upgrading and rolling back

```bash
dotnet wcm.dll update   --target <existing-install-dir> --yes
dotnet wcm.dll rollback --target <existing-install-dir> --list
dotnet wcm.dll rollback --target <existing-install-dir> --yes
```
