# Agent Runtime / WhiteBox · **1.3.2 (beta)**

> 中文: [RELEASE-1.3.2.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.zh-CN.md) · 日本語: [RELEASE-1.3.2.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.2/beta/RELEASE-1.3.2.ja.md)

> ⬇️ Downloads: release page → Assets.

**Readable thinking, live account balance, and honest context-size awareness.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.2-macos-arm64.tar.gz` | macOS arm64 | `eb6c929747f3b5d4fb291a2ce6ce76e371bf299efb7e34d39f45adbe00d902d4` |
| `deploy-manager-1.3.2-winx64.tar.gz` | Windows x64 | `21d86b16a3d20ba5213e52a736f0a461e44162bbac332d0819e40b243d62f16c` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.1

### 1) `think` block — concise plain-language digest, user-turn only

- The card no longer shows the raw `reasoning_content`: after a user turn returns reasoning, a small auxiliary model call rewrites it into a short plain-language digest (at most 2 sentences / 60 chars, single line). If the digest fails, the think block stays empty — raw text is never shown.
- Only the **first request after a user message** carries `reasoning_effort`; tool-continuations, report turns and runtime hints all go **think off**.
- Think body renders in the default foreground; only the `think:` label is highlighted (no yellow path/code/backtick spans).

### 2) Live DeepSeek account balance

- Reads `GET https://api.deepseek.com/user/balance` with the configured key (a separate request, not a chat field).
- Fetched once at startup and refreshed in the background on every user turn (8 s timeout, single-flight, keeps last value on failure).
- Shown in the **Tab** info band right after `think low`: `balance ¥xx.xx`; hidden for non-DeepSeek providers.

### 3) Card readability and typewriter fixes

- Result line now shows the **full prose** for that turn; `result:` appears on the first line and continuation lines are indented to align (the `E###` anchor stays on the last line).
- Typewriter no longer jumps in chunks when a block's text is replaced or appended after a pause — the pacing clock resets on target change.
- A fresh first boot (empty state, no session pointer) now also writes the `session-stream-path` hint on the first turn.

### 4) Context window awareness (1M)

- Default `ContextWindow` corrected from the 128000 placeholder to **1048576** in `config.xml` and the deploy template.
- At startup the runtime probes `GET {baseUrl}/models` for the model's `context_window`; if found it overrides the in-memory denominator, otherwise the config value is used.

Decision report, intent and result remain the remote model's verbatim text — no rewriting, and the decision report is unchanged.

## Verification

- Unit tests: **1,526 / 1,526**.
- Deployment suite: mac full PASS; win D1+D9+symbols PASS; `release-check` passes for both packages; both `--selftest` PASS.
- Protocol zone unchanged: **v127**; prompt bytes and frozen prefix untouched.

## Upgrading

```bash
dotnet wcm.dll update --target <install-dir> --dry-run
dotnet wcm.dll update --target <install-dir> --yes
```
