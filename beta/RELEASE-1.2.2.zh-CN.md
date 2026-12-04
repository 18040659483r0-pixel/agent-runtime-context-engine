# Agent Runtime / WhiteBox · **1.2.2 (beta)**

> English: [RELEASE-1.2.2.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.md) · 日本語: [RELEASE-1.2.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.2/beta/RELEASE-1.2.2.ja.md)

> ⬇️ **源码与安装包下载**：都在**英文发布页底部 Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.2.2
> 本页只是中文说明；打不开时用文末直链。

**运行时现在可以安全地交给外部操作者：本地模型停跑、输入锁定，每一步都以两行显示在界面上。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.2-macos-arm64.tar.gz` | macOS arm64 | `cb70318ddc57e521ec8bcf9ba72fbfd5b6d3e042e0c06fac8be39cb9423beb24` |
| `deploy-manager-1.2.2-winx64.tar.gz` | Windows x64 | `d2d619efd9290688c3047f0fb06acfb4a86512026d3486b3a6935450b098b964` |

> **⚠️ 从旧 beta 升级？** 为了保留语料 / 记忆（`whitebox/workspace`），请用 **`--update`**：
>
> ```bash
> dotnet wcm.dll setup --target <安装目录> --update --yes
> ```
>
> 升级**不要**用 `--force` / “覆盖”。

## 1.2.1 之后改了什么

### 1）受控模式：可以把整台机器交出去，但交得安全

- 新增 agent 专用工具 `remote_control_mode`：`state=on` 打开本机 IPC 端点，**同时让本地模型停跑**（不开新轮、输入锁定）；
  界面上只显示远程请求与回执，逐行排列。
- **退出只能由人**：`⌘ESC`（macOS）/ `Ctrl+ESC`（Windows），或连按两次 `Esc`；退出即关闭端点、本地模型恢复。
- **为什么**：本地模型正在跑时，外部请求不能插进来。两种所有权互斥。

### 2）运行时远程工具面（本机 IPC）

- 外部 skill 用真实工具名（`read` / `exec` / `web_fetch` …）投递到 `~/.agentruntime/remote-tool/face.sock`
  （4 字节长度帧 + XML）；回执带同一个请求 id；TUI2 显示 `RUNTIME 远程工具指令` / `RUNTIME 工具回执`。
- 外露十个工具（`read list write edit exec` + 五个网络工具）；`index` / `scope` / `remote_control_mode` 不外露。
- 错误码是封闭集（`GATE_CLOSED`、`LOCAL_TURN_ACTIVE`、`BAD_REQUEST`、`BAD_TOKEN`、`UNKNOWN_TOOL`、
  `TOOL_NOT_EXPOSED`、`INVALID_ARGS`、`POLICY_DENIED`、`SCOPE_DENIED`、`TOOL_FAILED`、`INTERNAL`）。

### 3）执行范围由 runtime 判

- 新增 `<RemoteFace>` 配置：`RestrictPaths/AllowedRoots` 与 `RestrictCommands/AllowedCommands`。
- 文件类必须落在允许根下；`exec` 按程序名判；限制打开但清单为空 ⇒ **全拒**（fail-closed）。
- 越界返回 `SCOPE_DENIED`；缺参数返回 `INVALID_ARGS`（不再假装成范围拒绝）。
- 默认宽松（沿用既有安全判定），不破坏现有流程。

### 4）TUI2 字号

- `Ctrl + 滚轮` / `Ctrl + ↑/↓`（或 `/font +|-`）逐级调整；每次都有 `RUNTIME 字号` 反馈。
- Windows Terminal 下直接写当前 profile 的 `settings.json` 的 `font.size`（只改该字段，首次留 `.wb-backup`）；
  经典控制台走 `SetCurrentConsoleFontEx` + 读回校验。macOS 按主人决定不实现。

## 验证

- macOS：**1438 / 1438**；TUI2 `--selftest` PASS；`wcm selftest` 17/17。
- Windows x64（独立 export）：**0 红 / 1424 过 / 14 skip / 1438**；`--selftest` PASS；`wcm selftest` 17/17。
- 协议 **v124**（27 行 / 28,785 字符 / 7,197 token）。
- `release-check` 两包逐字节 PASS；部署包测试：mac D1–D7 + D9 PASS，win D1 + D9 PASS。

## 直接下载

- macOS arm64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-macos-arm64.tar.gz
- Windows x64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-winx64.tar.gz
- 校验和：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-macos-arm64.tar.gz.sha256
- 校验和：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.2/deploy-manager-1.2.2-winx64.tar.gz.sha256
