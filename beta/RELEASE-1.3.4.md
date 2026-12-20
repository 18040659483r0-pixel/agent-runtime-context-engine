# Agent Runtime / WhiteBox · **1.3.4 (beta)**

> 中文: [RELEASE-1.3.4.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.zh-CN.md) · 日本語: [RELEASE-1.3.4.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.4/beta/RELEASE-1.3.4.ja.md)

> Downloads: release page → Assets.

**Anthropic API provider (API-key auth) with per-generation thinking; TUI2 context view; a deployment wizard that can pick Anthropic.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.3.4-macos-arm64.tar.gz | macOS arm64 | 003c0c13a956c37c131be23789139301aba04a5326d9c438a074e5d560ed6199 |
| deploy-manager-1.3.4-winx64.tar.gz | Windows x64 | 6220327cf77b76a9e55a92c85e56c36bef6d89177952a8dc4b566924d99bde52 |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.3

### 1) Anthropic Messages API provider — API-key auth, built in

- New protocol `anthropic-messages` (`POST {base}/v1/messages`), selected purely by `<Provider>` in `config.xml`. A base URL with or without `/v1` both normalise to `/v1/messages` (never `/v1/v1`).
- Auth headers: `x-api-key` (default), `bearer`, or `both`; `anthropic-version` configurable (default `2023-06-01`); optional `anthropic-beta` and custom gateway headers.
- Request codec: the system prompt is lifted to the top-level `system` field; content blocks for text / thinking / `tool_use` / `tool_result` round-trip unchanged (including `thinking` + `signature`); tools map to `input_schema`; `stop_reason` is normalised; four-way usage accounting (`input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens` — a cache read counts as a hit, not as new input).
- Streaming (SSE) state machine: named events, one slot per content-block index, `input_json_delta` buffered and parsed only at block end; out-of-order or malformed fragments degrade into warnings without breaking the stream.
- Error handling: 401/403/404/400 are not retried; 429 and 529 back off honouring `retry-after`; SSE interruption normalises to a structured error.
- **Verification status: offline fixtures only.** 34 replay fixtures pass on macOS and Windows x64; the maintainers hold no Anthropic API key, so **no live request has ever been made**. If you can test it, please do — open an issue with your provider block and the outcome.
- Enable it in config.xml:

    <Provider>anthropic-messages</Provider>
    <BaseUrl>https://api.anthropic.com</BaseUrl>
    <Model>claude-sonnet-4-5</Model>
    <ApiKeyEnv>ANTHROPIC_API_KEY</ApiKeyEnv>

### 2) Anthropic thinking by model generation, locked per session

- The default level is **low** everywhere.
- Newer generations (Claude 4.6 / 4.7 / 5.x / Fable) use adaptive thinking (`thinking: {type: "adaptive"}`) plus a soft effort level (`output_config: {effort: "low|medium|high"}`); `budget_tokens` is not sent.
- Older generations (Claude 4.5 and earlier) get a static low budget (`thinking: {type: "enabled", budget_tokens: 1024}`, always below `max_tokens`).
- The level is **locked for the session** (`LockThinkingInSession` defaults to true): `/think` is refused while running, because changing the top-level parameter would invalidate the cached prompt prefix. Change it with `wcm config --think ...` or by editing `config.xml`, then restart.

### 3) Deployment manager — pick Anthropic and set the thinking level

- `wcm setup` now offers three providers: DeepSeek official, **Anthropic official (claude-sonnet-4-5)**, custom OpenAI-compatible. Non-interactive: `--protocol anthropic|openai-compatible`.
- The wizard writes `ThinkingLevel` + `LockThinkingInSession` for Anthropic (and keeps `ReasoningEffort` for OpenAI-compatible).
- `wcm config --protocol anthropic --think low|medium|high` reconfigures an existing install without reinstalling.

### 4) TUI2 context view (Shift+Tab)

- Shift+Tab opens a read-only view of what is loaded into the context: the always-resident L1 laws, the nodes pulled in this session, the skill cards read so far, and the focus section.

## Verification

- Unit tests: macOS **1,570 passed / 4 known environment-only failures** (2 security-gateway tests, UTF-8 locale test, macOS symlink scope test); Anthropic fixtures **34/34**.
- `Tui2 --selftest` PASS · `release-check` PASS on both packages (packaged TUI2 byte-identical to this source build).
- Deployment suite: all cases PASS (package integrity, one-shot deploy from package, update keeps data, rollback, TUI self-test).
- Protocol: **v130** (unchanged).
