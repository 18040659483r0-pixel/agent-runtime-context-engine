# Agent Runtime / WhiteBox · **1.2.8 (beta)**

> English: [RELEASE-1.2.8.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.md) · 中文: [RELEASE-1.2.8.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.zh-CN.md)

> ⬇️ ダウンロード：リリースページ下部の Assets。

**「意図 / 結果」はリモート AI の原文をそのまま表示します。ランタイムによる 120 文字の平易化は行いません。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.8-macos-arm64.tar.gz` | macOS arm64 | `18bd4e9abb21094e31b385b5e798ea94c443bec266bef1718afdf0597abeb7e5` |
| `deploy-manager-1.2.8-winx64.tar.gz` | Windows x64 | `f4ba9810f26b7c999d6b8cfe9e355c2652313e7a83af90ccc94acab6dbccf82d` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes` で workspace / 設定 / キー / ユーザー拡張を保持。

## 1.2.7 からの変更

### 1）意図 / 結果 = AI の原文

- `[PLAN]` / `[RESULT]` は残り、UI は**逐字表示**。
- プロトコル第 21/22 条から「非プログラマー向けの平易な文」「plain-language sentence」「120 文字上限」を削除。
- モデルが省略した場合、UI は生の本文/ツール結果を表示し、要約を捏造しません。
- 実行中のカード更新は従来どおり。

### 2）意思決定レポートは変更なし

- `[REPORT]` は 1.2.7 の番号付きレイアウトのまま。本リリースでは変更しません。

### 3）配置マネージャの補強（含む）

- 置換段階の失敗で自動ロールバック（rc=5）。
- `wcm rollback --dry-run` は計画のみ。
- 更新前スナップショットが作れない場合（ディスク/権限）は、何も変更せず中止。

### 4）プロトコル v126

- 28 行 / 29,447 文字 / 7,362 token。
- 全テスト **1,459 / 1,459**、配置スイート **20 / 20**、winx64 はリリース前に検証済み。

## アップグレードとロールバック

```bash
dotnet wcm.dll update   --target <既存のインストール先> --yes
dotnet wcm.dll rollback --target <既存のインストール先> --list
dotnet wcm.dll rollback --target <既存のインストール先> --yes
```
