# Agent Runtime / WhiteBox · **1.3.3（beta）**

> English: [RELEASE-1.3.3.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.md) · 中文: [RELEASE-1.3.3.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.zh-CN.md)

> ⬇️ ソースとインストーラ：英語リリースページ下部の Assets → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.3
> このページは説明のみです。開けない場合は末尾の直リンクをご利用ください。

**作業の前に登録済みスキルを確認し、各インスタンスの状態は自分の `state/` にだけ置き、リモートツールフェイスのエンドポイントはインスタンス名ごとに用意します。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.3-macos-arm64.tar.gz` | macOS arm64 | `6c62c685508ae069d7eb80d35a11ad500052262c9a5c323f4f82282d36e399dd` |
| `deploy-manager-1.3.3-winx64.tar.gz` | Windows x64 | `f709becb504af555f06b681abc3482ce31a35624c2297e198e8e0d7e24521b63` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes`。workspace / config / キー / ユーザー拡張は保持されます。

## 1.3.2 からの変更

### 1) プロトコル v130 —— 作業の前に登録済みスキルを確認

- 第 29 条（スキル知識）を変更：**操作の前にスキル登録簿を読む**。登録済みのスキルがその作業をカバーしていれば、それを使って従う。
- どのスキルを読むかを **`[PLAN]` 行に明記**する。ユーザーは実行前にキャンセルしたり別のスキルを選んだりできる。
- スキル登録簿は**既定で読み取り専用**：更新するかどうかはユーザーが決める。無断で書き換えず提案する —— 知らないうちにスキルの具体的なバージョンが変わらないように。
- プロトコル量：30 行 / 30,862 文字 / 7,716 トークン（予算は計測優先で 7,700 → 7,800）。

### 2) インスタンス状態は自分のインスタンス内だけ —— HOME には書かない

- `InstanceState` を新設：インスタンス状態ルート = そのインスタンスの `config.xml` と同じ階層の `state/`（設定がまだ読めていない場合はシステムの一時領域へ退避し、**HOME には決して戻らない**）。
- これまで `~/.agentruntime/…` に既定で置かれていた箇所をすべて `state/` 下へ：ウォーターマーク、スナップショット、フォーカス、テール、ドラフト、ハンドオーバー、承認プレビュー、ツール結果の全文、UI 設定（`tui.xml`）、事前承認、クラッシュ現場と追記ログ、セッションポインタ、リモートエンドポイント、フォント設定、終了記録、入力記録、サンドボックスプロファイル、ワーカーのホーム。
- クローズアウトツールが読むセッションポインタは、まずリポジトリの `state/session.xml`、次にインスタンス状態ルートを見る。

### 3) リモートツールフェイスのエンドポイントをインスタンス名で分ける

- リモート制御に入るには**インスタンス名が必須**：`remote_control_mode{state:on,instance:<名前>}`。
- 入った時点で `state/remote-tool/face-<名前>.sock`（同名の `.token` / `.xml` / `.audit.log`）を作る。制御を抜けると即座に停止しファイルを削除。
- **インスタンス名が無い ⇒ ツールが拒否**（実行されない）。以前の起動パラメータ `--instance` / `WB_INSTANCE` は撤去。
- 以前は同じマシン上の 2 つの WB が 1 つの `face.sock` を共有し、後から起動した方が先のものを上書きしていた。名前ごとに分けたので互いに干渉しない。

### 4) 追加能力のスロット（既定でオフ）

- 3 種類の能力スロット（OCR / 音声 / Web 検索 / 画像読解 / 文書解析…）。能力パッケージごとに `capability.xml`；ディレクトリは `<Capabilities><Directory>`（既定 `capabilities`）、**既定は全オフ**（オフの間はディレクトリも走査しない）。
- ツール `capability{verb,id}`（list / info / enable / disable）は常にツールフェイスに存在。状態は provider ごとに保存（既定 `state/capabilities.xml`）。
- `[CAP]` セクションが有効な能力を報告する（無くても短い 1 行）。

### 5) 修正

- インスタンス状態ルートはプロセス全体の静的変数だったものを、呼び出しフローごとに 1 つ（AsyncLocal）へ。サンドボックスのプロファイルキャッシュもパスごとに分けた —— 並列テストの断続的な失敗（「区スタック」/ サンドボックス）を解消。

## 検証

- 単体テスト全体：macOS **1,527 通過 / 既知の環境起因の失敗 4 件**（macOS `/var` シンボリックリンクのスコープ試験、セキュリティゲートウェイ 2 件、UTF-8 ロケール）。Windows x64（001 実測）：**0 失敗、1,517 通過、14 スキップ**（プラットフォーム依存のスキップ）。
- `Tui2 --selftest` PASS · `wcm selftest` 17/17 PASS · `release-check` 両パッケージ PASS（パッケージ内 TUI2 が今回のソースビルドとバイト一致）。
- プロトコル：**v130**；30 行 / 30,862 文字 / 7,716 トークン。

## アップグレード

```bash
dotnet wcm.dll update --target <インストール先> --dry-run
dotnet wcm.dll update --target <インストール先> --yes
```

> 注意：実行時の状態ファイルは `<インストール先>/state/` の下に置かれるようになりました（`~/.agentruntime/` ではない）。旧 `~/.agentruntime/` のファイルは自動では移動しません。

## 直接ダウンロード

- **macOS arm64**：[deploy-manager-1.3.3-macos-arm64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-macos-arm64.tar.gz)
- **Windows x64**：[deploy-manager-1.3.3-winx64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-winx64.tar.gz)
- **チェックサム**：[macOS](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-macos-arm64.tar.gz.sha256) · [Windows](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-winx64.tar.gz.sha256)
- **リリースページ**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.3