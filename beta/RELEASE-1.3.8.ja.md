# Agent Runtime / WhiteBox · **1.3.8（beta）**

> English: [RELEASE-1.3.8.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.md) · 中文: [RELEASE-1.3.8.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.zh-CN.md)

> ダウンロード：リリースページ → Assets。

**TUI2 入力の堅牢化：中途の制御シーケンスをまるごと破棄 · DCS/PM/APC/SOS をまるごとスキップ · ECHO ビットの自己修復 · 要約行がシェル経由で読んだスキルも数える · 起動時に原子的に入れ替え（Bad IL range の再発なし）· 001 の起動前自動同期。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| deploy-manager-1.3.8-macos-arm64.tar.gz | macOS arm64 | a675d3d69f7a4b5a7d10c87f2e3a2a8dc809ba838ff95bd97014085135ac2214 |
| deploy-manager-1.3.8-winx64.tar.gz | Windows x64 | a1a6caf08bc67fa0be96c43b498c8b6b7abd522d36e3223b8426e0140364e06b |

**アップグレード**：`dotnet wcm.dll update --target <dir> --yes` —— workspace / config / キー / ユーザー拡張は保持。

## 1.3.7 からの変更（1.3.7.01 ~ 1.3.7.07 を統合）

### 1) TUI2 が自分の入力欄に「自分で打ち込む」問題を修正

- 中途の制御シーケンス（CSI/OSC）はまるごと破棄。さらに狭い範囲の「尾の飲み込み」（1.5 秒窓、パラメータバイトのみ）で、遅れて届く尾も食べる。
- DCS / PM / APC / SOS の端末応答はまるごとスキップ（ST で終端）。破棄した制御シーケンスは 1 行のログに残す。
- ECHO ビットの自己修復：200ms ごとに `c_lflag` の ECHO を見て、外部に立て直されたら（ロック画面 / 端末リセット）すぐ `stty raw -echo` で押し戻し、`tty echo re-enabled` と記録。

### 2) 入力欄の上の要約行

- 上に空行を 1 行、中央揃え。
- スキルは `名前（全量読み込み / 部分読み込み）` の形——シェルコマンドで読んだスキル（exec の返り値にある `sed`/`head`/`cat`）も数え、ファイル総行数で全量/部分を判定。
- 1.3.7 からの継続：知識ゲート、プリフェッチ枠の動的調整、補救重みの階段、スキル名の紫、プロトコル v135 / v136。

### 3) 起動時にのみ入れ替え —— Bad IL range にさよなら

- 実行中のバイナリは上書きしない：新しいファイルを一時ディレクトリに書いてから原子的に改名（rename は原子的、旧 inode は実行中のプロセス用に残る）。
- `whitebox-s` は、その設定を使うインスタンスが無いときに起動前へ開発ツリーから自動同期。開発ツリーの `whitebox` ランチャーは、ビルド出力を独立した実行ディレクトリ `bin/run/net10.0` に原子的にコピーしてから起動。
- Windows（001）の 2 インスタンス（`wb-001` は `whitebox\app`、`wbs-001` は `whitebox-s\app`）に `sync-from-tree.cmd` を追加：起動前に納品ツリーから更新、その設定を使うインスタンスがあればスキップ、失敗しても起動は止めない。

## 検証

- macOS arm64：単体テスト 1615 件 0 失敗；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；`release-check` PASS（パッケージと直前ビルドがバイト単位で一致）。
- Windows x64（001）：再ビルド後に 1601 通過 / 14 プラットフォームによりスキップ / 0 失敗；TUI2 `--selftest` PASS。
