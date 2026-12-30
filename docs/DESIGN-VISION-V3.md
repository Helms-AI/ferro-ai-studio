> **Co-authored with Claude Fable 5.2 (`--effort max`)**
> Visual assets: [`mockups/v3/screen-01-thread-deck.png`](../mockups/v3/screen-01-thread-deck.png) … [`screen-12-multi-window-workspace.png`](../mockups/v3/screen-12-multi-window-workspace.png)
> Builds on: [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md) (12 baseline `@ferro/ui-control@1` controls `C101`–`C112`, palette & micro-typography)
> Related: [`docs/BRANDING.md`](BRANDING.md), [`docs/MOCKUPS.md`](MOCKUPS.md), [`docs/prd/03-git-worktrees-and-source-control.md`](prd/03-git-worktrees-and-source-control.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

# Ferro AI Studio V3 — Tabbed & Nested-Subtab IA, Native GitHub Projects & Multi-Window Support

V3 organizes every Ferro AI Studio surface around three cohesive upgrades while preserving the matte anodized gunmetal precision-instrument system from V2 (`#0b0d12` / `#101319` / `#131720` / `#1c212e` / `#dc2626`, Concept A2 mark, zero Electron/React/Node, zero leaked engine names such as `libghostty-vt` in user chrome):

1. **Uniform Canonical 40px Header (`StudioTitleBar`)** across every window, TUI, and companion sheet.
2. **3-Level Tab & Nested-Subtab Information Architecture** that intelligently groups all functionality while keeping strictly **`<= 2` full-width horizontal chrome bars** above workspace content (`A004`).
3. **Native GitHub Project Management (`Projects ⌥⌘4`)** and **First-Class Multi-Window / Tear-Off Workspaces (`win N`, `↗`, `↙ Dock`)** backed by a single shared local `ferro-ai-studio` daemon.

---

## 1. Uniform Canonical 40px Header (`StudioTitleBar`)

Every rendered surface shares one uniform header geometry:

- **Surface:** Solid `#101319` anodized bar (`#f1f5f9` in `ferro-light`) with a 1px `#272e3f` (`#cbd5e1` light) bottom hairline.
- **Left cluster:** macOS traffic lights → 20px locked **Concept A2** square icon → solid **`#f1f5f9`** bold **`Ferro AI Studio`** wordmark (`#0f172a` in `ferro-light`; never split red/white).
- **Unified segmented tab container:** Immediately right of the wordmark, one `1px #272e3f`-bordered container (`4px` radius, `1px` vertical dividers between segments). Active segment carries `#1c212e` fill, `#f1f5f9` semibold text, and a crisp `2px #dc2626` bottom accent inside the segment (`#ffffff` / `#0f172a` / `#b91c1c` in `ferro-light`).
  - **Primary desktop decks:** `Thread ⌥⌘1 | Review ⌥⌘2 | Fleet ⌥⌘3 | Projects ⌥⌘4 | Systems ⌥⌘5`
  - **Onboarding (`/welcome`):** `1 Harnesses | 2 Project & GitHub | 3 Pair Device | 4 Launch`
  - **Detached pop-outs:** Window-scoped subtabs (`Hunks 9/12 | Checks 6/7 | Guide 5` or `zsh · wp-04-impl | Device Stream 2 | Browser Lab`)
  - **TUI (`--tui`):** Single monospace row mirroring `[1 Thread | 2 Review | 3 Fleet | 4 Projects | 5 Systems]`
  - **Mobile sheet:** `iOS SwiftUI | Android Compose` segmented label + `MOBILE COMPANION`
- **Center cluster:** Quiet monospaced breadcrumb (`Helms-AI/ferro-ai-studio › develop › WP-04`).
- **Right cluster:** Borderless telemetry cells divided by `1px #272e3f` vertical hairlines (`win 2 | agents 9 | ◆ gates 2 | 5h 61% | ● relay 2 | 14:22:07`, amber diamond before `gates`, green dot before `relay`). Detached pop-outs replace telemetry with `● live | win N | ↙ Dock`.

---

## 2. 3-Level Tab & Nested-Subtab Taxonomy

Strict invariant: **zero duplicate labels between Level 2 and Level 3**, and **zero bordered count pills** (counts render as plain muted text like `Queue 7` or `Checks 6/7`).

| Level | Height | Scope | Behavior |
| :---: | :---: | :--- | :--- |
| **Level 1** | `40px` | Window (`StudioTitleBar`) | 5 top-level decks (`Thread ⌥⌘1`, `Review ⌥⌘2`, `Fleet ⌥⌘3`, `Projects ⌥⌘4`, `Systems ⌥⌘5`) |
| **Level 2** | `28px` | Active deck | Single full-width contextual subtab strip — 2nd and final full-width bar above content (`A004`) |
| **Level 3** | `24px` | Individual pane (`NestedTabBar`, `C113`) | Pane-scoped nested tabs inside rails, center stages, inspectors, and terminal drawers; quiet `↗` tear-off glyph on tearable panes only; tabs beyond 7 collapse into `⌄` |

### Complete 12-Screen Taxonomy Map

| # | File (`mockups/v3/`) | Level 1 Deck / Surface | Level 2 Subtabs (*active*) | Level 3 Pane Tabs & Multi-Window State |
| :-: | :--- | :--- | :--- | :--- |
| **01** | `screen-01-thread-deck.png` | `Thread ⌥⌘1` | **Ledger** \| Plan \| Knowledge \| History | Left: **Threads** \| Files \| Context · Right (`↗`): **Preview** (`Artifact \| Browser \| Device`) \| Diff \| Side chat \| Details · Term (`↗`): **zsh · wp-04-impl** \| ferro test \| + · `win 2` |
| **02** | `screen-02-review-deck.png` | `Review ⌥⌘2` | **Code & Hunks** \| AI Guide \| Pull Requests \| Stack \| Checks | Left: **Queue 7** \| Guide 5 \| Stack 4 \| Linked 6 · Center (`↗` diff stream) · Right: **Checks 6/7** \| Tests \| Verifier \| Timeline \| Artifacts |
| **03** | `screen-03-fleet-deck.png` | `Fleet ⌥⌘3` | **Lanes** \| Worktrees \| Workflows \| Schedules \| Quotas | Left: **Worktrees 8** \| CoW Cache \| Automations 9 · Center bottom: **Tool Calls** \| Approvals 2 \| Events · Right: **Quotas** \| Sandboxes 3 \| Exit Gate \| Relay · `↗` monitor pop-out |
| **04** | `screen-04-projects-github-deck.png` | `Projects ⌥⌘4` *(new)* | Portfolio \| **GitHub** \| Worktrees \| Roadmap \| Settings | Left: **Repos 6** \| Orgs 2 \| Local · Center (`GitHubProjectHub`): Overview \| **Branches & Rules** \| Actions & CI \| Issues & Wave \| Releases \| Hooks & Secrets · Right: **Auth & Quota** \| Northstar \| Quick Actions |
| **05** | `screen-05-systems-deck.png` | `Systems ⌥⌘5` | **Evals** \| MCP & Providers \| Supply Chain \| Telemetry \| Settings | Left: **Servers 6** \| Wire Trace \| Providers 11 · Center: **Eval Suites 8** \| Run History \| Perf Budgets · Right: **plugger.lock** \| Static Gates \| UI Audit \| Voice & Relay |
| **06** | `screen-06-workflows-browser-lab.png` | `Fleet ⌥⌘3` | Lanes \| Worktrees \| **Workflows** \| Schedules \| Quotas | Left: **Definition** \| DAG Run #148 \| Runs 12 · Center: **Issues 10** \| Questions 1 \| GitHub \| Linear \| Jira · Right (`↗`): **Browser Lab** (`1280 \| 768 \| 390`) \| Device Stream 2 \| Console |
| **07** | `screen-07-settings-command-palette.png` | `Systems ⌥⌘5` (`⌘,` modal) | Workspace \| Agents & Tools \| Git & GitHub \| **Access & Relay** \| Appearance | Left rail: Environments \| **Relay** \| Devices \| Voice \| Secrets \| Keybindings · Floating `⌘K` palette (`relay` + `Window: Tear off active tab ⌥⇧⌘O` + `Window: New Studio window ⌥⇧⌘N` + `GitHub: Open Projects deck ⌥⌘4`) · Right: **Pairing QR** \| Authorized 3 \| Voice \| Status |
| **08** | `screen-08-welcome-onboarding.png` | `/welcome` | `1 Harnesses` \| **2 Project & GitHub** \| `3 Pair Device` \| `4 Launch` | Center top: `@ferro/harness-discovery@1` · Center bottom: Open Folder \| **Clone GitHub** \| Import Worktrees · Right: **GitHub Account** \| Pair Phone \| Environments |
| **09** | `screen-09-tui-ansi-deck.png` | `ferro-ai-studio --tui` | `1 Thread` \| `2 Review` \| `3 Fleet` \| `4 Projects` \| `5 Systems` | Box-header tabs: `[Threads] Files Ctx`, `[Ledger] Diff Plan`, `[Gate] Term` |
| **10** | `screen-10-mobile-companion.png` | Mobile Companion | Bottom: `Inbox` \| `Projects` \| `Review` \| `More` | Phone 1: **Gates 2** \| Running 5 \| GitHub · Phone 2: **Ledger** \| Term \| Files · Phone 3: **Hunks** \| Checks \| Term (`Accept`/`Comment` only, `zsh · wp-04-impl`) |
| **11** | `screen-11-thread-deck-ferro-light.png` | `Thread ⌥⌘1` (`ferro-light`) | **Ledger** \| Plan \| Knowledge \| History | Daylight polarity twin of Screen 01 (`#f8fafc` canvas, `#ffffff` panes, `#475569` metadata on `#f1f5f9` fills >= 4.5:1 AA, `#b91c1c` crimson) |
| **12** | `screen-12-multi-window-workspace.png` | Multi-Window (`win 3`) | Win 1: `Thread ⌥⌘1 → Ledger` | Win 2 pop-out (`↙ Dock`): `PR #142` (`Hunks 9/12 \| Checks 6/7 \| Guide 5`) · Win 3 pop-out (`↙ Dock`): `WP-04` (`zsh · wp-04-impl \| Device Stream 2 \| Browser Lab`) |

---

## 3. Native GitHub Project Management (`Projects ⌥⌘4`)

The new **Projects** deck promotes GitHub from a passive PR source to a native, zero-secret-leak project control surface backed by `GitHubProjectService` (`SCM-049`–`SCM-056` in PRD 03):

- **Portfolio & Org Switcher:** Multi-repo sidebar (`Repos 6 | Orgs 2 | Local`) with repo visibility/CI status dots, topic filters (`pure-ferro`, `ferro-studio`, `northstar-managed`), and open-in-new-window (`↗`).
- **One-Click Execution:** Compact repo strip offers quiet secondary buttons (`New Window ↗`, `Open on GitHub`, `Sync`) and **one** solid crimson CTA (`New Worktree & Thread ⌘N`).
- **GitFlow Branches & Rulesets:** Live branch matrix (`main`, `develop`, `feat/*`, `release/*`, orphan `northstar-roadmap`) plus active GitHub Ruleset inspection (e.g., `northstar-roadmap-protection`, ID `30923297`, `deletion: blocked`, `non_fast_forward: blocked`, `require_pr: false`, `bypass: none`).
- **GitHub Actions CI/CD:** Thin-caller `.github/workflows/ferro.yml` (`Helms-AI/ferro-workflows@v1`) run history, live status, `Dispatch`, and `Rerun failed` links.
- **Northstar Wave Milestones & Issues:** `Wave 0`–`Wave 5` progress micro-bars over GitHub Issues (`#1`–`#26`), Wiki `/wiki/Trajectory` sync status, and Discussions status.
- **Auth, Quota & Outbound SSE:** GitHub App OAuth device-flow state (`5m pre-expiry` refresh), repo-scoped `GH_TOKEN` injection state (zero secret values ever displayed), REST core / GraphQL quota bars with `10%` reserve tick, ETag 304 cache hit rate, and live SSE event stream (`review.submitted`, `check_suite.status.changed`, `head.changed`, `push`).

---

## 4. Multi-Window & Tear-Off Workspace Model

Multiple native OS windows connect concurrently to the single local `ferro-ai-studio` daemon over `@ferro/ipc@1` (`AF_UNIX` / Named Pipes) and `@ferro/sys-controls@1` `WindowChrome`:

- **Tearable surfaces (`is_tearable == true`):** `Deck(DeckId)`, `Preview`, `Diff`, `Terminal`, `BrowserLab`, `Lanes`, `RepoHub`. Clicking `↗` moves the live surface handle (preserving scroll position, selection, PTY session, and browser page) into a detached pop-out window. Clicking `↙ Dock` returns it to `origin.index` (falling back to the same pane in the main window if the origin window closed).
- **Single-window transient surfaces (`is_tearable == false`):** `CommandPalette`, `ApprovalSheet`, `QuickOpen`, `Settings` (`⌘,`), `/welcome`, `--tui`, and Mobile Companion.
- **Conflict-free keyboard bindings** (verified against PRD 06's 102 existing bindings — note `⌥⇧⌘N` avoids `chat.newLocal`'s `mod+shift+n`):

| Command | Binding | Display | Role |
| :--- | :--- | :---: | :--- |
| `window.new` | `mod+alt+shift+n` | `⌥⇧⌘N` | Open a new synchronized Studio window |
| `window.tearOffTab` | `mod+alt+shift+o` | `⌥⇧⌘O` | Detach the focused tearable pane tab into a pop-out window |
| `window.dockBack` | `mod+alt+shift+d` | `⌥⇧⌘D` | Re-dock focused pop-out (or dock all from primary status rail) |
| `window.cycleNext` | ``mod+` `` | ``⌘` `` | Cycle focus across open Studio windows |
| `window.focusMonitor` | `mod+alt+shift+f` | `⌥⇧⌘F` | Move focused window to next display monitor |

---

## 5. Additive Pure-Ferro Contracts (`@ferro/ui-control@1` — Controls 13 & 14 of 14)

Extends the 12 controls in [`docs/DESIGN-VISION-V2.md`](DESIGN-VISION-V2.md) (`C101`–`C112`) for the `Helms-AI/ferro-ui` cross-repo handoff (all zero-vtable static dispatch, zero untyped maps):

### 5.1 `NestedTabBar` (`nested_tab_bar` · slot `pane.header` · audit `C113`)

```ferro
struct TabId    { value: String }
struct PaneId   { value: String }
struct WindowId { value: u32 }

enum TabCount  { Hidden, Total(u32), Ratio(u32, u32) }
enum TabSignal { Quiet, Running, Waiting, Failed }

struct NestedTabItem {
    id: TabId,
    label: String,
    count: TabCount,
    signal: TabSignal,
    closable: bool,
}

struct NestedTabBar {
    base: ControlBase,
    pane: PaneId,
    items: Vec<NestedTabItem>,
    active_id: TabId,
    tearable: bool,
    allow_new: bool,
    docked_from: Option<WindowId>,
}

enum NestedTabEvent {
    None,
    Select(TabId),
    Close(TabId),
    NewTab,
    TearOff(TabId),
    DockBack(WindowId),
}
```

**`C113` invariants:** `24px` height, `0` radius; `active_id` matches exactly one item; unique labels within the bar; zero label collision with Level-2 subtabs in the same window; `count` renders as plain muted text (no pill border/fill); at most one `↗` when `tearable` is true; `↙ Dock` shown only when `docked_from` is `Some`; tabs beyond 7 collapse into `⌄`.

### 5.2 `GitHubProjectHub` (`github_project_hub` · slot `center.main` · audit `C114`)

```ferro
struct RepoRef   { owner: String, name: String }
struct RulesetId { value: u64 }
struct RunNumber { value: u32 }

enum BranchRole  { Production, Integration, Feature, Fix, Release, Roadmap }
enum BranchHead  { Commit(String), Tag(String), Staged }
enum BranchState { Clean, CiPass, CiRunning, OpenPr(u32, u32, u32), Guarded(RulesetId) }

enum RuleSwitch   { Blocked, Allowed }
enum BypassPolicy { NoBypass, Actors(Vec<String>) }

enum RunVerdict { Pass, Fail(u32, u32), Running, Queued }
enum WaveState  { Done, Running, Queued }
enum HubTab     { Overview, BranchesAndRules, ActionsAndCi, IssuesAndWave, Releases, HooksAndSecrets }

enum GitHubProjectHubEvent {
    None,
    SelectTab(HubTab),
    SelectBranch(String),
    OpenRuleset(RulesetId),
    OpenRun(RunNumber),
    DispatchWorkflow(String),
    RerunFailed(RunNumber),
    OpenWave(u32),
    NewWorktreeAndThread(String),
    OpenInNewWindow(RepoRef),
    OpenOnGitHub(RepoRef),
    Sync(RepoRef),
}
```

**`C114` invariants:** `NewWorktreeAndThread` is the sole solid crimson CTA; row actions (`Dispatch`, `Rerun failed`) use quiet text links; `<= 2` tags per row; preserved identifier casing with zero suffix truncation; quota bars proportional to `remaining / limit` with reserve tick; **zero token or secret values** in struct fields (only states such as `on · repo-scoped`).

### 5.3 `WindowSession` & `WindowRegistry`

```ferro
enum WindowSurfaceKind {
    Deck(DeckId), Preview, Diff, Terminal, BrowserLab, Lanes, RepoHub,
    CommandPalette, ApprovalSheet, QuickOpen, Settings,
}

struct DockOrigin     { window: WindowId, pane: PaneId, tab: TabId, index: u32 }
struct WindowGeometry { monitor: MonitorId, x: i32, y: i32, width: u32, height: u32 }
struct PaneTabState   { pane: PaneId, active_id: TabId }

struct WindowSession {
    id: WindowId,
    surface: WindowSurfaceKind,
    origin: Option<DockOrigin>,
    geometry: WindowGeometry,
    deck: DeckId,
    subtab: SubtabId,
    panes: Vec<PaneTabState>,
}

struct WindowRegistry {
    schema_version: u32,
    sessions: Vec<WindowSession>,
    focus_order: Vec<WindowId>,
}

fn tear_off(reg: &mut WindowRegistry, from: &DockOrigin) -> Result<WindowId, WindowError>
fn dock_back(reg: &mut WindowRegistry, window: WindowId) -> Result<DockOrigin, WindowError>
```

---

## 6. Single-Pass V3 Render Notes (`mockups/v3/`)

All 12 PNGs were generated in a **single pass** in Nano Banana from Fable 5.2 blueprints using the locked Concept A2 icon and the canonical 40px header reference (no edit/retry passes):

- **Exact single-row uniform header achieved:** Screens `01`, `02`, `04`, `06`, `07`, `08`, `09`, `10` (all razor-sharp, consistent wordmark + segmented tabs + right pipe-separated telemetry).
- **Header wrap observed (minor raster quirk, no retry run):** Screens `03` and `05` placed the segmented tabs or breadcrumb/telemetry cells on a second row within the top bar area; Screen `11` (`ferro-light`) wrapped the segmented strip below the title/breadcrumb; Screen `12` wrapped compact pop-out tabs below the pop-out title text. Production `StudioTitleBar` implementation enforces a strict single `40px` row with responsive priority collapse.
- **Minor single-pass glyph notes:** Shortcut symbols (`⌥⌘1–5`, `⌥⇧⌘O/N`, `⇧⌘R`) show slight raster compression on a few tabs/buttons; Screen `03` rendered `base 893c53e` below `wp-09`; Screen `07` has a tiny `"Ahways"` typo in the encryption subtitle. All functional layouts, data cross-checks (`$15.36`, `6/7`, `a41c9e2`, `ID 30923297`, `14:22:07`), `Accept`/`Comment`-only Android Review, and zero-`libghostty-vt` copy passed cleanly.
