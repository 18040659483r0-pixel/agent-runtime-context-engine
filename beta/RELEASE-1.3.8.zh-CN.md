# Agent Runtime / WhiteBox · **1.3.8（beta）**

> English: [RELEASE-1.3.8.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.md) · 日本語: [RELEASE-1.3.8.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.8/beta/RELEASE-1.3.8.ja.md)

> 下载：发布页 → Assets。

**TUI2 输入加固：半截控制序列整段丢弃 · DCS/PM/APC/SOS 整段跳过 · 终端 ECHO 位自愈 · 摘要行认命令行读的技能手册 · 启动时才换程序（不再 Bad IL range）· 001 启动前自动同步。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| deploy-manager-1.3.8-macos-arm64.tar.gz | macOS arm64 | a675d3d69f7a4b5a7d10c87f2e3a2a8dc809ba838ff95bd97014085135ac2214 |
| deploy-manager-1.3.8-winx64.tar.gz | Windows x64 | a1a6caf08bc67fa0be96c43b498c8b6b7abd522d36e3223b8426e0140364e06b |

**升级**：`dotnet wcm.dll update --target <dir> --yes` —— 保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.7 以来的改动（合并 1.3.7.01 ~ 1.3.7.07）

### 1) TUI2 不再往自己的编辑框里「打字」

- 半截控制序列（CSI/OSC）整段丢弃；再加一层窄口径吞尾（1.5 秒窗口、只吞参数字节），把晚到的那截尾巴也吃掉。
- DCS / PM / APC / SOS 四种终端应答整段跳过（以 ST 结束）；丢弃控制序列各记一行日志。
- 终端 ECHO 位自愈：每 200ms 看一眼 `c_lflag` 的 ECHO 位；一旦被外部（锁屏 / 终端重置）重新打开，立刻 `stty raw -echo` 压回去，并记一行 `tty echo re-enabled`。

### 2) 编辑框上方的会话摘要行

- 上方留一行空行 + 居中。
- 技能显示成 `名字（全量加载 / 部分加载）`——判据现在还认通过命令行读的技能手册（exec 回执里的 `sed`/`head`/`cat`），并按文件总行数区分全量 / 部分。
- 沿用 1.3.7 的：起跑线知识闸门、预取配额随命中率动态调整、补救权重阶梯、技能名紫罗兰、协议 v135 / v136。

### 3) 启动时才换程序 —— 告别 Bad IL range

- 运行中的二进制一律不原地覆盖：新文件先写临时目录、再一步原子改名（rename 是原子的；旧 inode 留给正在跑的进程）。
- `whitebox-s` 在没有实例正用这份配置时，启动前从开发树自动同步；开发树 `whitebox` 启动器把编译产物原子复制到独立运行目录 `bin/run/net10.0` 再启动。
- Windows（001）两个实例（`wb-001` 跑 `whitebox\app`、`wbs-001` 跑 `whitebox-s\app`）都挂上 `sync-from-tree.cmd`：启动前从交付树刷新，有实例正用这份配置时跳过，失败不挡启动。

## 验证

- macOS arm64：1615 条单测 0 失败；TUI2 `--selftest` PASS；`wcm selftest` 17/17 PASS；`release-check` PASS（包内与当前源码构建逐字节一致）。
- Windows x64（001）：重新编译后跑出 1601 通过 / 14 按平台跳过 / 0 失败；TUI2 `--selftest` PASS。
