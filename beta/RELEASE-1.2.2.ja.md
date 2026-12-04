# Agent Runtime / WhiteBox · **1.2.2 (beta)**

> English: [RELEASE-1.2.2.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.md) · 中文: [RELEASE-1.2.2.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.zh-CN.md)

> ⬇️ **ソースとインストーラ**：英語リリースページ下部の **Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.2.2
> このページは日本語の説明です。開けない場合は末尾の直リンクを使ってください。

**ランタイムを外部オペレーターに引き渡せるようになりました。ローカルモデルは停止し、入力はロックされ、すべての操作が 2 行で表示されます。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.2-macos-arm64.tar.gz` | macOS arm64 | `cb70318ddc57e521ec8bcf9ba72fbfd5b6d3e042e0c06fac8be39cb9423beb24` |
| `deploy-manager-1.2.2-winx64.tar.gz` | Windows x64 | `d2d619efd9290688c3047f0fb06acfb4a86512026d3486b3a6935450b098b964` |

> **⚠️ 旧 beta からのアップグレード**：コーパス / メモリ（`whitebox/workspace`）を残すため **`--update`** を使ってください。
>
> ```bash
> dotnet wcm.dll setup --target <インストール先> --update --yes
> ```
>
> `--force` /「上書き」は使わないでください。

## 1.2.1 からの変更

### 1) 被制御モード：安全にマシンを引き渡す

- エージェント専用ツール `remote_control_mode` を追加。`state=on` でローカル IPC を開き、**ローカルモデルを停止**（新しいターンなし、入力ロック）。
- **終了は人だけ**：`⌘ESC`（macOS）/ `Ctrl+ESC`（Windows）、または `Esc` 2 回。終了でエンドポイントを閉じ、ローカルモデルが復帰。
- **理由**：ローカルモデル実行中に外部リクエストを割り込ませない。2 つの所有権を排他にする。

### 2) ランタイムのリモートツール面（ローカル IPC）

- 外部 skill は実ツール名（`read` / `exec` / `web_fetch` …）を `~/.agentruntime/remote-tool/face.sock` に送信
  （4 バイト長フレーム + XML）。応答は同じリクエスト id を持ち、TUI2 に 2 行で表示。
- 公開するのは 10 ツール（`read list write edit exec` + ネットワーク 5 つ）。`index` / `scope` / `remote_control_mode` は非公開。
- エラーコードは閉集合（`GATE_CLOSED`、`LOCAL_TURN_ACTIVE`、`BAD_REQUEST`、`BAD_TOKEN`、`UNKNOWN_TOOL`、
  `TOOL_NOT_EXPOSED`、`INVALID_ARGS`、`POLICY_DENIED`、`SCOPE_DENIED`、`TOOL_FAILED`、`INTERNAL`）。

### 3) 実行範囲は runtime が判定

- `<RemoteFace>` 設定（`RestrictPaths/AllowedRoots`、`RestrictCommands/AllowedCommands`）を追加。
- ファイル系は許可ルート配下のみ。`exec` はプログラム名で判定。制限有効でリスト空 ⇒ **全拒否**（fail-closed）。
- 範囲外は `SCOPE_DENIED`、引数不足は `INVALID_ARGS`（範囲拒否と混同しない）。既定は緩め（既存の安全判定のみ）。

### 4) TUI2 の文字サイズ

- `Ctrl + ホイール` / `Ctrl + ↑/↓`（または `/font +|-`）で段階調整。毎回 `RUNTIME 字号` 行を表示。
- Windows Terminal では現在の profile の `settings.json` の `font.size` を直接更新（そのフィールドのみ、初回 `.wb-backup`）。
  クラシックコンソールは `SetCurrentConsoleFontEx` + 読み戻し検証。macOS は主人の判断で未実装。

## 検証

- macOS：**1438 / 1438**、TUI2 `--selftest` PASS、`wcm selftest` 17/17。
- Windows x64（独立 export）：**0 失敗 / 1424 成功 / 14 skip / 1438**、`--selftest` PASS、`wcm selftest` 17/17。
- プロトコル **v124**（27 行 / 28,785 文字 / 7,197 token）。
- `release-check` 両パッケージ逐バイト PASS。デプロイテスト：mac D1–D7 + D9、win D1 + D9 PASS。

## 直接ダウンロード

- macOS arm64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-macos-arm64.tar.gz
- Windows x64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-winx64.tar.gz
- SHA-256：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-macos-arm64.tar.gz.sha256
- SHA-256：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-winx64.tar.gz.sha256
