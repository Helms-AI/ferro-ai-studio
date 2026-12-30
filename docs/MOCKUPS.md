# Ferro AI Studio — UI View Concept Mockups

## V2 — Precision-Instrument Master Decks (Co-Designed with Claude Fable 5.2, `max` effort)

Three dense, hairline-grid, hardware-grade master decks unifying **100% of `t3code` + Claude Desktop + Codex Desktop** around **12 custom `@ferro/ui-control@1` controls** to be built into `Helms-AI/ferro-ui`. Full architecture, pure-Ferro control contracts, Round 2 critique scores, and the `Helms-AI/ferro-ui` cross-repo handoff live in [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md).

| Deck | File | Hotkey | Core Purpose | Key Custom `@ferro/ui-control@1` Controls |
| :---: | :--- | :---: | :--- | :--- |
| **01** | [`screen-01-thread-deck.png`](../mockups/v2/screen-01-thread-deck.png) | `⌥⌘1` | **Thread Deck** — what one agent is doing and what it needs from you | `TurnLedger`, `ContextPressureRibbon`, `ApprovalQueueDock`, `ArtifactStage` (w/ pixel rulers & RFC 6455 byte inspector), `CommandBlockGutter`, `ChordLegendRail` |
| **02** | [`screen-02-review-deck.png`](../mockups/v2/screen-02-review-deck.png) | `⌥⌘2` | **Review Deck** — whether the change is right and what proves it | `HunkReviewStream`, `ReviewGuideRail`, `CheckpointScrubber` (time-axis rewind), `ChordLegendRail` |
| **03** | [`screen-03-fleet-deck.png`](../mockups/v2/screen-03-fleet-deck.png) | `⌥⌘3` | **Fleet Deck** — every agent, every blocker, every cost | `WorktreeLaneGraph`, `AgentLaneDeck` (9-lane multitrack w/ delegation connectors & playhead), `QuotaBurnGauge`, `ApprovalQueueDock`, `ChordLegendRail` |
| **04** | [`screen-04-systems-deck.png`](../mockups/v2/screen-04-systems-deck.png) | `⌥⌘4` | **Systems & Evals Deck** *(Nano Banana-only style-transfer test using Decks 01–03 as guidelines)* | 8-suite eval matrix w/ sparklines, 50/50 `WIRE TRACE` + JSON-RPC `ENVELOPE`, `plugger.lock` supply-chain checks, perf budgets, static gates, voice & relay *(minor glyph glitch `⇧$€R` on CTA)* |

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
