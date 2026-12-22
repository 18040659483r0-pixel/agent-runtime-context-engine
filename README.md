# Agent Runtime / WhiteBox · 1.3.9

> 日本語: [README.ja.md](README.ja.md) · 中文: [README.zh-CN.md](README.zh-CN.md) · Release notes: [RELEASE-1.3.9.md](beta/RELEASE-1.3.9.md)

**A single-session agent runtime that is transparent, economical and auditable — and can prove it.**

This is the comprehensive design and delivery report for the current implementation. It is not a diff against
an earlier version: it describes what the system *is* today, what it guarantees, and how every guarantee is
measured.

## Four things that change how a large project feels

**1) Skills — repeatable procedures written once, picked up again in the next session.**

Every job that recurs (sync a tree, cut a release, connect a machine) becomes a skill card: when to use it, the exact commands, the traps already hit, and what "done" looks like. At session start the runtime injects the skill registry one entry at a time (`[skill] id · name — when to read · address`); one skill's description enters the context once per session and the card body is read from disk by its address when the job actually comes up. Next time the work is done the same way: no re-derivation, no drift, no "it worked last time" folklore. A card is read-write — whoever uses it and finds it wrong fixes it on the spot and appends a revision line.

Continuation across sessions is part of the same idea. A new session does not start from zero: it starts from the previous end state. The board and the draft (R4 / R5) are carried over, the per-turn ledger keeps one line each (intent / result / terminal / what is still open), and the skill card says what the finish line is. Nobody hunts for "where did we leave off" — the state is in front of the model before the first token.

**2) Knowledge prefetch — known mistakes avoided before they repeat, and a library that maintains itself.**

Pitfalls, findings and decisions live in a four-layer library (law → question shape → handling unit → verbatim evidence); only layer 1 is resident, the rest is fetched by id. Before doing anything a task writes a `[PREFETCH]` line naming the ids it expects to need, and the runtime expands an L2/L3 id into its children. A task that reaches for a tool without having loaded any knowledge is bounced back once, with copyable candidate ids. The per-task quota follows the hit rate (lower under 50 %, higher over 75 %). What the model feels is plain: it does not walk into the same wall twice, and it does not re-invent a workaround that was already paid for.

The library is not hand-curated. A pitfall or finding written at the source is pulled into layer 4 automatically by the closeout pipeline — verbatim, with a `src=` anchor back to the file — then attached to the layer-3 unit that covers it; the version, the counts and the derived tree are rebuilt mechanically. Nobody tidies it by hand, so it does not rot.

**3) Stable prefix + append-only history — savings that are measured, not hoped for.**

- The prompt is a stack of named zones. The stable prefix (protocol, rules, layer-1 laws, layer-1 stances, memory index) never contains a timestamp, a counter or an environment value; everything that grows is appended at the very end. So the bytes the provider cached last turn are still byte-identical this turn: on a real long session the prefix cache hit was **99.1 %** (296,225 prompt tokens / 293,632 cached, 2026-10-30 run).
- History is append-only: never rewritten, never summarized in place, never folded. When the window fills (80 % of 1,000,000 tokens) the session closes and the next one opens from the end state — not by squeezing the old one. Across 423 turns, the cross-session handover段 went from **45,888 to 16,599 characters (−64 %)** and every task still kept its one-line summary.
- The cost stays visible: per-module byte contribution is shown on the console for exactly the request being sent — `(Cached)` / `(Active)` / `(Runtime)` — read from the same assembly trace that produced it, never from a second estimate.

**4) One agent, several real machines — one context drives many remote WB instances.**

A WB instance can drive other WB instances on other machines through an encrypted remote tool face (RemoteToolFace + SecureLink): send a command, read a file, push a file, `svn update`, build, run the tests — all from inside the same conversation. The remote side enters **controlled mode** (its own model stops and its input is locked), so it is literally a pair of hands on a real OS, not a second agent re-reading the same problem.

What this does for cross-platform work is hard to overstate: one source change is built and verified on **macOS arm64 and Windows x64 in the same turn**, against real hardware and a real filesystem, and the result lands straight back in the model's context. The tax every other multi-machine workflow pays is gone — no "please run this and paste me the output", no hand-off message, no second context re-explaining the task, no waiting for another agent to wake up. **One context pays the tokens; several machines do the work.** That is where the token efficiency comes from: the reading, the reasoning and the fix happen once, and every platform gets it.

---


## Deployment (current: 1.3.9)

Download **deploy-manager-1.3.9-<platform>.tar.gz** from the release, then:

Two packages: **macos-arm64** and **winx64** — pick the one matching your OS.

> **Upgrading from an earlier beta?** Use `dotnet wcm.dll setup --target <dir> --update --yes` to keep `whitebox/workspace`; do not overwrite-install.

```bash
tar -xzf deploy-manager-1.3.9-<platform>.tar.gz
cd deploy-manager-1.3.9-<platform>
dotnet wcm.dll setup      # dir -> provider -> reasoning -> key
./run.sh                  # run.cmd on Windows
```

Defaults: DeepSeek official `deepseek-v4-flash`, reasoning **low**. No config editing required.
Guide: [DEPLOY.md](DEPLOY.md) · [中文](DEPLOY.zh-CN.md) · [日本語](DEPLOY.ja.md)

---

## New in 1.3.9 (beta)

- **Decision library becomes a runtime citizen (protocol v137, clause 32)** — same four-layer shape as the knowledge library (L1 → L2 → L3 → L4, read by id); consult it before choosing a branch, and name the entry on `[DECISION]` (`src=L3-xxxx`); when nothing settles it, register the gap with `[UNCOVERED] D-PENDING | scene: … | options: A=… / B=… | missing: <layer>` and ask.
- **Two-library standard spec ships in the package** — `tools/closeout/library-specs.xml` (a versioned list, one entry per library, with the WB version range). Spec v1 covers WB 1.3.9 only; earlier WB shows "unknown". The closeout check "two-library standard spec" is **block-level** (missing or mismatched ⇒ red, warning that the engine cannot use full functionality).
- **SHIFT+TAB: both libraries as trees** — the knowledge list expands L1 → L2 → L3 → L4 (a prefetched L4 brings its ancestors); the decision library expands likewise, and a referenced entry also brings its descendants down to L4. Knowledge weights are grey again; the whole decision block uses a new water-blue highlight.
- **Uncovered-gap records** — `uncovered-records.xml` stores `[UNCOVERED]` lines with ids (U-0001 …), shown right below the decision library; a new decision mentioning `U-xxxx` removes that record (no repeated asking).
- **Counting and `/think`** — "decision entries used" counts L1/L2/L3/L4 as-is (no folding); `/think` persists `<ReasoningEffort>` to config.xml (top level + active provider), so the next start keeps the level.
- **Fix: `[[` inside model-authored text** — a stray `[[dim]]` in thinking used to grey out everything after it; model text is now escaped before markup.
- Full suite: macOS **1,630 tests** (0 failed with `xUnit.ParallelizeTestCollections=false`); win-x64 **1,615 passed / 14 skipped / 1 known unrelated failure (green when run alone)**; `release-check` PASS on both packages; deploy-manager suite 22/22 PASS.

## Abstract

Most agent runtimes optimise for capability and leave three things unmeasured: what the model was actually
shown, what it cost, and why the runtime did what it did. WhiteBox treats those three as first-class
engineering objects.

A session is **one append-only event stream**. Every byte shown to the model is assembled from a **stable
prefix** (protocol → rules → knowledge L1 → decision L1 → memory index) plus that stream; the prefix is
byte-identical between turns, so the provider's prefix cache does the heavy lifting. Knowledge and decisions
are **two isomorphic four-layer trees** whose bodies are fetched by id and, within a session, assembled at most
once. Every action is a **tagged event**; every judgement is a **gate** with a negative example; every closeout
writes a **receipt** that can be recomputed.

The delivered result on the current build: protocol zone **30 lines / 7,716 tokens**; knowledge tree
**19 / 40 / 65 / 1,422** nodes; decision tree **18 / 23 / 35 / 57** (56 decisions, 0 gaps · 0 orphans);
**1,570 passed / 4 known macOS-only failures (Windows x64: 1,570 passed / 0 failed)** internal tests green. In the reference run (2026-10-30): **99.1 %** prefix-cache hit over a real
long session; the cross-session handoff block for a 423-turn session shrank **45,888 → 16,599 characters (−64 %)** while every task kept a summary line.

---

## 0. The original promise, delivered

The project started with one sentence: *one session, as transparent, as economical and as auditable as
possible.* This release closes that sentence.

| Promise | Mechanism | Reading (2026-12-07) |
|---|---|---|
| **Single session** | One process owns one stream; `/reset` is the only way to end it; `start` opens the next one from the previous end state | `--stream` points at exactly one file; resume/replay is positional, never a merge |
| **Transparent** | Append-only events; `Tag` is identity; the prompt is a computed object, not a template | 12 modules, per-module byte contributions visible in the console (`(Cached) / (Active) / (Runtime)`) |
| **Economical** | Resident = L1 only; L2–L4 fetched by id; one assembly per turn; stable prefix never rewritten | protocol **7,716 tokens** of a 7,700 budget; prefix cache **99.1 %** (296,225 prompt / 293,632 cached — 2026-10-30 run) |
| **Auditable** | Tags, ledgers, gates with negative examples, closeout receipts, decision reports | **18** block/report checks; **242** declared pitfall placements; receipt fingerprint recomputable |

Everything below is the mechanism behind that table.

---

## 1. Why agent runtimes fail these four tests

1. **Transparency dies first.** Prompts are assembled ad hoc; nobody can say which bytes came from which
   source, or whether the "preview" the user saw equals what was sent.
2. **Cost becomes invisible.** A growing history is re-sent wholesale; the bill grows quadratically and the
   cache hit rate is never measured.
3. **Audit becomes archaeology.** The runtime's own decisions (fetch, prune, close out, promote knowledge)
   leave no durable, structured trace — only log lines.
4. **Sessions leak into each other.** Continuity is achieved by carrying everything forward, so each session
   is slower and less predictable than the last.

WhiteBox answers each with a mechanism, not a discipline.

---

## 2. Design invariants

| # | Invariant | Enforced by |
|---|---|---|
| I1 | The stable prefix is byte-identical between turns unless a version event is declared | prefix fingerprint + version ledger |
| I2 | History is append-only; nothing is rewritten or folded | no fold code path exists; window gate closes a session instead |
| I3 | One turn = one assembly; the object shown is the object sent | `Assert.Same(preview.Request, client.LastRequest)` |
| I4 | A node body is assembled at most once per session; later hits return a pointer | fetch-by-id + in-session dedupe |
| I5 | Every judgement has a negative example that turns it red | gate suites (18 runtime checks + 1,570 unit tests) |
| I6 | Nothing is silently skipped: bad input fails closed with a location | parser-level `InvalidDataException` with line numbers |

---

## 3. Architecture

### 3.1 Zones and byte accounting

The prompt is a stack of named regions, each with its own byte budget and lifetime:

| Zone | Contents | Lifetime |
|---|---|---|
| **R1-P** | Protocol zone (v125) — kernel constant, rank 0 | byte-stable until a declared version event |
| **R1** | Rules · knowledge L1 · decision L1 · memory index | stable prefix, re-derived on change only |
| **R2** | Append-only session event stream (the ledger of what happened) | grows by appending, never rewritten |
| **R3** | Focus — what this task is about right now | per turn |
| **R4 / R5** | Board / draft — the work surface carried across sessions | closeout-snapshotted, never silently dropped |

The console shows the real contributions of every module for the last request and the estimate for the next
one, clearly labelled — an estimate is never presented as a fact.

### 3.2 The event stream is the system of record

Every user message, model output, tool call, tool result, hint, decision, interrupt and closeout is one event
with a monotonic sequence and a tag (`E001`, `E002`, …). Position is derived from the stream; nothing outside
it is authoritative. Consequences:

- Crash analysis reads the tail of the stream (the last three events answer "what was it doing?").
- Cross-session handover is positional: `S<k>/E###` anchors, not copied prose.
- Any reading can be recomputed from the file, by anyone, later.

### 3.3 Two books you can keep paging down

The knowledge library records **what we know**; the decision library records **why we chose it**. Both books are organised the same way — a tree of four layers:

- **Layer 1 (always in context)** — the one-line law / stance. You can always see it.
- **Layer 2** — which kind of question it answers.
- **Layer 3** — one small way of handling that kind of question.
- **Layer 4** — verbatim evidence: the original sentence, that incident, that pitfall — with a `src=` anchor pointing back to the file it came from.

The usage is plain: only layer 1 rides in the prefix; when a real question of that kind comes up, follow the ids listed by layer 1 downward and fetch the evidence at layer 4. Once fetched, a node body is not fetched again in the same session.

Two hard rules: a node has exactly one parent (no straddling), and every layer must really be *grouping* — one L1 covering a single L2 means the abstraction failed and the chain gate turns red.

Reference corpus: knowledge **19 / 40 / 65 / 1,422** nodes (1,570 edges); decisions **18 / 23 / 35 / 57** (56 entries).

### 3.4 Twelve modules, one assembly

| Module | Role | Typical bytes |
|---|---|---|
| protocol | kernel contract (R1-P) | ~28.1 k chars |
| rules | engineering rules | ~31 k chars |
| knowledge | L1 laws | ~5.6 k chars |
| decision | L1 orientations | ~1.5 k chars |
| memory-index | paged index; fetched on demand | 0 resident |
| append-stream | session history | grows |
| task-ledger | one line per turn: intent / result / terminal / open | ~0.3 k chars |
| tool | tool face (protocol zone) | 0 resident |
| note | per-turn scratch | 0 when unused |
| current-tail | board (R4) | small |
| dynamic-draft | draft (R5) | small |
| focus | R3 focus | small |

The console labels each module by the bytes it actually contributed this turn: `(Cached)` assembled into the
request, `(Active)` live store fetched on demand, `(Runtime)` mounted but contributing nothing. The label is
derived from the same assembly trace that produced the request — not from a second calculation.

### 3.5 Session lifecycle

```
closeout (converge + watermark + end-state snapshot)
   → reset (archive the old stream, session closed)
      → start (new empty stream, board/draft inherited from the snapshot)
```

- Closeout runs a fixed pipeline: `--check` → `--apply` → `--promote` → `--close` → `--check`, with
  `--l4-sync` moving new evidence into L4 and `--kn-plan/--kn-link` attaching it to the right parents.
- The pipeline is *mechanical*: moving text, bumping versions, re-deriving indexes. Semantic judgement belongs
  to the model; the runtime never guesses meaning.
- A closed session does not block the next one: on boot the runtime sees `closed` and starts a fresh stream,
  printing exactly what it inherited.

---

## 4. Mechanisms

### 4.1 Economy

- **Residency is a decision, not an accident.** Only L1 of each tree lives in the prefix; the rest is addressable.
- **One assembly per turn.** The preview object is what gets sent; proving it is a reference equality test.
- **Stable prefix.** No timestamps, counters or environment values may appear before the growing part; growth
  always goes last. That single rule is what keeps the cache hit near the theoretical maximum.
- **Window as a boundary, not a squeeze.** At 80 % of a 1,000,000-token window the session closes out and
  continues in a new one, instead of degrading silently.

### 4.2 Transparency

- **Every byte has an owner.** Zone stack, per-module contributions, cache hit rate, context total — all read
  from one assembly trace.
- **Two numbers that must not be conflated**: "this task wrote" (accumulated) and "current context" (last sent
  prompt). They are displayed separately and labelled.
- **Readings come from structured sources** (event kinds, ledgers), never from scraped human-readable text.

### 4.3 Auditability

- **Gates with teeth.** 18 runtime checks: prefix/version, corpus lock, ledger reconciliation, archive parity,
  unreviewed files, reachability preconditions, deletion registry, knowledge-tree chain (single parent / layer
  order / reachability / depth), L4 source anchors, decision-tree chain, decision-library promotion, growth
  since last release, and pitfall-placement completeness. Each block-level gate is proven by a negative example
  that must turn red.
- **Declared placement.** Every new pitfall must be declared as `gate / resident / human / todo` with a
  non-dangling pointer (242 declarations today; `todo` capped by an explicit baseline so debts cannot accumulate
  silently).
- **Receipts.** Closeout writes a receipt with a fingerprint; a changed workspace with an unchanged receipt is
  itself a red check.

### 4.4 Autonomy with stop points

- The decision library encodes *orientations* (L1) down to verbatim precedents (L4). When a decision is needed,
  the default is to **stop and ask** with one to three options, each with consequences, and a recommendation
  that cites the L1 it follows.
- Continuous work is bounded by **explicit stop points**: if the user names a stop, the runtime fills the
  intermediate decisions from the library and stops exactly there; if no stop is named, it asks for one first.
- This is why "autonomous" does not mean "unaccountable": every automatic choice points back to a library entry.

### 4.5 One console, three languages

- A single terminal surface (TUI2) replaced the earlier console entirely in v9.0; the old one is retired, not
  hidden behind a flag.
- The interface is a **strongly-typed string table**: 89 keys × English / 日本語 / 中文, English by default,
  switchable at runtime. A missing or misspelled key is a compile error, and a test asserts that no CJK can
  appear on an English screen.
- Diagnostics survive the removal: unhandled exceptions still write a crash record (stream tail + pointer +
  managed stack).

---

## 5. Evaluation (measured, not asserted)

Protocol, knowledge, decision and test readings are refreshed to the current build (2026-12-07). Cache, ledger and
closeout figures are from the reference run on 2026-10-30 (they are load/latency observations, not version facts).

| Metric | Value |
|---|---|
| Protocol zone | v130 · 30 lines · 30,862 chars · **7,716 tokens** (budget 7,800) |
| Knowledge tree | **19 / 40 / 65 / 1,422** nodes · 1,570 edges · 0 orphans |
| Decision tree | **18 / 23 / 35 / 57** · **56 / 56** converged · 0 gaps · 0 orphans |
| Tests (internal build) | **1,570 passed / 4 known macOS-only failures (Windows x64: 1,570 passed / 0 failed)** |
| Tests (public slice) | same suite minus **2 internal-only gates** (they require the private pitfall corpus) |
| Prefix-cache hit (real 296 k-token session) | **99.1 %** (293,632 / 296,225) |
| Cross-session handoff block (423 turns) | **45,888 → 16,599 chars (−64 %)** · all 13 tasks keep a summary line (old format left 10 of 13 as “see ledger only”) |
| Pre-publish scan | **0 hard findings** over 635 files |

Reproducing any row requires only the repository and the commands in §7.

---

### 5.1 Fresh-install comparison (2026-12-07)

Both sides were **fresh installs** (WB via `wcm setup` into an empty directory; OpenClaw with an empty workspace and state), same provider and model `deepseek-v4-flash`, same thinking level. 8 tasks (arithmetic, exact reads, precise edit, command rc, file creation, batch read, large file, summary write), **N=3**, interleaved, materials restored before each run.

| Metric (8 tasks, medians) | WB 1.3.5 | OpenClaw (fresh) |
|---|---|---|
| Correctness | **24 / 24** | **24 / 24** |
| Wall clock, total | **64.2 s** | 76.5 s |
| Prompt tokens | **223k** | 676k |
| Cache hit | **96.7%** | 78.2% |
| Completion tokens | 9.8k | 5.5k |
| Runtime overhead | **1.07 s** total | not exposed |

**Reading**: latency is on par (and lower in this run), prompt volume is about one third, and cost is about one fifth at the same prices — the runtime itself contributes only ~0.13 s per task.

## 6. What we deliberately do not do

- **No semantic guessing in the runtime.** If the model's structure cannot be parsed, the runtime reports the
  location and stops; it does not invent a plausible reading.
- **No silent degradation.** Missing resources produce `source_missing`; readings that cannot be taken say so
  instead of printing zero.
- **No unbounded context.** There is no folding or summarisation of history; the session boundary is explicit.
- **No hidden writes.** Every mutation of durable state goes through a named, greppable entry point, and the
  closeout receipt covers them.
- **No multi-user or parallel-session claims.** One session at a time is a design decision, not an oversight;
  parallelism is a separate research direction.

## 7. Reproducibility

```bash
cd kernel
dotnet build AgentRuntime.slnx -c Release          # 0 errors
dotnet test tests/AgentRuntime.Tests -c Release    # 1,570 tests (2 internal-only gates need the private corpus)
dotnet src/AgentRuntime.Cli/bin/Release/net10.0/AgentRuntime.Cli.dll --protocol-show
dotnet src/AgentRuntime.Cli/bin/Release/net10.0/AgentRuntime.Cli.dll --kn-check whitebox/workspace
```

`--protocol-show` prints version, size and budget; `--kn-check` prints node counts per layer, edge count and a
byte-for-byte check of the derived layer. Same input, same reading.

## 8. Roadmap

- **Parallel multi-task architecture study (v2.X.X)** — the next major version will explore running several tasks in parallel: it will clearly burn tokens faster, but wall-clock efficiency could rise a lot. This is not a v1.X.X matter.

## Boundary and licence

Private workspace, the internal pitfall corpus and training data are not part of the public slice.
Code: MIT (see `LICENSE`). Corpus: see `kernel/benchmark/AgentRuntime.Benchmark/corpus/NOTICE.md`.


## 9. Source and downloads

- **Source**: [https://github.com/18040659483r0-pixel/agent-runtime-context-engine](https://github.com/18040659483r0-pixel/agent-runtime-context-engine)
- **All releases**: [https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases)
- **macOS arm64**: [deploy-manager-1.3.9-macos-arm64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.9/deploy-manager-1.3.9-macos-arm64.tar.gz)
- **Windows x64**: [deploy-manager-1.3.9-winx64.tar.gz](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.9/deploy-manager-1.3.9-winx64.tar.gz)
- **Checksums**: [macOS](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.9/deploy-manager-1.3.9-macos-arm64.tar.gz.sha256) · [Windows](https://github.com/18040659483r0-pixel/agent-runtime-context-engine/releases/download/v1.3.9/deploy-manager-1.3.9-winx64.tar.gz.sha256)
