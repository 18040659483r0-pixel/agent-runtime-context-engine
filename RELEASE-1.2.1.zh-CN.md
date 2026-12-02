# Agent Runtime / WhiteBox · **1.2.1**

> English: [RELEASE-1.2.1.md](RELEASE-1.2.1.md) · 日本語: [RELEASE-1.2.1.ja.md](RELEASE-1.2.1.ja.md)

> ⬇️ **源码与下载**：请到发布页 —— 源码包与安装包在页面底部的 **Assets** 里。
>
> - [macOS arm64 安装包](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-macos-arm64.tar.gz) · [sha256](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-macos-arm64.tar.gz.sha256)
> - [Windows x64 安装包](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-winx64.tar.gz) · [sha256](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.1/deploy-manager-1.2.1-winx64.tar.gz.sha256)

**问人的问题重新可见，reset 后焦点不再失效，Windows 三处路径缺陷修复。**

| 资产 | 平台 | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.1-macos-arm64.tar.gz` | macOS arm64 | `87e7315281990f2e7220f7aa2d0dc5a98053a648cce82fca41e752b2e2e5aebe` |
| `deploy-manager-1.2.1-winx64.tar.gz` | Windows x64 | `9d11a6f09333d8594df00f8dd9a1911405d5f8683e119058ab432eea8a37258f` |

> **⚠️ 从旧 beta 升级？**
> 要保留语料 / 记忆（`whitebox/workspace`），请用 **`--update`** 安装：
>
> ```bash
> dotnet wcm.dll setup --target <你的安装目录> --update --yes
> ```
>
> 升级**不要**用 `--force` /「覆盖」。

## 1.2.0 → 1.2.1 改了什么

### 1) `[NEED-USER]` 问的问题现在显示在卡上

- **现象**：AI 提问，卡上只有「意图 / 结果」，问题本身不出现。
- **原因**：问题已收进生命周期的 `Decisions`，但 TUI2 的卡从未渲染它；报告没有 `material:` 时就什么都没有。
- **修法**：卡上新增「**待你决定**」区 —— 问题全文（多行缩进）+ 识别到的选项 + 一句回法；报了 `[NEED-USER]` 却没写问题 ⇒ 明确告警。

### 2) 收尾 → reset 后（不重启）焦点不再失效

- **现象**：`/closeout` 后 `/reset`，继续用同一进程 ⇒ `[FOCUS]` 永久不生效；重启才恢复。
- **原因**：reset 在内存里标记 `Focus.Cleared = true`（“本会话清空”），`start` 没有复位它 ⇒ 焦点服务整节返回空。
- **修法**：`start` 重建模块前复位 `Focus.Cleared / Explicit`（reset 的清空语义不变）。

### 3) Windows 路径分隔符三处修正

- `WindowResolver`：基准树比较按平台归一（此前 win 上每个 window 都被判「树外」）；
- `OffloadingEventSink`：读回落点地址认 `\`（逃生门不再失效）；
- `FrozenCorpusCli.IsSelfProduced`：认 `\`（构建/测试产物目录不再被当源）。

### 4) 测试平台归一

- 手写 JSON 拼路径改为项目序列化；POSIX-only 用例在 Windows 显式 Skip（14 条）；
- `R1b` 名字闸门排除运行目录 `whitebox/`（框架自带 `*.deps.json` / `runtimeconfig.json`）。

## 发布前已验证

- Windows 侧：**1402 过 / 0 红 / 14 skip / 1416**（连跑两次稳定）；同一构建 `selftest` PASS、`--protocol-show` v121、`--anim-probe` PASS、`wcm 17/17`。
- macOS：**1416 / 1416**；mac 包 D1–D7+D9 PASS；win 包 D1+D9 PASS；`release-check` 两包逐字节 PASS（mac `bc128d3a…` / win `832b8c94…`）。
- **001 包级复核（非构建机口径）PASS**：包 sha、包内 TUI2 sha、包内三件自测、种子干净度全部一致。
