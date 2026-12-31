# Ferro AI Studio — UI View Concept Mockups

## V4 — Pure-TUI Cockpit-First & Universal Dockable Responsive Panels (7 Screens)

Seven precision-instrument showcase screens co-designed with **Claude Fable 5.2 (`--effort high`)** and rendered in a **single pass** in Nano Banana proving the **Pure-TUI Cockpit-First** model (`FullScreen`, `MidCentered 60%×75%`, `Docked Right/Bottom`, draggable `Unpinned` & `Minimized` `"Terminal"` edge-tabs) plus **universal dockable, lockable, auto-tabbed, container-responsive panels** (`C115`–`C116`). Full contracts live in [`docs/DESIGN-VISION-V4.md`](DESIGN-VISION-V4.md).

| # | File | State / Surface | Key Proof Points |
| :-: | :--- | :--- | :--- |
| **01** | [`screen-01-cockpit-fullscreen.png`](../mockups/v4/screen-01-cockpit-fullscreen.png) | **Full-Screen Pure-TUI Cockpit** (`⌥⌘Space`) | 100% window interior beneath uniform 40px header, inline `@ferro/harness-discovery@1` `provider / model / effort` selectors, minimal chat + collapsed tool line + `y Approve once` gate + `Message >` |
| **02** | [`screen-02-cockpit-mid-centered.png`](../mockups/v4/screen-02-cockpit-mid-centered.png) | **Mid-Screen Centered (`60% × 75%`)** (`⌥⌘C`) | Centered floating Cockpit over dimmed live `Projects ⌥⌘4 → GitHub` deck with open inline `@ferro/harness-discovery@1` provider/model/effort picker |
| **03** | [`screen-03-cockpit-docked-right-pinned.png`](../mockups/v4/screen-03-cockpit-docked-right-pinned.png) | **Docked Right (Pinned)** (`⌥⌘→`, `Pin ●`) | True-flow 58/42 split pairing live `Review ⌥⌘2 → Code & Hunks` (`PR #142`) with pinned right pure-TUI Cockpit |
| **04** | [`screen-04-cockpit-docked-bottom-pinned.png`](../mockups/v4/screen-04-cockpit-docked-bottom-pinned.png) | **Docked Bottom (Pinned)** (`⌥⌘↓`, `Pin ●`) | True-flow 56/44 vertical split pairing `Projects ⌥⌘4 → GitHub` (`northstar-roadmap-protection` ID `30923297`, Actions, Waves) above pinned bottom Cockpit console |
| **05** | [`screen-05-cockpit-unpinned-right-tab.png`](../mockups/v4/screen-05-cockpit-unpinned-right-tab.png) | **Unpinned Right Edge-Tab (`Terminal`)** (`⌥⌘P`) | Full uncluttered `Fleet ⌥⌘3` deck with vertical machined `"Terminal"` handle protruding from right edge (`⋮⋮`, `>_`, `◆`, `↕`, `⌥⌘P` / `⌘J`) — slides up/down |
| **06** | [`screen-06-cockpit-minimized-bottom-tab.png`](../mockups/v4/screen-06-cockpit-minimized-bottom-tab.png) | **Minimized Bottom Overlay Tab (`Terminal`)** (`⌘J`) | Full uncluttered `Review ⌥⌘2` deck with sleek horizontal `"Terminal"` handle rising at bottom edge (`⋯ F>_ Terminal claude-opus-5-6 · max ◆ gate ↔ ⌘J`) — slides left/right |
| **07** | [`screen-07-dockable-responsive-panels.png`](../mockups/v4/screen-07-dockable-responsive-panels.png) | **Dockable, Lockable & Responsive Panels** (`C116`) | Left rail honest dock lock (`Left rail locked · Browser Lab requires ≥ 480px`), Right merged 3-panel tab container (`Browser Lab \| Checks 6/7 \| Terminal`, `StandardPane · 740 px`), Bottom merged 2-panel `ShortStrip` (`GitHub Actions \| Tool Calls 8` reflowed into 4 horizontal columns) |

---

## V3 — Uniform-Header Tabbed, Nested-Subtab, Native GitHub & Multi-Window Suite (`mockups/v3/`)

Twelve precision-instrument screens co-designed with **Claude Fable 5.2 (`--effort max`)** and rendered in a **single pass** in Nano Banana adopting your **uniform 40px header bar** (`StudioTitleBar`), **3-level Tab & Nested-Subtab IA** (`<= 2` full-width chrome bars), **Projects & Native GitHub Deck (`⌥⌘4`)**, and **Multi-Window Tear-Off / `↙ Dock` Support**. Full contracts (`NestedTabBar` `C113`, `GitHubProjectHub` `C114`, `WindowSession` / `WindowRegistry`) live in [`docs/DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md).

| # | File | Deck / Surface | Level 2 Subtabs (*active*) | Key Level 3 Tabs / Multi-Window Notes |
| :---: | :--- | :--- | :--- | :--- |
| **01** | [`screen-01-thread-deck.png`](../mockups/v3/screen-01-thread-deck.png) | **Thread Deck** (`⌥⌘1`) | **Ledger** \| Plan \| Knowledge \| History | `Threads \| Files \| Context` · `Preview [Artifact \| Browser \| Device] \| Diff \| Side chat \| Details ↗` · `zsh · wp-04-impl \| ferro test \| + ↗` · `win 2` |
| **02** | [`screen-02-review-deck.png`](../mockups/v3/screen-02-review-deck.png) | **Review Deck** (`⌥⌘2`) | **Code & Hunks** \| AI Guide \| Pull Requests \| Stack \| Checks | `Queue 7 \| Guide 5 \| Stack 4 \| Linked 6` · `Checks 6/7 \| Tests \| Verifier \| Timeline \| Artifacts` · diff stream `↗` |
| **03** | [`screen-03-fleet-deck.png`](../mockups/v3/screen-03-fleet-deck.png) | **Fleet Deck** (`⌥⌘3`) | **Lanes** \| Worktrees \| Workflows \| Schedules \| Quotas | `Worktrees 8 \| CoW Cache \| Automations 9` · `Tool Calls \| Approvals 2 \| Events` · `Quotas \| Sandboxes 3 \| Exit Gate \| Relay` · monitor `↗` |
| **04** | [`screen-04-projects-github-deck.png`](../mockups/v3/screen-04-projects-github-deck.png) | **Projects & Native GitHub** (`⌥⌘4`, *NEW*) | Portfolio \| **GitHub** \| Worktrees \| Roadmap \| Settings | `Repos 6 \| Orgs 2 \| Local` · `Overview \| Branches & Rules \| Actions & CI \| Issues & Wave \| Releases \| Hooks & Secrets` · `northstar-roadmap-protection` ID `30923297` · `New Worktree & Thread ⌘N` |
| **05** | [`screen-05-systems-deck.png`](../mockups/v3/screen-05-systems-deck.png) | **Systems & Evals Deck** (`⌥⌘5`) | **Evals** \| MCP & Providers \| Supply Chain \| Telemetry \| Settings | `Servers 6 \| Wire Trace \| Providers 11` · `Eval Suites 8 \| Run History \| Perf Budgets` · `plugger.lock \| Static Gates \| UI Audit \| Voice & Relay` |
| **06** | [`screen-06-workflows-browser-lab.png`](../mockups/v3/screen-06-workflows-browser-lab.png) | **Workflows, Issues & Browser Lab** (`⌥⌘3`) | Lanes \| Worktrees \| **Workflows** \| Schedules \| Quotas | `Definition \| DAG Run #148 \| Runs 12` · `Issues 10 \| Questions 1 \| GitHub \| Linear \| Jira` · `Browser Lab [1280 \| 768 \| 390] \| Device Stream 2 \| Console ↗` |
| **07** | [`screen-07-settings-command-palette.png`](../mockups/v3/screen-07-settings-command-palette.png) | **Settings: Access & Relay + Palette** (`⌘,`) | Workspace \| Agents & Tools \| Git & GitHub \| **Access & Relay** \| Appearance | `On · Protected` E2E lock · `⌘K` palette (`relay`, `Window: Tear off active tab ⌥⇧⌘O`, `New Studio window ⌥⇧⌘N`, `GitHub: Open Projects deck ⌥⌘4`) · `Pairing QR \| Authorized 3 \| Voice \| Status` |
| **08** | [`screen-08-welcome-onboarding.png`](../mockups/v3/screen-08-welcome-onboarding.png) | **Welcome & Onboarding** (`/welcome`) | `1 Harnesses` \| **2 Project & GitHub** \| `3 Pair Device` \| `4 Launch` | `@ferro/harness-discovery@1` · `Open Folder \| Clone GitHub \| Import Worktrees` · `GitHub Account \| Pair Phone \| Environments` |
| **09** | [`screen-09-tui-ansi-deck.png`](../mockups/v3/screen-09-tui-ansi-deck.png) | **TUI ANSI Deck** (`--tui`) | `1 Thread` \| `2 Review` \| `3 Fleet` \| `4 Projects` \| `5 Systems` | 24-bit ANSI box tabs `[Threads] Files Ctx`, `[Ledger] Diff Plan`, `[Gate] Term` |
| **10** | [`screen-10-mobile-companion.png`](../mockups/v3/screen-10-mobile-companion.png) | **Mobile Companion Sheet** (`iOS` + `Android`) | Bottom: `Inbox` \| `Projects` \| `Review` \| `More` | `Gates 2 \| Running 5 \| GitHub` · `Ledger \| Term \| Files` · `Hunks \| Checks \| Term` (`Accept`/`Comment` only, `zsh · wp-04-impl`) |
| **11** | [`screen-11-thread-deck-ferro-light.png`](../mockups/v3/screen-11-thread-deck-ferro-light.png) | **Thread Deck (`ferro-light`)** (`⌥⌘1`) | **Ledger** \| Plan \| Knowledge \| History | Daylight polarity twin of V3 Screen 01 (`#475569` on `#f1f5f9` AA >= 4.5:1, `#b91c1c` crimson) |
| **12** | [`screen-12-multi-window-workspace.png`](../mockups/v3/screen-12-multi-window-workspace.png) | **Multi-Window Workspace** (`win 3`, *NEW*) | Win 1: `Thread ⌥⌘1 → Ledger` | Win 2 detached `PR #142` (`↙ Dock`, `Hunks 9/12 \| Checks 6/7 \| Guide 5`) · Win 3 detached `WP-04` (`↙ Dock`, `zsh · wp-04-impl \| Device Stream 2 \| Browser Lab`) |

---

## V2 — Precision-Instrument Master Decks & Complete 10-Screen Suite (`mockups/v2/`)

Ten dense, hairline-grid, hardware-grade screens unifying **100% of `t3code` + Claude Desktop + Codex Desktop** around **12 custom `@ferro/ui-control@1` controls** to be built into `Helms-AI/ferro-ui`. Full architecture, pure-Ferro control contracts, Round 2 critique scores, and Round 3 extension notes live in [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md).

| # | File | Surface / Hotkey | Pass / Theme | Core Purpose & Key Elements |
| :---: | :--- | :--- | :---: | :--- |
| **01** | [`screen-01-thread-deck.png`](../mockups/v2/screen-01-thread-deck.png) | **Thread Deck** (`⌥⌘1`) | R1+R2 refined · `ferro` | `TurnLedger`, `ContextPressureRibbon`, `ApprovalQueueDock`, `ArtifactStage`, `CommandBlockGutter`, `ChordLegendRail` |
| **02** | [`screen-02-review-deck.png`](../mockups/v2/screen-02-review-deck.png) | **Review Deck** (`⌥⌘2`) | R1+R2 refined · `ferro` | `HunkReviewStream`, `ReviewGuideRail`, `CheckpointScrubber`, PR stack lineage, linked Linear/Jira issues |
| **03** | [`screen-03-fleet-deck.png`](../mockups/v2/screen-03-fleet-deck.png) | **Fleet Deck** (`⌥⌘3`) | R1+R2 refined · `ferro` | `WorktreeLaneGraph`, 9-lane `AgentLaneDeck`, live `TOOL CALLS` ledger, `QuotaBurnGauge`, sandboxes, exit gate, E2E relay |
| **04** | [`screen-04-systems-deck.png`](../mockups/v2/screen-04-systems-deck.png) | **Systems & Evals Deck** (`⌥⌘4`) | R3 1-pass · `ferro` | MCP servers, `WIRE TRACE`, providers, 8-suite eval matrix, run history, perf budgets, `plugger.lock`, static gates, `UI AUDIT`, voice & relay |
| **05** | [`screen-05-workflows-browser-lab.png`](../mockups/v2/screen-05-workflows-browser-lab.png) | **Workflows, Issues & Browser Lab** | R3 1-pass · `ferro` | `workflows/pr-review.toml` + DAG run, Linear/Jira triage, responsive `ArtifactStage` preview, dual device stream |
| **06** | [`screen-06-settings-command-palette.png`](../mockups/v2/screen-06-settings-command-palette.png) | **Settings: Access & Relay + Palette** (`mod+k`) | R3 1-pass · `ferro` | 24-section Settings rail, floating command palette, 4-scope Relay matrix (`On · Protected`), QR pairing, authorized devices, voice meter |
| **07** | [`screen-07-welcome-onboarding.png`](../mockups/v2/screen-07-welcome-onboarding.png) | **Welcome & Onboarding** (`/welcome`) | R3 1-pass · `ferro` | Concept A2 hero, `@ferro/harness-discovery@1` probe table, clonefile setup, QR pairing, capability bounds |
| **08** | [`screen-08-tui-ansi-deck.png`](../mockups/v2/screen-08-tui-ansi-deck.png) | **TUI ANSI Deck** (`--tui`) | R3 1-pass · 24-bit ANSI | Full terminal parity: threads/environments/fleet rail, turn ledger, inline diff hunk, gate prompt, `ChordLegendRail` |
| **09** | [`screen-09-mobile-companion.png`](../mockups/v2/screen-09-mobile-companion.png) | **Mobile Companion Sheet** | R3 1-pass · iOS + Android | 3-phone product sheet: iOS Inbox, iOS Thread (`Approve once` + voice), Android Review (`Accept`/`Comment`, `zsh · wp-04-impl`) |
| **10** | [`screen-10-thread-deck-ferro-light.png`](../mockups/v2/screen-10-thread-deck-ferro-light.png) | **Thread Deck (`ferro-light`)** (`⌥⌘1`) | R3 1-pass · `ferro-light` | Daylight polarity parity of V2 Screen 01 (`#475569` on `#f1f5f9`, `#b91c1c` crimson) |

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
- V3 Tabbed IA, Native GitHub Projects & Multi-Window Spec: [`docs/DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md)
- V2 Design Vision & Custom Controls (`C101`–`C112`): [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md)
- Brand guide & locked Concept A2 icon: [`docs/BRANDING.md`](BRANDING.md)
- Desktop, Web & TUI UI PRD: [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)
- Git, Worktrees & Native GitHub Projects PRD: [`docs/prd/03-git-worktrees-and-source-control.md`](prd/03-git-worktrees-and-source-control.md)
- Remote relay & mobile companion PRD: [`docs/prd/07-remote-relay-mobile-and-security.md`](prd/07-remote-relay-mobile-and-security.md)
