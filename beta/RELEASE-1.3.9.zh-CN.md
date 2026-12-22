# Agent Runtime / WhiteBox · **1.3.9（beta）**

> English: [RELEASE-1.3.9.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.9/beta/RELEASE-1.3.9.md) · 日本語: [RELEASE-1.3.9.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.9/beta/RELEASE-1.3.9.ja.md)

> 下载：发布页 → Assets。

**决策库正式进入运行时：SHIFT+TAB 把两座库都显示成树 · 决策条目按层计数（L1–L4 各算各的）· 未覆盖面落进自己的记录库 · `/think` 写回 config.xml，重启仍保持所选档位 · 协议 v137（决策库 + `[UNCOVERED]`）· 版本化的两库标准定义随安装包下发。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.9-macos-arm64.tar.gz | macOS arm64 | e91d082f2dbf0254a5fd9423f93336f1863b342f968701f20ac847346572c491 |
| deploy-manager-1.3.9-winx64.tar.gz | Windows x64 | dacf1125e0005f833818b3af7a462767efaa82f1aee3f1d7eb0753b30fa3886e |

**升级**：`dotnet wcm.dll update --target <dir> --yes` —— 保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.8 以来的改动（合并 1.3.8.01 ~ 1.3.8.14）

### 1) 协议 v137 —— 第 32 条：决策库来到决策点

- 决策库与知识库同形（L1 → L2 → L3 → L4；按 id 读、不整批取）。
- 选分支之前先查它：库里有条能定 ⇒ 照它走，并在 `[DECISION]` 行写上该条 `src=L3-xxxx`。
- 库里定不了 ⇒ **不许瞎猜**：另起一行登记盲区 ——
  `[UNCOVERED] D-PENDING | 场景: … | 备选: A=… / B=… | 缺失: <哪层哪类没有倾向>` —— 然后问人。

### 2) 两库标准定义随安装包下发（`tools/closeout/library-specs.xml`）

- 一份版本化清单，两库各一条（种类 / 定义版本 / 适用 WB 版本区间 / 节点正则 / 规则）。**v1 只覆盖 WB 1.3.9**；更早的版本显示「未知」、不算错。
- 收尾检查**「两库标准定义」是 block 级**：定义缺了或对不上就报红，并写明 ——「不处理 ⇒ WB 引擎无法使用完整功能（旧库→新库转换没有参照），会降低体验」。
- 部署器三张清单已挂上它 ⇒ `wcm update` 会下发，`wcm rollback` 会还原。

### 3) SHIFT+TAB —— 两座库都显示成树

- **知识清单**：按 L1 → L2 → L3 → L4 缩进展开；被预取的 L4 会把祖先（L3、L2）一起补出来。节点名后的权重数值**改回灰色**。
- **决策库**：同样 L1 → L2 → L3 → L4 展开；被引用的条目连同祖先链、以及它下面的后代一路到 L4 一起显示。
- 决策库那一整块高亮改用新的**水蓝色**角色，与知识库的天蓝分开。
- **未覆盖面记录库**（`uncovered-records.xml`）：`[UNCOVERED]` 行按编号（`U-0001` …）落盘，紧挨着决策库显示。用户表态形成新决策、新决策带上 `U-xxxx` ⇒ 那条记录消掉，不再反复问。

### 4) 计数与 `/think`

- 「已采用决策条目」（编辑框上方灰字，以及上下文页的同一个数）改为 **L1/L2/L3/L4 各算各的** —— L4 不再折成 L3。
- `/think` **落盘**：把 `<ReasoningEffort>` 写进 `config.xml`（顶层 + 活动 provider 条目）⇒ 下次启动就从所选档位起步；`/think off` 删掉该元素（= 不发这个字段）。

### 5) 修：模型正文里的 `[[`

- 思考里随手写一个 `[[dim]]`，曾会与运行时补的闭合标记配成一对，导致后面整段内容被染灰。现在模型正文（思考 / 意图 / 结果）进卡片之前先转义（`Markup.EscapeRoleMarkers`：把 `[[` 用零宽字符拆开）—— 显示不变，不再泄漏样式。

### 6) 决策树链检查 —— 可达只认箭头（1.3.8.01）

- 收尾「决策树链」检查两处病根：① 可达把「箭头 ∪ `源` 字段」并起来算 ⇒ L3 漏写 `→ L4` 仍报绿；② 箭头正则只抓每行第一个编号（一行列 4 个只认 1 个）。
- 改为：可达**只认箭头**（`源` 字段仍管单亲 / 层序，不再贡献可达）；箭头之后那一串编号**全部**读出。
- 决策库补了 9 处漏写箭头；负例（删掉 L2-0002 的两个目标）当场报红「从 L1 不可达：4 个」，恢复后转绿。

### 7) 总任务报告补「决策轨迹 / 未覆盖面」两段（1.3.8.04）

- `TaskLifecycle` 加 `UsedDecisions`（旁路决策引用过的条目）与 `Uncovered`（`[UNCOVERED]` 登记行）两个字段；生命周期聚合器从 Decision / Uncovered 事件里收集。
- 总任务报告在「待你决定」之后按数据多画两段 ——「决策轨迹（用到的条目）」与「未覆盖面（盲区登记）」，没有数据就不占位；两条新测试覆盖。

## 验证

- macOS arm64：1630 条单测 0 失败（需 `xUnit.ParallelizeTestCollections=false` 跑；个别用例并行时偶发红）；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；部署套件 22/22 PASS；`release-check` 两包 PASS（包内二进制与当前源码重建逐字节一致）。
- Windows x64：1615 通过 / 14 按平台跳过 / 1 失败 —— 那条失败（`FrozenContentSourceLockTests`）单独跑是过的，文件自 r1596（2026-12-14）未动、与本版改动无关；1.3.9 构件的 TUI2 `--selftest` PASS。
