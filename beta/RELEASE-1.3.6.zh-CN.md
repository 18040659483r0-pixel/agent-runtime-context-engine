# Agent Runtime / WhiteBox · **1.3.6 (beta)**

> English: [RELEASE-1.3.6.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.md) · 日本語: [RELEASE-1.3.6.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.6/beta/RELEASE-1.3.6.ja.md)

> 下载：发布页 → Assets。

**协议 v134：技能册按条注入 · 预取机制修通（L2/L3 号可写、自动展开到 L4）· SHIFT+TAB 技能册清单与配色 · 焦点复位修复。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.6-macos-arm64.tar.gz | macOS arm64 | c2a89cd5d54cd6505d0fdf7b5ffc8a113e6cd97a1087f842a3496d8db316857b |
| deploy-manager-1.3.6-winx64.tar.gz | Windows x64 | 1a50425e29d8b969fb64ae6eed513196b419879342098eafe29ffc4924b3fe69 |

**升级？** `dotnet wcm.dll update --target <dir> --yes` —— 保留工作区 / 配置 / 密钥 / 用户扩展。

## 相对 1.3.5 的变更（合并 1.3.5.01 ~ 1.3.5.04）

### 1）reset 后顶栏不再显示旧会话数字

- `/reset`、`/start` 现在会清掉「最后一次送出的组装结果」缓存（`SentContext`）。
- 本进程还没发出过一轮时，区栈各段、上下文合计、缓存命中一律显示 `-`，不再退回预览估算。
- 新三语文案 `ContextTotalNone`。

### 2）技能册按条增量注入（协议 v133）

- 会话开场把 `runtime-skill-knowledge.md` 的条目逐条写成 Hint：`[技能] <id> · <名字> — 何时读：<when_to_use> · 地址：<entrypoint>`。
- **同一会话里一个技能的描述只进上下文一次**；记住已注入 id，每轮结束只补新出现的。reset / start 时清空。
- 11 条技能全补 `when_to_use`；新增共用解析器 `AgentRuntime.Core/Skill/SkillRegistry.cs`。
- 新配置 `local_copy_note`：只有 SecureLink / RemoteToolFace 走 `-local` 副本（D-0080）。

### 3）SHIFT+TAB 上下文视图：技能册清单与配色

- 技能段成为**技能册清单** —— 每行 `序号. id · 名字 — 何时用 · 地址 · 状态`。
- 三态：`名录已装载`（描述已注入）/ `已全量装载`（模型真读过那张 SKILL.md）/ `尚未装载`。
- 配色：状态灰色括号（同 think tokens）、知识编号意图色（`[[attentionstrong]]`）、尾括号（时间戳）灰（`[[dim]]`）。

### 4）协议 v134：预取机制真正启动

- 第 5 条改写：任务开工写 `[PREFETCH]` —— **L4 编号最准，写 L2/L3 编号也行**（运行时自动展开到其下 L4）。
- 选择逻辑接受 L2/L3 编号，沿知识树展开到 L4。
- 任务还没预取过 ⇒ 每任务一次 Hint，告诉模型怎么写。
- 为什么：此前事件流里 0 条 `[PREFETCH]`、0 条 `[KN]` —— 入口从没启动。L4 编号不在常驻前缀里（下钻只到 L2），模型写不出来。权重（1668 条 L4 全为默认 3、地板 1）从来不是问题。

### 5）预取「命中」判定放宽

- 预取之后，回复里**点名该 id** 或**提到那条知识的标题**（如「坑 455」，从装入正文首行抽）都算命中。
- 两样都没有 ⇒ 仍算没用。补了两条回归测试。

### 6）焦点复位修复

- `SessionLifecycle.ClearFocus` 不再把 `Focus.Cleared` 永久置 true（原先只有 `/start` 会清它）。
- 所以 `/reset` 之后不 `/start` 直接继续，焦点照常生效；补了回归测试。