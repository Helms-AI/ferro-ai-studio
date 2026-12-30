# Ferro AI Studio — UI View Concept Mockups

## V2 — Precision-Instrument Master Decks & Complete 10-Screen Suite (Claude Fable 5.2, `max` effort)

Ten dense, hairline-grid, hardware-grade screens unifying **100% of `t3code` + Claude Desktop + Codex Desktop** around **12 custom `@ferro/ui-control@1` controls** to be built into `Helms-AI/ferro-ui`.
- **Screens `01`–`03`**: Co-designed & refined through Fable 5.2 Round 1 + Round 2 critique.
- **Screens `04`–`10`**: Rendered in a **single pass** from Fable 5.2 Round 3 blueprints (including a single-pass Fable 5.2 rerender replacing the earlier Nano Banana-only `04` draft).

Full architecture, pure-Ferro control contracts, Round 2 critique scores, Round 3 extension notes, and the `Helms-AI/ferro-ui` cross-repo handoff live in [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md).

| # | File | Surface / Hotkey | Pass / Theme | Core Purpose & Key Elements |
| :---: | :--- | :--- | :---: | :--- |
| **01** | [`screen-01-thread-deck.png`](../mockups/v2/screen-01-thread-deck.png) | **Thread Deck** (`⌥⌘1`) | R1+R2 refined · `ferro` | `TurnLedger`, `ContextPressureRibbon`, `ApprovalQueueDock`, `ArtifactStage` (pixel rulers + RFC 6455 byte inspector), `CommandBlockGutter`, `ChordLegendRail` |
| **02** | [`screen-02-review-deck.png`](../mockups/v2/screen-02-review-deck.png) | **Review Deck** (`⌥⌘2`) | R1+R2 refined · `ferro` | `HunkReviewStream`, `ReviewGuideRail`, `CheckpointScrubber` (time-axis rewind), PR stack lineage, linked Linear/Jira issues |
| **03** | [`screen-03-fleet-deck.png`](../mockups/v2/screen-03-fleet-deck.png) | **Fleet Deck** (`⌥⌘3`) | R1+R2 refined · `ferro` | `WorktreeLaneGraph`, 9-lane multitrack `AgentLaneDeck`, live `TOOL CALLS` ledger, `QuotaBurnGauge`, sandboxes, exit gate, E2E relay |
| **04** | [`screen-04-systems-deck.png`](../mockups/v2/screen-04-systems-deck.png) | **Systems & Evals Deck** (`⌥⌘4`) | R3 1-pass · `ferro` | MCP servers, live `WIRE TRACE`, provider readiness, 8-suite eval matrix, run history, perf budgets, `plugger.lock` digests, static gates, `UI AUDIT`, voice & relay |
| **05** | [`screen-05-workflows-browser-lab.png`](../mockups/v2/screen-05-workflows-browser-lab.png) | **Workflows, Issues & Browser Lab** | R3 1-pass · `ferro` | `workflows/pr-review.toml` editor + live DAG run graph, Linear/Jira issue triage, responsive `ArtifactStage` preview (`1280`/`768`/`390`), dual iOS/Android device stream |
| **06** | [`screen-06-settings-command-palette.png`](../mockups/v2/screen-06-settings-command-palette.png) | **Settings: Access & Relay + Palette** (`mod+k`) | R3 1-pass · `ferro` | 24-section Settings rail, floating command palette (`relay`), 4-scope Relay matrix (`On · Protected` E2E lock), QR pairing, authorized devices, voice input meter, relay status *(minor scope typo `Zocge-mbp`)* |
| **07** | [`screen-07-welcome-onboarding.png`](../mockups/v2/screen-07-welcome-onboarding.png) | **Welcome & Onboarding** (`/welcome`) | R3 1-pass · `ferro` | Concept A2 hero & 4-step checklist, `@ferro/harness-discovery@1` driver probe table, project/clonefile setup, optional phone QR pairing, capability boundaries, environments |
| **08** | [`screen-08-tui-ansi-deck.png`](../mockups/v2/screen-08-tui-ansi-deck.png) | **TUI ANSI Deck** (`ferro-ai-studio --tui`) | R3 1-pass · 24-bit ANSI | Full terminal parity: threads/environments/fleet rail, typed turn ledger, inline colorblind-safe diff hunk, gate prompt, context bar, `ChordLegendRail` |
| **09** | [`screen-09-mobile-companion.png`](../mockups/v2/screen-09-mobile-companion.png) | **Mobile Companion Sheet** | R3 1-pass · iOS + Android | 3-phone product sheet: iOS SwiftUI Inbox (`2 gates / 5 run` Dynamic Island), iOS Thread (`Approve once` + voice bar), Android Compose Review (`Accept`/`Comment`, `zsh · wp-04-impl`) *(minor `14:18:54` / `failad` raster glyphs)* |
| **10** | [`screen-10-thread-deck-ferro-light.png`](../mockups/v2/screen-10-thread-deck-ferro-light.png) | **Thread Deck (`ferro-light`)** (`⌥⌘1`) | R3 1-pass · `ferro-light` | Daylight polarity parity of Screen 01 (`#f8fafc` canvas, `#ffffff` surfaces, `#0f172a` ink, `#475569` metadata on `#f1f5f9` fills, `#b91c1c` crimson accent) |

---

## V1 Archive — Initial 16-View Feature Exploration (`mockups/concepts/`)

All 16 initial Nano Banana feature exploration views (`16:9` sRGB PNG) integrate the locked **Concept A2 — Command Terminal** app icon ([`docs/BRANDING.md`](BRANDING.md)) and official `@ferro/theme@1` palettes (`ferro` dark for Views `01`–`15`, `ferro-light` for View `16`).

| # | File | Surface / Route | Renderer / Platform | Theme | Anti-AI-Slop & Brand Notes |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 01 | [`01-active-thread-and-composer.png`](../mockups/concepts/01-active-thread-and-composer.png) | Active Thread Workspace (`/$environmentId/$threadId`) | `renderer-html-css` (Desktop) | `ferro` | A2 icon + wordmark top-left, 3-column docked layout, single crimson `Approve once` CTA, clean checkmarks |
| 02 | [`02-diff-and-file-viewer.png`](../mockups/concepts/02-diff-and-file-viewer.png) | Diff & File Viewer Split Pane | `renderer-html-css` (Desktop) | `ferro` | Colorblind-safe side-by-side Ferro diff, viewed-file checkmarks, anchored line-42 review note |
| 03 | [`03-integrated-terminal-and-splits.png`](../mockups/concepts/03-integrated-terminal-and-splits.png) | Active Thread + Docked Terminal Splits | `renderer-html-css` + `libghostty-vt` | `ferro` | Non-overlapping bottom drawer, 2-pane split running `ferro check --json .` and `ferro test .` |
| 04 | [`04-pull-requests-workspace.png`](../mockups/concepts/04-pull-requests-workspace.png) | Pull Requests Workspace (`/pull-requests`) | `renderer-html-css` (Desktop) | `ferro` | Saved views, `<= 2` badges/row, 5-tab detail bar (`Guide` active), single crimson `Merge PR` CTA |
| 05 | [`05-issues-workspace.png`](../mockups/concepts/05-issues-workspace.png) | Unified Issues Workspace (`/issues`) | `renderer-html-css` (Desktop) | `ferro` | Combined Linear (`FER-142`) + Jira (`PLAT-88`) list, disclosure `▾` filter menus |
| 06 | [`06-workflows-and-runs.png`](../mockups/concepts/06-workflows-and-runs.png) | Workflows Authoring & Run Feed (`/workflows`) | `renderer-html-css` (Desktop) | `ferro` | Environment picker, `Runs \| Questions (1)` feed, `workflows/pr-review.toml` editor |
| 07 | [`07-command-palette-and-search.png`](../mockups/concepts/07-command-palette-and-search.png) | Command Palette & Global Search (`mod+k`) | `renderer-html-css` (Desktop) | `ferro` | Grouped `THREADS` / `FILES` / `ACTIONS`, monochrome shortcut caps, keyboard legend |
| 08 | [`08-subagents-and-checkpoints.png`](../mockups/concepts/08-subagents-and-checkpoints.png) | Subagents, CoW Worktrees & Checkpoints | `renderer-html-css` (Desktop) | `ferro` | Subagent summary bar, `clonefile` setup card, escalated approval card, rewind divider |
| 09 | [`09-browser-preview-and-device-stream.png`](../mockups/concepts/09-browser-preview-and-device-stream.png) | Embedded Browser Preview & Device Stream | `renderer-html-css` (Desktop) | `ferro` | Responsive viewport toggles (`Desktop` / `Tablet` / `Mobile`), `REC` indicator, `iOS Simulator` |
| 10 | [`10-usage-and-wrapped-analytics.png`](../mockups/concepts/10-usage-and-wrapped-analytics.png) | Usage, Cost & Quota Analytics (`/usage`) | `@ferro/charts@1` (Modal) | `ferro` | Period/metric controls, KPI strip, Dec 1–30 area chart, quota gauges *(minor `Owen`/`Qwen` typo)* |
| 11 | [`11-settings-providers-and-worktrees.png`](../mockups/concepts/11-settings-providers-and-worktrees.png) | Settings: Providers & Worktrees (`/settings/providers`) | `renderer-html-css` (Modal) | `ferro` | Scope axis, 5 provider rows, truthful `On · Protected` lock on `Lockfile G004 SHA-256 Gate` |
| 12 | [`12-settings-keybindings-voice-and-access.png`](../mockups/concepts/12-settings-keybindings-voice-and-access.png) | Settings: Access, Relay QR & Voice (`/settings/access`) | `renderer-html-css` (Modal) | `ferro` | E2E Relay QR code with centered A2 emblem, `Tailscale HTTPS`, Authorized Devices, Voice meter |
| 13 | [`13-welcome-onboarding-and-pairing.png`](../mockups/concepts/13-welcome-onboarding-and-pairing.png) | Welcome & Harness Onboarding (`/welcome`) | `renderer-html-css` (Desktop) | `ferro` | Hero Concept A2 mark, detected harnesses checklist, repo import picker, `Open Workspace` CTA |
| 14 | [`14-tui-ansi-workspace.png`](../mockups/concepts/14-tui-ansi-workspace.png) | Terminal UI (`ferro-ai-studio --tui`) | `renderer-tui-ansi` (24-bit ANSI) | `ferro` | `[F>_]` header, box-drawing borders, thread rail, inline ANSI diff, crimson `NORMAL` status line |
| 15 | [`15-mobile-companion-views.png`](../mockups/concepts/15-mobile-companion-views.png) | Native Mobile Companion (3 Screens) | SwiftUI / Compose (iOS + Android) | `ferro` | Dynamic Island `AgentActivity`, thread inbox, remote `Approve` / `Deny`, review diff + key strip |
| 16 | [`16-active-thread-ferro-light.png`](../mockups/concepts/16-active-thread-ferro-light.png) | Active Thread + Diff (`ferro-light` Parity) | `renderer-html-css` (Desktop) | `ferro-light` | `#f8fafc` canvas, `#ffffff` surfaces, `#0f172a` ink, `#b91c1c` crimson accent |

## Related Documents
- V2 Design Vision & Custom Controls Spec: [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md)
- Brand guide & locked Concept A2 icon: [`docs/BRANDING.md`](BRANDING.md)
- Desktop, Web & TUI UI PRD: [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)
- Remote relay & mobile companion PRD: [`docs/prd/07-remote-relay-mobile-and-security.md`](prd/07-remote-relay-mobile-and-security.md)
