# Agent Runtime / WhiteBox · **1.3.1（beta）**

> English: [RELEASE-1.3.1.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.md) · 中文: [RELEASE-1.3.1.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.zh-CN.md)

> ⬇️ ダウンロード：リリースページ → Assets。

**モデルの思考を見える・読める形に —— さらにセッション内の思考档位切替と IDE 風コマンド補完。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.1-macos-arm64.tar.gz` | macOS arm64 | `9fcbeb6ef694a1b07b98e5931b9e1e3c82880a692a8939298535009fb838e25b` |
| `deploy-manager-1.3.1-winx64.tar.gz` | Windows x64 | `8b78f1b2978f1e303ff568566bcaf852e24224ecf285f648d77c519b944c597c` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes`（workspace / config / キー / ユーザー拡張を保持）。
> SVN 配置（`wb-release`）なら `svn update` 後に再起動するだけです。

## 1.3.0 からの変更

### 1）`think` —— モデルの思考をカードに

- provider の `reasoning_content` を読む（1 リクエストにつき短い 1 断片、一括返却。逐字ストリームではない）。
- **そのターンの意図/結果の前に `think:` として表示**。意図/結果に混ぜず、**モデルへは返送しない**（WB はテキストプロトコルで `tools` を送らないため、返送は prompt token の無駄）。
- `think` / `intent` / `result` は逐字表示。速度は provider 実測 tok/s × **0.1 の档位定数**。
- 表示後は **30 秒のカウントダウン**を置いてから自動折りたたみ。古い `think` に内容が追記された場合は、そのブロックを自動展開し、追記部分だけ再生してカウントダウンをやり直す（履歴カードも同様）。

### 2）`·` / `` ` `` の三档循環

**展開 → 折りたたみ → 非表示 → 展開**。現在のカードと履歴カードが同期。think があるときはステータスバーにヒントを表示。

### 3）`/think off|low|high|max`

- DeepSeek 口径（`medium` はなし）。`off` は `reasoning_effort` を送らない。
- セッション内で即時有効、次のリクエストから適用。`/think` 単体で現在値を表示。
- `config.xml` には書き戻さない。

### 4）IDE 風入力補完

- `/` で全パネルコマンド（32 件）と一行説明、`/think ` で四档を表示。
- ↑/↓ 選択、**Tab** 補完、**Esc** 閉じる。途中のコマンドは Enter で補完、完成済みは Enter で実行。
- コマンドとスラッシュはキーワード色。コマンド一覧は単一の宣言（`PanelCommandCatalog`）をルーターと UI が共用。

### 5）ステータスバー

- 重複する `model thinking…` を削除（左の `[running]` と右のアニメーションで十分）。
- 経過時間とアニメーションを右端に配置。`this task N tok` を削除。
- think があるときだけ `·: expand / collapse / hide think` を表示。

## 検証

- ユニットテスト：**1,495 / 1,495**。
- 配置スイート：**22 / 22**。`release-check` 両パッケージ PASS、Windows シンボルゲート PASS。
- Windows x64：Windows 側の担当者がエンドツーエンド検証 —— 実行ディレクトリとパッケージの 8/8 アセンブリがバイト一致、`--selftest`、`--protocol-show`（v127 / 29 行 / 7,552 token）、`--anim-probe` すべて緑。UI スモーク **4/4**（逐字、30 秒折りたたみ、三档キー、`/think` と effort 反映、ステータスバー）。
- プロトコル領域は不変：**v127**、フィンガープリントと予算も変更なし。

## アップグレード

```bash
dotnet wcm.dll update --target <install-dir> --dry-run
dotnet wcm.dll update --target <install-dir> --yes
```
