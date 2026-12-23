# Agent Runtime / WhiteBox · **1.4.0**

> 中文: [RELEASE-1.4.0.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.0/beta/RELEASE-1.4.0.zh-CN.md) · 日本語: [RELEASE-1.4.0.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.4.0/beta/RELEASE-1.4.0.ja.md)

> Downloads: release page → Assets.

**The skill layer is now enforced end to end: the prefetch line must name the skill that owns the job, a gate bounces a tool call when that answer is missing, and after a task that opened new ground the report must recommend growing a skill — repeated until you state a stance. Version 1.4.0 merges the six internal iterations after 1.3.9 (protocol v138 → v140) and opens the two-library standard spec upward.**

| Asset | Platform | SHA-256 |
|---|---|---|
| deploy-manager-1.4.0-macos-arm64.tar.gz | macOS arm64 | 6c447f6ed38d4797f6d7900ef7ff71112dc6e4e9c494fb58885831e2148dd173 |
| deploy-manager-1.4.0-winx64.tar.gz | Windows x64 | dfbba8c9f0d570166be9841597cc1d131163cc7494e510e0a24e1bf9d936c2bf |

**Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions.

## Changes since 1.3.9 (1.3.9.01 ~ 1.3.9.06 merged)

### 1) Protocol v138 — the prefetch line names the skill that owns the job; a skill gate (1.3.9.04)

- The `[PREFETCH]` line now ends with `skill: <skill id>` (the registered skill that owns this job) or `skill: none` (nothing in the registry fits — and that says plainly this is new ground).
- A tool call without that answer, or without loading knowledge first, is bounced back; the bounce lists the candidate ids or the skill registry with each skill's `when_to_use`.

### 2) Protocol v139 — after `skill: none`, recommend growing a skill (1.3.9.05)

- `skill: none` means new ground; after real work, the report's next section recommends turning this exploration into a skill — why (the same kind of work takes far fewer detours next time), that it is self-maintained (not read-only) unless you decline, and a reminder that such a non-conventional high-priority instruction belongs in the rules zone.
- Budget re-measured before raising: 35,065 chars / 8,767 tokens → cap raised 8,700 → 9,000 (declared value + executable gate).

### 3) Protocol v140 — repeat until an explicit stance · the skill-suggestion gate · the stop marker (1.3.9.06)

- If the user ignores the recommendation, the next task's report recommends again — until the user states a preference (record it as an `[open]` line in the rules change-order file, e.g. "never recommend again", or "this session only").
- New `SkillSuggestionGate` (Core): when the task answered `skill: none` and actually ran tools, a `[DONE]` whose report's next lacks the skill recommendation is bounced once with a note saying what to add; `RuntimeHost.TerminalLines` wired to it.
- **Stop marker**: when the user says stop recommending, write `skill-suggestion: off` in the session reply (this session) or an `[open]` line carrying that marker (long-term); the gate reads it and stops bouncing.
- Seven tests (`SkillSuggestionGateTests`): bounce / pass / not asked none → no bounce / no tools → no bounce / bounce once only / stopped in stream / stopped in the rules file.

### 4) The hint above the input box follows the page (1.3.9.01)

- Session page: "(press SHIFT+TAB for the context page)"; context page: "(press SHIFT+TAB back to the session page)". All three languages; the old wording is retired. The summary cache takes "am I on the context page" into its refresh key, so the text swaps the moment you change page.

### 5) Resuming an existing stream pre-fills the top-bar zone stack (1.3.9.02)

- At the moment a stream is resumed, a read-only preview of the current assembly (no user message, no model call, nothing written) fills the "last sent" cache ⇒ zone ≈tokens / total / cache hit show as soon as you are back, without asking a question first.
- A new stream / reset / start is not pre-filled — it still shows `-`, so a preview is never passed off as the previous session's reading.

### 6) New knowledge counted by entries; the decision card carries entry numbers (1.3.9.03)

- The ledger probe counts entries (`## N.` headings in the pitfalls / findings files, `- **D-xxxx**` decision entries) instead of lines, and writes the new entry numbers into the LedgerWrite event body.
- Decision card: the knowledge marker moved off the result prose and onto the end of the intent / result lines.

### 7) Two-library standard spec: range opened upward (1.4.0)

- `tools/closeout/library-specs.xml`: both v1 entries now read `WbFrom 1.3.9` and `WbTo` empty (open upward). The structure spec did not change, so no new Spec was added — 1.4.0 and later still pick v1, and an older WB still shows "unknown".

### 8) Version number

- The five places synced 1.3.9.06 → **1.4.0** (`Directory.Build.props`, `DeployManager.cs`, `suite.xml`, `DEPLOY.md / .zh-CN.md / .ja.md`).

## Verification

- macOS arm64: `dotnet build` 0 errors; 1,645 tests, 0 failed (run serialized — `-parallel none`; two parallel runs each showed one different failure, which single runs pass, i.e. parallel flakiness); TUI2 `--selftest` PASS; `wcm selftest` 17/17 PASS; deploy-manager suite 22/22 PASS; `release-check` PASS on both packages (packaged binaries byte-identical to a fresh build of this source).
- Windows x64: delivery tree updated to r2257 and the instance restarted; deployed `AgentRuntime.Core.dll` FileVersion 1.4.0.0; TUI2 `--selftest` PASS.