# PRD 09 — Swarm Execution DAG & Workstream Task Manifest

**Product:** Ferro AI Studio
**Reference Commit (`t3code`):** `37fa649a4332d91a379a3fe9ad9f8edc3600a360`
**Machine-Readable Manifest:** [swarm-tasks.json](file:///Users/ryan/GitHub/helms-ai/ferro-ai-studio/docs/prd/swarm-tasks.json)
**Coverage:** `6` waves (`Wave 0`–`Wave 5`), `26` atomic packets (`WP-00`–`WP-25`), **`360/360` requirement IDs (100%)**

---

## 1. Execution DAG (`Wave 0` → `Wave 5`)

Every dependency strictly satisfies `dep.wave < packet.wave` (acyclic layered execution). Within any wave, every packet owns strictly disjoint `owned_paths` so all authors execute in parallel without merge conflicts.

```mermaid
flowchart TD
    subgraph W0["Wave 0: Bootstrap, Governance & Core Contracts"]
        WP-00["WP-00: Repo Scaffold, Rulebook Hub, GitFlow & Thin..."]
        WP-01["WP-01: Core SPI Contracts, Branded IDs, Envelope &..."]
        WP-02["WP-02: Static Lint Policy, Governance Runner & CI ..."]
    end
    subgraph W1["Wave 1: Isolated OS Provider Shims & Persistence Foundation"]
        WP-03["WP-03: SQLite WAL + FTS5 Event Store Provider (@fe..."]
        WP-04["WP-04: TLS 1.3, RFC 6455 WebSocket & Streaming Sub..."]
        WP-05["WP-05: Native OS Secret Store, Filesystem Watcher,..."]
        WP-06["WP-06: Production E2E Crypto Provider & DPoP Verif..."]
        WP-07["WP-07: Terminal, PTY, libghostty-vt & FFI Safety H..."]
        WP-08["WP-08: Audio/Speech Pipeline & Native Desktop Help..."]
        WP-09["WP-09: 6-Tier Compile-Time DI Wiring & Multi-Targe..."]
    end
    subgraph W2["Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"]
        WP-10["WP-10: Control Plane Engine, 60 Commands, 27 Event..."]
        WP-11["WP-11: Transport API Server (285 WS, 74 HTTP, 25 R..."]
        WP-12["WP-12: Agent Provider Core, Event Normalization, M..."]
        WP-13["WP-13: All 11 Built-In Agent Drivers & 10 ACP Regi..."]
        WP-14["WP-14: Git Engine, Worktrees, CoW Cache, Checkpoin..."]
        WP-15["WP-15: Pull Request Service & All 9 Source Control..."]
        WP-16["WP-16: Issue Trackers (Linear/Jira), Secret Resolv..."]
    end
    subgraph W3["Wave 3: Remote Transport, Relay, MCP Edge & Observability"]
        WP-17["WP-17: SSH & Tailscale Remote Transport (@ferro/re..."]
        WP-18["WP-18: Relay Server, WASM32 Edge Worker & Supporti..."]
        WP-19["WP-19: Binary 3 MCP Adapter, Universal Plugin Mani..."]
        WP-20["WP-20: Telemetry, Trace/Stall Monitor, Health & Di..."]
    end
    subgraph W4["Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions"]
        WP-21["WP-21: Pure-Ferro MVU UI Core (47 Routes, 13 Panel..."]
        WP-22["WP-22: Native Desktop Hosts (macOS SwiftUI, Linux ..."]
        WP-23["WP-23: Companion Native Mobile Apps (iOS SwiftUI 1..."]
    end
    subgraph W5["Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness"]
        WP-24["WP-24: All 8 Eval Suites, Full @ferro/* TCK Matrix..."]
        WP-25["WP-25: Final Performance Budgets, Multi-OS Release..."]
    end

    WP-00 --> WP-03
    WP-01 --> WP-03
    WP-00 --> WP-04
    WP-01 --> WP-04
    WP-00 --> WP-05
    WP-01 --> WP-05
    WP-00 --> WP-06
    WP-01 --> WP-06
    WP-00 --> WP-07
    WP-01 --> WP-07
    WP-00 --> WP-08
    WP-01 --> WP-08
    WP-00 --> WP-09
    WP-01 --> WP-09
    WP-02 --> WP-09
    WP-03 --> WP-10
    WP-09 --> WP-10
    WP-03 --> WP-11
    WP-04 --> WP-11
    WP-05 --> WP-11
    WP-06 --> WP-11
    WP-09 --> WP-11
    WP-04 --> WP-12
    WP-05 --> WP-12
    WP-09 --> WP-12
    WP-04 --> WP-13
    WP-09 --> WP-13
    WP-03 --> WP-14
    WP-05 --> WP-14
    WP-09 --> WP-14
    WP-04 --> WP-15
    WP-05 --> WP-15
    WP-09 --> WP-15
    WP-03 --> WP-16
    WP-04 --> WP-16
    WP-05 --> WP-16
    WP-09 --> WP-16
    WP-04 --> WP-17
    WP-05 --> WP-17
    WP-11 --> WP-17
    WP-06 --> WP-18
    WP-10 --> WP-18
    WP-11 --> WP-18
    WP-10 --> WP-19
    WP-11 --> WP-19
    WP-12 --> WP-19
    WP-16 --> WP-19
    WP-10 --> WP-20
    WP-11 --> WP-20
    WP-10 --> WP-21
    WP-11 --> WP-21
    WP-12 --> WP-21
    WP-14 --> WP-21
    WP-15 --> WP-21
    WP-16 --> WP-21
    WP-20 --> WP-21
    WP-07 --> WP-22
    WP-08 --> WP-22
    WP-11 --> WP-22
    WP-17 --> WP-22
    WP-19 --> WP-22
    WP-07 --> WP-23
    WP-08 --> WP-23
    WP-11 --> WP-23
    WP-18 --> WP-23
    WP-19 --> WP-23
    WP-21 --> WP-24
    WP-22 --> WP-24
    WP-23 --> WP-24
    WP-21 --> WP-25
    WP-22 --> WP-25
    WP-23 --> WP-25
```

---

## 2. Wave Execution Plan, Verifier Pairing & Worktree Protocol

### 2.1 Wave Cadence & Exit Gates

| Wave | Name | Packets | Authors | Verifiers | Ratio | Exit Gate |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| `0` | Bootstrap, Governance & Core Contracts | `WP-00`, `WP-01`, `WP-02` | 3 | 1 | 3.0:1 | `node .rules/sync.mjs --check && ferro check --json . && ferro test tests/contracts tests/governance && node scripts/workflow-policy-guard.mjs (0 violations, 0 G001-G004 violations)` |
| `1` | Isolated OS Provider Shims & Persistence Foundation | `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-07`, `WP-08`, `WP-09` | 7 | 2 | 3.5:1 | `ferro-architect governance --json && ferro-architect verify --json && ferro test tests/event_store tests/net_pipes tests/os_seams tests/crypto tests/terminal_audio tests/di (all TCKs green, 0 G002/G003/G004 violations)` |
| `2` | Control Plane, Agent Providers, Git/SCM & Integrations | `WP-10`, `WP-11`, `WP-12`, `WP-13`, `WP-14`, `WP-15`, `WP-16` | 7 | 2 | 3.5:1 | `ferro check --json . && ferro test tests/orchestration tests/transport_auth tests/providers_core tests/providers_drivers tests/scm tests/integrations (zero mock-soup, all provider & SCM TCKs green)` |
| `3` | Remote Transport, Relay, MCP Edge & Observability | `WP-17`, `WP-18`, `WP-19`, `WP-20` | 4 | 2 | 2.0:1 | `ferro check --json . && ferro build --target wasm32 providers/wasm32/relay_worker.ferro && ferro test tests/remote tests/relay tests/mcp_security tests/observability && claude plugin validate --strict plugin/` |
| `4` | Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions | `WP-21`, `WP-22`, `WP-23` | 3 | 1 | 3.0:1 | `ferro test tests/ui_core tests/desktop_hosts tests/mobile_contracts && UiAuditVisitor 0 violations across all 47 routes x 7 themes && run_theme_tck AA/AAA green` |
| `5` | Evals, Full TCK Sweep, Performance Budgets & Release Readiness | `WP-24`, `WP-25` | 2 | 1 | 2.0:1 | `ferro test tests/tck_suite tests/e2e && eval runner 100% deterministic gates && perf budgets green && SHA256SUMS.txt verified && 0 legacy/forbidden strings` |

### 2.2 Worktree Isolation & Merge Cadence

1. **Canonical worktree path:** Every author spawns an isolated worktree via `wt_create` exclusively under `~/.worktrees/ferro-ai-studio/<wp-id>-<slug>` (enforced by `ferro-git-safety` policy; never inside the repository root or sibling directories).
2. **Branching:** Each packet branches `feat/<wp-id>-<slug>` from `develop`. Authors edit strictly inside their `owned_paths` and commit with Conventional Commits (`feat:`, `fix:`, `test:`, `perf:`).
3. **Red-Green-Refactor TDD:** Authors write failing positive + adversarial tests first, implement minimal pure-Ferro code (zero vtables, zero untyped maps, `pub fn` for cross-namespace string constants, zero pattern-catalog names), verify locally, and tag their assigned wave verifier (`@verifier-<wave>`).
4. **Independent verification:** Verifiers never author code. Each wave verifier inspects 2–3.5 packets against diff boundaries, test results, `ferro-architect governance --json` (`G001`–`G004`), secret-leak checks, and forbidden-term scans.
5. **Wave barrier merge & cleanup:** Coordinator merges verified PRs into `develop` using merge commits (no squash, no force-push), runs the wave exit gate on `develop`, immediately removes merged worktrees (`git worktree remove` + `git worktree prune`) and local branches, and only then dispatches `Wave N+1`.
6. **Single-source manifest:** Spawn every worker directly using its `worker_brief` and every verifier using its `verifier_brief` from [swarm-tasks.json](file:///Users/ryan/GitHub/helms-ai/ferro-ai-studio/docs/prd/swarm-tasks.json).

---

## 3. Complete Packet Reference Table (`WP-00` – `WP-25`)

| ID | Wave | Title | Role | Depends On | Reqs | Owned Paths |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| `WP-00` | `0` | Repo Scaffold, Rulebook Hub, GitFlow & Thin-Caller CI | `release-infra-engineer` | — | 9 | `VERSION`, `CHANGELOG.md`, `workspace.ferro`, `plugger.lock.example`, `.github/workflows/ferro.yml`, `.rules/` |
| `WP-01` | `0` | Core SPI Contracts, Branded IDs, Envelope & 9-Stage Guarded Pipeline | `core-architect` | — | 11 | `src/core/contracts/`, `src/core/model/`, `src/core/pipeline/`, `tests/contracts/` |
| `WP-02` | `0` | Static Lint Policy, Governance Runner & CI Perf Harness Skeleton | `qa-governance-engineer` | — | 10 | `src/core/qa/`, `tests/governance/`, `bench/` |
| `WP-03` | `1` | SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1) | `sqlite-engineer` | `WP-00`, `WP-01` | 9 | `providers/common/sqlite/`, `providers/macos/sqlite_ffi.ferro`, `providers/linux/sqlite_ffi.ferro`, `providers/windows/sqlite_ffi.ferro`, `tests/event_store/` |
| `WP-04` | `1` | TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes | `systems-net-engineer` | `WP-00`, `WP-01` | 5 | `providers/macos/tls_ws_ffi.ferro`, `providers/macos/stdio_pipe_ffi.ferro`, `providers/linux/tls_ws_ffi.ferro`, `providers/linux/stdio_pipe_ffi.ferro`, `providers/windows/tls_ws_ffi.ferro`, `providers/windows/stdio_pipe_ffi.ferro`, `tests/net_pipes/` |
| `WP-05` | `1` | Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS | `os-integration-engineer` | `WP-00`, `WP-01` | 8 | `providers/macos/keychain_ffi.ferro`, `providers/macos/fsevents_ffi.ferro`, `providers/macos/unix_ipc_ffi.ferro`, `providers/linux/libsecret_ffi.ferro`, `providers/linux/inotify_ffi.ferro`, `providers/linux/unix_ipc_ffi.ferro`, `providers/windows/dpapi_ffi.ferro`, `providers/windows/readdirc_ffi.ferro`, `providers/windows/named_pipe_ffi.ferro`, `tests/os_seams/` |
| `WP-06` | `1` | Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1) | `crypto-security-engineer` | `WP-00`, `WP-01` | 6 | `providers/macos/crypto_ffi.ferro`, `providers/linux/crypto_ffi.ferro`, `providers/windows/cng_crypto_ffi.ferro`, `src/core/crypto/`, `tests/crypto/` |
| `WP-07` | `1` | Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1) | `terminal-systems-engineer` | `WP-00`, `WP-01` | 23 | `providers/macos/pty_ffi.ferro`, `providers/linux/pty_ffi.ferro`, `providers/windows/conpty_ffi.ferro`, `src/core/terminal/`, `tests/terminal/` |
| `WP-08` | `1` | Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1) | `media-native-engineer` | `WP-00`, `WP-01` | 22 | `providers/macos/audio_speech_ffi.ferro`, `src/core/audio/`, `src/core/native_helpers/`, `tests/audio_native/` |
| `WP-09` | `1` | 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix | `di-build-engineer` | `WP-00`, `WP-01`, `WP-02` | 5 | `providers/common/contracts_bind.ferro`, `src/core/di/`, `tests/di/` |
| `WP-10` | `2` | Control Plane Engine, 60 Commands, 27 Events & EffectWorker | `orchestration-engineer` | `WP-03`, `WP-09` | 8 | `src/core/orchestration/`, `src/core/sync/`, `tests/orchestration/` |
| `WP-11` | `2` | Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI | `api-auth-engineer` | `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-09` | 17 | `src/core/transport/`, `src/core/auth/`, `src/app/cli/`, `tests/transport_auth/` |
| `WP-12` | `2` | Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK | `provider-platform-engineer` | `WP-04`, `WP-05`, `WP-09` | 12 | `src/core/providers/core/`, `src/core/providers/testing/`, `tests/providers_core/` |
| `WP-13` | `2` | All 11 Built-In Agent Drivers & 10 ACP Registry Customizations | `agent-adapters-engineer` | `WP-04`, `WP-09` | 7 | `src/core/providers/drivers/`, `tests/providers_drivers/` |
| `WP-14` | `2` | Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs | `git-worktree-engineer` | `WP-03`, `WP-05`, `WP-09` | 28 | `src/core/git/`, `src/core/review/`, `providers/macos/clonefile_ffi.ferro`, `tests/git_review/` |
| `WP-15` | `2` | Pull Request Service & All 9 Source Control Host Adapters | `scm-adapters-engineer` | `WP-04`, `WP-05`, `WP-09` | 20 | `src/core/source_control/`, `tests/scm_adapters/` |
| `WP-16` | `2` | Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks | `integrations-engineer` | `WP-03`, `WP-04`, `WP-05`, `WP-09` | 42 | `src/core/issues/`, `src/core/secrets/`, `src/core/workflows/`, `src/core/webhooks/`, `tests/integrations/` |
| `WP-17` | `3` | SSH & Tailscale Remote Transport (@ferro/remote-transport@1) | `remote-transport-engineer` | `WP-04`, `WP-05`, `WP-11` | 10 | `src/core/remote/`, `tests/remote/` |
| `WP-18` | `3` | Relay Server, WASM32 Edge Worker & Supporting Infra Services | `relay-infra-engineer` | `WP-06`, `WP-10`, `WP-11` | 28 | `src/relay/`, `providers/wasm32/`, `infra/`, `tests/relay/` |
| `WP-19` | `3` | Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security | `mcp-security-engineer` | `WP-10`, `WP-11`, `WP-12`, `WP-16` | 12 | `src/mcp/`, `plugin/`, `src/core/security/`, `tests/mcp_security/` |
| `WP-20` | `3` | Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle | `observability-engineer` | `WP-10`, `WP-11` | 7 | `src/core/observability/`, `tests/observability/` |
| `WP-21` | `4` | Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes) | `ui-architect` | `WP-10`, `WP-11`, `WP-12`, `WP-14`, `WP-15`, `WP-16`, `WP-20` | 30 | `src/app/ui/`, `tests/ui_core/` |
| `WP-22` | `4` | Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3) | `desktop-host-engineer` | `WP-07`, `WP-08`, `WP-11`, `WP-17`, `WP-19` | 5 | `hosts/macos-swiftui/`, `hosts/linux-gtk4-wayland/`, `hosts/windows-winui3/`, `providers/macos/shell_swiftui.ferro`, `providers/linux/shell_gtk4_wayland.ferro`, `providers/windows/shell_winui3.ferro`, `tests/desktop_hosts/` |
| `WP-23` | `4` | Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+) | `mobile-companion-engineer` | `WP-07`, `WP-08`, `WP-11`, `WP-18`, `WP-19` | 18 | `hosts/ios-swiftui/`, `hosts/android-compose/`, `tests/mobile_contracts/` |
| `WP-24` | `5` | All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite | `eval-tck-engineer` | `WP-21`, `WP-22`, `WP-23` | 6 | `evals/`, `tests/tck_suite/`, `tests/e2e/` |
| `WP-25` | `5` | Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off | `release-perf-engineer` | `WP-21`, `WP-22`, `WP-23` | 2 | `dist/`, `bench/final/`, `docs/release/` |

---

## 4. Anti-Collision Path Ownership Map (Disjoint Per Wave)

Verified programmatically: **0 exact collisions** and **0 parent/child prefix overlaps** within every wave `0`–`5`.

### Wave 0: Bootstrap, Governance & Core Contracts

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-00` | `VERSION`, `CHANGELOG.md`, `workspace.ferro`, `plugger.lock.example`, `.github/workflows/ferro.yml`, `.rules/` |
| `WP-01` | `src/core/contracts/`, `src/core/model/`, `src/core/pipeline/`, `tests/contracts/` |
| `WP-02` | `src/core/qa/`, `tests/governance/`, `bench/` |

### Wave 1: Isolated OS Provider Shims & Persistence Foundation

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-03` | `providers/common/sqlite/`, `providers/macos/sqlite_ffi.ferro`, `providers/linux/sqlite_ffi.ferro`, `providers/windows/sqlite_ffi.ferro`, `tests/event_store/` |
| `WP-04` | `providers/macos/tls_ws_ffi.ferro`, `providers/macos/stdio_pipe_ffi.ferro`, `providers/linux/tls_ws_ffi.ferro`, `providers/linux/stdio_pipe_ffi.ferro`, `providers/windows/tls_ws_ffi.ferro`, `providers/windows/stdio_pipe_ffi.ferro`, `tests/net_pipes/` |
| `WP-05` | `providers/macos/keychain_ffi.ferro`, `providers/macos/fsevents_ffi.ferro`, `providers/macos/unix_ipc_ffi.ferro`, `providers/linux/libsecret_ffi.ferro`, `providers/linux/inotify_ffi.ferro`, `providers/linux/unix_ipc_ffi.ferro`, `providers/windows/dpapi_ffi.ferro`, `providers/windows/readdirc_ffi.ferro`, `providers/windows/named_pipe_ffi.ferro`, `tests/os_seams/` |
| `WP-06` | `providers/macos/crypto_ffi.ferro`, `providers/linux/crypto_ffi.ferro`, `providers/windows/cng_crypto_ffi.ferro`, `src/core/crypto/`, `tests/crypto/` |
| `WP-07` | `providers/macos/pty_ffi.ferro`, `providers/linux/pty_ffi.ferro`, `providers/windows/conpty_ffi.ferro`, `src/core/terminal/`, `tests/terminal/` |
| `WP-08` | `providers/macos/audio_speech_ffi.ferro`, `src/core/audio/`, `src/core/native_helpers/`, `tests/audio_native/` |
| `WP-09` | `providers/common/contracts_bind.ferro`, `src/core/di/`, `tests/di/` |

### Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-10` | `src/core/orchestration/`, `src/core/sync/`, `tests/orchestration/` |
| `WP-11` | `src/core/transport/`, `src/core/auth/`, `src/app/cli/`, `tests/transport_auth/` |
| `WP-12` | `src/core/providers/core/`, `src/core/providers/testing/`, `tests/providers_core/` |
| `WP-13` | `src/core/providers/drivers/`, `tests/providers_drivers/` |
| `WP-14` | `src/core/git/`, `src/core/review/`, `providers/macos/clonefile_ffi.ferro`, `tests/git_review/` |
| `WP-15` | `src/core/source_control/`, `tests/scm_adapters/` |
| `WP-16` | `src/core/issues/`, `src/core/secrets/`, `src/core/workflows/`, `src/core/webhooks/`, `tests/integrations/` |

### Wave 3: Remote Transport, Relay, MCP Edge & Observability

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-17` | `src/core/remote/`, `tests/remote/` |
| `WP-18` | `src/relay/`, `providers/wasm32/`, `infra/`, `tests/relay/` |
| `WP-19` | `src/mcp/`, `plugin/`, `src/core/security/`, `tests/mcp_security/` |
| `WP-20` | `src/core/observability/`, `tests/observability/` |

### Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-21` | `src/app/ui/`, `tests/ui_core/` |
| `WP-22` | `hosts/macos-swiftui/`, `hosts/linux-gtk4-wayland/`, `hosts/windows-winui3/`, `providers/macos/shell_swiftui.ferro`, `providers/linux/shell_gtk4_wayland.ferro`, `providers/windows/shell_winui3.ferro`, `tests/desktop_hosts/` |
| `WP-23` | `hosts/ios-swiftui/`, `hosts/android-compose/`, `tests/mobile_contracts/` |

### Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness

| Packet | Disjoint `owned_paths` |
| :--- | :--- |
| `WP-24` | `evals/`, `tests/tck_suite/`, `tests/e2e/` |
| `WP-25` | `dist/`, `bench/final/`, `docs/release/` |

---

## 5. Requirement Traceability Matrix (100% Coverage Across All 9 Series)

| Series | Source PRD | Expected | Covered | Pct | Assigned Packets |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `ARC-*` | `docs/prd/00-architecture-and-contracts.md` | 26 | 26 | 100% | `WP-00`, `WP-01`, `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-09`, `WP-19`, `WP-23` |
| `CORE-*` | `docs/prd/01-core-control-plane-and-orchestration.md` | 48 | 48 | 100% | `WP-00`, `WP-01`, `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-09`, `WP-10`, `WP-11`, `WP-20`, `WP-25` |
| `PRV-*` | `docs/prd/02-providers-and-agent-protocols.md` | 21 | 21 | 100% | `WP-04`, `WP-12`, `WP-13` |
| `SCM-*` | `docs/prd/03-git-worktrees-and-source-control.md` | 48 | 48 | 100% | `WP-14`, `WP-15` |
| `NAT-*` | `docs/prd/04-terminal-pty-and-native-bridges.md` | 55 | 55 | 100% | `WP-07`, `WP-08`, `WP-17` |
| `INT-*` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | 44 | 44 | 100% | `WP-05`, `WP-16` |
| `UI-*` | `docs/prd/06-desktop-web-and-tui-ui.md` | 34 | 34 | 100% | `WP-21`, `WP-22` |
| `REM-*` | `docs/prd/07-remote-relay-mobile-and-security.md` | 60 | 60 | 100% | `WP-06`, `WP-18`, `WP-19`, `WP-23` |
| `QA-*` | `docs/prd/08-evals-testing-tck-and-observability.md` | 24 | 24 | 100% | `WP-00`, `WP-02`, `WP-20`, `WP-21`, `WP-24`, `WP-25` |
| **Total** | `00`–`08` | **360** | **360** | **100%** | **26 packets** |

### Full Requirement-to-Packet Index

| Requirement ID | Source PRD | Packet | Wave |
| :--- | :--- | :--- | :---: |
| `ARC-001` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-002` | `docs/prd/00-architecture-and-contracts.md` | `WP-19` | `3` |
| `ARC-003` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-004` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-005` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-006` | `docs/prd/00-architecture-and-contracts.md` | `WP-09` | `1` |
| `ARC-007` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-008` | `docs/prd/00-architecture-and-contracts.md` | `WP-09` | `1` |
| `ARC-009` | `docs/prd/00-architecture-and-contracts.md` | `WP-09` | `1` |
| `ARC-010` | `docs/prd/00-architecture-and-contracts.md` | `WP-09` | `1` |
| `ARC-011` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-012` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-013` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-014` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-015` | `docs/prd/00-architecture-and-contracts.md` | `WP-03` | `1` |
| `ARC-016` | `docs/prd/00-architecture-and-contracts.md` | `WP-04` | `1` |
| `ARC-017` | `docs/prd/00-architecture-and-contracts.md` | `WP-04` | `1` |
| `ARC-018` | `docs/prd/00-architecture-and-contracts.md` | `WP-05` | `1` |
| `ARC-019` | `docs/prd/00-architecture-and-contracts.md` | `WP-05` | `1` |
| `ARC-020` | `docs/prd/00-architecture-and-contracts.md` | `WP-05` | `1` |
| `ARC-021` | `docs/prd/00-architecture-and-contracts.md` | `WP-06` | `1` |
| `ARC-022` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-023` | `docs/prd/00-architecture-and-contracts.md` | `WP-01` | `0` |
| `ARC-024` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-025` | `docs/prd/00-architecture-and-contracts.md` | `WP-00` | `0` |
| `ARC-026` | `docs/prd/00-architecture-and-contracts.md` | `WP-23` | `4` |
| `CORE-001` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-01` | `0` |
| `CORE-002` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-01` | `0` |
| `CORE-003` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-01` | `0` |
| `CORE-004` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-01` | `0` |
| `CORE-005` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-006` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-007` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-008` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-009` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-010` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-011` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-012` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-013` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-014` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-015` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-016` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-04` | `1` |
| `CORE-017` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-018` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-019` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-020` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-021` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-022` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-023` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-024` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-025` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-026` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-027` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-028` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-029` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-030` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-06` | `1` |
| `CORE-031` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-032` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-033` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-034` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-035` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-036` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-20` | `3` |
| `CORE-037` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-20` | `3` |
| `CORE-038` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-20` | `3` |
| `CORE-039` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-05` | `1` |
| `CORE-040` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-05` | `1` |
| `CORE-041` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-05` | `1` |
| `CORE-042` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-09` | `1` |
| `CORE-043` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-044` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-03` | `1` |
| `CORE-045` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-10` | `2` |
| `CORE-046` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-25` | `5` |
| `CORE-047` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-11` | `2` |
| `CORE-048` | `docs/prd/01-core-control-plane-and-orchestration.md` | `WP-00` | `0` |
| `INT-001` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-002` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-003` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-004` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-005` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-006` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-007` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-008` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-009` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-010` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-011` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-012` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-013` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-014` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-015` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-016` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-017` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-05` | `1` |
| `INT-018` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-05` | `1` |
| `INT-019` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-020` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-021` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-022` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-023` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-024` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-025` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-026` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-027` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-028` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-029` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-030` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-031` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-032` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-033` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-034` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-035` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-036` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-037` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-038` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-039` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-040` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-041` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-042` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-043` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `INT-044` | `docs/prd/05-integrations-issues-secrets-and-workflows.md` | `WP-16` | `2` |
| `NAT-001` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-002` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-003` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-004` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-005` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-006` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-007` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-008` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-009` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-010` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-011` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-012` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-013` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-014` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-015` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-016` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-017` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-018` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-019` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-020` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-021` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-022` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-023` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-024` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-025` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-026` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-027` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-028` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-029` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-030` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-031` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-032` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-033` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-034` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-035` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-036` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-037` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-038` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-17` | `3` |
| `NAT-039` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-040` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-041` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-042` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-043` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-044` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-045` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-046` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-047` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-048` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-08` | `1` |
| `NAT-049` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-050` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-051` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-052` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-053` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-054` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `NAT-055` | `docs/prd/04-terminal-pty-and-native-bridges.md` | `WP-07` | `1` |
| `PRV-001` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-002` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-003` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-04` | `1` |
| `PRV-004` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-04` | `1` |
| `PRV-005` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-006` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-007` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-008` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-009` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-010` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-011` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-012` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-013` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-13` | `2` |
| `PRV-014` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-015` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-016` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-017` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-018` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-019` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-020` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `PRV-021` | `docs/prd/02-providers-and-agent-protocols.md` | `WP-12` | `2` |
| `QA-001` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-002` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-003` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-004` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-005` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-006` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-007` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-24` | `5` |
| `QA-008` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-009` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-010` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-011` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-012` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-013` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-014` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-015` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-21` | `4` |
| `QA-016` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-20` | `3` |
| `QA-017` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-20` | `3` |
| `QA-018` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-20` | `3` |
| `QA-019` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-20` | `3` |
| `QA-020` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-25` | `5` |
| `QA-021` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `QA-022` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-00` | `0` |
| `QA-023` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-00` | `0` |
| `QA-024` | `docs/prd/08-evals-testing-tck-and-observability.md` | `WP-02` | `0` |
| `REM-001` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-06` | `1` |
| `REM-002` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-06` | `1` |
| `REM-003` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-06` | `1` |
| `REM-004` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-06` | `1` |
| `REM-005` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-006` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-007` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-008` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-009` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-010` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-011` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-012` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-013` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-014` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-015` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-016` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-017` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-018` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-019` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-020` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-021` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-022` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-023` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-024` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-025` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-026` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-027` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-028` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-029` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-030` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-031` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-032` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-18` | `3` |
| `REM-033` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-034` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-035` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-036` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-037` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-038` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-039` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-040` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-041` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-042` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-043` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-044` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-045` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-046` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-047` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-048` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-049` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-23` | `4` |
| `REM-050` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-051` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-052` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-053` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-054` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-055` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-056` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-057` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-058` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-059` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `REM-060` | `docs/prd/07-remote-relay-mobile-and-security.md` | `WP-19` | `3` |
| `SCM-001` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-002` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-003` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-004` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-005` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-006` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-007` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-008` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-009` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-010` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-011` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-012` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-013` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-014` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-015` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-016` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-017` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-018` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-019` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-020` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-021` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-022` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-023` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-024` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-025` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-026` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-027` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-028` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-14` | `2` |
| `SCM-029` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-030` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-031` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-032` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-033` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-034` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-035` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-036` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-037` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-038` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-039` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-040` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-041` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-042` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-043` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-044` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-045` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-046` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-047` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `SCM-048` | `docs/prd/03-git-worktrees-and-source-control.md` | `WP-15` | `2` |
| `UI-001` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-002` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-003` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-004` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-005` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-006` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-007` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-008` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-009` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-010` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-011` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-012` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-013` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-014` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-015` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-016` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-017` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-018` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-019` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-020` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-021` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-022` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-023` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-024` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-025` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-026` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-027` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-028` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |
| `UI-029` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-22` | `4` |
| `UI-030` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-22` | `4` |
| `UI-031` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-22` | `4` |
| `UI-032` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-22` | `4` |
| `UI-033` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-22` | `4` |
| `UI-034` | `docs/prd/06-desktop-web-and-tui-ui.md` | `WP-21` | `4` |

---

## 6. Detailed Workstream Packet Cards (`1:1` With `swarm-tasks.json`)

### `WP-00` — Repo Scaffold, Rulebook Hub, GitFlow & Thin-Caller CI (Wave 0)

- **Role:** `release-infra-engineer`
- **Depends On:** None (Wave 0 root)
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `VERSION`, `CHANGELOG.md`, `workspace.ferro`, `plugger.lock.example`, `.github/workflows/ferro.yml`, `.rules/`
- **Contract Inputs:** `Helms-AI/ferro-workflows@v1.0.1`, `Helms-AI/ferro-rulebook-hub (base,app,plugger,ui)`
- **Requirements (9):** `ARC-001`, `ARC-003`, `ARC-005`, `ARC-007`, `ARC-024`, `ARC-025`, `CORE-048`, `QA-022`, `QA-023`
- **Deliverables:**
  - VERSION (0.1.0), CHANGELOG.md, workspace.ferro, and plugger.lock.example covering 5 targets
  - Single thin-caller .github/workflows/ferro.yml pinned to Helms-AI/ferro-workflows/.github/workflows/ferro-ci-desktop.yml@v1.0.1
  - Rulebook hub subscription (.rules/) with base, app, plugger, and ui packs + locked policies
  - GitFlow branch rules documentation and canonical ~/.worktrees/ferro-ai-studio/ conventions
- **Acceptance Criteria:**
  - Exactly one workflow file exists under .github/workflows/ with zero inline steps or run blocks
  - node .rules/sync.mjs --check exits 0
  - Zero forbidden pattern-catalog words and zero legacy product names in scaffold files
  - plugger.lock.example specifies schema_version 1 across all 5 canonical targets
- **Verification Commands:**
  - `node .rules/sync.mjs --check`
  - `node /Users/ryan/GitHub/helms-ai/ferro-workflows/scripts/workflow-policy-guard.mjs --dir .github/workflows --profile desktop --json`

### `WP-01` — Core SPI Contracts, Branded IDs, Envelope & 9-Stage Guarded Pipeline (Wave 0)

- **Role:** `core-architect`
- **Depends On:** None (Wave 0 root)
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`
- **Owned Paths:** `src/core/contracts/`, `src/core/model/`, `src/core/pipeline/`, `tests/contracts/`
- **Contract Inputs:** `@ferro/shell@1`, `@ferro/ui-bridge@1`, `@ferro/theme@1`, `@ferro/renderer@1`, `@ferro/genui@1`, `@ferro/acp-transport@1`, `@ferro/harness-discovery@1`, `@ferro/js-runtime@1`, `@ferro/charts@1`, `@ferro/memories@1`
- **Requirements (11):** `ARC-004`, `ARC-011`, `ARC-012`, `ARC-013`, `ARC-014`, `ARC-022`, `ARC-023`, `CORE-001`, `CORE-002`, `CORE-003`, `CORE-004`
- **Deliverables:**
  - All 14 new zero-vtable @ferro/*@1 contract modules under src/core/contracts/ with pub fn contract_id() -> str
  - 29 distinct branded entity ID newtype structs under src/core/model/
  - StudioEnvelope with FIPS 180-4 SHA-256 digest, 128-bit CorrelationId, GuardChain, RedactorChain, RingAuditTap, DeadLetterSink, and BLAKE3 IdempotentReceiver
  - Executable contract TCK harnesses under tests/contracts/ verifying positive and adversarial paths
- **Acceptance Criteria:**
  - ferro check --json src/core/ passes with 0 errors and 0 cross-namespace pub const str exports
  - Cross-ID assignment tests fail compilation as expected
  - Adversarial pipeline tests confirm bad schema, invalid UTF-8, oversized payload, XSS HTML, and canary secrets route to DeadLetterSink with zero leak
  - Duplicate idempotency_key replays sealed reply without re-execution
- **Verification Commands:**
  - `ferro check --json src/core/`
  - `ferro test tests/contracts/`

### `WP-02` — Static Lint Policy, Governance Runner & CI Perf Harness Skeleton (Wave 0)

- **Role:** `qa-governance-engineer`
- **Depends On:** None (Wave 0 root)
- **PRD Refs:** `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `src/core/qa/`, `tests/governance/`, `bench/`
- **Contract Inputs:** `ferro-architect governance (G001-G004)`, `ferro-ui UiAuditVisitor`
- **Requirements (10):** `QA-005`, `QA-008`, `QA-009`, `QA-010`, `QA-011`, `QA-012`, `QA-013`, `QA-014`, `QA-021`, `QA-024`
- **Deliverables:**
  - Pure-Ferro static checker enforcing L001-L040 architectural lint rules across Ferro AI Studio sources
  - Compiler-pitfall & naming gate rejecting pub const NAME: str, popen/find walks, and forbidden catalog names
  - CI-aware sequential benchmark harness skeleton under bench/ with env-gated ceilings
  - Unit and adversarial tests under tests/governance/ proving every lint rule catches bad fixtures
- **Acceptance Criteria:**
  - All 40 lint rules (L001-L040) have at least 1 passing and 1 failing fixture test
  - Governance gate fails closed on mismatched lockfile SHA-256 fixtures
  - Benchmark runner executes sequentially and reads CI env var for runner threshold selection
- **Verification Commands:**
  - `ferro check --json src/core/qa/`
  - `ferro test tests/governance/`

### `WP-03` — SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1) (Wave 1)

- **Role:** `sqlite-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`
- **Owned Paths:** `providers/common/sqlite/`, `providers/macos/sqlite_ffi.ferro`, `providers/linux/sqlite_ffi.ferro`, `providers/windows/sqlite_ffi.ferro`, `tests/event_store/`
- **Contract Inputs:** `@ferro/event-store@1`, `system -lsqlite3`
- **Requirements (9):** `ARC-015`, `CORE-005`, `CORE-006`, `CORE-007`, `CORE-008`, `CORE-013`, `CORE-014`, `CORE-015`, `CORE-044`
- **Deliverables:**
  - Safe -lsqlite3 FFI wrappers isolated strictly under providers/<os>/ with WAL, busy_timeout, synchronous=NORMAL, foreign_keys=ON
  - Single-writer commit_atomic + concurrent reader pool managing all 71 active tables, 2 FTS5 virtual tables, 13 triggers, and schema migrations
  - Idempotency receipt storage, event log pruner (24 h retention, 50-row batches), eventLogId rotation, deleted-thread 11-table purge, and step/compacted retention
  - ASCII/accented/CJK FTS5 search tests and crash-mid-transaction rollback tests
- **Acceptance Criteria:**
  - Zero dependency on 66 LOC ferro/pkg/bsqlite
  - Forced crash mid-commit leaves zero partial event, projection, receipt, or outbox rows
  - All 71 tables, 2 FTS5 tables, and 13 triggers match migration manifest cleanly
  - CJK + accented Latin + ASCII search returns accurate ranked hits
- **Verification Commands:**
  - `ferro check --json providers/common/sqlite/`
  - `ferro test tests/event_store/`

### `WP-04` — TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes (Wave 1)

- **Role:** `systems-net-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/02-providers-and-agent-protocols.md`
- **Owned Paths:** `providers/macos/tls_ws_ffi.ferro`, `providers/macos/stdio_pipe_ffi.ferro`, `providers/linux/tls_ws_ffi.ferro`, `providers/linux/stdio_pipe_ffi.ferro`, `providers/windows/tls_ws_ffi.ferro`, `providers/windows/stdio_pipe_ffi.ferro`, `tests/net_pipes/`
- **Contract Inputs:** `@ferro/tls-ws@1`, `@ferro/stdio-pipe@1`, `ferro/pkg/http (1,644 LOC)`
- **Requirements (5):** `ARC-016`, `ARC-017`, `CORE-016`, `PRV-003`, `PRV-004`
- **Deliverables:**
  - Real TLS 1.3 client/server + RFC 6455 WebSocket transport (Network.framework / OpenSSL / Schannel) layered over ferro/pkg/http
  - Non-blocking bidirectional subprocess pipe shims (posix_spawn + pipe + kqueue/epoll / Win32 Job Objects + IOCP) with process-group reaping
  - Streaming SSE LLM client adapter eliminating curl temp-file shell-outs
  - Loopback TLS, WS fragmentation/masking/ping-pong/close, and interactive streaming pipe TCKs
- **Acceptance Criteria:**
  - Zero reliance on std/ws.blood (workspace diagnostics)
  - Bidirectional pipe streams token deltas in real time and delivers interactive permission replies without /tmp batch files
  - All returned native pointers are null-checked and freed on every exit path
- **Verification Commands:**
  - `ferro test tests/net_pipes/`

### `WP-05` — Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS (Wave 1)

- **Role:** `os-integration-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/05-integrations-issues-secrets-and-workflows.md`
- **Owned Paths:** `providers/macos/keychain_ffi.ferro`, `providers/macos/fsevents_ffi.ferro`, `providers/macos/unix_ipc_ffi.ferro`, `providers/linux/libsecret_ffi.ferro`, `providers/linux/inotify_ffi.ferro`, `providers/linux/unix_ipc_ffi.ferro`, `providers/windows/dpapi_ffi.ferro`, `providers/windows/readdirc_ffi.ferro`, `providers/windows/named_pipe_ffi.ferro`, `tests/os_seams/`
- **Contract Inputs:** `@ferro/secret-store@1`, `@ferro/fs-watch@1`, `@ferro/ipc@1`
- **Requirements (8):** `ARC-018`, `ARC-019`, `ARC-020`, `CORE-039`, `CORE-040`, `CORE-041`, `INT-017`, `INT-018`
- **Deliverables:**
  - Native Security.framework Keychain, libsecret-1, Win32 DPAPI/Credential Manager, and explicit headless sealed-file fallback (0o700 dir / 0o600 atomic files)
  - Native FSEvents, inotify, and ReadDirectoryChangesW debounced filesystem watchers
  - Native AF_UNIX domain socket and Windows Named Pipe multi-process IPC channels
  - Atomic symlink-preserving file writer (0o600) and UNC/NTLM path traversal blocker using zero-fork std.sys.Fs walks
- **Acceptance Criteria:**
  - Passes run_secret_store_tck, run_fs_watch_tck, and run_ipc_tck against real OS backends
  - Rejects UNC/NTLM paths (\\ and //) fail-closed from agent inputs
  - Zero find/ls shell-outs anywhere in directory traversal code
- **Verification Commands:**
  - `ferro test tests/os_seams/`

### `WP-06` — Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1) (Wave 1)

- **Role:** `crypto-security-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/07-remote-relay-mobile-and-security.md`
- **Owned Paths:** `providers/macos/crypto_ffi.ferro`, `providers/linux/crypto_ffi.ferro`, `providers/windows/cng_crypto_ffi.ferro`, `src/core/crypto/`, `tests/crypto/`
- **Contract Inputs:** `@ferro/e2e-crypto@1`, `CryptoKit / OpenSSL / Windows CNG`
- **Requirements (6):** `ARC-021`, `CORE-030`, `REM-001`, `REM-002`, `REM-003`, `REM-004`
- **Deliverables:**
  - Isolated OS crypto bindings for CSPRNG, Ed25519 sign/verify, X25519 ECDH, XChaCha20-Poly1305 / AES-GCM AEAD, and ES256 DPoP
  - E2E session ratchet protocol with ephemeral X25519 signed by host Ed25519 key, 64-byte frame padding, and 1,024-bit sliding replay window
  - ES256 DPoP proof verifier checking clock skew (<= 300 s), htm, htu, ath, and key thumbprint
  - RFC test vector verification suite and adversarial replay/tamper/downgrade tests
- **Acceptance Criteria:**
  - Zero reliance on 63 LOC pkg/secp256k1 or procedural 2D pkg/noise
  - All RFC 8032 (Ed25519), RFC 7748 (X25519), and RFC 8439/9449 vectors pass
  - Replayed or out-of-window E2E frames and skewed DPoP proofs are rejected fail-closed
- **Verification Commands:**
  - `ferro test tests/crypto/`

### `WP-07` — Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1) (Wave 1)

- **Role:** `terminal-systems-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/04-terminal-pty-and-native-bridges.md`
- **Owned Paths:** `providers/macos/pty_ffi.ferro`, `providers/linux/pty_ffi.ferro`, `providers/windows/conpty_ffi.ferro`, `src/core/terminal/`, `tests/terminal/`
- **Contract Inputs:** `@ferro/terminal@1`, `libghostty-vt 1.0.2 (SHA 573c4a21e02311ae87844af26b6a7a179f82858e)`
- **Requirements (23):** `NAT-001`, `NAT-002`, `NAT-003`, `NAT-004`, `NAT-005`, `NAT-006`, `NAT-007`, `NAT-008`, `NAT-009`, `NAT-010`, `NAT-011`, `NAT-012`, `NAT-013`, `NAT-014`, `NAT-015`, `NAT-016`, `NAT-049`, `NAT-050`, `NAT-051`, `NAT-052`, `NAT-053`, `NAT-054`, `NAT-055`
- **Deliverables:**
  - POSIX openpty/forkpty + O_NONBLOCK/FD_CLOEXEC and Windows ConPTY providers with exact env blocklist stripping
  - libghostty-vt 1.0.2 integration (native + single-compile wasm32 instance model), 10 MB scrollback, DEC 2026 sync output (500 ms cap)
  - Kitty + legacy xterm encoders, multi-viewer min(cols)x min(rows) sizing, single query-reply owner, BoundedTerminalHistory (5,000 lines / 8 MiB), query sanitization, adaptive 64 KiB->1 MiB window
  - Checked arithmetic guards, NUL-string rejection, macOS GUI bootstrap order helper, and pure-Ferro mock passing @ferro/terminal@1 TCK
- **Acceptance Criteria:**
  - All 23 NAT-* requirements (NAT-001..016, NAT-049..055) pass executable TCK and adversarial overflow/replay tests
  - reset_and_replay detaches write_pty and reattaches on all exit paths
  - Zero query/reply sequence leakage into history snapshots
- **Verification Commands:**
  - `ferro test tests/terminal/`

### `WP-08` — Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1) (Wave 1)

- **Role:** `media-native-engineer`
- **Depends On:** `WP-00`, `WP-01`
- **PRD Refs:** `docs/prd/04-terminal-pty-and-native-bridges.md`
- **Owned Paths:** `providers/macos/audio_speech_ffi.ferro`, `src/core/audio/`, `src/core/native_helpers/`, `tests/audio_native/`
- **Contract Inputs:** `@ferro/audio-speech@1`, `@ferro/secret-store@1`, `ferro-capture v0.2.0 alignment`
- **Requirements (22):** `NAT-017`, `NAT-018`, `NAT-019`, `NAT-020`, `NAT-021`, `NAT-022`, `NAT-023`, `NAT-024`, `NAT-025`, `NAT-026`, `NAT-027`, `NAT-028`, `NAT-039`, `NAT-040`, `NAT-041`, `NAT-042`, `NAT-043`, `NAT-044`, `NAT-045`, `NAT-046`, `NAT-047`, `NAT-048`
- **Deliverables:**
  - audio.cpp ABI-checked binding (t3-2026.12.19-signed SHA-256), 37 local TTS model configs, Apple Speech macOS 26+ helper, isolated transcribe-cpp worker
  - Silero VAD v6.2 (1.24 MB, 512-sample frames), PCM/m4a validator, SHA-256-verified HexCleanupTagger ONNX loader, cloud STT/TTS clients (OpenAI, xAI, OpenRouter ZDR, ElevenLabs)
  - Linux browser secret helper, @ferro/window-capture@1 (Hyprland + KDE KWin restricted helper), @ferro/hotkey-chord@1 (ModifierPairState), and @ferro/resource-monitor@1 (NDJSON v3 + PID reuse guard)
  - Permission-safe non-prompting startup probes and pure-Ferro mocks passing TCKs
- **Acceptance Criteria:**
  - All 22 NAT-* requirements (NAT-017..028, NAT-039..048) pass unit and adversarial validation tests
  - Microphone/speech permissions never prompt at app launch
  - Resource monitor enforces PID-reuse protection via start_time_ms across platforms
- **Verification Commands:**
  - `ferro test tests/audio_native/`

### `WP-09` — 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix (Wave 1)

- **Role:** `di-build-engineer`
- **Depends On:** `WP-00`, `WP-01`, `WP-02`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/01-core-control-plane-and-orchestration.md`
- **Owned Paths:** `providers/common/contracts_bind.ferro`, `src/core/di/`, `tests/di/`
- **Contract Inputs:** `All Wave 0-1 @ferro/*@1 contracts`, `ferro-architect governance`
- **Requirements (5):** `ARC-006`, `ARC-008`, `ARC-009`, `ARC-010`, `CORE-042`
- **Deliverables:**
  - StudioContainer T0..T5 compile-time DI builder strictly enforcing acyclic tier initialization
  - providers/common/contracts_bind.ferro binding each target's concrete zero-vtable provider implementations
  - Cross-target compile & governance matrix harness checking macos-arm64, linux-x86_64, linux-aarch64, windows-x86_64, and wasm32
- **Acceptance Criteria:**
  - ferro-architect governance --json reports 0 G001, G002, G003, and G004 violations
  - Zero cross-OS symbol bleed verified across all 5 target locks
  - All provider shims pass null-Ptr / NUL-string / error-path audit
- **Verification Commands:**
  - `ferro check --json src/core/di/`
  - `ferro test tests/di/`
  - `ferro-architect governance --json`

### `WP-10` — Control Plane Engine, 60 Commands, 27 Events & EffectWorker (Wave 2)

- **Role:** `orchestration-engineer`
- **Depends On:** `WP-03`, `WP-09`
- **PRD Refs:** `docs/prd/01-core-control-plane-and-orchestration.md`
- **Owned Paths:** `src/core/orchestration/`, `src/core/sync/`, `tests/orchestration/`
- **Contract Inputs:** `@ferro/control-plane@1`, `@ferro/event-store@1`
- **Requirements (8):** `CORE-009`, `CORE-010`, `CORE-011`, `CORE-012`, `CORE-024`, `CORE-025`, `CORE-026`, `CORE-045`
- **Deliverables:**
  - All 60 orchestration command handlers with precondition validation, atomic commit, and idempotency receipts
  - All 27 stored event codecs (24 domain + 3 project events) with deterministic round-trip serialization
  - Per-thread ordered EffectWorker lanes (turn, stop/cancel, git/checkpoint, cleanup) with restart recovery retiring lost leases
  - Checkpoint completion barrier and client sync supervisor (1s->300s backoff, resumeFrom/eventLogId delta replay, HTTP background discipline)
- **Acceptance Criteria:**
  - Hung provider in turn lane never blocks Stop or worktree teardown lane
  - Restart with leased in-flight effects retires lost leases cleanly without blind replay
  - All 60 commands and 27 events achieve 100% round-trip and adversarial precondition test coverage
- **Verification Commands:**
  - `ferro check --json src/core/orchestration/ src/core/sync/`
  - `ferro test tests/orchestration/`

### `WP-11` — Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI (Wave 2)

- **Role:** `api-auth-engineer`
- **Depends On:** `WP-03`, `WP-04`, `WP-05`, `WP-06`, `WP-09`
- **PRD Refs:** `docs/prd/01-core-control-plane-and-orchestration.md`
- **Owned Paths:** `src/core/transport/`, `src/core/auth/`, `src/app/cli/`, `tests/transport_auth/`
- **Contract Inputs:** `@ferro/control-plane@1`, `@ferro/tls-ws@1`, `@ferro/e2e-crypto@1`, `@ferro/ipc@1`
- **Requirements (17):** `CORE-017`, `CORE-018`, `CORE-019`, `CORE-020`, `CORE-021`, `CORE-022`, `CORE-023`, `CORE-027`, `CORE-028`, `CORE-029`, `CORE-031`, `CORE-032`, `CORE-033`, `CORE-034`, `CORE-035`, `CORE-043`, `CORE-047`
- **Deliverables:**
  - All 285 WS RPC methods (23 orchestration + 262 environment, 35 streaming), 74 HTTP endpoints across 11 groups, 25 raw routes, and /mcp Streamable HTTP
  - Protocol version gating (HTTP 426), 20 s Pong heartbeat, ackWindow flow control, <= 64 KiB sync compression, CORS hygiene
  - Default-deny exhaustive RBAC middleware, scope narrowing, dynamic settings auth, 12-char pairing codes, guest isolation, webhook 60 req/min limiter, asset sandbox & signed upload checks
  - All 26 public + 8 internal CLI subcommands, 13 shared flags, and 68 FERRO_STUDIO_* env vars with XDG resolution
- **Acceptance Criteria:**
  - Compile-time exhaustive check fails if any WS RPC lacks an RBAC policy entry
  - Canary secret injection across logs, events, traces, and errors yields 0 leaks
  - /api/assets/* blocks traversal and enforces nosniff + CSP sandboxing
- **Verification Commands:**
  - `ferro check --json src/core/transport/ src/core/auth/ src/app/cli/`
  - `ferro test tests/transport_auth/`

### `WP-12` — Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK (Wave 2)

- **Role:** `provider-platform-engineer`
- **Depends On:** `WP-04`, `WP-05`, `WP-09`
- **PRD Refs:** `docs/prd/02-providers-and-agent-protocols.md`
- **Owned Paths:** `src/core/providers/core/`, `src/core/providers/testing/`, `tests/providers_core/`
- **Contract Inputs:** `@ferro/agent-provider@1`, `@ferro/acp-transport@1`, `@ferro/harness-discovery@1`, `@ferro/stdio-pipe@1`, `@ferro/secret-store@1`
- **Requirements (12):** `PRV-001`, `PRV-002`, `PRV-005`, `PRV-006`, `PRV-014`, `PRV-015`, `PRV-016`, `PRV-017`, `PRV-018`, `PRV-019`, `PRV-020`, `PRV-021`
- **Deliverables:**
  - Zero-vtable AgentProvider trait runtime, MISE_OFFLINE=1 harness probing, managed snapshot refresh (30 s recheck), semver compatibility gating
  - 6-stage canonical event normalization pipeline (17 StudioProviderEvent variants) + error redaction (4,096 grapheme cap, depth-16 cause walk)
  - Symlink-aware containment guard (max 256 paths), MCP exposure modes (deferred, deferred-proxy, ferro-direct-tools), mid-thread model/provider switch planner
  - Priority-ordered usage reader registry, ProviderTextGenerator facade, and ferro-provider-testing executable TCK + scripted replay fake
- **Acceptance Criteria:**
  - run_agent_provider_tck passes against scripted fake covering streaming, approvals, cancel, crash, and malformed frames
  - Malformed/unknown provider frames route cleanly to DeadLetterSink without killing session
  - Zero secret reads during harness discovery
- **Verification Commands:**
  - `ferro check --json src/core/providers/core/ src/core/providers/testing/`
  - `ferro test tests/providers_core/`

### `WP-13` — All 11 Built-In Agent Drivers & 10 ACP Registry Customizations (Wave 2)

- **Role:** `agent-adapters-engineer`
- **Depends On:** `WP-04`, `WP-09`
- **PRD Refs:** `docs/prd/02-providers-and-agent-protocols.md`
- **Owned Paths:** `src/core/providers/drivers/`, `tests/providers_drivers/`
- **Contract Inputs:** `@ferro/agent-provider@1`, `@ferro/acp-transport@1`, `@ferro/stdio-pipe@1`
- **Requirements (7):** `PRV-007`, `PRV-008`, `PRV-009`, `PRV-010`, `PRV-011`, `PRV-012`, `PRV-013`
- **Deliverables:**
  - All 11 built-in drivers: Codex, ClaudeAgent, Antigravity, GithubCopilot, Cursor (Grok Build), Fx, OpenCode (v1+v2), Kiro, Pi, Muse, and AcpRegistry
  - Codex 128 MiB line cap / 32 queue / 100 stray limit; Claude lazy query start + background compaction; Antigravity version gates
  - OpenCode v1/v2 generation probe + DB-lock classification; Kiro v3 allow_once-only guard; FX forced mode write
  - All 10 ACP Registry specialist customizations (claude-acp, github-copilot-cli, devin, factory-droid, kimi-code, mistral-vibe, omp, opencode-acp, hermes, local/custom)
- **Acceptance Criteria:**
  - All 11 drivers and 10 ACP Registry entries pass deterministic scripted wire-replay tests
  - Every driver enforces strict binary allowlists and zero shell interpolation
  - OpenCode v1/v2 and Antigravity version gates reject unsupported versions cleanly
- **Verification Commands:**
  - `ferro check --json src/core/providers/drivers/`
  - `ferro test tests/providers_drivers/`

### `WP-14` — Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs (Wave 2)

- **Role:** `git-worktree-engineer`
- **Depends On:** `WP-03`, `WP-05`, `WP-09`
- **PRD Refs:** `docs/prd/03-git-worktrees-and-source-control.md`
- **Owned Paths:** `src/core/git/`, `src/core/review/`, `providers/macos/clonefile_ffi.ferro`, `tests/git_review/`
- **Contract Inputs:** `@ferro/git-engine@1`, `@ferro/fs-watch@1`
- **Requirements (28):** `SCM-001`, `SCM-002`, `SCM-003`, `SCM-004`, `SCM-005`, `SCM-006`, `SCM-007`, `SCM-008`, `SCM-009`, `SCM-010`, `SCM-011`, `SCM-012`, `SCM-013`, `SCM-014`, `SCM-015`, `SCM-016`, `SCM-017`, `SCM-018`, `SCM-019`, `SCM-020`, `SCM-021`, `SCM-022`, `SCM-023`, `SCM-024`, `SCM-025`, `SCM-026`, `SCM-027`, `SCM-028`
- **Deliverables:**
  - Shell-free argument-array git runner with bounded concurrency pools (8/4/3/2) and (dev,ino,birthtime_ns) index.lock safety
  - Managed worktree validation (~/.worktrees/<repo>/<branch>), bare/container detection, WorktreeSetupTracker, branch sync, saved-head removal, detached deletion worker
  - Optional macOS clonefile(2) CoW checkout cache with clean fallback on Linux/Windows
  - Isolated checkpoint refs/ferro-studio/orchestration/checkpoints, targeted <=512 restore, 10 MiB diff cap, binary patch collapse, strict UTF-16 LE/BE diff renderer, workspace-bound ReviewService
- **Acceptance Criteria:**
  - Zero shell interpolation in any git invocation
  - sharedCheckoutGuard and checkout leases prevent concurrent ref-switch races
  - Pre-push/reference-transaction hook digest changes fail closed until re-approved
- **Verification Commands:**
  - `ferro check --json src/core/git/ src/core/review/`
  - `ferro test tests/git_review/`

### `WP-15` — Pull Request Service & All 9 Source Control Host Adapters (Wave 2)

- **Role:** `scm-adapters-engineer`
- **Depends On:** `WP-04`, `WP-05`, `WP-09`
- **PRD Refs:** `docs/prd/03-git-worktrees-and-source-control.md`
- **Owned Paths:** `src/core/source_control/`, `tests/scm_adapters/`
- **Contract Inputs:** `@ferro/source-control@1`, `@ferro/tls-ws@1`, `@ferro/secret-store@1`
- **Requirements (20):** `SCM-029`, `SCM-030`, `SCM-031`, `SCM-032`, `SCM-033`, `SCM-034`, `SCM-035`, `SCM-036`, `SCM-037`, `SCM-038`, `SCM-039`, `SCM-040`, `SCM-041`, `SCM-042`, `SCM-043`, `SCM-044`, `SCM-045`, `SCM-046`, `SCM-047`, `SCM-048`
- **Deliverables:**
  - PR read cache (60 s TTL, 512 reads), PullRequestWatchService, canonical PR keys, host/environment viewed-file tracking, AI Review Guide generator, GET /api/pull-requests/diff
  - Exact URL-claim precedence, per-(provider,host,credential_scope) rate limiter (30s-15m), credential/URL scrubbing, CI check dedup
  - All 9 host adapters: GitHub (GraphQL+REST+SSE), GitLab (glab), Bitbucket Cloud, Bitbucket Data Center, Azure DevOps, Forgejo/Gitea, GitCafe, Cursor Origin, TanStack Source
- **Acceptance Criteria:**
  - All 9 adapters pass contract TCK with deterministic fixture servers
  - URL credentials, query tokens, and auth token lines are scrubbed from all logs/errors
  - Subagent PR watches are rejected fail-closed
- **Verification Commands:**
  - `ferro check --json src/core/source_control/`
  - `ferro test tests/scm_adapters/`

### `WP-16` — Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks (Wave 2)

- **Role:** `integrations-engineer`
- **Depends On:** `WP-03`, `WP-04`, `WP-05`, `WP-09`
- **PRD Refs:** `docs/prd/05-integrations-issues-secrets-and-workflows.md`
- **Owned Paths:** `src/core/issues/`, `src/core/secrets/`, `src/core/workflows/`, `src/core/webhooks/`, `tests/integrations/`
- **Contract Inputs:** `@ferro/issue-tracker@1`, `@ferro/secret-provider@1`, `@ferro/secret-store@1`, `@ferro/js-runtime@1`
- **Requirements (42):** `INT-001`, `INT-002`, `INT-003`, `INT-004`, `INT-005`, `INT-006`, `INT-007`, `INT-008`, `INT-009`, `INT-010`, `INT-011`, `INT-012`, `INT-013`, `INT-014`, `INT-015`, `INT-016`, `INT-019`, `INT-020`, `INT-021`, `INT-022`, `INT-023`, `INT-024`, `INT-025`, `INT-026`, `INT-027`, `INT-028`, `INT-029`, `INT-030`, `INT-031`, `INT-032`, `INT-033`, `INT-034`, `INT-035`, `INT-036`, `INT-037`, `INT-038`, `INT-039`, `INT-040`, `INT-041`, `INT-042`, `INT-043`, `INT-044`
- **Deliverables:**
  - IssueTrackerRegistry, Linear GraphQL adapter, Jira Cloud REST v3 + pure-Ferro ADF v1 <-> Markdown converter, 30 s cache, json_each linked-thread query
  - SecretResolver cache (caching failures too), 1Password driver (op --cache=false, 45 s timeout, random-separator batch), one-use in-chat SecretRequests (HMAC secret-ref:<32-hex>, atomic 0o600 delivery)
  - 13 workflow_* tables, workflow primitives/triggers/APIs, sandboxed @ferro/js-runtime@1 script evaluation (8 MB, 5 ms)
  - Inbound /api/hooks/:hook_id/:token (60 req/min, replay guard, host allowlist), project lifecycle hooks gated by command digest, and scheduled_tasks manager
- **Acceptance Criteria:**
  - All 42 assigned INT-* requirements (with OS secret backends INT-017/INT-018 verified in WP-05) pass positive and adversarial security tests
  - Removed secret providers clear all references cleanly; unresolved SecretReference fails loudly
  - Lifecycle scripts never receive unrelated OS keychain or secret store entries
- **Verification Commands:**
  - `ferro check --json src/core/issues/ src/core/secrets/ src/core/workflows/ src/core/webhooks/`
  - `ferro test tests/integrations/`

### `WP-17` — SSH & Tailscale Remote Transport (@ferro/remote-transport@1) (Wave 3)

- **Role:** `remote-transport-engineer`
- **Depends On:** `WP-04`, `WP-05`, `WP-11`
- **PRD Refs:** `docs/prd/04-terminal-pty-and-native-bridges.md`
- **Owned Paths:** `src/core/remote/`, `tests/remote/`
- **Contract Inputs:** `@ferro/remote-transport@1`, `@ferro/tls-ws@1`, `@ferro/secret-store@1`
- **Requirements (10):** `NAT-029`, `NAT-030`, `NAT-031`, `NAT-032`, `NAT-033`, `NAT-034`, `NAT-035`, `NAT-036`, `NAT-037`, `NAT-038`
- **Deliverables:**
  - SSH config parser (Host, Match, HostName, Port, recursive Include globs) and direct shell-free ssh/ssh.exe spawning
  - Fail-closed host-key verification, private 0o700 SSH_ASKPASS reading only FERRO_SSH_AUTH_SECRET
  - Remote daemon bootstrap with SHA256SUMS + atomic flock swap, 127.0.0.1-only port forwarding, power-resume tunnel re-verification
  - Tailscale peer discovery & tunneled RPC proxy (zero ad-hoc shell commands for remote file/git discovery)
- **Acceptance Criteria:**
  - All 10 NAT-029..038 requirements pass unit and loopback/mock SSH tests
  - Unknown or changed SSH host keys return HostKeyVerificationFailed fail-closed
  - All forwards bind exclusively to 127.0.0.1 with ExitOnForwardFailure=yes
- **Verification Commands:**
  - `ferro check --json src/core/remote/`
  - `ferro test tests/remote/`

### `WP-18` — Relay Server, WASM32 Edge Worker & Supporting Infra Services (Wave 3)

- **Role:** `relay-infra-engineer`
- **Depends On:** `WP-06`, `WP-10`, `WP-11`
- **PRD Refs:** `docs/prd/07-remote-relay-mobile-and-security.md`
- **Owned Paths:** `src/relay/`, `providers/wasm32/`, `infra/`, `tests/relay/`
- **Contract Inputs:** `@ferro/relay-protocol@1`, `@ferro/e2e-crypto@1`, `@ferro/tls-ws@1`
- **Requirements (28):** `REM-005`, `REM-006`, `REM-007`, `REM-008`, `REM-009`, `REM-010`, `REM-011`, `REM-012`, `REM-013`, `REM-014`, `REM-015`, `REM-016`, `REM-017`, `REM-018`, `REM-019`, `REM-020`, `REM-021`, `REM-022`, `REM-023`, `REM-024`, `REM-025`, `REM-026`, `REM-027`, `REM-028`, `REM-029`, `REM-030`, `REM-031`, `REM-032`
- **Deliverables:**
  - Standalone ferro-ai-studio-relay binary (SQLite WAL) + WASM32 Cloudflare Worker edge profile (Hyperdrive, <= 35 KB)
  - DPoP token exchange, proof-safe connect minting (redirect: manual), /v1/cloud-mint-keys, link revocation cascade, host enrollment, XChaCha20-Poly1305 connector token sealing
  - 9s/25s deadlines, 6 fail-open rate limiters, shared 429 pause, webhook header stripping + 24h offline inbox, APNs/FCM push queues + 24h PII DLQ
  - Isolated status plane (status.json, feed.xml), age/Vault secret-sealing fallback, and content-addressed task-cache + native-client store
- **Acceptance Criteria:**
  - All 28 REM-005..032 requirements pass adversarial redirect, DPoP, replay, and outage tests
  - Status plane shares zero DB, auth, secrets, or deploy pipeline with relay
  - WASM32 relay worker validates via WebAssembly.validate() == true
- **Verification Commands:**
  - `ferro check --json src/relay/`
  - `ferro build --target wasm32 providers/wasm32/relay_worker.ferro -o /tmp/relay.wasm`
  - `ferro test tests/relay/`

### `WP-19` — Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security (Wave 3)

- **Role:** `mcp-security-engineer`
- **Depends On:** `WP-10`, `WP-11`, `WP-12`, `WP-16`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/07-remote-relay-mobile-and-security.md`
- **Owned Paths:** `src/mcp/`, `plugin/`, `src/core/security/`, `tests/mcp_security/`
- **Contract Inputs:** `@ferro/control-plane@1`, `@ferro/ipc@1`, `MCP 2025-03-26 stdio + HTTP`
- **Requirements (12):** `ARC-002`, `REM-050`, `REM-051`, `REM-052`, `REM-053`, `REM-054`, `REM-055`, `REM-056`, `REM-057`, `REM-058`, `REM-059`, `REM-060`
- **Deliverables:**
  - Binary 3 ferro-ai-studio-mcp enforcing strict MCP -> CLI/HTTP/IPC subprocess boundary
  - 5 lockstep plugin manifests (plugin.json + .antigravity-plugin, .claude-plugin, .codex-plugin, .cursor-plugin) + MCP configs
  - Zero-trust security policy suite: mcp-client scope isolation, policy/mode ceilings, guest HMAC isolation, host identity pinning, sandboxed preview WebViews, symlink write containment, audit trail integrity, clean-room trademark gate
- **Acceptance Criteria:**
  - All 12 requirements (ARC-002, REM-050..060) pass adversarial containment & bypass tests
  - mcp-client token rejected on non-/mcp routes; guest tokens rejected on RPC/WS/MCP
  - CI clean-room grep finds 0 forbidden legacy trademarks
- **Verification Commands:**
  - `ferro check --json src/mcp/ src/core/security/`
  - `ferro test tests/mcp_security/`

### `WP-20` — Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle (Wave 3)

- **Role:** `observability-engineer`
- **Depends On:** `WP-10`, `WP-11`
- **PRD Refs:** `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `src/core/observability/`, `tests/observability/`
- **Contract Inputs:** `@ferro/telemetry@1`, `ferro-charts @ferro/charts@1`
- **Requirements (7):** `CORE-036`, `CORE-037`, `CORE-038`, `QA-016`, `QA-017`, `QA-018`, `QA-019`
- **Deliverables:**
  - Always-on server.trace.ndjson (10 MiB x 10 rotation) + routing stall monitor
  - All 27 ferro_studio_* metrics + OTLP JSON export (FERRO_STUDIO_OTLP_*)
  - SIGUSR2 heapsnapshot hook, /health (/.well-known/ferro-studio/environment), and redacted diagnostics bundle exporter
  - Redaction firewall & audit-trail verification tests
- **Acceptance Criteria:**
  - Canary secrets never appear in trace NDJSON, OTLP payloads, DLQ, or diagnostic bundles
  - SIGUSR2 writes snapshot cleanly without terminating the daemon
  - Noop, RingJsonl, and OtlpJson telemetry sinks all pass run_telemetry_tck
- **Verification Commands:**
  - `ferro check --json src/core/observability/`
  - `ferro test tests/observability/`

### `WP-21` — Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes) (Wave 4)

- **Role:** `ui-architect`
- **Depends On:** `WP-10`, `WP-11`, `WP-12`, `WP-14`, `WP-15`, `WP-16`, `WP-20`
- **PRD Refs:** `docs/prd/06-desktop-web-and-tui-ui.md`, `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `src/app/ui/`, `tests/ui_core/`
- **Contract Inputs:** `@ferro/theme@1`, `@ferro/renderer@1`, `@ferro/ui-control@1`, `@ferro/genui@1`, `@ferro/icons@1`, `@ferro/i18n@1`, `@ferro/keymap@1`, `@ferro/motion@1`, `@ferro/sys-controls@1`, `@ferro/template@1`, `@ferro/charts@1`
- **Requirements (30):** `UI-001`, `UI-002`, `UI-003`, `UI-004`, `UI-005`, `UI-006`, `UI-007`, `UI-008`, `UI-009`, `UI-010`, `UI-011`, `UI-012`, `UI-013`, `UI-014`, `UI-015`, `UI-016`, `UI-017`, `UI-018`, `UI-019`, `UI-020`, `UI-021`, `UI-022`, `UI-023`, `UI-024`, `UI-025`, `UI-026`, `UI-027`, `UI-028`, `UI-034`, `QA-015`
- **Deliverables:**
  - Typed RouteId router implementing all 47 routes (incl. 3 legacy redirects) with modal return history and >= 480px center-pane collapse
  - All 13 RightPanelKind surfaces, dual-mode sidebar, rich streaming timeline, structured @ / composer, voice dictation/TTS, queue/steer/stash, diff/file previewers, terminal drawer, search, workflow authoring, Git/PR/Issue panels
  - All 24 settings sections across 4 scope axes, 102 default keybindings, F6 focus cycling, 7 WCAG-verified themes (63 roles), 68 icons, honest locks/booleans, and notification rules
  - Multi-renderer parity (renderer-html-css + renderer-swiftui-ir + renderer-tui-ansi) verified with UiAuditVisitor (A001-A009 & S010-S016)
- **Acceptance Criteria:**
  - Zero UiAuditVisitor violations across all 47 routes x 7 themes x modals/GenUI frames
  - run_theme_tck passes >= 4.5:1 AA on all themes and >= 7:1 AAA on HighContrast
  - Zero Electron, React, or Node dependencies in UI core
- **Verification Commands:**
  - `ferro check --json src/app/ui/`
  - `ferro test tests/ui_core/`

### `WP-22` — Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3) (Wave 4)

- **Role:** `desktop-host-engineer`
- **Depends On:** `WP-07`, `WP-08`, `WP-11`, `WP-17`, `WP-19`
- **PRD Refs:** `docs/prd/06-desktop-web-and-tui-ui.md`
- **Owned Paths:** `hosts/macos-swiftui/`, `hosts/linux-gtk4-wayland/`, `hosts/windows-winui3/`, `providers/macos/shell_swiftui.ferro`, `providers/linux/shell_gtk4_wayland.ferro`, `providers/windows/shell_winui3.ferro`, `tests/desktop_hosts/`
- **Contract Inputs:** `@ferro/shell@1`, `@ferro/sys-controls@1`, `stdio_ndjson`, `@ferro/terminal@1`, `@ferro/audio-speech@1`
- **Requirements (5):** `UI-029`, `UI-030`, `UI-031`, `UI-032`, `UI-033`
- **Deliverables:**
  - Binary 2 native shells: macOS SwiftUI 6 (FerroAIStudio.app), Linux GTK4/Wayland, Windows WinUI 3 rendering swiftui-ir/NDJSON with bounds persistence and popouts
  - ferro-studio:// and ferro-studio-dev:// deep links + single-instance lock
  - Embedded pure-Ferro daemon launcher over private pipe with readiness handshake and clean shutdown
  - Auto-updater (stable, beta, nightly; 15 s startup + hourly check) and multi-OS signing/packaging scripts
- **Acceptance Criteria:**
  - macOS host launches with proper NSApplication bootstrap order (visible + active window)
  - Single-instance lock routes second launch URL to active window cleanly
  - Zero Electron/Chromium/Node bundled in desktop installers
- **Verification Commands:**
  - `ferro test tests/desktop_hosts/`

### `WP-23` — Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+) (Wave 4)

- **Role:** `mobile-companion-engineer`
- **Depends On:** `WP-07`, `WP-08`, `WP-11`, `WP-18`, `WP-19`
- **PRD Refs:** `docs/prd/00-architecture-and-contracts.md`, `docs/prd/07-remote-relay-mobile-and-security.md`
- **Owned Paths:** `hosts/ios-swiftui/`, `hosts/android-compose/`, `tests/mobile_contracts/`
- **Contract Inputs:** `@ferro/relay-protocol@1`, `@ferro/e2e-crypto@1`, `@ferro/theme@1`, `Golden JSON fixtures`
- **Requirements (18):** `ARC-026`, `REM-033`, `REM-034`, `REM-035`, `REM-036`, `REM-037`, `REM-038`, `REM-039`, `REM-040`, `REM-041`, `REM-042`, `REM-043`, `REM-044`, `REM-045`, `REM-046`, `REM-047`, `REM-048`, `REM-049`
- **Deliverables:**
  - iOS SwiftUI 18+ and Android Compose API 24+ companion apps speaking E2EE WSS/@ferro/relay-protocol@1 (zero embedded Ferro compiler runtime)
  - All 10 native bridge modules (StudioPlatform, StudioAuth, StudioHighlights, StudioReviewDiff, StudioTerminal w/ libghostty-vt, etc.)
  - QR/deep-link pairing, local-first LAN/Tailnet mode (no cloud account required), offline SQLite outbox reconciliation, APNs/Live Activities/Widgets
  - Golden JSON wire-contract parity tests matching src/core/contracts/
- **Acceptance Criteria:**
  - All 18 requirements (ARC-026, REM-033..049) pass golden fixture and contract parity tests
  - Works fully without any cloud account over LAN/Tailscale/self-hosted relay
  - Ships forged-iron dark/light + High Contrast (>= 7:1) themes with Anti-AI-Slop compliance
- **Verification Commands:**
  - `ferro test tests/mobile_contracts/`

### `WP-24` — All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite (Wave 5)

- **Role:** `eval-tck-engineer`
- **Depends On:** `WP-21`, `WP-22`, `WP-23`
- **PRD Refs:** `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `evals/`, `tests/tck_suite/`, `tests/e2e/`
- **Contract Inputs:** `All 46 @ferro/* contracts`, `ferro-provider-testing 14-scenario TCK`
- **Requirements (6):** `QA-001`, `QA-002`, `QA-003`, `QA-004`, `QA-006`, `QA-007`
- **Deliverables:**
  - All 8 eval suites ported (incl. mcp-tool-use 415 cases, thread-search 100% deterministic gate, pr-content, prompt-suggestions, test-signal, etc.)
  - Majority-vote regression rule (>= 50% sample failure fails case) and deterministic offline CI eval runner
  - Master TCK suite running every @ferro/* contract TCK plus 14-scenario provider adapter TCK with zero mocks
  - End-to-end tests covering UI -> WS -> ControlPlane -> EffectWorker -> Provider -> Git/PR -> MCP -> Relay
- **Acceptance Criteria:**
  - 100% of concrete adapters pass their executable TCK
  - thread-search eval hits 100% exact pass rate; all 8 eval suites run cleanly
  - Zero flaky sleep-based assertions anywhere in E2E suite
- **Verification Commands:**
  - `ferro test tests/tck_suite/`
  - `ferro test tests/e2e/`

### `WP-25` — Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off (Wave 5)

- **Role:** `release-perf-engineer`
- **Depends On:** `WP-21`, `WP-22`, `WP-23`
- **PRD Refs:** `docs/prd/01-core-control-plane-and-orchestration.md`, `docs/prd/08-evals-testing-tck-and-observability.md`
- **Owned Paths:** `dist/`, `bench/final/`, `docs/release/`
- **Contract Inputs:** `All built binaries (ferro-ai-studio, ferro-ai-studio-ui, ferro-ai-studio-mcp, relay)`
- **Requirements (2):** `CORE-046`, `QA-020`
- **Deliverables:**
  - Sequential performance benchmark report verifying <= 512 KB core, <= 15 MB daemon, <= 25 MB installer, <= 250 ms startup, SQLite p99 commit, and idle RSS budgets
  - Multi-OS release bundles (macos-arm64, linux-x86_64, linux-aarch64, windows-x86_64, wasm32) with SHA256SUMS.txt
  - Final release readiness checklist confirming lockstep VERSION, CHANGELOG.md, 5 plugin manifests, and clean-room scan
- **Acceptance Criteria:**
  - Every binary size, startup latency, p99 commit, and RSS budget passes non-regression thresholds
  - SHA256SUMS.txt matches every emitted artifact cleanly
  - ferro-architect governance --json and verify --json return 0 violations across full repo
- **Verification Commands:**
  - `ferro-architect governance --json`
  - `ferro-architect verify --json`
  - `ferro test bench/final/`

---

## 7. Automated Validation Protocol

Run the following checks after any edit to `docs/prd/swarm-tasks.json` or PRDs `00`–`08` (executed in-memory via `python3`, leaving zero scripts in the repository):

1. `python3 -m json.tool docs/prd/swarm-tasks.json > /dev/null` — strict JSON validity.
2. Verify all 14 required keys exist on every packet (`id`, `wave`, `title`, `role`, `prd_refs`, `requirement_ids`, `depends_on`, `owned_paths`, `contract_inputs`, `deliverables`, `acceptance_criteria`, `verification_commands`, `worker_brief`, `verifier_brief`).
3. Verify DAG acyclicity and strict wave ordering (`dep.wave < packet.wave`).
4. Verify zero exact and zero parent/child prefix overlaps among `owned_paths` inside every wave.
5. Verify 100% union coverage of all 360 requirement IDs across PRDs `00`–`08` and confirm every `prd_refs` path exists on disk.
6. Verify zero forbidden pattern-catalog identifiers and zero placeholder tokens across both output files.
