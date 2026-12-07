# Agent Runtime / WhiteBox · **1.2.4 (beta)**

> 中文: [RELEASE-1.2.4.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.zh-CN.md) · 日本語: [RELEASE-1.2.4.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.2.4/beta/RELEASE-1.2.4.ja.md)

> ⬇️ **Source & downloads**: use the release page — assets are at the bottom.

**Auto-continue no longer spins. On a fresh-install, same-provider comparison, latency is on par with OpenClaw while using about two-thirds fewer prompt tokens and about 5× less cost.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.2.4-macos-arm64.tar.gz` | macOS arm64 | `98bb3448f8fd085453e2accb26e3ec57fd1ccefc96b16ca1d5e33fb815cfaac0` |
| `deploy-manager-1.2.4-winx64.tar.gz` | Windows x64 | `20f8f07db69a56e1e3c72f8a6b14c3626daeaad3d979e13bdf10debc9e2da35d` |

> **⚠️ Upgrading from an earlier beta?** Keep your corpus / memory with `--update`:
> `dotnet wcm.dll setup --target <dir> --update --yes`. Do not overwrite-install.

## What changed since 1.2.3

### 1) Auto-continue: stop when there is no progress

- New `MaxIdleRounds` (default **2**): two consecutive rounds with **no tool outcome and no terminal block** now stop the chain and ask for a terminal block — instead of burning to `MaxRounds`.
- Observed in a sandbox: a trivial arithmetic task could repeat `391 [FOCUS] none` for **10 rounds / 104k prompt / 15–18 s**. With this fix the same task settles in **4 rounds (6–12 s)**.
- Worker hosts keep the old semantics (`MaxIdleRounds = 0`).

### 2) Fresh-install comparison (2026-12-07)

Both sides were **fresh installs**, same provider and model (`deepseek-v4-flash`), same thinking level, 8 tasks (arithmetic, exact reads, precise edit, command rc, file creation, batch read, large file, summary write), **N=3**, interleaved.

| Metric (8 tasks, medians) | WB 1.2.4 | OpenClaw (fresh) |
|---|---|---|
| Correctness | **24 / 24** | **24 / 24** |
| Wall clock, total | **64.2 s** | 76.5 s |
| Prompt tokens | **223k** | 676k |
| Cache hit | **96.7%** | 78.2% |
| Completion tokens | 9.8k | 5.5k |
| Runtime overhead | **1.07 s** total | not exposed |

> The earlier “3.7× slower” figure came from comparing a **grown** WB corpus with a **single-project** OpenClaw corpus; it was a corpus-size confound, not a runtime gap. Details and raw data: `tools/master-testsuite/RUNS.md` §39.

### 3) Stability

- Full suite: **1,454 / 1,454**.
- This is still a **beta**; a GA release is planned for late December.

## Verification

- `release-check` is a **build-machine** guarantee (package binary == this source `publish`). Cross-machine builds are not byte-identical; on other machines compare the published digests and check functional equivalence (`--selftest`, `--protocol-show`, real tasks).

## Links

- macOS arm64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-macos-arm64.tar.gz
- Windows x64: https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.2.4/deploy-manager-1.2.4-winx64.tar.gz
