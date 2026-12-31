# Cross-Repo Coordination Handoff: `Helms-AI/ferro-ai-studio` → Ferro Atomic UI Coordinator (`777065e1`)

- **Source Repo & Branch:** `Helms-AI/ferro-ai-studio` (`develop`)
- **Coordinator Session:** `"Ferro: Full Blood Codebase Analysis & Minimal-LOC Blueprint"` (`777065e1-fa4a-4c19-94dd-511ee92a0e32`)
- **Coordinator Blueprint:** [`ferro_atomic_ui_architecture_plan.md`](file:///Users/ryan/.gemini/antigravity/brain/777065e1-fa4a-4c19-94dd-511ee92a0e32/ferro_atomic_ui_architecture_plan.md)
- **Coordination Room (`agent-bus`):** `ferro-atomic-ui` (pointer posted in `ferro-build`)
- **Related Studio Specs:** [`docs/DESIGN-ATOMIC-MAP.md`](DESIGN-ATOMIC-MAP.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

## 1. Current Baseline & Alignment

Read-only inspection of `Helms-AI/ferro-ui` (`v0.4.0`) confirmed that the theme engine currently lives inside `ferro-ui` core (`src/ui/theme.ferro`, `themes.ferro`, `theme_tck.ferro`), bundled atoms such as `SegmentedControl` in `src/ui/controls/ds_atoms.ferro` ignore `_t: ThemeTokens`, and `235` `CustomControl`s are bundled across multi-control files.

This handoff aligns 1:1 with the 5-layer acyclic architecture in `ferro_atomic_ui_architecture_plan.md`:

- **Layer 0:** `Helms-AI/ferro-theme` (`@ferro/theme@2`, `v0.2.0+`, `v0.3.0` on `main`)
- **Layer 1A:** `Helms-AI/ferro-ui` (`v0.5.0`) — strictly 1 component per `.ferro` file
- **Layer 1B:** `Helms-AI/ferro-charts` (`v0.5.0`) — strictly 1 component per `.ferro` file
- **Layer 2:** `Helms-AI/ferro-designer` (`v0.2.0`) — zero duplicated `Rgb`/WCAG/palettes
- **Layer 3:** `Helms-AI/ferro-ai-studio` — fills in domain `src/app/ui/` after Phases 0–2 release
- **Enforcement:** `Helms-AI/ferro-workflows@v1.2.0` (`deps:`, `atomic-guard: true`, pure-Ferro `ferro-architect audit-atomic --json .` from `ferro-plugger v0.5.0`) + locked `ferro-hub` rule `rules/stacks/atomic-ui-architecture.md`

---

## 2. Phase 1 Requirements: `Helms-AI/ferro-theme` (`v0.2.0+`, `@ferro/theme@2`)

### 2.1 Surface & Hairline Ladders (`tokens/semantic_tokens.ferro`)

- **4-level anodized surface ladder:**
  - `bg_canvas` — `L0` (`#0b0d12` dark)
  - **`bg_rail`** — `L1` (`#101319` dark; uniform `40px` titlebar, sidebars, sub-tab rails)
  - `bg_surface` — `L2` (`#131720` dark)
  - `bg_elevated` — `L3` (`#1c212e` dark)
- **3-level hairline border ladder:**
  - **`border_row`** — dense ledger row hairline (`#232938` dark)
  - `border_subtle` — pane seam (`#272e3f` dark)
  - `border_strong` — tick, rule, and active boundary (`#3e4860` dark)
- **Semantic reasoning intent tokens:**
  - **`reason`** (`#a78bfa` dark / `#7c3aed` light)
  - **`reason_soft`** (paired soft surface fill for AI reasoning/thinking traces)

### 2.2 Tier-3 Atom Token Structs (`tokens/atom_tokens.ferro`)

Add Tier-3 component token structs alongside `ButtonTheme`, `InputTheme`, `BadgeTheme`, etc., and flow them through `AtomThemeOverride` on `ControlBase` with **zero ignored `_t: ThemeTokens` parameters**:

- `EdgeTabTheme` (machined `"Terminal"` edge-tab surface, border, grip, `2px` active accent edge)
- `ZoneLockTheme` (padlock tone, allowed/denied drop tint, inline reason text tone)
- `RulerTheme` (minor/major tick colors, axis baseline, micro label tone)
- `HunkTheme` (`pass` / `current` / `deferred` / `pending` review cell tones)
- `ReserveTickTheme` (filled bar, reserve/on-pace notch tick, hatched reserve tail)

### 2.3 WCAG 2.1 AA Contrast Fix & TCK Expansion (`providers/ferro_light_theme.ferro`, `engine/wcag_tck.ferro`)

- On `ferro-light`, change `text_muted` against `#f1f5f9` (`bg_elevated`) from `#64748b` (`4.34:1`, fails AA) to **`#475569`** (`>= 6.8:1`).
- Add executable TCK checks in `wcag_tck.ferro`:
  - `text_muted_on_bg_elevated_aa` (`>= 450` / `4.5:1`)
  - `reason_on_bg_surface_aa` (`>= 450` / `4.5:1`)

### 2.4 TrueColor Terminal Tokens (`tokens/terminal_tokens.ferro`)

Ensure `TerminalThemeTokens` exposes 24-bit TrueColor ANSI tokens covering the V4 Pure-TUI Cockpit overlay modes (`FullScreen`, `MidCentered 60%×75%`, `Docked`, `Unpinned`, `Minimized`).

---

## 3. Phase 2 Requirements: `Helms-AI/ferro-ui` (`v0.5.0`, 1 Component = 1 `.ferro` File)

Every component below carries `ControlBase` (with `AtomThemeOverride`), reads `ThemeTokens` directly (zero hardcoded hex colors, zero ignored `_t`), and lives in its own `.ferro` file:

### 3.1 10 New Precision Atoms (`src/ui/atoms/`)

| # | Path | Symbol | Purpose |
| :-: | :--- | :--- | :--- |
| 1 | `src/ui/atoms/indicators/telemetry_cell.ferro` | `TelemetryCell` | Borderless mono telemetry cell separated by `1px` vertical hairline |
| 2 | `src/ui/atoms/indicators/state_glyph.ferro` | `StateGlyph` | Geometric shape + semantic tone (`◐ run`, `◆ wait`, `● pass`, `✕ fail`, `○ queue`) |
| 3 | `src/ui/atoms/typography/mono_diff_stat.ferro` | `MonoDiffStat` | Tabular `+N` / `−M` delta with zero pill border |
| 4 | `src/ui/atoms/typography/middle_truncate_path.ferro` | `MiddleTruncatePath` | Preserves technical casing and leaf suffix |
| 5 | `src/ui/atoms/layout/ruler_axis.ferro` | `RulerAxis` | Pixel/time ruler with minor/major ticks and micro labels |
| 6 | `src/ui/atoms/typography/byte_cell.ferro` | `ByteCell` | Fixed-width hex byte cell with bracket annotation anchor |
| 7 | `src/ui/atoms/indicators/hunk_cell.ferro` | `HunkCell` | Individual review progress cell (`pass` / `current` / `deferred` / `pending`) |
| 8 | `src/ui/atoms/indicators/reserve_tick_bar.ferro` | `ReserveTickBar` | Linear meter with single vertical reserve/on-pace notch (`10%`, `80%`) |
| 9 | `src/ui/atoms/actions/edge_tab_handle.ferro` | `EdgeTabHandle` | Machined draggable `"Terminal"` edge handle tab |
| 10 | `src/ui/atoms/indicators/zone_lock_indicator.ferro` | `ZoneLockIndicator` | Passive padlock + `<= 40`-char plain-language reason + `allowed_zones` hint |

### 3.2 7 New Generic Molecules (`src/ui/molecules/`)

| # | Path | Symbol | Audit | Purpose |
| :-: | :--- | :--- | :---: | :--- |
| 1 | `src/ui/molecules/navigation/studio_title_bar.ferro` | `StudioTitleBar` | — | Uniform `40px` header extending `AppBarHeader` |
| 2 | `src/ui/molecules/navigation/nested_tab_bar.ferro` | `NestedTabBar` | `C113` | `24px` pane tabs with plain muted counts, `⌄` overflow, quiet `↗` tear-off |
| 3 | `src/ui/molecules/display/context_pressure_ribbon.ferro` | `ContextPressureRibbon` | `C102` | Segmented context meter with `80%` compaction tick and hatched reserve tail |
| 4 | `src/ui/molecules/display/command_block_gutter.ferro` | `CommandBlockGutter` | `C105` | State glyph, exit code, duration, and keycap hint gutter |
| 5 | `src/ui/molecules/navigation/checkpoint_scrubber.ferro` | `CheckpointScrubber` | `C108` | `RulerAxis` + draggable checkpoint tick handle + diff delta |
| 6 | `src/ui/molecules/display/quota_burn_gauge.ferro` | `QuotaBurnGauge` | `C111` | `MetricCard` extension with on-pace notch and tabular counters |
| 7 | `src/ui/molecules/navigation/chord_legend_rail.ferro` | `ChordLegendRail` | `C112` | `22px` status/shortcut legend rail |

### 3.3 3 Generic Workspace & Template Extensions (`src/ui/organisms/workspace/` & `src/ui/templates/`)

| # | Path | Symbol | Audit | Purpose |
| :-: | :--- | :--- | :---: | :--- |
| 1 | `src/ui/organisms/workspace/dockable_panel_container.ferro` | `DockablePanelContainer` | `C116` | Adds `DockZonePolicy` locks, `ContainerMetrics` / 5 `ContainerSizeClass` reflow modes, and auto-tabbed `2+` zone merging alongside `dock_split_tree.ferro` & `dock_tab_group.ferro` |
| 2 | `src/ui/templates/cockpit_host.ferro` | `CockpitHostTemplate` | — | Hosts `FullScreen`, `MidCentered` (`60% × 75%`), `Docked`, `Unpinned` edge-tabs, and `Minimized` bottom `"Terminal"` tab |
| 3 | `src/ui/templates/multi_window_host.ferro` | `MultiWindowHostTemplate` | — | Synchronized OS windows with `↗` tear-off and `↙ Dock` |

---

## 4. Stop Boundary & Integration Gate

- **In scope for coordinator (`777065e1`):**
  - Phases 0–5 from `ferro_atomic_ui_architecture_plan.md` across `ferro-workflows`, `ferro-rulebook-hub`, `ferro-theme`, `ferro-ui`, `ferro-charts`, and `ferro-designer`.
  - Incorporating the Phase 1 theme tokens/fixes (§2) and Phase 2 precision atoms/molecules/templates (§3).
- **Out of scope for coordinator (stays in `Helms-AI/ferro-ai-studio`):**
  - All Layer-3 domain molecules (`LedgerRow`, `ApprovalQueueDock`, `HunkCard`, `HarnessSelectorStrip`, `CockpitPromptRow`), 10 domain organisms (`TurnLedger`, `ArtifactStage`, `HunkReviewStream`, `ReviewGuideRail`, `WorktreeLaneGraph`, `AgentLaneDeck`, `ProjectHostHub`, `EvalBenchmarkMatrix`, `ScopeSettingsMatrix`, `TuiCockpitOverlay`), Studio templates, and 47 route pages under `src/app/ui/`.
- **Verification Gate (Coordinator):**
  - `ferro-architect audit-atomic --json .` reports `ok: true`, `bundled_files: 0`, `layer_violations: 0`, `cycles: 0`, `unparameterized_atoms: 0`.
  - `run_theme_tck` passes 100% across all 7 themes + patched `AtomThemeOverride` combinations (including `text_muted_on_bg_elevated_aa` and `reason_on_bg_surface_aa`).
  - `ferro check --json . && ferro test .` green on `Helms-AI/ferro v0.3.0`.
- **Integration Gate (Back to `ferro-ai-studio`):**
  - Post released tags and commit SHAs (`ferro-workflows@v1.2.0`, `ferro-theme@v0.2.0`, `ferro-ui@v0.5.0`, `ferro-charts@v0.5.0`, and `ferro-hub` sync confirmation) to `agent-bus` room `ferro-atomic-ui`.
  - `ferro-ai-studio` will then sync `ferro-hub`, wire `workspace.ferro` / CI `deps:`, and fill in all Layer-3 `src/app/ui/{core,molecules,organisms,templates,pages}/` files (strictly 1 `.ferro` file per component, passing `ferro-architect audit-atomic --json .`, `ferro check --json .`, and `ferro test .`).
