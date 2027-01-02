# PRD 00 — Architecture, Compile-Time DI & SPI Contracts

**Product:** Ferro AI Studio (pure-Ferro replacement for `t3code`; companion reference: Workshop)
**Document ID:** `PRD-00-ARC`
**Status:** Complete Baseline Architecture Specification
**Compiler Baseline:** `Helms-AI/ferro v0.2.0` (`379 KB` macOS ARM64 self-hosted binary, 0-byte 3-stage fixed point)
**Pure-Ferro Target:** Zero Electron, zero React, zero Node.js core runtime

---

## 1. Executive Summary & Architectural Invariants

Ferro AI Studio is a local-first, remote-ready, multi-provider AI coding control plane built on the Ferro language, `ferro-plugger` compile-time DI microkernel, and `ferro-ui` Atomic Design framework. It achieves full functional parity with `t3code` (71-table SQLite event store, 385 transport endpoints, 11 agent drivers, 9 source control adapters, 2 issue trackers, 1Password secrets, Ghostty/PTY terminal, audio/speech, SSH/Tailscale remote environments, hosted relay, and mobile companion clients) while keeping all domain logic, state machines, routing, policies, redaction, and UI auditing in **100% pure Ferro** with zero vtables.

### 1.1 Hard Architectural Invariants

1. **Zero Electron, zero React, zero Node.js in the core runtime.** Core orchestration, domain models, command handlers, event normalization, policy guards, and UI trees compile to native `.ferro` binaries (`macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`) and freestanding `wasm32`.
2. **Strict repository segregation.** Zero application code enters `Helms-AI/ferro`. Ferro AI Studio consumes `Helms-AI/ferro`, `ferro-plugger`, `ferro-ui`, `ferro-acp`, `ferro-harness-detection`, `ferro-js`, `ferro-charts`, `ferro-memories`, and `ferro-desktop` exclusively via versioned `@ferro/*@1` contracts, SHA-256-verified `plugger.lock` manifests, or released binaries.
3. **Zero vtables & strict static typing.** Every contract is a Ferro `trait` with monomorphized generic dispatch (`fn dispatch<P: Provider>(...)`). All public boundaries use named structs, tagged enums, `Option<T>`, and `Result<T, E>` — zero untyped maps, zero stringly-typed escapes, zero `unsafe` outside isolated `providers/<os>/` FFI shims.
4. **Environment ownership & durable intent.** Commands execute strictly on the environment that owns the project or thread. Command acknowledgment means intent is atomically committed to SQLite (event row + projection row + idempotency receipt + effect outbox row) before any subscriber notification or external side effect runs.
5. **Fail-closed security floor.** Secret values, API keys, OAuth tokens, `.env` contents, and raw embedding vectors never appear in logs, telemetry, audit records, UI snapshots, or error messages. Every external path, executable, URL, and `link_flags` entry is allowlisted fail-closed.
6. **Abstraction-driven naming.** Every file, module, struct, trait, test, CLI flag, and doc heading is named after its domain responsibility and concrete abstraction (e.g., `Envelope`, `GuardChain`, `ContractRouter`, `DeadLetterSink`, `IdempotentReceiver`, `AuditTap`). Pattern-catalog jargon never appears in code or docs.
7. **Three-binary separation.** Heavy OS frameworks (PTY/VT100, SQLite C ABI, TLS 1.3/WS, streaming pipes, Keychain/libsecret/DPAPI, `FSEvents`/`inotify`, Audio/Speech, CryptoKit/OpenSSL) are isolated behind safe provider adapters or inside the native host shell, matching the proven `ferro-capture` (`v0.2.0`) and `ferro-memories` (`v0.1.0`) blueprint.

---

## 2. Canonical System Architecture & 3-Binary Topology

Ferro AI Studio adapts the verified **3-binary app blueprint** from `ferro-capture` and `ferro-memories` to a multi-environment control plane plus MCP/relay edge. The external read-only compiler (`ferro v0.2.0`) produces the pure-Ferro binaries; runtime deploys three cohesive product binaries:

| Binary | Artifact Name | Primary Responsibilities | Language / Footprint Target |
| :--- | :--- | :--- | :--- |
| **Toolchain** *(external, read-only)* | `ferro` (`v0.2.0`) | Parses, type-checks, resolves `--plugger plugger.lock`, compiles native/WASM targets | Pure Ferro (`379 KB`, pinned release + SHA-256) |
| **Binary 1 — Daemon & CLI** | `ferro-ai-studio` | Control plane (`@ferro/control-plane@1`), SQLite WAL event store + FTS5 + effect outbox, 11 agent provider adapters, Git/worktree & SCM/issue/secret coordinators, HTTP/1.1 + RFC 6455 WebSocket + SSE server, PTY session host, SSH/Tailscale remote connectors, deterministic `schema_version: 1` `--json` CLI | Pure Ferro core + isolated `providers/<os>/` FFI shims (`<= 2.5 MB` stripped native core + linked OS libs) |
| **Binary 2 — Native UI Shell** | `ferro-ai-studio-ui` (`FerroAIStudio.app` / GTK4 / WinUI 3 / TUI) | Renders `@ferro/renderer@1` `swiftui-ir` / HTML-CSS / ANSI trees from the pure-Ferro MVU core, hosts native window chrome, menus, tray HUD, notifications, global hotkeys, drag-and-drop, native VT100 terminal surface (`libghostty-vt` / SwiftTerm), audio capture/playback, and Keychain prompts; speaks typed `stdio_ndjson` + WS/RPC to Binary 1 | Native host shell (`hosts/macos-swiftui/`, `hosts/linux-gtk4-wayland/`, `hosts/windows-winui3/`) + pure-Ferro MVU core (`~120–200 KB`) |
| **Binary 3 — MCP & Relay Adapter** | `ferro-ai-studio-mcp` | Strictly enforces the `MCP -> CLI/Daemon` subprocess boundary (`2025-03-26` stdio JSON-RPC 2.0 + Streamable HTTP `/mcp` proxy), packages universal multi-harness plugin manifests, and runs the optional encrypted relay client/edge worker bridge (`@ferro/relay-protocol@1`) for remote/mobile clients | Pure Ferro (`<= 250 KB` native, `<= 35 KB` WASM32 edge worker) |

### 2.1 High-Level Component & Process Topology

```mermaid
flowchart TD
    subgraph Clients["Client Surfaces"]
        UI["ferro-ai-studio-ui (macOS SwiftUI / Linux GTK4 / WinUI 3 / TUI)"]
        WEB["Optional Web Shell (wasm32 + host.html)"]
        MOB["Companion Mobile Apps (iOS SwiftUI / Android Compose)"]
        HAR["External AI Harnesses (Claude Code, Codex, Antigravity, Cursor)"]
    end

    subgraph Edge["Binary 3: Edge & MCP Boundary"]
        MCP["ferro-ai-studio-mcp (stdio JSON-RPC 2.0 / Streamable HTTP proxy)"]
        RLY["Relay Adapter / Cloudflare Worker (@ferro/relay-protocol@1)"]
    end

    subgraph Core["Binary 1: ferro-ai-studio (Pure-Ferro Control Plane Daemon & CLI)"]
        TRN["Transport Layer (HTTP/1.1 + SSE + RFC 6455 WS + IPC)"]
        PIPE["9-Stage Guarded Pipeline (Schema -> Guard -> Redact -> Idem -> Dispatch -> Audit -> Bus)"]
        CTRL["Control Plane (@ferro/control-plane@1: Commands, Outbox, EffectWorker)"]
        ES["Event Store (@ferro/event-store@1: SQLite WAL + 71 Tables + 2 FTS5)"]
        PRV["Provider Layer (@ferro/agent-provider@1: 11 Drivers + ferro-acp + harness-detection)"]
        SCM["SCM, Issues & Secrets (@ferro/source-control@1, @ferro/issue-tracker@1, @ferro/secret-provider@1)"]
        MEM["Memory & Charts (ferro-memories @ferro/memories@1, ferro-charts @ferro/charts@1)"]
        NAT["Isolated OS Shims under providers/<os>/ (PTY, Git, TLS/WS, Pipes, Crypto, Audio, Watch)"]
    end

    UI -->|"stdio_ndjson / AF_UNIX / WS"| TRN
    WEB -->|"HTTPS / WSS"| TRN
    MOB -->|"E2EE WSS via Relay or Tailscale"| RLY
    HAR -->|"stdio MCP"| MCP
    MCP -->|"CLI / AF_UNIX / HTTP /mcp"| TRN
    RLY -->|"Zero-trust E2EE ciphertext tunnel"| TRN
    TRN --> PIPE --> CTRL
    CTRL <--> ES
    CTRL --> PRV
    CTRL --> SCM
    CTRL --> MEM
    PRV --> NAT
    SCM --> NAT
    CTRL --> NAT
```

### 2.2 End-to-End Command & Streaming Event Lifecycle

```mermaid
sequenceDiagram
    participant C as UI / CLI / MCP Client
    participant T as Transport (WS / HTTP / NDJSON)
    participant G as 9-Stage Guarded Pipeline
    participant E as SQLite WAL Event Store
    participant W as Per-Thread EffectWorker
    participant P as AgentProvider / OS Shim
    participant D as DeadLetterSink / AuditTap

    C->>T: StudioEnvelope (schema_version=1, corr_id, idem_key, command)
    T->>G: Decode & verify UTF-8 + auth scope
    alt Guard / Schema / Policy / Secret failure
        G->>D: Push DeadLetterEntry (reason code, redacted envelope)
        G-->>C: Typed Err (schema_version=1, code, retryable=false)
    else Valid & authorized
        G->>G: RedactorChain + IdempotentReceiver BLAKE3 lookup
        alt Cached duplicate idem_key
            G-->>C: Replay sealed reply envelope (zero re-execution)
        else New intent
            G->>E: BEGIN IMMEDIATE -> append domain event + update projection + store receipt + enqueue outbox -> COMMIT
            E-->>T: Post-commit Ack (event_seq, command_receipt)
            T-->>C: Ack envelope
            E->>W: Wake per-thread ordered lane
            W->>P: Dispatch effect (spawn turn / git op / approval / PTY write)
            P-->>W: Raw streaming chunks / permission request / exit status
            W->>G: Normalize to canonical StudioProviderEvent (malformed -> DLQ)
            W->>E: Append normalized event + projection update -> COMMIT
            E-->>T: Publish post-commit delta (cursor_seq)
            T-->>C: Stream event frame (replayable by cursor_seq on reconnect)
        end
    end
```

### 2.3 Canonical Workspace & State Directory Layout

All runtime data, logs, locks, sockets, and caches live under XDG-compatible roots (never inside project working trees):

- **Config:** `~/.config/ferro-ai-studio/` (`config.toml`, `policy.json`, `harnesses.json`, `mcp-policy.json`)
- **State & DB:** `~/.local/state/ferro-ai-studio/` (`studio.sqlite`, `studio.sqlite-wal`, `studio.sqlite-shm`, `audit.jsonl`, `dlq.jsonl`, `run/studio.sock`)
- **Cache:** `~/.cache/ferro-ai-studio/` (`worktree-checkouts/`, `pr-read-cache/`, `thumbnails/`)
- **Managed Worktrees:** `~/.worktrees/<repo-name>/<branch-slug>` (enforced by `ferro-git-safety` policy; never inside repo roots)
- **Repo Source Layout:** `VERSION`, `CHANGELOG.md`, `workspace.ferro`, `plugger.lock.example` (local `plugger.lock` gitignored), `src/core/`, `src/app/`, `src/mcp/`, `providers/{macos,linux,windows,wasm32,common}/`, `hosts/{macos-swiftui,linux-gtk4-wayland,windows-winui3,ios-swiftui,android-compose}/`, `plugin/`, `tests/`, `docs/prd/`, `.github/workflows/ferro.yml`.

---

## 3. Compile-Time DI & `plugger.lock` Graph

Ferro AI Studio uses `ferro --plugger plugger.lock --target <target>` so **only the active target's provider sources and allowlisted `link_flags` are compiled**. No dead OS symbols or cross-OS code enter any binary.

### 3.1 Canonical `plugger.lock` Schema (`schema_version: 1`)

```json
{
  "schema_version": 1,
  "targets": {
    "macos-arm64": {
      "provider_id": "studio-macos-native",
      "contract_id": "@ferro/shell@1",
      "version": "0.1.0",
      "sources": [
        "providers/common/contracts_bind.ferro",
        "providers/macos/shell_swiftui.ferro",
        "providers/macos/sqlite_ffi.ferro",
        "providers/macos/tls_ws_ffi.ferro",
        "providers/macos/stdio_pipe_ffi.ferro",
        "providers/macos/pty_ffi.ferro",
        "providers/macos/keychain_ffi.ferro",
        "providers/macos/fsevents_ffi.ferro",
        "providers/macos/unix_ipc_ffi.ferro",
        "providers/macos/crypto_ffi.ferro",
        "providers/macos/audio_speech_ffi.ferro"
      ],
      "link_flags": [
        "-framework", "AppKit",
        "-framework", "Security",
        "-framework", "Network",
        "-framework", "CoreServices",
        "-framework", "CryptoKit",
        "-framework", "AVFoundation",
        "-framework", "Speech",
        "-lsqlite3"
      ],
      "sha256": "<64-char FIPS 180-4 hex computed over rel_path NUL contents NUL>"
    },
    "linux-aarch64": {
      "provider_id": "studio-linux-gtk4",
      "contract_id": "@ferro/shell@1",
      "version": "0.1.0",
      "sources": [
        "providers/common/contracts_bind.ferro",
        "providers/linux/shell_gtk4_wayland.ferro",
        "providers/linux/sqlite_ffi.ferro",
        "providers/linux/tls_ws_ffi.ferro",
        "providers/linux/stdio_pipe_ffi.ferro",
        "providers/linux/pty_ffi.ferro",
        "providers/linux/libsecret_ffi.ferro",
        "providers/linux/inotify_ffi.ferro",
        "providers/linux/unix_ipc_ffi.ferro",
        "providers/linux/crypto_ffi.ferro"
      ],
      "link_flags": [
        "-lgtk-4",
        "-lsqlite3",
        "-lssl",
        "-lcrypto",
        "-lsecret-1",
        "-lglib-2.0",
        "-lutil"
      ],
      "sha256": "<64-char FIPS 180-4 hex>"
    },
    "linux-x86_64": {
      "provider_id": "studio-linux-gtk4",
      "contract_id": "@ferro/shell@1",
      "version": "0.1.0",
      "sources": [
        "providers/common/contracts_bind.ferro",
        "providers/linux/shell_gtk4_wayland.ferro",
        "providers/linux/sqlite_ffi.ferro",
        "providers/linux/tls_ws_ffi.ferro",
        "providers/linux/stdio_pipe_ffi.ferro",
        "providers/linux/pty_ffi.ferro",
        "providers/linux/libsecret_ffi.ferro",
        "providers/linux/inotify_ffi.ferro",
        "providers/linux/unix_ipc_ffi.ferro",
        "providers/linux/crypto_ffi.ferro"
      ],
      "link_flags": [
        "-lgtk-4",
        "-lsqlite3",
        "-lssl",
        "-lcrypto",
        "-lsecret-1",
        "-lglib-2.0",
        "-lutil"
      ],
      "sha256": "<64-char FIPS 180-4 hex>"
    },
    "windows-x86_64": {
      "provider_id": "studio-windows-winui3",
      "contract_id": "@ferro/shell@1",
      "version": "0.1.0",
      "sources": [
        "providers/common/contracts_bind.ferro",
        "providers/windows/shell_winui3.ferro",
        "providers/windows/sqlite_ffi.ferro",
        "providers/windows/tls_ws_ffi.ferro",
        "providers/windows/stdio_pipe_ffi.ferro",
        "providers/windows/conpty_ffi.ferro",
        "providers/windows/dpapi_ffi.ferro",
        "providers/windows/readdirc_ffi.ferro",
        "providers/windows/named_pipe_ffi.ferro",
        "providers/windows/cng_crypto_ffi.ferro"
      ],
      "link_flags": [
        "-lsqlite3",
        "-lbcrypt",
        "-lcrypt32",
        "-lsecur32",
        "-lws2_32"
      ],
      "sha256": "<64-char FIPS 180-4 hex>"
    },
    "wasm32": {
      "provider_id": "studio-relay-worker",
      "contract_id": "@ferro/relay-protocol@1",
      "version": "0.1.0",
      "sources": [
        "providers/wasm32/relay_worker.ferro"
      ],
      "link_flags": [],
      "sha256": "<64-char FIPS 180-4 hex>"
    }
  }
}
```

### 3.2 Six-Tier Compile-Time DI Container (`StudioContainer`)

Matching `ferro-plugger`'s `PluggerContainer` (`T0..T5`), dependencies flow strictly downward with zero cycles:

```mermaid
flowchart LR
    T0["T0: Config & Policy<br/>(StudioConfig, TargetId, Allowlists)"] --> T1["T1: Clock & Crypto<br/>(SysClock, SysEnv, E2eCryptoProvider)"]
    T1 --> T2["T2: Lockfile & Integrity<br/>(PluggerLock, SHA-256 verified)"]
    T2 --> T3["T3: Guards, Redactors & Router<br/>(GuardChain, RedactorChain, ContractRouter)"]
    T3 --> T4["T4: Persistence & Messaging<br/>(EventStore, EventBus, DeadLetterSink, AuditTap, IdempotentReceiver, CircuitBreaker)"]
    T4 --> T5["T5: Monomorphized Providers<br/>(Shell, AgentProvider, SourceControl, IssueTracker, SecretProvider, Terminal, AudioSpeech, RemoteTransport, RelayProtocol)"]
```

### 3.3 Mandatory CI Integrity Gate (Compiler Reality Check)

> **Verified Gap (`selfhost_plugger.blood`):** The Ferro `v0.2.0` compiler's `--plugger` loader checks `schema_version == 1`, target key presence, source file existence, and the `[A-Za-z0-9_.,/+:-]+` `link_flags` allowlist — **it does NOT verify the `sha256` digest at compile time**.
>
> **Mandatory Mitigation:** Every local build script and every CI run MUST execute `ferro-architect governance --json` (`G001`–`G004`) and `ferro-architect verify --json` **before** invoking `ferro build --plugger plugger.lock`. A SHA-256 mismatch, an `extern fn` outside `providers/`, or a cross-OS symbol bleed hard-fails the build. Additionally, a cross-repo handoff is tracked for `Helms-AI/ferro` to verify `sha256` directly inside `selfhost_plugger.blood`.

- `G001`: Pure-Ferro only (no `.c/.h/.rs/.py/.sh/.js/.ts` outside isolated host wrappers under `hosts/` or `templates/`).
- `G002`: Zero `extern fn` declarations in `src/core/`, `src/app/`, `src/mcp/`, or `examples/`.
- `G003`: Zero cross-OS symbol bleed (e.g., `objc_msgSend` only in `providers/macos/`, `gtk_window_*`/`webkit_web_view_new` only in `providers/linux/`, `CreateWindowExA`/Win32 only in `providers/windows/`, `dom_*` only in `providers/wasm32/`).
- `G004`: Every `plugger*.lock` carries `schema_version: 1`, valid FIPS 180-4 SHA-256 digests (`rel_path + \0 + contents + \0`), and shell-safe `link_flags`.

---

## 4. Complete `@ferro/*` SPI Contract Catalog

### 4.1 Reused Ecosystem Contracts (25 Core Contracts + 7 Reference Domain Contracts)

All reused contracts are consumed unmodified through versioned imports/lockfiles. Breaking changes require bumping `@1` to `@2`.

| Contract ID | Source Repo & Version | Trait / Primary API | Reuse Role in Ferro AI Studio | Backend Reality Note |
| :--- | :--- | :--- | :--- | :--- |
| `@ferro/shell@1` | `ferro-plugger` `0.2.0` | `ShellProvider`, `run_shell_tck` | Native host window / NDJSON / TUI / daemon / worker abstraction | Real 9-provider matrix (`macos_swiftui`, `gtk4_wayland`, `winui3`, `tui`, `wasm32`, etc.) |
| `@ferro/fs-watch@1` | `ferro-plugger` `0.2.0` | `FsWatcher`, `run_fs_watch_tck` | Project & worktree change notifications | Today uses BLAKE3 poll diffing; Studio wraps `FSEvents`/`inotify`/`ReadDirectoryChangesW` under `providers/<os>/` |
| `@ferro/ipc@1` | `ferro-plugger` `0.2.0` | `IpcChannel`, `run_ipc_tck` | CLI/MCP <-> Daemon local messaging | Today uses in-memory `Vec`; Studio implements `AF_UNIX` / `\\.\pipe\` providers |
| `@ferro/llm-transport@1` | `ferro-plugger` `0.2.0` & `ferro-ui` `0.3.0` | `LlmTransport`, `run_llm_transport_tck` | Auxiliary text-gen (titles, PR review guides, prompt suggestions) | Today shells out to `curl` (`stream: false`); Studio binds native `@ferro/tls-ws@1` streaming SSE provider |
| `@ferro/secret-store@1` | `ferro-plugger` `0.2.0` | `SecretStore`, `run_secret_store_tck` | Local OS credential vault backing auth tokens & API keys | Today in-memory `Vec`; Studio binds real Keychain / `libsecret` / DPAPI providers |
| `@ferro/telemetry@1` | `ferro-plugger` `0.2.0` | `TelemetrySink`, `run_telemetry_tck` | Span/metric export (`Noop`, `RingJsonl`, `OtlpJson`) | Complete pure-Ferro |
| `@ferro/ui-bridge@1` | `ferro-plugger` & `ferro-ui` | `UiBridgeEvent`, `UiBridgePatch` | Signed opt-in UI patch/event bridge for web/WKWebView surfaces | Complete; `GuardChain.strict` blocks `<script>` in `NavigateHtml` |
| `@ferro/theme@1` | `ferro-ui` `0.3.0` | `ThemeProvider`, `ThemePatch`, `run_theme_tck` | 7 official themes (`ferro`, `ferro-light`, `obsidian`, `paper`, `helms`, `helms-light`, `high-contrast`), WCAG AA/AAA | Complete pure-Ferro |
| `@ferro/renderer@1` | `ferro-ui` `0.3.0` | `UiRenderer`, `UiAuditVisitor` | Emits `swiftui-ir`, HTML/CSS, and 24-bit ANSI TUI from single `UiNode` tree | Complete pure-Ferro (`A001`–`A009` audited) |
| `@ferro/ui-control@1` | `ferro-ui` `0.3.0` | `CustomControl`, `NodeDecorator`, `ExtensionRegistry` | Plugin-contributed panels, inspector widgets, status bar slots | Complete pure-Ferro |
| `@ferro/genui@1` | `ferro-ui` `0.3.0` | `GenUiProtocol`, `run_genui_tck` | Agent-driven dynamic UI cards (A2UI 0.9 & OpenUI 1.0) | Complete; note avoid `ferro-designer`'s hyphenated `@ferro/gen-ui@1` |
| `@ferro/icons@1` | `ferro-ui` `0.3.0` | `IconProvider`, `run_icon_tck` | 68 canonical icons (`SvgInline`, `SfSymbols`, `AsciiAnsi`) | Complete pure-Ferro |
| `@ferro/state-store@1` | `ferro-ui` `0.3.0` | `StateStore`, `run_state_store_tck` | Lightweight UI prefs/cache persistence (`Memory`, `JsonlFile`, `EdgeKv`) | Complete pure-Ferro |
| `@ferro/i18n@1` | `ferro-ui` `0.3.0` | `LocaleProvider`, `TextDir` | Localization & RTL support | Complete pure-Ferro |
| `@ferro/keymap@1` | `ferro-ui` `0.3.0` | `KeymapProvider` | `MacOs`, `Windows`, `Vim` keybindings | Complete pure-Ferro |
| `@ferro/motion@1` | `ferro-ui` `0.3.0` | `MotionProvider` | `Crisp` / `Reduced` motion CSS/tokens | Complete pure-Ferro |
| `@ferro/sys-controls@1` | `ferro-ui` `0.3.0` | `OsSystemControlFactory`, `run_sys_controls_tck` | Native menus, tray, file dialogs, chrome, safe-area insets | Complete pure-Ferro |
| `@ferro/template@1` | `ferro-ui` `0.3.0` | `UiTemplate`, `TemplateDecorator` | Standardized page shells (split panes, inspector, modal, wizard) | Complete pure-Ferro |
| `@ferro/acp-transport@1` | `ferro-acp` `0.1.0` | `AcpTransport`, `run_acp_transport_tck` | Base JSON-RPC 2.0 ACP wire protocol & allowlists | Batch `/tmp` `exec_sh` today; Studio plugs `@ferro/stdio-pipe@1` streaming transport |
| `@ferro/harness-discovery@1` | `ferro-harness-detection` `0.1.0` | `HarnessDiscovery`, `run_harness_discovery_tck` | 16-harness catalog & zero-secret existence scanner | Complete pure-Ferro |
| `@ferro/js-runtime@1` | `ferro-js` `0.1.0` | `JsEngineProvider`, `run_js_runtime_tck` | Sandboxed MCP app / formula / reducer execution (8 MB, 5 ms) | Native `jsc_macos` FFI available |
| `@ferro/charts@1` | `ferro-charts` `0.1.0` | `ChartRenderer` | Usage, telemetry, latency, and Wrapped story visualizations | Complete pure-Ferro (40+ charts) |
| `@ferro/memories@1` | `ferro-memories` `0.1.0` | `MemoryRedactorFilter`, `MemoryDeadLetterChannel`, `MemoryRouter` | Optional cognitive memory integration & priming cue injection | Complete pure-Ferro |
| `@ferro/embedder@1` | `ferro-memories` `0.1.0` | Tiered embedder contract ID | Optional semantic search tiering (`Tier 0` BM25F -> `Tier 2` BYO) | Defined in host/app layer |
| `@ferro/synapse-transport@1` | `ferro-memories` `0.1.0` | `SynapseTransport` | Multi-node memory airlock (Ring 0–3, zero raw vectors on wire) | Trait + envelope ready; Studio provides real transport |

*Reference-only external contracts / tools:*
- `ferro-designer` `0.1.0` (7 studio-domain contracts: `@ferro/design-studio@1`, `@ferro/ai-capability@1`, `@ferro/design-connector@1`, `@ferro/storage@1`, `@ferro/design-exporter@1`, `@ferro/design-gate@1`, `@ferro/gen-ui@1`) — reusable if Design System Sync is mounted as a plugin.
- `ferro-desktop` `0.54.0` — consumed strictly as an external CLI/MCP subprocess (`32` OS accessibility ops) when desktop automation tools are enabled.

### 4.2 New Ferro AI Studio Contracts (14 Pure-Ferro Zero-Vtable Contracts)

All new contracts live in `src/core/contracts/` with additive major versioning (`@ferro/<domain>@1`), zero untyped maps, and companion executable TCKs (`run_<domain>_tck`).

#### 1. `@ferro/control-plane@1` (`src/core/contracts/control_plane.ferro`)

```ferro
namespace studio.contracts;

pub fn control_plane_contract_id() -> str { "@ferro/control-plane@1" }

pub struct EnvironmentId { pub value: str }
pub struct ProjectId { pub value: str }
pub struct WorkspaceId { pub value: str }
pub struct ThreadId { pub value: str }
pub struct TurnId { pub value: str }
pub struct CommandId { pub value: str }
pub struct EventSeq { pub value: u64 }

pub enum AuthScope {
    ReadOnly,
    OrchestrationRead,
    OrchestrationWrite,
    TerminalAttach,
    SecretsManage,
    Admin,
}

pub struct StudioError {
    pub code: str,
    pub message: str,
    pub retryable: bool,
    pub corr_id: str,
}

pub struct CommandAck {
    pub command_id: CommandId,
    pub event_seq: EventSeq,
    pub duplicate: bool,
    pub committed_ns: u64,
}

pub struct DomainEventRecord {
    pub seq: EventSeq,
    pub thread_id: ThreadId,
    pub kind: str,
    pub schema_version: u32,
    pub corr_id: str,
    pub payload_json: str,
    pub committed_ns: u64,
}

pub trait ControlPlane {
    fn execute_command(mut self, scope: AuthScope, env: StudioEnvelope, cmd: StudioCommand) -> Result<CommandAck, StudioError>
    fn read_events_after(self, scope: AuthScope, cursor: EventSeq, limit: u32) -> Result<Vec<DomainEventRecord>, StudioError>
    fn query_snapshot(self, scope: AuthScope, req: SnapshotQuery) -> Result<SnapshotPage, StudioError>
}
```

#### 2. `@ferro/event-store@1` (`src/core/contracts/event_store.ferro`)

```ferro
namespace studio.contracts;

pub fn event_store_contract_id() -> str { "@ferro/event-store@1" }

pub struct OutboxRow {
    pub outbox_id: u64,
    pub thread_id: ThreadId,
    pub lane_kind: str,
    pub event_seq: EventSeq,
    pub effect_kind: str,
    pub payload_json: str,
    pub attempt: u32,
}

pub struct CommitBatch {
    pub idempotency_key_hex: str,
    pub events: Vec<DomainEventRecord>,
    pub projection_ops: Vec<ProjectionWrite>,
    pub outbox_rows: Vec<OutboxRow>,
}

pub trait EventStore {
    fn store_id(self) -> str
    fn run_migrations(mut self) -> Result<u32, StudioError>
    fn commit_atomic(mut self, batch: CommitBatch) -> Result<CommandAck, StudioError>
    fn lookup_receipt(self, idempotency_key_hex: str) -> Result<Option<CommandAck>, StudioError>
    fn read_events(self, after_seq: EventSeq, limit: u32) -> Result<Vec<DomainEventRecord>, StudioError>
    fn claim_next_outbox(mut self, lane_kind: str, thread_id: ThreadId) -> Result<Option<OutboxRow>, StudioError>
    fn complete_outbox(mut self, outbox_id: u64) -> Result<bool, StudioError>
    fn search_fts(self, table: FtsTable, query: str, limit: u32) -> Result<Vec<SearchHit>, StudioError>
}
```

#### 3. `@ferro/agent-provider@1` (`src/core/contracts/agent_provider.ferro`)

```ferro
namespace studio.contracts;

pub fn agent_provider_contract_id() -> str { "@ferro/agent-provider@1" }

pub struct ProviderCapabilities {
    pub supports_streaming: bool,
    pub supports_tool_calls: bool,
    pub supports_permissions: bool,
    pub supports_resume: bool,
    pub supports_fork: bool,
    pub supports_rewind: bool,
    pub supports_compaction: bool,
    pub supports_mcp_injection: bool,
    pub supports_subagents: bool,
    pub supports_attachments: bool,
    pub supports_steer: bool,
    pub supports_usage_report: bool,
}

pub enum ProviderHealth {
    Available { version: str },
    Unauthenticated { reason: str },
    MissingBinary { expected: str },
    VersionUnsupported { found: str, min_required: str },
    Error { detail: str },
}

pub struct TurnDispatchRequest {
    pub thread_id: ThreadId,
    pub turn_id: TurnId,
    pub session_ref: str,
    pub cwd: str,
    pub model_id: str,
    pub effort: str,
    pub permission_mode: str,
    pub prompt: str,
    pub attachments: Vec<AttachmentRef>,
}

pub enum StudioProviderEvent {
    SessionOpened { session_ref: str },
    MessageDelta { turn_id: TurnId, seq: u64, text: str },
    ReasoningDelta { turn_id: TurnId, seq: u64, text: str },
    ToolCallStarted { turn_id: TurnId, call_id: str, tool_name: str, args_json: str },
    ToolCallCompleted { turn_id: TurnId, call_id: str, output_json: str, is_error: bool },
    PermissionRequested { turn_id: TurnId, request_id: str, action: str, detail_json: str },
    UsageUpdated { turn_id: TurnId, input_tokens: u64, output_tokens: u64, cost_micro_usd: u64 },
    TurnCompleted { turn_id: TurnId, stop_reason: str },
    TurnFailed { turn_id: TurnId, error: StudioError },
}

pub trait AgentProvider {
    fn driver_kind(self) -> str
    fn instance_id(self) -> str
    fn capabilities(self) -> ProviderCapabilities
    fn probe_health(self) -> ProviderHealth
    fn open_session(mut self, thread_id: ThreadId, cwd: str) -> Result<str, StudioError>
    fn start_turn(mut self, req: TurnDispatchRequest) -> Result<bool, StudioError>
    fn poll_events(mut self, max_events: u32) -> Result<Vec<StudioProviderEvent>, StudioError>
    fn resolve_permission(mut self, request_id: str, decision: PermissionDecision) -> Result<bool, StudioError>
    fn interrupt_turn(mut self, turn_id: TurnId) -> Result<bool, StudioError>
    fn close_session(mut self, session_ref: str)
}
```

#### 4. `@ferro/source-control@1` (`src/core/contracts/source_control.ferro`)

Covers all 9 host adapters: `github`, `gitlab`, `bitbucket`, `bitbucket-data-center`, `azure-devops`, `forgejo`, `gitcafe`, `cursor-origin`, `tanstack-source`.

```ferro
namespace studio.contracts;

pub fn source_control_contract_id() -> str { "@ferro/source-control@1" }

pub struct ScmCapabilities {
    pub supports_stacks: bool,
    pub supports_inline_review: bool,
    pub supports_range_review: bool,
    pub supports_thread_resolve: bool,
    pub supports_auto_merge: bool,
    pub supports_realtime_events: bool,
    pub supports_issues: bool,
    pub viewed_file_mode: ViewedFileMode,
}

pub struct PullRequestRef {
    pub host_kind: str,
    pub owner: str,
    pub repo: str,
    pub number: u64,
    pub canonical_url: str,
}

pub trait SourceControlAdapter {
    fn host_kind(self) -> str
    fn capabilities(self) -> ScmCapabilities
    fn list_pull_requests(self, filter: PrListFilter) -> Result<Vec<PrSummary>, StudioError>
    fn get_pull_request(self, pr: PullRequestRef) -> Result<PrDetail, StudioError>
    fn get_diff(self, pr: PullRequestRef) -> Result<str, StudioError>
    fn get_checks(self, pr: PullRequestRef) -> Result<Vec<PrCheckStatus>, StudioError>
    fn submit_review(mut self, pr: PullRequestRef, review: PrReviewSubmission) -> Result<bool, StudioError>
    fn run_pr_action(mut self, pr: PullRequestRef, action: PrAction) -> Result<bool, StudioError>
}
```

#### 5. `@ferro/issue-tracker@1` (`src/core/contracts/issue_tracker.ferro`)

Covers Linear, Jira, and SCM-backed issue adapters.

```ferro
namespace studio.contracts;

pub fn issue_tracker_contract_id() -> str { "@ferro/issue-tracker@1" }

pub struct IssueRef {
    pub tracker_kind: str,
    pub key: str,
    pub url: str,
}

pub trait IssueTracker {
    fn tracker_kind(self) -> str
    fn search_issues(self, query: IssueQuery) -> Result<Vec<IssueSummary>, StudioError>
    fn get_issue(self, issue: IssueRef) -> Result<IssueDetail, StudioError>
    fn create_issue(mut self, draft: IssueCreateRequest) -> Result<IssueDetail, StudioError>
    fn update_status(mut self, issue: IssueRef, state_id: str) -> Result<bool, StudioError>
    fn add_comment(mut self, issue: IssueRef, body: str) -> Result<bool, StudioError>
}
```

#### 6. `@ferro/secret-provider@1` (`src/core/contracts/secret_provider.ferro`)

Extends `@ferro/secret-store@1` with external reference resolution (1Password `op://...`, OS Keychain, DPAPI, `libsecret`) and batch fail-closed caching (including caching failed lookups so biometric prompts never loop).

```ferro
namespace studio.contracts;

pub fn secret_provider_contract_id() -> str { "@ferro/secret-provider@1" }

pub struct SecretRef {
    pub provider_id: str,
    pub uri: str,
}

pub struct ResolvedSecretSlot {
    pub uri: str,
    pub value: Option<str>,
}

pub trait SecretProvider {
    fn provider_kind(self) -> str
    fn validate_reference(self, uri: str) -> bool
    fn read_batch(mut self, refs: Vec<SecretRef>) -> Vec<ResolvedSecretSlot>
}
```

*Security invariant:* `read_batch` returns `Option<str>` per slot (no secret content ever placed in error strings); callers redact before any serialization and honor single-use secret prompt TTLs.

#### 7. `@ferro/terminal@1` (`src/core/contracts/terminal.ferro`)

```ferro
namespace studio.contracts;

pub fn terminal_contract_id() -> str { "@ferro/terminal@1" }

pub struct PtySize { pub cols: u16, pub rows: u16, pub pixel_w: u16, pub pixel_h: u16 }

pub struct PtySpawnSpec {
    pub session_id: str,
    pub shell_bin: str,
    pub cwd: str,
    pub size: PtySize,
    pub env_overrides: Vec<EnvPair>,
}

pub trait TerminalSessionHost {
    fn host_id(self) -> str
    fn spawn(mut self, spec: PtySpawnSpec) -> Result<str, StudioError>
    fn write_input(mut self, session_id: str, bytes: Bytes) -> Result<u64, StudioError>
    fn read_output(mut self, session_id: str, max_bytes: u64) -> Result<Bytes, StudioError>
    fn resize(mut self, session_id: str, size: PtySize) -> Result<bool, StudioError>
    fn terminate(mut self, session_id: str, force: bool) -> Result<bool, StudioError>
}
```

#### 8. `@ferro/audio-speech@1` (`src/core/contracts/audio_speech.ferro`)

```ferro
namespace studio.contracts;

pub fn audio_speech_contract_id() -> str { "@ferro/audio-speech@1" }

pub struct SpeechSegment {
    pub text: str,
    pub start_ms: u64,
    pub end_ms: u64,
    pub is_final: bool,
}

pub trait AudioSpeechProvider {
    fn backend_id(self) -> str
    fn start_stt(mut self, locale: str) -> Result<str, StudioError>
    fn poll_stt(mut self, session_id: str) -> Result<Vec<SpeechSegment>, StudioError>
    fn stop_stt(mut self, session_id: str) -> Result<bool, StudioError>
    fn synthesize_tts(mut self, text: str, voice_id: str) -> Result<Bytes, StudioError>
}
```

#### 9. `@ferro/remote-transport@1` (`src/core/contracts/remote_transport.ferro`)

Covers SSH (allowlisted OpenSSH CLI) and Tailscale peer discovery/tunneling.

```ferro
namespace studio.contracts;

pub fn remote_transport_contract_id() -> str { "@ferro/remote-transport@1" }

pub struct RemoteHostSpec {
    pub host_id: str,
    pub kind: RemoteKind,
    pub address: str,
    pub port: u16,
    pub user: str,
}

pub trait RemoteTransport {
    fn kind_id(self) -> str
    fn probe_host(self, spec: RemoteHostSpec) -> Result<RemoteStatus, StudioError>
    fn open_tunnel(mut self, spec: RemoteHostSpec, remote_port: u16) -> Result<u16, StudioError>
    fn close_tunnel(mut self, host_id: str) -> Result<bool, StudioError>
}
```

#### 10. `@ferro/relay-protocol@1` (`src/core/contracts/relay_protocol.ferro`)

Zero-trust E2EE ciphertext relay contract shared between Binary 1, Binary 3 (native + WASM32 Cloudflare Worker), and mobile companion clients.

```ferro
namespace studio.contracts;

pub fn relay_protocol_contract_id() -> str { "@ferro/relay-protocol@1" }

pub struct CipherFrame {
    pub schema_version: u32,
    pub session_id: str,
    pub seq: u64,
    pub nonce_hex: str,
    pub ciphertext_b64: str,
    pub auth_tag_hex: str,
}

pub trait RelayTransport {
    fn relay_id(self) -> str
    fn register_device(mut self, pairing_token_hash: str, pubkey_hex: str) -> Result<str, StudioError>
    fn send_cipher_frame(mut self, frame: CipherFrame) -> Result<bool, StudioError>
    fn recv_cipher_frames(mut self, session_id: str, after_seq: u64) -> Result<Vec<CipherFrame>, StudioError>
}
```

#### 11–14. Low-Level OS Seam Contracts (Isolated Under `providers/<os>/`)

| Contract ID | Trait | Purpose |
| :--- | :--- | :--- |
| `@ferro/stdio-pipe@1` | `StreamingProcessPipe` (`spawn_piped`, `write_stdin`, `read_stdout_nonblock`, `read_stderr_nonblock`, `signal`, `wait_exit`) | Bidirectional non-blocking pipes for real-time ACP & CLI agent streaming (replaces batch `exec_sh` `/tmp` files) |
| `@ferro/git-engine@1` | `GitEngine` (`status`, `diff`, `worktree_add`, `worktree_remove`, `checkpoint_capture`, `checkpoint_restore`, `branch_list`, `commit`, `fetch`, `push`) | Safe allowlisted `git` subprocess (`--no-optional-locks`, `core.hooksPath=/dev/null` on isolated ops) + macOS `clonefile(2)` CoW checkout cache |
| `@ferro/tls-ws@1` | `TlsWsTransport` (`https_request_stream`, `ws_connect`, `ws_accept`, `ws_send_frame`, `ws_recv_frame`, `ws_close`) | Real TLS 1.3 client/server + RFC 6455 WebSocket framing layered over `ferro/pkg/http` + OS TLS (`Network.framework` / OpenSSL / Schannel) |
| `@ferro/e2e-crypto@1` | `E2eCryptoProvider` (`csprng_bytes`, `ed25519_keypair`, `ed25519_sign`, `ed25519_verify`, `x25519_dh`, `aead_seal`, `aead_open`) | Production asymmetric signatures, key agreement, AEAD, and CSPRNG for pairing, relay E2EE, and Synapse airlock |

### 4.3 Complete Pluggable Service, Platform & UI Seams (16 Domain/UI Seams + 7 Supporting Bridge Seams — 62 Total)

Every service, provider, runtime, and UI subsystem in **Ferro AI Studio** is replaceable behind a typed, zero-vtable `@ferro/*@1` contract (`25` reused ecosystem + `14` baseline core/OS + `16` pluggable domain/UI + `7` supporting bridge seams = **`62` total seams**). Our original GitHub, Northstar, SQLite, Linear/Jira, 1Password, 11 agent drivers, Ghostty/PTY, Apple Speech, SSH/Tailscale, E2EE Relay, and V4 Cockpit/Dockable UI services are **initial built-in default implementations** — never hard-coded dependencies.

#### Pluggable Domain, Runtime & UI Seams (16 Seams)

| # | Contract ID | Trait | Initial Built-In Default Implementation | Binding Mode | Drop-In Replacements |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `@ferro/project-host@1` | `ProjectHostProvider` | GitHub (`GitHubProjectService`, `SCM-049`–`SCM-056`) | Multi-instance + MCP/CLI | GitLab, Forgejo/Gitea, Bitbucket Cloud/DC, Azure DevOps, Local Git |
| 2 | `@ferro/roadmap-provider@1` | `RoadmapProvider` | Northstar (`refs/heads/northstar-roadmap`, Wiki, Milestones, Discussions) | Multi-instance + MCP/CLI | GitHub Projects v2, Linear Roadmaps, Jira Plans, Local Markdown/JSON |
| 3 | `@ferro/workflow-runtime@1` | `WorkflowRuntime` | Ferro TOML DAG (`workflows/*.toml`, SQLite outbox, cron, webhooks) | `plugger.lock` + MCP/CLI | Temporal, GitHub Actions remote, Dagger, custom script DAG |
| 4 | `@ferro/sandbox-runtime@1` | `SandboxRuntime` | Local APFS `clonefile`/Git Worktree + SSH (`forge-01`) + Cloud (`sbx-7f3a`) | Multi-instance + MCP/CLI | Apple Virtualization/Container, Docker/Podman, Firecracker, E2B, Modal, Daytona |
| 5 | `@ferro/auth@1` | `AuthProvider` | Local Pairing + DPoP ES256 + GitHub App OAuth | `plugger.lock` + Multi-instance | Enterprise OIDC/SSO (Okta, Google Workspace, Entra ID), Tailscale identity, mTLS |
| 6 | `@ferro/browser-preview@1` | `BrowserPreviewProvider` | Native Embedded WebView + CDP Bridge | `plugger.lock` + MCP/CLI | Headless Chromium / Chrome DevTools MCP, Playwright remote, Safari WebDriver |
| 7 | `@ferro/device-stream@1` | `DeviceStreamProvider` | Apple `simctl` iOS Simulator + Android `adb`/scrcpy | Multi-instance + MCP/CLI | Physical USB iOS/Android, BrowserStack, AWS Device Farm |
| 8 | `@ferro/code-intel@1` | `CodeIntelProvider` | Tree-Sitter Highlight + Pure-Ferro Patch Mapper + `LlmTransport` AI Review Guide | Multi-instance + MCP/CLI | LSP servers (`ferro-lsp`, `rust-analyzer`, `tsserver`), Sourcegraph/Zoekt, custom analyzers |
| 9 | `@ferro/search-index@1` | `SearchIndexProvider` | SQLite FTS5 (`threads_fts`, `messages_fts`) + native `Fs.list_dir` workspace scan | `plugger.lock` + Multi-instance | Tantivy/BM25F (`@ferro/memories@1`), Meilisearch, LanceDB/hybrid vector |
| 10 | `@ferro/cockpit-driver@1` | `CockpitDriver` | Studio Pure-TUI Orchestrator (`ferro-ai-studio --tui`) + Direct Harness PTYs (`claude`, `codex`, `opencode`, `zsh`) | Multi-instance | tmux/zellij remote multiplexer, Neovim terminal driver, custom REPL |
| 11 | `@ferro/dock-layout@1` | `DockLayoutProvider` | Studio `DockLayoutManager` (`NestedTabBar` `C113` + `DockablePanelContainer` `C116`) | `plugger.lock` | BSP tiling layout engine, persisted team layout presets, compact mobile/TUI adapter |
| 12 | `@ferro/window-manager@1` | `WindowManagerProvider` | Native OS `WindowChrome` (`WindowRegistry`) | `plugger.lock` | Single-window `wasm32` tab shell, Wayland tiling compositor bridge |
| 13 | `@ferro/notification-sink@1` | `NotificationSink` | OS Native Notifications + CoreAudio/Web Audio Chimes | Multi-instance + MCP/CLI | Slack, Discord, `agent-bus`, PagerDuty, Pushover, APNs/FCM push relays |
| 14 | `@ferro/eval-runner@1` | `EvalRunnerProvider` | Built-In `ferro-eval` Runner (8 baseline suites) | `plugger.lock` + MCP/CLI | Promptfoo, Braintrust, Inspect AI, custom benchmark suites |
| 15 | `@ferro/updater@1` | `UpdaterProvider` | GitHub Releases Signed Updater (`SHA256SUMS.txt` + notarized `.dmg`/AppImage/MSI) | `plugger.lock` | Homebrew Cask, Nix flake, Sparkle/WinGet, enterprise artifact server |
| 16 | `@ferro/audit-guard@1` | `AuditGuardProvider` | Studio Strict Policy Pack (`GuardChain.strict`, `RedactorChain`, `UiAuditVisitor A001–C116`, `ferro-architect`) | `plugger.lock` + MCP/CLI | Enterprise DLP, OPA/Rego policy engine, custom org Rulebook packs |

#### Supporting Protocol & Native Bridge Seams (7 Formalized Seams)

| # | Contract ID | Owning PRD | Initial Built-In Implementation | Replacement / Alternate Targets |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `@ferro/client-sync@1` | PRD 01 | `ConnectionSupervisor` (snapshot + cursor-seq delta + offline outbox) | Alternate sync transports / local-only loopback adapter |
| 2 | `@ferro/ws-rpc@1` | PRD 01 | RFC 6455 JSON-RPC 2.0 mux (285 methods, 35 streams) | Alternate binary/framed RPC transports |
| 3 | `@ferro/http-client@1` | PRD 03, 05 | Native OS TLS/HTTPS + SSE client (`Network.framework`/OpenSSL/Schannel) | Proxy-aware corporate TLS client / mock replay client |
| 4 | `@ferro/hotkey-chord@1` | PRD 04, 06 | Native OS global & window-level chord capture | Wayland portal / accessibility-scoped capture |
| 5 | `@ferro/resource-monitor@1` | PRD 04, 08 | Native CPU / RSS / ELU / disk host sampler | Container cgroup / remote sandbox telemetry feed |
| 6 | `@ferro/window-capture@1` | PRD 04 | macOS ScreenCaptureKit / Linux portal / optional `ferro-capture` | Alternate region/accessibility capture backends |
| 7 | `@ferro/mobile-bridge@1` | PRD 07 | iOS SwiftUI 18+ & Android Compose API 24+ native bridge | Alternate companion client bridges speaking `@ferro/relay-protocol@1` |

#### Key Zero-Vtable Pluggable Trait Signatures (`src/core/contracts/`)

All contract IDs export via `pub fn ..._contract_id() -> str` (avoiding cross-namespace `pub const` string codegen bugs), with explicit named structs/enums and zero untyped maps:

```ferro
namespace studio.contracts;

pub fn project_host_contract_id() -> str { "@ferro/project-host@1" }
pub trait ProjectHostProvider {
    fn host_id(self) -> str
    fn capabilities(self) -> ProjectHostCapabilities
    fn list_repositories(self, query: RepoQuery) -> Result<Vec<RepoSummary>, StudioError>
    fn list_branches_and_rulesets(self, repo: RepoRef) -> Result<BranchRulesetSnapshot, StudioError>
    fn list_ci_runs(self, repo: RepoRef, limit: u32) -> Result<Vec<CiRunSummary>, StudioError>
    fn dispatch_ci(mut self, req: CiDispatchRequest) -> Result<CiRunRef, StudioError>
    fn list_releases(self, repo: RepoRef) -> Result<Vec<ReleaseSummary>, StudioError>
    fn list_secret_names(self, repo: RepoRef) -> Result<Vec<SecretNameEntry>, StudioError>
}

pub fn roadmap_provider_contract_id() -> str { "@ferro/roadmap-provider@1" }
pub trait RoadmapProvider {
    fn provider_id(self) -> str
    fn list_milestones(self, repo: RepoRef) -> Result<Vec<MilestoneSummary>, StudioError>
    fn list_roadmap_steps(self, repo: RepoRef, milestone: str) -> Result<Vec<RoadmapStep>, StudioError>
    fn update_step_status(mut self, req: StepStatusUpdate) -> Result<bool, StudioError>
    fn sync_projection(mut self, repo: RepoRef) -> Result<SyncSummary, StudioError>
}

pub fn workflow_runtime_contract_id() -> str { "@ferro/workflow-runtime@1" }
pub trait WorkflowRuntime {
    fn runtime_id(self) -> str
    fn validate_definition(self, source: str) -> Result<WorkflowPlan, StudioError>
    fn start_run(mut self, req: WorkflowStartRequest) -> Result<WorkflowRunRef, StudioError>
    fn get_run(self, run: WorkflowRunRef) -> Result<WorkflowRunSnapshot, StudioError>
    fn signal_run(mut self, run: WorkflowRunRef, signal: WorkflowSignal) -> Result<bool, StudioError>
}

pub fn sandbox_runtime_contract_id() -> str { "@ferro/sandbox-runtime@1" }
pub trait SandboxRuntime {
    fn runtime_id(self) -> str
    fn capabilities(self) -> SandboxCapabilities
    fn provision(mut self, spec: SandboxSpec) -> Result<SandboxHandle, StudioError>
    fn exec_piped(mut self, handle: SandboxHandle, spec: PtySpawnSpec) -> Result<str, StudioError>
    fn probe_stats(self, handle: SandboxHandle) -> Result<SandboxTelemetry, StudioError>
    fn destroy(mut self, handle: SandboxHandle) -> Result<bool, StudioError>
}

pub fn auth_contract_id() -> str { "@ferro/auth@1" }
pub trait AuthProvider {
    fn auth_id(self) -> str
    fn authenticate(mut self, req: AuthChallenge) -> Result<AuthSession, StudioError>
    fn authorize(self, session: AuthSession, scope: AuthScope) -> Result<bool, StudioError>
    fn revoke(mut self, session_id: str) -> Result<bool, StudioError>
}

pub fn browser_preview_contract_id() -> str { "@ferro/browser-preview@1" }
pub trait BrowserPreviewProvider {
    fn backend_id(self) -> str
    fn navigate(mut self, target_url: str, viewport: ViewportSpec) -> Result<bool, StudioError>
    fn capture_frame(self, tab_id: str) -> Result<Bytes, StudioError>
    fn read_console(mut self, tab_id: str, limit: u32) -> Result<Vec<ConsoleEntry>, StudioError>
}

pub fn device_stream_contract_id() -> str { "@ferro/device-stream@1" }
pub trait DeviceStreamProvider {
    fn backend_id(self) -> str
    fn list_devices(self) -> Result<Vec<DeviceTarget>, StudioError>
    fn start_stream(mut self, device_id: str) -> Result<str, StudioError>
    fn send_input(mut self, stream_id: str, event: DeviceInputEvent) -> Result<bool, StudioError>
    fn stop_stream(mut self, stream_id: str) -> Result<bool, StudioError>
}

pub fn code_intel_contract_id() -> str { "@ferro/code-intel@1" }
pub trait CodeIntelProvider {
    fn intel_id(self) -> str
    fn highlight(self, path: str, source: str) -> Result<Vec<HighlightSpan>, StudioError>
    fn build_review_guide(self, diff: str, repo: RepoRef) -> Result<Vec<GuideStep>, StudioError>
    fn resolve_symbol(self, path: str, line: u32, col: u32) -> Result<Option<SymbolLocation>, StudioError>
}

pub fn search_index_contract_id() -> str { "@ferro/search-index@1" }
pub trait SearchIndexProvider {
    fn index_id(self) -> str
    fn index_batch(mut self, docs: Vec<SearchDocument>) -> Result<u32, StudioError>
    fn search(self, req: SearchQuery) -> Result<Vec<SearchHit>, StudioError>
    fn delete_by_scope(mut self, scope_id: str) -> Result<u32, StudioError>
}

pub fn cockpit_driver_contract_id() -> str { "@ferro/cockpit-driver@1" }
pub trait CockpitDriver {
    fn driver_id(self) -> str
    fn capabilities(self) -> CockpitCapabilities
    fn attach(mut self, session_id: str, mode: CockpitMode) -> Result<bool, StudioError>
    fn send_prompt(mut self, session_id: str, prompt: str) -> Result<bool, StudioError>
    fn switch_harness(mut self, session_id: str, sel: HarnessSelection) -> Result<bool, StudioError>
}

pub fn dock_layout_contract_id() -> str { "@ferro/dock-layout@1" }
pub trait DockLayoutProvider {
    fn layout_id(self) -> str
    fn load_tree(self, window_id: str) -> Result<DockLayoutTree, StudioError>
    fn apply_event(mut self, event: DockEvent) -> Result<DockLayoutTree, StudioError>
    fn persist_tree(mut self, window_id: str, tree: DockLayoutTree) -> Result<bool, StudioError>
}

pub fn window_manager_contract_id() -> str { "@ferro/window-manager@1" }
pub trait WindowManagerProvider {
    fn manager_id(self) -> str
    fn open_window(mut self, spec: WindowSpec) -> Result<str, StudioError>
    fn dock_back(mut self, window_id: str) -> Result<bool, StudioError>
    fn list_windows(self) -> Result<Vec<WindowState>, StudioError>
}

pub fn notification_sink_contract_id() -> str { "@ferro/notification-sink@1" }
pub trait NotificationSink {
    fn sink_id(self) -> str
    fn deliver(mut self, notice: NotificationEnvelope) -> Result<bool, StudioError>
    fn set_badge_count(mut self, unread: u32) -> Result<bool, StudioError>
}

pub fn eval_runner_contract_id() -> str { "@ferro/eval-runner@1" }
pub trait EvalRunnerProvider {
    fn runner_id(self) -> str
    fn list_suites(self) -> Result<Vec<EvalSuiteMeta>, StudioError>
    fn run_suite(mut self, suite_id: str, baseline: Option<str>) -> Result<EvalRunReport, StudioError>
}

pub fn updater_contract_id() -> str { "@ferro/updater@1" }
pub trait UpdaterProvider {
    fn updater_id(self) -> str
    fn check_for_update(self, track: ReleaseTrack) -> Result<Option<UpdateManifest>, StudioError>
    fn verify_and_stage(mut self, manifest: UpdateManifest) -> Result<str, StudioError>
}

pub fn audit_guard_contract_id() -> str { "@ferro/audit-guard@1" }
pub trait AuditGuardProvider {
    fn guard_id(self) -> str
    fn evaluate(self, env: StudioEnvelope) -> GuardDecision
    fn redact(self, input: str) -> RedactedText
}
```

### 4.4 Pluggability & Replacement Mechanics (`plugger.lock`, 4-Scope `providers.toml` & Out-of-Process Plugin Bridge)

1. **Compile-time replacement (`plugger.lock`, `schema_version: 1`):** Infrastructure, persistence, transport, windowing, layout, crypto, and OS shims swap per target at compile time with mandatory `ferro-architect` `G004` SHA-256 verification before build.
2. **Simultaneous multi-instance typed registries:** Domain seams run multiple concrete providers side-by-side inside closed-enum monomorphized registries (e.g., GitHub + GitLab repositories, Claude + Codex + Antigravity agents, Linear + Jira + GitHub issues, Local + SSH + Cloud sandboxes, Keychain + 1Password secrets). Every provider declares explicit capability flags so the UI degrades cleanly rather than showing broken actions.
3. **Out-of-process external plugin bridge (`MCP / CLI subprocess`):** Third-party adapters plug into `project-host`, `roadmap-provider`, `issue-tracker`, `secret-provider`, `sandbox-runtime`, `workflow-runtime`, `eval-runner`, `notification-sink`, `browser-preview`, `device-stream`, `code-intel`, `audit-guard`, and custom UI control slots **without recompiling Binary 1**. All external plugin calls flow through the 9-stage `GuardChain` + `RedactorChain` + `DeadLetterSink` with fail-closed timeouts and zero secret exposure.
4. **4-Scope provider binding (`~/.config/ferro-ai-studio/providers.toml`):** Matches the Settings scope matrix — most-specific scope wins (`Checkout` > `Project` > `Environment` > `Device`), allowing, for example, GitHub + Northstar on `Helms-AI/ferro-ai-studio` and GitLab + Jira + Docker on a separate work project inside the same Studio window.
5. **Mandatory fake/mock & swap-test parity:** Every Studio-authored seam (`14` core/OS + `16` domain/UI = `30` seams) ships a deterministic in-memory fake, an executable `run_<seam>_tck`, and a swapped-provider test proving zero hidden coupling to GitHub, Northstar, SQLite, or any other initial default provider.

---

## 5. Reality-Check & Gap Mitigation Matrix

Grounded directly in our Phase 1 sweep of `/Users/ryan/GitHub/helms-ai/ferro*`:

| Verified Ecosystem Gap | Grounded Fact (Exact Source) | Chosen Mitigation in Ferro AI Studio |
| :--- | :--- | :--- |
| **`ferro/pkg/*` micro-modules** | `pkg/bsqlite` (66 LOC), `pkg/git` (51), `pkg/pty` (34), `pkg/vt` (44), `pkg/terminal` (52), `pkg/tls` (39), `pkg/audio` (54), `pkg/secp256k1` (63), `pkg/tree_sitter` (61), `pkg/noise` (46, procedural 2D noise) are algorithmic framing helpers — **only `pkg/http` (1,644 LOC) is production-scale**. | Never assume `pkg/*` provides native databases, Git, PTYs, TLS, audio, or crypto. Back each contract (`@ferro/event-store@1`, `@ferro/terminal@1`, `@ferro/git-engine@1`, `@ferro/tls-ws@1`, `@ferro/audio-speech@1`, `@ferro/e2e-crypto@1`) with isolated FFI shims or native host engines. |
| **`std/ws.blood` is NOT WebSockets** | `ferro/ferro/std/ws.blood` (22 LOC, namespace `std.ws`) defines workspace diagnostics (`FileSpan`, `Diagnostic`, `TraceStep`). | Implement real RFC 6455 WebSocket + TLS 1.3 via `@ferro/tls-ws@1` using OS TLS frameworks (`Network.framework` / OpenSSL / Schannel) paired with `ferro/pkg/http` parsing. |
| **Non-native `ferro-plugger` capabilities** | `fs_watch.ferro` uses BLAKE3 polling; `ipc.ferro` and `secret_store.ferro` use in-memory `Vec` stores; `llm_transport.ferro` shells out to `curl` with `"stream":false` and `/tmp/fp_llm_*`. | Reuse the exact contract traits & TCKs from `ferro-plugger`, and supply real OS providers under `providers/<os>/` (`FSEvents`/`inotify`/`ReadDirectoryChangesW`, `AF_UNIX`/Named Pipes, Keychain/`libsecret`/DPAPI, native streaming TLS SSE). |
| **`ferro-acp` batch transport** | `StdioProcessAcpTransport` writes `/tmp/facp_in_*`, runs `exec_sh`, reads `/tmp/facp_out_*` after exit, and rejects `PermissionRequest` fail-closed. | Keep `@ferro/acp-transport@1` protocol codecs/types/allowlists, and bind a streaming `@ferro/stdio-pipe@1` backend so token deltas and interactive `session/request_permission` dialogs stream in real time. |
| **`selfhost_plugger.blood` skips `sha256`** | `ferro/ferro/compiler/drive/selfhost_plugger.blood` validates `schema_version`, target, source existence, and `link_flags`, but skips checking `sha256`. | Mandate `ferro-architect governance --json` (`G004`) + `verify --json` before every build/CI step; file cross-repo handoff to `Helms-AI/ferro`. |
| **No `ios-arm64` / `android-arm64` compiler targets** | `selfhost_main.blood` only supports `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, `wasm32`. | Ship companion native mobile clients (iOS SwiftUI 18+, Android Compose API 24+) speaking `@ferro/relay-protocol@1` / WSS JSON-RPC to the desktop/daemon host. No embedded Ferro runtime on mobile until compiler adds mobile targets. |
| **SQLite + FTS5** | No native SQLite in pure Ferro stdlib; `ferro-desktop` already proves linking `-lsqlite3` via `plugger.lock`. | Link system `-lsqlite3` via `providers/<os>/sqlite_ffi.ferro` behind `@ferro/event-store@1` with WAL mode, single writer, read pool, and FTS5. |
| **VT100 / Terminal rendering** | Pure-Ferro `pkg/vt` + `pkg/terminal` lack alt-screen, reflow, SGR truecolor, scrollback, OSC-52, IME, and GPU rendering. | Host `libghostty-vt` (pinned commit) in `ferro-ai-studio-ui` + native PTY (`openpty`/`forkpty`/ConPTY) in `@ferro/terminal@1`. |
| **Syntax highlighting & diffs** | `pkg/tree_sitter` is a 61 LOC CST span array. | Isolate tree-sitter C grammars (or host highlighting engine) inside `ferro-ai-studio-ui` while keeping patch/hunk position mapping in pure Ferro. |
| **Audio / Speech (STT & TTS)** | `pkg/audio` is 54 LOC PCM/WAV helper. | Wrap Apple `Speech`/`AVAudioEngine` (macOS), PipeWire/Whisper (Linux), WASAPI (Windows) behind `@ferro/audio-speech@1` in the native host binary. |
| **Remote SSH / Tailscale** | No SSH2/WireGuard implementation in Ferro ecosystem. | Wrap allowlisted OpenSSH CLI (`ssh`) and `tailscale` CLI behind `@ferro/remote-transport@1` with strict argument sanitization and zero shell interpolation. |
| **Cross-repo contract name drift** | `ferro-ui` uses `@ferro/genui@1`; `ferro-designer` uses `@ferro/gen-ui@1`. | Standardize **Ferro AI Studio** strictly on `ferro-ui`'s `@ferro/genui@1` for all dynamic UI cards. |

---

## 6. Canonical Envelope, Reliability & Persistence Conventions

Reusing `ferro-plugger/src/plugger/model.ferro` and `pipeline.ferro` conventions across every boundary (CLI, WS, HTTP, MCP, IPC, Relay):

### 6.1 `StudioEnvelope` Canonical Data Model

```ferro
namespace studio.contracts;

@derive(Copy)
pub enum EnvelopeKind {
    Command,
    Event,
    Reply,
    DeadLetter,
}

pub struct StudioEnvelope {
    pub schema_version: u32,
    pub corr_id: CorrelationId,
    pub idempotency_key: str,
    pub kind: EnvelopeKind,
    pub contract_id: str,
    pub op: str,
    pub payload_json: str,
    pub digest_hex: str,
    pub ts_ns: u64,
}
```

- **Digest rule:** `digest_hex` is FIPS 180-4 SHA-256 over `schema_version|corr_id|kind|contract_id|op|payload_json`.
- **Correlation ID:** 128-bit monotonic `(now_ns, next_unique_id())` formatted as 32-hex `hi-lo`, propagated end-to-end across UI -> WS -> ControlPlane -> EffectWorker -> Provider -> Audit/Telemetry.
- **9-Stage Guarded Pipeline (`run_guarded_pipeline`):**
  1. Schema (`schema_version == 1`) & RFC 3629 UTF-8 validation.
  2. `CorrelationId` minting if zero.
  3. Pre-execution `AuditTap` record (`RingAuditTap`, never logs raw secrets).
  4. `GuardChain` validation (payload size cap, safe HTML/XSS check, URL scheme allowlist, executable allowlist, auth scope check) — failures route to `DeadLetterSink`.
  5. `RedactorChain` scrubbing (`Bearer `, `sk-`, `ghp_`, `op://` values, configured secret literals -> `[REDACTED]`).
  6. `IdempotentReceiver` BLAKE3 cache lookup (returns sealed prior reply without re-execution).
  7. Monomorphized provider dispatch using the redacted payload.
  8. Reply envelope sealing with SHA-256 + idempotency store commit.
  9. Post-execution `AuditTap` + Pub-Sub `EventBus` fan-out.
- **Dead-Letter Sink (`DeadLetterSink`):** Captures rejected commands, malformed provider frames, denied permission probes, and poison-pill outbox rows into bounded ring + `~/.local/state/ferro-ai-studio/dlq.jsonl` with typed `reason` codes (never drops silently, never leaks secrets).
- **Resilience decorators:** `CircuitBreakerDecorator` per external provider/SCM host, `MetricsDecorator` (count, ok/err, latency ns), `TracingDecorator` (OTLP JSON compatible via `@ferro/telemetry@1`).

### 6.2 Event-Sourced Persistence Invariants

1. **SQLite WAL single-writer + concurrent readers:** One serialized writer connection executes `BEGIN IMMEDIATE ... COMMIT` batches containing domain event appends, projection updates, idempotency receipts, and effect outbox enqueues. Reader pool serves queries/FTS5 concurrently with zero lock stalls.
2. **Per-thread ordered `EffectWorker` lanes:** Separate lanes (turn execution, stop/cancel, git/checkpoint, cleanup) ensure a hung agent subprocess never blocks `Stop` or worktree teardown.
3. **Startup recovery:** In-flight outbox rows left by an unclean exit are marked retired/interrupted with explicit `DeliveryStatus.Unknown` diagnostics — never blindly replayed if side effects are non-idempotent.
4. **Strict secret hygiene:** Event payloads and projections store only `SecretRef` URIs or redacted placeholders — never resolved secret values.

---

## 7. Compiler Pitfalls, FFI Safety, Governance & CI Discipline

### 7.1 Ferro `v0.2.0` Compiler Pitfalls (`ferro-compiler-pitfalls.md`)

1. **Cross-namespace string constants:** Always export via `pub fn name() -> str { "..." }`, never `pub const NAME: str` (avoids self-host `add %Buf 0, 0` codegen bug).
2. **Zero-fork directory walks:** Never call `std.sys.Process.capture_sh("find ...")` or `popen("ls")`; use native `std.sys.Fs.list_dir` + `std.sys.Fs.is_dir`.
3. **Explicit heap ownership:** Clone owned strings/buffers explicitly with `.clone()`; zero `unsafe` in core.
4. **CI-aware perf tests:** Gate cold-build and latency budgets on the `CI` environment variable; run benchmark suites sequentially.
5. **No `pub const` across namespace for contract IDs in new code:** Follow `ferro-ui`/`ferro-memories` `pub fn ..._contract_id() -> str`.

### 7.2 FFI Safety Rules (`provider-ffi-safety.md`)

- Null-check every returned `Ptr` before dereferencing.
- Pass NUL-terminated UTF-8 buffers (`s.as_cstr()`) cleanly; validate lengths before slicing.
- Free every owned native allocation on every exit path (including error returns).
- Map all native failures to explicit `Result<T, StudioError>` values (never silent fallback or unchecked UB).
- **macOS GUI bootstrap order:** Call `NSApplication.sharedApplication`, `setActivationPolicy:(0)`, and `finishLaunching` **before** creating any window/webview; then `center`, `orderFrontRegardless`, and `activate`.

### 7.3 GitFlow, SemVer, Workflows & Rulebook Bindings

- **Rulebook Hub subscription (`ferro-hub`):** Subscribe `ferro-ai-studio` to packs `base` *(required)*, `app`, `plugger`, and `ui`.
- **Enforced locked policies:** `centralized-workflows-only.json` (blocks bespoke `.github/workflows/*.yml`), `ferro-git-safety.json` (blocks force-push, prompts on `git reset --hard`, restricts `git worktree add` to `~/.worktrees/**`).
- **GitFlow & SemVer:** `main` (production releases tagged `vX.Y.Z`), `develop` (integration), `feat/*`/`fix/*`/`perf/*`/`refactor/*` PRs to `develop`, `release/vX.Y.Z` -> `main` (merge commit) + back-merge to `develop`. Lockstep `VERSION`, `pub fn ferro_ai_studio_version() -> str`, `CHANGELOG.md`, and all 5 `plugin/**/plugin.json` manifests (`.antigravity-plugin`, `.claude-plugin`, `.codex-plugin`, `.cursor-plugin`, `plugin.json`).
- **Single thin CI caller (`.github/workflows/ferro.yml`):** Zero inline `steps:` or `run:`. Delegates strictly to `Helms-AI/ferro-workflows/.github/workflows/ferro-ci-desktop.yml@v1.0.1` (immutable SemVer tag pin, never floating `@v1` in production callers):

```yaml
name: ferro
on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main, develop] }
  workflow_dispatch:
permissions:
  contents: read
  packages: read
jobs:
  ferro:
    uses: Helms-AI/ferro-workflows/.github/workflows/ferro-ci-desktop.yml@v1.0.1
    with:
      ferro-version: "0.2.0"
      plugin-path: plugin
      marketplace: Helms-AI/ferro-marketplace
    secrets: inherit
```

---

## 8. Traceable Architecture Requirements (`ARC-001` – `ARC-032`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `ARC-001` | Pure-Ferro core, zero Electron/React/Node | `ferro-architect governance --json` reports `0` `G001` violations across `src/core/`, `src/app/`, `src/mcp/`. |
| `ARC-002` | 3-binary topology (`ferro-ai-studio`, `ferro-ai-studio-ui`, `ferro-ai-studio-mcp`) | All 3 binaries build independently from pinned `ferro v0.2.0`; `ferro-ai-studio-mcp` invokes daemon strictly over `MCP -> CLI/HTTP/IPC`. |
| `ARC-003` | Strict repository segregation | Zero edits to `Helms-AI/ferro` or sibling repos from Studio PRs; upstream changes go through cross-repo handoffs. |
| `ARC-004` | Zero-vtable traits & strict static typing | `ferro check --json .` passes with 0 errors; zero untyped maps or anonymous public return types. |
| `ARC-005` | Abstraction-driven naming | CI grep finds `0` forbidden pattern-catalog identifiers anywhere in source, filenames, tests, or docs. |
| `ARC-006` | `plugger.lock` compile-time DI across 5 targets | `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, and `wasm32` compile strictly their own target sources with allowlisted `link_flags`. |
| `ARC-007` | Mandatory pre-build SHA-256 governance gate (`G004`) | CI & build scripts fail closed if `ferro-architect governance --json` detects missing/mismatched `sha256` (compensating for `selfhost_plugger.blood`). |
| `ARC-008` | Zero `extern fn` outside `providers/` (`G002`) | `ferro-architect governance --json` reports `0` `G002` violations. |
| `ARC-009` | Zero cross-OS symbol bleed (`G003`) | `ferro-architect governance --json` reports `0` `G003` violations across all provider directories. |
| `ARC-010` | Safe FFI invariants | Every provider shim null-checks `Ptr`, passes NUL-terminated UTF-8, frees on all paths, and returns typed `Result`. |
| `ARC-011` | Canonical `StudioEnvelope` + SHA-256 digest | All command/event/reply/DLQ envelopes carry `schema_version: 1`, 128-bit `CorrelationId`, and verified SHA-256 `digest_hex`. |
| `ARC-012` | 9-stage guarded pipeline + `DeadLetterSink` | Invalid schema, invalid UTF-8, oversized payload, XSS HTML, denied URL, or malformed provider frame fails closed into `DeadLetterSink`. |
| `ARC-013` | `IdempotentReceiver` deduplication | Replaying an identical `idempotency_key` returns the cached sealed reply without re-executing side effects. |
| `ARC-014` | Zero secret leakage | `RedactorChain` scrubs `Bearer `, `sk-`, `ghp_`, and registered secret values before audit, telemetry, DLQ, or UI emission (verified by adversarial leak test). |
| `ARC-015` | Real SQLite WAL + FTS5 `@ferro/event-store@1` | Atomic multi-table commit (event + projection + receipt + outbox) passes crash-recovery & concurrency TCK; zero dependency on 66 LOC `pkg/bsqlite`. |
| `ARC-016` | Real TLS 1.3 + RFC 6455 WebSocket (`@ferro/tls-ws@1`) | Passes loopback + TLS handshake + WS frame/ping/pong/close + SSE streaming TCK; zero reliance on `std/ws.blood`. |
| `ARC-017` | Streaming bidirectional subprocess pipes (`@ferro/stdio-pipe@1`) | Real-time token streaming & interactive `PermissionRequested` round-trip verified with scripted child process (no `/tmp` batch files). |
| `ARC-018` | Native OS secret store FFI (`@ferro/secret-store@1` + `@ferro/secret-provider@1`) | Real Keychain (`macos`), `libsecret` (`linux`), DPAPI (`windows`) bindings pass `run_secret_store_tck` and batch redaction tests. |
| `ARC-019` | Native OS filesystem watcher (`@ferro/fs-watch@1`) | `FSEvents` (`macos`), `inotify` (`linux`), `ReadDirectoryChangesW` (`windows`) pass create/modify/delete TCK with debouncing. |
| `ARC-020` | Native OS IPC (`@ferro/ipc@1`) | `AF_UNIX` (`macos`/`linux`) and Named Pipe (`windows`) pass multi-process FIFO & close-reject TCK. |
| `ARC-021` | Production E2E crypto (`@ferro/e2e-crypto@1`) | Ed25519 sign/verify, X25519 DH, AEAD seal/open, and CSPRNG pass RFC test vectors (no reliance on `pkg/secp256k1` or `pkg/noise`). |
| `ARC-022` | Executable TCK per contract | Every new `@ferro/*@1` contract (14 total) ships with a deterministic `run_<domain>_tck` passing in `ferro test .`. |
| `ARC-023` | Reuse of ecosystem contracts without forks | Consumes `ferro-ui` (`@ferro/genui@1`, `@ferro/theme@1`, `@ferro/renderer@1`), `ferro-acp`, `ferro-harness-detection`, `ferro-js`, `ferro-charts`, and `ferro-memories` cleanly. |
| `ARC-024` | Compiler-pitfall compliance | Exported string constants use `pub fn ...() -> str`; directory scans use `std.sys.Fs.list_dir`; perf assertions gate on `CI`. |
| `ARC-025` | Single thin CI caller & Rulebook sync | `.github/workflows/ferro.yml` passes `workflow-policy-guard.mjs` with `@v1.0.1` pin; `node .rules/sync.mjs --check` exits `0`. |
| `ARC-026` | Mobile companion boundary | iOS SwiftUI & Android Compose clients connect via `@ferro/relay-protocol@1` / WSS JSON-RPC without requiring non-existent `ios-arm64`/`android-arm64` Ferro compiler targets. |
| `ARC-027` | Complete 62-seam pluggable catalog | All 62 typed zero-vtable seams (`25` reused + `14` core/OS + `16` domain/UI + `7` bridge) are declared with `pub fn ..._contract_id() -> str` and zero concrete bypasses. |
| `ARC-028` | Initial providers bound solely via traits | GitHub, Northstar, SQLite WAL+FTS5, Ferro TOML, Local/SSH/Cloud sandboxes, Linear/Jira, 1Password, 11 agent drivers, and V4 Cockpit/Dockable surfaces compile strictly as initial default providers replaceable via `plugger.lock` or `providers.toml`. |
| `ARC-029` | 4-scope `providers.toml` resolution & degradation | Provider selection resolves `Checkout` > `Project` > `Environment` > `Device`, honors declared capability flags, and disables unsupported actions honestly with inline reasons. |
| `ARC-030` | Out-of-process MCP/CLI plugin bridge | External adapters can implement pluggable domain seams without recompiling Binary 1, strictly gated by `GuardChain`, `RedactorChain`, and `DeadLetterSink`. |
| `ARC-031` | Zero-provider & swapped-mock TCK verification | All 30 Studio-authored seams ship deterministic fakes, executable `run_<seam>_tck` suites, and swapped-provider tests proving zero hidden coupling to initial defaults. |
| `ARC-032` | Generic UI, Cockpit, Docking & Windowing | `Projects ⌥⌘4`, `TuiCockpitOverlay`, `DockablePanelContainer`, and `WindowRegistry` consume `@ferro/project-host@1`, `@ferro/roadmap-provider@1`, `@ferro/cockpit-driver@1`, `@ferro/dock-layout@1`, and `@ferro/window-manager@1` generically. |
