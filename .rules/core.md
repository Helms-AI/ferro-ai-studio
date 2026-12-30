---
description: "Repository scope, pure-Ferro invariants, PRD traceability, and verification gates for Helms-AI/ferro-ai-studio."
mode: always
priority: 70
---

# Repo Scope: `Helms-AI/ferro-ai-studio` (Ferro AI Studio)

- **Owns:** Master PRD (`PRD.md`), domain PRDs and swarm task manifest (`docs/prd/00..09`, `docs/prd/swarm-tasks.json`), pure-Ferro 3-binary AI coding agent control plane (`ferro-ai-studio` daemon/CLI, `ferro-ai-studio-ui` native shell via `@ferro/shell@1`, `ferro-ai-studio-mcp` / relay adapter), `ferro-ui` Atomic Design surfaces, agent provider / source-control / issue-tracker / secret-provider / terminal / native adapters, and deterministic eval + TCK suites.
- **Excludes:** Never edit sibling `Helms-AI/ferro*` repositories (`ferro`, `ferro-plugger`, `ferro-ui`, `ferro-acp`, `ferro-harness-detection`, `ferro-memories`, `ferro-capture`, `ferro-desktop`, `ferro-charts`, `ferro-js`, `ferro-workflows`) from this repository; consume versioned `@ferro/*` contracts strictly through verified `plugger.lock`.
- **Hard Invariants:**
  - **Zero Electron / React / Node core:** The daemon, CLI, control plane, and desktop UI framework target pure Ferro with minimal audited FFI shims only where OS APIs require them.
  - **Anti-AI-Slop & Branding:** Enforce `UiAuditVisitor` gates (`<= 2` badges/row, single primary CTA per surface, persistent labels, placeholders `<= 40` chars, preserved technical casing, viewport-true pagination, no mid-word clipping, non-occluding overlays) and canonical **Ferro AI Studio** branding (zero T3 trademark/logo reuse).
  - **Clean Naming:** Name modules and symbols by concrete domain abstraction (e.g. `Adapter`, `Router`, `Envelope`, `DeadLetterSink`, `Observer`, `GuardChain`); never use pattern-catalog acronyms or catalog names in identifiers, filenames, or headings.
  - **Supply-Chain Lock Gate:** Because `selfhost_plugger.blood` does not verify SHA-256 at compile time, CI must run `ferro-architect` `G004` against `plugger.lock`.
- **Verification:** Run `node .rules/sync.mjs --check` on every PR. Once Ferro source is scaffolded, also run `ferro check --json .` and `ferro test .` before committing or opening PRs.
