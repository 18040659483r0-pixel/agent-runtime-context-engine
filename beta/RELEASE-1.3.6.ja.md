# Agent Runtime / WhiteBox · **1.3.6 (beta)**

> English: [RELEASE-1.3.6.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.md) · 中文: [RELEASE-1.3.6.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.zh-CN.md)

> ダウンロード：リリースページ → Assets。

**プロトコル v134：スキル登録簿を1件ずつ注入 · プリフェッチ機構を修復（L2/L3 の id も可、L4 に自動展開）· SHIFT+TAB のスキル登録簿リストと配色 · フォーカスリセット修正。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| deploy-manager-1.3.6-macos-arm64.tar.gz | macOS arm64 | c2a89cd5d54cd6505d0fdf7b5ffc8a113e6cd97a1087f842a3496d8db316857b |
| deploy-manager-1.3.6-winx64.tar.gz | Windows x64 | 1a50425e29d8b969fb64ae6eed513196b419879342098eafe29ffc4924b3fe69 |

**アップグレード？** `dotnet wcm.dll update --target <dir> --yes` —— ワークスペース / 設定 / キー / ユーザー拡張は保持。

## 1.3.5 からの変更（1.3.5.01 ~ 1.3.5.04 を統合）

### 1）reset 後、トップバーは前セッションの数値を表示しない

- `/reset`、`/start` は「最後に送った組み立て結果」キャッシュ（`SentContext`）を消す。
- 本プロセスがまだ一輪も送っていない間は、スタック各区・コンテキスト合計・キャッシュヒットを `-` にする。
- 三言語の新文言 `ContextTotalNone`。

### 2）スキル登録簿を1件ずつ注入（プロトコル v133）

- セッション開始時に `runtime-skill-knowledge.md` の各項目を 1 行のヒントとして注入：`[技能] <id> · <名前> — 何时读：<when_to_use> · 地址：<entrypoint>`。
- **同一セッション内で 1 スキルの説明は一度だけコンテキストに入る**。注入済み id を覚え、以降は新しい項目だけ補う。reset / start で消去。
- 11 スキル全てに `when_to_use` を追加。共用パーサー `AgentRuntime.Core/Skill/SkillRegistry.cs` を新設。
- 新設定 `local_copy_note`：SecureLink / RemoteToolFace のみ `-local` コピーを使う（D-0080）。

### 3）SHIFT+TAB コンテキストビュー：スキル登録簿リストと配色

- スキル欄は**スキル登録簿リスト**へ —— 各行 `番号. id · 名前 — 何时用 · 地址 · 状態`。
- 三状態：`名录已装载`（説明を注入済み）/ `已全量装载`（SKILL.md を実際に読んだ）/ `尚未装载`。
- 配色：状態は灰色の括弧（think tokens と同じ）、知識 id は意図色（`[[attentionstrong]]`）、末尾の括弧（タイムスタンプ）は灰（`[[dim]]`）。

### 4）プロトコル v134：プリフェッチ機構が本当に動き出す

- 第 5 条を書き換え：タスク開始時に `[PREFETCH]` を書く —— **L4 の id が最も正確、L2/L3 の id でも可**（ランタイムがその下の L4 に自動展開）。
- 選択ロジックは L2/L3 の id を受け取り、知識ツリーに沿って L4 に展開する。
- まだプリフェッチしていないタスクには、1 タスク 1 回だけヒントを出す。
- 理由：これまでのイベントストリームに `[PREFETCH]` は 0 件、`[KN]` も 0 件 —— 入口が動いていなかった。L4 の id は常駐プレフィックスに無く（ドリルダウンは L2 まで）、モデルが書けなかった。重み（L4 1668 件すべて既定 3、床 1）は問題ではなかった。

### 5）プリフェッチ「ヒット」判定を緩和

- プリフェッチ後、返答がその id を**名指し**したか、その知識の**タイトル**（例「坑 455」、取り込んだ本文の先頭行から抽出）に言及していればヒット。
- どちらも無ければ引き続きミス。回帰テストを 2 件追加。

### 6）フォーカスリセットの修正

- `SessionLifecycle.ClearFocus` は `Focus.Cleared` を恒久的に true にしなくなった（従来は `/start` のみが解除）。
- よって `/reset` 後に `/start` せず続けてもフォーカスは動く。回帰テストを追加。