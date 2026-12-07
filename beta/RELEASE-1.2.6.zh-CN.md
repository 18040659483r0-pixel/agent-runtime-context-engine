# Agent Runtime / WhiteBox · **1.2.6 (beta)**

> English: [RELEASE-1.2.6.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.md) · 日本語: [RELEASE-1.2.6.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.6/beta/RELEASE-1.2.6.ja.md)

> ⬇️ 下载：发布页底部 Assets。

**收尾阈值可配置（默认 80%）；每轮把真实上下文用量告诉模型；TUI 显示实测值而不是估算。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.6-macos-arm64.tar.gz` | macOS arm64 | `1ba59a6151aeef611e847b78854af2385dec97eab09467f174d4511989b26cf8` |
| `deploy-manager-1.2.6-winx64.tar.gz` | Windows x64 | `93182edd48af01e98ef57e0daaee7790410559eee81809340274a1775dec2733` |

> **升级**：用 `--update` 保留语料/记忆；不要覆盖安装。

## 1.2.5 之后

### 1）阈值可配置（默认 80%）

- 独立配置节：`<Policy><ContextBudgetRatio>0.80</ContextBudgetRatio></Policy>`（5%–95%）。
- `/budget` 显示上一轮实测 prompt / 窗口 / 百分比与当前阈值。
- `/budget 85` / `/budget 0.85` / `/budget reset` 写 config；**只在下一条流生效**（当前流保持旧值，缓存与语义不被中途改）。

### 2）模型每轮能看到真实读数

- **新流**：注入 `[budget policy]`（阈值 + 「只认运行时读数」）。
- **每轮**：在用户输入前插入一条 `[budget] last prompt … / window … = …% · threshold …%` system 行（用户正文一字不动）。
- 协议 **v125** 新增第 28 条：默认 80%、`/budget` 语义、不得自行估算。

### 3）TUI 显示实测上下文

- “当前上下文合计”改用 **provider `usage.prompt`**（与 80% 判据同源），不再用 `bytes/4`；中文不再低估（如显示 729k，实际 863,767 = 86.4%）。

### 4）验证

- 全量 **1,459 / 1,459**；协议 **v125**（28 行 / 29,513 字符 / 7,379 token，预算 ≤7,500）。
- winx64 已端到端验过（标题、`/budget`、新流生效、Hint、repair）。
- 仍是 **beta**；正式版计划本月底。

## 直链

- macOS arm64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-macos-arm64.tar.gz
- Windows x64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.6/deploy-manager-1.2.6-winx64.tar.gz
