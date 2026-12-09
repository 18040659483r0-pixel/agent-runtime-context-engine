# Agent Runtime / WhiteBox · **1.3.0（beta）**

> English: [RELEASE-1.3.0.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.md) · 日本語: [RELEASE-1.3.0.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.ja.md)

> ⬇️ 下载：发布页 → Assets。

**所有可调用能力收进一份知识文件 —— 并且升级真的会把它挂上。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.0-macos-arm64.tar.gz` | macOS arm64 | `da8d0899a9f86044f2a56bc51d9da924fd84036e52d40ff55e2e6d75d9d5a589` |
| `deploy-manager-1.3.0-winx64.tar.gz` | Windows x64 | `77df8f575880d29b912f80f816c9d5cc0ca8d817552be3089ce5af3f6956a2d1` |

> **升级**：`dotnet wcm.dll update --target <目录> --yes` —— 保留 workspace / config / 密钥 / 用户扩展，
> 并会把本版新增模块**按模板次序**挂进 config（已错位的会自愈）。不要用覆盖安装。

## 1.2.8 以来的变化

### 1）协议 v127 —— Skill / 运行时知识统一

- 协议第 29 条把「可调用能力」与「运行时知识」收进同一节：所有可调用能力都是 Skill，模型**按需读一份**，不再全量装载。
- 新增活版 `whitebox/workspace/runtime-skill-knowledge.md`（Schema-Version 2）：**注册 ≠ 掌握**；破坏 / 系统 / 网络动作仍走授权；工作流只引用 Global Skill ID。
- 新模块 `runtime-skill-knowledge`（**零注入**，不改任何 prompt 字节）。新装与升级后 TUI 显示 **13 modules**。
- 新校验器 `tools/skill-knowledge`（`check` / `list` / `show` / `selftest`）。
- 协议预算：**29 行 / 30,207 字符 / 7,552 token**（闸门 7,700）。

### 2）`found` 列表按列表解析

- `found [knowledge]:` 下多条 `- …` 现在各成一条发现；不再出现 `****` 空壳。
- 连交两份报告实测：4 条非空发现，类别保留。

### 3）长回复不再把草稿正文漏到卡上

- 超长回复分块；卡上显示最终答复，不出现 `[TAIL]` / `[DRAFT]` 正文。

### 4）首次收尾就能通过

- 收尾水位改由模板补种（`memory/closeout-watermark.md`，含 `## 水位` 锚），首次 `--close` 不再退回人工。
- 运行时生成的文件名改为 ASCII：`memory/closeout-watermark.md`；旧 `memory/收尾水位.md` **只读兼容**，映射见 `FILENAME-ALIASES.md`。
- 写守卫修复：旧 `requirements-user/closeout.xml` 仍写旧水位名时不再挡住新文件 —— 两个名字在归属判定上互为别名，`update` 同时修正该声明路径。

### 5）部署管理器

- `wcm update` 会把**本版新增模块**幂等挂进 `config.xml`（先备份，其余配置不动），位置**按模板次序**（`append-stream` → `runtime-skill-knowledge` → `tool`）；旧版留下的错位条目会被挪正。
- 回退、dry-run、运行中拒绝更新、自检失败自动回退：行为不变。

## 验证

- 单元测试：**1,462 / 1,462**。
- 部署套件：**22 / 22**（含 D21「缺失模块自动挂载」、D22「update 后 TUI 必须真能启动」）。
- `release-check` 两包 PASS（包内 TUI2 与本次源码构建逐字节一致）。
- Windows x64：由 Windows 端操作者端到端验证（升级路径、模块次序、启动、`--selftest`、`--close`）。

## 升级

```bash
# 先看计划
dotnet wcm.dll update --target <安装目录> --dry-run
# 执行（保留 workspace / config / 密钥 / requirements-user）
dotnet wcm.dll update --target <安装目录> --yes
```

新版本起不来会自动回退。手动回退：`dotnet wcm.dll rollback --target <安装目录> [--list]`。
