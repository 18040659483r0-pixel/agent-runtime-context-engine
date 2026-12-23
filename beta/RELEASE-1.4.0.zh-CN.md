# Agent Runtime / WhiteBox · **1.4.0**

> English: [RELEASE-1.4.0.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.0/beta/RELEASE-1.4.0.md) · 日本語: [RELEASE-1.4.0.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.0/beta/RELEASE-1.4.0.ja.md)

> 下载：发布页 → Assets。

**技能层从头到尾变成硬约束：预取那一行必须写明这活归哪个技能管，没答就被闸门退回；干过新地界的活之后，报告必须推荐把它攒成技能 —— 一旦被忽略就下次再提，直到你明确表态。1.4.0 合并 1.3.9 之后的六次内部迭代（协议 v138 → v140），并把两库标准定义的适用上界放开。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.4.0-macos-arm64.tar.gz | macOS arm64 | 6c447f6ed38d4797f6d7900ef7ff71112dc6e4e9c494fb58885831e2148dd173 |
| deploy-manager-1.4.0-winx64.tar.gz | Windows x64 | dfbba8c9f0d570166be9841597cc1d131163cc7494e510e0a24e1bf9d936c2bf |

**升级**：`dotnet wcm.dll update --target <dir> --yes` —— 保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.9 以来的改动（合并 1.3.9.01 ~ 1.3.9.06）

### 1) 协议 v138 —— 预取那一行写明技能归属 ＋ 技能闸门（1.3.9.04）

- `[PREFETCH]` 那一行末尾要写 `skill: <技能 id>`（这活归哪个已登记的技能管），或 `skill: none`（名册里没有对口的 —— 那就明说这是一次新的探索）。
- 没答这一格、或没装知识就调工具，一律被闸门退回；退回时列出候选编号 / 技能名册（含每个技能的 `when_to_use`）。

### 2) 协议 v139 —— 写完 `skill: none` 之后，报告的 next 要推荐把这次探索攒成一个技能（1.3.9.05）

- `skill: none` = 新地界；真干过活之后，在报告的 next 里推荐建技能 —— 说清理由（下次同类少绕弯）、默认由自己维护（非只读）除非你拒绝或只要只读、并提醒这类非常规高优先级指令应进铁则区。
- 预算按「先量后定」：实测 35,065 字符 / 8,767 token ⇒ 上限从 8,700 抬到 **9,000**（声明值与可执行闸门两处）。

### 3) 协议 v140 —— 忽略了就下次再提，直到明确表态 · 技能推荐闸门 · 「叫停」标记（1.3.9.06）

- 用户忽略这条推荐 ⇒ 后续任务的报告再提一次，直到用户明确表态（把表态记下来：往规则变更单文件追加 `[open]` 行，例如「不再推荐」；或遵「仅本会话」）。
- 新增 `SkillSuggestionGate`（Core）：本任务答过 `skill: none` 且真调过工具 ⇒ 报告 next 缺技能推荐就把 `[DONE]` 打回一次，并说清要补什么；`RuntimeHost.TerminalLines` 已接上。
- **叫停**：用户明确说不要再推荐 ⇒ 会话回复里写 `skill-suggestion: off`（仅本会话），或往规则变更单写带该标记的 `[open]` 行（长期）；闸门读到即不再打回。
- 七条测试（`SkillSuggestionGateTests`）：打回 / 放行 / 没答 none 不拦 / 没调工具不拦 / 只打回一次 / 流里叫停 / 铁则里叫停。

### 4) 编辑框上方那行灰字提示随页面切换（1.3.9.01）

- 会话页显示「(按 SHIFT+TAB 进入上下文页面)」，上下文页显示「(按 SHIFT+TAB 回到 会话页面)」；三语同步，旧句废弃。摘要缓存把「是否在上下文页」计入刷新条件 ⇒ 切页那一刻就换字。

### 5) 接续已存在的流时，顶栏区栈一进来就有数（1.3.9.02）

- 接回旧流的那一刻，用一份只读预览（不带用户消息、不调模型、不写盘）算这份流此刻的组装，填进「最后一次送出」缓存 ⇒ 各区 ≈token / 合计 / 缓存命中一进来就显示，不必先问一个。
- 新流 / reset / start 不预填 —— 仍显示 `-`，不拿预览冒充上一会话的读数。

### 6) 「新增知识」改按条数计；决策卡挂新增知识条目编号（1.3.9.03）

- 落盘探针改按条目数计量（坑集 / 发现数二级标题 `## N.`、决策数 `- **D-xxxx**`），并把新增条目的编号写进 LedgerWrite 事件正文。
- 决策卡：知识标记从结果正文挪到意图 / 结果两行的行尾。

### 7) 两库标准定义：适用上界放开（1.4.0）

- `tools/closeout/library-specs.xml` 的两条 v1 定义现在都是 `WbFrom 1.3.9`、`WbTo` 留空（向上开放）。库的结构规范没变，所以不新增 Spec —— 1.4.0 及之后仍挑到 v1，更早的 WB 仍显示「未知」。

### 8) 版本号

- 五处同步 1.3.9.06 → **1.4.0**（`Directory.Build.props`、`DeployManager.cs`、`suite.xml`、`DEPLOY.md / .zh-CN.md / .ja.md`）。

## 验证

- macOS arm64：`dotnet build` 0 错误；单元测试 1,645 条 0 失败（串行跑 `-parallel none`；两次并行各挂一条且不是同一条，单独跑都绿 ⇒ 属并行互相串状态）；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；部署管理器测试套件 22/22 PASS；`release-check` 两包都 PASS（包内二进制与当前源码重新编译逐字节一致）。
- Windows x64：交付树更新到 r2257、实例重启；部署的 `AgentRuntime.Core.dll` FileVersion 1.4.0.0；TUI2 `--selftest` PASS。