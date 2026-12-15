# Night Owl Company: architecture guide to the forked codebase

> A visual map of `main` (forked from **Munder Difflin Classic 0.6.0**), written so we can extend it
> with our own spec, mainly **UI/UX** and **AI observability**.
> Snapshot: `main` @ `d98dc47f` (15 Dec 2026). Code is the source of truth; this is the map.
>
> Upstream design docs worth reading next: [`HIVE.md`](../../HIVE.md) (multi-agent layer),
> [`SPEC.md`](../../SPEC.md) (terminal/event plane), [`DESIGN.md`](../../DESIGN.md) (visual tokens),
> [`TELEMETRY.md`](../../TELEMETRY.md) (outbound analytics contract),
> [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md) (upstream's short contributor map).

## Contents

1. [What the app is, in one picture](#1-what-the-app-is-in-one-picture)
2. [Codebase at a glance](#2-codebase-at-a-glance)
3. [Process and trust boundaries](#3-process-and-trust-boundaries)
4. [Main process modules](#4-main-process-modules)
5. [Agent lifecycle](#5-agent-lifecycle)
6. [The hive: messaging and coordination](#6-the-hive-messaging-and-coordination)
7. [Hook event plane and avatar state](#7-hook-event-plane-and-avatar-state)
8. [Renderer (frontend) structure](#8-renderer-frontend-structure)
9. [State and storage](#9-state-and-storage)
10. [Observability today](#10-observability-today)
11. [Guardrails and control](#11-guardrails-and-control)
12. [Inbound channels: voice, Slack, webhooks, schedules](#12-inbound-channels-voice-slack-webhooks-schedules)
13. [Where UI/UX and observability live, and how to extend them](#13-where-uiux-and-observability-live-and-how-to-extend-them)
14. [Gotchas for contributors](#14-gotchas-for-contributors)

---

## 1. What the app is, in one picture

An **Electron desktop app** that runs a team of real AI CLI agents (Claude Code, Codex, Gemini,
Grok, OpenCode, …) as an "office" you can watch. Each agent is a real terminal process. They
coordinate through a local git repo of plain files (the **hive**). One privileged agent,
**Michael** (the "god" agent), orchestrates the floor and escalates to you only when it matters.

```mermaid
flowchart LR
    You(["You"])
    subgraph App["Electron app"]
        UI["Renderer (React + Pixi)<br/>office floor, terminals,<br/>kanban, memory, traces"]
        Main["Main process (Node)<br/>spawn, route, observe, guard"]
    end
    subgraph Agents["Agent processes (node-pty)"]
        God["Michael / god agent"]
        A1["Worker A (claude)"]
        A2["Worker B (codex)"]
        A3["Worker C (gemini …)"]
    end
    Hive[("Hive<br/>local git repo of files<br/>memory, inbox/outbox,<br/>tasks.json, log.jsonl")]
    Ext["Slack / Webhooks /<br/>Schedules / Voice"]

    You <--> UI
    UI <-- "IPC (window.cth)" --> Main
    Main -- "spawn + pty bytes" --> Agents
    Agents -- "hooks + OTel" --> Main
    Agents -- "read/write own files" --> Hive
    Main -- "route mail, single git committer" --> Hive
    Ext --> Main
    God -. "delegates via outbox" .-> A1 & A2 & A3
```

---

## 2. Codebase at a glance

| Area | Path | Size (approx.) | What lives there |
| --- | --- | --- | --- |
| Main process | `src/main/` | 119 files, ~44k lines | Electron entry (`index.ts`, 8.4k lines), hive, pty, telemetry, breaker, integrations |
| Core (Electron free) | `src/core/` | 21 files | Spawn path, hook server, git safety, secrets, fleet snapshot |
| Preload bridge | `src/preload/` | ~1.9k lines | Typed `window.cth` API, ~326 IPC calls |
| Renderer | `src/renderer/src/` | 309 files, ~55k lines | React UI, Pixi office scene, zustand store, IDE, realtime voice |
| Shared | `src/shared/` | 132 files, ~19k lines | Pure logic + types used by both sides (unit tested) |
| Tests | `test/*.test.cjs` | 122 files | `node --test`, mostly against `src/shared` and core logic |
| Resources | `resources/` | | Hook shims, sidecars (`kg.cjs`, Slack trigger), bundled skills |
| Marketing / blog | `docs/`, `blog/`, `landing-remotion/`, `seo/` | | GitHub Pages site, not part of the app |

**Stack:** Electron 32 · electron-vite · React 18 · zustand · Pixi.js 8 · xterm.js 5 · node-pty ·
better-sqlite3 · Monaco/CodeMirror · i18next (11 locales) · OpenAI Realtime (voice) · PostHog (anonymous analytics).

```mermaid
flowchart TB
    subgraph src
        main["src/main<br/>Node / Electron main"]
        core["src/core<br/>no electron imports"]
        preload["src/preload<br/>contextBridge"]
        renderer["src/renderer/src<br/>React app"]
        shared["src/shared<br/>pure TS, both sides"]
    end
    main --> core
    core --> main
    main --> shared
    core --> shared
    renderer --> shared
    renderer -- "window.cth only" --> preload
    preload -- "ipcRenderer.invoke / on" --> main
```

> `src/core` is the slow extraction of logic out of `index.ts` so it can run and be tested without
> Electron (`PtyOwner`, `OfficeHost` interfaces in `src/core/host.ts` stand in for windows).

---

## 3. Process and trust boundaries

```mermaid
flowchart TB
    subgraph R["Renderer process (sandboxed, no Node)"]
        React["React UI + zustand"]
        Pixi["Pixi office floor"]
        Xterm["xterm.js terminals"]
        RT["Realtime voice session<br/>(WebRTC to OpenAI)"]
    end
    subgraph P["Preload"]
        Bridge["window.cth<br/>typed API"]
    end
    subgraph M["Main process (Node, trusted)"]
        IPC["ipcMain handlers<br/>(index.ts)"]
        PTY["PtyManager"]
        HS["HookServer<br/>UDS + loopback HTTP"]
        OT["TelemetryCollector<br/>OTLP/HTTP on 127.0.0.1"]
        BR["Integration broker<br/>loopback secret proxy"]
        Sec["Sealed secret store"]
    end
    subgraph C["Agent CLIs (child processes)"]
        CLI["claude / codex / gemini / …"]
        Shim["hook shims<br/>cth-hook, agy-hook, …"]
    end

    React --> Bridge --> IPC
    IPC --> PTY --> CLI
    CLI --> Shim --> HS
    CLI -- "OTel push" --> OT
    CLI -- "HTTP via capability token" --> BR
    BR --> Sec
    RT -- "ephemeral token only" --> IPC
```

Key boundaries:

- The renderer **never** touches the filesystem, git, secrets or child processes directly. Everything
  goes through `window.cth` (`src/preload/index.ts`).
- All listeners that agents talk to (hook HTTP, OTel collector, integration broker, Slack reply
  server) bind to **127.0.0.1** and are the security boundary.
- Real API keys never cross IPC. Voice gets a short-lived ephemeral token; agents get a capability
  token for the broker, which injects the real secret upstream.

---

## 4. Main process modules

`src/main/index.ts` is the composition root: it constructs every manager, wires the callbacks
between them, registers IPC handlers and runs the timers ("beats").

```mermaid
flowchart LR
    Index["index.ts<br/>composition root"]

    subgraph Agents["Agent runtime"]
        Spawn["core/spawnAgent.ts<br/>THE spawn path"]
        Pty["pty.ts PtyManager<br/>+ ptySubmit.ts"]
        Prov["shared/agentProvider.ts<br/>12 engine presets"]
        Wake["workerWake.ts<br/>inbox-wake watchdog"]
    end

    subgraph HiveG["Hive / coordination"]
        Hive["hive.ts HiveManager<br/>5.6k lines"]
        Commit["hiveCommitQueue.ts<br/>single git committer"]
        Roster["roster.ts"]
        Fleet["core/fleet.ts<br/>fleet.json"]
    end

    subgraph Obs["Observability"]
        Hook["core/hookServer.ts"]
        Tel["telemetry.ts<br/>OTel collector"]
        Trans["transcript.ts<br/>JSONL fallback"]
        Usage["usage.ts · pricing.ts<br/>tokenUsage.ts · costLifetime.ts"]
        Limits["usageLimits.ts<br/>5h / weekly plan limits"]
        Hist["historyService.ts"]
        Ana["analytics.ts<br/>PostHog, outbound"]
    end

    subgraph Guard["Guardrails"]
        Breaker["breaker.ts"]
        Control["control.ts"]
        Live["liveCount.ts"]
    end

    subgraph Mem["Memory"]
        Memory["memory.ts<br/>MemPalace CLI"]
        Reflect["reflect.ts<br/>memory.md budget"]
        KG["knowledge.ts<br/>knowledge graph"]
    end

    subgraph In["Inbound / integrations"]
        Slack["slack*.ts"]
        Webhook["webhook.ts"]
        Sched["missions / triggers"]
        RTm["realtime*.ts<br/>voice Michael"]
        Broker["integrationBroker.ts"]
    end

    Index --> Agents & HiveG & Obs & Guard & Mem & In
    Spawn --> Pty
    Spawn --> Hive
    Hook --> Hive
    Hook --> Control
    Hook --> Breaker
    Tel --> Usage --> Breaker
    Hive --> Commit
```

| Module | Responsibility |
| --- | --- |
| `core/spawnAgent.ts` | Provider inference, missing-CLI card + installer, worktree isolation, hive provisioning, resume flags, then `PtyManager.spawn` |
| `pty.ts`, `ptySubmit.ts` | node-pty lifecycle, streams bytes on `pty:data:<id>`; safe "type into the terminal" submission |
| `hive.ts` | On-disk multi-agent layer: registry, memory, mailboxes, router, tasks, `log.jsonl`, cost ledger, hook wiring per engine |
| `hiveCommitQueue.ts` | Batches hive changes into git commits off the main thread |
| `core/hookServer.ts` | Receives lifecycle hooks from every agent, decides hook replies (drain inbox, deny, steer, halt), fans events to windows |
| `telemetry.ts` | Embedded OTLP/HTTP JSON collector for Claude Code metrics + logs |
| `breaker.ts`, `control.ts` | Runaway/cost circuit breaker policy; per-agent pause, steer, halt, tool gates |
| `memory.ts`, `reflect.ts`, `knowledge.ts` | Semantic memory (MemPalace), memory file budget, knowledge graph |
| `db.ts` | SQLite: window bounds + command history |
| `retention.ts` | The only code that deletes user data (hourly sweep) |
| `analytics.ts` | Anonymous outbound product analytics (allowlisted, see `TELEMETRY.md`) |

---

## 5. Agent lifecycle

### 5.1 Spawn sequence

```mermaid
sequenceDiagram
    autonumber
    participant UI as Renderer (AddAgentModal / useHive)
    participant IPC as window.cth → ipcMain
    participant SP as core/spawnAgent
    participant H as HiveManager
    participant P as PtyManager
    participant CLI as Agent CLI
    participant HS as HookServer
    participant T as TelemetryCollector

    UI->>IPC: pty spawn (agent opts, provider, model, cwd)
    IPC->>SP: spawnAgentCore(opts, owner)
    SP->>SP: infer provider, check CLI installed + signed in
    alt CLI missing
        SP-->>UI: cliMissing card (Install runs installer)
    end
    SP->>SP: optional git worktree (isolate)
    SP->>H: ensureAgent(meta)
    H->>H: write agents/<id>/identity.md, memory.md, inbox/, outbox/
    H->>H: install hook bridge (settings / hooks.json / plugin / proxy)
    H->>H: env: OTEL_* (claude), MEMPALACE_*, secrets, broker token
    H-->>SP: args + env
    SP->>P: spawn(cmd, args, env, cwd)
    P->>CLI: node-pty process
    P-->>UI: pty:data:<id> stream (xterm)
    CLI->>HS: SessionStart hook
    HS-->>UI: hive:hookEvent
    CLI->>T: OTLP metrics/logs every 2–5 s
    T-->>UI: telemetry:event
    IPC-->>UI: hive:agentSpawned
```

### 5.2 Agent status state machine (renderer view)

Status is derived in `src/renderer/src/hooks/useHive.ts` from hook events, with breaker state taking
precedence and PTY silence as a fallback for engines without a turn-end hook.

```mermaid
stateDiagram-v2
    [*] --> booting: spawn
    booting --> idle: SessionStart
    idle --> working: UserPromptSubmit / PreToolUse
    working --> working: PreToolUse → move to station<br/>PostToolUse
    working --> idle: Stop / SubagentStop<br/>or PTY quiet (non-Claude)
    working --> blocked: Notification (permission prompt)
    blocked --> working: human approves in terminal
    idle --> working: inbox nudge / queued message delivered
    working --> breaker: breaker level ≠ healthy
    breaker --> working: de-escalates on healthy beat
    breaker --> stopped: hardStop (off by default)
    idle --> sleeping: sleep / hold
    sleeping --> idle: wake
    working --> exited: pty exit
    idle --> exited: pty exit / archive
    exited --> booting: respawn / resume session
    exited --> [*]
```

### 5.3 Engines and how they report back

Twelve presets in `src/shared/agentProvider.ts`. Each declares a **bridge**, which decides how much
the app can observe and control:

```mermaid
flowchart LR
    subgraph Native["Native hooks (richest)"]
        claude["claude<br/>hooks + OTel + transcript"]
    end
    subgraph Hooks["Hook bridges (shim)"]
        codex["codex"]
        gemini["gemini"]
        agy["antigravity"]
        opencode["opencode (plugin)"]
        pi["pi"]
    end
    subgraph Proxy["Proxy bridge (synthesized events)"]
        qwen["qwen"]
        crush["crush"]
        grok["grok …"]
    end
    subgraph None["No bridge"]
        custom["custom command<br/>PTY only"]
    end
    Native --> HS["HookServer"]
    Hooks --> HS
    Proxy -- "CostSample + synthesized idle" --> HS
    None -. "PTY quiescence only" .-> UI["Renderer"]
```

> Observability implication: only **Claude Code** gives OTel tool spans today. Codex and Antigravity
> have their own usage readers (`codexUsage.ts`, `agyUsage.ts`); proxy engines send `CostSample`.
> A custom command gives you nothing but terminal bytes.

---

## 6. The hive: messaging and coordination

The hive is `<harnessHome>/hive/`, a local git repo. Agents write only inside their own folder;
the main process is the only router and the only git committer.

```mermaid
flowchart TB
    subgraph HiveDir["<harnessHome>/hive/  (git repo)"]
        PROTO["PROTOCOL.md"]
        REG["registry.json<br/>roster, roles, status"]
        BOARD["board.md<br/>shared blackboard (god writes)"]
        TASKS["tasks.json<br/>task ledger / kanban"]
        LOG["log.jsonl<br/>append-only event log"]
        COST["cost-ledger.jsonl"]
        FLEET["fleet.json<br/>live snapshot for Michael"]
        subgraph AG["agents/&lt;id&gt;/"]
            ID["identity.md"]
            MEM["memory.md (+ archives)"]
            IN["inbox/  → .done/"]
            OUT["outbox/"]
            CUR["cursor.json"]
        end
    end
```

### Message flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Agent B
    participant FS as hive files
    participant R as Router (HiveManager.routeOnce, every 1.5 s)
    participant G as Commit queue
    participant HS as HookServer
    participant C as Agent C
    participant UI as Renderer

    B->>FS: write agents/B/outbox/<msg>.json (act: request, to: C)
    R->>FS: drain outbox → agents/C/inbox/<msg>.json
    R->>FS: append log.jsonl {kind: message}
    R->>G: commit(msg) — batched git add/commit
    R-->>UI: hive:message
    C->>HS: Stop hook (turn ended)
    HS->>FS: unread mail in C's inbox?
    alt mail waiting
        HS-->>C: {"decision":"block","reason": messages}
        C->>C: keeps working on the request
        C->>FS: reply via agents/C/outbox (act: inform/done, hops+1)
    else idle with mail and no hook path
        Note over UI,C: useHive / workerWake types a guarded inbox nudge into the PTY
    end
```

Message schema (FIPA-lite speech acts) is in `HIVE.md §4`; the TypeScript shape is
`HiveMessage` in `src/preload/index.ts`. Anti-loop rules: `hops` cap, only
`request|query|propose` require replies, idempotent via `cursor.json`.

### Orchestration

```mermaid
flowchart LR
    Human(["You"]) -- "command bar / voice / Slack / webhook" --> God["Michael (god)"]
    God -- "routine: resolve itself" --> God
    God -- "request + task spec" --> W1["Worker"] & W2["Worker"]
    W1 & W2 -- "done / inform" --> God
    God -- "critical: spend, deletion, scope" --> Ask["Ask me tab<br/>(human questions in tasks.json)"]
    Ask --> Human
    HB["Heartbeat mission<br/>(off by default)"] -. "digest" .-> God
```

---

## 7. Hook event plane and avatar state

Every lifecycle event from every agent arrives at one place, `HookServer.handle()`, by one of two
transports (Unix socket via a shim, or loopback HTTP for Claude Code 2.1.63+). It does three things
with it: **reply** to the agent (control), **record** facts (usage, sessions, proofs), and **fan out**
to every floor window.

```mermaid
flowchart LR
    CLI["Agent CLI"] -- "shim → UDS" --> HS
    CLI -- "native http hook" --> HS
    HS["HookServer.handle()"]

    HS -- "reply: deny / additionalContext /<br/>continue:false / block+inbox" --> CLI
    HS --> CR["ControlRegistry<br/>pause, steer, halt, gates"]
    HS --> BK["CircuitBreaker<br/>recordToolUse / recordError"]
    HS --> HV["HiveManager<br/>sessions, log.jsonl"]
    HS --> WW["WorkerWakeWatchdog"]
    HS -- "fanOutHookSink" --> W["all floor windows"]

    W -- "hive:hookEvent" --> UH["useHive.ts"]
    W -- "hive:contextUpdate" --> UH
    W -- "hive:modelUpdate" --> UH
    W -- "control:approvalRequest<br/>(focused window only)" --> UH
    UH --> ST["zustand store<br/>Agent.status / station / action"]
    ST --> FL["OfficeFloor (Pixi)<br/>character walks to station"]
    ST --> CARD["AgentStrip / AgentCard / badges"]
```

Tool → station mapping (`stationForTool` in `useHive.ts`) is what makes characters walk:

| Tool | Station | Carry glyph |
| --- | --- | --- |
| Read / Grep / Glob / list | `shelf` | Read |
| Bash / run_command | `terminal` | Bash |
| WebFetch / WebSearch | `web` | WebFetch |
| Edit / Write / patch | `desk` | Write |
| TodoWrite | `board` | |
| `mcp__*` | `mcp` | MCP |

The renderer `HookEvent` contract is deliberately small (`src/shared/hookEvents.ts`: event, tool,
notificationType, source, message, blocked, promptTail) and validated before crossing IPC.

---

## 8. Renderer (frontend) structure

### 8.1 Layout

```mermaid
flowchart TB
    App["App.tsx"]
    App --> Boot["BootSplashGate / MichaelBooting /<br/>OnboardingWizard / HivePicker"]
    App --> Top["Window bar: LimitsChip, UpdateBadge,<br/>theme, WindowMenuButton"]
    App --> Strip["AgentStrip<br/>(roster cards, drag reorder)"]
    App --> Center["CommandCenterPanel<br/>(Michael's surface)"]
    App --> Side["AgentDetailPanel<br/>(selected agent sidebar)"]
    App --> Over["Overlays: FullscreenTerminal (focus mode),<br/>TaskDetailOverlay, IdePanel, SettingsModal,<br/>AddAgentModal, toasts"]

    Center --> T1["terminal"]
    Center --> T2["floor (OfficeFloor, Pixi)"]
    Center --> T3["tasks (TasksKanban)"]
    Center --> T4["human (AskMeTab)"]
    Center --> T5["triggers / trigger-history"]
    Center --> T6["memory / graph"]
    Center --> T7["activity (log.jsonl + board.md, polled 3 s)"]
    Center --> T8["skills / workers"]

    Side --> S1["terminal (PtyTerminalView)"]
    Side --> S2["history (HistoryView, transcript)"]
    Side --> S3["git (GitTab)"]
    Side --> S4["messages (ThreadsPanel)"]
    Side --> S5["traces (ToolWaterfall)"]
```

### 8.2 Renderer data flow

```mermaid
flowchart LR
    subgraph MainSide["Main"]
        E1["hive:* events"]
        E2["telemetry:event"]
        E3["control:breakerState"]
        E4["pty:data:&lt;id&gt;"]
        Q["invoke: hiveLog, hiveBoard,<br/>tasks, history, spans …"]
    end
    subgraph Hooks["React hooks"]
        UH["useHive"]
        UT["useTelemetry<br/>useFleetTelemetry / useAgentSpans"]
        TP["terminalPool<br/>(xterm instances)"]
        UR["useRestoreTeam"]
    end
    subgraph Store["zustand (store/store.ts)"]
        AG["agents[]"]
        QU["queues (message queue)"]
        UIS["ui: selection, tabs,<br/>focus mode, IDE"]
    end
    subgraph Views["Views"]
        FL["OfficeFloor"]
        CC["CommandCenterPanel"]
        AD["AgentDetailPanel"]
        TW["ToolWaterfall"]
    end
    E1 --> UH --> Store
    E3 --> UH
    E2 --> UT --> TW
    E3 --> UT
    E4 --> TP --> AD
    Q -- "polling" --> CC
    UR --> Store
    Store --> FL & CC & AD
```

### 8.3 Directory map

| Path | Purpose |
| --- | --- |
| `App.tsx`, `main.tsx` | Shell, layout, boot gating |
| `store/` | `store.ts` (single zustand store, ~1.4k lines), `config.ts`, `taskLedger.ts`, `focusMode.ts`, `mockEvents.ts` (legacy demo loop) |
| `hooks/` | `useHive.ts` (event glue, 1.7k lines), `useTelemetry.ts`, restore/respawn, queue delivery |
| `components/` | ~80 panels and widgets (pixel UI kit: `PixelPanel`, `PixelButton`, `PixelBadge`) |
| `scene/office/` | Pixi floor: `OfficeFloor.tsx` (2k lines), `Character.ts`, `Camera.ts`, pathfinding, bubbles, themes, seasons |
| `design/` | `tokens.css` / `tokens.ts` (design source of truth), theme (light/dark), seasons |
| `ide/` | Monaco-based mini IDE (files, diff, source control) |
| `realtime/` | Voice Michael (WebRTC), cost HUD, completion toasts |
| `i18n/` | i18next with 11 locales, RTL support |

---

## 9. State and storage

```mermaid
flowchart TB
    subgraph UD["Electron userData (per user)"]
        CFG["config.json<br/>HarnessConfig"]
        DB[("SQLite (db.ts)<br/>kv, command_history")]
        SEC["sealed secrets<br/>integration-secrets.json"]
        STORES["~20 small stores<br/>(slack/worker/trigger history …)"]
        TID["telemetry-install-id"]
    end
    subgraph HH["&lt;harnessHome&gt;  (user-chosen folder)"]
        ROS["roster.json<br/>floor cards"]
        subgraph HV["hive/  (git)"]
            H1["registry.json · tasks.json · board.md"]
            H2["log.jsonl · cost-ledger.jsonl"]
            H3["fleet.json · token-usage.json"]
            H4["agents/&lt;id&gt;/ memory, mailboxes"]
        end
        PAL["MemPalace store<br/>(semantic memory)"]
    end
    subgraph EXT["Engine-owned (read only)"]
        CT["~/.claude/projects/*.jsonl<br/>transcripts"]
        CX["CODEX_HOME sessions"]
    end
    subgraph MEMO["In memory only"]
        SP["tool span ring buffer<br/>(200 / agent)"]
        LS["renderer localStorage<br/>+ zustand"]
    end
```

| Data | Where | Durable? | Who writes |
| --- | --- | --- | --- |
| App config | `userData/config.json` | yes | main (`config.ts`) |
| Roster on the floor | `<harnessHome>/roster.json` | yes | main via renderer IPC |
| Hive state, mail, tasks | `<harnessHome>/hive/**` | yes, git versioned | agents (own folder), main (router, commits) |
| Event log | `hive/log.jsonl` | yes, append only | main |
| Cost ledger | `hive/cost-ledger.jsonl` | yes | main (from usage samples) |
| Tool spans | memory ring buffer | **no** | `telemetry.ts` |
| Transcripts / history | engine's own folders | yes (engine owned) | the CLI |
| Command history | SQLite | yes | main |
| UI prefs, selection | localStorage / zustand | partly | renderer |

---

## 10. Observability today

There are **two separate telemetry systems**, do not confuse them:

| | `telemetry.ts` (AI observability) | `analytics.ts` (product analytics) |
| --- | --- | --- |
| Direction | Inbound, loopback only | Outbound to PostHog |
| Data | Tokens, cost, tool spans, API errors per agent | Anonymous counts (app launched, agent spawned…) |
| Contract | `AgentUsageSample`, `ToolSpan`, `TelemetryEvent` | `TELEMETRY.md` allowlist |
| Extend for our spec? | **Yes, this is our main seam** | Only if we want product metrics, keep allowlist in sync |

### 10.1 Signal pipeline

```mermaid
flowchart LR
    subgraph Sources
        OTEL["Claude Code OTel<br/>metrics: token.usage, cost.usage<br/>logs: tool_result, api_error"]
        HOOK["Hook events<br/>PreToolUse, Stop, Notification,<br/>status line (context, rate limits),<br/>CostSample (proxy engines)"]
        TR["Transcripts JSONL<br/>(fallback usage, history)"]
        CXU["codexUsage / agyUsage"]
        PTYB["PTY bytes<br/>(usePtyParser heuristics)"]
        HL["hive actions<br/>(router, spawn, tasks…)"]
    end

    subgraph Main["Main process"]
        TC["TelemetryCollector<br/>allowlisted attrs, PII free"]
        UP["UsageProvider seam<br/>getAgentUsage / onAgentUsage"]
        RING["span ring buffer"]
        HS["HookServer"]
        BRK["CircuitBreaker"]
        LED["cost-ledger.jsonl"]
        TU["token-usage.json<br/>(per quarter hour)"]
        LOG["log.jsonl"]
        LIM["usageLimits"]
    end

    subgraph UI["Renderer"]
        TWF["ToolWaterfall (traces tab)"]
        GA["ContextGauge, cost / token chips"]
        LC["LimitsChip"]
        ACT["Activity tab"]
        HV["HistoryView"]
        AV["Avatars + badges"]
        HUD["Realtime CostHud"]
    end

    OTEL --> TC --> UP
    TC --> RING
    TR --> UP
    CXU --> UP
    HOOK --> HS
    HS --> BRK
    HS -- "CostSample" --> LED
    UP --> BRK
    UP --> LED
    UP --> TU
    HOOK -- "status line" --> LIM
    HL --> LOG

    TC -- "telemetry:event" --> TWF & GA
    RING -- "telemetry:spans" --> TWF
    BRK -- "control:breakerState" --> AV & GA
    HS -- "hive:hookEvent / contextUpdate" --> AV & GA
    LIM --> LC
    LOG -- "hiveLog() poll 3 s" --> ACT
    TR -- "hive:history" --> HV
    PTYB --> AV
```

### 10.2 What exists vs. gaps

| Capability | Today | Gap (opportunity) |
| --- | --- | --- |
| Per-agent cost and tokens | ✅ live (OTel for Claude, others via readers) | No per-task or per-conversation attribution |
| Tool-call timeline | ✅ `ToolWaterfall`, last 60 spans, Claude only | Spans are not persisted (ring of 200, lost on restart); no input/args; no nesting |
| Agent-to-agent message trace | ⚠️ `log.jsonl` + `ThreadsPanel`, polled | No causal trace linking human request → god → worker → tool calls |
| Context window usage | ✅ `ContextGauge` from status line | No history/trend |
| Errors / loops / runaway | ✅ breaker levels, api_error storms | Breaker decisions not visualized as a timeline |
| Plan limits (5h / weekly) | ✅ `LimitsChip` | No forecast |
| Event log | ⚠️ `log.jsonl`, dozens of event kinds, untyped JSON | No schema, no query UI, no filters |
| Export to external tools | ❌ | No OTLP re-export (Langfuse, Phoenix, Jaeger, Grafana) |
| Non-Claude engines | ⚠️ usage only | No tool spans for codex/gemini/proxy engines |

---

## 11. Guardrails and control

```mermaid
flowchart LR
    subgraph Inputs
        U["usage samples<br/>(Δtokens / Δt, $)"]
        T["repeated identical tool calls"]
        E["api_error storms"]
        P["file mtime progress"]
    end
    B{"CircuitBreaker.tick()<br/>(breaker beat)"}
    U & T & E & P --> B
    B -- "healthy" --> H["no action"]
    B -- "steering" --> S["steer: additionalContext<br/>on next hook"]
    B -- "constrained" --> C["gate tools (PreToolUse deny)"]
    B -- "stopped (hardStop only)" --> K["halt / kill + archive"]
    B -- "control:breakerState" --> UI["avatars, badges"]
```

`ControlRegistry` (`control.ts`) is how both the human and the breaker steer an agent **through hook
replies** rather than typing into the PTY: pause (deny tools), steer (inject context once), halt
(`continue:false`). Token caps per agent and `LiveCountGuard` (stop an agent whose usage cannot be
counted) complete the picture.

---

## 12. Inbound channels: voice, Slack, webhooks, schedules

```mermaid
flowchart LR
    Voice["Voice Michael<br/>(OpenAI Realtime, WebRTC)"] -- "realtime:* tools,<br/>tiered confirm in main" --> Main
    Slack["Slack (Events API / socket / poller)"] --> Main
    WH["Webhooks (secret-gated, tunnel)"] --> Main
    Sched["Schedules / missions<br/>(weekly schedule, heartbeat)"] --> Main
    Ctx["Context triggers<br/>(context window thresholds)"] --> Main
    Main["Main process"] -- "hive.send to god<br/>+ kanban card" --> God["Michael"]
    God --> Workers["Workers"]
    Workers -- "result" --> Main -- "reply in thread / token status" --> Slack & WH
```

---

## 13. Where UI/UX and observability live, and how to extend them

### 13.1 UI/UX touchpoints

| Concern | Files | Notes |
| --- | --- | --- |
| Design tokens, theme | `src/renderer/src/design/tokens.css`, `tokens.ts`, `theme.ts`, `DESIGN.md` | All new UI must use `--cth-*` tokens. Pixel aesthetic (Animal Crossing × SNES) |
| UI kit primitives | `components/PixelPanel.tsx`, `PixelButton.tsx`, `PixelBadge.tsx`, `Icon.tsx`, `settings/primitives.tsx` | Many components still use inline `style={{}}` objects |
| App layout | `App.tsx`, `SidebarSplitter.tsx`, `AppSlots.tsx` | Three columns: strip, command center, detail sidebar |
| Tabs | `CommandCenterPanel.tsx` (`CCTab`), `SidebarTabs.tsx` (`SidebarTab` in `store.ts`) | Adding a tab = add key + label + render branch |
| Office scene | `scene/office/OfficeFloor.tsx`, `Character.ts`, `ToolBubble.ts`, `ThoughtBubble.ts`, `DeskScreen.ts`, `themeRegistry.ts` | Pixi; map/tiles come from a theme |
| Agent card / status | `AgentStrip.tsx`, `AgentCard.tsx`, `agentRow/*`, `PixelBadge.tsx` (`StatusKind`) | |
| Onboarding / settings | `OnboardingWizard.tsx`, `SettingsModal.tsx`, `settings/*` | |
| Toasts / notices | `ToastHost.tsx`, `toast.ts`, `DegradedToast.tsx`, `BlockedBanner.tsx` | |
| Copy / i18n | `i18n/locales/*.json` | 11 locales; new strings need at least `en.json` |

### 13.2 Observability extension points

```mermaid
flowchart TB
    subgraph Capture["1. Capture (main)"]
        X1["TelemetryCollector.ingestLogs / ingestMetrics<br/>add events to ATTR_ALLOWLIST + TelemetryEvent"]
        X2["HookServer.handle()<br/>derive spans from PreToolUse→PostToolUse<br/>for ALL hook engines"]
        X3["HiveManager.appendLog()<br/>typed event schema + correlation ids"]
    end
    subgraph Persist["2. Persist"]
        Y1["db.ts migration:<br/>spans, events, runs tables"]
        Y2["or OTLP re-export<br/>(Langfuse / Phoenix / Jaeger)"]
    end
    subgraph Serve["3. Serve"]
        Z1["new ipcMain handlers<br/>obs:query, obs:trace"]
        Z2["preload: window.cth.obs*"]
    end
    subgraph Show["4. Show (renderer)"]
        V1["new CommandCenter tab<br/>'observability' dashboard"]
        V2["upgrade ToolWaterfall<br/>(nesting, filters, persisted)"]
        V3["floor overlays:<br/>cost heat, error halos"]
    end
    X1 & X2 & X3 --> Y1 & Y2
    Y1 --> Z1 --> Z2 --> V1 & V2 & V3
```

Natural seams, in order of leverage:

1. **`UsageProvider` (`src/main/usage.ts`)**, the locked contract for cost/tokens. Anything that
   needs cost (dashboards, budgets, per-task attribution) should consume it rather than reading OTel.
2. **`TelemetryCollector`** (`src/main/telemetry.ts`). Add new OTel event names (Claude Code also
   emits `api_request`, `user_prompt`, `tool_decision`) to the allowlist, extend `TelemetryEvent`,
   keep it PII free. Persist spans (today only a 200-entry ring).
3. **`HookServer.handle()`** (`src/core/hookServer.ts`). The only engine-agnostic source. Pairing
   `PreToolUse`/`PostToolUse` here would give tool spans for codex, gemini, opencode and pi too.
4. **`HiveManager.appendLog()` / `log.jsonl`**. Add a typed schema (`src/shared/`) and a
   `conversation`/`traceId` field so one human request can be followed across god, workers and tools.
   Message objects already carry `conversation` and `in_reply_to`.
5. **`PersistStore` (`src/main/db.ts`)**. Add migrations (append to the ordered array, never edit
   a shipped one) for spans/events so history survives restarts and can be queried.
6. **Renderer hooks** (`hooks/useTelemetry.ts`). New views should subscribe here or via a sibling
   hook, then render in a new `CCTab` or `SidebarTab`.
7. **Breaker** (`breaker.ts`). Its `BreakerDecision` stream is already rich; emitting it to a
   timeline is a cheap win.

### 13.3 Suggested shape for an observability feature (not implemented)

```mermaid
sequenceDiagram
    participant Human
    participant God as Michael
    participant W as Worker
    participant HS as HookServer
    participant OBS as Obs store (SQLite)
    participant UI as Obs dashboard

    Human->>God: request (traceId T minted at entry)
    God->>W: hive message (conversation = T)
    W->>HS: PreToolUse (agent W, session S)
    HS->>OBS: span start {T, W, tool}
    W->>HS: PostToolUse
    HS->>OBS: span end {duration, ok}
    W->>God: done (conversation = T)
    OBS-->>UI: trace T: god → worker → tools, cost, duration
```

---

## 14. Gotchas for contributors

- **`index.ts` is huge (8.4k lines)** and is the composition root. Prefer adding new modules under
  `src/main/` or `src/core/` and wiring them there, rather than growing it.
- **Electron-free modules** (`src/core`, `telemetry.ts`, `hookSink.ts`, most of `src/shared`) are
  kept that way so `node --test` can run them. Keep new logic pure and testable in `src/shared`.
- **Types are redeclared by hand** across main, preload and renderer (e.g. `AgentUsageSample` appears
  in `telemetry.ts`, `usage.ts`, `useTelemetry.ts`). Changing a contract means updating all copies.
- **Only main commits to the hive**; agents must never run git there.
- **Two windows ("floors")** can be open; hook events fan out to all of them. Each window ignores
  agents it does not hold.
- **PII rule:** observability data must stay allowlisted and PII free (OTel records carry emails
  and account ids that are dropped on purpose).
- **`mockEvents.ts`** is a legacy synthetic event loop from before real hooks existed.
- **Upstream PR rules** (`CONTRIBUTING.md`) require before/after screenshots for UI changes; worth
  keeping for our fork too.
- Checks: `npm run typecheck` and `npm run test:focused`.
