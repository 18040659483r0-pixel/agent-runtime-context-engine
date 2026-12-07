# Agent Runtime / WhiteBox · **1.2.3 (beta)**

> English: [RELEASE-1.2.3.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.md) · 日本語: [RELEASE-1.2.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.3/beta/RELEASE-1.2.3.ja.md)

> ⬇️ **源码与安装包下载**：都在**英文发布页底部 Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.2.3
> 本页只是中文说明；打不开时用文末直链。

**会话默认延续；决策报告把每条选项都摆出来；被控制字符毒化的流可以用一条命令修好。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.3-macos-arm64.tar.gz` | macOS arm64 | `107345760f5a45c3ff052eac9fbcc651f6bd6cdaf6f3b7fe90f57ec8b95679df` |
| `deploy-manager-1.2.3-winx64.tar.gz` | Windows x64 | `05d3139c67fb2f577604f14c94be8279f337d45f9ddb383c95b39dbcd28cdf2a` |

> **⚠️ 从旧 beta 升级？** 为了保留语料 / 记忆（`whitebox/workspace`），请用 **`--update`**：
>
> ```bash
> dotnet wcm.dll setup --target <安装目录> --update --yes
> ```
>
> 升级**不要**用 `--force` / “覆盖”。

## 1.2.2 之后改了什么

### 1）会话默认延续

- 两下 Esc / Ctrl+D / `/quit` 退出时**没有** `/reset` ⇒ 记录一条 running 指针，**下次进入接回同一条事件流**。
- 退出前 `/reset` 过 ⇒ 下次进入**开新流**（与以前一致）。
- 指针新增 `Reset` 属性；旧 `session.xml` 没有这一项时回退到旧的 `Closed` 语义。

### 2）决策报告：选项不再缺席

- **「六、待你决定」**取 `[NEED-USER]` 的**整块正文**（首行 + 后续行），不再只取首行。
- 选项识别扩到 `A/B/C`、`A)`、`（A）`、`1)` 与圈号；仍守「认不出就不编」。
- `next` 没覆盖某条选项时，报告**明确点出**（`⚠ next 未覆盖选项：C`）。
- 选项写在 `[NEED-USER]` **之前**时，从同一轮正文里**后备识别**。

### 3）被毒化的流可以修

- 工具输出里的控制字符（如 BEL）过去会被写成非法字符引用（`&#x7;`），导致**整条流读不回来**。
- 现在写入侧统一清洗为 `U+FFFD`（所有落盘通道）。
- 新命令（CLI **与运行包**都有）：
  ```bash
  dotnet app/cli/AgentRuntime.Cli.dll --repair-stream <文件或目录>
  # 或：dotnet app/tui/AgentRuntime.Tui2.dll --repair-stream <文件或目录>
  ```
  流程：备份（`.bak-<时间>-<毫秒>`）→ 原子写 → 读回校验 → 失败回滚；干净文件原样不动。

### 4）修复

- 同一秒内第二次 `--repair-stream` 不再崩溃（备份名含毫秒 + 撞名自增；所有异常转成 `FAIL` 回执）。
- 目录模式单文件失败不中断整批。

## 验证

- 全量测试 **1453 / 1453**。
- 包级：tarball 摘要与 `.sha256` 侧车与上表一致；包内 `--selftest`、协议 v124、修复用例两平台均验过。
- **关于 `release-check`**：它证明的是「包内二进制 == 本次源码 `publish`」，**只在构建机上成立**；跨机构建不是逐字节可复现（SDK / 路径 / 确定性差异）。验机侧请对**公布摘要**，并做**功能等价**检查（`--selftest`、`--protocol-show`、真实用例）。

## 直链

- macOS arm64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-macos-arm64.tar.gz
- Windows x64：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.3/deploy-manager-1.2.3-winx64.tar.gz
