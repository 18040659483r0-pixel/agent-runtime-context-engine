# Agent Runtime / WhiteBox · **1.4.3**

> English: [RELEASE-1.4.3.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.3/beta/RELEASE-1.4.3.md) · 日本語: [RELEASE-1.4.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.3/beta/RELEASE-1.4.3.ja.md)

> ⬇️ 源码与安装包下载：都在**英文发布页底部 Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.4.3

> **正式版。** 1.4.3 汇总 1.4.2 之后的十三次小迭代（1.4.2.01 ~ 1.4.2.13）——预取配额改成可调公式并给小库兜底、知识树重新生长、权重表按现库重铺并加值域核对、台面跨 session 继承、收尾 L4 发号修正。

本版把「一次长会话还能不能好用」的两个决定项——**预取几条规则**、**知识树怎么重建**——从写死的数字与只进不出，变成可度量、可调的。

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.4.3-macos-arm64.tar.gz | macOS arm64 | 287a5d519d4b53fc9dfd8ead197ed90e2b8cebf705330ed2a20a8158c17a4b76 |
| deploy-manager-1.4.3-winx64.tar.gz | Windows x64 | 26b7a62144d66f0ba902fba39b366be22bea713659b7c5355bad3fb28bbb8c30 |

**升级？** `dotnet wcm.dll update --target 你的目录 --yes` 会保留 workspace / config / 密钥 / 用户扩展。升级不会改写你工作区里的任何内容。

## 自 1.4.2 起的改动（1.4.2.01 ~ 1.4.2.13 合并）

### 1) 预取配额变成可调公式（1.4.2.01 ~ 1.4.2.03、1.4.2.10 ~ 1.4.2.12）

- **出厂默认不再是写死的条数**：初始 0/0，随库长由收尾按两个可用 `/quota` 设的名字重算 —— `context-tasks`（默认 10）与 `prefetch-coverage`（默认 50，1~100）。配额 = `ceil(L3 条数 × 覆盖率 ÷ 上下文任务数)`。
- **显式 `PrefetchQuota` 压过公式**：`config.xml` 里设了多少就生效多少，配额账本跟着记。
- **小库保底**：L3 有 1~13 条时至少给 1 条（有规则就不该按 0 条取）；14 条起回原公式，并断言它恒严格小于 L3 条数的 75%。
- 命中率自动升降死代码已删；部署模板 50 → 5。

### 2) 知识树重新生长（1.4.2.02、1.4.2.05）

- **`--kn-regrow`**：自下而上抽象重建（L4 → L3 → L2 → L1），18 态事务：预检 fail-closed、备份逐件验证、staging 候选稿、原子提交并重建派生层、整体回滚与检查点续作。
- **权重表按现库重铺**（`--kn-weights`，表版本 3）；读入时逐值核对本层值域，旧表头配新刻度值会被拒而不是静默折算；新增 `CompareWithTree`。
- **权重初始档改为本层一半**（50%：5000 / 500 / 50 / 5）；上下文视图权重标签带本层百分比（唯一实现）。

### 3) 台面跨 session 继承（1.4.2.08、1.4.2.09）

- **`reset` 保留白板（R4）与草稿（R5）**，不再清台面；协议第 9 条随之改口径，协议文本 v147 → **v148**。

### 4) TUI2 与收尾（1.4.2.07、1.4.2.11、1.4.2.13）

- **复制不再吞掉自动折行**：渲染层给每条可见行记「是不是终端折出来的续行」，复制粘贴不再凭空多出换行。
- 决策文字改水蓝高亮（加深）。
- **收尾 L4 发号改用「库里该短名已有最大号 +1」**，不再用条目在源文件里排第几 —— 源文件重排、增删、重号都不会再撞号或跳号。

### 5) 测试隔离

- 新增 `InstanceState.Scoped(root)`：只对当前调用流程临时覆盖 state 根、用完还原；`SandboxFenceTests` 改用各自的临时根 —— 此前并行跑时它会读到别的用例刚设的进程级根，对方收摊删临时目录时就会炸（`DirectoryNotFoundException` / `UnauthorizedAccessException`）。

## 验证

- macOS arm64：`dotnet build` 0 错；**1711 条测试全过、0 失败、0 跳过**（并行跑两遍）；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；部署管理器套件 **22/22 PASS**；两个包 `release-check` 均 PASS（包内 TUI2 与当前源码重编逐字节一致）。
- Windows x64：win-x64 包 `release-check` PASS；win-x64 交付树已同步到 1.4.3（源码 + `whitebox/app/{tui,cli}`），新二进制在 Windows 机器的隔离目录里跑过，全程未触碰正在运行的两个实例。