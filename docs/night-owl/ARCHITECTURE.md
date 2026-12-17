# Night Owl Company: hướng dẫn kiến trúc cho codebase bản fork

> Bản đồ trực quan của `main` (fork từ **Munder Difflin Classic 0.6.0**), viết ra để ta mở rộng theo
> spec riêng, chủ yếu là **UI/UX** và **AI observability**.
> Snapshot: `main` @ `d98dc47f` (15/12/2026). Code là nguồn sự thật; đây là bản đồ.
>
> Tài liệu thiết kế của upstream nên đọc tiếp: [`HIVE.md`](../../HIVE.md) (lớp multi-agent),
> [`SPEC.md`](../../SPEC.md) (terminal/event plane), [`DESIGN.md`](../../DESIGN.md) (visual token),
> [`TELEMETRY.md`](../../TELEMETRY.md) (contract analytics gửi ra ngoài),
> [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md) (bản đồ ngắn cho contributor của upstream).

## Mục lục

1. [App là gì, qua một hình](#1-app-là-gì-qua-một-hình)
2. [Tổng quan codebase](#2-tổng-quan-codebase)
3. [Ranh giới process và trust](#3-ranh-giới-process-và-trust)
4. [Các module của main process](#4-các-module-của-main-process)
5. [Vòng đời agent](#5-vòng-đời-agent)
6. [Hive: messaging và điều phối](#6-hive-messaging-và-điều-phối)
7. [Hook event plane và trạng thái avatar](#7-hook-event-plane-và-trạng-thái-avatar)
8. [Cấu trúc renderer (frontend)](#8-cấu-trúc-renderer-frontend)
9. [State và storage](#9-state-và-storage)
10. [Observability hiện tại](#10-observability-hiện-tại)
11. [Guardrail và điều khiển](#11-guardrail-và-điều-khiển)
12. [Kênh đầu vào: giọng nói, Slack, webhook, lịch chạy](#12-kênh-đầu-vào-giọng-nói-slack-webhook-lịch-chạy)
13. [UI/UX và observability nằm ở đâu, và mở rộng thế nào](#13-uiux-và-observability-nằm-ở-đâu-và-mở-rộng-thế-nào)
14. [Những điểm cần lưu ý cho contributor](#14-những-điểm-cần-lưu-ý-cho-contributor)

---

## 1. App là gì, qua một hình

Một **app desktop Electron** chạy một team các AI CLI agent thật (Claude Code, Codex, Gemini,
Grok, OpenCode, …) như một "văn phòng" bạn có thể quan sát. Mỗi agent là một process terminal thật.
Chúng phối hợp qua một git repo local gồm các file thuần (**hive**). Một agent có đặc quyền,
**Michael** (agent "god"), điều phối cả sàn và chỉ escalate lên bạn khi thật sự cần.

```mermaid
flowchart LR
    You(["Bạn"])
    subgraph App["App Electron"]
        UI["Renderer (React + Pixi)<br/>sàn văn phòng, terminal,<br/>kanban, memory, trace"]
        Main["Main process (Node)<br/>spawn, route, quan sát, bảo vệ"]
    end
    subgraph Agents["Agent processes (node-pty)"]
        God["Michael / god agent"]
        A1["Worker A (claude)"]
        A2["Worker B (codex)"]
        A3["Worker C (gemini …)"]
    end
    Hive[("Hive<br/>git repo local chứa file<br/>memory, inbox/outbox,<br/>tasks.json, log.jsonl")]
    Ext["Slack / Webhook /<br/>Lịch chạy / Giọng nói"]

    You <--> UI
    UI <-- "IPC (window.cth)" --> Main
    Main -- "spawn + pty bytes" --> Agents
    Agents -- "hooks + OTel" --> Main
    Agents -- "đọc/ghi file của chính mình" --> Hive
    Main -- "route mail, git committer duy nhất" --> Hive
    Ext --> Main
    God -. "giao việc qua outbox" .-> A1 & A2 & A3
```

---

## 2. Tổng quan codebase

| Khu vực | Đường dẫn | Kích thước (ước lượng) | Chứa gì |
| --- | --- | --- | --- |
| Main process | `src/main/` | 119 file, ~44k dòng | Entry Electron (`index.ts`, 8.4k dòng), hive, pty, telemetry, breaker, integration |
| Core (không phụ thuộc Electron) | `src/core/` | 21 file | Luồng spawn, hook server, git safety, secret, fleet snapshot |
| Preload bridge | `src/preload/` | ~1.9k dòng | API `window.cth` có kiểu, ~326 IPC call |
| Renderer | `src/renderer/src/` | 309 file, ~55k dòng | React UI, scene văn phòng Pixi, zustand store, IDE, giọng nói realtime |
| Shared | `src/shared/` | 132 file, ~19k dòng | Logic thuần + type dùng chung cho cả hai phía (có unit test) |
| Test | `test/*.test.cjs` | 122 file | `node --test`, chủ yếu test `src/shared` và logic core |
| Resources | `resources/` | | Hook shim, sidecar (`kg.cjs`, Slack trigger), skill đi kèm |
| Marketing / blog | `docs/`, `blog/`, `landing-remotion/`, `seo/` | | Site GitHub Pages, không thuộc app |

**Stack:** Electron 32 · electron-vite · React 18 · zustand · Pixi.js 8 · xterm.js 5 · node-pty ·
better-sqlite3 · Monaco/CodeMirror · i18next (11 ngôn ngữ) · OpenAI Realtime (giọng nói) · PostHog (analytics ẩn danh).

```mermaid
flowchart TB
    subgraph src
        main["src/main<br/>Node / Electron main"]
        core["src/core<br/>không import electron"]
        preload["src/preload<br/>contextBridge"]
        renderer["src/renderer/src<br/>React app"]
        shared["src/shared<br/>TS thuần, dùng cả hai phía"]
    end
    main --> core
    core --> main
    main --> shared
    core --> shared
    renderer --> shared
    renderer -- "chỉ qua window.cth" --> preload
    preload -- "ipcRenderer.invoke / on" --> main
```

> `src/core` là nơi logic được dần tách khỏi `index.ts` để có thể chạy và test mà không cần
> Electron (các interface `PtyOwner`, `OfficeHost` trong `src/core/host.ts` thay cho window).

---

## 3. Ranh giới process và trust

```mermaid
flowchart TB
    subgraph R["Renderer process (sandbox, không có Node)"]
        React["React UI + zustand"]
        Pixi["Sàn văn phòng Pixi"]
        Xterm["xterm.js terminals"]
        RT["Session giọng nói realtime<br/>(WebRTC tới OpenAI)"]
    end
    subgraph P["Preload"]
        Bridge["window.cth<br/>API có kiểu"]
    end
    subgraph M["Main process (Node, được tin)"]
        IPC["ipcMain handlers<br/>(index.ts)"]
        PTY["PtyManager"]
        HS["HookServer<br/>UDS + HTTP loopback"]
        OT["TelemetryCollector<br/>OTLP/HTTP trên 127.0.0.1"]
        BR["Integration broker<br/>secret proxy loopback"]
        Sec["Kho secret đã seal"]
    end
    subgraph C["Agent CLI (child process)"]
        CLI["claude / codex / gemini / …"]
        Shim["hook shims<br/>cth-hook, agy-hook, …"]
    end

    React --> Bridge --> IPC
    IPC --> PTY --> CLI
    CLI --> Shim --> HS
    CLI -- "OTel push" --> OT
    CLI -- "HTTP qua capability token" --> BR
    BR --> Sec
    RT -- "chỉ ephemeral token" --> IPC
```

Các ranh giới chính:

- Renderer **không bao giờ** chạm trực tiếp vào filesystem, git, secret hay child process. Mọi thứ
  đi qua `window.cth` (`src/preload/index.ts`).
- Mọi listener mà agent nói chuyện cùng (hook HTTP, OTel collector, integration broker, Slack reply
  server) đều bind vào **127.0.0.1** và chính là security boundary.
- API key thật không bao giờ đi qua IPC. Phần giọng nói nhận một ephemeral token sống ngắn; agent nhận
  capability token cho broker, broker sẽ inject secret thật ở upstream.

---

## 4. Các module của main process

`src/main/index.ts` là composition root: nó khởi tạo mọi manager, nối callback giữa chúng,
đăng ký IPC handler và chạy các timer ("beat").

```mermaid
flowchart LR
    Index["index.ts<br/>composition root"]

    subgraph Agents["Agent runtime"]
        Spawn["core/spawnAgent.ts<br/>luồng spawn DUY NHẤT"]
        Pty["pty.ts PtyManager<br/>+ ptySubmit.ts"]
        Prov["shared/agentProvider.ts<br/>12 preset engine"]
        Wake["workerWake.ts<br/>watchdog wake theo inbox"]
    end

    subgraph HiveG["Hive / điều phối"]
        Hive["hive.ts HiveManager<br/>5.6k dòng"]
        Commit["hiveCommitQueue.ts<br/>git committer duy nhất"]
        Roster["roster.ts"]
        Fleet["core/fleet.ts<br/>fleet.json"]
    end

    subgraph Obs["Observability"]
        Hook["core/hookServer.ts"]
        Tel["telemetry.ts<br/>OTel collector"]
        Trans["transcript.ts<br/>fallback JSONL"]
        Usage["usage.ts · pricing.ts<br/>tokenUsage.ts · costLifetime.ts"]
        Limits["usageLimits.ts<br/>giới hạn plan 5h / tuần"]
        Hist["historyService.ts"]
        Ana["analytics.ts<br/>PostHog, gửi ra ngoài"]
    end

    subgraph Guard["Guardrails"]
        Breaker["breaker.ts"]
        Control["control.ts"]
        Live["liveCount.ts"]
    end

    subgraph Mem["Memory"]
        Memory["memory.ts<br/>CLI MemPalace"]
        Reflect["reflect.ts<br/>ngân sách memory.md"]
        KG["knowledge.ts<br/>knowledge graph"]
    end

    subgraph In["Đầu vào / integration"]
        Slack["slack*.ts"]
        Webhook["webhook.ts"]
        Sched["missions / triggers"]
        RTm["realtime*.ts<br/>Michael giọng nói"]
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

| Module | Trách nhiệm |
| --- | --- |
| `core/spawnAgent.ts` | Suy ra provider, card báo thiếu CLI + installer, cô lập bằng worktree, provision hive, cờ resume, rồi `PtyManager.spawn` |
| `pty.ts`, `ptySubmit.ts` | Vòng đời node-pty, stream byte trên `pty:data:<id>`; gửi kiểu "gõ vào terminal" an toàn |
| `hive.ts` | Lớp multi-agent trên đĩa: registry, memory, mailbox, router, task, `log.jsonl`, cost ledger, nối hook cho từng engine |
| `hiveCommitQueue.ts` | Gom thay đổi hive thành git commit ngoài main thread |
| `core/hookServer.ts` | Nhận lifecycle hook từ mọi agent, quyết định hook reply (drain inbox, deny, steer, halt), fan event ra các window |
| `telemetry.ts` | OTLP/HTTP JSON collector nhúng sẵn cho metrics + log của Claude Code |
| `breaker.ts`, `control.ts` | Policy circuit breaker cho runaway/cost; pause, steer, halt, tool gate theo từng agent |
| `memory.ts`, `reflect.ts`, `knowledge.ts` | Semantic memory (MemPalace), ngân sách file memory, knowledge graph |
| `db.ts` | SQLite: kích thước window + lịch sử lệnh |
| `retention.ts` | Code duy nhất xoá dữ liệu người dùng (quét hằng giờ) |
| `analytics.ts` | Product analytics ẩn danh gửi ra ngoài (có allowlist, xem `TELEMETRY.md`) |

---

## 5. Vòng đời agent

### 5.1 Trình tự spawn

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
    SP->>SP: suy ra provider, kiểm tra CLI đã cài + đã đăng nhập
    alt thiếu CLI
        SP-->>UI: card cliMissing (nút Install chạy installer)
    end
    SP->>SP: git worktree tuỳ chọn (isolate)
    SP->>H: ensureAgent(meta)
    H->>H: write agents/<id>/identity.md, memory.md, inbox/, outbox/
    H->>H: cài hook bridge (settings / hooks.json / plugin / proxy)
    H->>H: env: OTEL_* (claude), MEMPALACE_*, secrets, broker token
    H-->>SP: args + env
    SP->>P: spawn(cmd, args, env, cwd)
    P->>CLI: process node-pty
    P-->>UI: pty:data:<id> stream (xterm)
    CLI->>HS: SessionStart hook
    HS-->>UI: hive:hookEvent
    CLI->>T: OTLP metrics/log mỗi 2–5 giây
    T-->>UI: telemetry:event
    IPC-->>UI: hive:agentSpawned
```

### 5.2 State machine trạng thái agent (góc nhìn renderer)

Status được suy ra trong `src/renderer/src/hooks/useHive.ts` từ hook event, trạng thái breaker được
ưu tiên, và PTY im lặng là fallback cho engine không có hook kết thúc turn.

```mermaid
stateDiagram-v2
    [*] --> booting: spawn
    booting --> idle: SessionStart
    idle --> working: UserPromptSubmit / PreToolUse
    working --> working: PreToolUse → đi tới station<br/>PostToolUse
    working --> idle: Stop / SubagentStop<br/>hoặc PTY im lặng (không phải Claude)
    working --> blocked: Notification (hỏi quyền)
    blocked --> working: người duyệt trong terminal
    idle --> working: nhắc inbox / message trong queue được giao
    working --> breaker: breaker level ≠ healthy
    breaker --> working: hạ mức ở beat healthy
    breaker --> stopped: hardStop (mặc định tắt)
    idle --> sleeping: ngủ / giữ
    sleeping --> idle: wake
    working --> exited: pty exit
    idle --> exited: pty exit / archive
    exited --> booting: respawn / resume session
    exited --> [*]
```

### 5.3 Các engine và cách chúng báo lại

Mười hai preset trong `src/shared/agentProvider.ts`. Mỗi preset khai báo một **bridge**, quyết định
app quan sát và điều khiển được bao nhiêu:

```mermaid
flowchart LR
    subgraph Native["Native hook (phong phú nhất)"]
        claude["claude<br/>hooks + OTel + transcript"]
    end
    subgraph Hooks["Hook bridge (shim)"]
        codex["codex"]
        gemini["gemini"]
        agy["antigravity"]
        opencode["opencode (plugin)"]
        pi["pi"]
    end
    subgraph Proxy["Proxy bridge (event tổng hợp)"]
        qwen["qwen"]
        crush["crush"]
        grok["grok …"]
    end
    subgraph None["Không có bridge"]
        custom["lệnh tuỳ chỉnh<br/>chỉ PTY"]
    end
    Native --> HS["HookServer"]
    Hooks --> HS
    Proxy -- "CostSample + idle tổng hợp" --> HS
    None -. "chỉ dựa vào PTY im lặng" .-> UI["Renderer"]
```

> Hệ quả với observability: hiện chỉ **Claude Code** cho OTel tool span. Codex và Antigravity
> có reader usage riêng (`codexUsage.ts`, `agyUsage.ts`); engine kiểu proxy gửi `CostSample`.
> Một lệnh tuỳ chỉnh không cho gì ngoài byte terminal.

---

## 6. Hive: messaging và điều phối

Hive là `<harnessHome>/hive/`, một git repo local. Agent chỉ ghi trong thư mục của chính nó;
main process là router duy nhất và git committer duy nhất.

```mermaid
flowchart TB
    subgraph HiveDir["<harnessHome>/hive/  (git repo)"]
        PROTO["PROTOCOL.md"]
        REG["registry.json<br/>roster, vai trò, status"]
        BOARD["board.md<br/>bảng chung (god ghi)"]
        TASKS["tasks.json<br/>task ledger / kanban"]
        LOG["log.jsonl<br/>event log chỉ append"]
        COST["cost-ledger.jsonl"]
        FLEET["fleet.json<br/>snapshot live cho Michael"]
        subgraph AG["agents/&lt;id&gt;/"]
            ID["identity.md"]
            MEM["memory.md (+ archives)"]
            IN["inbox/  → .done/"]
            OUT["outbox/"]
            CUR["cursor.json"]
        end
    end
```

### Luồng message

```mermaid
sequenceDiagram
    autonumber
    participant B as Agent B
    participant FS as file trong hive
    participant R as Router (HiveManager.routeOnce, mỗi 1.5 s)
    participant G as Commit queue
    participant HS as HookServer
    participant C as Agent C
    participant UI as Renderer

    B->>FS: write agents/B/outbox/<msg>.json (act: request, to: C)
    R->>FS: drain outbox → agents/C/inbox/<msg>.json
    R->>FS: append log.jsonl {kind: message}
    R->>G: commit(msg) — gom git add/commit
    R-->>UI: hive:message
    C->>HS: Stop hook (turn kết thúc)
    HS->>FS: inbox của C còn mail chưa đọc?
    alt có mail đang chờ
        HS-->>C: {"decision":"block","reason": messages}
        C->>C: tiếp tục làm request
        C->>FS: trả lời qua agents/C/outbox (act: inform/done, hops+1)
    else idle, có mail và không có đường hook
        Note over UI,C: useHive / workerWake gõ một lời nhắc inbox có bảo vệ vào PTY
    end
```

Schema message (speech act kiểu FIPA-lite) nằm trong `HIVE.md §4`; dạng TypeScript là
`HiveMessage` trong `src/preload/index.ts`. Quy tắc chống lặp: giới hạn `hops`, chỉ
`request|query|propose` cần trả lời, idempotent nhờ `cursor.json`.

### Điều phối

```mermaid
flowchart LR
    Human(["Bạn"]) -- "command bar / giọng nói / Slack / webhook" --> God["Michael (god)"]
    God -- "việc thường: tự xử lý" --> God
    God -- "request + task spec" --> W1["Worker"] & W2["Worker"]
    W1 & W2 -- "done / inform" --> God
    God -- "quan trọng: chi tiêu, xoá dữ liệu, phạm vi" --> Ask["Tab Ask me<br/>(câu hỏi cho người trong tasks.json)"]
    Ask --> Human
    HB["Heartbeat mission<br/>(mặc định tắt)"] -. "digest" .-> God
```

---

## 7. Hook event plane và trạng thái avatar

Mọi lifecycle event từ mọi agent đổ về một chỗ, `HookServer.handle()`, qua một trong hai transport
(Unix socket qua shim, hoặc HTTP loopback cho Claude Code 2.1.63+). Nó làm ba việc: **reply** cho
agent (điều khiển), **ghi lại** dữ kiện (usage, session, proof), và **fan out** tới mọi cửa sổ floor.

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
    HS -- "fanOutHookSink" --> W["mọi cửa sổ floor"]

    W -- "hive:hookEvent" --> UH["useHive.ts"]
    W -- "hive:contextUpdate" --> UH
    W -- "hive:modelUpdate" --> UH
    W -- "control:approvalRequest<br/>(chỉ window đang focus)" --> UH
    UH --> ST["zustand store<br/>Agent.status / station / action"]
    ST --> FL["OfficeFloor (Pixi)<br/>nhân vật đi tới station"]
    ST --> CARD["AgentStrip / AgentCard / badges"]
```

Mapping Tool → station (`stationForTool` trong `useHive.ts`) là thứ làm nhân vật di chuyển:

| Tool | Station | Glyph mang theo |
| --- | --- | --- |
| Read / Grep / Glob / list | `shelf` | Read |
| Bash / run_command | `terminal` | Bash |
| WebFetch / WebSearch | `web` | WebFetch |
| Edit / Write / patch | `desk` | Write |
| TodoWrite | `board` | |
| `mcp__*` | `mcp` | MCP |

Contract `HookEvent` phía renderer được cố ý giữ nhỏ (`src/shared/hookEvents.ts`: event, tool,
notificationType, source, message, blocked, promptTail) và được validate trước khi đi qua IPC.

---

## 8. Cấu trúc renderer (frontend)

### 8.1 Layout

```mermaid
flowchart TB
    App["App.tsx"]
    App --> Boot["BootSplashGate / MichaelBooting /<br/>OnboardingWizard / HivePicker"]
    App --> Top["Thanh cửa sổ: LimitsChip, UpdateBadge,<br/>theme, WindowMenuButton"]
    App --> Strip["AgentStrip<br/>(card roster, kéo để sắp xếp)"]
    App --> Center["CommandCenterPanel<br/>(khu vực của Michael)"]
    App --> Side["AgentDetailPanel<br/>(sidebar agent đang chọn)"]
    App --> Over["Overlay: FullscreenTerminal (focus mode),<br/>TaskDetailOverlay, IdePanel, SettingsModal,<br/>AddAgentModal, toast"]

    Center --> T1["terminal"]
    Center --> T2["floor (OfficeFloor, Pixi)"]
    Center --> T3["tasks (TasksKanban)"]
    Center --> T4["human (AskMeTab)"]
    Center --> T5["triggers / trigger-history"]
    Center --> T6["memory / graph"]
    Center --> T7["activity (log.jsonl + board.md, poll 3 s)"]
    Center --> T8["skills / workers"]

    Side --> S1["terminal (PtyTerminalView)"]
    Side --> S2["history (HistoryView, transcript)"]
    Side --> S3["git (GitTab)"]
    Side --> S4["messages (ThreadsPanel)"]
    Side --> S5["traces (ToolWaterfall)"]
```

### 8.2 Luồng dữ liệu renderer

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
        TP["terminalPool<br/>(các instance xterm)"]
        UR["useRestoreTeam"]
    end
    subgraph Store["zustand (store/store.ts)"]
        AG["agents[]"]
        QU["queues (message queue)"]
        UIS["ui: selection, tab,<br/>focus mode, IDE"]
    end
    subgraph Views["View"]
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

### 8.3 Bản đồ thư mục

| Đường dẫn | Mục đích |
| --- | --- |
| `App.tsx`, `main.tsx` | Shell, layout, chặn khi boot |
| `store/` | `store.ts` (một zustand store duy nhất, ~1.4k dòng), `config.ts`, `taskLedger.ts`, `focusMode.ts`, `mockEvents.ts` (vòng demo cũ) |
| `hooks/` | `useHive.ts` (keo nối event, 1.7k dòng), `useTelemetry.ts`, restore/respawn, giao queue |
| `components/` | ~80 panel và widget (pixel UI kit: `PixelPanel`, `PixelButton`, `PixelBadge`) |
| `scene/office/` | Sàn Pixi: `OfficeFloor.tsx` (2k dòng), `Character.ts`, `Camera.ts`, tìm đường, bong bóng thoại, theme, mùa |
| `design/` | `tokens.css` / `tokens.ts` (nguồn sự thật cho design), theme (sáng/tối), mùa |
| `ide/` | Mini IDE dựa trên Monaco (file, diff, source control) |
| `realtime/` | Michael giọng nói (WebRTC), cost HUD, toast báo hoàn thành |
| `i18n/` | i18next với 11 ngôn ngữ, hỗ trợ RTL |

---

## 9. State và storage

```mermaid
flowchart TB
    subgraph UD["Electron userData (theo user)"]
        CFG["config.json<br/>HarnessConfig"]
        DB[("SQLite (db.ts)<br/>kv, command_history")]
        SEC["secret đã seal<br/>integration-secrets.json"]
        STORES["~20 store nhỏ<br/>(lịch sử slack/worker/trigger …)"]
        TID["telemetry-install-id"]
    end
    subgraph HH["&lt;harnessHome&gt;  (thư mục người dùng chọn)"]
        ROS["roster.json<br/>card trên sàn"]
        subgraph HV["hive/  (git)"]
            H1["registry.json · tasks.json · board.md"]
            H2["log.jsonl · cost-ledger.jsonl"]
            H3["fleet.json · token-usage.json"]
            H4["agents/&lt;id&gt;/ memory, mailbox"]
        end
        PAL["MemPalace store<br/>(semantic memory)"]
    end
    subgraph EXT["Do engine sở hữu (chỉ đọc)"]
        CT["~/.claude/projects/*.jsonl<br/>transcripts"]
        CX["CODEX_HOME sessions"]
    end
    subgraph MEMO["Chỉ trong bộ nhớ"]
        SP["ring buffer tool span<br/>(200 / agent)"]
        LS["renderer localStorage<br/>+ zustand"]
    end
```

| Dữ liệu | Ở đâu | Lâu dài? | Ai ghi |
| --- | --- | --- | --- |
| Config app | `userData/config.json` | có | main (`config.ts`) |
| Roster trên sàn | `<harnessHome>/roster.json` | có | main qua IPC từ renderer |
| State hive, mail, task | `<harnessHome>/hive/**` | có, version bằng git | agent (thư mục riêng), main (router, commit) |
| Event log | `hive/log.jsonl` | có, chỉ append | main |
| Cost ledger | `hive/cost-ledger.jsonl` | có | main (từ usage sample) |
| Tool span | ring buffer trong bộ nhớ | **không** | `telemetry.ts` |
| Transcript / lịch sử | thư mục riêng của engine | có (engine sở hữu) | chính CLI đó |
| Lịch sử lệnh | SQLite | có | main |
| Tuỳ chọn UI, selection | localStorage / zustand | một phần | renderer |

---

## 10. Observability hiện tại

Có **hai hệ thống telemetry tách biệt**, đừng nhầm lẫn:

| | `telemetry.ts` (AI observability) | `analytics.ts` (product analytics) |
| --- | --- | --- |
| Chiều | Vào, chỉ loopback | Ra ngoài, tới PostHog |
| Dữ liệu | Token, cost, tool span, API error theo từng agent | Số đếm ẩn danh (app khởi động, agent được spawn…) |
| Contract | `AgentUsageSample`, `ToolSpan`, `TelemetryEvent` | allowlist trong `TELEMETRY.md` |
| Mở rộng cho spec của ta? | **Có, đây là điểm nối chính** | Chỉ khi cần product metrics, giữ allowlist đồng bộ |

### 10.1 Signal pipeline

```mermaid
flowchart LR
    subgraph Sources["Nguồn"]
        OTEL["Claude Code OTel<br/>metrics: token.usage, cost.usage<br/>logs: tool_result, api_error"]
        HOOK["Hook event<br/>PreToolUse, Stop, Notification,<br/>status line (context, rate limit),<br/>CostSample (engine proxy)"]
        TR["Transcript JSONL<br/>(usage dự phòng, lịch sử)"]
        CXU["codexUsage / agyUsage"]
        PTYB["Byte PTY<br/>(heuristic của usePtyParser)"]
        HL["hành động hive<br/>(router, spawn, task…)"]
    end

    subgraph Main["Main process"]
        TC["TelemetryCollector<br/>attr có allowlist, không PII"]
        UP["UsageProvider seam<br/>getAgentUsage / onAgentUsage"]
        RING["span ring buffer"]
        HS["HookServer"]
        BRK["CircuitBreaker"]
        LED["cost-ledger.jsonl"]
        TU["token-usage.json<br/>(mỗi 15 phút)"]
        LOG["log.jsonl"]
        LIM["usageLimits"]
    end

    subgraph UI["Renderer"]
        TWF["ToolWaterfall (tab traces)"]
        GA["ContextGauge, cost / token chips"]
        LC["LimitsChip"]
        ACT["Tab Activity"]
        HV["HistoryView"]
        AV["Avatar + badge"]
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

### 10.2 Đã có gì và còn thiếu gì

| Năng lực | Hiện tại | Khoảng trống (cơ hội) |
| --- | --- | --- |
| Cost và token theo agent | ✅ live (OTel cho Claude, các engine khác qua reader) | Chưa quy về được từng task hay từng hội thoại |
| Timeline tool call | ✅ `ToolWaterfall`, 60 span gần nhất, chỉ Claude | Span không được lưu (ring 200, mất khi restart); không có input/args; không lồng nhau |
| Trace message giữa các agent | ⚠️ `log.jsonl` + `ThreadsPanel`, dạng poll | Không có causal trace nối request của người → god → worker → tool call |
| Mức dùng context window | ✅ `ContextGauge` từ status line | Không có lịch sử/xu hướng |
| Lỗi / vòng lặp / runaway | ✅ breaker level, bão api_error | Quyết định của breaker chưa được vẽ thành timeline |
| Giới hạn plan (5h / tuần) | ✅ `LimitsChip` | Không có dự báo |
| Event log | ⚠️ `log.jsonl`, hàng chục loại event, JSON không có kiểu | Không schema, không UI query, không filter |
| Export ra công cụ bên ngoài | ❌ | Không re-export OTLP (Langfuse, Phoenix, Jaeger, Grafana) |
| Engine không phải Claude | ⚠️ chỉ có usage | Không có tool span cho codex/gemini/engine proxy |

---

## 11. Guardrail và điều khiển

```mermaid
flowchart LR
    subgraph Inputs["Đầu vào"]
        U["usage samples<br/>(Δtokens / Δt, $)"]
        T["tool call giống hệt lặp lại"]
        E["bão api_error"]
        P["tiến độ theo mtime của file"]
    end
    B{"CircuitBreaker.tick()<br/>(breaker beat)"}
    U & T & E & P --> B
    B -- "healthy" --> H["không làm gì"]
    B -- "steering" --> S["steer: additionalContext<br/>ở hook kế tiếp"]
    B -- "constrained" --> C["chặn tool (PreToolUse deny)"]
    B -- "stopped (chỉ khi hardStop)" --> K["halt / kill + archive"]
    B -- "control:breakerState" --> UI["avatar, badge"]
```

`ControlRegistry` (`control.ts`) là cách cả người và breaker steer một agent **qua hook reply**
thay vì gõ vào PTY: pause (deny tool), steer (inject context một lần), halt (`continue:false`).
Token cap theo agent và `LiveCountGuard` (dừng agent không đếm được usage) hoàn thiện bức tranh.

---

## 12. Kênh đầu vào: giọng nói, Slack, webhook, lịch chạy

```mermaid
flowchart LR
    Voice["Michael giọng nói<br/>(OpenAI Realtime, WebRTC)"] -- "tool realtime:*,<br/>xác nhận theo tầng trong main" --> Main
    Slack["Slack (Events API / socket / poller)"] --> Main
    WH["Webhook (chặn bằng secret, tunnel)"] --> Main
    Sched["Lịch chạy / mission<br/>(lịch tuần, heartbeat)"] --> Main
    Ctx["Context trigger<br/>(ngưỡng context window)"] --> Main
    Main["Main process"] -- "hive.send tới god<br/>+ card kanban" --> God["Michael"]
    God --> Workers["Workers"]
    Workers -- "kết quả" --> Main -- "trả lời trong thread / trạng thái token" --> Slack & WH
```

---

## 13. UI/UX và observability nằm ở đâu, và mở rộng thế nào

### 13.1 Các điểm chạm UI/UX

| Vấn đề | File | Ghi chú |
| --- | --- | --- |
| Design token, theme | `src/renderer/src/design/tokens.css`, `tokens.ts`, `theme.ts`, `DESIGN.md` | Mọi UI mới phải dùng token `--cth-*`. Phong cách pixel (Animal Crossing × SNES) |
| Primitive của UI kit | `components/PixelPanel.tsx`, `PixelButton.tsx`, `PixelBadge.tsx`, `Icon.tsx`, `settings/primitives.tsx` | Nhiều component vẫn dùng object `style={{}}` inline |
| Layout app | `App.tsx`, `SidebarSplitter.tsx`, `AppSlots.tsx` | Ba cột: strip, command center, sidebar chi tiết |
| Tab | `CommandCenterPanel.tsx` (`CCTab`), `SidebarTabs.tsx` (`SidebarTab` trong `store.ts`) | Thêm một tab = thêm key + label + nhánh render |
| Scene văn phòng | `scene/office/OfficeFloor.tsx`, `Character.ts`, `ToolBubble.ts`, `ThoughtBubble.ts`, `DeskScreen.ts`, `themeRegistry.ts` | Pixi; map/tile lấy từ theme |
| Card / status của agent | `AgentStrip.tsx`, `AgentCard.tsx`, `agentRow/*`, `PixelBadge.tsx` (`StatusKind`) | |
| Onboarding / cài đặt | `OnboardingWizard.tsx`, `SettingsModal.tsx`, `settings/*` | |
| Toast / thông báo | `ToastHost.tsx`, `toast.ts`, `DegradedToast.tsx`, `BlockedBanner.tsx` | |
| Nội dung chữ / i18n | `i18n/locales/*.json` | 11 ngôn ngữ; chuỗi mới cần ít nhất `en.json` |

### 13.2 Các điểm mở rộng observability

```mermaid
flowchart TB
    subgraph Capture["1. Thu thập (main)"]
        X1["TelemetryCollector.ingestLogs / ingestMetrics<br/>thêm event vào ATTR_ALLOWLIST + TelemetryEvent"]
        X2["HookServer.handle()<br/>suy ra span từ PreToolUse→PostToolUse<br/>cho MỌI engine có hook"]
        X3["HiveManager.appendLog()<br/>event schema có kiểu + correlation id"]
    end
    subgraph Persist["2. Lưu trữ"]
        Y1["migration db.ts:<br/>bảng spans, events, runs"]
        Y2["hoặc re-export OTLP<br/>(Langfuse / Phoenix / Jaeger)"]
    end
    subgraph Serve["3. Phục vụ"]
        Z1["ipcMain handler mới<br/>obs:query, obs:trace"]
        Z2["preload: window.cth.obs*"]
    end
    subgraph Show["4. Hiển thị (renderer)"]
        V1["tab CommandCenter mới<br/>dashboard 'observability'"]
        V2["nâng cấp ToolWaterfall<br/>(lồng nhau, filter, lưu lâu dài)"]
        V3["overlay trên sàn:<br/>bản đồ nhiệt cost, vầng sáng lỗi"]
    end
    X1 & X2 & X3 --> Y1 & Y2
    Y1 --> Z1 --> Z2 --> V1 & V2 & V3
```

Các điểm nối tự nhiên, theo mức đòn bẩy:

1. **`UsageProvider` (`src/main/usage.ts`)**, contract đã khoá cho cost/token. Bất cứ thứ gì cần
   cost (dashboard, ngân sách, quy cost về từng task) nên dùng nó thay vì đọc OTel.
2. **`TelemetryCollector`** (`src/main/telemetry.ts`). Thêm tên OTel event mới (Claude Code còn
   phát `api_request`, `user_prompt`, `tool_decision`) vào allowlist, mở rộng `TelemetryEvent`,
   giữ không có PII. Lưu span lâu dài (hiện chỉ là ring 200 phần tử).
3. **`HookServer.handle()`** (`src/core/hookServer.ts`). Nguồn duy nhất không phụ thuộc engine. Ghép
   cặp `PreToolUse`/`PostToolUse` ở đây sẽ cho tool span cả với codex, gemini, opencode và pi.
4. **`HiveManager.appendLog()` / `log.jsonl`**. Thêm schema có kiểu (`src/shared/`) và trường
   `conversation`/`traceId` để theo được một request của người qua god, worker và tool.
   Object message vốn đã mang `conversation` và `in_reply_to`.
5. **`PersistStore` (`src/main/db.ts`)**. Thêm migration (append vào mảng có thứ tự, không bao giờ
   sửa migration đã ship) cho span/event để lịch sử sống qua restart và query được.
6. **Renderer hook** (`hooks/useTelemetry.ts`). View mới nên subscribe ở đây hoặc qua một hook anh em,
   rồi render trong một `CCTab` hoặc `SidebarTab` mới.
7. **Breaker** (`breaker.ts`). Stream `BreakerDecision` của nó đã khá giàu thông tin; đẩy nó ra một
   timeline là chiến thắng rẻ.

### 13.3 Hình dạng gợi ý cho một tính năng observability (chưa implement)

```mermaid
sequenceDiagram
    participant Human as Người dùng
    participant God as Michael
    participant W as Worker
    participant HS as HookServer
    participant OBS as Obs store (SQLite)
    participant UI as Obs dashboard

    Human->>God: request (traceId T được tạo ở điểm vào)
    God->>W: hive message (conversation = T)
    W->>HS: PreToolUse (agent W, session S)
    HS->>OBS: span start {T, W, tool}
    W->>HS: PostToolUse
    HS->>OBS: span end {duration, ok}
    W->>God: done (conversation = T)
    OBS-->>UI: trace T: god → worker → tool, cost, thời lượng
```

---

## 14. Những điểm cần lưu ý cho contributor

- **`index.ts` rất lớn (8.4k dòng)** và là composition root. Nên thêm module mới dưới `src/main/`
  hoặc `src/core/` rồi nối vào đó, thay vì làm nó phình thêm.
- **Các module không phụ thuộc Electron** (`src/core`, `telemetry.ts`, `hookSink.ts`, phần lớn
  `src/shared`) được giữ như vậy để `node --test` chạy được. Giữ logic mới thuần và test được trong `src/shared`.
- **Type được khai báo lại bằng tay** ở main, preload và renderer (vd. `AgentUsageSample` xuất hiện
  trong `telemetry.ts`, `usage.ts`, `useTelemetry.ts`). Đổi một contract nghĩa là phải sửa mọi bản sao.
- **Chỉ main được commit vào hive**; agent không bao giờ được chạy git ở đó.
- **Hai cửa sổ ("floor")** có thể mở cùng lúc; hook event fan out tới tất cả. Mỗi window bỏ qua
  agent không thuộc về nó.
- **Quy tắc PII:** dữ liệu observability phải nằm trong allowlist và không có PII (OTel record mang
  email và account id, được cố ý bỏ đi).
- **`mockEvents.ts`** là vòng event giả cũ từ trước khi có hook thật.
- **Quy tắc PR của upstream** (`CONTRIBUTING.md`) yêu cầu ảnh chụp trước/sau cho thay đổi UI; nên giữ
  cho fork của ta luôn.
- Kiểm tra: `npm run typecheck` và `npm run test:focused`.
