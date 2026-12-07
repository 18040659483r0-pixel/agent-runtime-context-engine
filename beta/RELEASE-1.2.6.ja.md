# Agent Runtime / WhiteBox · **1.2.6 (beta)**

> English: [RELEASE-1.2.6.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.md) · 中文: [RELEASE-1.2.6.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.zh-CN.md)

> ⬇️ ダウンロード：リリースページ下部の Assets。

**終了提案のしきい値を設定可能（既定 80%）。毎ターン実際のコンテキスト使用量をモデルに伝え、TUI は推定ではなく実測値を表示します。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.6-macos-arm64.tar.gz` | macOS arm64 | `1ba59a6151aeef611e847b78854af2385dec97eab09467f174d4511989b26cf8` |
| `deploy-manager-1.2.6-winx64.tar.gz` | Windows x64 | `93182edd48af01e98ef57e0daaee7790410559eee81809340274a1775dec2733` |

> **アップグレード**：`--update` でコーパス/メモリを保持。上書きしないでください。

## 1.2.5 からの変更

### 1) しきい値を設定可能（既定 80%）

- 独立した設定節：`<Policy><ContextBudgetRatio>0.80</ContextBudgetRatio></Policy>`（5%–95%）。
- `/budget` は前回の実測 prompt / window / 割合 / 現在のしきい値を表示。
- `/budget 85` / `/budget 0.85` / `/budget reset` は config に書き込み、**次のストリームのみ有効**（現在のストリームは旧値のまま）。

### 2) モデルは毎ターン実測値を参照

- **新ストリーム**：`[budget policy]` を注入（しきい値 + 「ランタイムの行だけが正」）。
- **毎ターン**：ユーザー入力の直前に `[budget] last prompt … / threshold …%` の system 行を挿入（ユーザー本文は不変）。
- プロトコル **v125** 第 28 条：既定 80%、`/budget`、推測禁止。

### 3) TUI は実測コンテキストを表示

- 「現在のコンテキスト合計」は provider `usage.prompt`（80% 判定と同源）を使用。`bytes/4` の過小評価を解消。

### 4) 検証

- 全テスト **1,459 / 1,459**、プロトコル **v125**（28 行 / 29,513 文字 / 7,379 token、予算 ≤7,500）。
- winx64 はエンドツーエンドで確認済み。**beta** のまま、正式版は今月末予定。

## 直リンク

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-winx64.tar.gz
