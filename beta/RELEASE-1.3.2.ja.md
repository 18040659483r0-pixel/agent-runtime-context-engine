# Agent Runtime / WhiteBox · **1.3.2（beta）**

> English: [RELEASE-1.3.2.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.md) · 中文: [RELEASE-1.3.2.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.zh-CN.md)

> ⬇️ ダウンロード：リリースページ → Assets。

**読みやすい思考の要約、リアルタイム残高、正確なコンテキスト窓。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.2-macos-arm64.tar.gz` | macOS arm64 | `eb6c929747f3b5d4fb291a2ce6ce76e371bf299efb7e34d39f45adbe00d902d4` |
| `deploy-manager-1.3.2-winx64.tar.gz` | Windows x64 | `21d86b16a3d20ba5213e52a736f0a461e44162bbac332d0819e40b243d62f16c` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes`（workspace / config / key / ユーザー拡張を保持）。

## 1.3.1 からの変更

### 1）`think` ブロック：平易な短い要約・ユーザーターンのみ

- カードに生の `reasoning_content` を表示しなくなりました。ユーザーターンの reasoning を独立した小さなモデル呼び出しで短い平易な要約（最大 2 文 / 60 字・1 行）に書き換えて表示します。要約失敗時は空のままで、原文には戻りません。
- `reasoning_effort` を付けるのは**ユーザー入力直後の最初の 1 回**だけ。ツール継続・報告ターン・ランタイム通知は **think off**。
- think 本文は既定の前景色、`think:` ラベルのみハイライト（パス・バッククォート・太字は黄色くならない）。

### 2）DeepSeek リアルタイム残高

- 現在のキーで `GET https://api.deepseek.com/user/balance` を呼びます（チャット応答の付帯フィールドではありません）。
- 起動時に 1 回 + 各ユーザーターンごとにバックグラウンドで更新（8 秒タイムアウト・単一実行・失敗時は前回値保持）。
- **Tab** 情報バンドの `think low` の後に `残高 ¥xx.xx` を表示（DeepSeek 以外では非表示）。

### 3）カードと逐字表示の修正

- 結果行はそのターンの**本文全文**を表示。`結果：` は初行のみ、続き行はラベル幅でインデント、`E###` アンカーは最終行。
- テキストが置換・追記されたときに逐字の計時をリセットし、停止後に固まって飛び出す現象を修正。
- 初回起動（空 state・セッションポインタなし）でも `session-stream-path` Hint を書き込むように。

### 4）コンテキスト窓（1M）

- `config.xml` と配備テンプレートの仮値 128000 を **1048576** に修正。
- 起動時に `GET {baseUrl}/models` から `context_window` を取得し、取得できればメモリ上の分母を上書き、失敗時は config 値を使用。

決定レポート・意図・結果は引き続き遠隔モデルの原文をそのまま表示（再書き換えなし）。決定レポートは変更していません。

## 検証

- 全単体テスト **1,526 / 1,526**。
- 配備スイート：mac 全件 PASS、win D1+D9+シンボル PASS、`release-check` 両パッケージ PASS、2 つの `--selftest` PASS。
- プロトコル領域は不変：**v127**、プロンプトバイトと凍結プレフィックスは未変更。

## アップグレード

```bash
dotnet wcm.dll update --target <install-dir> --dry-run
dotnet wcm.dll update --target <install-dir> --yes
```
