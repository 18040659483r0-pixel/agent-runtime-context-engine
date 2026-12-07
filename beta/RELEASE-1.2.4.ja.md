# Agent Runtime / WhiteBox · **1.2.4 (beta)**

> English: [RELEASE-1.2.4.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.md) · 中文: [RELEASE-1.2.4.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.zh-CN.md)

> ⬇️ **ソースとインストーラ**：英語リリースページ下部の Assets。

**自動継続は空転しなくなりました。新規インストール・同一プロバイダの比較で、レイテンシは OpenClaw と同程度、prompt token は約 1/3、コストは約 5 倍安い。**

| アセット | プラットフォーム | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.4-macos-arm64.tar.gz` | macOS arm64 | `98bb3448f8fd085453e2accb26e3ec57fd1ccefc96b16ca1d5e33fb815cfaac0` |
| `deploy-manager-1.2.4-winx64.tar.gz` | Windows x64 | `20f8f07db69a56e1e3c72f8a6b14c3626daeaad3d979e13bdf10debc9e2da35d` |

> **⚠️ 旧 beta から更新**：`--update` でコーパス/メモリを保持。上書きインストールしないでください。

## 1.2.3 からの変更

### 1) 自動継続：進展がなければ停止

- `MaxIdleRounds`（既定 **2**）：連続 2 ターンで**ツール結果も終局もない** ⇒ 停止して終局を要求（`MaxRounds` まで焼かない）。
- 実測：単純な算術が **10 ターン / 104k prompt / 15–18 s** → **4 ターン / 6–12 s**。
- Worker は旧来の意味を維持（`MaxIdleRounds = 0`）。

### 2) 新規インストール公平比較（2026-12-07）

両側とも**新規インストール**、同一プロバイダ・同一モデル `deepseek-v4-flash`・同一 thinking。8 タスク、**N=3**、交互実行。

| 指標（8 タスク中央値） | WB 1.2.4 | OpenClaw（新規） |
|---|---|---|
| 正解 | **24 / 24** | **24 / 24** |
| 実時間合計 | **64.2 s** | 76.5 s |
| prompt token | **223k** | 676k |
| キャッシュ命中 | **96.7%** | 78.2% |
| completion | 9.8k | 5.5k |
| ランタイム負荷 | **1.07 s** 合計 | 非公開 |

> 以前の「3.7 倍遅い」は**大規模コーパスの WB と単一プロジェクトの OpenClaw**を比べた混同でした。詳細は `tools/master-testsuite/RUNS.md` §39。

### 3) 安定性

- 全テスト **1,454 / 1,454**。**beta** のまま、正式版は今月末を予定。

## 検証

- **`release-check` はビルド機の口径**。マシン間ではバイト一致しません。検証側は公開ダイジェスト + 機能等価で確認してください。

## 直リンク

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-winx64.tar.gz
