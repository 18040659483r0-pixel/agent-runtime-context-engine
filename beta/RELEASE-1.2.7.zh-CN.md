# Agent Runtime / WhiteBox · **1.2.7 (beta)**

> English: [RELEASE-1.2.7.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.md) · 日本語: [RELEASE-1.2.7.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.7/beta/RELEASE-1.2.7.ja.md)

> ⬇️ 下载：发布页底部 Assets。

**部署管理器有了真正的升级命令，也有了「新版本起不来就回退」的退路。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.7-macos-arm64.tar.gz` | macOS arm64 | `5d251d94ce6b30aa01ced39f15e086cbcd605a10f3f6da3ed2da110d03350227` |
| `deploy-manager-1.2.7-winx64.tar.gz` | Windows x64 | `0965ef3abb729e8e18422031ef9f1556d67505a2ff62473a49af04db2661b664` |

> **升级**：用 `dotnet wcm.dll update --target <目录> --yes`，保留 workspace / 配置 / 密钥 / 用户扩展；不要覆盖安装。

## 1.2.6 之后

### 1）`wcm update` 成为一等命令

- `wcm update --target <目录> [--yes] [--dry-run]`（等价 `setup --update`）。
- 替换 `app/tui`、`app/cli`、`tools/closeout/bin` 与系统内置收尾声明；保留 `whitebox/workspace`、`config.xml`、`state/api_key`、`requirements-user`。
- WhiteBox 运行中 **rc=3、一个文件都不动**；`--dry-run` 只打印计划。
- 二进制先拷 `.new` 再换入（旧目录改 `.old`），不原地删除。

### 2）回退：自动快照 + 显式命令

- 每次 update 先把当前二进制**和**系统内置收尾声明快照到 `state/rollback/<版本>-<时间>/`（保留最近 3 份）。
- `wcm rollback --target <目录> [--list] [--to <快照>]` 回到更新前的本机版本。
- 换入后新版本必须通过 `--selftest`；不通过 ⇒ **自动回退**（rc=4）；`--no-verify` 可跳过。
- 替换阶段失败时 update 中止（rc=3）；快照仍在，可用 `wcm rollback` 回到更新前版本。
- 运行中同样拒绝回退（rc=3，不动文件）。

### 3）版本与帮助不再说谎

- 版本读数以运行时 ProductVersion 为准，陈旧的 `state/.deploy-manager` 不再误导（读不到显示 `unknown`）。
- 所有子命令都认 `--help` 且无副作用（`doctor --help` 不再去诊断默认安装）。

### 4）运行时 1.2.7

- 仅版本号变化；协议仍 **v125**；行为与 1.2.6 相同。
- 测试：**1,459 / 1,459**；update / 回退场景在 macOS 与 Windows x64 上端到端验证；provider 一轮由本地 mock 离线覆盖。

## 升级与回退

```bash
dotnet wcm.dll update   --target <现有部署目录> --yes
dotnet wcm.dll rollback --target <现有部署目录> --list
dotnet wcm.dll rollback --target <现有部署目录> --yes
```
