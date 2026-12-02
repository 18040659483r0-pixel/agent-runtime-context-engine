# Agent Runtime / WhiteBox · **1.2.1**

> English: [RELEASE-1.2.1.md](RELEASE-1.2.1.md) · 中文: [RELEASE-1.2.1.zh-CN.md](RELEASE-1.2.1.zh-CN.md)

> ⬇️ **ソースとダウンロード**：リリースページの下部 **Assets** にあります。
>
> - [macOS arm64 パッケージ](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-macos-arm64.tar.gz) · [sha256](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-macos-arm64.tar.gz.sha256)
> - [Windows x64 パッケージ](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-winx64.tar.gz) · [sha256](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-winx64.tar.gz.sha256)

**質問が再び見えるようになり、reset 後もフォーカスが生き、Windows のパス欠陥 3 件を修正。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.1-macos-arm64.tar.gz` | macOS arm64 | `87e7315281990f2e7220f7aa2d0dc5a98053a648cce82fca41e752b2e2e5aebe` |
| `deploy-manager-1.2.1-winx64.tar.gz` | Windows x64 | `9d11a6f09333d8594df00f8dd9a1911405d5f8683e119058ab432eea8a37258f` |

> **⚠️ 以前の beta からアップグレードする場合**
> コーパス / 記憶（`whitebox/workspace`）を残すには **`--update`** でインストールしてください：
>
> ```bash
> dotnet wcm.dll setup --target <インストール先> --update --yes
> ```
>
> `--force`（上書き）は使わないでください。

## 1.2.0 → 1.2.1 の変更

### 1) `[NEED-USER]` の質問がカードに表示される

- **症状**：AI が質問しても、カードは「意図 / 結果」だけで質問本体が出ない。
- **原因**：質問は `Decisions` に入っていたが、TUI2 のカードが描画していなかった。レポートに `material:` が無いと何も残らない。
- **修正**：カードに「**判断をお待ちしています**」欄を追加 —— 質問全文（複数行インデント）+ 認識した選択肢 + 返信ヒント。`[NEED-USER]` なのに質問が無い場合は明示警告。

### 2) クローズアウト → reset 後（再起動なし）にフォーカスが死なない

- **症状**：`/closeout` → `/reset` 後、同じプロセスで使い続けると `[FOCUS]` が効かない。再起動で復活。
- **原因**：reset がメモリ上で `Focus.Cleared = true` を立て、`start` がそれを戻さない ⇒ フォーカスサービスが常に空を返す。
- **修正**：`start` でモジュール再構築前に `Focus.Cleared / Explicit` を戻す（reset のクリア意味は不変）。

### 3) Windows パス区切りの修正 3 件

- `WindowResolver`：基準ツリー比較をプラットフォーム正規化（従来は win で全 window が「ツリー外」判定）。
- `OffloadingEventSink`：読み戻しアドレスで `\` を認識（エスケープハッチが死なない）。
- `FrozenCorpusCli.IsSelfProduced`：`\` を認識（ビルド/テスト出力を源として扱わない）。

### 4) テストのプラットフォーム正規化

- 手書き JSON パスをシリアライザに置換；POSIX 専用ケースは Windows で明示 Skip（14 件）。
- `R1b` 名前ゲートは実行ディレクトリ `whitebox/` を除外（フレームワークの `*.deps.json` / `runtimeconfig.json`）。

## 出荷前の検証

- Windows 側：**1402 成功 / 0 失敗 / 14 skip / 1416**（2 回連続で安定）。同一ビルドで `selftest` PASS、`--protocol-show` v121、`--anim-probe` PASS、`wcm 17/17`。
- macOS：**1416 / 1416**。mac パッケージ D1–D7+D9 PASS、win パッケージ D1+D9 PASS。`release-check` 両方 PASS（mac `bc128d3a…` / win `832b8c94…`）。
- **001 のパッケージ検証（非ビルド機）PASS**：パッケージ sha、同梱 TUI2 sha、同梱自己テスト、シードの清潔さがすべて一致。
