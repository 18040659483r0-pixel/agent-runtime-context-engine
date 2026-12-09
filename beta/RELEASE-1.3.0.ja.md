# Agent Runtime / WhiteBox · **1.3.0（beta）**

> English: [RELEASE-1.3.0.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.md) · 中文: [RELEASE-1.3.0.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.zh-CN.md)

> ⬇️ ダウンロード：リリースページ → Assets。

**呼び出せる能力を 1 つの知識ファイルに集約 —— しかもアップデートで確実に組み込まれます。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.0-macos-arm64.tar.gz` | macOS arm64 | `da8d0899a9f86044f2a56bc51d9da924fd84036e52d40ff55e2e6d75d9d5a589` |
| `deploy-manager-1.3.0-winx64.tar.gz` | Windows x64 | `77df8f575880d29b912f80f816c9d5cc0ca8d817552be3089ce5af3f6956a2d1` |

> **アップグレード**：`dotnet wcm.dll update --target <dir> --yes` —— workspace / config / キー / ユーザー拡張を保持し、
> 新規モジュールを**テンプレート順**で config に組み込みます（既に誤配置なら自動で直します）。上書きインストールはしないでください。

## 1.2.8 からの変更

### 1）プロトコル v127 —— Skill / ランタイム知識の統合

- 第 29 条で「呼び出せる能力」と「ランタイム知識」を 1 節に統合。呼び出せるものはすべて Skill で、モデルは**必要なとき 1 ファイルだけ**読みます。
- 新ワークスペースファイル `whitebox/workspace/runtime-skill-knowledge.md`（Schema-Version 2）：**登録 ≠ 習得**。破壊・システム・ネットワーク操作は従来どおり承認が必要。ワークフローは Global Skill ID のみ参照。
- 新モジュール `runtime-skill-knowledge`（**ゼロ注入**、prompt バイトを変えません）。新規インストール／アップデート後は **13 modules**。
- 新チェッカー `tools/skill-knowledge`（`check` / `list` / `show` / `selftest`）。
- プロトコル予算：**29 行 / 30,207 文字 / 7,552 token**（ゲート 7,700）。

### 2）`found` リストをリストとして解析

- `found [knowledge]:` の複数 `- …` が個別の項目として記録され、`****` の空項目は出ません。
- 2 通のレポートで実測：4 件の非空項目、カテゴリ保持。

### 3）長い返答がカードに草稿本文を漏らさない

- 長い返答は分割され、カードには最終回答のみ（`[TAIL]` / `[DRAFT]` 本文は出ません）。

### 4）初回のクローズアウトが通る

- クローズアウト水位をテンプレートから補完（`memory/closeout-watermark.md`、`## 水位` アンカー付き）。初回 `--close` が手作業に戻りません。
- 実行時生成ファイル名は ASCII：`memory/closeout-watermark.md`。旧 `memory/收尾水位.md` は**読み取り専用で互換**、対応表は `FILENAME-ALIASES.md`。
- 書き込みガード修正：旧 `requirements-user/closeout.xml` が旧水位名のままでも新ファイルを妨げません（所有判定で両名を別名扱い、`update` が宣言パスも修正）。

### 5）デプロイマネージャー

- `wcm update` が**本版で追加されたモジュール**を `config.xml` に冪等に組み込みます（config はバックアップ、他は不変）。位置は**テンプレート順**（`append-stream` → `runtime-skill-knowledge` → `tool`）。旧版が残した誤配置は正しい位置へ移動。
- ロールバック、dry-run、実行中ガード、セルフテスト失敗時の自動ロールバックは従来どおり。

## 検証

- ユニットテスト：**1,462 / 1,462**。
- デプロイスイート：**22 / 22**（D21「欠落モジュールの自動組み込み」、D22「update 後に TUI が実際に起動する」を含む）。
- `release-check` 両パッケージ PASS（同梱 TUI2 は本ソースビルドとバイト一致）。
- Windows x64：Windows 側の担当者がエンドツーエンドで検証（更新経路・モジュール順・起動・`--selftest`・`--close`）。

## アップグレード

```bash
# 計画を確認
dotnet wcm.dll update --target <install-dir> --dry-run
# 実行（workspace / config / キー / requirements-user を保持）
dotnet wcm.dll update --target <install-dir> --yes
```

新ビルドが起動できない場合は自動でロールバックします。手動：`dotnet wcm.dll rollback --target <install-dir> [--list]`。
