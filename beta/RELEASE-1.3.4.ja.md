# Agent Runtime / WhiteBox · **1.3.4（beta）**

> English: [RELEASE-1.3.4.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.md) · 中文: [RELEASE-1.3.4.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.zh-CN.md)

> ソースとインストーラ：英語リリースページ下部の Assets → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.4

**Anthropic API プロトコル（API キー認証）と世代別の思考レベルを内蔵。TUI2 のコンテキストビュー、Anthropic を選べるデプロイウィザード。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| deploy-manager-1.3.4-macos-arm64.tar.gz | macOS arm64 | 003c0c13a956c37c131be23789139301aba04a5326d9c438a074e5d560ed6199 |
| deploy-manager-1.3.4-winx64.tar.gz | Windows x64 | 6220327cf77b76a9e55a92c85e56c36bef6d89177952a8dc4b566924d99bde52 |

**アップグレード**：`dotnet wcm.dll update --target <dir> --yes`。workspace / config / キー / ユーザー拡張は保持されます。

## 1.3.3 からの変更

### 1) Anthropic Messages API プロトコル —— API キー認証を内蔵

- 新しいプロトコル `anthropic-messages`（`POST {base}/v1/messages`）。`config.xml` の `<Provider>` だけで選びます。BaseUrl は `/v1` の有無どちらでも `/v1/messages` に正規化されます（`/v1/v1` にはなりません）。
- 認証ヘッダー：`x-api-key`（既定）/ `bearer` / `both`。`anthropic-version` は設定可能（既定 `2023-06-01`）。`anthropic-beta` とゲートウェイ独自ヘッダーも任意で付与。
- リクエストのコーデック：system はトップレベルの `system` へ。コンテンツブロックは text / thinking / `tool_use` / `tool_result` を往復保持（`thinking` + `signature` を含む）。ツールは `input_schema` にマップ。`stop_reason` は正規化。使用量は 4 項目（`input_tokens`、`output_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` —— キャッシュヒットは新規入力に数えない）。
- ストリーミング（SSE）ステートマシン：名前付きイベント、コンテンツブロックの index ごとにスロット、`input_json_delta` はブロック終了までバッファしてから解析。順序入れ替わりや壊れた断片は警告に落とし、ストリームを壊しません。
- エラー処理：401/403/404/400 はリトライしない。429 と 529 は `retry-after` を尊重してバックオフ。SSE の途切れは構造化エラーに正規化。
- **検証状況：オフラインのフィクスチャのみ。** 34 件の再生フィクスチャは macOS と Windows x64 の両方で通過していますが、メンテナは Anthropic の API キーを持っていないため、**実際のリクエストは一度も送っていません**。検証できる方はぜひお試しください —— プロバイダ設定と結果を添えて issue で教えてください。
- 有効化の例（config.xml）：

    <Provider>anthropic-messages</Provider>
    <BaseUrl>https://api.anthropic.com</BaseUrl>
    <Model>claude-sonnet-4-5</Model>
    <ApiKeyEnv>ANTHROPIC_API_KEY</ApiKeyEnv>

### 2) Anthropic の思考レベルはモデル世代別、セッション内でロック

- 既定はすべて **low**。
- 新世代（Claude 4.6 / 4.7 / 5.x / Fable）は適応思考（`thinking: {type: "adaptive"}`）＋強度レベル（`output_config: {effort: "low|medium|high"}`）。`budget_tokens` は送りません。
- 旧世代（Claude 4.5 以前）は静的 low 予算のみ（`thinking: {type: "enabled", budget_tokens: 1024}`、常に `max_tokens` 未満）。
- レベルは**セッション内でロック**（`LockThinkingInSession` は既定 true）：実行中の `/think` は拒否されます —— トップレベル設定を変えるとキャッシュされたプレフィックスが無効になるためです。変更は `wcm config --think ...` か `config.xml` の直接編集後に再起動で。

### 3) デプロイマネージャ —— Anthropic を選び、思考レベルを設定

- `wcm setup` のプロバイダは 3 択に：DeepSeek 公式、**Anthropic 公式（claude-sonnet-4-5）**、カスタム OpenAI 互換。非対話は `--protocol anthropic|openai-compatible`。
- ウィザードは Anthropic なら `ThinkingLevel` + `LockThinkingInSession` を書き込みます（OpenAI 互換は従来どおり `ReasoningEffort`）。
- `wcm config --protocol anthropic --think low|medium|high` で再インストールせずに変更できます。

### 4) TUI2 コンテキストビュー（Shift+Tab）

- Shift+Tab で読み取り専用ビュー：常駐の L1 法則、本セッションで読み込んだノード、読んだスキルカード、フォーカス節。

## 検証

- 単体テスト全体：macOS **1,570 通過 / 既知の環境起因の失敗 4 件**（セキュリティゲートウェイ 2 件、UTF-8 ロケール、macOS シンボリックリンクのスコープ試験）。Anthropic フィクスチャ **34/34**。
- `Tui2 --selftest` PASS · `release-check` 両パッケージ PASS（パッケージ内 TUI2 が今回のソースビルドとバイト一致）。
- デプロイスイート：全項目 PASS（パッケージ整合性、パッケージからの一括デプロイ、update のデータ保持、ロールバック、TUI 自己テスト）。
- プロトコル：**v130**（変更なし）。
