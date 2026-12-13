# Agent Runtime / WhiteBox · **1.3.1（beta）**

> English: [RELEASE-1.3.1.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.md) · 日本語: [RELEASE-1.3.1.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.ja.md)

> ⬇️ 下载：发布页 → Assets。

**让模型的思考可见、可读 —— 外加会话内实时思考档位与 IDE 式命令补全。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.1-macos-arm64.tar.gz` | macOS arm64 | `9fcbeb6ef694a1b07b98e5931b9e1e3c82880a692a8939298535009fb838e25b` |
| `deploy-manager-1.3.1-winx64.tar.gz` | Windows x64 | `8b78f1b2978f1e303ff568566bcaf852e24224ecf285f648d77c519b944c597c` |

> **升级**：`dotnet wcm.dll update --target <目录> --yes`，保留 workspace / config / 密钥 / 用户扩展。
> 若你用 SVN 部署（`wb-release`）：`svn update` 后重启即可。

## 1.3.0 以来的变化

### 1）`think` —— 模型思考，直接上卡

- 读 provider 的 `reasoning_content`（每次请求一小段、一次给完，不是逐字流）。
- 以 **`think:` 段展示在该轮意图/结果之前**，不混进意图/结果，也**绝不回灌**给模型（WB 走文本协议、不带 `tools`，回传只会白付 prompt token）。
- `think` / `intent` / `result` 都逐字显示，速度按 provider 实测 tok/s × **0.1 档位常数**。
- 吐完留 **30 秒倒计时**供阅读，然后自动折叠成摘要。旧 `think` 被追加内容时，该块会自动展开、只重播新增部分，并重新开始倒计时 —— 已进入历史的卡同样如此。

### 2）`·` / `` ` `` 三档循环

一个键三态：**展开 → 折叠 → 不显示 → 展开**。当前卡与已提交历史卡同步；有 think 块时状态栏会提示。

### 3）`/think off|low|high|max`

- DeepSeek 口径（没有 `medium`）；`off` 表示不发送 `reasoning_effort`。
- 本会话立即生效，下一轮请求应用；`/think` 单独执行显示当前档。
- **不写回** `config.xml`。

### 4）IDE 式输入补全

- 输入 `/` 列出全部面板命令（32 条）及一行说明；`/think ` 列出四个档位。
- ↑/↓ 选择、**Tab** 补全、**Esc** 关闭；半截命令按 Enter 先补全，成型命令仍按 Enter 提交。
- 命令与斜杠用关键词色；命令清单是唯一来源（`PanelCommandCatalog`），路由与界面共用。

### 5）状态栏

- 去掉重复的 `model thinking…` —— 左侧 `[running]` 与右侧动画已表达状态。
- 用时与运行动画排在最右端；去掉 `this task N tok`。
- 仅当存在 think 块时显示 `·: expand / collapse / hide think`。

## 验证

- 单元测试：**1,495 / 1,495**。
- 部署套件：**22 / 22**；`release-check` 两包 PASS；Windows 符号闸门 PASS。
- Windows x64：由 Windows 端操作者端到端验证 —— 运行目录与包内 8/8 程序集逐字节一致、`--selftest`、`--protocol-show`（v127 / 29 行 / 7,552 token）、`--anim-probe` 全绿；UI 冒烟 **4/4**（逐字、30s 折叠、三档键、`/think` 与 effort 回显、状态栏）。
- 协议区未改：**v127**，指纹与预算不变。

## 升级

```bash
dotnet wcm.dll update --target <安装目录> --dry-run
dotnet wcm.dll update --target <安装目录> --yes
```
