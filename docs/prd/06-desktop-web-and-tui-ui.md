# PRD 06 — Desktop, Web & TUI User Interface (`Ferro AI Studio`)

- **Product:** Ferro AI Studio
- **Document Status:** Authoritative Specification (v1.0)
- **Target Stack:** Pure Ferro (`0.3.0+`), `ferro-theme` (`0.2.0+`, `@ferro/theme@2`), `ferro-ui` (`0.5.0+`), `ferro-charts` (`0.5.0+`), `ferro-plugger` (`0.5.0+`), native OS shells via `@ferro/shell@1` and `@ferro/sys-controls@1` (zero Electron, zero React, zero Node.js runtime)
- **Reference Baseline:** `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` (`apps/web`, `apps/desktop`, `apps/docs`, `apps/marketing`, `docs/user`)
- **Branding & Clean-Room Identity:** **Ferro AI Studio** (`ai.ferro.studio`, URL scheme `ferro-studio://`, dev scheme `ferro-studio-dev://`). Zero reuse of `T3 Code`, `T3 Connect`, `T3Wordmark`, `t3code://`, `com.t3tools.*`, or third-party logos/trade dress.

---

## 1. Architecture: Atomic Design & Multi-Renderer Strategy

Ferro AI Studio separates UI state, layout, auditing, and rendering completely from OS APIs and transports using `ferro-ui`'s pure-Ferro MVU pipeline (`@ferro/template@1` → decorate → `UiAuditVisitor` → `SysControlDiffVisitor` → `@ferro/renderer@1`).

### 1.1 Atomic Design Layers (`src/app/ui/` — 1 Component = 1 `.ferro` File on `ferro-theme v0.2.0+` + `ferro-ui v0.5.0`)

Verified read-only against `Helms-AI/ferro-ui v0.4.0` (`18` core `UiNode` primitives + `235` `CustomControl`s) and released on the 5-layer acyclic stack with **`Helms-AI/ferro-theme` (`@ferro/theme@2`, `v0.2.0+`, `v0.3.0` on `main`)**, **`Helms-AI/ferro-ui` (`v0.5.0`)**, and **`Helms-AI/ferro-charts` (`v0.5.0`)** per [`docs/HANDOFF-ATOMIC-UI.md`](../HANDOFF-ATOMIC-UI.md). Full 5-layer decomposition, exact 1-component-per-file paths, theme tokenization, and cross-repo boundary live in [`docs/DESIGN-ATOMIC-MAP.md`](../DESIGN-ATOMIC-MAP.md). Every component lives in its own `.ferro` file, carries `AtomThemeOverride` parameterization via `@ferro/theme@2` (zero hardcoded hex colors, zero ignored `_t`), and passes `ferro-architect audit-atomic --json .` (`0` bundled files, `0` layer violations, `0` cycles, `0` unparameterized atoms):

| Layer | Responsibility | `ferro-ui v0.5.0` Reuse & Studio Composition (1 `.ferro` File Each) |
| --- | --- | --- |
| **Atoms** | Theme-parameterized leaf controls reading `@ferro/theme@2` + `AtomThemeOverride` and `@ferro/icons@1` | **Reused (1-file split):** `UiText`, `UiButton`, `UiBadge`, `UiInput`, `UiToggle` (`protected_lock`), `UiDivider`, `UiProgress`, `StatusLight`, `KindChip`, `SectionLabel`, `SignalNode`, `RouteMarker`, `StatCounter`, `BrandMark`, `ProductMark`, `FingerprintBadge`, `Kbd`, `Chip`, `Spinner`, `Skeleton`, `ChunkProgressBar`. **New Precision Atoms (10, upstream `ferro-ui`):** `TelemetryCell`, `StateGlyph`, `MonoDiffStat`, `MiddleTruncatePath`, `RulerAxis`, `ByteCell`, `HunkCell`, `ReserveTickBar`, `EdgeTabHandle`, `ZoneLockIndicator`. |
| **Molecules** | Composed single-task groups with inline validation slots (from `atoms/` only) | **Reused:** `FormField`, `MetricCard`, `ListRow`, `Toolbar`, `StatusBanner`, `TabStrip`, `Breadcrumbs`, `Stepper`, `InlineConfirm`, `PageHeader`, `CommandBar`, `LayoutPresetBar`, `ActionFooterBar`, `SelectionActionBar`, `SpeechVoiceInputBar`, `ChipInput`, `EmptyState`, `Accordion`, `SegmentedControl`, `UiPicker`, `OtpCodeInput`. **Composed (12):** `StudioTitleBar`, `NestedTabBar` (`C113`), `ContextPressureRibbon` (`C102`), `CommandBlockGutter` (`C105`), `CheckpointScrubber` (`C108`), `QuotaBurnGauge` (`C111`), `ChordLegendRail` (`C112`), `LedgerRow`, `ApprovalQueueDock` (`C103`), `HunkCard`, `HarnessSelectorStrip`, `CockpitPromptRow`. |
| **Organisms** | Domain-complete sections bound to MVU messages & pluggable seams | **Reused:** `AppBarHeader`, `BottomNavBar`, `CommandPalette`, `Drawer`, `DiffViewer`, `CodeView`, `FileTreeDiff`, `NotificationCenter`, `StatusMatrix`, `VirtualScrollList`, `RichTextEditor`, `GanttChartPanel`, `TimelineFeed`, `LogViewer`, `AuditLogTable`, `JsonTreeInspector`, `TreeView`, `SlideOverDrawer`, `SheetModal`. **Composed (10, `src/app/ui/organisms/`):** `TurnLedger` (`C101`), `ArtifactStage` (`C104`), `HunkReviewStream` (`C106`), `ReviewGuideRail` (`C107`), `WorktreeLaneGraph` (`C109`), `AgentLaneDeck` (`C110`), `ProjectHostHub` (`C114`), `EvalBenchmarkMatrix`, `ScopeSettingsMatrix`, `TuiCockpitOverlay` (`C115`). |
| **Templates** | Pure layout wireframes defining docking, rails, chrome ceilings, and breakpoints | **Reused / Upstream `ferro-ui v0.5.0`:** `AppShellTemplate`, `DockSplitTree`, `DockTabGroup`, `DockOverlayHost`, `ConsoleDock`, `DraggableWindowHost`, `WindowSurface`, `ResponsiveDrawerHost`, `ResizableSplitPane`, `DockablePanelContainer` (`C116`), `CockpitHostTemplate`, `MultiWindowHostTemplate`. **Studio Templates:** `StudioDeckTemplate`, `ModalWorkspaceTemplate`, `OnboardingTemplate`, `TuiAnsiTemplate`, `MobileCompanionTemplate`. |
| **Pages** | Route-bound MVU views connecting core state projections to templates | All 47 routes specified in §2.1 (1 `.ferro` file per page under `src/app/ui/pages/`), compiled identically across desktop, web, and TUI renderers. |

### 1.2 Multi-Renderer Strategy (`@ferro/renderer@1`)

| Renderer ID | Target Platforms | Transport / Host Shell | Capabilities & Notes |
| --- | --- | --- | --- |
| `renderer-html-css` | macOS (`WKWebView`), Linux (`WebKitGTK`), Windows (`WebView2`), Browser (`wasm32`) | `@ferro/shell@1` providers (`macos_wkwebview`, `linux_webkitgtk`, `windows_webview2`, `web_wasm32`) + `@ferro/ui-bridge@1` (SHA-256 signed framing script) | Full semantic HTML/CSS using `@ferro/theme@1` custom properties, GPU-accelerated scrolling, native-host diff/file/preview panels, zero React/Node runtime. |
| `renderer-tui-ansi` | macOS, Linux, Windows terminals (24-bit TrueColor / 256-color fallback) | `@ferro/shell@1` `shell_tui` | Complete keyboard-first terminal UI mirroring workspace routes, sidebar, streaming timeline, composer, diff viewer, approvals, and settings via alternate-screen ANSI + mouse reporting. |
| `renderer-swiftui-ir` *(optional native macOS shell)* | macOS (`arm64`) | `@ferro/shell@1` `macos_swiftui` via `stdio_ndjson` (matching the 3-binary `ferro-capture` / `ferro-memories` blueprint) | Emits audited SwiftUI IR + `@ferro/sys-controls@1` envelopes (`WindowChrome`, `SystemMenuBar`, `SystemTray`, `FileDialog`, `ContextMenu`, `SafeAreaTokens`) to the thin SwiftUI 6 host binary. |

### 1.3 Extension Seams (`@ferro/ui-control@1`, `@ferro/genui@1`, `@ferro/template@1`)

- All plugin/custom UI cards (MCP apps, HTML renders, workflow widgets, GenUI A2UI 0.9 / OpenUI 1.0 surfaces) enter through `ExtensionRegistry` named slots (`UiNode.Custom`, `CustomControl`, `NodeDecorator`, `ThemePatch`).
- Every rendered surface and GenUI frame MUST pass `UiAuditVisitor` (`A001`–`A009`) before reaching any renderer; violations fail closed to a safe diagnostic card (never blank frames or unescaped script execution).
- Host-provided system controls are diffed via `SysControlDiffVisitor` and routed by `DocumentRouter`.
- **Pluggable V3/V4 UI & Workspace Seams (`PRD 00 §4.3`):** The UI binds generically to `@ferro/project-host@1`, `@ferro/roadmap-provider@1`, `@ferro/cockpit-driver@1`, `@ferro/dock-layout@1`, `@ferro/window-manager@1`, `@ferro/browser-preview@1`, `@ferro/device-stream@1`, `@ferro/code-intel@1`, `@ferro/search-index@1`, and `@ferro/notification-sink@1`. All mocked-up GitHub, Northstar, Simulator, Browser Lab, and Cockpit backends are **initial built-in defaults** that can be swapped per scope with honest capability-gated degradation.

---

## 2. Complete Route Inventory, Layout Topology & Global States

### 2.1 Complete Route Tree (Full Parity: All 47 Routes)

Every route below preserves exact functional parity with `t3code`'s 47 `fullPath` routes (`apps/web/src/routeTree.gen.ts`), mapped to Ferro AI Studio's typed router (`RouteId` discriminated union — zero ambiguous detail navigation).

| # | Route Path | Template | Functional Role |
| :-: | --- | --- | --- |
| 1 | `/pair` | `ShellLessRouteTemplate` | Device pairing & QR/code bootstrap (no sidebar/shell) |
| 2 | `/connect` | `ShellLessRouteTemplate` | Relay/remote host connect landing |
| 3 | `/connect-agent` | `ShellLessRouteTemplate` | External agent registration & token handoff |
| 4 | `/approve-agent` | `ShellLessRouteTemplate` | External agent permission approval |
| 5 | `/guest` | `ShellLessRouteTemplate` | Read/propose-only guest share viewer (no daemon session) |
| 6 | `/welcome` | `MainWorkspaceTemplate` (no sidebar) | First-run onboarding, harness detection (`ferro-harness-detection`), project import |
| 7 | `/projects/$projectKey` | `StandaloneUtilityTemplate` | Project overview, checkouts, quick actions, recent threads |
| 8 | `/threads/$environmentId/$threadId` | `StandaloneUtilityTemplate` | Direct standalone thread view (used for pop-out windows & deep links) |
| 9 | `/wrapped` | `StandaloneUtilityTemplate` | Usage & activity Wrapped story view (`@ferro/charts@1` visualizations) |
| 10 | `/` | `MainWorkspaceTemplate` | Home / no-active-thread launch state |
| 11 | `/new` | `MainWorkspaceTemplate` | New thread creation composer |
| 12 | `/draft/$draftId` | `MainWorkspaceTemplate` | Persistent draft composer (promotes seamlessly to thread route without unmounting view) |
| 13 | `/$environmentId/$threadId` | `MainWorkspaceTemplate` | Primary active thread workspace |
| 14 | `/linked/$viaEnvironmentId/$linkedEnvironmentId/$linkedThreadId` | `MainWorkspaceTemplate` | Linked remote-environment thread read via proxy environment |
| 15 | `/issues` | `MainWorkspaceTemplate` | Issues workspace list + detail right panel |
| 16 | `/pull-requests` | `MainWorkspaceTemplate` | Pull requests workspace list + detail right panel |
| 17 | `/workflows` | `MainWorkspaceTemplate` | Workflow definitions, run feed, question inbox, editor |
| 18 | `/usage` | `ModalWorkspaceTemplate` | Usage, cost, token & quota dashboard over preserved active thread |
| 19 | `/settings` | `ModalWorkspaceTemplate` | Settings modal shell with scope axis (`all`, `environment`, `project`, `checkout`) |
| 20 | `/settings/general` | `ModalWorkspaceTemplate` | General preferences (19 settings) |
| 21 | `/settings/appearance` | `ModalWorkspaceTemplate` | Themes, contrast, glass, fonts, layout (21 settings) |
| 22 | `/settings/chat` | `ModalWorkspaceTemplate` | Timeline, tool-call visibility, composer, a11y (11 settings) |
| 23 | `/settings/diffs` | `ModalWorkspaceTemplate` | Diff layout, whitespace, palettes, proactive panels (6 settings) |
| 24 | `/settings/keybindings` | `ModalWorkspaceTemplate` | Interactive keybinding editor covering all 99 static commands + `script.<id>.run` |
| 25 | `/settings/voice` | `ModalWorkspaceTemplate` | STT/TTS, microphone order, dictionary, cleanup (20 settings) |
| 26 | `/settings/snap-shot` | `ModalWorkspaceTemplate` | Screen capture shortcut, accessibility text, feedback (6 settings) |
| 27 | `/settings/providers` | `ModalWorkspaceTemplate` | Single-environment provider catalog, accounts, health checks (6 settings) |
| 28 | `/settings/tools` | `ModalWorkspaceTemplate` | Single-environment MCP servers & tool permissions |
| 29 | `/settings/threads` | `ModalWorkspaceTemplate` | Model defaults, fallback, permissions, snooze, auto-settle (18 settings) |
| 30 | `/settings/browser` | `ModalWorkspaceTemplate` | Embedded browser profiles, viewport, zoom, recording (12 settings) |
| 31 | `/settings/devices` | `ModalWorkspaceTemplate` | iOS/Android simulator & device sources (4 settings) |
| 32 | `/settings/scheduled-tasks` | `ModalWorkspaceTemplate` | Cron/scheduled automations (inline disconnected-host handling) |
| 33 | `/settings/projects` | `ModalWorkspaceTemplate` | Project metadata, icons, actions, repositories (3 settings) |
| 34 | `/settings/source-control` | `ModalWorkspaceTemplate` | Git defaults, merge method, review guides, per-host SCM credentials (11+ settings) |
| 35 | `/settings/worktrees` | `ModalWorkspaceTemplate` | Worktree location, CoW fast checkout, cleanup, submodules, naming (7 settings) |
| 36 | `/settings/connections` | `ModalWorkspaceTemplate` | Local/remote/linked environments, load balancing, PR routing (5 settings) |
| 37 | `/settings/access` | `ModalWorkspaceTemplate` | Shared threads, authorized clients, network/Tailscale/WSL/relay exposure (13 settings) |
| 38 | `/settings/secrets` | `ModalWorkspaceTemplate` | Secret providers (shown only when enabled on environment; 2 settings) |
| 39 | `/settings/maintenance` | `ModalWorkspaceTemplate` | Artifact/log cleanup, update checks, keep-awake, diagnostics link (9 settings) |
| 40 | `/settings/labs` | `ModalWorkspaceTemplate` | Experimental flags, thread groups, workflows, tray toggle (9 settings) |
| 41 | `/settings/about` | `ModalWorkspaceTemplate` | Version, update track, CLI shim, mobile app, welcome, privacy, licenses (7 settings) |
| 42 | `/settings/archived` | `ModalWorkspaceTemplate` | Archived threads browser & restore |
| 43 | `/settings/diagnostics` | `ModalWorkspaceTemplate` | OpenTelemetry export & diagnostics bundle (detail under Maintenance) |
| 44 | `/settings/open-source-licenses` | `ModalWorkspaceTemplate` | Third-party license notices (detail under About) |
| 45 | `/settings/beta` | Redirect | Legacy alias → `/settings/labs` |
| 46 | `/settings/integrations` | Redirect | Legacy alias → `/settings/browser` |
| 47 | `/settings/storage` | Redirect | Legacy alias → `/settings/maintenance` |

Modal return history tracks the underlying main-app href and history index in session state; dismissing Settings or Usage returns cleanly to the exact active thread without allowing browser Forward to reopen a dismissed modal.

### 2.2 Layout Topology & Z-Layer Order

- **Docked Left Sidebar:** Resizable thread/project rail (persisted width, default `260px`, min `200px`, collapsible via `mod+b`). Switches to a navigation sheet drawer on compact viewports (`< 768px`). Collapsed edge-tab strips MUST hide whenever their rail is expanded.
- **Center Stage (`>= 480px` minimum width):** Composed of `ChatHeader` (`52px`, `40px` min in Windows WCO), `BannerLane` (activity/error/quota/handoff/provider notices), scrollable `MessagesTimeline` (with optional `TimelineMinimap` and `ThreadFindBar`), and docked bottom `ComposerSurface`.
- **Right Panel (13 surface kinds):** Inline split pane above `980px` viewport width; auto-collapses to a non-occluding sheet popover at `<= 980px` so center content stays `>= 480px`. Persisted per thread (except session-only sentinel panels for PRs, Issues, and Workflows). Maximizable via `mod+alt+e`, toggleable via `mod+alt+b`. Supported surface kinds: `diff`, `files`, `file` (including `attachment:*`), `preview`, `device`, `terminal`, `pull-request` (`summary | guide | timeline | code | artifacts`), `pull-requests`, `subagents`, `issue`, `thread` (side chat / subagent), `linked-thread`, `workflow-run`.
- **Thread Details Inspector:** `280px` (`17.5rem`) optional docked panel/popover showing unique metadata (environment, editor actions, branch, PR, git changes, servers, automations, lineage, usage limits). Auto-collapses when empty or echoing only page title/subtitle.
- **Bottom Terminal Drawer:** Docked drawer reserving layout inset (`z-index: 45`), supporting horizontal/vertical splits and promotion to right-panel tabs.
- **Non-overlapping Z-Layer Stack:** Base workspace (`0–39`) → Bottom terminal drawer (`45`) → Docked sheets (`46`) → Floating preview mini-player (`47–49`, yields on full-stage forms/tables/management surfaces) → Mobile navigation sheet (`49`) → Dialogs, command palette, popovers, anchored toasts (`50+`).
- **Command Palette (`mod+k`):** Unified keyboard-first modal with mode switching across threads, projects, files, content search, settings, themes, actions, and port forwards. Footer always displays `↑↓ Navigate · Enter Action · Backspace Back · Esc Close`.

### 2.3 Empty, Loading, Error & Offline States

- **Route-level:** Not-Found view (concise message + single `Go home` CTA), Error Boundary view (copyable sanitized error summary, reload/retry action, zero raw stack dumps in default chrome), Startup Recovery view.
- **Workspace empty states:** Home no-active-thread launch state, No-projects onboarding hero, Hosted/offline environment banner (search/filter toolbars hidden or disabled when offline/unconfigured; zero leaked template placeholders like `#ROOM` or `#none`).
- **Feature empty/unavailable states:** Diff clean state, Preview empty / unreachable state, PR list/diff/activity unavailable & ghost loaders, Issue detail ghost, Workflows empty with starter template button, Settings loading notice, Settings scope mismatch notice (`Choose its owning scope to continue` with direct scope-switch CTA).
- **Disabled primary CTAs:** Every disabled primary CTA MUST show an adjacent inline reason or missing-input cue.

### 2.4 V3 Uniform 40px Header & 5-Deck Tab / Nested-Subtab Architecture

Adopts the precision-instrument 3-level tab hierarchy documented in [`docs/DESIGN-VISION-V3.md`](../DESIGN-VISION-V3.md) while strictly enforcing **`<= 2` full-width horizontal chrome bars** above content (`A004`):

- **Uniform 40px Header (`StudioTitleBar`):** Solid `#101319` bar (`#f1f5f9` in `ferro-light`) with `1px` bottom hairline containing macOS traffic lights → `20px` Concept A2 icon → solid `#f1f5f9` (`#0f172a` light) bold `Ferro AI Studio` wordmark → **one** hairline-bordered segmented tab container (`#1c212e` active fill + `2px #dc2626` bottom accent) → center monospaced breadcrumb → right borderless pipe-separated telemetry cells (`win N | agents N | ◆ gates N | 5h N% | ● relay N | HH:MM:SS`).
- **Level 1 Decks (`⌥⌘1–5`):** `Thread ⌥⌘1`, `Review ⌥⌘2`, `Fleet ⌥⌘3`, `Projects ⌥⌘4`, `Systems ⌥⌘5` (commands: `deck.thread`, `deck.review`, `deck.fleet`, `deck.projects`, `deck.systems`).
- **Level 2 Deck Subtab Strip (`28px`):** Contextual full-width strip directly below `StudioTitleBar` (`Thread`: `Ledger | Plan | Knowledge | History`; `Review`: `Code & Hunks | AI Guide | Pull Requests | Stack | Checks`; `Fleet`: `Lanes | Worktrees | Workflows | Schedules | Quotas`; `Projects`: `Portfolio | GitHub | Worktrees | Roadmap | Settings`; `Systems`: `Evals | MCP & Providers | Supply Chain | Telemetry | Settings`).
- **Level 3 `NestedTabBar` (`24px`, `C113`):** Pane-scoped nested tabs inside rails, center stages, inspectors, and terminal drawers. Zero label duplication with Level 2, plain muted count text (never bordered pills), overflow collapse into `⌄` beyond 7 tabs, and `/projects/$projectKey/{overview,github,branches,actions,issues,releases,roadmap,settings}` sub-views.
- **Tab/Subtab navigation commands:** `subtab.next`, `subtab.previous`, and `paneTab.1..6` navigate within the focused deck/pane without stealing terminal input.

### 2.5 Multi-Window & Tear-Off Workspace Architecture

All native desktop windows connect concurrently to the single local `ferro-ai-studio` daemon over `@ferro/ipc@1` (`AF_UNIX` / Named Pipes) and `@ferro/sys-controls@1` `WindowChrome` via `WindowRegistry` (`schema_version: 1`):

- **Tearable surfaces (`is_tearable == true`):** Threads (`/threads/$environmentId/$threadId`), Review Diff / PR Code (`Diff`), Integrated Terminals (`Terminal`), Browser Lab & Device Stream (`BrowserLab`), Fleet Monitors (`Lanes`), Previews (`Preview`), and Repo Hubs (`RepoHub`). A single quiet `↗` button in the `NestedTabBar` header detaches the live surface handle (preserving scroll position, selection, PTY session, and browser page).
- **Zero-loss re-docking (`↙ Dock`):** Detached pop-outs use the same uniform `40px` `StudioTitleBar` with window-scoped segmented subtabs and a quiet `↙ Dock` control returning the tab to `origin.index` (falling back to the main window's matching pane if the origin window closed).
- **Single-window / transient only (`is_tearable == false`):** Settings (`⌘,`), Command Palette (`⌘K`), quick pickers, Approval Sheet, `/welcome`, `--tui`, and Mobile Companion (which gracefully fall back to in-window tabs/routes).
- **Persisted window state:** `WindowRegistry` persists monitor, bounds, deck, subtab, and per-pane `active_id` across restarts.
- **Conflict-free multi-window shortcuts** (added alongside §4.1's 102 bindings without collision):
  - `window.new` — `mod+alt+shift+n` (`⌥⇧⌘N`) *(avoids `chat.newLocal`'s `mod+shift+n`)*
  - `window.tearOffTab` — `mod+alt+shift+o` (`⌥⇧⌘O`)
  - `window.dockBack` — `mod+alt+shift+d` (`⌥⇧⌘D`)
  - `window.cycleNext` — ``mod+` `` (``⌘` ``)
  - `window.focusMonitor` — `mod+alt+shift+f` (`⌥⇧⌘F`)

### 2.6 Cockpit-First Pure-TUI Architecture (`TuiCockpitOverlay`, `C115`)

The pure monospace **TUI Cockpit** is the primary driving and chat interface across Ferro AI Studio ([`docs/DESIGN-VISION-V4.md`](../DESIGN-VISION-V4.md)), keeping visual chrome calm and minimal while driving the live system decks behind it:

- **Inline `@ferro/harness-discovery@1` selector:** Inside the Cockpit strip, users pick their available **Provider** (`claudeAgent`, `codex`, `antigravity`, `opencode`, `cursor`, `acpRegistry`), **Model**, and **Effort** (`low` / `medium` / `high` / `max`) directly without opening Settings. `NeedsSignIn` entries render `sign in` and cannot become active.
- **Essential interior only:** No nested sidebars or chat bubbles inside the Cockpit — concise `you ›` / `assistant ›` prose, one collapsed tool-call summary line (`▸ N tool calls · expand [e]`), single-row gate prompt (`n Deny` / `y Approve once`), context meter, and `Message >` prompt.
- **5 Spatial Modes (`CockpitMode`):**
  1. `FullScreen`: Fills `100%` of the window interior beneath `StudioTitleBar`.
  2. `MidCentered` *(default mid-screen mode)*: Centered **`60%` wide × `75%` tall** floating over the dimmed live underlying System Deck (`1px #3e4860` border + elevation).
  3. `Docked(Left | Right | Bottom)` *(pinned)*: Claims true layout flow (`>= 480px` deck width preserved per `A005`; auto-unpins if violated).
  4. `Unpinned(Left | Right | Bottom)`: Collapses to a draggable **`Terminal`** handle tab sticking out from that edge (drags **up/down** on Left/Right, **left/right** on Bottom).
  5. `Minimized`: Hides the Cockpit behind a draggable bottom **`Terminal`** overlay tab (drags **left/right** along the bottom edge).
- **Explicit `A007` intentional-overlay boundary:** `TuiCockpitOverlay` is the sole permitted user-controlled overlay (`MidCentered`, `Unpinned`, `Minimized`); edge-axis drag ensures `"Terminal"` tabs never trap underlying controls.
- **Conflict-free Cockpit keybindings:** `cockpit.toggleMinimize` (`mod+j`), `cockpit.toggleFullScreen` (`mod+alt+space`), `cockpit.centerMid` (`mod+alt+c`), `cockpit.dockLeft/Right/Bottom` (`mod+alt+arrowleft/right/down`), `cockpit.togglePin` (`mod+alt+p`), `cockpit.provider` (`mod+shift+u`), reusing `modelPicker.toggle` (`mod+shift+m`) and `composer.effort` (`mod+shift+e`).

### 2.7 Universal Dockable, Lockable & Container-Responsive Panels (`DockablePanelContainer`, `C116`)

Every workspace panel supports position-based docking, auto-tabbed grouping, per-position locks, and true container-driven responsiveness:

- **Auto-tabbed zone merging:** Panels dock into `Left`, `Right`, `Bottom`, `Center`, or `Floating`. When **`2+` panels** dock into the same zone, `DockGroup` automatically combines them into a single tabbed container powered by `NestedTabBar` (`C113`). Single-panel groups omit redundant tab bars.
- **Per-panel dock-position locks (`DockZonePolicy`):** Each panel declares inherent `allowed_zones` (`InherentMinWidth`, `InherentLayout`) plus user/workspace locks (`UserPinned`, `WorkspacePolicy`) with human-readable reasons (`<= 40` chars). Dragging a panel over a locked/disallowed zone leaves `DockLayoutTree` unchanged, emits `RejectLockedDrop`, displays an inline padlock + reason + quiet `allowed_zones` list, and refuses the drop honestly (`S014`).
- **Container-responsive reflow (`ResponsivePanel`):** Panels adapt strictly to their **own container box (`ContainerMetrics`: `width_px × height_px`)**, never window width, across 5 size classes: `CompactRail (< 280px)`, `NarrowPane (280–479px)`, `StandardPane (480–899px)`, `WideStage (>= 900px)`, and `ShortStrip (height < 220px, horizontal multi-column reflow)`. Panels maintain `>= 75%` content fill with zero mid-word clipping (`A008`).

---

## 3. Feature-by-Feature UI Specification

### 3.1 Project & Workspace Sidebar
- Two layout modes: **Inbox/Shelves** (Working section [toggleable], Active, Settled [viewport-true pagination], Snoozed with live wake clock) and **Folder/Project** ("classic" grouped tree with optional two-line folder rows).
- Environment filter, project scope selector, cross-environment project grouping, project ordering (manual / created / recent).
- Thread row actions: unread/read toggle, pin/unpin, settle, snooze (presets + custom snooze dialog), thread group membership, drag-and-drop reorder & folder context drop, pop-out to standalone window (desktop).
- Row chrome strictly obeys the `<= 2` badge budget (1 semantic status dot/badge + 1 optional category tag); host pressure, branch, and timestamps render as quiet supporting text.
- Undo notice banner for destructive/archive/settle actions (`mod+z` when not editing).
- Update status capsule displaying app/provider update availability + release notes modal.

### 3.2 Thread Timeline
- **Messages & Markdown:** User message rows (with context chips, inline review comment cards, guest attachment indicators) and streaming assistant rows supporting GFM tables (copy as PNG), syntax-highlighted code blocks, Mermaid diagrams, collapsible `<details>`, KaTeX math (toggleable), inline media gallery with static fallback posters, file/thread/external links, citation chips & selection comment toolbar, and read-aloud playback bar.
- **Work Log, Reasoning & Tool Calls:** Collapsible work-entry groups, tool icons matched to behavior (never decorative sparkle icons), file read/search/edit results, shell command blocks with output links (single status line + link to full output instead of clipped 2–3 line log boxes), background task details, lifecycle dividers, and tool-call visibility modes (`Full`, `Compact`, `Hidden/Zen`).
- **Subagents, Handoffs & Workflows:** Subagent summary bar, dedicated subagents panel, native child work dialog, child thread approval escalation, handoff request card, workflow opening block & lineage link.
- **Approvals, User Input & Secrets:** Inline pending approval cards (Approve once / Deny / scoped policy explanation), structured user-input question cards, feedback request card, link request card, secret request card (never echoes secret values), MCP OAuth sign-in card & dialog.
- **Plans, Visual Renders & Checkpoints:** Proposed plan card (with clean check + muted completed items, zero strikethrough), sandboxed HTML render frame, sandboxed MCP app frame, worktree setup progress card, inline turn diff stats, and turn checkpoint/rewind action.
- **Timeline Utilities:** Scrollable minimap, unread visit watermark, in-thread find bar (`mod+f`) with highlight navigation, live screen-reader announcements, elapsed timer.

### 3.3 Composer
- Rich-text / Markdown dual-mode editor with fenced code block language picker, list continuation, math handling, RTL auto-detection, undo grouping, and prompt history.
- **Trigger Menus (8 structured item kinds):**
  - `@` mentions: `path` (file/folder), `pull-request`, `thread`, `environment`, `model`.
  - `/` commands: built-in `slash-command`, `provider-slash-command`, `skill` (toggleable in Settings → Chat).
- **Attachments & Media:** Attachment strip with image thumbnails, expanded preview dialog, annotation overlay, SnapShot attachment chip, terminal selection context chips, drag-and-drop file intake, secret paste detection chips, optional image resizing.
- **Voice Dictation:** Mic button, live level waveform, global floating voice indicator (parks cleanly when full-stage forms/tables open), hold/toggle/auto shortcut modes, local/Apple Speech/cloud STT routing, cleanup status.
- **Pickers & Controls:** Model picker (`mod+shift+m`, provider navigation, `mod+1..9` jump), reasoning effort/speed selector, permission/runtime mode selector (`Supervised`, `Auto-accept edits`, `Full access` — with clear human labels), environment/worktree/branch toolbar, compact overflow menu on narrow panes, usage limit gauge (shown only when near/at limit, never crammed into compact composers).
- **Suggestions, Stash & Queue/Steering:** Inline next-prompt suggestion pill, prompt stash (`mod+s`), queued run controls (`mod+shift+enter` / `ctrl+enter` steer, `alt+arrowup` edit queued), alternate/background/send-and-new/send-and-next dispatch actions, multi-model parallel send.

### 3.4 Diff & File Viewer
- **Diff Viewer:** Unified and side-by-side layouts, hide whitespace toggle, default expanded/collapsed file state, colorblind-safe diff palettes, virtualized file tree, hide-test-files toggle, inline review comment annotations, staging/revert actions, and screen-reader safety notes for wrapped lines `> 100,000` chars.
- **File Browser & Previews:** Directory explorer with breadcrumbs, quick file picker (`mod+p`), drag-to-mention, copy/download/open-in-editor (`mod+o`), line comments, and purposeful previewers for source code, Markdown (with in-doc find), Mermaid, PDF, EPUB (with narration), Office/OpenXML (with encrypted-file unlock prompt), Jupyter Notebooks, virtual tables, fonts, audio, images, binary hex summary, and large text files. Unpreviewable files render an intentional static fallback card (never empty frames or raw filenames).

### 3.5 Integrated Terminal Panel
- Native PTY + VT emulation (backed by host/provider FFI wrapping `libghostty` / OS PTY per Architecture Gap #2) rendered seamlessly inside the bottom drawer (`mod+j`) or right-panel tab.
- Horizontal (`mod+d`) and vertical (`mod+shift+d`) splits when `terminalFocus`, new (`mod+n`), close (`mod+w`), previous/next cycling, hyperlink detection, scrollback search, send selection directly to composer as a context chip, and project script runners (`script.<id>.run`).

### 3.6 Global Search
- **Command Palette (`mod+k`):** Fuzzy ranked search across threads, projects, files, actions, settings, themes, and port forwards.
- **Project Content Search (`mod+shift+f`):** Case/regex/whole-word toggles, windowed syntax highlighting (100 visible matches out of 500 capped results), file-grouped view, click/Enter opens target file & line.
- **File Picker (`mod+p`):** Fast path fuzzy finder.
- **Sidebar Thread Search:** Title + message content search with query history and jump-to-match in timeline.
- **In-Thread Find (`mod+f`)** and **Settings Search (`mod+f` or `/` inside Settings)**.

### 3.7 Workflow Authoring UI (`/workflows`)
- Environment selector (single or all connected environments with workflows enabled in Labs).
- Run feed with progress visualization, question/approval inbox queue view, right-panel run inspector (`workflow-run` surface), linked thread pane, references list, and lazy-loaded workflow definition code editor with starter template and file context menu.

### 3.8 Git, Pull Request & Issue Panels
- **Git Controls:** Branch checkout/create, stage/unstage, commit, amend, push, pull, rebase, worktree status, conflict banner, project script actions.
- **Pull Requests (`/pull-requests` & right-panel surfaces):** Filterable/grouped list with saved views, detail panel with 5 tabs (`Summary`, `Guide` [AI review tour], `Timeline`, `Code` [with files-viewed marks & inline review forms], `Artifacts`), checks popover, reviewers/labels/base-branch/title editors, reactions, resolve-thread toggles, stack layer navigator, and link-PR dialog.
- **Issues (`/issues` & right-panel surface):** Filterable list with saved views, detail panel, status transitions, comment composer, issue-to-thread linking, and link previews.

### 3.9 Settings Inventory (All 24 Sections, 194+ Controls)

All 24 `SettingsPath` sections inherit `SettingsScopeProvider` (`Device`, `Environment`, `Environment defaults`, `Project defaults`, `Project`, `Checkout`) with clear scope badges and reset-to-inherited affordances:

1. **General (19):** Project grouping, navigation entries, project order, working section, folder-grouped sidebar, two-line folder rows, thread notifications, notify only when needed, connect join requests *(desktop)*, in-app notifications, telemetry, language, usage consumed vs remaining, time format, unpin/archive/delete/terminal-close confirmations, quit shortcut guard *(desktop)* + `Restore device defaults` header button.
2. **Appearance (21):** Color scheme, themes, contrast, glass opacity, chat width, HTML preview width, thread details items, sidebar thread rows, effort display, math rendering, panel animations, environment identification, interface/prompt/code/terminal fonts, separate fonts toggle, font smoothing *(macOS)*, word wrap, composer context strip, shared panel width.
3. **Chat (11):** Open at last user message, tool-call visibility, screen-reader announcements, screen-reader window title, skills in slash menu, rich-text composer, send shortcut, resize image attachments, follow-up behavior, subagent/side-chat open target, file link open target.
4. **Diffs & pull requests (6):** Diff color scheme, hide whitespace, default file expansion, diff layout, proactive panels, open PR links in app.
5. **Keybindings (1 + 99 anchors):** Interactive capture editor, `when` clause validation, conflict warnings, reset rule/all.
6. **Voice (20):** Transcription destination, read aloud (TTS provider/model/speed/skip code/preview), microphone priority list, dictation shortcut mode, language, translate to English, personal & project dictionaries, cleanup instructions/model/correction cue, silence filtering, remove filler words, cleanup toggle, raw audio retention, local models, hardware/unloading, streaming STT, microphone test, model test.
7. **SnapShots (6):** Enabled, include accessibility text, capture shortcut, sound, flash, animations.
8. **Providers (6, single-env):** Compact idle threads, provider catalog/accounts, usage sources, text generators, auto-update CLIs, health check interval.
9. **Tools (1, single-env):** MCP servers & per-tool permission policies.
10. **Threads (18):** Project defaults/overrides, default model, fallback model, default permissions, snooze presets, snooze until limits reset, auto-resume after limits, auto-settle inactive/merged, keep threads with PR, days before auto-settle, response streaming, new-thread defaults, add-project start path, host-folder clone layout, text-generation model, prompt suggestions, title instructions.
11. **Browser (12):** Agent browser access, profiles, default profile/viewport/zoom/appearance, recording frame rate/key presses/mouse presses, open links in, search engine, auto-show floating preview.
12. **Devices (4):** Device sources, agent device access, device hub toggle, local simulators.
13. **Scheduled tasks (1):** Task CRUD, schedules, runs, disconnected-host draft preservation.
14. **Projects (3):** Overview (name, icon, pin, archive, remove), actions (`ferro-studio.json` / `t3.json`), repositories.
15. **Source control & issues (11 + dynamic host rows):** Auto pull, remove agent credits on merge, default merge method, issue trackers, SCM hosts, commit/PR writing style, follow PR templates, writer model, review guides toggle/model/instructions, per-host credential rows.
16. **Worktrees (7):** Keep with local changes, cleanup rules, location, fast CoW checkout, submodules, start from remote, branch naming template.
17. **Environments (5):** Local environment *(desktop)*, linked environments, remote environments, load balancing, PR sharing.
18. **Sharing & access (13):** Shared threads, authorized clients, environment icon, network access, Tailscale HTTPS *(desktop)*, WSL backend *(desktop/win)*, relay Connect *(desktop)*, MCP URL, approve new devices, hold webhooks offline, publish agent activity, preview tunnel, this machine.
19. **Secrets (2, capability-gated):** Secret providers & add provider.
20. **Maintenance (9):** Delete now, artifacts/logs retention, provider update checks, continue after restart, keep awake while working, background activity, diagnostics link, agent feedback, git fetch interval.
21. **Diagnostics (1, under Maintenance):** OpenTelemetry export config.
22. **Labs (9):** Thread groups, broadcast mode, thread pop-out windows *(desktop)*, fold background updates *(hidden unlock)*, guest links, workflows, background compaction, delete old tool calls, keep running in tray *(desktop/non-Mac)*.
23. **About (7):** Version, update track, CLI shim *(desktop)*, mobile app, welcome page, privacy policy, open-source licenses link.
24. **Archive (1):** Archived threads browser & restore.

---

## 4. Complete Keyboard Shortcut Map (102 Default Bindings) & Focus Rules

### 4.1 Default Keybinding Table (99 Static Commands, 102 Expanded Default Bindings)

`mod` maps to `Cmd` on macOS and `Ctrl` on Linux/Windows. User overrides support `&&`, `||`, `!`, and parentheses in `when` clauses (max AST depth 64, max 256 rules). Dynamic project actions bind via `script.<id>.run`.

| # | Command | Default Key | `when` Clause |
| :-: | --- | --- | --- |
| 1 | `sidebar.toggle` | `mod+b` | always |
| 2–3 | `workspace.focusNext` | `f6`, `mod+f6` | always (capture) |
| 4–5 | `workspace.focusPrevious` | `shift+f6`, `mod+shift+f6` | always (capture) |
| 6 | `navigation.back` | `mod+[` | `!terminalFocus` |
| 7 | `navigation.forward` | `mod+]` | `!terminalFocus` |
| 8 | `terminal.toggle` | `mod+j` | always |
| 9 | `rightPanel.toggle` | `mod+alt+b` | always |
| 10 | `rightPanel.toggleMaximized` | `mod+alt+e` | always |
| 11 | `threadPanel.toggle` | `mod+shift+b` | `!terminalFocus` |
| 12 | `rightPanel.new` | `mod+t` | `rightPanelOpen && !terminalFocus` |
| 13 | `terminal.split` | `mod+d` | `terminalFocus` |
| 14 | `terminal.splitVertical` | `mod+shift+d` | `terminalFocus` |
| 15 | `composer.dictation` | `mod+shift+d` | `!terminalFocus` |
| 16 | `terminal.new` | `mod+n` | `terminalFocus` |
| 17 | `terminal.close` | `mod+w` | `terminalFocus` |
| 18–19 | `terminal.previous` | `cmd+shift+[` (Mac), `ctrl+alt+[` (non-Mac) | `terminalFocus` |
| 20–21 | `terminal.next` | `cmd+shift+]` (Mac), `ctrl+alt+]` (non-Mac) | `terminalFocus` |
| 22 | `rightPanel.close` | `mod+w` | `!terminalFocus` |
| 23 | `view.reopenClosed` | `mod+shift+t` | always |
| 24 | `diff.toggle` | `mod+d` | `!terminalFocus` |
| 25 | `preview.toggle` | `mod+shift+j` | always |
| 26 | `preview.refresh` | `mod+r` | `previewFocus` |
| 27 | `preview.focusUrl` | `mod+l` | `previewFocus` |
| 28–29 | `preview.zoomIn` | `mod+=`, `mod++` | `previewFocus` |
| 30 | `preview.zoomOut` | `mod+-` | `previewFocus` |
| 31 | `preview.resetZoom` | `mod+0` | `previewFocus` |
| 32 | `preview.find` | `mod+f` | `previewFocus` |
| 33 | `commandPalette.toggle` | `mod+k` | `!terminalFocus` |
| 34 | `filePicker.toggle` | `mod+p` | `!terminalFocus` |
| 35 | `projectSearch.toggle` | `mod+shift+f` | `!terminalFocus` |
| 36 | `usage.open` | `mod+u` | `!terminalFocus` |
| 37 | `theme.select` | `mod+alt+a` | `!terminalFocus` |
| 38 | `appearance.cycle` | `mod+alt+shift+a` | `!terminalFocus` |
| 39 | `themeEditor.toggle` | `mod+alt+shift+t` | always |
| 40 | `composer.stash` | `mod+s` | `!terminalFocus` |
| 41 | `thread.stop` | `escape` | `!terminalFocus && !previewFocus && (!editableFocus \|\| (composerFocus && composerEmpty))` |
| 42–43 | `thread.steerQueuedMessage` | `mod+shift+enter`, `ctrl+enter` | `!terminalFocus` (ctrl+enter scoped) |
| 44 | `thread.editQueuedMessage` | `alt+arrowup` | `composerFocus` |
| 45 | `composer.sendAlternate` | `mod+enter` | `composerFocus && turnRunning` |
| 46–47 | `composer.sendBackground` | `mod+enter`, `mod+alt+enter` | `composerFocus && draftThreadRoute` |
| 48 | `composer.sendAndNewThread` | `mod+alt+enter` | `composerFocus && !draftThreadRoute` |
| 49 | `composer.sendAndNextThread` | `mod+enter` | `composerFocus && !draftThreadRoute && !turnRunning` |
| 50–51 | `chat.new` | `mod+n`, `mod+shift+o` | `!terminalFocus` |
| 52 | `chat.newLocal` | `mod+shift+n` | `!terminalFocus` |
| 53 | `chat.newWithoutProject` | `mod+alt+n` | `!terminalFocus` |
| 54 | `chat.find` | `mod+f` | `!terminalFocus && !previewFocus` |
| 55 | `modelPicker.toggle` | `mod+shift+m` | `!terminalFocus` |
| 56 | `composer.host` | `mod+shift+h` | `!terminalFocus` |
| 57 | `composer.effort` | `mod+shift+e` | `!terminalFocus` |
| 58 | `composer.decreaseEffort` | `ctrl+shift+,` | `!terminalFocus && !previewFocus && (!editableFocus \|\| composerFocus)` |
| 59 | `composer.increaseEffort` | `ctrl+shift+.` | `!terminalFocus && !previewFocus && (!editableFocus \|\| composerFocus)` |
| 60 | `composer.mode` | `mod+shift+a` | `!terminalFocus` |
| 61 | `composer.workspace` | `mod+shift+x` | `!terminalFocus` |
| 62 | `composer.branch` | `mod+shift+g` | `!terminalFocus` |
| 63 | `composer.previousWorktree` | `mod+shift+l` | `!terminalFocus` |
| 64 | `pullRequest.copyNumber` | `mod+shift+k` | `!terminalFocus` |
| 65 | `modelPicker.previousProvider` | `mod+shift+arrowup` | `modelPickerOpen` |
| 66 | `modelPicker.nextProvider` | `mod+shift+arrowdown` | `modelPickerOpen` |
| 67 | `editor.openFavorite` | `mod+o` | always |
| 68–69 | `thread.previous` | `mod+shift+[`, `ctrl+shift+tab` (desktop) | always / `isDesktop` |
| 70–71 | `thread.next` | `mod+shift+]`, `ctrl+tab` (desktop) | always / `isDesktop` |
| 72 | `thread.copyReference` | `mod+shift+c` | `!terminalFocus` |
| 73 | `thread.settle` | `mod+shift+s` | `!terminalFocus` |
| 74 | `thread.pin` | `mod+shift+p` | `!terminalFocus` |
| 75 | `thread.undo` | `mod+z` | `!terminalFocus && !editableFocus` |
| 76–84 | `thread.jump.1` .. `thread.jump.9` | `mod+1` .. `mod+9` | `!modelPickerOpen && isDesktop` |
| 85–93 | `modelPicker.jump.1` .. `modelPicker.jump.9` | `mod+1` .. `mod+9` | `modelPickerOpen && isDesktop` |
| 94–96 | `usage.cost` / `usage.tokens` / `usage.limits` | `c` / `t` / `l` | `usagePageOpen` |
| 97–98 | `usage.period.day` / `usage.period.week` | `mod+shift+1` / `mod+shift+2` | `usagePageOpen` |
| 99–100 | `usage.period.month` | `mod+shift+3` (non-Mac), `mod+alt+3` (Mac) | `usagePageOpen` |
| 101–102 | `usage.period.quarter` | `mod+shift+4` (non-Mac), `mod+alt+4` (Mac) | `usagePageOpen` |

**Additional 9 configurable (unbound by default) static commands:** `composer.cycleHost`, `chat.citeSelection`, `thread.previousTurn`, `thread.nextTurn`, `thread.recent.next`, `thread.recent.previous`, `thread.toggleRead`, `thread.popout`, `thread.regenerateTitle` (plus `script.<id>.run`).

### 4.2 Focus Management Rules
- Every major surface registers a named region (`sidebar`, `conversation`, `composer`, `panel`, `settings-nav`, `settings`, `pull-requests`, etc.) with numeric cycle order.
- `f6` / `shift+f6` / `mod+f6` / `mod+shift+f6` cycle across visible regions at capture phase so terminals and embedded webviews cannot trap keyboard navigation.
- Last-focused control per region is cached (LRU cap 64); keyboard-arrived focus rings are tracked separately from pointer clicks; restoring focus skips hidden/inert/off-screen nodes so scrolling timelines never jump unexpectedly.
- Modal dialogs, popovers, and command palettes enforce strict focus containment and restore prior focus on dismiss.
- Inside Settings nav, `ArrowUp`/`ArrowDown`/`Home`/`End` traverse sections without opening; `mod+f` or `/` focuses Settings search.
- `Escape` unwinds strictly innermost-first: popup/menu → dialog/palette → active turn stop (when composer empty or unfocused) → pull-requests page back navigation.

---

## 5. Theme System, Tokens, Typography, Icons, A11y & Notifications

- **Theme Contract (`@ferro/theme@1`):** Official Ferro themes (`ferro` forged-iron dark `#0D0F12` canvas / `#161A20` surface / `#C82838` heme-crimson accent, `ferro-light`, `obsidian`, `paper`, `helms`, `helms-light`, `high-contrast`), plus user-importable JSON/CSS themes, light/dark halves, environment-published themes, live theme editor, and syntax token overrides across all 63 semantic color roles (zero `t3-chat-*` names shipped).
- **Automated Contrast TCK:** Every built-in theme and custom `ThemePatch` MUST pass `run_theme_tck` (`>= 4.5:1` WCAG 2.1 AA text/UI contrast; `>= 7:1` for `high-contrast`; `>= 3:1` scrollbar thumb per WCAG 1.4.11).
- **Typography & Geometry:** Default sans (`-apple-system, BlinkMacSystemFont, "Inter Variable", "Segoe UI", system-ui, sans-serif`) and mono (`"SF Mono", "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace`), independent overrides for interface/prompt/code/terminal families and sizes, canvas advance-width monospace verification, macOS grayscale smoothing toggle, consistent `--control-radius: 0.5rem`, compact scale (`2xs` 11px, `3xs` 10px, `4xs` 8px, `5xs` 7px), drawer motion curve `cubic-bezier(0.32, 0.72, 0, 1)`, respecting `prefers-reduced-motion` (`@ferro/motion@1`).
- **Icons (`@ferro/icons@1`):** 68 canonical glyphs with `SvgInlineIcons`, `SfSymbolsIcons`, and `AsciiAnsiIcons` adapters. Decorative sparkle/magic icons are strictly banned (`no-sparkles-icon`). Icons match true behavior (`▾` for filter menus, never `⇅`).
- **i18n (`@ferro/i18n@1`):** Full localization support for 11 locales (`de`, `en`, `es`, `fr`, `ja`, `ko`, `pl`, `pt-BR`, `ru`, `sv`, `zh`) plus RTL layout direction (`TextDir::Rtl`) and `ar-SA` TCK verification.
- **Accessibility:** Live region announcements for turn lifecycle & background threads, configurable window title status order, `aria-activedescendant` in palettes/pickers, keyboard-only operability across all 47 routes, long-line screen-reader protection in diff views, styled tooltips (never native HTML `title` attributes).
- **Notifications, Toasts & Sound:** Dual toast lanes (global + anchored copy/action feedback), 4 notification modes (`off`, `notifications`, `sound`, `notifications-and-sound`), distinct coalesced Web Audio / native OS sounds for completion vs input-needed, dock/taskbar/favicon unread count badges, and 16-hex hashed notification tags on Windows.

---

## 6. Anti-AI-Slop UI Invariants & `UiAuditVisitor` Enforcement

Every view, sheet, modal, plugin card, and GenUI frame MUST satisfy all **16 mandatory Anti-AI-Slop invariants** (enforced at build/test time by `ferro-ui`'s `UiAuditVisitor` rules `A001`–`A009` + Studio static checks):

| Rule | Invariant | Hard Budget / Constraint | Enforcement |
| --- | --- | --- | --- |
| `A001` | **Strict Badge Budget** | `<= 2` badges per list/table row (`<= 1` semantic status + `<= 1` category tag); `<= 3` per card/header. No orphan tags or duplicate result-count pills. | `UiAuditVisitor` (`A001`) |
| `A002` | **Single Primary CTA** | At most `1` solid primary-accent button per surface. Repeating row actions (`Open`, `Clone`, `Probe`) use quiet/secondary styles. | `UiAuditVisitor` (`A002`) |
| `A003` | **Form Labels & Placeholders** | Every input/picker/toggle has a persistent visible label (never placeholder-only). Concise placeholders `<= 40` chars. | `UiAuditVisitor` (`A003`) |
| `A004` | **Stacked Toolbar Ceiling** | `<= 2` local horizontal toolbars above primary content; at most `1` dismiss/back control and `1` refresh control per surface. | `UiAuditVisitor` (`A004`) |
| `A005` | **Minimum Center Width** | Docked sidebars/rails claim layout flow (never overlay) and preserve `min_center_width >= 480px`. | `UiAuditVisitor` (`A005`) |
| `A006` | **Viewport-True Smart Pagination** | Derive `pageSize` from measured height (`<= 25%` blank tail); hide bar when `total_pages <= 1`; omit First/Last when `<= 2`; compact `1 / N` + `< >` in rails `< 260px`. | `UiAuditVisitor` (`A006`) |
| `A007` | **SafeArea & Non-Occluding Overlays** | Floating composers/drawers/overlays reserve insets (`SafeAreaTokens`) and never occlude content, footers, or pagination. Companions park away on full-stage forms/tables/terminals. | `UiAuditVisitor` (`A007`) |
| `A008` | **Responsive Collapse & Zero Clipping** | Rigid widths must collapse (`2+ → 1` column) before labels/buttons clip mid-word; whole-item rendering only (no mid-card/baseline slicing). | `UiAuditVisitor` (`A008`) |
| `A009` | **Accessible Labels & Action Grammar** | Every icon-only/identity/confirm control has an explicit `aria_label`/`display_name`/`verb`. No `> 3` unlabeled icon buttons in one cluster. | `UiAuditVisitor` (`A009`) |
| `S010` | **Distinct Control vs. Tag Silhouette** | Clickable buttons and passive metadata/count tags MUST never share identical borders, fills, or affordances. | CSS token audit + snapshot review |
| `S011` | **Technical Casing & Middle-Truncation** | Never uppercase contract IDs (`@ferro/shell@1`), paths, Git refs, or CLI flags. Never end-truncate distinguishing suffixes; use middle-truncation or full-width mono rows. | Static lint + `MiddleTruncate` |
| `S012` | **State-Gated Controls & Wizard Bounds** | Hide/disable search & filter bars when offline/unconfigured. Hide/disable `Previous Step` on `Step 1 of N`. Disabled primary CTAs show concise inline reason. | Route & wizard tests |
| `S013` | **Structured Inputs & Human Enums** | Multi-value fields use chip/repeatable-row inputs (never comma-delimited text). Map raw slugs (`very-important`) to human labels. | Component contract tests |
| `S014` | **Boolean Grammar & Honest Locks** | Switches for live settings, checkboxes for multi-select, segmented control when `Off` is unclear. Active/protected capabilities render `On · Protected` + reason (never an `Off` toggle). | Component audit |
| `S015` | **Clean Completion & Media Fallbacks** | Completed checklists use check + muted text (zero strikethrough). Missing images/3D/previews show purposeful static fallback or collapse slot (never black box or raw filename). | Visual audit + fallback tests |
| `S016` | **Zero Leaked Noise & Clean Branding** | Zero raw transport IDs, 40-char SHAs, internal debug labels, unrelated fixture logs, duplicate notices, or legacy/T3 brand names in default user chrome. | Copy/string grep gate + E2E check |

---

## 7. Native Desktop Shell (`@ferro/shell@1` — Replacing Electron `apps/desktop`)

Ferro AI Studio replaces Electron (`44.13.3` + Chromium + Node.js) with the pure-Ferro 3-binary architecture (`ferro-studio-core` + thin native host shell + CLI/MCP runtime):

| Subsystem | Native Ferro Implementation | Parity with `t3code` `apps/desktop` |
| --- | --- | --- |
| **Window Lifecycle & Bounds** | Default `1100 × 780`, min `400 × 360` (fits Wayland scaled half/third tiles), bounds & maximized state persisted with 500ms debounce. Pop-out thread windows (`1080 × 800`, `28px` cascade). Crash-recovery splash & automatic view reload (up to 3 attempts / 60s). | Full parity; macOS uses `NSApplication` → `setActivationPolicy:(0)` → `finishLaunching` → `center` + `orderFrontRegardless` + `activate`. |
| **Titlebar & Chrome** | macOS `hiddenInset` with zoom-compensated traffic light alignment (`52px` topbar); Windows/Linux custom header + `40px` Window Controls Overlay. | Full parity. |
| **Native Menus (`@ferro/sys-controls@1`)** | App menu (About, Check for Updates, Settings `CmdOrCtrl+,`, Services, Hide/Show, Quit), File (intercepts hidden Close DevTools `CmdOrCtrl+W` so tabs keep `mod+w`), Edit (Undo/Redo/Cut/Copy/Paste/Paste as Text `CmdOrCtrl+Shift+V`/Select All + macOS Speech), View (Reload, Force Reload, DevTools, Zoom targeting host only, Full Screen), Window (Minimize without `Ctrl+M` off-Mac, Zoom, Bring All to Front), Help (Check for Updates). Rebuilds live on locale change. | Full parity (custom frontend picker optional for developer builds). |
| **Tray / Menubar** | Native menu-bar / system tray icon (`Open Ferro AI Studio`, `Quit Ferro AI Studio`); click activates window; Linux watches D-Bus tray host registration to restore orphaned icons. Gated by `keepRunningInTray` on non-macOS. | Full parity. |
| **Deep Links & Single Instance** | OS single-instance lock with cross-channel switch prompt. Registers `ferro-studio://` and `ferro-studio-dev://` (optional `http`/`https` Viewer role on macOS). Queues launch links until UI signals ready; handles Linux `.desktop` + `open-url` helper & provider OAuth callbacks. | Full parity (clean-room schemes). |
| **Auto-Updater** | Signed delta/package updater across `stable` (`latest`), `beta`, and `nightly` tracks. Checks 15s post-launch, hourly poll, 2m retry backoff, 24h cap (2 auto attempts), 5m Windows Defender apply grace, Squirrel/AppImage in-place replacement, `.deb` manual link fallback. | Full parity. |
| **Embedded Daemon Spawning** | Spawns pure-Ferro daemon (`ferro-studio-daemon`) with bootstrap payload over pipe (`fd3`/stdin), readiness probe on `/.well-known/ferro-studio/environment`, DB migration progress events, exponential restart backoff (`500ms → 10s`), `5s` graceful SIGTERM + `2s` SIGKILL shutdown budget, `10s` quit-stall guard. | Full parity; zero `ELECTRON_RUN_AS_NODE`. |
| **IPC Bridge** | Typed native IPC replacing Electron's 160+ channels (`AF_UNIX` socket on macOS/Linux, `\\.\pipe\` on Windows, `@ferro/ui-bridge@1` SHA-256 verified framing script to WebView). Zero raw Node access inside untrusted preview webviews (`sandbox`, isolated zoom, separate preload/script context). | Full parity with strictly smaller attack surface. |
| **OS Integration** | **macOS:** Permission helper (Screen Recording, Accessibility, Mic, Speech, Local Network, Apple Events), Apple Speech STT, native modifier-pair capture shortcut, `Assets.car` icon catalog, Keychain (`Security.framework`). **Linux:** Wayland output & color scheme, `libsecret`, portal/GNOME/KDE/Hyprland/Niri capture backends, primary-paste toggle. **Windows:** WSL backend/distro routing & image paste, foreground focus helper, DPAPI/Credential Manager, capture feedback. **Cross-platform:** SSH host discovery/password prompts, `ferro-studio` CLI shim installer, managed policy, OTLP telemetry, low-power mode monitor, embedded browser host (`CDP` relay, passkeys, recording). | Full parity. |
| **Packaging & Code Signing** | **macOS:** Universal/ARM64/x64 `.dmg` + `.zip` (`public.app-category.developer-tools`), hardened runtime, batched `codesign`, notarization, `Info.plist` usage descriptions. **Linux:** Static-runtime `AppImage` (FUSE 3 compatible) + `.deb` (metainfo XML, `t64` fallbacks). **Windows:** Differential installer (`.msi`/NSIS) signing unpacked native libs for Smart App Control via Azure Trusted Signing / `jsign`. | Full parity; native binary footprint `~5–20 MB` vs `~200+ MB` Electron bundle. |

---

## 8. Documentation & Marketing Surface Scope

To ensure complete parity with `t3code`'s `apps/docs`, `apps/marketing`, and `docs/user`:

- **User Documentation Site (`apps/docs` equivalent → `docs/user/`):** Static dark-mode-default docs site generated directly from `docs/user/README.md` index covering all 7 categories (47 guides): Getting started (2), Everyday workflow (6), Workspace tools & media (6), Projects/automation/customization (9), Providers (11+ guides), Remote/mobile/integrations (5), and Operations/monitoring/admin (7).
- **Marketing & Download Site (`apps/marketing` equivalent):** Localized landing & download pages across 12 locale modules (`de`, `en`, `es`, `fr`, `ja`, `ko`, `pl`, `pt-BR`, `ru`, `sv`, `zh` + locale router), sections for Hero, Harness Matrix, Relay, Mobile Showcase, Reviews, Release Downloads, Legal (`privacy-policy`, `terms-of-service`, `security-policy`, `legal`), `.well-known/security.txt`, `llms.txt`, `sitemap.xml`, and JSON schema endpoint for `ferro-studio.json`. Zero T3 branding or assets.

---

## 9. Verifiable Requirements (`UI-001` – `UI-047`)

| ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| `UI-001` | Pure-Ferro Atomic Design architecture | `src/ui/` organized strictly into Atoms → Molecules → Organisms → Templates → Pages using `ferro-ui` contracts; zero React/Electron/Node imports in core. |
| `UI-002` | Multi-renderer parity | Core workspace views render cleanly through both `renderer-html-css` and `renderer-tui-ansi` (and `renderer-swiftui-ir` on macOS optional shell) from a single MVU model. |
| `UI-003` | Complete 47-route parity | All 47 routes in §2.1 exist in typed `RouteId` router, including 3 legacy redirects (`/settings/beta`, `/settings/integrations`, `/settings/storage`) and 5 shell-less routes. |
| `UI-004` | Modal return history | Opening `/settings` or `/usage` keeps the active thread mounted; dismissing restores exact route/scroll and prevents Forward from reopening dismissed modals. |
| `UI-005` | Responsive docking & `>= 480px` center width | Docked sidebars claim layout flow; right panel switches from inline split (`> 980px`) to sheet popover (`<= 980px`); `UiAuditVisitor` `A005`/`A008` pass. |
| `UI-006` | 13 right-panel surface kinds | Store and renderer support all 13 `RightPanelKind` surfaces (`diff`, `files`, `file`, `preview`, `device`, `terminal`, `pull-request`, `pull-requests`, `subagents`, `issue`, `thread`, `linked-thread`, `workflow-run`). |
| `UI-007` | Non-occluding z-layer hierarchy | Terminal drawer, sheets, floating mini-player, mobile drawer, and dialogs respect strict z-layer ordering (`A007`); floating companions park on full-stage forms/tables/terminals. |
| `UI-008` | Complete empty/loading/error/offline states | Every route and panel renders purposeful empty, loading, error, and offline states; offline mode hides/disables irrelevant search/filter toolbars. |
| `UI-009` | Dual-mode sidebar | Inbox/Shelves mode (Working, Active, Settled, Snoozed) and classic Project-Folder mode both work with drag/drop, filters, undo, and `<= 2` badges per row. |
| `UI-010` | Rich thread timeline | Renders streaming markdown, syntax code blocks, tables (PNG copy), Mermaid, KaTeX, work log groups, subagent/approval/plan/HTML/MCP cards, inline diff stats, and rewind checkpoints. |
| `UI-011` | Tool-call visibility & quiet logs | Supports `Full`, `Compact`, and `Hidden` tool-call modes; clipped 2–3 line log boxes are forbidden in favor of single status line + full-output link. |
| `UI-012` | Structured composer menus | `@` mentions (`path`, `pull-request`, `thread`, `environment`, `model`) and `/` commands (`slash-command`, `provider-slash-command`, `skill`) all function with keyboard navigation. |
| `UI-013` | Voice dictation & TTS playback | Composer supports hold/toggle/auto dictation, live waveform, local/Apple Speech/cloud STT, cleanup toggle, and read-aloud TTS bar. |
| `UI-014` | Queue, steering & stash | Users can stash drafts (`mod+s`), queue messages while turns run, steer queued messages (`mod+shift+enter`/`ctrl+enter`), and edit queued messages (`alt+arrowup`). |
| `UI-015` | Diff viewer parity | Unified & side-by-side diffs, whitespace toggle, colorblind palettes, file tree, inline review comments, hide-test-files toggle, and `> 100k`-char screen-reader guard. |
| `UI-016` | Rich file previewers | Supports source, Markdown, Mermaid, PDF, EPUB, Office/OpenXML (encrypted unlock), Notebooks, tables, fonts, audio, images, binary, and large text with intentional fallback cards. |
| `UI-017` | Integrated terminal panel | Drawer (`mod+j`) and right-panel modes, horizontal/vertical splits, send-selection-to-composer context chip, hyperlink opening, and project script actions. |
| `UI-018` | Global & scoped search | Command Palette (`mod+k`), Project Content Search (`mod+shift+f`), File Picker (`mod+p`), Sidebar Thread Search, In-Thread Find (`mod+f`), and Settings Search all pass ranking evals. |
| `UI-019` | Workflow authoring UI | `/workflows` supports environment selection, run feed, inbox queue, run inspector pane, and lazy-loaded workflow definition editor. |
| `UI-020` | Git, PR & Issue panels | Full Git actions, PR list + 5-tab detail (`Summary`, `Guide`, `Timeline`, `Code`, `Artifacts`) + stacks + saved views, and Issues list + detail + thread linking. |
| `UI-021` | All 24 settings sections | Every section and scope axis (`Device`, `Environment`, `Project`, `Checkout`) in §3.9 is implemented and searchable, with secret providers capability-gated. |
| `UI-022` | Complete 102 default keybindings | All 99 static commands (102 expanded defaults) + `script.<id>.run` + AST `when` evaluator + interactive capture editor + conflict detection work identically across platforms. |
| `UI-023` | F6 region focus cycling & recovery | Capture-phase `f6`/`shift+f6`/`mod+f6`/`mod+shift+f6` cycles all visible regions; LRU focus cache (64) restores safely without jumping timeline scroll. |
| `UI-024` | Theme & WCAG AA TCK | All 7 official Ferro themes (`63` semantic roles) + custom theme JSON/CSS pass `run_theme_tck` (`>= 4.5:1` AA, `>= 7:1` high-contrast). Zero T3 theme names. |
| `UI-025` | Typography, icons & i18n | Independent font overrides with monospace probing, 68 `@ferro/icons@1` glyphs (zero sparkles), 11 locales + RTL (`ar-SA` TCK). |
| `UI-026` | Anti-AI-Slop `UiAuditVisitor` gate | Zero violations of `A001`–`A009` and `S010`–`S016` across every route, modal, plugin card, and GenUI frame in CI. |
| `UI-027` | Honest locks, booleans & completion | Protected capabilities render `On · Protected` + reason; checklists use check + muted text (zero strikethrough); segmented controls used where `Off` isn't self-evident. |
| `UI-028` | Notifications, badges & audio | 4 notification modes, distinct coalesced completion/input sounds, dock/taskbar/favicon unread badges, Windows 16-hex hashed toast tags. |
| `UI-029` | Native `@ferro/shell@1` desktop shell | Window lifecycle/bounds persistence, macOS/Win/Linux titlebars, pop-out windows (`1080 × 800`), crash recovery, native menus, tray icon (`keepRunningInTray`). |
| `UI-030` | Deep links & single-instance lock | `ferro-studio://` and `ferro-studio-dev://` registered cross-platform with single-instance lock, queued launch links, and provider OAuth callbacks. |
| `UI-031` | Embedded daemon orchestration | Spawns pure-Ferro daemon over private pipe (zero Electron/Node), readiness probe, DB migration progress, exponential backoff, `5s+2s` shutdown budget. |
| `UI-032` | Auto-updater across release tracks | Supports `stable`, `beta`, `nightly` tracks, 15s startup check, hourly poll, retry caps, signed updates, Linux AppImage in-place update / `.deb` link fallback. |
| `UI-033` | Multi-OS packaging & signing | Automated macOS (`.dmg`/`.zip` notarized), Linux (`AppImage` FUSE 3 + `.deb`), and Windows (signed differential installer) builds with clean-room `ai.ferro.studio` IDs. |
| `UI-034` | Docs & marketing site parity | Static user guide (`docs/user/`, 47 guides in 7 groups) and 12-locale landing/download/legal site ship with zero T3 trademarks or assets. |
| `UI-035` | Uniform canonical `StudioTitleBar` | All desktop decks, pop-outs, onboarding, TUI, and mobile sheets share the uniform `40px` header structure (solid wordmark, hairline segmented tabs, center mono breadcrumb, right pipe-separated telemetry cells) with single-row priority collapse. |
| `UI-036` | 5-Deck & Level-2 subtab architecture | All 5 decks (`Thread ⌥⌘1`, `Review ⌥⌘2`, `Fleet ⌥⌘3`, `Projects ⌥⌘4`, `Systems ⌥⌘5`) and contextual `28px` Level-2 subtabs switch cleanly via keyboard and pointer while keeping `<= 2` full-width chrome bars (`A004`). |
| `UI-037` | `NestedTabBar` (`C113`) pane tabs | Panes expose `24px` nested tabs with zero label duplication against Level 2, plain muted counts (no pills), overflow collapse into `⌄` beyond 7 tabs, and quiet `↗` tear-off solely on tearable surfaces. |
| `UI-038` | `GitHubProjectHub` (`C114`) deck | `/projects/$projectKey/*` renders `Overview`, `Branches & Rules`, `Actions & CI`, `Issues & Wave`, `Releases`, and `Hooks & Secrets` sub-views with single crimson `New Worktree & Thread ⌘N` CTA, ruleset inspection, quota reserve ticks, and zero secret values. |
| `UI-039` | Tab & deck keybinding suite | `deck.thread/review/fleet/projects/systems` (`mod+alt+1..5`), `subtab.next/previous`, and `paneTab.1..6` operate cleanly across desktop and TUI without conflicting with PRD §4.1's 102 bindings. |
| `UI-040` | Multi-window & tear-off (`WindowRegistry`) | Native hosts support multiple synchronized windows on one daemon, zero-loss `↗` tear-off / `↙ Dock` re-docking for tearable surfaces, transient single-window containment, persisted geometry/tab state, and conflict-free shortcuts (`mod+alt+shift+n/o/d/f`, ``mod+` ``) with single-window fallback on web/TUI/mobile. |
| `UI-041` | Pure-TUI Cockpit primary interface (`C115`) | `TuiCockpitOverlay` drives primary chat/steering inside a minimal pure-TUI surface with inline `@ferro/harness-discovery@1` Provider, Model, and Effort selectors, collapsed tool summary, single-row gate approval, context meter, and `Message >` prompt. |
| `UI-042` | Cockpit 5 spatial modes & keybindings | `FullScreen`, `MidCentered` (`60% × 75%` floating over dimmed live deck), `Docked(Left/Right/Bottom)` (enforcing `A005 >= 480px`), `Unpinned(Left/Right/Bottom)`, and `Minimized` switch deterministically via `⌘J`, `⌥⌘Space`, `⌥⌘C`, `⌥⌘←/→/↓`, `⌥⌘P`, `⇧⌘U/M/E`. |
| `UI-043` | Draggable `"Terminal"` edge-tabs | Unpinned (`Left`/`Right`/`Bottom`) and `Minimized` (`Bottom`) modes expose a sleek `"Terminal"` overlay handle tab draggable along the docked axis (vertical on Left/Right, horizontal on Bottom), persisted per window (`offset_permille`). |
| `UI-044` | Universal dockable auto-tab merging (`C116`) | Docking `2+` panels into the same zone merges them into a single `DockGroup` with `NestedTabBar` (`C113`); single-panel groups emit no tab bar; `active_panel` invariant and `Center >= 480px` hold across all transitions. |
| `UI-045` | Per-panel dock-position locks | `DockZonePolicy` enforces inherent and user/workspace zone locks; disallowed drops leave `DockLayoutTree` unchanged, emit `RejectLockedDrop`, and show inline padlock + reason + `allowed_zones` inside the refused drop zone. |
| `UI-046` | Container-responsive `ResponsivePanel` reflow | Every panel adapts solely to `ContainerMetrics` (`CompactRail`, `NarrowPane`, `StandardPane`, `WideStage`, `ShortStrip` horizontal multi-column layout), maintaining `>= 75%` fill with zero mid-word clipping. |
| `UI-047` | Strict 1-file Atomic Design, `@ferro/theme@2` & zero-cycle gate | Every atom, molecule, organism, template, and page lives in its own `.ferro` file under the 5-layer acyclic stack (`ferro-theme v0.2.0+` `@ferro/theme@2` → peer `ferro-ui v0.5.0` & `ferro-charts v0.5.0` → `ferro-ai-studio` `src/app/ui/`) per [`docs/DESIGN-ATOMIC-MAP.md`](../DESIGN-ATOMIC-MAP.md) & [`docs/HANDOFF-ATOMIC-UI.md`](../HANDOFF-ATOMIC-UI.md). Every atom carries `AtomThemeOverride` parameterization (zero hardcoded colors, zero ignored `_t`), `ferro-light` passes `text_muted_on_bg_elevated_aa`, and `ferro-architect audit-atomic --json .` reports `0` bundled files, `0` layer violations, `0` cycles, and `0` unparameterized atoms. |
