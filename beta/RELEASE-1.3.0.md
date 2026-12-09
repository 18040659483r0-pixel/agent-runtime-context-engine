# Agent Runtime / WhiteBox · **1.3.0 (beta)**

> 中文: [RELEASE-1.3.0.zh-CN.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.zh-CN.md) · 日本語: [RELEASE-1.3.0.ja.md](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/blob/v1.3.0/beta/RELEASE-1.3.0.ja.md)

> ⬇️ Downloads: release page → Assets.

**One knowledge file for every callable capability — and an update path that actually mounts it.**

| Asset | Platform | SHA-256 |
|---|---|---|
| `deploy-manager-1.3.0-macos-arm64.tar.gz` | macOS arm64 | `da8d0899a9f86044f2a56bc51d9da924fd84036e52d40ff55e2e6d75d9d5a589` |
| `deploy-manager-1.3.0-winx64.tar.gz` | Windows x64 | `77df8f575880d29b912f80f816c9d5cc0ca8d817552be3089ce5af3f6956a2d1` |

> **Upgrading?** `dotnet wcm.dll update --target <dir> --yes` keeps workspace / config / key / user extensions,
> and now mounts new modules in the template's order (self-healing an already-misplaced entry). Do not overwrite-install.

## Changes since 1.2.8

### 1) Protocol v127 — unified Skill / runtime knowledge

- Rule 29 joins Skill and runtime knowledge into one protocol section. All callable capability is a Skill; the model reads **one** file on demand instead of loading everything.
- New workspace file `whitebox/workspace/runtime-skill-knowledge.md` (Schema-Version 2): registered ≠ mastered; destructive / system / network actions still require authorization; workflows reference Global Skill IDs only.
- New module `runtime-skill-knowledge` (zero injection — it changes no prompt byte). Fresh installs and updates show **13 modules**.
- New checker: `tools/skill-knowledge` (`check` / `list` / `show` / `selftest`).
- Protocol budget: **29 lines / 30,207 chars / 7,552 tokens** (gate 7,700).

### 2) `found` lists parse as lists

- Multiple `- …` bullets under `found [knowledge]:` now land as separate findings; placeholder `****` shells no longer appear.
- Verified with two consecutive reports: 4 non-empty findings, categories preserved.

### 3) Long replies no longer leak draft text

- Replies that exceed one card are chunked; the card shows the final answer, not `[TAIL]` / `[DRAFT]` body text.

### 4) Closeout works on the first run

- The closeout watermark is seeded from a template (`memory/closeout-watermark.md` with a `## 水位` anchor), so the first `--close` no longer falls back to a manual read.
- Runtime-generated filenames are ASCII: `memory/closeout-watermark.md`. Legacy `memory/收尾水位.md` is still read (read-only fallback), mapping documented in `FILENAME-ALIASES.md`.
- Write-guard fix: a legacy `requirements-user/closeout.xml` that still names the old watermark no longer blocks the new file — the two names are aliases for ownership, and `update` repairs the user declaration path.

### 5) Deployment manager

- `wcm update` now **mounts modules added by this release** into `config.xml` (idempotent, config backed up, everything else untouched), in **template order** (`append-stream` → `runtime-skill-knowledge` → `tool`). A misplaced entry from an earlier build is moved back into place.
- Rollback, dry-run, running-instance guard and automatic rollback on failed self-test are unchanged.

## Verification

- Unit tests: **1,462 / 1,462**.
- Deployment suite: **22 / 22** (includes D21 “mount missing module” and D22 “TUI must actually start after update”).
- `release-check` passes for both packages (packaged TUI2 is byte-identical to this source build).
- Windows x64: verified end-to-end by the Windows-side operator (update path, module order, startup, `--selftest`, `--close`).

## Upgrading

```bash
# preview
dotnet wcm.dll update --target <install-dir> --dry-run
# apply (keeps workspace / config / key / requirements-user)
dotnet wcm.dll update --target <install-dir> --yes
```

If the new build cannot start, the manager rolls back automatically. Manual rollback: `dotnet wcm.dll rollback --target <install-dir> [--list]`.
