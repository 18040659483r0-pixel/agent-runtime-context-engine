# Agent Runtime / WhiteBox · **1.2.3 (beta)**

> English: [RELEASE-1.2.3.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.md) · 中文: [RELEASE-1.2.3.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.zh-CN.md)

> ⬇️ **ソースとインストーラ**：英語リリースページ下部の **Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.2.3
> このページは日本語の説明です。開けない場合は末尾の直リンクを使ってください。

**セッションは既定で継続し、意思決定レポートはすべての選択肢を表示し、制御文字で壊れたストリームは 1 コマンドで修復できます。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.3-macos-arm64.tar.gz` | macOS arm64 | `107345760f5a45c3ff052eac9fbcc651f6bd6cdaf6f3b7fe90f57ec8b95679df` |
| `deploy-manager-1.2.3-winx64.tar.gz` | Windows x64 | `05d3139c67fb2f577604f14c94be8279f337d45f9ddb383c95b39dbcd28cdf2a` |

> **⚠️ 旧 beta からのアップグレード**：コーパス / メモリ（`whitebox/workspace`）を残すため **`--update`** を使ってください：
>
> ```bash
> dotnet wcm.dll setup --target <インストール先> --update --yes
> ```
>
> アップグレードに `--force` / 「上書き」を使わないでください。

## 1.2.2 からの変更

### 1) セッションは既定で継続

- `/reset` **なし**で終了（Esc 2 回 / Ctrl+D / `/quit`）⇒ running ポインタを記録し、次回は**同じイベントストリームに復帰**します。
- 終了前に `/reset` した場合は、次回は**新しいストリーム**を開きます（従来どおり）。
- ポインタに `Reset` を追加。旧 `session.xml`（項目なし）は従来の `Closed` 解釈にフォールバックします。

### 2) 意思決定レポート：選択肢が欠けない

- **「六、待つあなたの決定」**は `[NEED-USER]` の**ブロック全体**（1 行目＋続き）を取ります。
- 選択肢の認識を `A/B/C`、`A)`、`（A）`、`1)`、丸数字まで拡張（「認識できなければ作らない」は維持）。
- `next` が選択肢をカバーしていない場合は明示します（`⚠ next は選択肢 C をカバーしていません`）。
- `[NEED-USER]` の**前**に書かれた選択肢も、同じターンの本文から**フォールバック認識**します。

### 3) 壊れたストリームの修復

- ツール出力の制御文字（BEL など）は不正な文字参照（`&#x7;`）として書かれ、**ストリーム全体が読めなく**なっていました。
- 書き込み側で `U+FFFD` にサニタイズ（すべての永続化経路）。
- 新コマンド（CLI **と** ランタイムパッケージの両方）：
  ```bash
  dotnet app/cli/AgentRuntime.Cli.dll --repair-stream <ファイルまたはディレクトリ>
  # または: dotnet app/tui/AgentRuntime.Tui2.dll --repair-stream <...>
  ```
  バックアップ（`.bak-<時刻>-<ミリ秒>`）→ アトミック書き込み → 読み戻し検証 → 失敗時ロールバック。正常ファイルは変更しません。

### 4) 修正

- 同一秒内の 2 回目の `--repair-stream` でクラッシュしなくなりました（バックアップ名にミリ秒 + 衝突連番、例外は `FAIL` レシートに変換）。
- ディレクトリモードは 1 ファイルの失敗で全体を止めません。

## 検証

- 全テスト **1453 / 1453**。
- パッケージ：tarball ダイジェストと `.sha256` が上表と一致。同梱の `--selftest`、プロトコル v124、修復ケースを両プラットフォームで確認。
- **`release-check` について**：「パッケージ内バイナリ == 今回のソース `publish`」を**ビルド機上で**証明するものです。マシン間ビルドはバイト単位で再現しません（SDK / パス / 決定性の差）。検証側は**公開ダイジェスト**と**機能等価**（`--selftest`、`--protocol-show`、実利用）で確認してください。

## 直リンク

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-winx64.tar.gz
