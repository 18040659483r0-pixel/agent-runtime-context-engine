# Agent Runtime / WhiteBox · **1.3.3（beta）**

> English: [RELEASE-1.3.3.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.md) · 日本語: [RELEASE-1.3.3.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.3/beta/RELEASE-1.3.3.ja.md)

> ⬇️ 源码与安装包下载：都在**英文发布页底部 Assets** → https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.3
> 本页只是说明；打不开就用文末直链。

**动手前先读已注册的技能，每个实例的状态只落在它自己的 `state/` 里，远程工具面端点按实例名各自一个。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.3-macos-arm64.tar.gz` | macOS arm64 | `6c62c685508ae069d7eb80d35a11ad500052262c9a5c323f4f82282d36e399dd` |
| `deploy-manager-1.3.3-winx64.tar.gz` | Windows x64 | `f709becb504af555f06b681abc3482ce31a35624c2297e198e8e0d7e24521b63` |

> **升级**：`dotnet wcm.dll update --target <目录> --yes`，保留 workspace / config / 密钥 / 用户扩展。

## 自 1.3.2 以来的改动

### 1) 协议 v130 —— 动手前先扫已注册的技能

- 第 29 条（技能知识）改为：**动任何操作前先读技能册**；有已注册的技能能办这件事，就用它并照做。
- 你必须在 **`[PLAN]` 意图行里写明准备读哪个技能**，让用户在动手前能取消或改选。
- 技能册文件**默认只读**：要不要回写由用户决定；提议改动，不要未经允许直接写 —— 免得技能的具体版本在用户不知情时改动。
- 协议体量：30 行 / 30,862 字符 / 7,716 token（预算先量后定，7,700 → 7,800）。

### 2) 实例状态只落在自己的实例里 —— 不再写 HOME

- 新增 `InstanceState`：实例状态根 = 该实例 `config.xml` 同级的 `state/` 目录（配置还没读到时退到系统临时目录，**绝不退回 HOME**）。
- 原先默认落在 `~/.agentruntime/…` 的一批位置全部改为 `state/` 下：水位、快照、焦点、尾部、草稿、交接、审批截断全文、工具结果截断全文、界面设置（`tui.xml`）、预授权、崩溃现场与追加日志、会话指针、远程端点、字体偏好、退出记录、输入记录、沙箱轮廓、worker 的家。
- 收尾工具读的会话指针：先看代码仓的 `state/session.xml`，再走实例状态根。

### 3) 远程工具面端点按实例名命名

- 进入远程控制必须带**实例名**：`remote_control_mode{state:on,instance:<名字>}`。
- 进入那一刻建 `state/remote-tool/face-<名字>.sock`（同名 `.token` / `.xml` / `.audit.log`）；退出受控当场停掉、文件删除。
- **不给实例名 ⇒ 工具直接拒绝**（本条不执行）。早先的启动参数 `--instance` / `WB_INSTANCE` 已撤。
- 此前同一台机器上两个 WB 只能共用一个 `face.sock`、后起的把先起的顶掉；按名字分家后互不干扰。

### 4) 附加能力插槽（默认关）

- 三类能力插槽（OCR / 语音 / 网络检索 / 读图 / 文档解析…），每个能力包放一份 `capability.xml` 清单；目录由 `<Capabilities><Directory>` 指定（默认 `capabilities`），**默认全关** —— 关着时连目录都不扫。
- 工具 `capability{verb,id}`（list / info / enable / disable）恒常驻在工具面里；开关状态按 provider 分节存（默认 `state/capabilities.xml`）。
- 一个 `[CAP]` 提示段报告开着哪几项（没开也给一行短的）。

### 5) 修复

- 实例状态根原先是进程级静态变量，改为按调用流程各一份（AsyncLocal）；沙箱轮廓缓存按落点分键 —— 由此消掉并行测试的偶发红（「区栈」/ 沙箱）。

## 验证

- 全量单测：macOS **1527 通过 / 4 条已知环境性失败**（macOS `/var` 软链接范围闸、安全网关 2 条、UTF-8 locale）；Windows x64（由 001 实测）：**0 失败，1517 通过，14 跳过**（平台相关跳过）。
- `Tui2 --selftest` PASS · `wcm selftest` 17/17 PASS · `release-check` 两包 PASS（包内 TUI2 与本次源码构建逐字节一致）。
- 协议：**v130**；30 行 / 30,862 字符 / 7,716 token。

## 升级

```bash
dotnet wcm.dll update --target <安装目录> --dry-run
dotnet wcm.dll update --target <安装目录> --yes
```

> 注意：运行期状态文件现在落在 `<安装目录>/state/` 下（不再是 `~/.agentruntime/`）。旧 `~/.agentruntime/` 里的文件不会自动搬。

## 直接下载 / 直接ダウンロード

- **macOS arm64**：[deploy-manager-1.3.3-macos-arm64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-macos-arm64.tar.gz)
- **Windows x64**：[deploy-manager-1.3.3-winx64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-winx64.tar.gz)
- **校验和**：[macOS](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-macos-arm64.tar.gz.sha256) · [Windows](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.3/deploy-manager-1.3.3-winx64.tar.gz.sha256)
- **发布页**：https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/tag/v1.3.3