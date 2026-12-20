# Agent Runtime / WhiteBox · **1.3.5（beta）**

> English: [RELEASE-1.3.5.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.md) · 中文: [RELEASE-1.3.5.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.zh-CN.md)

> ソースとインストーラ：英語リリースページ下部の Assets → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.5

**プロトコル v132：意図・結果を原文とカスタム版の二層に · `/original` 切替 · think は常時オン・ターンごとに独立ブロック · 4 層の階層スケール重みを祖先チェーン全体へ同期 · 知識のドリルダウンポインタ復活。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| deploy-manager-1.3.5-macos-arm64.tar.gz | macOS arm64 | df816951a4e711a4df54e4575dec812da36fe1aca2925d62ad09fb7eb9dd1038 |
| deploy-manager-1.3.5-winx64.tar.gz | Windows x64 | 314c5000124e1e14929ff4e35f9a264843b9291e1ade50bdab1d943d83836bac |

**アップグレード？** `dotnet wcm.dll update --target <dir> --yes`（workspace / config / キー / ユーザー拡張は保持）。

## 1.3.4 からの変更

### 1) 意図・結果を原文とカスタム版の二層へ（プロトコル v132）

- 第 21/22 条は毎ターン二行：`[PLAN-RAW]`（モデルの原文、SOUL 等のヘッドファイルで書き換えない）と `[PLAN-CUSTOM]`（カスタム版、既定は平易な言葉）；結果も `[RESULT-RAW]` / `[RESULT-CUSTOM]`。旧 `[PLAN]` / `[RESULT]` は原文側の互換別名。
- TUI2 カード：原文二行は**既定で非表示**、`/original on|off`（引数なしで切替）で表示し即座に再描画。

### 2) think 常時オン・ターン別ブロック・消費トークン表示

- 思考レベルは初回ターンに限定しない：継続ターン・ランタイム通知ターンも `reasoning_effort` を送る。
- 各ターンの think 要約はそのターンの区画に独立して表示（カード先頭への連結は廃止）；タイピングアニメはイベントアンカー単位で進む。
- 各 think ブロック末尾に灰色括弧 `思考 N tok`（上流の `reasoning_tokens` 優先、無ければ原文長から推定）。

### 3) 决策レポートのフッタ：new tokens を分離

- `+N new tokens（未命中入力 X + 出力 Y）` —— 以前は合計のみで Tab バンドの合計と合わなかった。

### 4) 知識ドリルダウンポインタ復活

- 常駐 L1 の各行に `下钻：L2-…`（直接の子 ID）；非 L4 を ID 指定でロードすると本文に `next: L3-…` / `next: L4-…`（一層のみ）。これでモデルが正確な L4 ID を `[PREFETCH]` に書ける。

### 5) 4 層知識重み：階層スケール + 祖先チェーン同期

- `knowledge/weights.xml` 一枚で L1~L4 を管理；**上位層は下位の 10 倍**：L4 1~5（既定 3）· L3 10~50（30）· L2 100~500（300）· L1 1000~5000（3000）；刻みは常に 1。
- L4 のヒット / ミス / リメディは**全祖先**（L3/L2/L1、複数あり得る）へ ±1 同期；追記専用の `weights-history.xml` も共通。
- プリフェッチ上限 8 → 100。
- トップバンドの `this task N tok` を廃止（Tab バンドの合計と决策レポートで足りる）。

## 検証

- `dotnet build` 成功、`dotnet test` macOS 1588/1588（サンドボックスフェンス 1 件は並列実行でまれに落ちるが単独では通る）、TUI2 `--selftest` PASS。
- `release-check` 両パッケージ PASS（同梱 TUI2 は現ソースの再ビルドとバイト一致）。
- デプロイスイート（macOS パッケージ）D1~D8 すべて PASS。
