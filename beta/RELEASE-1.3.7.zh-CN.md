# Agent Runtime / WhiteBox · **1.3.7（beta）**

> English: [RELEASE-1.3.7.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.7/beta/RELEASE-1.3.7.md) · 日本語: [RELEASE-1.3.7.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.7/beta/RELEASE-1.3.7.ja.md)

> 下载：发布页 → Assets。

**协议 v135/v136：skill 规范写进协议区 · 知识闸门装在起跑线 · 预取配额随命中率动态调整 · 补救权重阶梯 · 技能名紫罗兰色 · 编辑框上方会话摘要。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.7-macos-arm64.tar.gz | macOS arm64 | 0d83195d8bcd5333dc1ec4c67f51ac4895083bfde7ef73e69d8e724057c08856 |
| deploy-manager-1.3.7-winx64.tar.gz | Windows x64 | 09505afe56a6bc41fd568fdda15076ccedfcc6d714448e7d8c9b725b2937b1cb |

**升级**：`dotnet wcm.dll update --target <dir> --yes` —— 保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.6 以来的改动（合并 1.3.6.01 ~ 1.3.6.07）

### 1) 知识闸门：没取过知识不许动手

- 新增 `KnowledgeGate`：本任务**一条知识都没装入**而这一轮又要调用工具 ⇒ **本轮工具不执行**（整轮退回），退回时列出可照抄的 L2 候选编号。
- **每个任务单独查**：上一个任务做过的预取不算这个任务的（判据是「本任务有没有做过一次预取动作」，而不是「有没有 Knowledge 事件」——同一编号一个会话只装一次）。
- 同一任务最多拦 3 次，之后放行（防死锁）。只在配置了知识树时启用。
- 「还没预取」的提醒现在带上可照抄的候选编号与本任务配额。

### 2) 预取配额随命中率动态调整

- 每任务预取上限（`knowledge/prefetch-quota.xml`，默认 100，夹在 10~100）。
- 每个任务结束后按该任务的命中率调：**低于 50%** 下修一档（×0.75 向上取整）；**高于 75%** 上修一档（×1.25 向上取整）；居中不动；N/A 不动。

### 3) 补救权重阶梯

- 被补救的那一条**直接置到本层天花板**（L4 5 / L3 50 / L2 500 / L1 5000）。
- 祖先按距离折半抬（d=1 ⌈离顶差距÷2⌉、d=2 ÷4、d=3 ÷8），封顶。重复补救逐次逼近但祖先永不满。
- `WeightDelta` 带 `Distance`；`weights-pending.xml` 写 `dist`（缺省 0）。

### 4) 技能名紫罗兰色

- 新增 `StyleRole.Skill` = 紫罗兰 `#A78BFA`（256 色 38;5;141；16 色兜底 95）。
- 自动上色器认 `skill.xxx.yyy`（≥2 个点），`skill.md` 这类文件名不算。

### 5) 协议 v135 —— skill 规范（第 31 条）

- 把 WB 兼容 skill 的规范写进协议：必填 `when_to_use`（唯一会注入流的那一行）与 `maintainer`（单一维护者，其余只读）；创建 / 吸收用户下载的 skill / 使用规范；若加载到的 skill 全是兼容件，提示用户一步修到原生模式。

### 6) 协议 v136 —— 预取那句写强

- 每个任务**第一步、动手前**先写 `[PREFETCH]`；没加载知识就调工具会被拦退；配额由历史命中率自动调整。

### 7) 编辑框上方的会话摘要

- 编辑框上方两行灰字，随 session 更新：已全量加载的技能（带名字）· 已装入知识数 · 新知识（踩坑）· 新决策。`/reset` 之后计数变成 `-`。

### 8) 部署管理器：按现有知识库补权重

- `wcm update` 遇到「有知识库但缺 `knowledge/weights.xml`」的旧部署时，**按该知识库自己的节点现算默认权重**（L1 3000 / L2 300 / L3 30 / L4 3）；已有权重绝不覆盖。

### 9) 读回执修复等

- `ContextView.ReadPathOf` 两种 read 回执都认（整份 `read path: …`；分段 `read limit: N` + `path: …`），分段读过的 SKILL.md 现在显示「已全量装载」。
- 仓库根不再写死「上溯 5 层」（改成往上找到 `AgentRuntime.slnx`），产物被挪走后测试不再误红。
- 坑集派生件保持同步。

### 验证

- 单元测试：**1612 通过 / 0 失败**。
- TUI2 `--selftest`：151 条断言通过。
- 两个包由同一份源码重新发布并逐字节比对（`release-check` PASS）。
