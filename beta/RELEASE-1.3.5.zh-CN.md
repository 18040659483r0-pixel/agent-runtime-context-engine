# Agent Runtime / WhiteBox · **1.3.5（beta）**

> English: [RELEASE-1.3.5.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.md) · 日本語: [RELEASE-1.3.5.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.5/beta/RELEASE-1.3.5.ja.md)

> 源码与安装包下载：英文发布页底部 Assets → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.5

**协议 v132：意图与结果拆成原文 + 自定义版 · `/original` 开关 · think 全程开启、每轮各自成块 · 四层分层知识权重并沿完整祖先链同步 · 知识下钻指针补回。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.5-macos-arm64.tar.gz | macOS arm64 | df816951a4e711a4df54e4575dec812da36fe1aca2925d62ad09fb7eb9dd1038 |
| deploy-manager-1.3.5-winx64.tar.gz | Windows x64 | 314c5000124e1e14929ff4e35f9a264843b9291e1ade50bdab1d943d83836bac |

**升级？** `dotnet wcm.dll update --target <dir> --yes`，保留 workspace / 配置 / 密钥 / 用户扩展。

## 自 1.3.4 以来的变化

### 1) 意图 / 结果拆成原文与自定义版两层（协议 v132）

- 协议第 21/22 条改为每轮两条意图：`[PLAN-RAW]`（模型原话，不被 SOUL 等头部文件改写）与 `[PLAN-CUSTOM]`（可自定义版，默认白话）；结果同法 `[RESULT-RAW]` / `[RESULT-CUSTOM]`。旧 `[PLAN]` / `[RESULT]` 降为原话侧兼容别名。
- TUI2 卡片：每轮画意图与结果；**原话两行默认隐藏**，敲 `/original on|off`（不带参数切换）才显示，改完立刻重画卡片。

### 2) think 全程开启、每轮各自成块、带消耗词数

- 思考档位不再只限首轮：续跑轮与运行时提示轮同样带 `reasoning_effort`。
- 每轮 think 摘要是该轮区块里的独立一块（不再全拼到卡顶）；逐字动画按事件锚逐轮推进。
- 每个 think 块尾部带灰字括号 `思考 N tok` —— 优先取上游 `reasoning_tokens`，未报则按思考原文长度估算。

### 3) 决策报告页脚：新增词数拆开

- `+N new tokens（未命中输入 X + 输出 Y）` —— 此前只给一个合计数，与顶栏「上下文总计」对不上。

### 4) 知识下钻指针补回

- 常驻 L1 每条带 `下钻：L2-…`（直接子号）；按编号装载非 L4 节点时正文带 `next: L3-…` / `next: L4-…`（只带一层）。模型这才点得中精确 L4 编号写 `[PREFETCH]`。

### 5) 四层知识权重：分层刻度 + 沿祖先链同步

- 一张 `knowledge/weights.xml` 管 L1~L4；**每上一层跨 10 倍**：L4 1~5（默认 3）· L3 10~50（30）· L2 100~500（300）· L1 1000~5000（3000）；步长恒为 1。
- 一个 L4 的命中 / 未命中 / 补救会沿**全部祖先**（L3/L2/L1，可能有多个）同步 ±1；同一份只追加的 `weights-history.xml`。
- 预取上限 8 → 100。
- 顶栏不再显示 `this task N tok`（Tab 页上下文合计与决策报告页脚已覆盖）。

## 验证

- `dotnet build` 通过；`dotnet test` macOS 1588/1588（沙箱围栏一条并行偶发、单跑通过）；TUI2 `--selftest` PASS。
- `release-check` 两包均 PASS（包内 TUI2 与当前源码重新构建逐字节一致）。
- 部署套件 macOS 包 D1~D8 全 PASS。
