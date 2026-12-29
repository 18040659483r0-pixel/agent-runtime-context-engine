# Agent Runtime / WhiteBox · **1.4.1（beta）**

> English: [RELEASE-1.4.1.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.md) · 日本語: [RELEASE-1.4.1.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.1/beta/RELEASE-1.4.1.ja.md)

> 下载：发布页 → Assets。

> **测试版（beta）。** 1.4.1 预告 1.4.0 之后的五次内部迭代 —— 知识预取重做、工具队列三修、可定制边界、诊断日志。这一版先以预发布形式挂几天，再升为正式版。

**这一版让运行时「可定制，但不丢掉实测出来的最优默认值」：新增工具上限配置节、未知配置键当场报错、配置结构版本号加迁移钩子、预取配额 100 → 50 与收尾提议阈值 80% → 60% 都可配置（协议 v143）、网络工具可配出网代理、诊断日志按需开启。知识预取系统按显式表态重做（`[KF]`）、开任务时先装最多 8 条 L4、候选改为动态。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.4.1-macos-arm64.tar.gz | macOS arm64 | 0e600a5456a8e7599cb2fcb950c215be8af5f3927403a4ec5a47a22118ff89ea |
| deploy-manager-1.4.1-winx64.tar.gz | Windows x64 | 7a30b0792ead42a35afa2bd56ddd2b030cd7837ac731323bc34db35485443481 |

**升级**：`dotnet wcm.dll update --target <目录> --yes` —— 保留 workspace / config / 密钥 / 用户扩展。

## 相对 1.4.0 的变化（合并 1.4.0.01 ~ 1.4.0.05）

### 1) 知识预取系统重做（1.4.0.01）

- **权重刻度整体 ×10**：L4 10~50（默认 25）· L3 100~500（250）· L2 1000~5000（2500）· L1 10000~50000（25000），步长恒 1；旧版（version 1）的权重表自动迁移。
- **计分只认显式表态** —— 只有 `[KF] +id -id` 算数：已采用 +1 并记一次有效评价、明确不适用 −1、**没表态一律不动**（提到编号不再算命中）。
- **运行时基础预取**：开任务时按「任务词面相关性 → 权重」先装最多 8 条 L4（`[RUNTIME PREFETCH]`）；不足 8 条不凑数。
- **候选改动态**：6 条任务相关 + 1 条从未被评价 + 1 条低权重重试（每 5 个任务一次）。
- **配额冻结 100**（停用按命中率自动升降）；新知识保护（前三次有效评价期间不低于 20）；旧知识救援；新 L4 首次挂父时祖先链各 +1。
- 协议 **v141**（`[KF]`）与 **v142**（技能归属可写在 `[PREFETCH]` 行、`[KF]` 行或单独一行）。

### 2) 工具队列三修（1.4.0.03）

- 执行器给本轮自己的调用留位（每轮最多从队列取 budget − 1 个）：此前队列有四个以上时，本轮新调用会被排到队尾，表现为「工具面没回执」。
- 闸门退回仍消化队列：退回的只是本轮调用，上一轮积压照常往前走。
- 「继续」（继续 / 请继续 / 接着 / continue / next …）不再切成新任务生命周期。

### 3) 可定制边界（1.4.0.04）

- **工具上限配置节**（`<ToolLimits>`）：`MaxReadLines`、`AbsoluteMaxReadLines`、`MaxListEntries`、`MaxOutputChars`、`ExecTimeoutSeconds`、`AbsoluteMaxExecTimeoutSeconds`、`MaxApprovalLines`、`MaxReceiptChars`、`MaxCommandEchoChars`。出厂值是实测出来的最优，改之前先读 `docs/CONFIG.md`；越界报错，不静默夹。
- **未知配置键 fail-closed**：不认识的元素与属性会被收集并报错（把 `<Model>` 打成 `<Modle>` 不再静默回落默认值）；已知遗留键（Frozen 下的 `<Domains />`）接受但不使用。
- **配置结构版本号 + 迁移钩子**：缺省为 1；比本版还新的配置报错，不猜。
- **预取配额 100 → 50 且可配**（`<Knowledge><PrefetchQuota>`，上限 1000）。
- **收尾提议阈值 80% → 60% 且可配**（`ContextBudget.ProposeRatio`）；**协议 v143** 正文、文档副本、指纹表与测试断言一起同步。
- **网络工具可配出网代理**（不配 = 与旧版逐字节相同）。
- 新增 **`docs/CONFIG.md`**：哪些能改、合法区间是多少、为什么默认值别乱动。

### 4) 诊断日志（1.4.0.05）

- 新增 `<Logging>` 配置段：`Level` = `off`（缺省）/ `error` / `warn` / `info`，`File`（相对路径按 config.xml 所在目录解析）。`RuntimeLog` 把宿主侧诊断行追加进文件；**缺省空跑**（与上一版逐字节相同）；写失败绝不抛；级别写不认识的词在加载配置时当场报错。

### 5) 版本号抬升与测试套件修复（1.4.1）

- 五处版本号同步 1.4.0.05 → **1.4.1**（`Directory.Build.props`、`DeployManager.cs`、`suite.xml`、`DEPLOY.md / .zh-CN.md / .ja.md`）。
- **修好技能读取摘要** —— 用多行 `exec` 命令（路径放在 shell 变量里）读 SKILL.md 时曾认不出来，TUI 摘要行因此不显示读过的技能；扫描器现在看整段命令并展开简单的 `NAME=value` 赋值。
- 新增 **/quota 指令**：`/quota` 看当前每任务预取配额；`/quota <n>`（10~1000）当场生效并写回 config.xml 的 `<Knowledge><PrefetchQuota>`。
- **wcm 部署模板补齐**：`config.deploy.xml` 增 `<Knowledge><PrefetchQuota>50</PrefetchQuota>`、`<SchemaVersion>1</SchemaVersion>`、`<Logging><Level>off</Level></Logging>`、`<ToolLimits />`。
- 部署管理器套件：模拟服务那条用例现在给 `wcm config` 传 `--yes`，套件的子进程启动也改成重定向标准输入。失败根因：子进程继承了终端输入，`Console.IsInputRedirected` 为假，于是 `wcm config` 弹出交互提问、把一个杂字符 0x01 写进了 `config.xml` → XML 存盘抛错 → 返回码 2。

## 验证

- macOS arm64：`dotnet build` 0 错误；1,667 条测试 0 失败 0 跳过；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；部署管理器套件 22/22 PASS；两个安装包 `release-check` 都通过（包内二进制与按当前源码重编逐字节一致）。
- Windows x64：交付树更新到 r2343；部署出来的 `app/tui` 为 1.4.1，在那台 Windows 机器上 TUI2 `--selftest` PASS。