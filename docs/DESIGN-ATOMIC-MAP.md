# Ferro AI Studio — Atomic Design Decomposition & `ferro-ui v0.4.0` Reuse Map

> **Verified Read-Only Against:** `Helms-AI/ferro-ui` `VERSION 0.4.0` (`/Users/ryan/GitHub/helms-ai/ferro-ui`)
> **Covers:** All V2–V4 surfaces, all **16 custom controls (`C101`–`C116`)**, all **47 routes**, Pure-TUI Cockpit, and Multi-Window / Dockable Panels.
> **Related:** [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md), [`docs/DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md), [`docs/DESIGN-VISION-V4.md`](DESIGN-VISION-V4.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

## 1. Verified `Helms-AI/ferro-ui v0.4.0` Audit

Direct inspection of `Helms-AI/ferro-ui` (`v0.4.0`) confirmed that **Atomic Design is already implemented natively** in pure Ferro (`0` React, `0` Node, `0` vtables):

- **`src/ui/nodes.ferro`:** Declares `UiNode` explicitly across **Atoms** (`UiText`, `UiButton`, `UiBadge`, `UiInput`, `UiToggle` w/ `protected_lock`, `UiDivider`, `UiPicker`, `UiProgress`), **Molecules** (`FormField`, `MetricCard`, `ListRow`, `Toolbar`, `StatusBanner`), **Organisms** (`SidebarNav`, `SplitPane`, `DataTable`, `InspectorPanel`, `ModalDialog`), and **Templates** (`AppShellTemplate` + `AppShellBuilder` in `src/ui/builder.ferro`).
- **`src/ui/controls/` & `src/ui/containers/`:** Contains **`235` existing `CustomControl` implementations**, including direct docking, windowing, tabbing, diff, timeline, and precision atom primitives that Ferro AI Studio MUST reuse instead of duplicating.
- **Note on `PRD 06` version baseline:** Updated from `ferro-ui 0.3.0+` to **`ferro-ui 0.4.0+`**.
- **Zero-duplication rule:** Every Studio component composes existing `ferro-ui v0.4.0` primitives first; only genuinely missing precision Atoms, Molecules, and Studio domain Organisms are added cleanly along the cross-repo boundary in §7.

---

## 2. Layer 1 — Atoms

### 2.1 Reused `ferro-ui v0.4.0` Atoms (No Duplication)

| Existing Control | Source File (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `UiText`, `UiButton`, `UiBadge`, `UiInput`, `UiToggle` (`protected_lock`), `UiDivider`, `UiPicker`, `UiProgress` | `nodes.ferro` | Core text, buttons (1 `Primary`/surface), honest locks (`On · Protected`), inputs, progress |
| `SegmentedControl` | `controls/ds_atoms.ferro` | Header deck switcher, scope selectors (`All \| Device \| Env \| Project \| Checkout`), viewport toggles (`1280 \| 768 \| 390`) |
| `StatusLight` | `controls/ds_atoms.ferro` | `idle \| live \| busy \| ok \| warn \| err` dot **always paired with visible word** |
| `KindChip`, `SectionLabel`, `SignalNode`, `RouteMarker`, `StatCounter` | `controls/ds_atoms.ferro` | Passive row labels, uppercase `<= 3`-word micro headings, mono counters |
| `BrandMark`, `ProductMark`, `FingerprintBadge` | `controls/ds_identity.ferro` | Concept A2 mark, wordmark, SHA-256 `plugger.lock` / commit fingerprint display |
| `Kbd`, `Chip`, `Spinner`, `Skeleton` | `controls/nav_overlays.ferro` | Keycap chord hints, structured multi-value chips, loading states |
| `ChunkProgressBar`, `OtpCodeInput` | `controls/enterprise_overlays_feedback.ferro` | Segmented context/wave bars, 6-digit relay pairing code display |

### 2.2 New Precision Atoms (`10` Atoms — Contribute Upstream to `Helms-AI/ferro-ui`)

Decomposed out of `C101`–`C116` so zero Organism draws raw ad-hoc HTML:

| # | Atom | Role | Target Repo |
| :-: | :--- | :--- | :--- |
| 1 | `TelemetryCell` | Borderless mono cell separated by `1px` vertical hairline (`win 2`, `agents 9`, `5h 61%`, `14:22:07`) | `ferro-ui` (`ds_atoms.ferro` / `precision_atoms.ferro`) |
| 2 | `StateGlyph` | Geometric shape + semantic tone (`◐ run`, `◆ wait`, `● pass`, `✕ fail`, `○ queue`) | `ferro-ui` |
| 3 | `MonoDiffStat` | Tabular `+N` / `−M` delta with zero pill border | `ferro-ui` |
| 4 | `MiddleTruncatePath` | Preserves technical casing and leaf suffix (`providers/macos/…/tls_ws_ffi.ferro`) | `ferro-ui` |
| 5 | `RulerAxis` | Pixel/time ruler with minor/major ticks and `data-micro` labels | `ferro-ui` |
| 6 | `ByteCell` | Fixed-width hex byte cell with bracket annotation anchor (`81`, `FF`, `00`) | `ferro-ui` |
| 7 | `HunkCell` | Individual review progress cell (`pass` / `current` / `deferred` / `pending`) | `ferro-ui` |
| 8 | `ReserveTickBar` | Linear meter with proportional fill and single vertical reserve/on-pace notch (`10%`, `80%`) | `ferro-ui` |
| 9 | `EdgeTabHandle` | Machined vertical/horizontal draggable `"Terminal"` handle tab (`⋮⋮` / `⋯`, `↕` / `↔`, `2px` accent edge) | `ferro-ui` |
| 10 | `ZoneLockIndicator` | Passive padlock + `<= 40`-char plain-language reason + `allowed_zones` hint (`S014`) | `ferro-ui` |

---

## 3. Layer 2 — Molecules

### 3.1 Reused `ferro-ui v0.4.0` Molecules

| Existing Control | Source File (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `FormField`, `MetricCard`, `ListRow`, `Toolbar`, `StatusBanner` | `nodes.ferro` | Labeled inputs, KPI blocks, compact rows, chrome strips |
| `TabStrip`, `Breadcrumbs`, `Stepper`, `EmptyState`, `Accordion` | `controls/nav_overlays.ferro` | Base tab strips, header breadcrumb, Welcome 4-step rail, empty states |
| `InlineConfirm` | `controls/ds_identity.ferro` | Destructive/gate inline confirmation without modal spam |
| `AppBarHeader`, `PageHeader`, `BottomNavBar`, `CommandBar`, `LayoutPresetBar`, `ActionFooterBar`, `SelectionActionBar` | `controls/enterprise_nav_chrome.ferro` | Window titlebar base, mobile bottom 4-tab bar, footer bars |
| `SpeechVoiceInputBar` | `controls/enterprise_overlays_feedback.ferro` | Live voice waveform + dictation bar |
| `ChipInput` | `controls/enterprise_inputs_pro.ferro` | Structured multi-value token inputs (no comma-delimited text) |

### 3.2 New / Extended Composed Molecules (`12` Molecules)

| # | Molecule | Extends / Reuses | Constituent Atoms | Target Repo |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `StudioTitleBar` | Extends `AppBarHeader` | `BrandMark`, `ProductMark`, `SegmentedControl`, `Breadcrumbs`, `TelemetryCell` | `ferro-ui` / `ferro-ai-studio` |
| 2 | `NestedTabBar` (`C113`) | Extends `TabStrip` | `StateGlyph`, `UiText` (plain muted count), `ZoneLockIndicator` (passive), `UiButton` (`↗` / `↙ Dock` / `+`) | `ferro-ui` |
| 3 | `LedgerRow` | Extends `ListRow` | `UiText` (mono time), `KindChip`, `MiddleTruncatePath`, `MonoDiffStat`, `StateGlyph` | `ferro-ai-studio` |
| 4 | `ContextPressureRibbon` (`C102`) | Extends `ChunkProgressBar` | `ReserveTickBar` (`80%` compaction tick), `StatCounter`, hatched reserve tail | `ferro-ui` |
| 5 | `ApprovalQueueDock` (`C103`) | Extends `ActionFooterBar` + `InlineConfirm` | `StateGlyph` (`◆`), `MiddleTruncatePath`, quiet `Deny` `UiButton`, single `Primary` `Approve once` `UiButton` | `ferro-ai-studio` |
| 6 | `CommandBlockGutter` (`C105`) | New | `StateGlyph`, `UiText` (exit code + duration), `Kbd` | `ferro-ui` |
| 7 | `HunkCard` | Wraps `DiffViewer` hunk | `MiddleTruncatePath`, `MonoDiffStat`, `StateGlyph`, quiet `Defer` / `Mark reviewed` links | `ferro-ai-studio` |
| 8 | `CheckpointScrubber` (`C108`) | New | `RulerAxis`, `MonoDiffStat`, draggable tick handle, `Kbd` | `ferro-ui` |
| 9 | `QuotaBurnGauge` (`C111`) | Extends `MetricCard` | `ReserveTickBar` (on-pace notch), `StatCounter`, `UiText` | `ferro-ui` |
| 10 | `ChordLegendRail` (`C112`) | Extends `StatusBanner` | `Kbd`, `TelemetryCell`, `StatusLight` | `ferro-ui` |
| 11 | `HarnessSelectorStrip` | Composes `UiPicker` + `SegmentedControl` | `StatusLight` (readiness), `UiText` (provider/model/effort), `Kbd` (`⇧⌘U/M/E`) | `ferro-ai-studio` |
| 12 | `CockpitPromptRow` | Composes `UiInput` + `SpeechVoiceInputBar` | `UiText` (`Message >`), `UiInput`, `Kbd` (`⏎`) | `ferro-ai-studio` |

---

## 4. Layer 3 — Organisms

### 4.1 Reused `ferro-ui v0.4.0` Organisms

| Existing Control | Source File (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `CommandPalette`, `Drawer` | `controls/nav_overlays.ferro` | `⌘K` palette, mobile nav sheet |
| `DiffViewer`, `CodeView` | `controls/genui_studio.ferro` | Diff rendering base, TOML/Ferro code views |
| `FileTreeDiff`, `NotificationCenter`, `StatusMatrix`, `VirtualScrollList`, `RichTextEditor` | `controls/dev_productivity.ferro` | File tree diffs, notifications, matrix views, virtualized 500-row ledgers |
| `GanttChartPanel`, `TimelineFeed`, `LogViewer`, `AuditLogTable`, `JsonTreeInspector`, `TreeView`, `ShortcutOverlay`, `SlideOverDrawer`, `SheetModal` | `controls/enterprise_*.ferro` | Lane timeline base, event timelines, logs, wire trace JSON, overlays |

### 4.2 Atomized Domain Organisms (`10` Organisms — Zero Monolithic HTML Emitters)

| # | Organism | Audit | Composed From (Atoms + Molecules + `ferro-ui` Organisms) | Pluggable Seam (`PRD 00 §4.3`) |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `TurnLedger` | `C101` | `VirtualScrollList` + `LedgerRow` + `CommandBlockGutter` | `@ferro/event-store@1` |
| 2 | `ArtifactStage` | `C104` | `SegmentedControl` + `RulerAxis` + `ByteCell` + `MiddleTruncatePath` | `@ferro/browser-preview@1`, `@ferro/device-stream@1`, `@ferro/js-runtime@1` |
| 3 | `HunkReviewStream` | `C106` | `HunkCell` strip + `DiffViewer` + `HunkCard` + `CheckpointScrubber` + `NestedTabBar` | `@ferro/source-control@1`, `@ferro/code-intel@1` |
| 4 | `ReviewGuideRail` | `C107` | `SectionLabel` + `ListRow` + `StateGlyph` + `MiddleTruncatePath` | `@ferro/code-intel@1` |
| 5 | `WorktreeLaneGraph` | `C109` | `TreeView` + `StateGlyph` + `MonoDiffStat` + `MiddleTruncatePath` | `@ferro/git-engine@1` |
| 6 | `AgentLaneDeck` | `C110` | `GanttChartPanel` + `RulerAxis` + `StateGlyph` + `MonoDiffStat` + `StatCounter` | `@ferro/agent-provider@1`, `@ferro/sandbox-runtime@1` |
| 7 | `ProjectHostHub` *(initial: `GitHubProjectHub`)* | `C114` | `NestedTabBar` + `DataTable` + `ReserveTickBar` + `StateGlyph` + `ZoneLockIndicator` + single `Primary` `UiButton` | `@ferro/project-host@1`, `@ferro/roadmap-provider@1` |
| 8 | `EvalBenchmarkMatrix` | — | `DataTable` + `@ferro/charts@1` `Sparkline` + `ReserveTickBar` + `FingerprintBadge` | `@ferro/eval-runner@1`, `@ferro/audit-guard@1` |
| 9 | `ScopeSettingsMatrix` | — | `SegmentedControl` + `DataTable` + `UiToggle` (`protected_lock`) + `ChipInput` + `OtpCodeInput` | `@ferro/auth@1`, `@ferro/relay-protocol@1`, `@ferro/secret-provider@1` |
| 10 | `TuiCockpitOverlay` | `C115` | `HarnessSelectorStrip` + `LedgerRow` + `ApprovalQueueDock` + `ContextPressureRibbon` + `CockpitPromptRow` + `EdgeTabHandle` | `@ferro/cockpit-driver@1`, `@ferro/harness-discovery@1` |

---

## 5. Layer 4 — Templates (Reusing `ferro-ui v0.4.0` Framing Containers)

| Studio Template | Built Directly On (`ferro-ui v0.4.0`) | Role |
| :--- | :--- | :--- |
| **`StudioDeckTemplate`** | `AppShellTemplate` + `StudioTitleBar` + `ChordLegendRail` + `MultiViewDeckFrame` | Enforces `<= 2` full-width chrome bars (`40px` + `28px`) and `22px` status rail |
| **`DockablePanelContainer`** (`C116`) | `DockSplitTree` + `DockTabGroup` + `ResizableSplitPane` + `NestedTabBar` (`C113`) + `ZoneLockIndicator` | Auto-tabbed zone merging (`2+` panels), per-panel `DockZonePolicy` locks, 5 `ContainerSizeClass` reflow modes (`CompactRail`, `NarrowPane`, `StandardPane`, `WideStage`, `ShortStrip`) |
| **`CockpitHostTemplate`** | `DockOverlayHost` + `ConsoleDock` + `ResponsiveDrawerHost` + `TuiCockpitOverlay` (`C115`) | Hosts `FullScreen`, `MidCentered` (`60% × 75%`), `Docked`, `Unpinned` edge-tabs, and `Minimized` bottom `"Terminal"` tab |
| **`MultiWindowHostTemplate`** | `DraggableWindowHost` + `WindowSurface` + `TabWindowFrame` | Synchronized OS windows (`WindowRegistry`) with `↗` tear-off and `↙ Dock` |
| **`ModalWorkspaceTemplate`** | `SheetModal` + `ModalDialog` | Settings (`⌘,`) and Usage (`/usage`) preserving mounted background deck |
| **`OnboardingTemplate`** | `SplitChecklistWizardFrame` + `Stepper` | `/welcome` 4-step harness + `Clone GitHub` onboarding |
| **`TuiAnsiTemplate`** | `renderer-tui-ansi` (`AppShellTemplate`) | 24-bit TrueColor terminal parity (`ferro-ai-studio --tui`) |
| **`MobileCompanionTemplate`** | `BottomNavBar` + `SegmentedControl` | Thin iOS SwiftUI 18+ / Android Compose API 24+ companion specs |

---

## 6. Layer 5 — Pages (47 Routes Mapped to Templates & Organisms)

| Primary Deck / Route Group | Template | Key Organisms |
| :--- | :--- | :--- |
| `Thread ⌥⌘1` (`/$envId/$threadId`, `/new`, `/draft/$id`, `/linked/...`) | `StudioDeckTemplate` + `DockablePanelContainer` + `CockpitHostTemplate` | `TurnLedger`, `ArtifactStage`, `TuiCockpitOverlay` |
| `Review ⌥⌘2` (`/pull-requests`) | `StudioDeckTemplate` + `DockablePanelContainer` | `ReviewGuideRail`, `HunkReviewStream`, `DiffViewer`, `TimelineFeed` |
| `Fleet ⌥⌘3` (`/`, `/workflows`, `/issues`) | `StudioDeckTemplate` + `DockablePanelContainer` | `WorktreeLaneGraph`, `AgentLaneDeck`, `ArtifactStage` |
| `Projects ⌥⌘4` (`/projects/$projectKey/*`) | `StudioDeckTemplate` + `DockablePanelContainer` | `ProjectHostHub` (initial: GitHub + Northstar) |
| `Systems ⌥⌘5` (`/settings/*`, `/usage`, `/wrapped`) | `StudioDeckTemplate` / `ModalWorkspaceTemplate` | `EvalBenchmarkMatrix`, `ScopeSettingsMatrix`, `JsonTreeInspector` |
| Onboarding (`/welcome`) & Shell-less (`/pair`, `/connect`, `/guest`, etc.) | `OnboardingTemplate` / `ModalWorkspaceTemplate` | `HarnessSelectorStrip`, `OtpCodeInput`, `ScopeSettingsMatrix` |
| Multi-Window Pop-outs (`/threads/$envId/$threadId`) | `MultiWindowHostTemplate` | Any tearable Organism (`is_tearable == true`) |

---

## 7. Cross-Repo Boundary (`Helms-AI/ferro-ui` vs. `Helms-AI/ferro-ai-studio`)

| Belongs Upstream in `Helms-AI/ferro-ui` (Theme-Agnostic, Generic) | Belongs in `Helms-AI/ferro-ai-studio` (`src/app/ui/`, Domain-Bound) |
| :--- | :--- |
| 10 new Precision Atoms (`TelemetryCell`, `StateGlyph`, `MonoDiffStat`, `MiddleTruncatePath`, `RulerAxis`, `ByteCell`, `HunkCell`, `ReserveTickBar`, `EdgeTabHandle`, `ZoneLockIndicator`) | Domain Molecules (`LedgerRow`, `ApprovalQueueDock`, `HunkCard`, `HarnessSelectorStrip`, `CockpitPromptRow`) |
| Generic Molecules (`StudioTitleBar`, `NestedTabBar` `C113`, `ContextPressureRibbon` `C102`, `CommandBlockGutter` `C105`, `CheckpointScrubber` `C108`, `QuotaBurnGauge` `C111`, `ChordLegendRail` `C112`) | Domain Organisms (`TurnLedger`, `ArtifactStage`, `HunkReviewStream`, `ReviewGuideRail`, `WorktreeLaneGraph`, `AgentLaneDeck`, `ProjectHostHub`, `EvalBenchmarkMatrix`, `ScopeSettingsMatrix`, `TuiCockpitOverlay`) |
| Template extensions on `DockSplitTree`/`DockTabGroup`/`DockOverlayHost` for `DockZonePolicy` locks & `ContainerMetrics` (`C116`) | All 47 Pages, MVU reducers, pluggable seam bindings (`PRD 00 §4.3`), and domain audit rules |

> **Governance Rule:** Follow Cross-Repo Session-Per-Repo Handoff — never edit `/Users/ryan/GitHub/helms-ai/ferro-ui` from a `ferro-ai-studio` session. Start a dedicated `Helms-AI/ferro-ui` session to implement the upstream Atoms/Molecules/Templates via TDD (`ferro check --json . && ferro test .`), tag a release, and bump `plugger.lock` here.
