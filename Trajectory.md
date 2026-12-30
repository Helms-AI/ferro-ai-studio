# Repository Trajectory — `Helms-AI/ferro-ai-studio`

> **Human-owned North Star document.** Autonomous Northstar swarms read this page as their supreme compass and never overwrite it silently. Swarms may propose trajectory edits via [Idea Bank & Debates](Roadmap-Ideas) or GitHub Discussions.

## Ultimate Vision

Build Ferro AI Studio — a local-first, zero-Electron, pure-Ferro AI coding agent control plane and multi-interface studio achieving full clean-room functional parity with t3code (commit 37fa649a) across desktop, web, TUI, and mobile companions via versioned @ferro/* contracts.

## North Star Objectives (Prime Directives)

- **NS-1 — Pure-Ferro Zero-Electron Control Plane:** Ship the 3-binary Ferro AI Studio core (daemon/CLI, native UI shell, MCP/relay) with 60 commands, 27 domain events, 385 API/WS endpoints, and native memory/startup budgets.
- **NS-2 — Full Agent, Git & Ecosystem Parity:** Support all 11 built-in agent drivers, 10 ACP Registry agents, CoW Git worktree isolation, all 9 source-control adapters, Linear/Jira, 1Password, and libghostty-vt terminals.
- **NS-3 — Anti-AI-Slop Native UX & Remote Supervision:** Deliver the 47-route Atomic Design MVU UI across macOS/Linux/Windows/TUI/WASM passing UiAuditVisitor (A001-A009), plus E2E-encrypted relay and iOS/Android companions.
- **NS-4 — Swarm-Executable Verified Quality:** Satisfy all 360 PRD requirements across 26 disjoint workstream packets with executable @ferro/* TCKs, all 8 eval suites, 40 static governance rules, and ferro-architect G004 lock verification.

## Non-Goals & Guardrails (Explicitly Out of Scope)

- No Electron, React, or Node.js runtime in the daemon, CLI, or desktop UI core.
- No reuse of T3 Code trademarks, logos, or brand assets (strict clean-room Ferro AI Studio identity).
- No editing sibling Helms-AI/ferro* repositories from ferro-ai-studio; consume versioned @ferro/* contracts via verified plugger.lock only.
- No unverified FFI outside isolated providers/<os>/ boundaries or skipping ferro-architect G004 SHA-256 lock verification.

## Target Horizons

- **Now (0–4 weeks):** Ship foundational capabilities and close highest-leverage gaps.
- **Next (1–3 months):** Expand workflows, ergonomics, and deeper integrations.
- **Later (3–12 months):** Unlock ecosystem-scale capabilities and bold North Star bets.

## Decision Triggers (When to Pivot or Resurface Deferred Bets)

- When foundational `horizon:now` milestones ship -> unlock `horizon:next` automation and ecosystem bets.
- When user feedback repeats a deferred `maybe-later` theme twice -> promote it to `very-important`.

## Steering Notes for the Swarm

- **Brainstorming appetite:** `balanced` (`conservative` | `balanced` | `ambitious`)
- **Areas where bold brainstorming is welcome:** developer ergonomics, automation, observability, ecosystem integrations
- **Areas currently frozen:** breaking public API changes without an approved RFC
