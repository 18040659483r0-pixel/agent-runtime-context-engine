# Agent Runtime / WhiteBox · **1.3.1 (beta)**

> 中文: [RELEASE-1.3.1.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.zh-CN.md) · 日本語: [RELEASE-1.3.1.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.1/beta/RELEASE-1.3.1.ja.md)

> ⬇️ Downloads: release page → Assets.

**The model's reasoning, visible and readable — plus a live reasoning-effort switch and IDE-style command completion.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.1-macos-arm64.tar.gz` | macOS arm64 | `9fcbeb6ef694a1b07b98e5931b9e1e3c82880a692a8939298535009fb838e25b` |
| `deploy-manager-1.3.1-winx64.tar.gz` | Windows x64 | `8b78f1b2978f1e303ff568566bcaf852e24224ecf285f648d77c519b944c597c` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.
> If you deploy from SVN (`wb-release`), a plain `svn update` + restart is enough.

## Changes since 1.3.0

### 1) `think` — the model's reasoning, on the card

- Reads the provider's `reasoning_content` (one short chunk per request, returned whole, not streamed).
- Shown as a **`think:` block before that turn's intent/result**, never mixed into them and **never fed back** to the model (WB's text protocol carries no `tools`, so echoing it only costs prompt tokens).
- Typewriter reveal for `think` / `intent` / `result`, paced from the provider's measured tok/s with a **0.1 speed factor**.
- After the text finishes, a **30-second countdown** keeps it readable, then it auto-folds to a summary. If more text is appended to an older `think`, that block re-opens, replays only the new part, and re-arms the countdown — including cards already in history.

### 2) `·` / `` ` `` cycles the think block

One key, three states: **expand → collapse → hide → expand**. Works on the current card and on cards already committed to history. Status bar advertises it when a think block exists.

### 3) `/think off|low|high|max`

- DeepSeek semantics (there is no `medium`); `off` sends no `reasoning_effort`.
- Live for this session, applied on the next request; `/think` alone shows the current level.
- Not written back to `config.xml`.

### 4) IDE-style input completion

- Typing `/` lists all panel commands (32) with one-line descriptions; `/think ` lists its four levels.
- ↑/↓ selects, **Tab** completes, **Esc** closes; half-typed commands complete on Enter, complete commands still submit.
- Command and slash are rendered in the keyword color; the catalog is a single source (`PanelCommandCatalog`) shared by the router and the UI.

### 5) Status bar

- No duplicated `model thinking…` text — the `[running]` state and the animation already say it.
- Elapsed time and the running animation sit at the right edge; `this task N tok` was removed.
- `·: expand / collapse / hide think` appears only when a think block exists.

## Verification

- Unit tests: **1,495 / 1,495**.
- Deployment suite: **22 / 22**; `release-check` passes for both packages; Windows symbol gate passes.
- Windows x64: verified end-to-end by the Windows-side operator — binary hashes identical to the package (8/8 assemblies), `--selftest`, `--protocol-show` (v127 / 29 lines / 7,552 tokens), `--anim-probe` all green; UI smoke **4/4** (typewriter, 30 s fold, three-state key, `/think` + effort echo, status bar).
- Protocol zone unchanged: **v127**, no fingerprint or budget change.

## Upgrading

```bash
dotnet wcm.dll update --target <install-dir> --dry-run
dotnet wcm.dll update --target <install-dir> --yes
```
