> **Co-authored with Claude Fable 5.2 (`--effort high`)**
> Visual assets: [`mockups/v4/screen-01-cockpit-fullscreen.png`](../mockups/v4/screen-01-cockpit-fullscreen.png) … [`screen-07-dockable-responsive-panels.png`](../mockups/v4/screen-07-dockable-responsive-panels.png)
> Builds on: [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md) (`C101`–`C112`) and [`docs/DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md) (`StudioTitleBar`, `NestedTabBar` `C113`, `GitHubProjectHub` `C114`, `WindowRegistry`)
> Related: [`docs/MOCKUPS.md`](MOCKUPS.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

# Ferro AI Studio V4 — Pure-TUI Cockpit-First & Universal Dockable Responsive Panels

V4 makes Ferro AI Studio **minimal by default while keeping 100% of its power one chord away** through two complementary systems:

1. **Pure-TUI Cockpit (`TuiCockpitOverlay`, `C115`)**: The pure monospace TUI is the primary driving and chat interface, powered directly by **`@ferro/harness-discovery@1`** (`harness-detection`) for inline Provider / Model / Effort selection, with 5 deterministic spatial states (`FullScreen`, `MidCentered 60%×75%`, `Docked Left/Right/Bottom`, `Unpinned` draggable edge-tabs, and `Minimized` draggable bottom `"Terminal"` tab).
2. **Universal Dockable, Lockable & Container-Responsive Panels (`DockablePanelContainer` / `ResponsivePanel`, `C116`)**: Every panel can dock into `Left`, `Right`, `Bottom`, `Center`, or `Floating`, automatically combining into tabbed containers (`NestedTabBar` `C113`) when 2+ panels share a zone, respecting per-panel **dock-position locks** with honest inline refusal, and reflowing strictly from its own container dimensions (`ContainerMetrics`).

---

## 1. Pure-TUI Cockpit Spatial Modes & Keybindings

| Mode (`CockpitMode`) | Geometry & Chrome Behavior | Audit Rule | Keybinding |
| :--- | :--- | :---: | :---: |
| **`FullScreen`** | Fills `100%` of window interior directly beneath uniform `40px` `StudioTitleBar` | `C115-03` | `⌥⌘Space` (`mod+alt+space`) |
| **`MidCentered`** *(default mid-screen)* | Centered **`60%` wide × `75%` tall** (`1152×810` at `1920×1080`) floating over dimmed live deck (`1px #3e4860` border + soft elevation) | `C115-01` (`A007` intentional overlay) | `⌥⌘C` (`mod+alt+c`) |
| **`Docked(Left \| Right \| Bottom)`** | Pinned true layout flow alongside underlying deck (`>= 480px` center width preserved; auto-unpins if violated) | `C115-02` (`A005`) | `⌥⌘←` / `⌥⌘→` / `⌥⌘↓` |
| **`Unpinned(Left \| Right \| Bottom)`** | Collapses to a sleek vertical/horizontal **`"Terminal"`** handle tab protruding from that edge; drags **up/down** (Left/Right) or **left/right** (Bottom) | `C115-04` | `⌥⌘P` (`mod+alt+p`) |
| **`Minimized`** | Hides Cockpit behind a sleek bottom **`"Terminal"`** overlay tab; drags **left/right** along the bottom edge and restores `restore_mode` | `C115-04` | `⌘J` (`mod+j`) |

**Inline `@ferro/harness-discovery@1` selectors inside the Cockpit:**
- **Provider:** `⇧⌘U` (`cockpit.provider` — `claudeAgent`, `codex`, `antigravity`, `opencode`, `cursor`, `acpRegistry`; `NeedsSignIn` rows display `sign in` and cannot activate)
- **Model:** `⇧⌘M` (`modelPicker.toggle`)
- **Effort:** `⇧⌘E` (`composer.effort` — `Low`, `Medium`, `High`, `Max`)

---

## 2. Universal Dockable, Lockable & Container-Responsive Panels

- **Auto-tabbed merging:** Docking `2+` panels into the same `DockZone` (`Left`, `Right`, `Bottom`, `Center`, `Floating`) automatically combines them into one `DockGroup` with a `24px` `NestedTabBar` (`C113`). Single-panel zones render zero redundant tab bar.
- **Per-panel dock-position locks (`DockZonePolicy`):** Combines inherent constraints (`InherentMinWidth`, `InherentLayout`) with user/workspace locks (`UserPinned`, `WorkspacePolicy`). Dropping a panel onto a refused zone leaves `DockLayoutTree` byte-identical, emits `RejectLockedDrop`, and shows an **inline padlock + reason + `allowed_zones` list** inside the refused drop zone (`S014`).
- **True container responsiveness (`ResponsivePanel`):** Panels read **only `ContainerMetrics` (`width_px × height_px`)**, never window width, across 5 size classes:
  - `ShortStrip` (`height < 220px`, takes precedence over width — horizontal multi-column reflow)
  - `CompactRail` (`width < 280px`)
  - `NarrowPane` (`280–479px`)
  - `StandardPane` (`480–899px`)
  - `WideStage` (`width >= 900px`)
  Every panel enforces `>= 75%` content fill with zero mid-word clipping (`A008`).

---

## 3. Pure-Ferro Contracts (`@ferro/ui-control@1` — Controls 15 & 16 of 16)

Extends `C101`–`C112` ([`DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md)) and `C113`–`C114` ([`DESIGN-VISION-V3.md`](DESIGN-VISION-V3.md)) for the `Helms-AI/ferro-ui` handoff (zero vtables, zero untyped maps, zero leaked engine names).

### 3.1 `TuiCockpitOverlay` (`tui_cockpit_overlay` · slot `window.cockpit` · audit `C115`)

```ferro
pub enum DockEdge { Left, Right, Bottom }
pub enum DragAxis { Vertical, Horizontal }

pub enum CockpitMode {
    FullScreen,
    MidCentered,           // 600‰ wide × 750‰ tall, floats over live deck
    Docked(DockEdge),      // pinned: true layout flow beside deck
    Unpinned(DockEdge),    // collapsed to draggable "Terminal" tab on that edge
    Minimized,             // hidden behind draggable bottom "Terminal" tab
}

pub enum CockpitTabKind { UnpinnedEdge, MinimizedBottom }

pub struct EdgeTabAnchor {
    pub kind: CockpitTabKind,
    pub edge: DockEdge,          // MinimizedBottom implies DockEdge.Bottom
    pub offset_permille: u16,    // 0..=1000 clamped along drag_axis(edge), saved per window
}

pub enum EffortLevel { Low, Medium, High, Max }
pub enum HarnessReadiness { Ready, NeedsSignIn, Unavailable }
pub struct HarnessSelection { pub provider: HarnessId, pub model: ModelId, pub effort: EffortLevel }

pub enum CockpitEvent {
    ModeChanged { from: CockpitMode, to: CockpitMode },
    TabDragged { anchor: EdgeTabAnchor },
    PickerToggled { kind: PickerKind, open: bool },
    HarnessSelected { selection: HarnessSelection },
    GateDecided { gate: PendingGate, decision: GateDecision },
    ToolSummaryToggled { expanded: bool },
    MessageSubmitted { text: String },
    AutoUnpinned { edge: DockEdge, center_px: u16 },
}
```

**`C115` audit invariants (`C115-01`–`C115-09`):** `MidCentered` is `600‰ × 750‰` centered without covering `StudioTitleBar`/status rail (`A007` intentional overlay); `Docked(_)` preserves `deck >= 480px` (`A005`, auto-unpins on breach); edge tabs carry exact label `"Terminal"` dragging solely on `drag_axis(edge)`; max 1 solid crimson control window-wide (`y Approve once` while gate active); every picker option derives from `@ferro/harness-discovery@1`; no nested sidebars inside Cockpit; zero leaked engine names.

### 3.2 `DockablePanelContainer` & `ResponsivePanel` (`dockable_panel_container` · slot `workspace.dock` · audit `C116`)

```ferro
pub enum DockZone { Left, Right, Bottom, Center, Floating }

pub enum DockLockKind {
    InherentMinWidth,
    InherentLayout,
    UserPinned,
    WorkspacePolicy,
}

pub struct DockLockRule { pub zone: DockZone, pub kind: DockLockKind, pub reason: String }
pub struct DockZonePolicy {
    pub allowed_zones: Vec<DockZone>,
    pub user_locked_zones: Vec<DockLockRule>,
    pub can_float: bool,
}

pub enum ContainerSizeClass { CompactRail, NarrowPane, StandardPane, WideStage, ShortStrip }
pub struct ContainerMetrics { pub width_px: u32, pub height_px: u32, pub size_class: ContainerSizeClass }

pub trait ResponsivePanel {
    fn panel_id(self) -> PanelId;
    fn dock_policy(self) -> DockZonePolicy;
    fn adapt_to_container(self, metrics: ContainerMetrics) -> UiNode;
    fn min_fill_pct(self) -> u32;   // >= 75
}

pub struct DockGroup {
    pub zone: DockZone,
    pub panels: Vec<PanelId>,
    pub active_panel: PanelId,      // member of panels
    pub locked_order: bool,
}

pub enum DockEvent {
    None,
    MovePanel { panel: PanelId, to: DockZone },
    MergeIntoGroup { panel: PanelId, zone: DockZone },
    SplitZone { zone: DockZone, panel: PanelId, per_mille: u32 },
    SetActivePanel { zone: DockZone, panel: PanelId },
    ToggleZoneLock { zone: DockZone },
    RejectLockedDrop { panel: PanelId, zone: DockZone, reason: String },
    ContainerResized { panel: PanelId, metrics: ContainerMetrics },
}
```

**`C116` audit invariants (`C116.1`–`C116.12`):** Locked drop leaves `DockLayoutTree` byte-identical + emits `RejectLockedDrop` with inline reason & `allowed_zones`; `panels.len() >= 2` renders exactly one `NestedTabBar` (`C113`), `1` renders none; `adapt_to_container` reads only `ContainerMetrics`; `ShortStrip` lays out side-by-side horizontal columns (vertical list fails); `>= 75%` fill floor; `Center >= 480px`; max 1 passive lock glyph per `NestedTabBar`.

---

## 4. 7-Screen V4 Showcase & Single-Pass Visual Notes (`mockups/v4/`)

All 7 screens were generated in a **single pass** in Nano Banana from Fable 5.2 blueprints (zero retries):

| # | File | State / Proof | Observations |
| :-: | :--- | :--- | :--- |
| **01** | `screen-01-cockpit-fullscreen.png` | `FullScreen` (`⌥⌘Space`) | Spotless single-row 40px header, minimal zen pure-TUI Cockpit, exact diff & `y Approve once` CTA. |
| **02** | `screen-02-cockpit-mid-centered.png` | `MidCentered` (`60%×75%`, `⌥⌘C`) | Razor-sharp centered Cockpit over dimmed `Projects → GitHub` deck with live inline `@ferro/harness-discovery@1` picker. |
| **03** | `screen-03-cockpit-docked-right-pinned.png` | `Docked(Right)` (`⌥⌘→`, `Pin ●`) | Clean single-row header, true-flow 58/42 split (`Review` left, pure-TUI Cockpit right). |
| **04** | `screen-04-cockpit-docked-bottom-pinned.png` | `Docked(Bottom)` (`⌥⌘↓`, `Pin ●`) | Clean single-row header, true-flow 56/44 split (`Projects → GitHub` top, Cockpit console bottom). |
| **05** | `screen-05-cockpit-unpinned-right-tab.png` | `Unpinned(Right)` (`⌥⌘P`) | Sharp vertical machined `"Terminal"` edge handle (`⋮⋮`, `>_`, `◆`, `↕`, `⌥⌘P` / `⌘J`). *(Minor quirk: header wrapped to 2 thin rows; playhead flag sits right of line.)* |
| **06** | `screen-06-cockpit-minimized-bottom-tab.png` | `Minimized` (`⌘J`) | Clean single-row header, full Review deck, crisp horizontal bottom `"Terminal"` handle (`⋯ F>_ Terminal · claude-opus-5-6 · max ◆ gate ↔ ⌘J`). |
| **07** | `screen-07-dockable-responsive-panels.png` | Dockable, Lockable & Responsive (`C116`) | Unmistakable locked Left rail (`Left rail locked · Browser Lab requires ≥ 480px`), Right merged 3-panel container (`Browser Lab \| Checks 6/7 \| Terminal`, `+ Merge as tab`, `StandardPane · 740 px`), Bottom merged 2-panel `ShortStrip · 214 px` in 4 horizontal columns. *(Minor quirks: header wrapped to 2 rows; `oversize_len6k_must_fail` typo in col 2.)* |
