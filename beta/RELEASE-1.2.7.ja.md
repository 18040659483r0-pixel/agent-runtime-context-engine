# Agent Runtime / WhiteBox · **1.2.7 (beta)**

> English: [RELEASE-1.2.7.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.md) · 中文: [RELEASE-1.2.7.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.zh-CN.md)

> ⬇️ ダウンロード：リリースページ下部の Assets。

**配置マネージャに本物の更新コマンドと、「新ビルドが起動しなければ戻せる」ロールバックを追加しました。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.7-macos-arm64.tar.gz` | macOS arm64 | `5d251d94ce6b30aa01ced39f15e086cbcd605a10f3f6da3ed2da110d03350227` |
| `deploy-manager-1.2.7-winx64.tar.gz` | Windows x64 | `0965ef3abb729e8e18422031ef9f1556d67505a2ff62473a49af04db2661b664` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes` で workspace / 設定 / キー / ユーザー拡張を保持。上書きインストールしないでください。

## 1.2.6 からの変更

### 1）`wcm update` を一級コマンドに

- `wcm update --target <dir> [--yes] [--dry-run]`（`setup --update` と同等）。
- `app/tui`・`app/cli`・`tools/closeout/bin`・システム内蔵の收尾宣言を置換。`whitebox/workspace`・`config.xml`・`state/api_key`・`requirements-user` は保持。
- 実行中は **rc=3、ファイルを一切変更しない**。`--dry-run` は計画のみ。
- バイナリは `.new` にコピーしてから `.old` と入れ替え（原地削除しない）。

### 2）ロールバック：自動スナップショット + 明示コマンド

- update の前に、現在のバイナリと**システム内蔵の收尾宣言**を `state/rollback/<version>-<time>/` に保存（直近 3 件）。
- `wcm rollback --target <dir> [--list] [--to <id>]` で更新前のローカル版に戻せます。
- 入れ替え後に `--selftest` を実行し、失敗したら**自動ロールバック**（rc=4）。`--no-verify` で省略可。
- 置換に失敗した場合、update は中止（rc=3）。スナップショットは残るため `wcm rollback` で更新前に戻せます。
- 実行中はロールバックも拒否（rc=3）。

### 3）バージョンとヘルプの正確性

- バージョンは実行時の ProductVersion を優先。古い `state/.deploy-manager` に騙されません（読めなければ `unknown`）。
- すべてのサブコマンドが副作用なしで `--help` を受け付けます（`doctor --help` は既定インストールを診断しない）。

### 4）ランタイム 1.2.7

- バージョン番号のみ。プロトコルは **v125** のまま、挙動は 1.2.6 と同じ。
- テスト：**1,459 / 1,459**。update / ロールバックは macOS と Windows x64 でエンドツーエンド検証済み。provider 1 往復はローカル mock でオフライン確認。

## アップグレードとロールバック

```bash
dotnet wcm.dll update   --target <既存のインストール先> --yes
dotnet wcm.dll rollback --target <既存のインストール先> --list
dotnet wcm.dll rollback --target <既存のインストール先> --yes
```
