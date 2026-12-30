# Agent Runtime / WhiteBox · **1.4.2**

> English: [RELEASE-1.4.2.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.2/beta/RELEASE-1.4.2.md) · 日本語: [RELEASE-1.4.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.2/beta/RELEASE-1.4.2.ja.md)

> ⬇️ 源码与安装包下载：都在**英文发布页底部 Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.4.2
> 本页只是说明；打不开就用文末直链。

> **正式版。** 1.4.2 汇总 1.4.1 之后的十次小迭代（1.4.1.01 ~ 1.4.1.10）——知识权重治理重做、低权重规则的修复流水线、对外公开文档三语化。

**本版重做了「知识库怎么保持有用」这件事。运行时现在预取的是规则（L3）而不是原始证据（L4）；权重在每个层内跨十倍（步长 1 / 10 / 100 / 1000）；只有两类运行时会改权重的事件（缺了一条规则；规则照做了仍然出错）；节点的状态与权重分开记；权重太低的规则会进入一条分步修复流水线 —— 工作包、判决、带备份的应用、情景考卷、判卷。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.4.2-macos-arm64.tar.gz | macOS arm64 | 424a432a2704c6b2258731888437de5cf9c836f336338c74702478414e9729a0 |
| deploy-manager-1.4.2-winx64.tar.gz | Windows x64 | 28c1d53c8b0bc8bf193dfff257d74ed80d517885ff23b0952ea06ae16ccf81ed |

**升级？** `dotnet wcm.dll update --target 你的目录 --yes` 会保留 workspace / config / 密钥 / 用户扩展。升级不会改写你工作区里的任何内容。

## 自 1.4.1 起的改动（1.4.1.01 ~ 1.4.1.10 合并）

### 1) 知识权重：十进刻度、L3 成为运行时单元（1.4.1.05、1.4.1.08）

- **每层刻度放宽到十倍**：L4 1~10（默认 5）· L3 10~100（55）· L2 100~1000（550）· L1 1000~10000（5500）；反馈步长按层递进（1 / 10 / 100 / 1000）。旧权重表（第 2 版）自动折算迁移，层内分段线性。
- **L3 成为运行时消费的那一层知识**：内置预取每任务挑最多 8 条规则；L4 证据不再默认加载，要用时用 `[KN]` 点名取。
- **权重事件账本**（`knowledge/weight-events.xml`）：只有两类事件会改权重 —— 库里明明有那条规则却没预取、于是栽了（上调）；预取了、也照它做了、还是错（下调）。同一任务 + 同一规则 + 同类事件只结算一次，重试不重复记。每次事件都记下 L3 / L2 / L1 的调整前、调整量、调整后。
- **节点状态与权重分开**（`knowledge/node-status.xml`）：Draft / Active / NeedsReview / Retired，缺省 Active；预取只取 Active。
- **低权重清单**（`--kn-governance`）：列出权重低于 30 的 L3 规则，连同它名下每一条 L4 证据（只读）。
- **两库标准定义**：知识库定义升到第 2 版，1.4.1 起生效。

### 2) 分三段修复低权重规则（1.4.1.06、1.4.1.07、1.4.1.09、1.4.1.10）

- **工作包**（`--kn-remediate`）：把那条 L3 规则连同它全部 L4 证据与权重历史打包出来（只读）。
- **按判决应用**（`--kn-apply-verdict`）：改写 / 退役 / 暂不改。先备份，再改，改完重建派生层，校验红了整份回滚，绿了写差异报告。`--kn-batch N` 分批执行并写检查点，断了接着来、已做过的跳过。
- **情景考卷**（`--kn-simulate`）：题目只取证据里的现场描述加待验规则，**答案另封一份、不进题面**；另出判决单骨架，每条预填「暂不改」。
- **判卷**（`--kn-score`）：看作答覆盖了多少答案要点（门槛 0.30），按规则汇总，写判卷报告 `simscore-日期.xml`。

### 3) 协议 v145：预取说的是 L3

- 协议第 5 条现在写的是：运行时预取最多 8 条相关 **L3** 规则，L4 用 `[KN]` 点名取。版本从 144 升到 **145**；正文指纹已登记，字数断言同步（32 行 / 35,658 字符 / 8,915 token）。

### 4) 名字配额与对外公开文档三语化（1.4.1.01 ~ 1.4.1.04）

- **`/quota 名字 值`** 管四处上限（number-l4、turn-task、idle-task、minute-task），用户与远端 AI 共用同一张表。
- **七个目录的说明书现在都有英文、中文、日文三份**；新增 **`wb-cli verify`**，一条命令跑完「编译 → 整套单元测试 → 界面自检」。

### 5) 部署管理器

- 给旧工作区补权重表时，现在写的是新的十进刻度（第 3 版），种子模板也同步换新。
- 部署管理器测试套件 D4 那条断言，现在接受部署器**有意**写成的相对密钥路径（这样整个安装目录搬走也不断）。

## 验证

- macOS arm64：`dotnet build` 0 错；**1,700 条单元测试，0 失败，0 跳过**；TUI2 自检 PASS；`wcm selftest` 17/17 PASS；部署管理器套件 **22/22 PASS**；两个包的同源校验都 PASS（包内界面程序与重新编译的源码逐字节一致）。
- Windows x64：win-x64 包同源校验 PASS；Windows 交付树已同步到 1.4.2，那台机器上部署的界面程序自检 PASS。

## 直接下载

- **macOS arm64**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.4.2/deploy-manager-1.4.2-macos-arm64.tar.gz
- **Windows x64**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.4.2/deploy-manager-1.4.2-winx64.tar.gz
- **校验和（macOS）**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.4.2/deploy-manager-1.4.2-macos-arm64.tar.gz.sha256
- **校验和（Windows）**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.4.2/deploy-manager-1.4.2-winx64.tar.gz.sha256
- **发布页**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.4.2
