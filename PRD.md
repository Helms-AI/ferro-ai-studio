# Ferro AI Studio — Master Product Requirements Document (`PRD.md`)

| Metadata | Value |
| :--- | :--- |
| Product Name | **Ferro AI Studio** (companion reference: **Workshop**) |
| Repository | `Helms-AI/ferro-ai-studio` |
| Parity Baseline | `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` |
| Compiler Target | `Helms-AI/ferro v0.2.0` (self-hosted pure Ferro; zero Electron, zero React, zero Node core) |
| Specification Suite | `10` PRD documents (`docs/prd/00`–`09`) + `docs/prd/swarm-tasks.json` |
| Scope & Coverage | **`6` waves (`Wave 0`–`Wave 5`), `26` packets (`WP-00`–`WP-25`), `387/387` requirement IDs (100%), `62` pluggable zero-vtable seams** |
| Parity Matrix Size | **`68` explicit rows** (`7` apps + `37` packages + `7` native + `4` infra + `9` eval dirs + `3` doc dirs + `oxlint-plugin-t3code`) |

---

## 1. Executive Vision & Product Identity

**Ferro AI Studio** is a local-first, remote-ready, multi-provider AI coding control plane built entirely on the pure-Ferro compiler (`Helms-AI/ferro v0.3.0`), `ferro-plugger` compile-time DI microkernel, standalone `ferro-theme` (`@ferro/theme@2`), and `ferro-ui` 1-file-per-component Atomic Design framework. It recreates the full functional surface of `t3code` — 71-table SQLite WAL+FTS5 event store, 385 transport endpoints, 11 built-in agent drivers + 10 ACP Registry customizations, 9 source control host adapters, Linear/Jira issue trackers, 1Password secrets, durable workflows/webhooks, Ghostty/PTY terminal, audio/speech, SSH/Tailscale remote environments, encrypted relay, and companion mobile apps — while eliminating Electron, Chromium, React, and Node.js from the core runtime.

### Naming Glossary & Clean-Room Boundary
- **Canonical product name:** **Ferro AI Studio** (matching repository `ferro-ai-studio`, env prefix `FERRO_STUDIO_*`, deep link `ferro-studio://`, and Forged-Iron branding). An earlier prompt draft wrote `"Fero AI Studio"`; **Ferro AI Studio** is the single authoritative spelling across all code, UI, docs, and manifests.
- **Companion reference:** **Workshop** (`Helms-AI/workshop`) is referenced only where cross-product compatibility notes apply.
- **MIT + Trademark clean-room boundary:** `t3code`'s MIT license covers source code concepts and behaviors only — **never** T3 Tools, Inc. trademarks, wordmarks, logos, icons, domains, or identifiers. Every user-facing string, bundle identifier, URL scheme, manifest, icon set, and env var uses Ferro AI Studio branding. CI enforces a clean-room branding gate rejecting `T3 Code`, `T3 Connect`, `T3Wordmark`, `t3code://`, `com.t3tools.*`, and `t3-chat-*` remnants.

---

## 2. 3-Binary Ferro Architecture & Ecosystem Reuse

Ferro AI Studio follows the proven **3-binary app blueprint** (`ferro-capture v0.2.0`, `ferro-memories v0.1.0`), pairing a pure-Ferro core (`0` OS FFI, `0` vtables) with isolated OS provider shims wired via `plugger.lock`.

```mermaid
flowchart TD
    subgraph Clients["Client Surfaces"]
        UI["Binary 2: ferro-ai-studio-ui<br/>(macOS SwiftUI / Linux GTK4 / WinUI 3 / TUI)"]
        WEB["Optional Web Shell (wasm32 + host.html)"]
        MOB["Companion Mobile Apps<br/>(iOS SwiftUI 18+ / Android Compose API 24+)"]
        HAR["External AI Harnesses<br/>(Claude Code, Codex, Antigravity, Cursor)"]
    end
    subgraph Edge["Binary 3: MCP & Relay Edge"]
        MCP["ferro-ai-studio-mcp<br/>(stdio JSON-RPC 2.0 / Streamable HTTP /mcp)"]
        RLY["Relay Server / WASM32 Cloudflare Worker<br/>(@ferro/relay-protocol@1)"]
    end
    subgraph Core["Binary 1: ferro-ai-studio (Pure-Ferro Daemon & CLI)"]
        TRN["Transport (HTTP/1.1 + SSE + RFC 6455 WS + IPC)"]
        PIPE["9-Stage Guarded Pipeline<br/>(Schema -> Guard -> Redact -> Idem -> Dispatch -> Audit -> Bus)"]
        CTRL["Control Plane (@ferro/control-plane@1)<br/>60 Commands · 27 Events · EffectWorker"]
        ES["Event Store (@ferro/event-store@1)<br/>SQLite WAL · 71 Tables · 2 FTS5 · 13 Triggers"]
        DOM["Providers · Git/Worktrees · 9 SCM Adapters<br/>Issues · Secrets · Workflows · Webhooks"]
        SHIM["Isolated providers/<os>/ FFI Shims<br/>(PTY, TLS/WS, Pipes, Crypto, Watch, Secret, Audio)"]
    end
    UI -->|"stdio_ndjson / AF_UNIX / WS"| TRN
    WEB -->|"HTTPS / WSS"| TRN
    MOB -->|"E2EE WSS"| RLY
    HAR -->|"stdio MCP"| MCP
    MCP -->|"CLI / AF_UNIX / HTTP /mcp"| TRN
    RLY -->|"Zero-trust E2EE ciphertext"| TRN
    TRN --> PIPE --> CTRL
    CTRL <--> ES
    CTRL --> DOM
    DOM --> SHIM
```

### Ecosystem Reuse & Gap Mitigation Table

| Source Repository / Contract | Reuse Status | Role in Ferro AI Studio | Verified Reality Note & Mitigation |
| :--- | :--- | :--- | :--- |
| `Helms-AI/ferro v0.2.0` | External toolchain | Compiler (`macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, `wasm32`) | `selfhost_plugger.blood` skips `sha256` verification -> CI mandates `ferro-architect verify --json` (`G004`). `std/ws.blood` is workspace diagnostics (NOT WebSockets). Export cross-namespace strings via `pub fn`. Zero `ios-arm64`/`android-arm64` targets -> mobile ships as thin native companion apps. |
| `ferro-plugger v0.2.0` (`@ferro/shell@1`, `@ferro/fs-watch@1`, `@ferro/ipc@1`, `@ferro/llm-transport@1`, `@ferro/secret-store@1`, `@ferro/telemetry@1`, `@ferro/ui-bridge@1`) | Reused (7 core contracts) | 6-tier DI microkernel, 9-stage guarded pipeline, `GuardChain`, `RedactorChain`, `DeadLetterSink`, `RingAuditTap`, `stdio_ndjson` | `fs-watch`, `ipc`, `secret-store` OS adapters are poll/in-memory stubs today -> backed by real `providers/<os>/` FFI (`FSEvents`/`inotify`/`ReadDirectoryChangesW`, `AF_UNIX`/Named Pipes, Keychain/`libsecret`/DPAPI). `llm-transport` shells out to `curl` -> replaced with `@ferro/tls-ws@1` streaming SSE. |
| `ferro-theme v0.1.0` (`@ferro/theme@2`) + `ferro-ui v0.5.0` (`@ferro/renderer@1`, `@ferro/ui-control@1`, `@ferro/genui@1`, `@ferro/icons@1`, `@ferro/state-store@1`, `@ferro/i18n@1`, `@ferro/keymap@1`, `@ferro/motion@1`, `@ferro/sys-controls@1`, `@ferro/template@1`) | Reused (11 core contracts) | Standalone 3-tier theme engine + 1-file-per-component Atomic Design MVU UI (`235` controls + 10 Precision Atoms), 7 WCAG themes, `swiftui-ir`/HTML/TUI renderers, GenUI (A2UI 0.9 & OpenUI 1.0), `UiAuditVisitor` (`A001`–`A009`) | Coordinated from `ferro-ui v0.4.0` baseline via [`docs/HANDOFF-ATOMIC-UI.md`](docs/HANDOFF-ATOMIC-UI.md) and [`docs/DESIGN-ATOMIC-MAP.md`](docs/DESIGN-ATOMIC-MAP.md). Avoid `ferro-designer`'s hyphenated `@ferro/gen-ui@1` alias. |
| `ferro-acp v0.1.0` (`@ferro/acp-transport@1`) | Reused (1 core contract) | ACP JSON-RPC 2.0 codecs, allowlists, TCK | Uses batch `/tmp` `exec_sh` today -> plugged with `@ferro/stdio-pipe@1` streaming bidirectional pipes. |
| `ferro-harness-detection v0.1.0` (`@ferro/harness-discovery@1`) | Reused (1 core contract) | 16-harness catalog & zero-secret existence scanner | Complete pure-Ferro. |
| `ferro-js v0.1.0` (`@ferro/js-runtime@1`) | Reused (1 core contract) | Sandboxed MCP app / formula / reducer runtime (8 MB, 5 ms) | Native `jsc_macos` FFI available. |
| `ferro-charts v0.5.0` (`@ferro/charts@1`) | Reused (1 core contract) | 40+ SVG/TUI/IR usage & telemetry charts (1-file atomic layout on `ferro-theme v0.1.0`) | Peer to `ferro-ui`; zero peer cycle. |
| `ferro-memories v0.1.0` (`@ferro/memories@1`, `@ferro/embedder@1`, `@ferro/synapse-transport@1`) | Reused (3 core contracts) | Cognitive memory routing, Ring 0–3 airlock, hybrid BM25F+graph RRF | Complete pure-Ferro core; Studio supplies real network transport. |
| `ferro-desktop v0.54.0` | External CLI/MCP tool | Optional 32 OS accessibility actions via subprocess boundary | Never statically linked into core. |
| `ferro-designer v0.1.0` | Reference only (7 contracts) | Optional Design System Sync plugin seam | Outside baseline parity scope. |
| `ferro-workflows v1.0.3` & `ferro-rulebook-hub v0.11.1` | Reused CI/Governance | Single `.github/workflows/ferro.yml` thin caller + locked policies | Mandatory pre-merge drift check (`node .rules/sync.mjs --check`). |
| **14 Core/OS Contracts** (`src/core/contracts/`) | Newly authored | `@ferro/control-plane@1`, `@ferro/event-store@1`, `@ferro/agent-provider@1`, `@ferro/source-control@1`, `@ferro/issue-tracker@1`, `@ferro/secret-provider@1`, `@ferro/terminal@1`, `@ferro/audio-speech@1`, `@ferro/remote-transport@1`, `@ferro/relay-protocol@1`, `@ferro/stdio-pipe@1`, `@ferro/git-engine@1`, `@ferro/tls-ws@1`, `@ferro/e2e-crypto@1` | Zero-vtable traits with executable TCKs closing every `ferro/pkg/*` gap (`bsqlite`, `git`, `pty`, `vt`, `tls`, `audio`, `secp256k1`, `noise`). |
| **16 Pluggable Domain/UI Seams + 7 Supporting Bridge Seams** (`PRD 00 §4.3`) | Newly authored & formalized | `@ferro/project-host@1` (default: GitHub), `@ferro/roadmap-provider@1` (default: Northstar), `@ferro/workflow-runtime@1` (default: Ferro TOML), `@ferro/sandbox-runtime@1` (default: Local/SSH/Cloud), `@ferro/auth@1`, `@ferro/browser-preview@1`, `@ferro/device-stream@1`, `@ferro/code-intel@1`, `@ferro/search-index@1`, `@ferro/cockpit-driver@1`, `@ferro/dock-layout@1`, `@ferro/window-manager@1`, `@ferro/notification-sink@1`, `@ferro/eval-runner@1`, `@ferro/updater@1`, `@ferro/audit-guard@1` + 7 bridge seams (`client-sync`, `ws-rpc`, `http-client`, `hotkey-chord`, `resource-monitor`, `window-capture`, `mobile-bridge`) | **`62` total zero-vtable seams** (`25` reused + `14` core + `16` domain/UI + `7` bridge). All GitHub, Northstar, SQLite, Linear/Jira, 1Password, 11 agent drivers, and V4 Cockpit/Dockable surfaces are initial built-in defaults replaceable via `plugger.lock`, 4-scope `providers.toml`, or out-of-process MCP/CLI plugins. |

---

## 3. Complete `t3code` → Ferro AI Studio Parity Matrix (68 Rows)

Grounded at `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360`. Every directory in `apps/` (7), `packages/` (37), `native/` (7), `infra/` (4), `evals/` (9), `docs/` (3), plus `oxlint-plugin-t3code` (1) is accounted for.

Status key: **Full Parity** (1:1 functional parity in pure Ferro), **Ferro-Native Replacement** (reimplemented natively on Ferro primitives replacing Electron/React/Node/TS), **Phased/Companion** (delivered as companion native/external client due to compiler/platform boundary), **Excluded w/ Rationale** (explicitly outside core product scope).

### 3.1 `apps/*` (7 Directories)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `apps/server` | Full Parity | Binary 1 `ferro-ai-studio` (`src/core/{orchestration,transport,auth,git,source_control,issues,secrets,workflows,webhooks,observability,security}/`, `src/mcp/`, `@ferro/control-plane@1`, `@ferro/event-store@1`, `@ferro/tls-ws@1`) | [01](docs/prd/01-core-control-plane-and-orchestration.md), [03](docs/prd/03-git-worktrees-and-source-control.md), [05](docs/prd/05-integrations-issues-secrets-and-workflows.md), [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-09`, `WP-10`, `WP-11`, `WP-14`, `WP-15`, `WP-16`, `WP-19`, `WP-20` |
| `apps/web` | Ferro-Native Replacement | Pure-Ferro MVU UI core (`src/app/ui/`, `@ferro/renderer@1` HTML-CSS/WASM32 web shell + 47 routes, 7 themes) | [06](docs/prd/06-desktop-web-and-tui-ui.md) | `WP-21` |
| `apps/desktop` | Ferro-Native Replacement | Binary 2 `ferro-ai-studio-ui` (`hosts/{macos-swiftui,linux-gtk4-wayland,windows-winui3}/`, `@ferro/shell@1`, `@ferro/sys-controls@1`; zero Electron) | [04](docs/prd/04-terminal-pty-and-native-bridges.md), [06](docs/prd/06-desktop-web-and-tui-ui.md) | `WP-08`, `WP-21`, `WP-22` |
| `apps/mobile` | Phased/Companion | Companion native mobile shells (`hosts/ios-swiftui/`, `hosts/android-compose/` speaking `@ferro/relay-protocol@1`) | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-23` |
| `apps/mobile-nitro` | Phased/Companion | Replaced by native SwiftUI 18+ / Kotlin Compose API 24+ direct FFI bindings (no React Native/Nitro bridge) | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-23` |
| `apps/docs` | Phased/Companion | Static dark-mode user documentation site generated from `docs/user/` (47 guides across 7 categories; zero T3 branding) | [06](docs/prd/06-desktop-web-and-tui-ui.md) | `WP-21`, `WP-25` |
| `apps/marketing` | Phased/Companion | Localized landing, download & legal site across 12 locale modules (`security.txt`, `llms.txt`, `sitemap.xml`, `ferro-studio.json` schema; zero T3 branding) | [06](docs/prd/06-desktop-web-and-tui-ui.md) | `WP-21`, `WP-25` |

### 3.2 `packages/*` (37 Directories)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `packages/audio-cpp` | Ferro-Native Replacement | `src/core/audio/`, `providers/macos/audio_speech_ffi.ferro` (`@ferro/audio-speech@1`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-08` |
| `packages/client-runtime` | Full Parity | `src/core/sync/` (ConnectionSupervisor, snapshot+delta replay, outbox, offline drafts) | [01](docs/prd/01-core-control-plane-and-orchestration.md) | `WP-10` |
| `packages/contracts` | Full Parity | `src/core/contracts/`, `src/core/model/` (29 branded IDs, 14 new `@ferro/*@1` contracts) | [00](docs/prd/00-architecture-and-contracts.md), [01](docs/prd/01-core-control-plane-and-orchestration.md) | `WP-01` |
| `packages/effect-acp` | Ferro-Native Replacement | Reused `@ferro/acp-transport@1` + `@ferro/stdio-pipe@1` streaming transport | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-04`, `WP-12` |
| `packages/effect-codex-app-server` | Ferro-Native Replacement | `src/core/providers/drivers/` Codex app-server streaming adapter over `@ferro/stdio-pipe@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/issue-tracker-jira` | Full Parity | `src/core/issues/` Jira adapter implementing `@ferro/issue-tracker@1` | [05](docs/prd/05-integrations-issues-secrets-and-workflows.md) | `WP-16` |
| `packages/issue-tracker-linear` | Full Parity | `src/core/issues/` Linear adapter implementing `@ferro/issue-tracker@1` | [05](docs/prd/05-integrations-issues-secrets-and-workflows.md) | `WP-16` |
| `packages/provider-acp` | Full Parity | `src/core/providers/drivers/` ACP driver over `@ferro/acp-transport@1` + `@ferro/stdio-pipe@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-acp-registry` | Full Parity | `src/core/providers/drivers/` 10 ACP Registry specialist customizations + `@ferro/harness-discovery@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-copilot` | Full Parity | `src/core/providers/drivers/` Copilot adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-core` | Full Parity | `src/core/providers/core/` canonical event normalization, MCP exposure, lifecycle | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-12` |
| `packages/provider-cursor` | Full Parity | `src/core/providers/drivers/` Cursor adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-fx` | Full Parity | `src/core/providers/drivers/` FX adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-kiro` | Full Parity | `src/core/providers/drivers/` Kiro adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-muse` | Full Parity | `src/core/providers/drivers/` Muse adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-opencode` | Full Parity | `src/core/providers/drivers/` OpenCode v1 & v2 adapters implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-pi` | Full Parity | `src/core/providers/drivers/` Pi adapter implementing `@ferro/agent-provider@1` | [02](docs/prd/02-providers-and-agent-protocols.md) | `WP-13` |
| `packages/provider-testing` | Full Parity | `src/core/providers/testing/` executable 14-scenario `run_agent_provider_tck` + replay fake | [02](docs/prd/02-providers-and-agent-protocols.md), [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-12`, `WP-24` |
| `packages/secret-provider-core` | Full Parity | `src/core/secrets/` resolver & zero-leak redaction pipeline (`@ferro/secret-provider@1`) | [05](docs/prd/05-integrations-issues-secrets-and-workflows.md) | `WP-16` |
| `packages/secret-provider-definitions` | Full Parity | `src/core/secrets/` declarative secret-provider registry schemas | [05](docs/prd/05-integrations-issues-secrets-and-workflows.md) | `WP-16` |
| `packages/secret-provider-onepassword` | Full Parity | `src/core/secrets/` 1Password (`op`) adapter implementing `@ferro/secret-provider@1` | [05](docs/prd/05-integrations-issues-secrets-and-workflows.md) | `WP-16` |
| `packages/shared` | Full Parity | `src/core/model/`, `src/core/pipeline/`, `src/core/crypto/`, `src/core/observability/` (221 subpath utilities mapped to pure Ferro) | [01](docs/prd/01-core-control-plane-and-orchestration.md) | `WP-01`, `WP-05`, `WP-06`, `WP-20` |
| `packages/source-control-azure-devops` | Full Parity | `src/core/source_control/` Azure DevOps adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-bitbucket` | Full Parity | `src/core/source_control/` Bitbucket Cloud adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-bitbucket-data-center` | Full Parity | `src/core/source_control/` Bitbucket Data Center adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-core` | Full Parity | `src/core/source_control/` PR lifecycle, rate-limit, ETag cache, canonical URL router | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-cursor-origin` | Full Parity | `src/core/source_control/` Cursor Origin adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-definitions` | Full Parity | `src/core/source_control/` host catalog metadata & capability descriptors | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-forgejo` | Full Parity | `src/core/source_control/` Forgejo adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-gitcafe` | Full Parity | `src/core/source_control/` GitCafe adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-github` | Full Parity | `src/core/source_control/` GitHub REST/GraphQL/SSE adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-gitlab` | Full Parity | `src/core/source_control/` GitLab adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-tanstack-source` | Full Parity | `src/core/source_control/` TanStack Source REST/SSE adapter (`@ferro/source-control@1`) | [03](docs/prd/03-git-worktrees-and-source-control.md) | `WP-15` |
| `packages/source-control-testing` | Full Parity | `tests/scm_adapters/`, `tests/tck_suite/` executable `@ferro/source-control@1` TCK harness | [03](docs/prd/03-git-worktrees-and-source-control.md), [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-15`, `WP-24` |
| `packages/ssh` | Full Parity | `src/core/remote/` SSH allowlisted subprocess & tunnel transport (`@ferro/remote-transport@1`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-17` |
| `packages/tailscale` | Full Parity | `src/core/remote/` Tailscale Serve & peer discovery (`@ferro/remote-transport@1`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-17` |
| `packages/terminal-ghostty` | Ferro-Native Replacement | `src/core/terminal/`, `providers/{macos,linux,windows}/*pty_ffi.ferro` (`@ferro/terminal@1`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-07` |

### 3.3 `native/*` (7 Directories)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `native/apple-speech` | Ferro-Native Replacement | `providers/macos/audio_speech_ffi.ferro` (`@ferro/audio-speech@1` `AVFoundation`/`Speech`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-08` |
| `native/browser-secret` | Ferro-Native Replacement | `providers/{macos,linux,windows}/{keychain,libsecret,dpapi}_ffi.ferro` (`@ferro/secret-store@1`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-05`, `WP-08` |
| `native/hyprland-snap-shot` | Ferro-Native Replacement | `src/core/native_helpers/` Wayland/Hyprland capture bridge (delegates optionally to `ferro-capture`/`ferro-desktop`) | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-08` |
| `native/kde-snap-shot` | Ferro-Native Replacement | `src/core/native_helpers/` KDE portal capture bridge | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-08` |
| `native/libghostty-vt` | Ferro-Native Replacement | `src/core/terminal/`, `providers/*/pty_ffi.ferro` native VT100/xterm emulator backing `@ferro/terminal@1` | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-07` |
| `native/mac-modifier-pair` | Ferro-Native Replacement | `src/core/native_helpers/` macOS modifier-key double-tap/pair listener | [04](docs/prd/04-terminal-pty-and-native-bridges.md) | `WP-08` |
| `native/resource-monitor` | Ferro-Native Replacement | `src/core/native_helpers/`, `src/core/observability/` CPU/RSS/ELU host telemetry sampler | [04](docs/prd/04-terminal-pty-and-native-bridges.md), [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-08`, `WP-20` |

### 3.4 `infra/*` (4 Directories)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `infra/relay` | Ferro-Native Replacement | `src/relay/`, `providers/wasm32/`, `infra/` (`@ferro/relay-protocol@1` self-hosted + WASM32 edge worker) | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-18` |
| `infra/state-key` | Ferro-Native Replacement | `infra/`, `src/relay/` zero-trust state key rotation & validation (`@ferro/e2e-crypto@1`) | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-18` |
| `infra/status` | Ferro-Native Replacement | `infra/`, `src/relay/` health/readiness status endpoint & monitor | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-18` |
| `infra/task-cache` | Ferro-Native Replacement | `infra/`, `src/relay/` CI/build task-cache service | [07](docs/prd/07-remote-relay-mobile-and-security.md) | `WP-18` |

### 3.5 `evals/*` (9 Directories: 8 Suites + `shared`)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `evals/mcp-tool-use` | Full Parity | `evals/` (`ferro-eval` 415-case MCP tool-use suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/pr-content` | Full Parity | `evals/` (`ferro-eval` PR title/body/guide quality suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/prompt-suggestions` | Full Parity | `evals/` (`ferro-eval` next-prompt suggestion suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/shared` | Full Parity | `evals/` shared harness, majority-vote regression scorer, `--baseline` diff | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/test-signal` | Full Parity | `evals/` (`ferro-eval` test-signal triage suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/thread-search` | Full Parity | `evals/` deterministic `$0` CI gate (100% exact pass, `<= 2.0 s`) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/thread-titles` | Full Parity | `evals/` (`ferro-eval` thread-title generation suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/voice-cleanup` | Full Parity | `evals/` (`ferro-eval` speech transcription cleanup suite) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |
| `evals/workflow-authoring` | Full Parity | `evals/` deterministic 5-fixture workflow-authoring suite | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-24` |

### 3.6 `docs/*` (3 Directories) & `oxlint-plugin-t3code` (1 Directory)

| `t3code` Path | Parity Status | Target Ferro Module / Contract | Domain PRD | Packets |
| :--- | :--- | :--- | :--- | :--- |
| `docs/internals` | Ferro-Native Replacement | `docs/prd/00`–`09` + `docs/release/` pure-Ferro architecture & invariants | [00](docs/prd/00-architecture-and-contracts.md), [09](docs/prd/09-swarm-execution-dag.md) | `WP-00`, `WP-25` |
| `docs/operations` | Ferro-Native Replacement | `docs/release/` runbooks, thin-caller CI, observability & recovery guides | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-00`, `WP-20`, `WP-25` |
| `docs/user` | Phased/Companion | Clean-room user guides shipped alongside `docs/release/` (zero T3 branding) | [06](docs/prd/06-desktop-web-and-tui-ui.md) | `WP-25` |
| `oxlint-plugin-t3code` | Ferro-Native Replacement | `src/core/qa/` static lint & governance runner (`L001`–`L040` + `G001`–`G004`) | [08](docs/prd/08-evals-testing-tck-and-observability.md) | `WP-02` |

---

## 4. Cross-Cutting Non-Functional Requirements & Budgets

### 4.1 Performance, Footprint & Latency Budgets (`08-evals-testing-tck-and-observability.md`)

| Metric | Reference Electron/Node Baseline | Ferro AI Studio Budget | Gate |
| :--- | :--- | :--- | :--- |
| Pure-Ferro core binary (`ferro-studio-core`) | Bundled JS | **`<= 512 KB`** | Post-build size check |
| Daemon binary (`ferro-studio-daemon`) | ~90–150 MB | **`<= 15 MB`** stripped | Release build check |
| Desktop `.app` / installer bundle | ~200–350 MB | **`<= 25 MB`** | Packaging check |
| Cold daemon startup to `/health` ready | ~1.5–4 s | **`<= 250 ms`** (empty DB) / **`<= 1 s`** (10k threads) | Sequential benchmark |
| Cold desktop window interactive paint | ~2.5–6 s | **`<= 500 ms`** local warm FS | Startup probe |
| Idle RSS (daemon + desktop shell, 1 env) | ~450–900 MB | **`<= 90 MB`** (`<= 30 MB` daemon, `<= 60 MB` shell) | Memory probe |
| Cold pure-Ferro core compile time | ~15–45 s | **`<= 2.0 s`** (`ferro build`) | Compile benchmark |
| `thread-search` deterministic eval suite | ~2 s | **`<= 2.0 s`** | CI eval job |
| 60 fps scroll budget (timeline/diff) | 16.6 ms/frame | **`<= 8 ms`** P95 (500-row virtual viewport) | UI perf test |
| Diff/syntax worker highlight latency | — | **`<= 50 ms`** P95 (500-line patch) | Benchmark suite |

### 4.2 Security, Zero-Trust, UI & Quality Gates
- **Zero-Trust Security:** Fail-closed authorization (`17` grantable scopes + default-deny exhaustive RPC map), ES256/P-256 DPoP with `300 s` skew limit and replay markers (no bearer fallback), `60 req/min` webhook rate limit (`429` + `Retry-After: 60`), strict asset CSP sandbox, `RedactorChain` firewall ensuring zero secret/token/`.env` leaks across logs, events, traces, prompts, and CLI JSON.
- **Anti-AI-Slop UI Gate:** Every route (47 routes × 7 themes), modal, GenUI frame, and plugin card must pass `UiAuditVisitor` (`A001`–`A009`) and `run_theme_tck` (WCAG AA `>= 4.5:1` / AAA `>= 7:1`).
- **TDD & TCK Gates:** Strict Red-Green-Refactor with positive + adversarial tests, zero mock-soup (`L031`–`L040`), zero real-time sleeps, executable TCKs for every `@ferro/*@1` contract, and 14-scenario provider adapter harness.
- **Thin-Caller CI & Governance:** Exactly one workflow file `.github/workflows/ferro.yml` pinned to immutable `Helms-AI/ferro-workflows@v1.0.1` (zero inline `steps:`/`run:`). Pre-build gate runs `ferro-architect governance --json` & `verify --json` (`G001`–`G004` SHA-256 lockfile integrity), `node .rules/sync.mjs --check`, clean-room branding grep, and forbidden-term grep.

---

## 5. Complete Specification Document Index

| Document | Lines | Requirements | Scope Summary |
| :--- | :---: | :---: | :--- |
| [docs/prd/00-architecture-and-contracts.md](docs/prd/00-architecture-and-contracts.md) | 1,036 | 32 (`ARC-*`) | 3-binary topology, `plugger.lock` 5-target matrix, 6-tier DI, **62 pluggable zero-vtable seams** (25 reused + 14 core + 16 domain/UI + 7 bridge), 4-scope `providers.toml`, MCP/CLI plugin bridge |
| [docs/prd/01-core-control-plane-and-orchestration.md](docs/prd/01-core-control-plane-and-orchestration.md) | 540 | 48 (`CORE-*`) | 29 IDs, 71 SQLite tables / 2 FTS5 / 13 triggers, 60 commands, 27 events, 385 endpoints, sync engine, auth/RBAC, 68 env vars |
| [docs/prd/02-providers-and-agent-protocols.md](docs/prd/02-providers-and-agent-protocols.md) | 796 | 21 (`PRV-*`) | `@ferro/agent-provider@1`, 11 built-in drivers (OpenCode v1+v2), 10 ACP Registry agents, normalization, 14-scenario TCK |
| [docs/prd/03-git-worktrees-and-source-control.md](docs/prd/03-git-worktrees-and-source-control.md) | 559 | 56 (`SCM-*`) | Git/worktrees, CoW `clonefile(2)` cache, checkpoints/diffs, PR service, 9 SCM host adapters, native GitHub project management (`GitHubProjectService` as initial `@ferro/project-host@1` default) |
| [docs/prd/04-terminal-pty-and-native-bridges.md](docs/prd/04-terminal-pty-and-native-bridges.md) | 704 | 55 (`NAT-*`) | `@ferro/terminal@1` PTY/`libghostty-vt`, `@ferro/audio-speech@1`, desktop helpers, SSH/Tailscale `@ferro/remote-transport@1` |
| [docs/prd/05-integrations-issues-secrets-and-workflows.md](docs/prd/05-integrations-issues-secrets-and-workflows.md) | 433 | 44 (`INT-*`) | Pluggable defaults for `@ferro/issue-tracker@1` (Linear/Jira), `@ferro/secret-provider@1` (1Password + OS vaults), `@ferro/workflow-runtime@1`, `@ferro/roadmap-provider@1`, `@ferro/notification-sink@1` |
| [docs/prd/06-desktop-web-and-tui-ui.md](docs/prd/06-desktop-web-and-tui-ui.md) | 459 | 47 (`UI-*`) | Pure-Ferro MVU UI (47 routes, 13 panels, 24 settings, 7 themes), 1-file-per-component Atomic Design on `ferro-theme v0.1.0` + `ferro-ui v0.5.0`, V3 5-Deck uniform header & nested subtabs, multi-window tear-off, V4 pure-TUI Cockpit & dockable/lockable responsive panels, pluggable UI seams |
| [docs/prd/07-remote-relay-mobile-and-security.md](docs/prd/07-remote-relay-mobile-and-security.md) | 491 | 60 (`REM-*`) | `@ferro/relay-protocol@1`, WASM32 edge worker, infra services, iOS/Android companions, zero-trust E2EE security |
| [docs/prd/08-evals-testing-tck-and-observability.md](docs/prd/08-evals-testing-tck-and-observability.md) | 255 | 24 (`QA-*`) | 8 eval suites, `L001`–`L040` static rules, swapped-provider TCK matrix for all 30 Studio-authored seams, telemetry/OTLP/diagnostics, perf budgets, thin-caller CI & release |
| [docs/prd/09-swarm-execution-dag.md](docs/prd/09-swarm-execution-dag.md) | 1,186 | 387 mapped | Mermaid wave DAG, anti-collision `owned_paths` map, verifier pairing, requirement traceability matrix, packet cards |
| [docs/prd/swarm-tasks.json](docs/prd/swarm-tasks.json) | 1,594 | 387 / 387 | Machine-readable manifest: 6 waves, 26 `WP-*` packets, 14 fields/packet, copy-pasteable worker & verifier briefs |
| [docs/DESIGN-VISION-V3.md](docs/DESIGN-VISION-V3.md) | — | Design spec | V3 uniform `40px` `StudioTitleBar`, 3-level tab/nested-subtab IA, `Projects ⌥⌘4` native GitHub hub, multi-window `WindowRegistry`, `C113`/`C114` controls, 12 screens |
| [docs/DESIGN-VISION-V4.md](docs/DESIGN-VISION-V4.md) | — | Design spec | V4 pure-TUI Cockpit (`Full`/`Mid 60×75`/`Docked`/`Unpinned`/`Minimized`, draggable `"Terminal"` edge-tabs), universal dockable/lockable/responsive panels (`C115`/`C116`), 7 screens |
| [docs/DESIGN-ATOMIC-MAP.md](docs/DESIGN-ATOMIC-MAP.md) | 165 | Atomic spec | 5-layer acyclic map (`ferro-theme v0.1.0` → `ferro-ui v0.5.0` / `ferro-charts v0.5.0` → `src/app/ui/`), 1-file-per-component layout, 10 Precision Atoms, theme parameterization, CI guard |
| [docs/HANDOFF-ATOMIC-UI.md](docs/HANDOFF-ATOMIC-UI.md) | 120 | Handoff | Cross-repo coordination handoff to session `777065e1` (`ferro_atomic_ui_architecture_plan.md`) |

---

## 6. AI Swarm Dispatch Playbook (`Wave 0` → `Wave 5`)

Coordinators execute the build strictly from [docs/prd/swarm-tasks.json](docs/prd/swarm-tasks.json):

1. **Preflight:** Read `docs/prd/swarm-tasks.json`, confirm clean `develop` branch, verify `ferro 0.2.0` and `ferro-architect` are available, and ensure `docs/prd/00`–`09` are unmodified baselines.
2. **Wave Loop (`for wave in 0..5`):**
   - **Select packets:** Filter `packets` where `p.wave == wave`. All `depends_on` packets are already merged into `develop`.
   - **Create isolated worktrees:** For each packet `WP-NN`, create a canonical worktree at `~/.worktrees/ferro-ai-studio/<wp-id>-<slug>` branching `feat/<wp-id>-<slug>` off `develop` (enforced by `ferro-git-safety`; never inside the repo root).
   - **Spawn authors in parallel:** Call `swarm{action:"add", name:"wp-nn-<role>", workspace:"share", brief: p.worker_brief}`. Every packet in the same wave owns strictly disjoint `owned_paths` (`0` exact or prefix collisions).
   - **Pair independent verifiers:** Assign `wave.verifier_count` read-only verifiers (`1` verifier per `2–3.5` authors: W0=1, W1=2, W2=2, W3=2, W4=1, W5=1) using `p.verifier_brief`. Verifiers never edit source files; authors fix every reported defect.
   - **Merge & Wave Exit Gate:** Merge verified PRs into `develop` with merge commits (`--merge`, no squash, no force-push). Run `wave.exit_gate` on `develop` (`ferro check --json .`, `ferro-architect governance --json`, `ferro-architect verify --json`, `ferro test ...`, TCKs, `UiAuditVisitor`, or WASM32 build as specified).
   - **Immediate Post-Merge Cleanup:** Remove every merged worktree (`git worktree remove <path>` + `git worktree prune`) and delete merged local feature branches before launching `Wave N+1`.
3. **Final Release (`Wave 5` Exit):** After `WP-24` (8 eval suites + full TCK matrix + E2E) and `WP-25` (sequential perf budgets + multi-OS artifacts + `SHA256SUMS.txt` + clean-room check) pass on `develop`, cut `release/vX.Y.Z` → merge to `main` → tag `vX.Y.Z` → back-merge `main` → `develop` → prune worktrees.

| Wave | Name | Packets | Authors | Verifiers | Key Exit Gate |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `0` | Bootstrap, Governance & Core Contracts | `WP-00`–`WP-02` | 3 | 1 | `sync.mjs --check`, `ferro check`, contract/gov tests, `workflow-policy-guard.mjs` |
| `1` | Isolated OS Provider Shims & Persistence | `WP-03`–`WP-09` | 7 | 2 | `ferro-architect governance/verify`, Wave 1 TCKs green (`0` `G002`–`G004`) |
| `2` | Control Plane, Providers, Git/SCM & Integrations | `WP-10`–`WP-16` | 7 | 2 | `ferro check`, orchestration/auth/provider/SCM/integration tests + TCKs |
| `3` | Remote Transport, Relay, MCP Edge & Observability | `WP-17`–`WP-20` | 4 | 2 | `ferro build --target wasm32`, remote/relay/MCP/obs tests, `plugin validate --strict` |
| `4` | Pure-Ferro MVU UI, Desktop Hosts & Mobile | `WP-21`–`WP-23` | 3 | 1 | UI/desktop/mobile tests, `UiAuditVisitor` 0 violations (47×7), `run_theme_tck` |
| `5` | Evals, Full TCK Sweep, Budgets & Release | `WP-24`–`WP-25` | 2 | 1 | All 8 evals/TCKs/E2E, perf budgets green, `SHA256SUMS.txt`, 0 legacy strings |
