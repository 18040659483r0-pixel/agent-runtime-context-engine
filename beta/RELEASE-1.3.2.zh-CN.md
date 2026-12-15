# Agent Runtime / WhiteBox · **1.3.2（beta）**

> English: [RELEASE-1.3.2.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.md) · 日本語: [RELEASE-1.3.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.ja.md)

> ⬇️ 下载：发布页 → Assets。

**可读的思考摘要、实时账号余额、诚实的上下文窗口。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.2-macos-arm64.tar.gz` | macOS arm64 | `eb6c929747f3b5d4fb291a2ce6ce76e371bf299efb7e34d39f45adbe00d902d4` |
| `deploy-manager-1.3.2-winx64.tar.gz` | Windows x64 | `21d86b16a3d20ba5213e52a736f0a461e44162bbac332d0819e40b243d62f16c` |

> **升级**：`dotnet wcm.dll update --target <目录> --yes`，保留 workspace / config / 密钥 / 用户扩展。

## 1.3.1 以来的变化

### 1）`think` 块：说人话短摘要，且只在用户轮

- 卡片不再显示原始 `reasoning_content`：用户轮拿到 reasoning 后，由一条独立的小模型请求改写成简短平实的摘要（最多 2 句 / 60 字、单行）；摘要失败则留空，**绝不回退原文**。
- 只有**用户提问后的第一轮**请求携带 `reasoning_effort`；工具续跑、报告轮、运行时提示轮一律 **think off**。
- think 正文默认前景色，只有 `think:` 标签高亮（路径/反引号/粗体不再染黄）。

### 2）DeepSeek 实时余额

- 用当前 Key 请求 `GET https://api.deepseek.com/user/balance`（单独请求，不是聊天附带字段）。
- 启动取一次 + 每次用户问答后台刷新一次（8 秒超时、单并发、失败保留上次读数）。
- 显示在 **Tab 信息页**会话行 `think low` 后：`余额 ¥xx.xx`；非 DeepSeek provider 不显示。

### 3）卡片与逐字修复

- 结果行改为显示该轮**正文全文**：`结果：` 只挂首行，续行按标签宽度缩进对齐，`E###` 锚挂末行。
- 文本被替换/追加时重置吐字计时，不再在停顿后成块跳出。
- 全新首启（空 state、无会话指针）也会写入 `session-stream-path` Hint。

### 4）上下文窗口（1M）

- `config.xml` 与部署模板的占位值 128000 改为 **1048576**。
- 启动时向 `GET {baseUrl}/models` 探测模型 `context_window`；拿到覆盖内存分母，拿不到用 config 值。

决策报告、意图、结果仍是远端 AI 原文直出（不做二次改写）；决策报告未动。

## 验证

- 全量单测 **1,526 / 1,526**。
- 部署套件：mac 全套 PASS；win D1+D9+符号 PASS；`release-check` 两包 PASS；两个 `--selftest` PASS。
- 协议区不变：**v127**；主 prompt 字节与冻结前缀未动。

## 升级

```bash
dotnet wcm.dll update --target <安装目录> --dry-run
dotnet wcm.dll update --target <安装目录> --yes
```
