# Agent Runtime / WhiteBox · **1.2.8 (beta)**

> English: [RELEASE-1.2.8.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.md) · 日本語: [RELEASE-1.2.8.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.8/beta/RELEASE-1.2.8.ja.md)

> ⬇️ 下载：发布页底部 Assets。

**「意图 / 结果」两条现在直接显示远端 AI 的原话，运行时不再把它们改写成 120 字白话。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.8-macos-arm64.tar.gz` | macOS arm64 | `18bd4e9abb21094e31b385b5e798ea94c443bec266bef1718afdf0597abeb7e5` |
| `deploy-manager-1.2.8-winx64.tar.gz` | Windows x64 | `f4ba9810f26b7c999d6b8cfe9e355c2652313e7a83af90ccc94acab6dbccf82d` |

> **升级**：`dotnet wcm.dll update --target <目录> --yes`，保留 workspace / 配置 / 密钥 / 用户扩展。

## 1.2.7 之后

### 1）意图 / 结果 = AI 原话

- `[PLAN]` / `[RESULT]` 保留；UI **逐字显示**。
- 协议第 21/22 条不再要求「讲给非程序员听」、`plain-language sentence` 或 `<=120 characters` 的改写。
- 模型漏写时，UI 显示原始正文/工具结果，**不代编摘要**。
- 实时刷卡不变：意图/操作/结果在回合进行中更新。

### 2）决策报告未变

- `[REPORT]` 仍按 1.2.7 的编号版式呈现；本版不改报告渲染。

### 3）部署管理器补强（已包含）

- 替换阶段失败 ⇒ 自动回退（rc=5）。
- `wcm rollback --dry-run` 只打印计划、不写盘。
- 升级前快照建不起来（磁盘/权限）⇒ 在动任何文件之前拒绝更新。

### 4）协议 v126

- 28 行 / 29,447 字符 / 7,362 token。
- 全量 **1,459 / 1,459**；部署套件 **20 / 20**；winx64 发布前已验。

## 升级与回退

```bash
dotnet wcm.dll update   --target <现有部署目录> --yes
dotnet wcm.dll rollback --target <现有部署目录> --list
dotnet wcm.dll rollback --target <现有部署目录> --yes
```
