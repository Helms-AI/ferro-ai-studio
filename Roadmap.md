# Living Roadmap — `Helms-AI/ferro-ai-studio`

> Generated deterministically by **Northstar v0.3.0** from [Trajectory](Trajectory) and [Roadmap-Registry](Roadmap-Registry).
> **Last run:** `2026-12-30T19:45:17.571Z` · **Analyzed SHA:** `e89f324` · **Autonomy:** `full-auto` · **Peers:** `hybrid (Antigravity + Claude + Codex)`

## North Star Scorecard

| North Star | Objective | Progress | Shipped / Total | Active | Blocked | Health |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **NS-1** | Pure-Ferro Zero-Electron Control Plane | **0%** | 0/6 | 3 | 0 | `On Track` |
| **NS-2** | Full Agent, Git & Ecosystem Parity | **0%** | 0/11 | 0 | 0 | `On Track` |
| **NS-3** | Anti-AI-Slop Native UX & Remote Supervision | **0%** | 0/7 | 0 | 0 | `On Track` |
| **NS-4** | Swarm-Executable Verified Quality | **0%** | 0/4 | 1 | 0 | `On Track` |

## Summary & Delta Since Last Run

- **Totals:** 26 steps — 0 shipped, 0 in-progress, 3 ready, 0 blocked, 23 proposed, 0 incubator/deferred, 0 human-pinned.
- **Critical Path:** `rm-001` → `rm-004` → `rm-012` → `rm-021` → `rm-022` → `rm-025`
- **Ready / Unblocked Now:** `rm-001`, `rm-002`, `rm-003`

## Master Dependency Graph

Thick arrows (`==>`) trace the active **Critical Path**; solid arrows (`-->`) are hard prerequisites; dashed arrows (`-.->`) mark synergies. Click linked nodes to open their GitHub Issue.

```mermaid
flowchart LR
    classDef northStar fill:#FEF3C7,stroke:#D97706,stroke-width:3px,color:#78350F
    classDef shipped fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef inProgress fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef ready fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E
    classDef blocked fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    classDef proposed fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#1E293B
    classDef maybeLater fill:#F3E8FF,stroke:#9333EA,stroke-dasharray: 5 5,color:#581C87
    classDef moonshot fill:#FFEDD5,stroke:#EA580C,stroke-dasharray: 4 4,color:#7C2D12

    subgraph H_NOW["Horizon: Now"]
        rm_001["rm-001: WP-00 Repo Scaffold, Rulebook Hub, GitFlow &… (ready)"]:::ready
        rm_002["rm-002: WP-01 Core SPI Contracts, Branded IDs, Envelo… (ready)"]:::ready
        rm_003["rm-003: WP-02 Static Lint Policy, Governance Runner &… (ready)"]:::ready
    end

    subgraph H_NEXT["Horizon: Next"]
        rm_004["rm-004: WP-03 SQLite WAL + FTS5 Event Store Provider… (proposed)"]:::proposed
        rm_005["rm-005: WP-04 TLS 1.3, RFC 6455 WebSocket & Streaming… (proposed)"]:::proposed
        rm_006["rm-006: WP-05 Native OS Secret Store, Filesystem Watc… (proposed)"]:::proposed
        rm_007["rm-007: WP-06 Production E2E Crypto Provider & DPoP V… (proposed)"]:::proposed
        rm_008["rm-008: WP-07 Terminal, PTY, libghostty-vt & FFI Safe… (proposed)"]:::proposed
        rm_009["rm-009: WP-08 Audio/Speech Pipeline & Native Desktop… (proposed)"]:::proposed
        rm_010["rm-010: WP-09 6-Tier Compile-Time DI Wiring & Multi-T… (proposed)"]:::proposed
        rm_011(["rm-011: WP-10 Control Plane Engine, 60 Commands, 27 E… (proposed)"]):::northStar
        rm_012(["rm-012: WP-11 Transport API Server 285 WS, 74 HTTP, 2… (proposed)"]):::northStar
        rm_013(["rm-013: WP-12 Agent Provider Core, Event Normalizatio… (proposed)"]):::northStar
        rm_014(["rm-014: WP-13 All 11 Built-In Agent Drivers & 10 ACP… (proposed)"]):::northStar
        rm_015(["rm-015: WP-14 Git Engine, Worktrees, CoW Cache, Check… (proposed)"]):::northStar
        rm_016(["rm-016: WP-15 Pull Request Service & All 9 Source Con… (proposed)"]):::northStar
        rm_017["rm-017: WP-16 Issue Trackers Linear/Jira, Secret Reso… (proposed)"]:::proposed
    end

    subgraph H_LATER["Horizon: Later"]
        rm_018["rm-018: WP-17 SSH & Tailscale Remote Transport @ferro… (proposed)"]:::proposed
        rm_019["rm-019: WP-18 Relay Server, WASM32 Edge Worker & Supp… (proposed)"]:::proposed
        rm_020["rm-020: WP-19 Binary 3 MCP Adapter, Universal Plugin… (proposed)"]:::proposed
        rm_021["rm-021: WP-20 Telemetry, Trace/Stall Monitor, Health… (proposed)"]:::proposed
        rm_022(["rm-022: WP-21 Pure-Ferro MVU UI Core 47 Routes, 13 Pa… (proposed)"]):::northStar
        rm_023(["rm-023: WP-22 Native Desktop Hosts macOS SwiftUI, Lin… (proposed)"]):::northStar
        rm_024["rm-024: WP-23 Companion Native Mobile Apps iOS SwiftU… (proposed)"]:::proposed
        rm_025["rm-025: WP-24 All 8 Eval Suites, Full @ferro/* TCK Ma… (proposed)"]:::proposed
        rm_026["rm-026: WP-25 Final Performance Budgets, Multi-OS Rel… (proposed)"]:::proposed
    end

    subgraph NORTH_STARS["North Star Objectives"]
        NS_1(["NS-1: Pure-Ferro Zero-Electron Control Plane (0%)"]):::northStar
        NS_2(["NS-2: Full Agent, Git & Ecosystem Parity (0%)"]):::northStar
        NS_3(["NS-3: Anti-AI-Slop Native UX & Remote Supervi… (0%)"]):::northStar
        NS_4(["NS-4: Swarm-Executable Verified Quality (0%)"]):::northStar
    end

    rm_001 ==> rm_004
    rm_002 --> rm_004
    rm_001 --> rm_005
    rm_002 --> rm_005
    rm_001 --> rm_006
    rm_002 --> rm_006
    rm_001 --> rm_007
    rm_002 --> rm_007
    rm_001 --> rm_008
    rm_002 --> rm_008
    rm_001 --> rm_009
    rm_002 --> rm_009
    rm_001 --> rm_010
    rm_002 --> rm_010
    rm_003 --> rm_010
    rm_004 --> rm_011
    rm_010 --> rm_011
    rm_004 ==> rm_012
    rm_005 --> rm_012
    rm_006 --> rm_012
    rm_007 --> rm_012
    rm_010 --> rm_012
    rm_005 --> rm_013
    rm_006 --> rm_013
    rm_010 --> rm_013
    rm_005 --> rm_014
    rm_010 --> rm_014
    rm_004 --> rm_015
    rm_006 --> rm_015
    rm_010 --> rm_015
    rm_005 --> rm_016
    rm_006 --> rm_016
    rm_010 --> rm_016
    rm_004 --> rm_017
    rm_005 --> rm_017
    rm_006 --> rm_017
    rm_010 --> rm_017
    rm_005 --> rm_018
    rm_006 --> rm_018
    rm_012 --> rm_018
    rm_007 --> rm_019
    rm_011 --> rm_019
    rm_012 --> rm_019
    rm_011 --> rm_020
    rm_012 --> rm_020
    rm_013 --> rm_020
    rm_017 --> rm_020
    rm_011 --> rm_021
    rm_012 ==> rm_021
    rm_011 --> rm_022
    rm_012 --> rm_022
    rm_013 --> rm_022
    rm_015 --> rm_022
    rm_016 --> rm_022
    rm_017 --> rm_022
    rm_021 ==> rm_022
    rm_008 --> rm_023
    rm_009 --> rm_023
    rm_012 --> rm_023
    rm_018 --> rm_023
    rm_020 --> rm_023
    rm_008 --> rm_024
    rm_009 --> rm_024
    rm_012 --> rm_024
    rm_019 --> rm_024
    rm_020 --> rm_024
    rm_022 ==> rm_025
    rm_023 --> rm_025
    rm_024 --> rm_025
    rm_022 --> rm_026
    rm_023 --> rm_026
    rm_024 --> rm_026
    rm_011 -.-> NS_1
    rm_012 ==> NS_1
    rm_013 -.-> NS_2
    rm_014 -.-> NS_2
    rm_015 -.-> NS_2
    rm_016 -.-> NS_2
    rm_022 ==> NS_3
    rm_023 -.-> NS_3
    rm_025 ==> NS_4
    rm_026 -.-> NS_4
    click rm_001 "https://github.com/Helms-AI/ferro-ai-studio/issues/1" "Open Issue #1"
    click rm_002 "https://github.com/Helms-AI/ferro-ai-studio/issues/2" "Open Issue #2"
    click rm_003 "https://github.com/Helms-AI/ferro-ai-studio/issues/3" "Open Issue #3"
    click rm_004 "https://github.com/Helms-AI/ferro-ai-studio/issues/4" "Open Issue #4"
    click rm_005 "https://github.com/Helms-AI/ferro-ai-studio/issues/5" "Open Issue #5"
    click rm_006 "https://github.com/Helms-AI/ferro-ai-studio/issues/6" "Open Issue #6"
    click rm_007 "https://github.com/Helms-AI/ferro-ai-studio/issues/7" "Open Issue #7"
    click rm_008 "https://github.com/Helms-AI/ferro-ai-studio/issues/8" "Open Issue #8"
    click rm_009 "https://github.com/Helms-AI/ferro-ai-studio/issues/9" "Open Issue #9"
    click rm_010 "https://github.com/Helms-AI/ferro-ai-studio/issues/10" "Open Issue #10"
    click rm_011 "https://github.com/Helms-AI/ferro-ai-studio/issues/11" "Open Issue #11"
    click rm_012 "https://github.com/Helms-AI/ferro-ai-studio/issues/12" "Open Issue #12"
    click rm_013 "https://github.com/Helms-AI/ferro-ai-studio/issues/13" "Open Issue #13"
    click rm_014 "https://github.com/Helms-AI/ferro-ai-studio/issues/14" "Open Issue #14"
    click rm_015 "https://github.com/Helms-AI/ferro-ai-studio/issues/15" "Open Issue #15"
    click rm_016 "https://github.com/Helms-AI/ferro-ai-studio/issues/16" "Open Issue #16"
    click rm_017 "https://github.com/Helms-AI/ferro-ai-studio/issues/17" "Open Issue #17"
    click rm_018 "https://github.com/Helms-AI/ferro-ai-studio/issues/18" "Open Issue #18"
    click rm_019 "https://github.com/Helms-AI/ferro-ai-studio/issues/19" "Open Issue #19"
    click rm_020 "https://github.com/Helms-AI/ferro-ai-studio/issues/20" "Open Issue #20"
    click rm_021 "https://github.com/Helms-AI/ferro-ai-studio/issues/21" "Open Issue #21"
    click rm_022 "https://github.com/Helms-AI/ferro-ai-studio/issues/22" "Open Issue #22"
    click rm_023 "https://github.com/Helms-AI/ferro-ai-studio/issues/23" "Open Issue #23"
    click rm_024 "https://github.com/Helms-AI/ferro-ai-studio/issues/24" "Open Issue #24"
    click rm_025 "https://github.com/Helms-AI/ferro-ai-studio/issues/25" "Open Issue #25"
    click rm_026 "https://github.com/Helms-AI/ferro-ai-studio/issues/26" "Open Issue #26"
```

## Impact vs. Effort Matrix

```mermaid
quadrantChart
    title Impact vs Effort Matrix (Active & Deferred Steps)
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 North Star Bets
    quadrant-2 Quick Wins
    quadrant-3 Fill-Ins / Maybe Later
    quadrant-4 Reconsider / Break Down
    "rm-001 WP-00 Repo Scaffold,…": [0.5, 0.63]
    "rm-002 WP-01 Core SPI Contr…": [0.5, 0.63]
    "rm-003 WP-02 Static Lint Po…": [0.5, 0.63]
    "rm-004 WP-03 SQLite WAL + F…": [0.5, 0.63]
    "rm-005 WP-04 TLS 1.3, RFC 6…": [0.3, 0.63]
    "rm-006 WP-05 Native OS Secr…": [0.3, 0.63]
    "rm-007 WP-06 Production E2E…": [0.3, 0.63]
    "rm-008 WP-07 Terminal, PTY,…": [0.7, 0.63]
    "rm-009 WP-08 Audio/Speech P…": [0.7, 0.63]
    "rm-010 WP-09 6-Tier Compile…": [0.3, 0.63]
    "rm-011 WP-10 Control Plane…": [0.3, 0.63]
    "rm-012 WP-11 Transport API…": [0.5, 0.63]
    "rm-013 WP-12 Agent Provider…": [0.5, 0.63]
    "rm-014 WP-13 All 11 Built-I…": [0.3, 0.63]
    "rm-015 WP-14 Git Engine, Wo…": [0.7, 0.63]
    "rm-016 WP-15 Pull Request S…": [0.7, 0.63]
    "rm-017 WP-16 Issue Trackers…": [0.7, 0.63]
    "rm-018 WP-17 SSH & Tailscal…": [0.5, 0.63]
    "rm-019 WP-18 Relay Server,…": [0.7, 0.63]
    "rm-020 WP-19 Binary 3 MCP A…": [0.5, 0.63]
```

## Roadmap Catalog by Horizon

### Horizon: Now (Active Focus)

| ID | Step | Tier | Status | Effort / Impact | Risk | Depends On | GitHub | Pin |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| `rm-001` | **[WP-00] Repo Scaffold, Rulebook Hub, GitFlow & Thin-Caller CI** | `! critical` | `◎ ready` | `M` / `High` | `Low` | — | [#1](https://github.com/Helms-AI/ferro-ai-studio/issues/1) · Milestone: `Wave 0: Bootstrap, Governance & Core Contracts` | — |
| `rm-002` | **[WP-01] Core SPI Contracts, Branded IDs, Envelope & 9-Stage Guarded Pipeline** | `! critical` | `◎ ready` | `M` / `High` | `Low` | — | [#2](https://github.com/Helms-AI/ferro-ai-studio/issues/2) · Milestone: `Wave 0: Bootstrap, Governance & Core Contracts` | — |
| `rm-003` | **[WP-02] Static Lint Policy, Governance Runner & CI Perf Harness Skeleton** | `! critical` | `◎ ready` | `M` / `High` | `Low` | — | [#3](https://github.com/Helms-AI/ferro-ai-studio/issues/3) · Milestone: `Wave 0: Bootstrap, Governance & Core Contracts` | — |

<details>
<summary><strong><code>rm-001</code> — [WP-00] Repo Scaffold, Rulebook Hub, GitFlow & Thin-Caller CI</strong> (critical · ready · consensus: <code>unanimous</code>)</summary>

Role `release-infra-engineer` owning `VERSION, CHANGELOG.md, workspace.ferro, plugger.lock.example, +2 more`. Implements 9 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-1):** Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 9 requirements (ARC-001..QA-023).
- **Confidence:** `High` · **Risk:** `Low` — Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
- **Tags:** `wave-0`, `release-infra-engineer`, `wp-00`
- **Exit Criteria:**
  - [ ] Exactly one workflow file exists under .github/workflows/ with zero inline steps or run blocks
  - [ ] node .rules/sync.mjs --check exits 0
  - [ ] Zero forbidden pattern-catalog words and zero legacy product names in scaffold files
  - [ ] plugger.lock.example specifies schema_version 1 across all 5 canonical targets
  - [ ] Verify: `node .rules/sync.mjs --check`
  - [ ] Verify: `node ../ferro-workflows/scripts/workflow-policy-guard.mjs --dir .github/workflows --profile desktop --json`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-002</code> — [WP-01] Core SPI Contracts, Branded IDs, Envelope & 9-Stage Guarded Pipeline</strong> (critical · ready · consensus: <code>unanimous</code>)</summary>

Role `core-architect` owning `src/core/contracts/, src/core/model/, src/core/pipeline/, tests/contracts/`. Implements 11 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md.

- **North Star Alignment (NS-1):** Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 11 requirements (ARC-004..CORE-004).
- **Confidence:** `High` · **Risk:** `Low` — Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
- **Tags:** `wave-0`, `core-architect`, `wp-01`
- **Exit Criteria:**
  - [ ] ferro check --json src/core/ passes with 0 errors and 0 cross-namespace pub const str exports
  - [ ] Cross-ID assignment tests fail compilation as expected
  - [ ] Adversarial pipeline tests confirm bad schema, invalid UTF-8, oversized payload, XSS HTML, and canary secrets route to DeadLetterSink with zero leak
  - [ ] Duplicate idempotency_key replays sealed reply without re-execution
  - [ ] Verify: `ferro check --json src/core/`
  - [ ] Verify: `ferro test tests/contracts/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-003</code> — [WP-02] Static Lint Policy, Governance Runner & CI Perf Harness Skeleton</strong> (critical · ready · consensus: <code>unanimous</code>)</summary>

Role `qa-governance-engineer` owning `src/core/qa/, tests/governance/, bench/`. Implements 10 PRD requirements specified in docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-1, NS-4):** Wave 0 (Bootstrap, Governance & Core Contracts): Establish repository scaffolding, Rulebook/CI thin-caller gates, branded zero-vtable SPI contracts, canonical StudioEnvelope/9-stage guarded pipeline, and static QA/lint harness. Covers 10 requirements (QA-005..QA-024).
- **Confidence:** `High` · **Risk:** `Low` — Requires clean thin-caller workflow alignment with Helms-AI/ferro-workflows.
- **Tags:** `wave-0`, `qa-governance-engineer`, `wp-02`
- **Exit Criteria:**
  - [ ] All 40 lint rules (L001-L040) have at least 1 passing and 1 failing fixture test
  - [ ] Governance gate fails closed on mismatched lockfile SHA-256 fixtures
  - [ ] Benchmark runner executes sequentially and reads CI env var for runner threshold selection
  - [ ] Verify: `ferro check --json src/core/qa/`
  - [ ] Verify: `ferro test tests/governance/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

### Horizon: Next

| ID | Step | Tier | Status | Effort / Impact | Risk | Depends On | GitHub | Pin |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| `rm-004` | **[WP-03] SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1)** | `! critical` | `◇ proposed` | `M` / `High` | `Medium` | `rm-001`, `rm-002` | [#4](https://github.com/Helms-AI/ferro-ai-studio/issues/4) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-005` | **[WP-04] TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes** | `! critical` | `◇ proposed` | `S` / `High` | `Medium` | `rm-001`, `rm-002` | [#5](https://github.com/Helms-AI/ferro-ai-studio/issues/5) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-006` | **[WP-05] Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS** | `! critical` | `◇ proposed` | `S` / `High` | `Medium` | `rm-001`, `rm-002` | [#6](https://github.com/Helms-AI/ferro-ai-studio/issues/6) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-007` | **[WP-06] Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1)** | `! critical` | `◇ proposed` | `S` / `High` | `Medium` | `rm-001`, `rm-002` | [#7](https://github.com/Helms-AI/ferro-ai-studio/issues/7) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-008` | **[WP-07] Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1)** | `! critical` | `◇ proposed` | `L` / `High` | `Medium` | `rm-001`, `rm-002` | [#8](https://github.com/Helms-AI/ferro-ai-studio/issues/8) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-009` | **[WP-08] Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1)** | `! critical` | `◇ proposed` | `L` / `High` | `Medium` | `rm-001`, `rm-002` | [#9](https://github.com/Helms-AI/ferro-ai-studio/issues/9) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-010` | **[WP-09] 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix** | `! critical` | `◇ proposed` | `S` / `High` | `Medium` | `rm-001`, `rm-002`, `rm-003` | [#10](https://github.com/Helms-AI/ferro-ai-studio/issues/10) · Milestone: `Wave 1: Isolated OS Provider Shims & Persistence Foundation` | — |
| `rm-011` | **[WP-10] Control Plane Engine, 60 Commands, 27 Events & EffectWorker** | `★ north-star` | `◇ proposed` | `S` / `High` | `Medium` | `rm-004`, `rm-010` | [#11](https://github.com/Helms-AI/ferro-ai-studio/issues/11) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-012` | **[WP-11] Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI** | `★ north-star` | `◇ proposed` | `M` / `High` | `Medium` | `rm-004`, `rm-005`, `rm-006`, `rm-007`, `rm-010` | [#12](https://github.com/Helms-AI/ferro-ai-studio/issues/12) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-013` | **[WP-12] Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK** | `★ north-star` | `◇ proposed` | `M` / `High` | `Medium` | `rm-005`, `rm-006`, `rm-010` | [#13](https://github.com/Helms-AI/ferro-ai-studio/issues/13) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-014` | **[WP-13] All 11 Built-In Agent Drivers & 10 ACP Registry Customizations** | `★ north-star` | `◇ proposed` | `S` / `High` | `Medium` | `rm-005`, `rm-010` | [#14](https://github.com/Helms-AI/ferro-ai-studio/issues/14) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-015` | **[WP-14] Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs** | `★ north-star` | `◇ proposed` | `L` / `High` | `Medium` | `rm-004`, `rm-006`, `rm-010` | [#15](https://github.com/Helms-AI/ferro-ai-studio/issues/15) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-016` | **[WP-15] Pull Request Service & All 9 Source Control Host Adapters** | `★ north-star` | `◇ proposed` | `L` / `High` | `Medium` | `rm-005`, `rm-006`, `rm-010` | [#16](https://github.com/Helms-AI/ferro-ai-studio/issues/16) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |
| `rm-017` | **[WP-16] Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks** | `▲ very-important` | `◇ proposed` | `L` / `High` | `Medium` | `rm-004`, `rm-005`, `rm-006`, `rm-010` | [#17](https://github.com/Helms-AI/ferro-ai-studio/issues/17) · Milestone: `Wave 2: Control Plane, Agent Providers, Git/SCM & Integrations` | — |

<details>
<summary><strong><code>rm-004</code> — [WP-03] SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1)</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `sqlite-engineer` owning `providers/common/sqlite/, providers/macos/sqlite_ffi.ferro, providers/linux/sqlite_ffi.ferro, providers/windows/sqlite_ffi.ferro, +1 more`. Implements 9 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 9 requirements (ARC-015..CORE-044).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `sqlite-engineer`, `wp-03`
- **Exit Criteria:**
  - [ ] Zero dependency on 66 LOC ferro/pkg/bsqlite
  - [ ] Forced crash mid-commit leaves zero partial event, projection, receipt, or outbox rows
  - [ ] All 71 tables, 2 FTS5 tables, and 13 triggers match migration manifest cleanly
  - [ ] CJK + accented Latin + ASCII search returns accurate ranked hits
  - [ ] Verify: `ferro check --json providers/common/sqlite/`
  - [ ] Verify: `ferro test tests/event_store/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-005</code> — [WP-04] TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `systems-net-engineer` owning `providers/macos/tls_ws_ffi.ferro, providers/macos/stdio_pipe_ffi.ferro, providers/linux/tls_ws_ffi.ferro, providers/linux/stdio_pipe_ffi.ferro, +3 more`. Implements 5 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/02-providers-and-agent-protocols.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 5 requirements (ARC-016..PRV-004).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `systems-net-engineer`, `wp-04`
- **Exit Criteria:**
  - [ ] Zero reliance on std/ws.blood (workspace diagnostics)
  - [ ] Bidirectional pipe streams token deltas in real time and delivers interactive permission replies without /tmp batch files
  - [ ] All returned native pointers are null-checked and freed on every exit path
  - [ ] Verify: `ferro test tests/net_pipes/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-006</code> — [WP-05] Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `os-integration-engineer` owning `providers/macos/keychain_ffi.ferro, providers/macos/fsevents_ffi.ferro, providers/macos/unix_ipc_ffi.ferro, providers/linux/libsecret_ffi.ferro, +6 more`. Implements 8 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/05-integrations-issues-secrets-and-workflows.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 8 requirements (ARC-018..INT-018).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `os-integration-engineer`, `wp-05`
- **Exit Criteria:**
  - [ ] Passes run_secret_store_tck, run_fs_watch_tck, and run_ipc_tck against real OS backends
  - [ ] Rejects UNC/NTLM paths (\\ and //) fail-closed from agent inputs
  - [ ] Zero find/ls shell-outs anywhere in directory traversal code
  - [ ] Verify: `ferro test tests/os_seams/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-007</code> — [WP-06] Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1)</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `crypto-security-engineer` owning `providers/macos/crypto_ffi.ferro, providers/linux/crypto_ffi.ferro, providers/windows/cng_crypto_ffi.ferro, src/core/crypto/, +1 more`. Implements 6 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/07-remote-relay-mobile-and-security.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 6 requirements (ARC-021..REM-004).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `crypto-security-engineer`, `wp-06`
- **Exit Criteria:**
  - [ ] Zero reliance on 63 LOC pkg/secp256k1 or procedural 2D pkg/noise
  - [ ] All RFC 8032 (Ed25519), RFC 7748 (X25519), and RFC 8439/9449 vectors pass
  - [ ] Replayed or out-of-window E2E frames and skewed DPoP proofs are rejected fail-closed
  - [ ] Verify: `ferro test tests/crypto/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-008</code> — [WP-07] Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1)</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `terminal-systems-engineer` owning `providers/macos/pty_ffi.ferro, providers/linux/pty_ffi.ferro, providers/windows/conpty_ffi.ferro, src/core/terminal/, +1 more`. Implements 23 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 23 requirements (NAT-001..NAT-055).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `terminal-systems-engineer`, `wp-07`
- **Exit Criteria:**
  - [ ] All 23 NAT-* requirements (NAT-001..016, NAT-049..055) pass executable TCK and adversarial overflow/replay tests
  - [ ] reset_and_replay detaches write_pty and reattaches on all exit paths
  - [ ] Zero query/reply sequence leakage into history snapshots
  - [ ] Verify: `ferro test tests/terminal/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-009</code> — [WP-08] Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1)</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `media-native-engineer` owning `providers/macos/audio_speech_ffi.ferro, src/core/audio/, src/core/native_helpers/, tests/audio_native/`. Implements 22 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md.

- **North Star Alignment (NS-2):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 22 requirements (NAT-017..NAT-048).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `media-native-engineer`, `wp-08`
- **Exit Criteria:**
  - [ ] All 22 NAT-* requirements (NAT-017..028, NAT-039..048) pass unit and adversarial validation tests
  - [ ] Microphone/speech permissions never prompt at app launch
  - [ ] Resource monitor enforces PID-reuse protection via start_time_ms across platforms
  - [ ] Verify: `ferro test tests/audio_native/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-010</code> — [WP-09] 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix</strong> (critical · proposed · consensus: <code>unanimous</code>)</summary>

Role `di-build-engineer` owning `providers/common/contracts_bind.ferro, src/core/di/, tests/di/`. Implements 5 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/01-core-control-plane-and-orchestration.md.

- **North Star Alignment (NS-1):** Wave 1 (Isolated OS Provider Shims & Persistence Foundation): Implement all isolated providers/<os>/ FFI shims closing Wave 1 gaps: SQLite WAL+FTS5, TLS 1.3 + RFC 6455 WS, streaming stdio pipes, Keychain/libsecret/DPAPI, FSEvents/inotify/ReadDirectoryChangesW, AF_UNIX/Named Pipes, E2E crypto, PTY/libghostty-vt, audio/speech, native desktop helpers, and 6-tier DI wiring. Covers 5 requirements (ARC-006..CORE-042).
- **Confidence:** `High` · **Risk:** `Medium` — Native OS FFI isolation boundaries must pass ferro-architect G002/G003/G004.
- **Tags:** `wave-1`, `di-build-engineer`, `wp-09`
- **Exit Criteria:**
  - [ ] ferro-architect governance --json reports 0 G001, G002, G003, and G004 violations
  - [ ] Zero cross-OS symbol bleed verified across all 5 target locks
  - [ ] All provider shims pass null-Ptr / NUL-string / error-path audit
  - [ ] Verify: `ferro check --json src/core/di/`
  - [ ] Verify: `ferro test tests/di/`
  - [ ] Verify: `ferro-architect governance --json`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-011</code> — [WP-10] Control Plane Engine, 60 Commands, 27 Events & EffectWorker</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `orchestration-engineer` owning `src/core/orchestration/, src/core/sync/, tests/orchestration/`. Implements 8 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md.

- **North Star Alignment (NS-1):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 8 requirements (CORE-009..CORE-045).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `orchestration-engineer`, `wp-10`
- **Exit Criteria:**
  - [ ] Hung provider in turn lane never blocks Stop or worktree teardown lane
  - [ ] Restart with leased in-flight effects retires lost leases cleanly without blind replay
  - [ ] All 60 commands and 27 events achieve 100% round-trip and adversarial precondition test coverage
  - [ ] Verify: `ferro check --json src/core/orchestration/ src/core/sync/`
  - [ ] Verify: `ferro test tests/orchestration/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-012</code> — [WP-11] Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `api-auth-engineer` owning `src/core/transport/, src/core/auth/, src/app/cli/, tests/transport_auth/`. Implements 17 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md.

- **North Star Alignment (NS-1):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 17 requirements (CORE-017..CORE-047).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `api-auth-engineer`, `wp-11`
- **Exit Criteria:**
  - [ ] Compile-time exhaustive check fails if any WS RPC lacks an RBAC policy entry
  - [ ] Canary secret injection across logs, events, traces, and errors yields 0 leaks
  - [ ] /api/assets/* blocks traversal and enforces nosniff + CSP sandboxing
  - [ ] Verify: `ferro check --json src/core/transport/ src/core/auth/ src/app/cli/`
  - [ ] Verify: `ferro test tests/transport_auth/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-013</code> — [WP-12] Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `provider-platform-engineer` owning `src/core/providers/core/, src/core/providers/testing/, tests/providers_core/`. Implements 12 PRD requirements specified in docs/prd/02-providers-and-agent-protocols.md.

- **North Star Alignment (NS-2):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 12 requirements (PRV-001..PRV-021).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `provider-platform-engineer`, `wp-12`
- **Exit Criteria:**
  - [ ] run_agent_provider_tck passes against scripted fake covering streaming, approvals, cancel, crash, and malformed frames
  - [ ] Malformed/unknown provider frames route cleanly to DeadLetterSink without killing session
  - [ ] Zero secret reads during harness discovery
  - [ ] Verify: `ferro check --json src/core/providers/core/ src/core/providers/testing/`
  - [ ] Verify: `ferro test tests/providers_core/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-014</code> — [WP-13] All 11 Built-In Agent Drivers & 10 ACP Registry Customizations</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `agent-adapters-engineer` owning `src/core/providers/drivers/, tests/providers_drivers/`. Implements 7 PRD requirements specified in docs/prd/02-providers-and-agent-protocols.md.

- **North Star Alignment (NS-2):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 7 requirements (PRV-007..PRV-013).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `agent-adapters-engineer`, `wp-13`
- **Exit Criteria:**
  - [ ] All 11 drivers and 10 ACP Registry entries pass deterministic scripted wire-replay tests
  - [ ] Every driver enforces strict binary allowlists and zero shell interpolation
  - [ ] OpenCode v1/v2 and Antigravity version gates reject unsupported versions cleanly
  - [ ] Verify: `ferro check --json src/core/providers/drivers/`
  - [ ] Verify: `ferro test tests/providers_drivers/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-015</code> — [WP-14] Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `git-worktree-engineer` owning `src/core/git/, src/core/review/, providers/macos/clonefile_ffi.ferro, tests/git_review/`. Implements 28 PRD requirements specified in docs/prd/03-git-worktrees-and-source-control.md.

- **North Star Alignment (NS-2):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 28 requirements (SCM-001..SCM-028).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `git-worktree-engineer`, `wp-14`
- **Exit Criteria:**
  - [ ] Zero shell interpolation in any git invocation
  - [ ] sharedCheckoutGuard and checkout leases prevent concurrent ref-switch races
  - [ ] Pre-push/reference-transaction hook digest changes fail closed until re-approved
  - [ ] Verify: `ferro check --json src/core/git/ src/core/review/`
  - [ ] Verify: `ferro test tests/git_review/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-016</code> — [WP-15] Pull Request Service & All 9 Source Control Host Adapters</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `scm-adapters-engineer` owning `src/core/source_control/, tests/scm_adapters/`. Implements 20 PRD requirements specified in docs/prd/03-git-worktrees-and-source-control.md.

- **North Star Alignment (NS-2):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 20 requirements (SCM-029..SCM-048).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `scm-adapters-engineer`, `wp-15`
- **Exit Criteria:**
  - [ ] All 9 adapters pass contract TCK with deterministic fixture servers
  - [ ] URL credentials, query tokens, and auth token lines are scrubbed from all logs/errors
  - [ ] Subagent PR watches are rejected fail-closed
  - [ ] Verify: `ferro check --json src/core/source_control/`
  - [ ] Verify: `ferro test tests/scm_adapters/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-017</code> — [WP-16] Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `integrations-engineer` owning `src/core/issues/, src/core/secrets/, src/core/workflows/, src/core/webhooks/, +1 more`. Implements 42 PRD requirements specified in docs/prd/05-integrations-issues-secrets-and-workflows.md.

- **North Star Alignment (NS-2):** Wave 2 (Control Plane, Agent Providers, Git/SCM & Integrations): Build the pure-Ferro orchestration core (60 commands, 27 events, EffectWorker), 385-endpoint transport/auth/CLI server, @ferro/agent-provider@1 + all 11 built-in drivers + 10 ACP Registry agents, Git/worktree/checkpoint engine, all 9 SCM host adapters, Linear/Jira issue trackers, 1Password secret resolver, workflows, webhooks, and lifecycle hooks. Covers 42 requirements (INT-001..INT-044).
- **Confidence:** `High` · **Risk:** `Medium` — Large pure-Ferro feature scope; keep contracts strictly typed with zero vtables.
- **Tags:** `wave-2`, `integrations-engineer`, `wp-16`
- **Exit Criteria:**
  - [ ] All 42 assigned INT-* requirements (with OS secret backends INT-017/INT-018 verified in WP-05) pass positive and adversarial security tests
  - [ ] Removed secret providers clear all references cleanly; unresolved SecretReference fails loudly
  - [ ] Lifecycle scripts never receive unrelated OS keychain or secret store entries
  - [ ] Verify: `ferro check --json src/core/issues/ src/core/secrets/ src/core/workflows/ src/core/webhooks/`
  - [ ] Verify: `ferro test tests/integrations/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

### Horizon: Later

| ID | Step | Tier | Status | Effort / Impact | Risk | Depends On | GitHub | Pin |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| `rm-018` | **[WP-17] SSH & Tailscale Remote Transport (@ferro/remote-transport@1)** | `▲ very-important` | `◇ proposed` | `M` / `High` | `Medium` | `rm-005`, `rm-006`, `rm-012` | [#18](https://github.com/Helms-AI/ferro-ai-studio/issues/18) · Milestone: `Wave 3: Remote Transport, Relay, MCP Edge & Observability` | — |
| `rm-019` | **[WP-18] Relay Server, WASM32 Edge Worker & Supporting Infra Services** | `▲ very-important` | `◇ proposed` | `L` / `High` | `Medium` | `rm-007`, `rm-011`, `rm-012` | [#19](https://github.com/Helms-AI/ferro-ai-studio/issues/19) · Milestone: `Wave 3: Remote Transport, Relay, MCP Edge & Observability` | — |
| `rm-020` | **[WP-19] Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security** | `▲ very-important` | `◇ proposed` | `M` / `High` | `Medium` | `rm-011`, `rm-012`, `rm-013`, `rm-017` | [#20](https://github.com/Helms-AI/ferro-ai-studio/issues/20) · Milestone: `Wave 3: Remote Transport, Relay, MCP Edge & Observability` | — |
| `rm-021` | **[WP-20] Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle** | `▲ very-important` | `◇ proposed` | `S` / `High` | `Medium` | `rm-011`, `rm-012` | [#21](https://github.com/Helms-AI/ferro-ai-studio/issues/21) · Milestone: `Wave 3: Remote Transport, Relay, MCP Edge & Observability` | — |
| `rm-022` | **[WP-21] Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes)** | `★ north-star` | `◇ proposed` | `L` / `High` | `High` | `rm-011`, `rm-012`, `rm-013`, `rm-015`, `rm-016`, `rm-017`, `rm-021` | [#22](https://github.com/Helms-AI/ferro-ai-studio/issues/22) · Milestone: `Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions` | — |
| `rm-023` | **[WP-22] Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3)** | `★ north-star` | `◇ proposed` | `S` / `High` | `High` | `rm-008`, `rm-009`, `rm-012`, `rm-018`, `rm-020` | [#23](https://github.com/Helms-AI/ferro-ai-studio/issues/23) · Milestone: `Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions` | — |
| `rm-024` | **[WP-23] Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+)** | `▲ very-important` | `◇ proposed` | `L` / `High` | `High` | `rm-008`, `rm-009`, `rm-012`, `rm-019`, `rm-020` | [#24](https://github.com/Helms-AI/ferro-ai-studio/issues/24) · Milestone: `Wave 4: Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions` | — |
| `rm-025` | **[WP-24] All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite** | `▲ very-important` | `◇ proposed` | `S` / `High` | `Low` | `rm-022`, `rm-023`, `rm-024` | [#25](https://github.com/Helms-AI/ferro-ai-studio/issues/25) · Milestone: `Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness` | — |
| `rm-026` | **[WP-25] Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off** | `▲ very-important` | `◇ proposed` | `S` / `High` | `Low` | `rm-022`, `rm-023`, `rm-024` | [#26](https://github.com/Helms-AI/ferro-ai-studio/issues/26) · Milestone: `Wave 5: Evals, Full TCK Sweep, Performance Budgets & Release Readiness` | — |

<details>
<summary><strong><code>rm-018</code> — [WP-17] SSH & Tailscale Remote Transport (@ferro/remote-transport@1)</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `remote-transport-engineer` owning `src/core/remote/, tests/remote/`. Implements 10 PRD requirements specified in docs/prd/04-terminal-pty-and-native-bridges.md.

- **North Star Alignment (NS-3):** Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 10 requirements (NAT-029..NAT-038).
- **Confidence:** `High` · **Risk:** `Medium` — Cross-host networking, E2E relay crypto, and MCP/security boundary hardening.
- **Tags:** `wave-3`, `remote-transport-engineer`, `wp-17`
- **Exit Criteria:**
  - [ ] All 10 NAT-029..038 requirements pass unit and loopback/mock SSH tests
  - [ ] Unknown or changed SSH host keys return HostKeyVerificationFailed fail-closed
  - [ ] All forwards bind exclusively to 127.0.0.1 with ExitOnForwardFailure=yes
  - [ ] Verify: `ferro check --json src/core/remote/`
  - [ ] Verify: `ferro test tests/remote/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-019</code> — [WP-18] Relay Server, WASM32 Edge Worker & Supporting Infra Services</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `relay-infra-engineer` owning `src/relay/, providers/wasm32/, infra/, tests/relay/`. Implements 28 PRD requirements specified in docs/prd/07-remote-relay-mobile-and-security.md.

- **North Star Alignment (NS-3):** Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 28 requirements (REM-005..REM-032).
- **Confidence:** `High` · **Risk:** `Medium` — Cross-host networking, E2E relay crypto, and MCP/security boundary hardening.
- **Tags:** `wave-3`, `relay-infra-engineer`, `wp-18`
- **Exit Criteria:**
  - [ ] All 28 REM-005..032 requirements pass adversarial redirect, DPoP, replay, and outage tests
  - [ ] Status plane shares zero DB, auth, secrets, or deploy pipeline with relay
  - [ ] WASM32 relay worker validates via WebAssembly.validate() == true
  - [ ] Verify: `ferro check --json src/relay/`
  - [ ] Verify: `ferro build --target wasm32 providers/wasm32/relay_worker.ferro -o /tmp/relay.wasm`
  - [ ] Verify: `ferro test tests/relay/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-020</code> — [WP-19] Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `mcp-security-engineer` owning `src/mcp/, plugin/, src/core/security/, tests/mcp_security/`. Implements 12 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/07-remote-relay-mobile-and-security.md.

- **North Star Alignment (NS-3):** Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 12 requirements (ARC-002..REM-060).
- **Confidence:** `High` · **Risk:** `Medium` — Cross-host networking, E2E relay crypto, and MCP/security boundary hardening.
- **Tags:** `wave-3`, `mcp-security-engineer`, `wp-19`
- **Exit Criteria:**
  - [ ] All 12 requirements (ARC-002, REM-050..060) pass adversarial containment & bypass tests
  - [ ] mcp-client token rejected on non-/mcp routes; guest tokens rejected on RPC/WS/MCP
  - [ ] CI clean-room grep finds 0 forbidden legacy trademarks
  - [ ] Verify: `ferro check --json src/mcp/ src/core/security/`
  - [ ] Verify: `ferro test tests/mcp_security/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-021</code> — [WP-20] Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `observability-engineer` owning `src/core/observability/, tests/observability/`. Implements 7 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-3, NS-4):** Wave 3 (Remote Transport, Relay, MCP Edge & Observability): Deliver SSH/Tailscale remote environments, self-hosted & WASM32 Cloudflare Worker relay + status/task-cache infra, Binary 3 ferro-ai-studio-mcp + 5 lockstep plugin manifests + zero-trust security boundary, and full JSONL/OTLP/health/diagnostics observability. Covers 7 requirements (CORE-036..QA-019).
- **Confidence:** `High` · **Risk:** `Medium` — Cross-host networking, E2E relay crypto, and MCP/security boundary hardening.
- **Tags:** `wave-3`, `observability-engineer`, `wp-20`
- **Exit Criteria:**
  - [ ] Canary secrets never appear in trace NDJSON, OTLP payloads, DLQ, or diagnostic bundles
  - [ ] SIGUSR2 writes snapshot cleanly without terminating the daemon
  - [ ] Noop, RingJsonl, and OtlpJson telemetry sinks all pass run_telemetry_tck
  - [ ] Verify: `ferro check --json src/core/observability/`
  - [ ] Verify: `ferro test tests/observability/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-022</code> — [WP-21] Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes)</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `ui-architect` owning `src/app/ui/, tests/ui_core/`. Implements 30 PRD requirements specified in docs/prd/06-desktop-web-and-tui-ui.md, docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-3):** Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 30 requirements (UI-001..QA-015).
- **Confidence:** `Medium` · **Risk:** `High` — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
- **Tags:** `wave-4`, `ui-architect`, `wp-21`
- **Exit Criteria:**
  - [ ] Zero UiAuditVisitor violations across all 47 routes x 7 themes x modals/GenUI frames
  - [ ] run_theme_tck passes >= 4.5:1 AA on all themes and >= 7:1 AAA on HighContrast
  - [ ] Zero Electron, React, or Node dependencies in UI core
  - [ ] Verify: `ferro check --json src/app/ui/`
  - [ ] Verify: `ferro test tests/ui_core/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-023</code> — [WP-22] Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3)</strong> (north-star · proposed · consensus: <code>unanimous</code>)</summary>

Role `desktop-host-engineer` owning `hosts/macos-swiftui/, hosts/linux-gtk4-wayland/, hosts/windows-winui3/, providers/macos/shell_swiftui.ferro, +3 more`. Implements 5 PRD requirements specified in docs/prd/06-desktop-web-and-tui-ui.md.

- **North Star Alignment (NS-3):** Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 5 requirements (UI-029..UI-033).
- **Confidence:** `Medium` · **Risk:** `High` — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
- **Tags:** `wave-4`, `desktop-host-engineer`, `wp-22`
- **Exit Criteria:**
  - [ ] macOS host launches with proper NSApplication bootstrap order (visible + active window)
  - [ ] Single-instance lock routes second launch URL to active window cleanly
  - [ ] Zero Electron/Chromium/Node bundled in desktop installers
  - [ ] Verify: `ferro test tests/desktop_hosts/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-024</code> — [WP-23] Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+)</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `mobile-companion-engineer` owning `hosts/ios-swiftui/, hosts/android-compose/, tests/mobile_contracts/`. Implements 18 PRD requirements specified in docs/prd/00-architecture-and-contracts.md, docs/prd/07-remote-relay-mobile-and-security.md.

- **North Star Alignment (NS-3):** Wave 4 (Pure-Ferro MVU UI, Desktop Hosts & Mobile Companions): Implement the 47-route pure-Ferro MVU UI core audited by UiAuditVisitor (A001-A009), native desktop hosts (macOS SwiftUI, Linux GTK4/Wayland, Windows WinUI 3), and companion mobile apps (iOS SwiftUI 18+, Android Compose API 24+) speaking @ferro/relay-protocol@1. Covers 18 requirements (ARC-026..REM-049).
- **Confidence:** `Medium` · **Risk:** `High` — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
- **Tags:** `wave-4`, `mobile-companion-engineer`, `wp-23`
- **Exit Criteria:**
  - [ ] All 18 requirements (ARC-026, REM-033..049) pass golden fixture and contract parity tests
  - [ ] Works fully without any cloud account over LAN/Tailscale/self-hosted relay
  - [ ] Ships forged-iron dark/light + High Contrast (>= 7:1) themes with Anti-AI-Slop compliance
  - [ ] Verify: `ferro test tests/mobile_contracts/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-025</code> — [WP-24] All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `eval-tck-engineer` owning `evals/, tests/tck_suite/, tests/e2e/`. Implements 6 PRD requirements specified in docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-4):** Wave 5 (Evals, Full TCK Sweep, Performance Budgets & Release Readiness): Port all 8 eval suites, execute full end-to-end & 14-scenario provider TCK matrix, verify binary/RSS/latency/startup budgets sequentially, and cut release artifacts with SHA256SUMS.txt and clean-room trademark verification. Covers 6 requirements (QA-001..QA-007).
- **Confidence:** `High` · **Risk:** `Low` — Sequential performance/memory/binary-size budget verification required.
- **Tags:** `wave-5`, `eval-tck-engineer`, `wp-24`
- **Exit Criteria:**
  - [ ] 100% of concrete adapters pass their executable TCK
  - [ ] thread-search eval hits 100% exact pass rate; all 8 eval suites run cleanly
  - [ ] Zero flaky sleep-based assertions anywhere in E2E suite
  - [ ] Verify: `ferro test tests/tck_suite/`
  - [ ] Verify: `ferro test tests/e2e/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

<details>
<summary><strong><code>rm-026</code> — [WP-25] Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off</strong> (very-important · proposed · consensus: <code>unanimous</code>)</summary>

Role `release-perf-engineer` owning `dist/, bench/final/, docs/release/`. Implements 2 PRD requirements specified in docs/prd/01-core-control-plane-and-orchestration.md, docs/prd/08-evals-testing-tck-and-observability.md.

- **North Star Alignment (NS-4):** Wave 5 (Evals, Full TCK Sweep, Performance Budgets & Release Readiness): Port all 8 eval suites, execute full end-to-end & 14-scenario provider TCK matrix, verify binary/RSS/latency/startup budgets sequentially, and cut release artifacts with SHA256SUMS.txt and clean-room trademark verification. Covers 2 requirements (CORE-046..QA-020).
- **Confidence:** `High` · **Risk:** `Low` — Sequential performance/memory/binary-size budget verification required.
- **Tags:** `wave-5`, `release-perf-engineer`, `wp-25`
- **Exit Criteria:**
  - [ ] Every binary size, startup latency, p99 commit, and RSS budget passes non-regression thresholds
  - [ ] SHA256SUMS.txt matches every emitted artifact cleanly
  - [ ] ferro-architect governance --json and verify --json return 0 violations across full repo
  - [ ] Verify: `ferro-architect governance --json`
  - [ ] Verify: `ferro-architect verify --json`
  - [ ] Verify: `ferro test bench/final/`
- **Tri-Agent Consensus:**
  - **Claude (Strategist):** PRD & DAG verified
  - **Codex (Auditor):** Disjoint wave ownership verified
  - **Antigravity (Explorer):** Full t3code sweep parity verified

</details>

## Risk & Blocker Radar

### Blocked Steps

- `rm-004` **[WP-03] SQLite WAL + FTS5 Event Store Provider (@ferro/event-store@1)** — waiting on `rm-001`, `rm-002`
- `rm-005` **[WP-04] TLS 1.3, RFC 6455 WebSocket & Streaming Subprocess Pipes** — waiting on `rm-001`, `rm-002`
- `rm-006` **[WP-05] Native OS Secret Store, Filesystem Watcher, IPC & Atomic FS** — waiting on `rm-001`, `rm-002`
- `rm-007` **[WP-06] Production E2E Crypto Provider & DPoP Verifier (@ferro/e2e-crypto@1)** — waiting on `rm-001`, `rm-002`
- `rm-008` **[WP-07] Terminal, PTY, libghostty-vt & FFI Safety Harness (@ferro/terminal@1)** — waiting on `rm-001`, `rm-002`
- `rm-009` **[WP-08] Audio/Speech Pipeline & Native Desktop Helper Bridges (@ferro/audio-speech@1)** — waiting on `rm-001`, `rm-002`
- `rm-010` **[WP-09] 6-Tier Compile-Time DI Wiring & Multi-Target plugger.lock Matrix** — waiting on `rm-001`, `rm-002`, `rm-003`
- `rm-011` **[WP-10] Control Plane Engine, 60 Commands, 27 Events & EffectWorker** — waiting on `rm-004`, `rm-010`
- `rm-012` **[WP-11] Transport API Server (285 WS, 74 HTTP, 25 Raw, /mcp), Auth, RBAC & CLI** — waiting on `rm-004`, `rm-005`, `rm-006`, `rm-007`, `rm-010`
- `rm-013` **[WP-12] Agent Provider Core, Event Normalization, MCP Exposure & Testing TCK** — waiting on `rm-005`, `rm-006`, `rm-010`
- `rm-014` **[WP-13] All 11 Built-In Agent Drivers & 10 ACP Registry Customizations** — waiting on `rm-005`, `rm-010`
- `rm-015` **[WP-14] Git Engine, Worktrees, CoW Cache, Checkpoints & Review Diffs** — waiting on `rm-004`, `rm-006`, `rm-010`
- `rm-016` **[WP-15] Pull Request Service & All 9 Source Control Host Adapters** — waiting on `rm-005`, `rm-006`, `rm-010`
- `rm-017` **[WP-16] Issue Trackers (Linear/Jira), Secret Resolver (1Password), Workflows & Webhooks** — waiting on `rm-004`, `rm-005`, `rm-006`, `rm-010`
- `rm-018` **[WP-17] SSH & Tailscale Remote Transport (@ferro/remote-transport@1)** — waiting on `rm-005`, `rm-006`, `rm-012`
- `rm-019` **[WP-18] Relay Server, WASM32 Edge Worker & Supporting Infra Services** — waiting on `rm-007`, `rm-011`, `rm-012`
- `rm-020` **[WP-19] Binary 3 MCP Adapter, Universal Plugin Manifests & Zero-Trust Security** — waiting on `rm-011`, `rm-012`, `rm-013`, `rm-017`
- `rm-021` **[WP-20] Telemetry, Trace/Stall Monitor, Health & Diagnostics Bundle** — waiting on `rm-011`, `rm-012`
- `rm-022` **[WP-21] Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes)** — waiting on `rm-011`, `rm-012`, `rm-013`, `rm-015`, `rm-016`, `rm-017`, `rm-021`
- `rm-023` **[WP-22] Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3)** — waiting on `rm-008`, `rm-009`, `rm-012`, `rm-018`, `rm-020`
- `rm-024` **[WP-23] Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+)** — waiting on `rm-008`, `rm-009`, `rm-012`, `rm-019`, `rm-020`
- `rm-025` **[WP-24] All 8 Eval Suites, Full @ferro/* TCK Matrix & E2E Regression Suite** — waiting on `rm-022`, `rm-023`, `rm-024`
- `rm-026` **[WP-25] Final Performance Budgets, Multi-OS Release Artifacts & Sign-Off** — waiting on `rm-022`, `rm-023`, `rm-024`

### High-Risk Steps

- `rm-022` **[WP-21] Pure-Ferro MVU UI Core (47 Routes, 13 Panels, 24 Settings, 7 Themes)** — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
- `rm-023` **[WP-22] Native Desktop Hosts (macOS SwiftUI, Linux GTK4, Windows WinUI 3)** — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
- `rm-024` **[WP-23] Companion Native Mobile Apps (iOS SwiftUI 18+, Android Compose API 24+)** — Platform-specific native host/mobile UI bridges; Ferro has no ios/android targets yet.
