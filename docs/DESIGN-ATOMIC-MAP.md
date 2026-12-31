# Ferro AI Studio — Atomic Design Decomposition & 5-Layer UI Architecture Map

> **Verified Read-Only Baseline:** `Helms-AI/ferro-ui` `v0.4.0` (`/Users/ryan/GitHub/helms-ai/ferro-ui`)
> **Coordinated Target Stack:** `Helms-AI/ferro-theme` (`@ferro/theme@2`, `v0.2.0+`, `v0.3.0` on `main`) → peer `Helms-AI/ferro-ui` (`v0.5.0`) & `Helms-AI/ferro-charts` (`v0.5.0`) → `Helms-AI/ferro-ai-studio` (`src/app/ui/`), enforced by `Helms-AI/ferro-workflows@v1.2.0` (`atomic-guard: true`, `ferro-architect audit-atomic --json .`) & locked `ferro-hub` rule `rules/stacks/atomic-ui-architecture.md`.
> **Cross-Repo Handoff:** [`docs/HANDOFF-ATOMIC-UI.md`](HANDOFF-ATOMIC-UI.md) | **Coordinator Plan:** [`ferro_atomic_ui_architecture_plan.md`](file:///Users/ryan/.gemini/antigravity/brain/777065e1-fa4a-4c19-94dd-511ee92a0e32/ferro_atomic_ui_architecture_plan.md)
> **Related:** [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md), [`docs/DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md), [`docs/DESIGN-VISION-V4.md`](DESIGN-VISION-V4.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

## 1. Verified Baseline & 5-Layer Acyclic Target Architecture

Read-only inspection of `Helms-AI/ferro-ui` (`v0.4.0`) confirmed:

- Atomic Design already exists natively in pure Ferro (`0` React, `0` Node, `0` vtables) across `18` core `UiNode` primitives and `235` `CustomControl` implementations.
- **Theme engine status:** Currently built directly into `ferro-ui` core (`src/ui/theme.ferro`, `themes.ferro`, `theme_tck.ferro`). No standalone theme repository exists yet, `ferro-designer/src/design_system.ferro` duplicates `Rgb`/WCAG/palettes, and several bundled atoms (such as `SegmentedControl`) currently ignore `_t: ThemeTokens`.
- **Bundling gap:** `v0.4.0` bundles multiple controls per `.ferro` file (`controls/ds_atoms.ferro`, `controls/nav_overlays.ferro`, `containers/layout_milestone_*.ferro`).
- **Coordinated `v0.5.0` target:** Session `777065e1` extracted **`Helms-AI/ferro-theme` (`@ferro/theme@2`, `v0.2.0+`, `v0.3.0` on `main`)**, decomposed `ferro-ui` (`v0.5.0`) and `ferro-charts` (`v0.5.0`) into **strictly 1 component = 1 `.ferro` file**, added `AtomThemeOverride` on `ControlBase`, and enforced zero-cycle layering + 1-file-per-component mechanically via pure-Ferro `ferro-architect audit-atomic --json .` (`ferro-plugger v0.5.0`).
- **Strict DAG:** `core/` → `atoms/` → `molecules/` → `organisms/` → `templates/` → `pages/`. Peer packages (`ferro-ui`, `ferro-charts`) never import each other; Layer 3 (`ferro-ai-studio`) mounts charts into `ferro-ui` named slots (`dashboard.chart`, `center.main`, `inspector.extra`, `analytics.grid`).
- **Zero-duplication rule:** Every Studio component composes shared Layer 0/1 primitives first; only Studio domain components live in `src/app/ui/`.

---

## 2. Layer 1 — Atoms (1 Component = 1 `.ferro` File)

### 2.1 Reused `ferro-ui v0.5.0` Atoms (Decomposed From `v0.4.0`)

| Existing Control | Target 1-File Path (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `UiText`, `SectionLabel`, `StatCounter`, `Kbd` | `atoms/typography/{text,section_label,stat_counter,kbd}.ferro` | Core text, `<= 3`-word micro headings, mono counters, keycap chords |
| `UiButton` | `atoms/actions/button.ferro` | Quiet/secondary row actions and single `Primary` CTA per surface |
| `UiInput`, `UiToggle` (`protected_lock`) | `atoms/inputs/{input,toggle}.ferro` | Labeled inputs and honest locks (`On · Protected`) |
| `UiDivider` | `atoms/layout/divider.ferro` | Structural pane/row hairlines |
| `UiBadge`, `UiProgress`, `StatusLight`, `KindChip`, `SignalNode`, `RouteMarker`, `Chip`, `Spinner`, `Skeleton`, `ChunkProgressBar` | `atoms/indicators/{badge,progress,status_light,kind_chip,signal_node,route_marker,chip,spinner,skeleton,chunk_progress_bar}.ferro` | Status dots paired with words, passive row labels, structured chips, loading states, segmented bars |
| `BrandMark`, `ProductMark`, `FingerprintBadge` | `atoms/identity/{brand_mark,product_mark,fingerprint_badge}.ferro` | Concept A2 mark, wordmark, SHA-256 `plugger.lock` / commit fingerprints |
| `UiPicker`, `SegmentedControl`, `OtpCodeInput` | `molecules/forms/{picker,segmented_control,otp_code_input}.ferro` | Header deck switcher, scope selectors, 6-digit relay pairing code *(promoted to `molecules/forms/` in `v0.5.0`)* |

### 2.2 New Precision Atoms (`10` Atoms — Upstream in `Helms-AI/ferro-ui v0.5.0`)

Decomposed out of `C101`–`C116` so zero Organism draws raw ad-hoc HTML:

| # | Atom | Target 1-File Path (`ferro-ui/src/ui/`) | Role |
| :-: | :--- | :--- | :--- |
| 1 | `TelemetryCell` | `atoms/indicators/telemetry_cell.ferro` | Borderless mono cell separated by `1px` vertical hairline (`win 2`, `agents 9`, `5h 61%`, `14:22:07`) |
| 2 | `StateGlyph` | `atoms/indicators/state_glyph.ferro` | Geometric shape + semantic tone (`◐ run`, `◆ wait`, `● pass`, `✕ fail`, `○ queue`) |
| 3 | `MonoDiffStat` | `atoms/typography/mono_diff_stat.ferro` | Tabular `+N` / `−M` delta with zero pill border |
| 4 | `MiddleTruncatePath` | `atoms/typography/middle_truncate_path.ferro` | Preserves technical casing and leaf suffix (`providers/macos/…/tls_ws_ffi.ferro`) |
| 5 | `RulerAxis` | `atoms/layout/ruler_axis.ferro` | Pixel/time ruler with minor/major ticks and micro labels |
| 6 | `ByteCell` | `atoms/typography/byte_cell.ferro` | Fixed-width hex byte cell with bracket annotation anchor (`81`, `FF`, `00`) |
| 7 | `HunkCell` | `atoms/indicators/hunk_cell.ferro` | Individual review progress cell (`pass` / `current` / `deferred` / `pending`) |
| 8 | `ReserveTickBar` | `atoms/indicators/reserve_tick_bar.ferro` | Linear meter with proportional fill and single vertical reserve/on-pace notch (`10%`, `80%`) |
| 9 | `EdgeTabHandle` | `atoms/actions/edge_tab_handle.ferro` | Machined vertical/horizontal draggable `"Terminal"` handle tab (`⋮⋮` / `⋯`, `↕` / `↔`, `2px` accent edge) |
| 10 | `ZoneLockIndicator` | `atoms/indicators/zone_lock_indicator.ferro` | Passive padlock + `<= 40`-char plain-language reason + `allowed_zones` hint (`S014`) |

### 2.3 Theme Engine Parameterization (`Helms-AI/ferro-theme` `@ferro/theme@2`)

Every atom carries `ControlBase` with `pub theme: AtomThemeOverride` and reads `ThemeTokens` directly in HTML/CSS, 24-bit TrueColor ANSI TUI, and SwiftUI IR emitters (**zero hardcoded hex colors, zero ignored `_t: ThemeTokens` arguments**):

- **4-level anodized surface ladder:** `bg_canvas` (`L0 #0b0d12`), **`bg_rail`** (`L1 #101319` uniform `40px` titlebar/sidebar/sub-tab rails), `bg_surface` (`L2 #131720`), `bg_elevated` (`L3 #1c212e`).
- **3-level hairline border ladder:** **`border_row`** (`#232938` dense ledger rows), `border_subtle` (`#272e3f` pane seams), `border_strong` (`#3e4860` ticks/rules/active boundaries).
- **Reasoning intent tokens:** **`reason`** (`#a78bfa` dark / `#7c3aed` light) + **`reason_soft`** for AI reasoning/thinking traces.
- **Tier-3 precision atom token structs:** `EdgeTabTheme`, `ZoneLockTheme`, `RulerTheme`, `HunkTheme`, `ReserveTickTheme` in `ferro-theme/src/theme/tokens/atom_tokens.ferro`.
- **WCAG 2.1 AA fix on `ferro-light`:** `text_muted` on `#f1f5f9` (`bg_elevated`) MUST be **`#475569`** (`>= 6.8:1`, replacing `#64748b` at `4.34:1`). `wcag_tck.ferro` verifies `text_muted_on_bg_elevated_aa` and `reason_on_bg_surface_aa` across all 7 themes + patched `AtomThemeOverride` instances.
- **TrueColor cockpit overlay tokens:** `terminal_tokens.ferro` supplies 24-bit ANSI colors for V4 `FullScreen`, `MidCentered`, `Docked`, `Unpinned`, and `Minimized` overlay modes.

---

## 3. Layer 2 — Molecules (1 Component = 1 `.ferro` File)

### 3.1 Reused `ferro-ui v0.5.0` Molecules

| Existing Control | Target 1-File Path (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `FormField`, `ChipInput`, `InlineConfirm`, `SpeechVoiceInputBar`, `SegmentedControl`, `UiPicker`, `OtpCodeInput` | `molecules/forms/{form_field,chip_input,inline_confirm,speech_voice_input_bar,segmented_control,picker,otp_code_input}.ferro` | Labeled inputs, structured chips, inline confirms, voice dictation, pickers, pairing code |
| `MetricCard`, `ListRow`, `StatusBanner`, `EmptyState`, `SelectionActionBar` | `molecules/display/{metric_card,list_row,status_banner,empty_state,selection_action_bar}.ferro` | KPI blocks, compact rows, chrome banners, empty states, bulk actions |
| `Toolbar`, `TabStrip`, `Breadcrumbs`, `Stepper`, `Accordion`, `ActionFooterBar`, `CommandBar`, `LayoutPresetBar` | `molecules/navigation/{toolbar,tab_strip,breadcrumbs,stepper,accordion,action_footer_bar,command_bar,layout_preset_bar}.ferro` | Base tab strips, header breadcrumb, Welcome 4-step rail, action bars |
| `PageHeader` | `molecules/layout/page_header.ferro` | Consistent section header layout |
| `AppBarHeader`, `BottomNavBar` | `organisms/navigation/{app_bar_header,bottom_nav_bar}.ferro` | Window titlebar base and mobile bottom 4-tab bar *(placed under `organisms/navigation/` in `v0.5.0`)* |

### 3.2 New / Extended Composed Molecules (`12` Molecules — 1 `.ferro` File Each)

| # | Molecule | Target 1-File Path | Constituent Atoms / Base |
| :-: | :--- | :--- | :--- |
| 1 | `StudioTitleBar` | `ferro-ui`: `molecules/navigation/studio_title_bar.ferro` | Extends `AppBarHeader`; `BrandMark`, `ProductMark`, `SegmentedControl`, `Breadcrumbs`, `TelemetryCell` |
| 2 | `NestedTabBar` (`C113`) | `ferro-ui`: `molecules/navigation/nested_tab_bar.ferro` | Extends `TabStrip`; `StateGlyph`, plain muted count, `ZoneLockIndicator`, quiet `↗` / `↙ Dock` / `+` |
| 3 | `ContextPressureRibbon` (`C102`) | `ferro-ui`: `molecules/display/context_pressure_ribbon.ferro` | Extends `ChunkProgressBar`; `ReserveTickBar` (`80%` notch), `StatCounter`, hatched reserve tail |
| 4 | `CommandBlockGutter` (`C105`) | `ferro-ui`: `molecules/display/command_block_gutter.ferro` | `StateGlyph`, exit code + duration, `Kbd` |
| 5 | `CheckpointScrubber` (`C108`) | `ferro-ui`: `molecules/navigation/checkpoint_scrubber.ferro` | `RulerAxis`, `MonoDiffStat`, draggable tick handle, `Kbd` |
| 6 | `QuotaBurnGauge` (`C111`) | `ferro-ui`: `molecules/display/quota_burn_gauge.ferro` | Extends `MetricCard`; `ReserveTickBar` (on-pace notch), `StatCounter`, `UiText` |
| 7 | `ChordLegendRail` (`C112`) | `ferro-ui`: `molecules/navigation/chord_legend_rail.ferro` | Extends `StatusBanner`; `Kbd`, `TelemetryCell`, `StatusLight` |
| 8 | `LedgerRow` | `ferro-ai-studio`: `src/app/ui/molecules/ledger_row.ferro` | Extends `ListRow`; mono time, `KindChip`, `MiddleTruncatePath`, `MonoDiffStat`, `StateGlyph` |
| 9 | `ApprovalQueueDock` (`C103`) | `ferro-ai-studio`: `src/app/ui/molecules/approval_queue_dock.ferro` | Extends `ActionFooterBar` + `InlineConfirm`; `StateGlyph`, `MiddleTruncatePath`, quiet `Deny`, single `Primary` `Approve once` |
| 10 | `HunkCard` | `ferro-ai-studio`: `src/app/ui/molecules/hunk_card.ferro` | Wraps `DiffViewer` hunk; `MiddleTruncatePath`, `MonoDiffStat`, `StateGlyph`, quiet `Defer` / `Mark reviewed` |
| 11 | `HarnessSelectorStrip` | `ferro-ai-studio`: `src/app/ui/molecules/harness_selector_strip.ferro` | `UiPicker` + `SegmentedControl` + `StatusLight` + `Kbd` (`⇧⌘U/M/E`) |
| 12 | `CockpitPromptRow` | `ferro-ai-studio`: `src/app/ui/molecules/cockpit_prompt_row.ferro` | `UiInput` + `SpeechVoiceInputBar` + `Kbd` (`⏎`) |

---

## 4. Layer 3 — Organisms (1 Component = 1 `.ferro` File)

### 4.1 Reused `ferro-ui v0.5.0` Organisms

| Existing Control | Target 1-File Path (`ferro-ui/src/ui/`) | Studio Use |
| :--- | :--- | :--- |
| `CommandPalette`, `AppBarHeader`, `BottomNavBar`, `DockTabGroup` | `organisms/navigation/{command_palette,app_bar_header,bottom_nav_bar,dock_tab_group}.ferro` | `⌘K` palette, titlebar, mobile nav, auto-tabbed dock groups |
| `Drawer`, `SlideOverDrawer`, `SheetModal`, `NotificationCenter`, `DraggableWindowHost`, `DockOverlayHost`, `ResponsiveDrawerHost` | `organisms/overlays/{drawer,slide_over_drawer,sheet_modal,notification_center,draggable_window_host,dock_overlay_host,responsive_drawer_host}.ferro` | Sheets, modals, notifications, floating/overlay hosts |
| `DiffViewer`, `CodeView`, `FileTreeDiff`, `RichTextEditor` | `organisms/editors/{diff_viewer,code_view,file_tree_diff,rich_text_editor}.ferro` | Diffs, code views, file trees, editors |
| `GanttChartPanel`, `TimelineFeed`, `LogViewer`, `AuditLogTable`, `JsonTreeInspector`, `TreeView`, `StatusMatrix`, `VirtualScrollList` | `organisms/data/{gantt_chart_panel,timeline_feed,log_viewer,audit_log_table,json_tree_inspector,tree_view,status_matrix,virtual_scroll_list}.ferro` | Lane timeline base, event logs, wire trace JSON, virtualized 500-row ledgers |
| `ShortcutOverlay` | `molecules/overlays/shortcut_overlay.ferro` | Interactive shortcut legend overlay |

### 4.2 Atomized Studio Domain Organisms (`10` Organisms — `src/app/ui/organisms/<name>.ferro`)

| # | Organism | File (`src/app/ui/organisms/`) | Audit | Composed From | Pluggable Seam (`PRD 00 §4.3`) |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | `TurnLedger` | `turn_ledger.ferro` | `C101` | `VirtualScrollList` + `LedgerRow` + `CommandBlockGutter` | `@ferro/event-store@1` |
| 2 | `ArtifactStage` | `artifact_stage.ferro` | `C104` | `SegmentedControl` + `RulerAxis` + `ByteCell` + `MiddleTruncatePath` | `@ferro/browser-preview@1`, `@ferro/device-stream@1`, `@ferro/js-runtime@1` |
| 3 | `HunkReviewStream` | `hunk_review_stream.ferro` | `C106` | `HunkCell` + `DiffViewer` + `HunkCard` + `CheckpointScrubber` + `NestedTabBar` | `@ferro/source-control@1`, `@ferro/code-intel@1` |
| 4 | `ReviewGuideRail` | `review_guide_rail.ferro` | `C107` | `SectionLabel` + `ListRow` + `StateGlyph` + `MiddleTruncatePath` | `@ferro/code-intel@1` |
| 5 | `WorktreeLaneGraph` | `worktree_lane_graph.ferro` | `C109` | `TreeView` + `StateGlyph` + `MonoDiffStat` + `MiddleTruncatePath` | `@ferro/git-engine@1` |
| 6 | `AgentLaneDeck` | `agent_lane_deck.ferro` | `C110` | `GanttChartPanel` + `RulerAxis` + `StateGlyph` + `MonoDiffStat` + `StatCounter` | `@ferro/agent-provider@1`, `@ferro/sandbox-runtime@1` |
| 7 | `ProjectHostHub` *(initial: `GitHubProjectHub`)* | `project_host_hub.ferro` | `C114` | `NestedTabBar` + `DataTable` + `ReserveTickBar` + `StateGlyph` + `ZoneLockIndicator` + single `Primary` `UiButton` | `@ferro/project-host@1`, `@ferro/roadmap-provider@1` |
| 8 | `EvalBenchmarkMatrix` | `eval_benchmark_matrix.ferro` | — | `DataTable` + `@ferro/charts@1` `Sparkline` (via named slot) + `ReserveTickBar` + `FingerprintBadge` | `@ferro/eval-runner@1`, `@ferro/audit-guard@1` |
| 9 | `ScopeSettingsMatrix` | `scope_settings_matrix.ferro` | — | `SegmentedControl` + `DataTable` + `UiToggle` (`protected_lock`) + `ChipInput` + `OtpCodeInput` | `@ferro/auth@1`, `@ferro/relay-protocol@1`, `@ferro/secret-provider@1` |
| 10 | `TuiCockpitOverlay` | `tui_cockpit_overlay.ferro` | `C115` | `HarnessSelectorStrip` + `LedgerRow` + `ApprovalQueueDock` + `ContextPressureRibbon` + `CockpitPromptRow` + `EdgeTabHandle` | `@ferro/cockpit-driver@1`, `@ferro/harness-discovery@1` |

---

## 5. Layer 4 — Templates (1 Component = 1 `.ferro` File)

| Template | Location (`ferro-ui` upstream or `ferro-ai-studio`) | Role |
| :--- | :--- | :--- |
| **`StudioDeckTemplate`** | `src/app/ui/templates/studio_deck_template.ferro` | `AppShellTemplate` + `StudioTitleBar` + `ChordLegendRail`; `<= 2` chrome bars (`40px` + `28px`) + `22px` status rail |
| **`DockablePanelContainer`** (`C116`) | `ferro-ui`: `organisms/workspace/dockable_panel_container.ferro` | Auto-tabbed `2+` zone merging, `DockZonePolicy` locks, 5 `ContainerSizeClass` reflow modes on `dock_split_tree.ferro` & `dock_tab_group.ferro` |
| **`CockpitHostTemplate`** | `ferro-ui`: `templates/cockpit_host.ferro` | Hosts `FullScreen`, `MidCentered` (`60% × 75%`), `Docked`, `Unpinned` edge-tabs, and `Minimized` bottom `"Terminal"` tab |
| **`MultiWindowHostTemplate`** | `ferro-ui`: `templates/multi_window_host.ferro` | Synchronized OS windows (`WindowRegistry`) with `↗` tear-off and `↙ Dock` |
| **`ModalWorkspaceTemplate`** | `src/app/ui/templates/modal_workspace_template.ferro` | Settings (`⌘,`) and Usage (`/usage`) preserving mounted background deck |
| **`OnboardingTemplate`** | `src/app/ui/templates/onboarding_template.ferro` | `/welcome` 4-step harness + `Clone GitHub` onboarding |
| **`TuiAnsiTemplate`** | `src/app/ui/templates/tui_ansi_template.ferro` | 24-bit TrueColor terminal parity (`ferro-ai-studio --tui`) |
| **`MobileCompanionTemplate`** | `src/app/ui/templates/mobile_companion_template.ferro` | Thin iOS SwiftUI 18+ / Android Compose API 24+ companion specs |

---

## 6. Layer 5 — Pages (47 Routes, 1 Page = 1 `.ferro` File in `src/app/ui/pages/`)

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

## 7. Cross-Repo Boundary & CI Enforcement

| Upstream Coordinator (`777065e1`, Phases 0–5) | `Helms-AI/ferro-ai-studio` (`src/app/ui/`, After Release) |
| :--- | :--- |
| `ferro-workflows@v1.2.0` (`deps:`, `atomic-guard: true`, `ferro-architect audit-atomic --json .`) + locked `ferro-hub` rule `atomic-ui-architecture.md` | Sync `ferro-hub`, wire `workspace.ferro` / CI `deps:`, enforce `atomic-guard: true` |
| `ferro-theme@v0.2.0` (`v0.3.0` on `main`, `@ferro/theme@2`: `bg_rail`, `border_row`, `reason`/`reason_soft`, 5 Tier-3 atom structs, `ferro-light` `#475569` AA fix) | Consume `@ferro/theme@2` via `AtomThemeOverride` across every Layer-3 component |
| `ferro-ui@v0.5.0` (10 Precision Atoms, 7 Generic Molecules, `DockablePanelContainer`, `CockpitHostTemplate`, `MultiWindowHostTemplate`) | Fill in 5 domain molecules, 10 domain organisms, 5 Studio templates, and 47 route pages (1 `.ferro` file each) |
| `ferro-charts@v0.5.0` (1-file chart atoms/molecules/organisms on `ferro-theme@v0.2.0`) | Mount charts strictly via named `ExtensionRegistry` slots (zero peer cycle) |

> **Governance Rule:** Never edit sibling `Helms-AI/ferro*` repositories from `ferro-ai-studio`. Coordinate upstream changes exclusively via [`docs/HANDOFF-ATOMIC-UI.md`](HANDOFF-ATOMIC-UI.md) and `agent-bus` room `ferro-atomic-ui`.
