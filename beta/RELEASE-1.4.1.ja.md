# Agent Runtime / WhiteBox · **1.4.1（ベータ）**

> English: [RELEASE-1.4.1.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.md) · 中文: [RELEASE-1.4.1.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.zh-CN.md)

> ダウンロード：リリースページ → Assets。

> **ベータ版。** 1.4.1 は 1.4.0 以降の五つの内部反復（知識プリフェッチの再設計、ツールキューの修正、カスタマイズ境界、診断ログ）を先出しします。数日間はプレリリースのまま置き、その後正式版へ昇格します。

**このベータは、実測で決めた最適な既定値を捨てずにカスタマイズできるようにします。ToolLimits セクション、未知の設定キーはフェイルクローズ、SchemaVersion と移行フック、プリフェッチ配分 100 → 50 と終結提案しきい値 80% → 60%（プロトコル v143）を設定可能にし、ネットワークツールの外向きプロキシと、必要時のみ有効になる診断ログを追加しました。知識プリフェッチは明示的なフィードバック（`[KF]`）・タスク開始時の L4 最大 8 件の先読み・動的な候補選定へと作り直しました。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| deploy-manager-1.4.1-macos-arm64.tar.gz | macOS arm64 | 0e600a5456a8e7599cb2fcb950c215be8af5f3927403a4ec5a47a22118ff89ea |
| deploy-manager-1.4.1-winx64.tar.gz | Windows x64 | 7a30b0792ead42a35afa2bd56ddd2b030cd7837ac731323bc34db35485443481 |

**アップグレード**：`dotnet wcm.dll update --target <dir> --yes` —— workspace / config / キー / ユーザー拡張は保持されます。

## 1.4.0 からの変更（1.4.0.01 ~ 1.4.0.05 を統合）

### 1) 知識プリフェッチを再設計（1.4.0.01）

- **重みの目盛りを全体に ×10**：L4 10~50（既定 25）· L3 100~500（250）· L2 1000~5000（2500）· L1 10000~50000（25000）、刻みは常に 1。旧版（version 1）の重み表は自動移行。
- **採点は明示的な表明だけ** —— `[KF] +id -id` のみが数えられます：採用 +1 と有効評価の記録、明示的な不適用は −1、**無言は何も変えない**（番号に言及しても加点しません）。
- **実行時の基礎プリフェッチ**：タスク開始時に「タスク語の関連度 → 重み」で L4 を最大 8 件先読み（`[RUNTIME PREFETCH]`）。8 件未満でも水増ししません。
- **候補は動的**：タスク関連 6 ＋ 未評価 1 ＋ 低重みの再試行 1（5 タスクごと）。
- **配分は 100 に固定**（ヒット率による自動増減は廃止）。新知識保護（有効評価 3 回までは下限 20）、旧知識の救済、新 L4 が親に付いたときは祖先に +1。
- プロトコル **v141**（`[KF]`）と **v142**（スキル帰属は `[PREFETCH]` 行・`[KF]` 行・単独行のいずれでも可）。

### 2) ツールキューの三点修正（1.4.0.03）

- 実行器はそのターン自身の呼び出しに枠を残します（キューからは最大 budget − 1）。キューが 4 件以上あると、そのターンの新しい呼び出しが末尾に回り、「ツール面の受領が無い」ように見えていました。
- ゲートが差し戻してもキューは消化を続けます。差し戻されるのはそのターンの呼び出しだけで、前のターンの積み残しは進みます。
- 「続けて」（继续 / continue / next など）は新しいタスクとして切り直しません。

### 3) カスタマイズ境界（1.4.0.04）

- **ToolLimits セクション**（`<ToolLimits>`）：`MaxReadLines`、`AbsoluteMaxReadLines`、`MaxListEntries`、`MaxOutputChars`、`ExecTimeoutSeconds`、`AbsoluteMaxExecTimeoutSeconds`、`MaxApprovalLines`、`MaxReceiptChars`、`MaxCommandEchoChars`。工場値は実測で決めた最適値です。変更前に `docs/CONFIG.md` を読んでください。範囲外は黙って丸めずエラーにします。
- **未知の設定キーはフェイルクローズ**：知らない要素・属性は収集して報告します（`<Modle>` のような打ち間違いは既定値へ黙って落ちません）。既知の遺産キー（Frozen 配下の `<Domains />`）は受け取りますが使いません。
- **設定スキーマ版と移行フック**：省略時は 1。本ビルドより新しい設定は推測せずエラーにします。
- **プリフェッチ配分 100 → 50 かつ設定可能**（`<Knowledge><PrefetchQuota>`、上限 1000）。
- **終結提案しきい値 80% → 60% かつ設定可能**（`ContextBudget.ProposeRatio`）。**プロトコル v143** の本文・文書の複製・指紋表・テストの断言を同時に更新。
- **ネットワークツールの外向きプロキシ**を設定可能に（未設定なら従来とバイト単位で同一）。
- 新規 **`docs/CONFIG.md`**：何を変えられるか、合法な範囲、なぜ既定値を気軽に触ってはいけないか。

### 4) 診断ログ（1.4.0.05）

- 新しい `<Logging>` セクション：`Level` = `off`（既定）/ `error` / `warn` / `info`、`File`（相対パスは config.xml のあるディレクトリ基準）。`RuntimeLog` がホスト側の診断行を追記します。**既定は空動作**（前版とバイト単位で同一）。書き込み失敗は決して例外にしません。未知のレベルは設定読み込み時にエラー。

### 5) バージョン繰り上げとテストスイート修正（1.4.1）

- 五箇所を 1.4.0.05 → **1.4.1** に同期（`Directory.Build.props`、`DeployManager.cs`、`suite.xml`、`DEPLOY.md / .zh-CN.md / .ja.md`）。
- **スキル読取サマリの修正** —— 複数行の `exec` コマンド（パスをシェル変数に持つ）で SKILL.md を読むと認識されず、TUI のサマリ行にスキルが出なかった。スキャナがコマンド全体を読み、単純な `NAME=value` 代入を展開するようになった。
- **/quota コマンド**を新設：`/quota` で現在のタスク別プリフェッチ配分を表示、`/quota <n>`（10~1000）で即時反映し config.xml の `<Knowledge><PrefetchQuota>` に保存。
- **wcm の配置テンプレートを補完**：`config.deploy.xml` に `<Knowledge><PrefetchQuota>50</PrefetchQuota>`、`<SchemaVersion>1</SchemaVersion>`、`<Logging><Level>off</Level></Logging>`、`<ToolLimits />` を追加。
- デプロイマネージャのスイート：モックプロバイダのケースは `wcm config` に `--yes` を渡し、スイートの子プロセス起動も標準入力をリダイレクトするようにしました。失敗の原因：子プロセスが端末の入力を引き継ぎ、`Console.IsInputRedirected` が偽になったため、`wcm config` が対話的な質問を出し、迷子の文字 0x01 を `config.xml` に書き込み、XML 保存が例外を投げて終了コード 2。

## 検証

- macOS arm64：`dotnet build` 0 エラー、テスト 1,667 件 0 失敗 0 スキップ、TUI2 `--selftest` PASS、`wcm selftest` 17/17 PASS、デプロイマネージャのスイート 22/22 PASS、両パッケージとも `release-check` PASS（パッケージ内のバイナリは現ソースの再ビルドとバイト単位で一致）。
- Windows x64：配送ツリーを r2343 に更新。配置済みの `app/tui` は 1.4.1、その Windows 機上で TUI2 `--selftest` PASS。