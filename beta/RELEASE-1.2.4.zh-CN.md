# Agent Runtime / WhiteBox · **1.2.4 (beta)**

> English: [RELEASE-1.2.4.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.md) · 日本語: [RELEASE-1.2.4.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.ja.md)

> ⬇️ **源码与安装包下载**：都在英文发布页底部 Assets。

**自动续跑不再空转。全新安装、同一 provider 的对比里：延迟与 OpenClaw 同量级，prompt token 约为其三分之一，成本约低 5 倍。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.4-macos-arm64.tar.gz` | macOS arm64 | `98bb3448f8fd085453e2accb26e3ec57fd1ccefc96b16ca1d5e33fb815cfaac0` |
| `deploy-manager-1.2.4-winx64.tar.gz` | Windows x64 | `20f8f07db69a56e1e3c72f8a6b14c3626daeaad3d979e13bdf10debc9e2da35d` |

> **⚠️ 从旧 beta 升级？** 用 `--update` 保留语料/记忆：`dotnet wcm.dll setup --target <目录> --update --yes`；不要覆盖安装。

## 1.2.3 之后改了什么

### 1）自动续跑：没有进展就停

- 新增 `MaxIdleRounds`（默认 **2**）：连续两轮**既无工具结果、也无终局** ⇒ 停并请它收口，不再烧满 `MaxRounds`。
- 沙箱实测：纯算术题曾连续 `391 [FOCUS] none` **10 轮 / 104k prompt / 15–18 s**；修复后同题 **4 轮 / 6–12 s**。
- Worker 保持旧语义（`MaxIdleRounds = 0`）。

### 2）全新安装公平对比（2026-12-07）

两侧都是**全新安装**，同 provider / 同模型 `deepseek-v4-flash`、同 thinking；8 题（算术 / 三读数 / 精确改 / 命令 rc / 建文件 / 批量读 / 大文件 / 汇总写文件），**N=3**、交错跑。

| 指标（8 题中位） | WB 1.2.4 | OpenClaw（全新） |
|---|---|---|
| 正确性 | **24 / 24** | **24 / 24** |
| 墙钟合计 | **64.2 s** | 76.5 s |
| prompt token | **223k** | 676k |
| 缓存命中 | **96.7%** | 78.2% |
| completion | 9.8k | 5.5k |
| 运行时开销 | **1.07 s**（合计） | 平台不暴露 |

> 之前那个「3.7× 更慢」是**大语料 WB vs 单项目 OpenClaw** 的混淆，不是运行时差距。方法与原始数据见 `tools/master-testsuite/RUNS.md` §39。

### 3）稳定性

- 全量测试 **1,454 / 1,454**；
- 仍是 **beta**；正式版计划在本月底。

## 验证

- **`release-check` 是构建机口径**（包内二进制 == 本次源码 publish）；跨机构建不是逐字节可复现。验机侧请对公布摘要 + 功能等价（`--selftest`、`--protocol-show`、真实任务）。

## 直链

- macOS arm64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-macos-arm64.tar.gz
- Windows x64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-winx64.tar.gz
