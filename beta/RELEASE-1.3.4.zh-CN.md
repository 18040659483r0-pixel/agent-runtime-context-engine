# Agent Runtime / WhiteBox · **1.3.4（beta）**

> English: [RELEASE-1.3.4.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.md) · 日本語: [RELEASE-1.3.4.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.ja.md)

> 源码与安装包下载：英文发布页底部 Assets → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.4

**内置 Anthropic API 协议（API Key 鉴权）与按代际的思考口径；TUI2 上下文视图；部署向导能选 Anthropic。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.4-macos-arm64.tar.gz | macOS arm64 | 003c0c13a956c37c131be23789139301aba04a5326d9c438a074e5d560ed6199 |
| deploy-manager-1.3.4-winx64.tar.gz | Windows x64 | 6220327cf77b76a9e55a92c85e56c36bef6d89177952a8dc4b566924d99bde52 |

**升级**：`dotnet wcm.dll update --target <目录> --yes`，保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.3 以来的改动

### 1) Anthropic Messages API 协议 —— API Key 鉴权，内置

- 新协议 `anthropic-messages`（`POST {base}/v1/messages`），只在 `config.xml` 里靠 `<Provider>` 选择。BaseUrl 带不带 `/v1` 都归一到 `/v1/messages`（不会拼出 `/v1/v1`）。
- 鉴权头：`x-api-key`（默认）/ `bearer` / `both`；`anthropic-version` 可配（默认 `2023-06-01`）；可选 `anthropic-beta` 与网关自定义头。
- 请求编解码：system 抽到顶层 `system` 字段；内容块 text / thinking / `tool_use` / `tool_result` 原样往返（含 `thinking` + `signature`）；工具映射为 `input_schema`；`stop_reason` 归一；四项用量计数（`input_tokens`、`output_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` —— 缓存命中不算新增输入）。
- 流式（SSE）状态机：具名事件、按 content-block 下标分槽、`input_json_delta` 先缓冲到块结束再解析；乱序或坏片段降级为提示、不崩流。
- 错误处理：401/403/404/400 不重试；429 与 529 按 `retry-after` 退避重试；SSE 断流归一为结构化错误。
- **验证状态：仅离线夹具。** 34 条回放夹具在 macOS 与 Windows x64 都通过；维护者手里没有 Anthropic 的 API Key，**从未真正发过一次请求**。如果你能验证，欢迎一试 —— 开一个 issue，附上你的 provider 配置段与运行结果。
- 启用方式（config.xml）：

    <Provider>anthropic-messages</Provider>
    <BaseUrl>https://api.anthropic.com</BaseUrl>
    <Model>claude-sonnet-4-5</Model>
    <ApiKeyEnv>ANTHROPIC_API_KEY</ApiKeyEnv>

### 2) Anthropic 思考口径按模型代际，会话内锁定

- 默认一律 **low**。
- 新代际（Claude 4.6 / 4.7 / 5.x / Fable）走自适应思考（`thinking: {type: "adaptive"}`）+ 力度档（`output_config: {effort: "low|medium|high"}`），**不发** `budget_tokens`。
- 旧代际（Claude 4.5 及更早）只给静态 low 预算（`thinking: {type: "enabled", budget_tokens: 1024}`，恒小于 `max_tokens`）。
- 档位**会话内锁定**（`LockThinkingInSession` 默认 true）：运行期 `/think` 被拒 —— 改顶层参数会让缓存好的前缀整段失效。要改走 `wcm config --think ...` 或手改 `config.xml`，然后重启。

### 3) 部署管理器 —— 能选 Anthropic、能设思考档

- `wcm setup` 现在是三个 provider：DeepSeek 官方、**Anthropic 官方（claude-sonnet-4-5）**、自定义 OpenAI 兼容。非交互用 `--protocol anthropic|openai-compatible`。
- 向导对 Anthropic 写 `ThinkingLevel` + `LockThinkingInSession`（OpenAI 兼容仍写 `ReasoningEffort`）。
- `wcm config --protocol anthropic --think low|medium|high` 可改已有安装而不重装。

### 4) TUI2 上下文视图（Shift+Tab）

- Shift+Tab 打开只读视图：常驻的 L1 法则、本会话按需装入的节点、读过哪些技能卡、焦点一节。

## 验证

- 全量单测：macOS **1570 通过 / 4 条已知环境性失败**（安全网关 2 条、UTF-8 locale、macOS 软链接范围闸）；Anthropic 夹具 **34/34**。
- `Tui2 --selftest` PASS · `release-check` 两包 PASS（包内 TUI2 与本次源码构建逐字节一致）。
- 部署套件：全项 PASS（包完整性、从包一键部署、update 保留数据、回退、TUI 自检）。
- 协议：**v130**（未变）。
