# Roadmap Registry

> Machine-parseable Single Source of Truth (SSOT) managed by **Northstar**.
> Visual diagrams and step cards in [Roadmap](Roadmap) are generated deterministically from this registry.
> Steps with `human_pin: true` are never downgraded or overwritten by autonomous swarm runs.

```yaml
schema_version: 1
repo: Helms-AI/ferro-ai-studio
last_run_at: "2026-12-30T19:45:17.571Z"
last_analyzed_sha: e89f324
autonomy_mode: full-auto
north_stars:
  - id: NS-1
    title: Pure-Ferro Zero-Electron Control Plane
    outcome: "Ship the 3-binary Ferro AI Studio core (daemon/CLI, native UI shell, MCP/relay) with 60 commands, 27 domain events, 385 API/WS endpoints, and native memory/startup budgets."
  - id: NS-2
    title: "Full Agent, Git & Ecosystem Parity"
    outcome: "Support all 11 built-in agent drivers, 10 ACP Registry agents, CoW Git worktree isolation, all 9 source-control adapters, Linear/Jira, 1Password, and libghostty-vt terminals."
  - id: NS-3
    title: "Anti-AI-Slop Native UX & Remote Supervision"
    outcome: "Deliver the 47-route Atomic Design MVU UI across macOS/Linux/Windows/TUI/WASM passing UiAuditVisitor (A001-A009), plus E2E-encrypted relay and iOS/Android companions."
  - id: NS-4
    title: Swarm-Executable Verified Quality
    outcome: "Satisfy all 360 PRD requirements across 26 disjoint workstream packets with executable @ferro/* TCKs, all 8 eval suites, 40 static governance rules, and ferro-architect G004 lock verification."
steps:
  - id: rm-001
    title: "[WP-00] Repo Scaffold, Rulebook Hub, GitFlow & Thin-Caller CI"
    summary: "Role `release-infra-engineer` owning `VERSION, CHANGELOG.md, workspace.ferro, plugger.lock.example, +2 more`. Implements 9 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 9 requirements (ARC-001..QA-023)."
    north_stars: [NS-1]
    tier: critical
    status: ready
    horizon: now
    effort: M
    impact: High
    confidence: High
    risk: Low
    risk_note: Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
    tags: [wave-0, release-infra-engineer, wp-00]
    depends_on: []
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Exactly one workflow file exists under .github/workflows/ with zero inline steps or run blocks
      - node .rules/sync.mjs --check exits 0
      - Zero forbidden pattern-catalog words and zero legacy product names in scaffold files
      - plugger.lock.example specifies schema_version 1 across all 5 canonical targets
      - "Verify: `node .rules/sync.mjs --check`"
      - "Verify: `node ../ferro-workflows/scripts/workflow-policy-guard.mjs --dir .github/workflows --profile desktop --json`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 0: Bootstrap, Governance & Core Contracts"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-002
    title: "[WP-01] Core SPI Contracts, Branded IDs, Envelope & 9-Stage Guarded Pipeline"
    summary: "Role `core-architect` owning `src/core/contracts/, src/core/model/, src/core/pipeline/, tests/contracts/`. Implements 11 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md."
    rationale: "Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 11 requirements (ARC-004..CORE-004)."
    north_stars: [NS-1]
    tier: critical
    status: ready
    horizon: now
    effort: M
    impact: High
    confidence: High
    risk: Low
    risk_note: Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
    tags: [wave-0, core-architect, wp-01]
    depends_on: []
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - ferro check --json src/core/ passes with 0 errors and 0 cross-namespace pub const str exports
      - Cross-ID assignment tests fail compilation as expected
      - "Adversarial pipeline tests confirm bad schema, invalid UTF-8, oversized payload, XSS HTML, and canary secrets route to DeadLetterSink with zero leak"
      - Duplicate idempotency_key replays sealed reply without re-execution
      - "Verify: `ferro check --json src/core/`"
      - "Verify: `ferro test tests/contracts/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 0: Bootstrap, Governance & Core Contracts"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-003
    title: "[WP-02] Static Lint Policy, Governance Runner & CI Perf Harness Skeleton"
    summary: "Role `qa-governance-engineer` owning `src/core/qa/, tests/governance/, bench/`. Implements 10 PRD requirements specified in docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 10 requirements (QA-005..QA-024)."
    north_stars: [NS-1, NS-4]
    tier: critical
    status: ready
    horizon: now
    effort: M
    impact: High
    confidence: High
    risk: Low
    risk_note: Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
    tags: [wave-0, qa-governance-engineer, wp-02]
    depends_on: []
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - All 40 lint rules (L001-L040) have at least 1 passing and 1 failing fixture test
      - Governance gate fails closed on mismatched lockfile SHA-256 fixtures
      - Benchmark runner executes sequentially and reads CI env var for runner threshold selection
      - "Verify: `ferro check --json src/core/qa/`"
      - "Verify: `ferro test tests/governance/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 0: Bootstrap, Governance & Core Contracts"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-004
    title: "[WP-03] SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1)"
    summary: "Role `sqlite-engineer` owning `providers/common/sqlite/, providers/macos/sqlite_ffi.ferro, providers/linux/sqlite_ffi.ferro, providers/windows/sqlite_ffi.ferro, +1 more`. Implements 9 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 9 requirements (ARC-015..CORE-044)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: M
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, sqlite-engineer, wp-03]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Zero dependency on 66 LOC ferro/pkg/bsqlite
      - "Forced crash mid-commit leaves zero partial event, projection, receipt, or outbox rows"
      - "All 71 tables, 2 FTS5 tables, and 13 triggers match migration manifest cleanly"
      - CJK + accented Latin + ASCII search returns accurate ranked hits
      - "Verify: `ferro check --json providers/common/sqlite/`"
      - "Verify: `ferro test tests/event_store/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-005
    title: "[WP-04] TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes"
    summary: "Role `systems-net-engineer` owning `providers/macos/tls_ws_ffi.ferro, providers/macos/stdio_pipe_ffi.ferro, providers/linux/tls_ws_ffi.ferro, providers/linux/stdio_pipe_ffi.ferro, +3 more`. Implements 5 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/02-providers-and-agent-protocols.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 5 requirements (ARC-016..PRV-004)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, systems-net-engineer, wp-04]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Zero reliance on std/ws.blood (workspace diagnostics)
      - Bidirectional pipe streams token deltas in real time and delivers interactive permission replies without /tmp batch files
      - All returned native pointers are null-checked and freed on every exit path
      - "Verify: `ferro test tests/net_pipes/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-006
    title: "[WP-05] Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS"
    summary: "Role `os-integration-engineer` owning `providers/macos/keychain_ffi.ferro, providers/macos/fsevents_ffi.ferro, providers/macos/unix_ipc_ffi.ferro, providers/linux/libsecret_ffi.ferro, +6 more`. Implements 8 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/05-integrations-issues-secrets-and-workflows.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 8 requirements (ARC-018..INT-018)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, os-integration-engineer, wp-05]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "Passes run_secret_store_tck, run_fs_watch_tck, and run_ipc_tck against real OS backends"
      - Rejects UNC/NTLM paths (\\ and //) fail-closed from agent inputs
      - Zero find/ls shell-outs anywhere in directory traversal code
      - "Verify: `ferro test tests/os_seams/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-007
    title: "[WP-06] Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1)"
    summary: "Role `crypto-security-engineer` owning `providers/macos/crypto_ffi.ferro, providers/linux/crypto_ffi.ferro, providers/windows/cng_crypto_ffi.ferro, src/core/crypto/, +1 more`. Implements 6 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/07-remote-relay-mobile-and-security.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 6 requirements (ARC-021..REM-004)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, crypto-security-engineer, wp-06]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Zero reliance on 63 LOC pkg/secp256k1 or procedural 2D pkg/noise
      - "All RFC 8032 (Ed25519), RFC 7748 (X25519), and RFC 8439/9449 vectors pass"
      - Replayed or out-of-window E2E frames and skewed DPoP proofs are rejected fail-closed
      - "Verify: `ferro test tests/crypto/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-008
    title: "[WP-07] Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1)"
    summary: "Role `terminal-systems-engineer` owning `providers/macos/pty_ffi.ferro, providers/linux/pty_ffi.ferro, providers/windows/conpty_ffi.ferro, src/core/terminal/, +1 more`. Implements 23 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 23 requirements (NAT-001..NAT-055)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, terminal-systems-engineer, wp-07]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 23 NAT-* requirements (NAT-001..016, NAT-049..055) pass executable TCK and adversarial overflow/replay tests"
      - reset_and_replay detaches write_pty and reattaches on all exit paths
      - Zero query/reply sequence leakage into history snapshots
      - "Verify: `ferro test tests/terminal/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-009
    title: "[WP-08] Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1)"
    summary: "Role `media-native-engineer` owning `providers/macos/audio_speech_ffi.ferro, src/core/audio/, src/core/native_helpers/, tests/audio_native/`. Implements 22 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 22 requirements (NAT-017..NAT-048)."
    north_stars: [NS-2]
    tier: critical
    status: proposed
    horizon: next
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, media-native-engineer, wp-08]
    depends_on: [rm-001, rm-002]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 22 NAT-* requirements (NAT-017..028, NAT-039..048) pass unit and adversarial validation tests"
      - Microphone/speech permissions never prompt at app launch
      - Resource monitor enforces PID-reuse protection via start_time_ms across platforms
      - "Verify: `ferro test tests/audio_native/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-010
    title: "[WP-09] 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix"
    summary: "Role `di-build-engineer` owning `providers/common/contracts_bind.ferro, src/core/di/, tests/di/`. Implements 5 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md."
    rationale: "Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 5 requirements (ARC-006..CORE-042)."
    north_stars: [NS-1]
    tier: critical
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
    tags: [wave-1, di-build-engineer, wp-09]
    depends_on: [rm-001, rm-002, rm-003]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "ferro-architect governance --json reports 0 G001, G002, G003, and G004 violations"
      - Zero cross-OS symbol bleed verified across all 5 target locks
      - All provider shims pass null-Ptr / NUL-string / error-path audit
      - "Verify: `ferro check --json src/core/di/`"
      - "Verify: `ferro test tests/di/`"
      - "Verify: `ferro-architect governance --json`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 1: Isolated OS Provider Shims & Persistence Foundation"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-011
    title: "[WP-10] Control Plane Engine, 60 Commands, 27 Events & EffectWorker"
    summary: "Role `orchestration-engineer` owning `src/core/orchestration/, src/core/sync/, tests/orchestration/`. Implements 8 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 8 requirements (CORE-009..CORE-045)."
    north_stars: [NS-1]
    tier: north-star
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, orchestration-engineer, wp-10]
    depends_on: [rm-004, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Hung provider in turn lane never blocks Stop or worktree teardown lane
      - Restart with leased in-flight effects retires lost leases cleanly without blind replay
      - "All 60 commands and 27 events achieve 100% round-trip and adversarial precondition test coverage"
      - "Verify: `ferro check --json src/core/orchestration/ src/core/sync/`"
      - "Verify: `ferro test tests/orchestration/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-012
    title: "[WP-11] Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI"
    summary: "Role `api-auth-engineer` owning `src/core/transport/, src/core/auth/, src/app/cli/, tests/transport_auth/`. Implements 17 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 17 requirements (CORE-017..CORE-047)."
    north_stars: [NS-1]
    tier: north-star
    status: proposed
    horizon: next
    effort: M
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, api-auth-engineer, wp-11]
    depends_on: [rm-004, rm-005, rm-006, rm-007, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Compile-time exhaustive check fails if any WS RPC lacks an RBAC policy entry
      - "Canary secret injection across logs, events, traces, and errors yields 0 leaks"
      - "/api/assets/* blocks traversal and enforces nosniff + CSP sandboxing"
      - "Verify: `ferro check --json src/core/transport/ src/core/auth/ src/app/cli/`"
      - "Verify: `ferro test tests/transport_auth/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-013
    title: "[WP-12] Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK"
    summary: "Role `provider-platform-engineer` owning `src/core/providers/core/, src/core/providers/testing/, tests/providers_core/`. Implements 12 PRD requirements specified in docs/prd/02-providers-and-agent-protocols.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 12 requirements (PRV-001..PRV-021)."
    north_stars: [NS-2]
    tier: north-star
    status: proposed
    horizon: next
    effort: M
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, provider-platform-engineer, wp-12]
    depends_on: [rm-005, rm-006, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "run_agent_provider_tck passes against scripted fake covering streaming, approvals, cancel, crash, and malformed frames"
      - Malformed/unknown provider frames route cleanly to DeadLetterSink without killing session
      - Zero secret reads during harness discovery
      - "Verify: `ferro check --json src/core/providers/core/ src/core/providers/testing/`"
      - "Verify: `ferro test tests/providers_core/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-014
    title: "[WP-13] All 11 Built-In Agent Drivers & 10 ACP Registry Customizations"
    summary: "Role `agent-adapters-engineer` owning `src/core/providers/drivers/, tests/providers_drivers/`. Implements 7 PRD requirements specified in docs/prd/02-providers-and-agent-protocols.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 7 requirements (PRV-007..PRV-013)."
    north_stars: [NS-2]
    tier: north-star
    status: proposed
    horizon: next
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, agent-adapters-engineer, wp-13]
    depends_on: [rm-005, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - All 11 drivers and 10 ACP Registry entries pass deterministic scripted wire-replay tests
      - Every driver enforces strict binary allowlists and zero shell interpolation
      - OpenCode v1/v2 and Antigravity version gates reject unsupported versions cleanly
      - "Verify: `ferro check --json src/core/providers/drivers/`"
      - "Verify: `ferro test tests/providers_drivers/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-015
    title: "[WP-14] Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs"
    summary: "Role `git-worktree-engineer` owning `src/core/git/, src/core/review/, providers/macos/clonefile_ffi.ferro, tests/git_review/`. Implements 28 PRD requirements specified in docs/prd/03-git-worktrees-and-source-control.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 28 requirements (SCM-001..SCM-028)."
    north_stars: [NS-2]
    tier: north-star
    status: proposed
    horizon: next
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, git-worktree-engineer, wp-14]
    depends_on: [rm-004, rm-006, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Zero shell interpolation in any git invocation
      - sharedCheckoutGuard and checkout leases prevent concurrent ref-switch races
      - Pre-push/reference-transaction hook digest changes fail closed until re-approved
      - "Verify: `ferro check --json src/core/git/ src/core/review/`"
      - "Verify: `ferro test tests/git_review/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-016
    title: "[WP-15] Pull Request Service & All 9 Source Control Host Adapters"
    summary: "Role `scm-adapters-engineer` owning `src/core/source_control/, tests/scm_adapters/`. Implements 20 PRD requirements specified in docs/prd/03-git-worktrees-and-source-control.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 20 requirements (SCM-029..SCM-048)."
    north_stars: [NS-2]
    tier: north-star
    status: proposed
    horizon: next
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, scm-adapters-engineer, wp-15]
    depends_on: [rm-005, rm-006, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - All 9 adapters pass contract TCK with deterministic fixture servers
      - "URL credentials, query tokens, and auth token lines are scrubbed from all logs/errors"
      - Subagent PR watches are rejected fail-closed
      - "Verify: `ferro check --json src/core/source_control/`"
      - "Verify: `ferro test tests/scm_adapters/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-017
    title: "[WP-16] Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks"
    summary: "Role `integrations-engineer` owning `src/core/issues/, src/core/secrets/, src/core/workflows/, src/core/webhooks/, +1 more`. Implements 42 PRD requirements specified in docs/prd/05-integrations-issues-secrets-and-workflows.md."
    rationale: "Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 42 requirements (INT-001..INT-044)."
    north_stars: [NS-2]
    tier: very-important
    status: proposed
    horizon: next
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
    tags: [wave-2, integrations-engineer, wp-16]
    depends_on: [rm-004, rm-005, rm-006, rm-010]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 42 assigned INT-* requirements (with OS secret backends INT-017/INT-018 verified in WP-05) pass positive and adversarial security tests"
      - Removed secret providers clear all references cleanly; unresolved SecretReference fails loudly
      - Lifecycle scripts never receive unrelated OS keychain or secret store entries
      - "Verify: `ferro check --json src/core/issues/ src/core/secrets/ src/core/workflows/ src/core/webhooks/`"
      - "Verify: `ferro test tests/integrations/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-018
    title: "[WP-17] SSH & Tailscale Remote Transport (@ferro/remote-transport@1)"
    summary: "Role `remote-transport-engineer` owning `src/core/remote/, tests/remote/`. Implements 10 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md."
    rationale: "Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 10 requirements (NAT-029..NAT-038)."
    north_stars: [NS-3]
    tier: very-important
    status: proposed
    horizon: later
    effort: M
    impact: High
    confidence: High
    risk: Medium
    risk_note: "Cross-host networking, E2E relay crypto, and MCP/security boundary hardening."
    tags: [wave-3, remote-transport-engineer, wp-17]
    depends_on: [rm-005, rm-006, rm-012]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - All 10 NAT-029..038 requirements pass unit and loopback/mock SSH tests
      - Unknown or changed SSH host keys return HostKeyVerificationFailed fail-closed
      - All forwards bind exclusively to 127.0.0.1 with ExitOnForwardFailure=yes
      - "Verify: `ferro check --json src/core/remote/`"
      - "Verify: `ferro test tests/remote/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 3: Remote Transport, Relay, MCP Edge & Observability"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-019
    title: "[WP-18] Relay Server, WASM32 Edge Worker & Supporting Infra Services"
    summary: "Role `relay-infra-engineer` owning `src/relay/, providers/wasm32/, infra/, tests/relay/`. Implements 28 PRD requirements specified in docs/prd/07-remote-relay-mobile-and-security.md."
    rationale: "Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 28 requirements (REM-005..REM-032)."
    north_stars: [NS-3]
    tier: very-important
    status: proposed
    horizon: later
    effort: L
    impact: High
    confidence: High
    risk: Medium
    risk_note: "Cross-host networking, E2E relay crypto, and MCP/security boundary hardening."
    tags: [wave-3, relay-infra-engineer, wp-18]
    depends_on: [rm-007, rm-011, rm-012]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 28 REM-005..032 requirements pass adversarial redirect, DPoP, replay, and outage tests"
      - "Status plane shares zero DB, auth, secrets, or deploy pipeline with relay"
      - WASM32 relay worker validates via WebAssembly.validate() == true
      - "Verify: `ferro check --json src/relay/`"
      - "Verify: `ferro build --target wasm32 providers/wasm32/relay_worker.ferro -o /tmp/relay.wasm`"
      - "Verify: `ferro test tests/relay/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 3: Remote Transport, Relay, MCP Edge & Observability"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-020
    title: "[WP-19] Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security"
    summary: "Role `mcp-security-engineer` owning `src/mcp/, plugin/, src/core/security/, tests/mcp_security/`. Implements 12 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/07-remote-relay-mobile-and-security.md."
    rationale: "Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 12 requirements (ARC-002..REM-060)."
    north_stars: [NS-3]
    tier: very-important
    status: proposed
    horizon: later
    effort: M
    impact: High
    confidence: High
    risk: Medium
    risk_note: "Cross-host networking, E2E relay crypto, and MCP/security boundary hardening."
    tags: [wave-3, mcp-security-engineer, wp-19]
    depends_on: [rm-011, rm-012, rm-013, rm-017]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 12 requirements (ARC-002, REM-050..060) pass adversarial containment & bypass tests"
      - mcp-client token rejected on non-/mcp routes; guest tokens rejected on RPC/WS/MCP
      - CI clean-room grep finds 0 forbidden legacy trademarks
      - "Verify: `ferro check --json src/mcp/ src/core/security/`"
      - "Verify: `ferro test tests/mcp_security/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 3: Remote Transport, Relay, MCP Edge & Observability"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-021
    title: "[WP-20] Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle"
    summary: "Role `observability-engineer` owning `src/core/observability/, tests/observability/`. Implements 7 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 7 requirements (CORE-036..QA-019)."
    north_stars: [NS-3, NS-4]
    tier: very-important
    status: proposed
    horizon: later
    effort: S
    impact: High
    confidence: High
    risk: Medium
    risk_note: "Cross-host networking, E2E relay crypto, and MCP/security boundary hardening."
    tags: [wave-3, observability-engineer, wp-20]
    depends_on: [rm-011, rm-012]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "Canary secrets never appear in trace NDJSON, OTLP payloads, DLQ, or diagnostic bundles"
      - SIGUSR2 writes snapshot cleanly without terminating the daemon
      - "Noop, RingJsonl, and OtlpJson telemetry sinks all pass run_telemetry_tck"
      - "Verify: `ferro check --json src/core/observability/`"
      - "Verify: `ferro test tests/observability/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 3: Remote Transport, Relay, MCP Edge & Observability"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-022
    title: "[WP-21] Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes)"
    summary: "Role `ui-architect` owning `src/app/ui/, tests/ui_core/`. Implements 30 PRD requirements specified in docs/prd/06-desktop-web-and-tui-ui.md, docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 30 requirements (UI-001..QA-015)."
    north_stars: [NS-3]
    tier: north-star
    status: proposed
    horizon: later
    effort: L
    impact: High
    confidence: Medium
    risk: High
    risk_note: Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
    tags: [wave-4, ui-architect, wp-21]
    depends_on: [rm-011, rm-012, rm-013, rm-015, rm-016, rm-017, rm-021]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - Zero UiAuditVisitor violations across all 47 routes x 7 themes x modals/GenUI frames
      - "run_theme_tck passes >= 4.5:1 AA on all themes and >= 7:1 AAA on HighContrast"
      - "Zero Electron, React, or Node dependencies in UI core"
      - "Verify: `ferro check --json src/app/ui/`"
      - "Verify: `ferro test tests/ui_core/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-023
    title: "[WP-22] Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3)"
    summary: "Role `desktop-host-engineer` owning `hosts/macos-swiftui/, hosts/linux-gtk4-wayland/, hosts/windows-winui3/, providers/macos/shell_swiftui.ferro, +3 more`. Implements 5 PRD requirements specified in docs/prd/06-desktop-web-and-tui-ui.md."
    rationale: "Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 5 requirements (UI-029..UI-033)."
    north_stars: [NS-3]
    tier: north-star
    status: proposed
    horizon: later
    effort: S
    impact: High
    confidence: Medium
    risk: High
    risk_note: Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
    tags: [wave-4, desktop-host-engineer, wp-22]
    depends_on: [rm-008, rm-009, rm-012, rm-018, rm-020]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - macOS host launches with proper NSApplication bootstrap order (visible + active window)
      - Single-instance lock routes second launch URL to active window cleanly
      - Zero Electron/Chromium/Node bundled in desktop installers
      - "Verify: `ferro test tests/desktop_hosts/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-024
    title: "[WP-23] Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+)"
    summary: "Role `mobile-companion-engineer` owning `hosts/ios-swiftui/, hosts/android-compose/, tests/mobile_contracts/`. Implements 18 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/07-remote-relay-mobile-and-security.md."
    rationale: "Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 18 requirements (ARC-026..REM-049)."
    north_stars: [NS-3]
    tier: very-important
    status: proposed
    horizon: later
    effort: L
    impact: High
    confidence: Medium
    risk: High
    risk_note: Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
    tags: [wave-4, mobile-companion-engineer, wp-23]
    depends_on: [rm-008, rm-009, rm-012, rm-019, rm-020]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "All 18 requirements (ARC-026, REM-033..049) pass golden fixture and contract parity tests"
      - Works fully without any cloud account over LAN/Tailscale/self-hosted relay
      - "Ships forged-iron dark/light + High Contrast (>= 7:1) themes with Anti-AI-Slop compliance"
      - "Verify: `ferro test tests/mobile_contracts/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-025
    title: "[WP-24] All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite"
    summary: "Role `eval-tck-engineer` owning `evals/, tests/tck_suite/, tests/e2e/`. Implements 6 PRD requirements specified in docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 5 (Evals, Full TCK Sweep, Performance Budgets & Release Readiness): Port all 8 eval suites, execute full end-to-end & 14-scenario provider TCK matrix, verify binary/RSS/latency/startup budgets sequentially, and cut release artifacts with SHA256SUMS.txt and clean-room trademark verification. Covers 6 requirements (QA-001..QA-007)."
    north_stars: [NS-4]
    tier: very-important
    status: proposed
    horizon: later
    effort: S
    impact: High
    confidence: High
    risk: Low
    risk_note: Sequential performance/memory/binary-size budget verification required.
    tags: [wave-5, eval-tck-engineer, wp-24]
    depends_on: [rm-022, rm-023, rm-024]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "100% of concrete adapters pass their executable TCK"
      - "thread-search eval hits 100% exact pass rate; all 8 eval suites run cleanly"
      - Zero flaky sleep-based assertions anywhere in E2E suite
      - "Verify: `ferro test tests/tck_suite/`"
      - "Verify: `ferro test tests/e2e/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
  - id: rm-026
    title: "[WP-25] Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off"
    summary: "Role `release-perf-engineer` owning `dist/, bench/final/, docs/release/`. Implements 2 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md."
    rationale: "Wave 5 (Evals, Full TCK Sweep, Performance Budgets & Release Readiness): Port all 8 eval suites, execute full end-to-end & 14-scenario provider TCK matrix, verify binary/RSS/latency/startup budgets sequentially, and cut release artifacts with SHA256SUMS.txt and clean-room trademark verification. Covers 2 requirements (CORE-046..QA-020)."
    north_stars: [NS-4]
    tier: very-important
    status: proposed
    horizon: later
    effort: S
    impact: High
    confidence: High
    risk: Low
    risk_note: Sequential performance/memory/binary-size budget verification required.
    tags: [wave-5, release-perf-engineer, wp-25]
    depends_on: [rm-022, rm-023, rm-024]
    synergizes_with: []
    superseded_by: null
    exit_criteria:
      - "Every binary size, startup latency, p99 commit, and RSS budget passes non-regression thresholds"
      - SHA256SUMS.txt matches every emitted artifact cleanly
      - ferro-architect governance --json and verify --json return 0 violations across full repo
      - "Verify: `ferro-architect governance --json`"
      - "Verify: `ferro-architect verify --json`"
      - "Verify: `ferro test bench/final/`"
    revisit_trigger: null
    human_pin: false
    shipped_evidence: []
    github:
      issue: null
      pr: null
      milestone: "Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness"
      discussion: null
      project_item_id: null
    consensus:
      verdict: unanimous
      claude: "PRD & DAG verified"
      codex: Disjoint wave ownership verified
      antigravity: Full t3code sweep parity verified
    updated_at: 2026-12-30
```
