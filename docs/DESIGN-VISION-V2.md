> **Co-authored with Claude Fable 5.2 (`--effort max`, session `98c2a398-8bbd-4dd4-84c3-8e32fb23bb78`)**
> Visual assets: [`mockups/v2/screen-01-thread-deck.png`](../mockups/v2/screen-01-thread-deck.png), [`screen-02-review-deck.png`](../mockups/v2/screen-02-review-deck.png), [`screen-03-fleet-deck.png`](../mockups/v2/screen-03-fleet-deck.png)
> Related: [`docs/BRANDING.md`](BRANDING.md), [`docs/MOCKUPS.md`](MOCKUPS.md), [`docs/prd/06-desktop-web-and-tui-ui.md`](prd/06-desktop-web-and-tui-ui.md)

---

# Ferro AI Studio: precision-instrument redesign

The redesign treats the app as an instrument, not a conversation. Three decks (**Thread**, **Review**, **Fleet**) show the same second, Wed 30 Dec 14:22:07, of one Wave 1 run, so every number cross-checks across screens.

I edited no files. Seven decisions for you are at the end; the contrast finding and the PRD deltas matter most.

Grounding: this repo has no `.ferro` source yet, so file names come from `owned_paths` in `docs/prd/swarm-tasks.json`. `tests/net_pipes/ws_frame_tests.ferro` is my name for a file inside the manifest's real `tests/net_pipes/` directory. Contracts follow the real seam in `ferro-ui/src/ui/extensions.ferro:7`.

---

## 1. Critique of V1 & Futuristic Precision Design Philosophy

### V1 built structure from cards instead of a grid

| Mockup | Evidence in the PNG | Reads as |
|---|---|---|
| `01` | About 43 data values. Three threads in a ~700px rail. `feat/wp-01` appears three times (header, rail, inspector). Four stacked rounded cards. The composer covers the plan card's lower edge. Three composer pills share the silhouette of the passive `feat/wp-01` tag. No tokens, context, cost or latency. Times are relative ("3m ago"). | A chat transcript with an echo inspector |
| `04` | The window fills 77% of the frame. Three PR rows at ~103px each. `+184 −22` is boxed as a pill. The guide is three padded cards with code in a box inside a box: no path, line numbers, hunk header or `+/−` gutter. A `Stacked` tab shows no stack. `feat/ws-shim → main` breaks GitFlow. | A blog post about a PR |
| `08` | Three ~140px cards hold six facts each. State is shown twice (dot plus `running` pill). `Open` looks like a tag. The bar says `3 running · 1 waiting`; the cards show 2 + 1. `cargo test --lib` appears in a pure-Ferro product. `#main` reads as a leaked placeholder. One checkpoint pill has no time axis. | Card soup with wrong numbers |

All three share a window floating in a vignette, one sans face at one size, no baseline grid, no key hints, and state carried by colored dots alone.

### Philosophy: five rules

1. **Panes, not cards.** Structure is 1px hairlines on a shared grid. Nothing floats; nothing is boxed twice.
2. **Position is the label.** A value in an aligned column needs no pill to say what it is.
3. **Mono is machine truth.** If you could `grep` for it, it is mono: paths, refs, SHAs, commands, model IDs, numbers, times.
4. **Color is telemetry. Crimson is the operator's hand.** Crimson marks what you act on or where you are. It never means "error".
5. **Depth is one pixel.** Bevels read as milled edges. No glow, blur or glass.

### Grid

- 4px baseline and 8px module. Every pane seam sits on the 8px grid.
- One set of row heights: 20 (code), 24 (rows), 28 (strips), 32 (control rows), 36 (docks), 40 (title bar), 22 (status rail).
- Pane inset 12px, cell padding 8px. A bordered element never contains another bordered element.
- Frame at 1920×1080: title bar 40 + workspace 1018 + status rail 22.

### Borders and elevation

| Level | Hex | Use |
|---|---|---|
| L0 canvas | `#0b0d12` | ledgers, diffs, terminal, stage |
| L1 recessed chrome | `#101319` | title bar, rails, strips, status rail |
| L2 dock | `#131720` | composer dock, approval dock, table heads |
| L3 transient | `#1c212e` | hover, selection, menus, palette |
| Row hairline | `#232938` | 1px between rows and cells |
| Pane seam | `#272e3f` | 1px between panes |
| Tick | `#3e4860` | ruler ticks, crosshairs, disabled outlines |

- **Anodized bevel:** raised controls get an inset 1px top `rgba(255,255,255,.06)` and 1px bottom `rgba(0,0,0,.35)`. Recessed wells invert it.
- **Crosshair ticks:** a 7×7px `+` in `#3e4860` where two pane seams cross.
- **Radii:** 0 on panes, 4 on controls (`radius_sm`), 2 on key caps and cells. Nothing above 4.
- **Shadow:** only on L3 transients: `0 8px 24px rgba(0,0,0,.5)` plus a 1px `#3e4860` border.
- **Focus ring:** 1px `#dc2626` inset with a 1px canvas gap.

### Micro-typography

| Token | Size/line | Face | Use |
|---|---|---|---|
| `title` | 13/20, 600 | SF Pro Text | pane and thread titles |
| `body` | 13/20 | SF Pro Text | prose |
| `label` | 12/16, 500 | SF Pro Text | row titles, control labels |
| `meta` | 11/16 | SF Pro Text | supporting text |
| `micro` | 10/12, 600, +0.06em, uppercase | SF Pro Text | section labels of three words or fewer |
| `code` | 12/20 (terminal 13/16) | IBM Plex Mono | diffs, code |
| `data` | 11/16, `tabular-nums slashed-zero` | IBM Plex Mono | numbers, ids, refs, paths, times |
| `data-micro` | 10/12, 500 | IBM Plex Mono | axis labels, key caps, gutters |
| `brand` | 13/16, 700 | Syne | wordmark only |

Numbers are right-aligned with the unit in muted text (`128.4` + `k`). Times are absolute (`14:22:07`) or elapsed clocks (`41:12`). SHAs show 7 characters. No text is under 10px. Identifiers are never uppercased and are middle-truncated.

### Density budgets

| Budget | Target | V1 |
|---|---|---|
| Data values per screen | ≥ 250 | ~45 |
| Row height | 20–24px | 48–140px |
| Badges per row | 0–1 (cap 2) | 2–3 |
| Solid crimson CTAs per screen | ≤ 1 | 1 |
| Bars above content | 2 (40 + 28) | 2–3 |
| Largest container padding | 12px | ~20px |
| Non-neutral pixels | ≤ 6%, crimson ≤ 0.5% | not budgeted |
| Pane fill | ≥ 75%, or the pane collapses | 40–55% |

### Color semantics

| Color | Means |
|---|---|
| `#dc2626` crimson | You: the one CTA, caret, active deck, selected-row bar, focus ring, playhead |
| `#38bdf8` sky | running, streaming, tool I/O |
| `#fbbf24` amber | waiting on a person; pressure at 80% or more |
| `#34d399` green | passed, added, healthy |
| `#a78bfa` violet | model reasoning, delegation edges, knowledge |
| `#f87171` coral (theme `danger`) | failed, removed |
| `#f1f5f9` / `#a1adbf` / `#7c879b` | value / label / meta text |
| `#6e7b91` | ticks and inactive glyphs only |

Every state also has a shape and a word: `◐ run`, `◆ wait`, `● pass`, `✕ fail`, `○ queue`.

### Craft

- **Phosphor decay, not glow:** a changed number renders `#f1f5f9`, then decays to its resting color in 600ms. Live rows carry a 2px sky write head. `prefers-reduced-motion` removes both.
- **Sub-pixel sparklines:** the existing `@ferro/charts@1` `Sparkline` at 48×12px, with a 1px stroke on half-pixel centers and a 3px square on the last point.
- **Rulers on every axis:** 3px minor ticks, 6px major ticks, `data-micro` labels.

### Why density and restraint reinforce each other

A badge is what a UI uses when it has no grid. Once values sit in aligned columns, position names the value, the face says machine or human, and a glyph plus a word says state. Screen 3 shows 9 agents × 9 attributes with zero pills.

---

## 2. The 3 Master Screens (Complete Unified Architecture)

The Section 4 prompts carry every literal string. This section defines structure, data and keys.

### Shared chrome on all three decks

- **Title bar, 40px:** traffic lights, the A2 icon at 20px, the wordmark, the deck switcher `Thread ⌥⌘1 | Review ⌥⌘2 | Fleet ⌥⌘3`, a breadcrumb `environment › project › ref`, and five text cells: `agents 9`, `gates 2`, `5h 61%`, `relay 2`, `14:22:07`.
- **Pane strip, 28px:** the second and last bar above content.
- **Status rail, 22px:** `ChordLegendRail` shows the focused region, its keys and host pressure.
- **One key from anywhere:** `⌘K` palette, `⌘P` files, `⇧⌘F` search, `⌘,` settings (24 sections), `⌘U` usage, `⇧⌘M` model picker.

### Screen 1, Thread deck: what one agent is doing and what it needs from you

Route `/$environmentId/$threadId`.

| Pane | x · width | Share | Stack, top to bottom |
|---|---|---|---|
| Left rail | 0 · 264 | 13.75% | seven sections of 24px rows |
| Center | 264 · 880 | 45.83% | strip 28, `TurnLedger` 816 (34 rows), `ApprovalQueueDock` 36, composer dock 138 |
| Right panel | 1144 · 776 | 40.42% | tabs 28, artifact info 24, `ArtifactStage` 558, terminal strip 24, terminal 384 (95×24 cells) |

| Pane | Live data |
|---|---|
| Rail, ENVIRONMENTS | `forge-mbp` local 0.4 ms, `forge-01` ssh 23 ms, `sbx-7f3a` cloud 118 ms |
| Rail, threads | WORKING 3, ACTIVE 6, SETTLED 3 with the repo's real SHAs `893c53e`, `c46d805`, `e89f324`, SNOOZED 1 |
| Rail, KNOWLEDGE | `PRD.md` 252 ln, `00-architecture…contracts.md` 843 ln, `02-providers…protocols.md` 796 ln, `swarm-tasks.json` 1,567 ln, `ferro-memories` |
| Rail, SERVERS | `ferro-ai-studio-mcp`, `github` oauth, `atlassian` oauth, `1password`, `ferro-desktop` 32 actions, `linear` sign in |
| Rail, SKILLS | `/gitflow-release`, `/cross-repo-handoff`, `/ferro-branding`, `/new-ferro-repo` |
| Strip | `turn 7 · 41:12 · 286.4k tok · $3.84` |
| `TurnLedger` | 34 rows from 14:16:20 to 14:22:07 across the kinds `you`, `think`, `plan` (2 / 4), `read`, `find`, `edit`, `run`, `mcp`, `ckpt`, `agent`, `opus`, `gate` |
| Ledger highlights | `edit` `+28 −0`, `+41 −9`, `+4 −3`. `run` `exit 1 · 1.42 s`, `exit 0 · 0.61 s`, `exit 1 · 1.38 s`. `mcp` `github · pull_request_read #142` 310 ms and `atlassian · getJiraIssue PLAT-88` 188 ms. `ckpt` 7 pushed as `a41c9e2`, `+69 −9`. `agent` `verifier-1 · delegate_task` |
| `ApprovalQueueDock` | `gate 2 / 2 · wp-04-author · ferro test tests/net_pipes/ · terminal:operate`, `Deny`, `Approve once` (the screen's one crimson CTA) |
| `ContextPressureRibbon` | `128.4k / 200k · 64%`: system 14.2k, knowledge 22.6k, files 41.8k, history 38.9k, tool output 10.9k, reserve 16.0k, compaction tick at 80% |
| Composer | three chips, a draft, pickers `claude-opus-5-6`, `high`, `Auto-accept edits`, `forge-mbp`, `wp-04-impl`, and the mic |
| `ArtifactStage` | `frame-inspector.html`, v3 of 3, sandboxed, 640×440, 8 MB · 5 ms. Bytes `81 FF 00 00 00 00 01 00 00 01 37 FA 21 3D`; `ext len 16,777,217` against `cap 16,777,216` |
| Terminal | Three command blocks: `ferro check --json` exit 0; `ferro test` `7 passed · 1 failed` at `providers/macos/tls_ws_ffi.ferro:221:5`; `git status --short` |

**Keys.** `F6` cycles `sidebar → conversation → gate → composer → panel → terminal`.
- In `conversation`: `j k` row, `[ ]` turn, `↵` expand, `o` output.
- Global: `⇧⌘Y` approve once, `⇧⌘⌫` deny, `⌘J` terminal, `⌥⌘B` panel, `⌥⌘E` maximize, `⌘D` diff, `⇧⌘J` preview, `⌘T` new panel tab, `⇧⌘B` thread details, `⇧⌘D` dictate, `⌘S` stash, `⇧⌘↵` steer, `esc` stop.

### Screen 2, Review deck: whether the change is right and what proves it

Route `/pull-requests`. Columns read left to right: what to look at, the change, the evidence.

| Pane | x · width | Share | Stack |
|---|---|---|---|
| Left | 0 · 312 | 16.25% | strip 28, PR queue 7 × 44, `ReviewGuideRail` 28 + 5 × 72, STACK 24 + 4 × 24, ISSUES 24 + 6 × 24 |
| Center | 312 · 1064 | 55.42% | PR strip 28, stream header 24, `HunkReviewStream` 910, `CheckpointScrubber` 56 |
| Right | 1376 · 544 | 28.33% | CHECKS 196, TEST OUTPUT 228, VERIFIER 148, LINKS 124, ARTIFACTS 124, TIMELINE 196 |

| Pane | Live data |
|---|---|
| PR queue | `#142` `+182 −22` 6/7, `#139` `+1,204 −38` 5/7, `#144` `+640 −12` 4/7, `#145` `+511 −0` 3/7, `#146` `+96 −4` 2/7, `#148` `+228 −31` 7/7, `#138` merged `5e0d1b7` |
| `ReviewGuideRail` | Five steps mapped to 12 hunks. Step 03 `Extended length · tls_ws_ffi.ferro:218 · hunks 5, 6 · high` is current |
| STACK | `#136 WP-00` merged → `#138 WP-01` merged → `#142 WP-04` → unblocks WP-11, 12, 13, 15, 16, 17. These are the real `depends_on` edges |
| ISSUES | Linear `FER-142` In Progress, Jira `PLAT-88` In Review, four more |
| PR strip | Title, tabs `Summary Guide Timeline Code Artifacts`, `3 hunks left`, `Submit review` disabled. Merge is not offered while a check fails |
| `HunkReviewStream` | `9 / 12 hunks`, head `a41c9e2`, `+182 −22`, 2 files: `providers/macos/tls_ws_ffi.ferro` `+118 −22` in 8 hunks, and `tests/net_pipes/ws_frame_tests.ferro` `+64 −0` in 4 hunks |
| Open hunks | Hunk 5 `@@ -156,5 +218,8 @@ fn read_ext_len` shows a guide note, a failing-test note and a comment draft. Hunk 6 `@@ -171,2 +236,5 @@ fn read_len64` is deferred |
| `CheckpointScrubber` | Seven stops from 13:41 to 14:21, cumulative `+0 −0` to `+182 −22`, brush `5 → 7 · +69 −9`, playhead at 7 |
| CHECKS | Six passed, one failed. `ferro-eval run thread-search` 100% exact, $0, 1.31 s. `ferro test tests/net_pipes/` 7 / 8 |
| TEST OUTPUT | Eight cases with timings; `oversize_len64_must_fail` fails |
| VERIFIER | `verifier-1 · claude-fable-5-2 · read-only · 00:47`: two passed, one running, two queued |
| LINKS, ARTIFACTS, TIMELINE | The thread is `+4 −3 ahead of a41c9e2`; four artifacts; seven events |

**Keys.**
- In `review`: `j k` hunk, `a` accept and advance, `x` reject, `d` defer, `c` comment, `g` guide, `u` layout, `1–5` PR tabs.
- On the scrubber: `← →` stop, `⇧← ⇧→` compare range, `⌘⌫` request rewind.

### Screen 3, Fleet deck: every agent, every blocker, every cost

Route `/`. The PRD's "home, no active thread" state becomes this deck, so the route count stays 47.

| Pane | x · width | Share | Stack |
|---|---|---|---|
| Left | 0 · 448 | 23.33% | `WorktreeLaneGraph` 476 (18 rows), COW CACHE 100, AUTOMATIONS 442 (9 two-line rows) |
| Center | 448 · 1016 | 52.92% | strip 28, deck header 30, `AgentLaneDeck` 9 × 76, `TurnLedger` in fleet scope 240, `ApprovalQueueDock` 36 |
| Right | 1464 · 456 | 23.75% | USAGE 286, SANDBOXES 196, EXIT GATE 316, RELAY 220 |

| Pane | Live data |
|---|---|
| `WorktreeLaneGraph` | Eight lanes (`develop`, `wp-03` to `wp-09`): ten commits, `clonefile × 4 · 18 ms median`, `worktree add on forge-01 · 2.4 s`, `wp-08` queued, three merges, real base `893c53e` |
| COW CACHE | `b-0 2f8e6d1` 0 changed, 5 clones; `b-1 893c53e` 38; `b-2 c46d805` 212; rebuild at 500, GC 30 d |
| AUTOMATIONS | Two workflows (`workflows/pr-review.toml` at step 3 / 5), three cron schedules, two webhooks (60 / min), one background task, one question |
| Strip | `9 agents · 5 run · 2 gate · 1 queue · 1 pass · 1.48M tok · $15.36` |
| `AgentLaneDeck` | Nine lanes: seven authors and two verifiers. Each shows ctx 0–71%, cost $0.00–$4.31, diff and elapsed, beside a time lane from 13:40 to 14:22:07 |
| Lane variety | Drivers `claudeAgent`, `codex`, `antigravity`. Models `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-fable-5-2`, `gpt-5.3-codex`, `gemini-3.8-flash`. Sandboxes local, `ssh forge-01`, `cloud sbx-7f3a` |
| `TurnLedger`, fleet scope | The last eight calls across agents, including `studio_thread_wait`, `delegate_task` and `getJiraIssue` |
| `ApprovalQueueDock` | `gate 1 / 2 · wp-03-author · ferro test tests/event_store/ · waiting 02:13`, `Approve once` |
| USAGE | `claudeAgent · 5 h` 61%, projected 95%. `claudeAgent · weekly` 38%, projected 74%. `codex · 5 h` 44%, projected 89%. Five models total `1,373.6k in · 110.4k out · $15.36` |
| SANDBOXES | `forge-mbp` macos-arm64, cpu 34%, mem 61%, 6 agents. `forge-01` linux-x86_64, cpu 58%, mem 44%, 2 agents. `sbx-7f3a` linux-aarch64, provisioning 00:38 |
| EXIT GATE | Seven packets with test counts, then five gate commands |
| RELAY | E2EE relay at 41 ms, two paired devices, a pairing code, Tailscale, MCP URL, webhooks, guest links |

**Keys.** In `fleet`: `j k` lane, `h l` span, `↵` open the thread on the Thread deck, `s` stop with confirm, `−` and `=` zoom time, `0` fit.

### The three screens cross-check

- `+182 −22` is PR #142, the cumulative total at checkpoint 7, the `wp-04-author` lane and commit `a41c9e2`.
- The nine lanes sum to `$15.36`, the USAGE total.
- `7 passed · 1 failed` appears in the S1 terminal, S2 CHECKS and S3 EXIT GATE.
- `gates 2` in the title bar matches the S1 dock (`2 / 2`) and the S3 dock (`1 / 2`).

### Capability map

| Capability | Visible on | Key |
|---|---|---|
| **t3code** | | |
| Multi-project, multi-host environments | S1 ENVIRONMENTS, S3 SANDBOXES | `⇧⌘H` |
| Threads | S1 rail and ledger | `⌘1–9` |
| Checkpoints and rewind | S2 scrubber, S1 `ckpt` rows | `⌘⌫` |
| Approvals | dock on S1 and S3 | `⇧⌘Y` |
| Subagents | S3 lanes, S1 `agent` rows | `↵` |
| Side chats | S1 panel tab `Side chat` | `⌘T` |
| Workflows | S3 AUTOMATIONS, `/workflows` | `⌘K` |
| PRs, AI review guides, stacks | S2 | `⌥⌘2` |
| Linear and Jira issues | S2 ISSUES, `/issues` | `⌘K` |
| Worktrees and CoW clonefile | S3 graph and cache | `⌥⌘3` |
| Terminals | S1 terminal, drawer anywhere | `⌘J` |
| Browser and device previews | S1 panel tabs | `⇧⌘J` |
| Voice dictation | S1 composer mic | `⇧⌘D` |
| Keybindings | status rail, Settings | `⌘,` |
| 24 settings sections | modal over any deck | `⌘,` |
| E2E relay and mobile pairing | S3 RELAY, title-bar `relay 2` | `⌥⌘3` |
| Usage and quotas | S3 USAGE, title-bar `5h 61%` | `⌘U` |
| **Claude Desktop** | | |
| Projects and knowledge context | S1 KNOWLEDGE, ribbon knowledge slice | `⌥⌘1` |
| Artifacts and live previews | S1 `ArtifactStage`, S2 ARTIFACTS | `⇧⌘J` |
| MCP apps and tool servers | S1 SERVERS, `mcp` rows, stage kind `McpApp` | `⌘,` |
| Connectors and OAuth | S1 SERVERS (`oauth`, `sign in`) | row `↵` |
| Skills | S1 SKILLS, composer `/` | `/` |
| Voice | S1 mic | `⇧⌘D` |
| Background tasks and schedules | S3 AUTOMATIONS | `⌥⌘3` |
| **Codex Desktop** | | |
| Parallel isolated worktree tasks | S3 lanes and graph | `⌥⌘3` |
| Diff-first rapid review | S2 `HunkReviewStream` | `a x d c` |
| Local, cloud and SSH sandboxes | S3 SANDBOXES, composer `host` | `⇧⌘H` |
| Live execution traces | S3 time lanes and fleet ledger | `⌥⌘3` |
| Skills and automations | S1 SKILLS, S3 AUTOMATIONS | `/` |
| Delegation and verification | S3 verifier lanes, S2 VERIFIER | `⌥⌘3` |

---

## 3. Custom `ferro-ui` Controls Specification (`@ferro/ui-control@1`)

Twelve controls. All use the existing seam unchanged:

```ferro
// Helms-AI/ferro-ui · src/ui/extensions.ferro:7 (existing)
pub trait CustomControl {
    fn control_kind(self) -> str
    fn slot_name(self) -> str
    fn audit_control(self) -> Vec<UiAuditViolation>
    fn to_custom_node(self, tokens: ThemeTokens) -> UiNode
}
```

Conventions, matching the controls already in `src/ui/controls/`:
- Each control embeds `pub base: ControlBase`.
- Each provides `render_html`, `render_tui`, `render_ir_json` and `audit`.
- Each emits `UiNode.Custom` with a text fallback.
- Events are a typed enum per control, decoded from `UiAction` by a plain function. Each enum has a `None` variant; no untyped maps.
- Signatures below omit bodies.

```ferro
namespace ui;

@derive(Copy)
pub enum TelemetryTone { Neutral, Run, Wait, Pass, Fail, Reason }
// Run -> tokens.info, Wait -> tokens.warning, Pass -> tokens.success,
// Fail -> tokens.danger, Reason -> new additive role tokens.reason (#a78bfa)
```

| Control | `control_kind` | Slot | Audit rule |
|---|---|---|---|
| `TurnLedger` | `turn_ledger` | `center.main` | `C101` |
| `ContextPressureRibbon` | `context_pressure_ribbon` | `composer.header` (new) | `C102` |
| `ApprovalQueueDock` | `approval_queue_dock` | `center.dock` (new) | `C103` |
| `ArtifactStage` | `artifact_stage` | `inspector.extra` | `C104` |
| `CommandBlockGutter` | `command_block_gutter` | `terminal.gutter` (new) | `C105` |
| `HunkReviewStream` | `hunk_review_stream` | `center.main` | `C106` |
| `ReviewGuideRail` | `review_guide_rail` | `inspector.extra` | `C107` |
| `CheckpointScrubber` | `checkpoint_scrubber` | `center.dock` (new) | `C108` |
| `WorktreeLaneGraph` | `worktree_lane_graph` | `inspector.extra` | `C109` |
| `AgentLaneDeck` | `agent_lane_deck` | `center.main` | `C110` |
| `QuotaBurnGauge` | `quota_burn_gauge` | `inspector.extra` | `C111` |
| `ChordLegendRail` | `chord_legend_rail` | `status.bar` | `C112` |

### 3.1 `TurnLedger`: the thread as a typed ledger

**Geometry.**
- Rows are 24px. Columns: time 72, kind 44, body flex, metric A 76, metric B 72 (right-aligned mono).
- Prose wraps at 20px lines, 72ch maximum.
- A hairline `#232938` closes each turn, not each row.
- User rows carry a 2px `#3e4860` left rule. The live row has a 2px sky write head.
- The selected row has L3 fill and a 2px crimson bar. Collapsed groups read `▸ 3 reads · 1 find`.
- No bubbles, avatars or nested borders.

```ferro
@derive(Copy)
pub enum TurnItemKind {
    UserMessage, AssistantMessage, Reasoning, ProposedPlan, TodoList, UserInputRequest,
    FileChange, CommandExecution, FileSearch, WebSearch, ApprovalRequest,
    RunInterruptRequest, RunInterruptResult, SystemNotice, Error, Compaction,
    Handoff, Fork, ThreadCreated, Subagent, DynamicTool,
}
@derive(Copy) pub enum LedgerScope { Thread, Fleet }
@derive(Copy) pub enum RowPhase { Live, Done, Failed, Gated }

pub struct LedgerMetric { pub value: str, pub unit: str, pub tone: TelemetryTone }
pub struct LedgerRow {
    pub key: str, pub at_ms: u64, pub kind: TurnItemKind, pub phase: RowPhase,
    pub actor: str, pub body: str, pub body_is_code: bool,
    pub metric_a: LedgerMetric, pub metric_b: LedgerMetric,
    pub children: Vec<LedgerRow>, pub output_ref: str,
}
pub struct TurnLedger {
    pub base: ControlBase, pub scope: LedgerScope, pub rows: Vec<LedgerRow>,
    pub selected_key: str, pub viewport_start: u64, pub follow_live: bool,
}
pub fn TurnLedger.new(id: str, scope: LedgerScope) -> TurnLedger

pub enum TurnLedgerEvent {
    None,
    RowSelected { key: str },
    RowToggled { key: str, open: bool },
    OutputOpened { output_ref: str },
    TurnJumped { forward: bool },
    FollowLiveChanged { on: bool },
}
pub fn turn_ledger_decode(action: UiAction) -> TurnLedgerEvent
```

**Keys and accessibility.** `j k` or arrows move by row. `[ ]` move by turn (the PRD's unbound `thread.previousTurn` and `thread.nextTurn`). `↵` expands, `o` opens output, `End` follows live. The control is a `role="log"`. Only the live row is `aria-live="polite"`. A row reads as a sentence: "command, ferro test tests/net_pipes, exit 1, 1.38 seconds".

**Screens and compliance.** S1 (thread scope) and S3 (fleet scope). The `kind` enum is the PRD's 21 canonical turn-item kinds. A command shows one status line plus a link, never a clipped log box. `C101` rejects more than two badges in a row and any metric without a unit.

### 3.2 `ContextPressureRibbon`: where the context window went

**Geometry.**
- 18px tall: mono `ctx 128.4k / 200k`, a 6px recessed track, then mono `64%`.
- Five butt-joined segments with 1px gaps: system, knowledge, files, history, tool output.
- Free space is the empty well. Reserve is a 45° hatch at the right end.
- Minor ticks every 10%. A 1px amber tick marks the compaction threshold.
- Bands: `Calm` under 60%, `Pressure` 60–80% (percent turns `#f1f5f9`), `Critical` at 80% or more (percent turns amber).

```ferro
@derive(Copy) pub enum ContextSlice { System, Knowledge, Files, History, ToolOutput }
@derive(Copy) pub enum PressureBand { Calm, Pressure, Critical, Compacting }

pub struct ContextSegment { pub slice: ContextSlice, pub tokens: u64 }
pub struct ContextPressureRibbon {
    pub base: ControlBase, pub window_tokens: u64, pub reserve_tokens: u64,
    pub compact_at_permille: u32, pub segments: Vec<ContextSegment>, pub focused: ContextSlice,
}
pub fn ContextPressureRibbon.new(id: str, window_tokens: u64, reserve_tokens: u64) -> ContextPressureRibbon
impl ContextPressureRibbon {
    fn used_tokens(self) -> u64
    fn band(self) -> PressureBand
}
pub enum ContextRibbonEvent {
    None,
    SliceFocused { slice: ContextSlice },
    SliceOpened { slice: ContextSlice },
    CompactRequested,
}
```

**Keys and accessibility.** The ribbon is one tab stop. `← →` move between slices, `↵` lists the top contributors, `c` requests compaction. It is a `role="meter"` with `aria-valuetext` "128.4 thousand of 200 thousand tokens, 64 percent, compaction at 80 percent".

**Screens and compliance.** S1 composer dock; a 4px mini form sits in S3 lanes. It always shows its label and numbers. Below 560px it collapses to the text `ctx 64%`. `C102` rejects a bar without a readout and segments that exceed the window.

### 3.3 `ApprovalQueueDock`: every pending approval in one docked row

**Geometry.**
- 36px row on L2, with a 1px amber top line while the queue is non-empty.
- Cells: `◆`, mono `gate 2 / 2`, agent, command (mono, middle-truncated), scope, waiting clock.
- Right: quiet `Deny` with key cap, then solid crimson `Approve once`, 24px tall.
- `e` expands the dock to 132px with cwd, policy reason and paths touched.
- An empty queue collapses the dock to 0px. It never floats.

```ferro
@derive(Copy) pub enum GateKind { Command, FileWrite, Network, Secret, Handoff, UserInput }
@derive(Copy) pub enum GateDecision { ApproveOnce, Deny }

pub struct GateRequest {
    pub request_id: str, pub agent: str, pub kind: GateKind, pub command: str,
    pub scope: str, pub cwd: str, pub policy_reason: str, pub waiting_ms: u64,
}
pub struct ApprovalQueueDock {
    pub base: ControlBase, pub queue: Vec<GateRequest>, pub cursor: u64,
    pub expanded: bool, pub pinned_agent: str,
}
pub enum ApprovalDockEvent {
    None,
    Decided { request_id: str, decision: GateDecision },
    CursorMoved { index: u64 },
    ExpandToggled { open: bool },
    ThreadOpened { agent: str },
}
```

`GateDecision` has no "always allow" variant, so the control cannot emit a broad grant. `Decided` maps to the real command `runtime-request.respond`.

**Keys and accessibility.** `⇧⌘Y` approves once and `⇧⌘⌫` denies. In the region, `[ ]` move between gates, `e` expands, `↵` opens the thread. A new gate is announced once and never steals focus from the composer.

**Screens and compliance.** S1 and S3. It is the only solid crimson control on those screens. `C103` requires exactly one solid accent button and rejects an end-truncated command. The existing `ApprovalGate` (`genui_studio.ferro:310`) stays for single inline cards.

### 3.4 `ArtifactStage`: one frame for artifacts, MCP apps, browser and device

**Geometry.**
- Info row 24px: name, version, kind, viewport, sandbox budget, and at most three quiet text actions.
- 12px rulers on the top and left: minor tick every 8px, major every 40px, label every 80px.
- Recessed stage well. A 12px version rail on the right has one 8×2px tick per version; the current tick is crimson.
- When unavailable, the stage shows a blueprint grid, a kind glyph and a one-line reason.

```ferro
@derive(Copy) pub enum ArtifactKind { Html, McpApp, Browser, Device, Document, Image }
@derive(Copy) pub enum StagePhase { Loading, Live, Paused, Unavailable }

pub struct ArtifactVersion { pub ordinal: u32, pub at_ms: u64, pub producer: str }
pub struct SandboxBudget { pub heap_bytes: u64, pub slice_ms: u32 }
pub struct ArtifactStage {
    pub base: ControlBase, pub title: str, pub kind: ArtifactKind, pub phase: StagePhase,
    pub versions: Vec<ArtifactVersion>, pub current: u32,
    pub viewport_w: u32, pub viewport_h: u32, pub budget: SandboxBudget,
    pub unavailable_reason: str, pub frame: UiNode,
}
pub enum ArtifactStageEvent {
    None,
    VersionSelected { ordinal: u32 },
    ReloadRequested,
    SourceToggled { show_source: bool },
    PoppedOut,
    ViewportChanged { w: u32, h: u32 },
}
```

**Keys and accessibility.** `⌘R` reloads and `⌘L` focuses the URL for `Browser` (both existing PRD bindings). `, .` step versions and `s` toggles source. The version rail is a `role="slider"`.

**Screens and compliance.** S1. `frame` must pass `UiAuditVisitor` before it reaches a renderer. `C104` rejects an `Unavailable` phase without a reason and more than three actions.

### 3.5 `CommandBlockGutter`: the terminal knows where each command starts and ends

**Geometry.**
- 16px gutter left of an 8×16px cell grid.
- One 6×6 square per command at its prompt row: green for exit 0, coral for non-zero, sky and hollow while running.
- A 1px line spans the block's rows. The duration sits in a 56px right gutter in `data-micro`.

```ferro
@derive(Copy) pub enum BlockPhase { Running, Exited }

pub struct CommandBlock {
    pub block_id: str, pub row_start: u32, pub row_end: u32, pub command: str,
    pub phase: BlockPhase, pub exit_code: i32, pub duration_ms: u64,
}
pub struct CommandBlockGutter {
    pub base: ControlBase, pub cols: u32, pub rows: u32, pub cell_w: u32, pub cell_h: u32,
    pub blocks: Vec<CommandBlock>, pub selected_block: str,
}
pub enum CommandBlockEvent {
    None,
    BlockSelected { block_id: str },
    BlockSentToComposer { block_id: str },
    BlockRerun { block_id: str },
}
```

**Keys and accessibility.** With `terminalFocus`: `⌘↑ ⌘↓` move by block, and `⇧⌘↵` sends the block to the composer as a context chip. Each block is a labelled group: "ferro test tests/net_pipes, exit 1, 1.38 seconds".

**Screens and compliance.** S1. `TurnLedger`'s `OutputOpened` scrolls to the block. The chrome shows `95×24` only and no renderer name. `C105` rejects overlapping blocks.

### 3.6 `HunkReviewStream`: review by verdict, one hunk at a time

**Geometry.**
- Header 24px: `9 / 12 hunks`, twelve 14×6px progress cells, then stats.
- File header 28px on L1.
- A collapsed hunk is one 24px row: verdict glyph, ordinal, `@@` range, symbol, `+a −d`.
- Expanded code rows are 20px with two 44px line gutters and a 16px sign column.
- Added rows get `rgba(52,211,153,.08)` and a 2px green edge. Removed rows get `rgba(248,113,113,.08)` and a 2px coral edge.
- The current hunk carries a 2px crimson rail.
- Note rows are 24px: violet for the guide, coral for test evidence.

```ferro
@derive(Copy) pub enum HunkVerdict { Pending, Accepted, Rejected, Deferred, Commented }
@derive(Copy) pub enum HunkLineKind { Context, Added, Removed }
@derive(Copy) pub enum DiffLayout { Unified, Split }
@derive(Copy) pub enum NoteSource { Guide, TestEvidence, Reviewer }

pub struct HunkLine { pub kind: HunkLineKind, pub old_no: u32, pub new_no: u32, pub text: str }
pub struct HunkNote { pub after_new_no: u32, pub source: NoteSource, pub text: str }
pub struct ReviewHunk {
    pub ordinal: u32, pub file_path: str, pub symbol: str,
    pub old_start: u32, pub old_len: u32, pub new_start: u32, pub new_len: u32,
    pub added: u32, pub removed: u32, pub verdict: HunkVerdict,
    pub lines: Vec<HunkLine>, pub notes: Vec<HunkNote>,
}
pub struct HunkReviewStream {
    pub base: ControlBase, pub head_sha: str, pub hunks: Vec<ReviewHunk>,
    pub cursor: u32, pub layout: DiffLayout, pub hide_whitespace: bool,
}
impl HunkReviewStream { fn remaining(self) -> u32 }

pub enum HunkReviewEvent {
    None,
    VerdictSet { ordinal: u32, verdict: HunkVerdict },
    CursorMoved { ordinal: u32 },
    CommentSaved { ordinal: u32, new_no: u32, text: str },
    CommentSentToThread { ordinal: u32, new_no: u32, text: str },
    LayoutChanged { layout: DiffLayout },
}
```

**Keys and accessibility.** `j k` hunk, `a` accept and advance, `x` reject, `d` defer, `c` comment, `u` layout, `↵` expand. The sign column and edges repeat what the tint says, so it works without color. Lines over 100,000 characters keep the PRD's screen-reader guard.

**Screens and compliance.** S2. Per-hunk actions are keys, not repeated buttons. `remaining()` drives the disabled `Submit review` and its `3 hunks left` reason. `C106` rejects hunks whose line counts do not match their ranges. The existing `DiffViewer` (`genui_studio.ferro:239`) stays for read-only diffs.

### 3.7 `ReviewGuideRail`: the AI guide as an index into the diff

**Geometry.**
- A step is 72px with no card: a 2px left rail (green reviewed, crimson current, `#3e4860` pending).
- Line 1 (24px): two-digit ordinal, title, risk word at the right.
- Line 2 (16px): mono anchor `tls_ws_ffi.ferro:218 · hunks 5, 6`.
- Lines 3–4: one sentence of 96 characters or fewer.

```ferro
@derive(Copy) pub enum RiskLevel { Low, Medium, High }
@derive(Copy) pub enum StepProgress { Pending, Current, Reviewed }

pub struct GuideStep {
    pub ordinal: u32, pub title: str, pub summary: str,
    pub anchor_path: str, pub anchor_line: u32, pub hunk_ordinals: Vec<u32>,
    pub risk: RiskLevel, pub progress: StepProgress,
}
pub struct ReviewGuideRail {
    pub base: ControlBase, pub steps: Vec<GuideStep>, pub cursor: u32,
    pub generated_by: str, pub head_sha: str, pub stale: bool,
}
pub enum ReviewGuideEvent {
    None,
    StepSelected { ordinal: u32 },
    HunkRequested { hunk_ordinal: u32 },
    RegenerateRequested,
}
```

**Keys and accessibility.** `g` focuses the guide, arrows move by step, and `↵` jumps to the step's first unreviewed hunk. It is an ordered list. Risk is a word, not a color.

**Screens and compliance.** S2. When `stale` is true the rail states that the guide is behind the head and offers a quiet `Regenerate`. `C107` rejects a step with no hunk and a summary over 96 characters.

### 3.8 `CheckpointScrubber`: rewind on a time axis

**Geometry.**
- 56px dock: a 20px label row over a 36px rail.
- Ticks: 3px per minute, 6px every five minutes with labels.
- Stops are 8px diamonds, hollow when no file changed.
- Each stop is labelled with its ordinal and cumulative `+a −d`.
- The compare range is a 4px `#3e4860` band. The playhead is a 1px crimson line with a 6px cap.

```ferro
pub struct CheckpointStop {
    pub ordinal: u32, pub at_ms: u64, pub files_changed: u32,
    pub added: u32, pub removed: u32, pub commit_sha: str,
}
pub struct CheckpointScrubber {
    pub base: ControlBase, pub start_ms: u64, pub end_ms: u64, pub stops: Vec<CheckpointStop>,
    pub head: u32, pub playhead: u32, pub compare_from: u32,
    pub rollback_supported: bool, pub rollback_blocked_reason: str,
}
pub enum CheckpointEvent {
    None,
    PlayheadMoved { ordinal: u32 },
    CompareRangeSet { from: u32, to: u32 },
    RewindRequested { ordinal: u32 },
    RewindConfirmed { ordinal: u32 },
}
```

Rewind takes two steps. `RewindRequested` opens the PRD's `InlineConfirm` listing the files that revert. Only `RewindConfirmed` dispatches `checkpoint.rollback`.

**Keys and accessibility.** `← →` stop, `⇧← ⇧→` range, `↵` preview, `⌘⌫` request rewind. It is a `role="slider"` with `aria-valuetext` "checkpoint 5 of 7, 14:09, plus 113 minus 13".

**Screens and compliance.** S2. The rewind action is hidden at head and is never primary. When rollback is unsupported the control shows the reason and no action. `C108` rejects unsorted stops.

### 3.9 `WorktreeLaneGraph`: git topology with clone cost on the edges

**Geometry.**
- Rows 24px, lane pitch 16px.
- Edges are 1px `#3e4860`; the selected lane is 1.5px `#f1f5f9`. Bends are 8px quarter arcs.
- Nodes are 7px: circle for a commit, diamond for a clone (with method and ms), ring for a merge. A queued lane is dashed.
- Text columns: subject (sans 12), SHA (mono, 7 characters), time (mono).

```ferro
@derive(Copy) pub enum LaneKind { Base, Worktree, Remote, Queued }
@derive(Copy) pub enum NodeKind { Commit, Clone, Merge, Queued }
@derive(Copy) pub enum CloneMethod { NotAClone, Clonefile, GitWorktreeAdd }

pub struct GraphLane {
    pub lane_id: str, pub label: str, pub kind: LaneKind,
    pub branch: str, pub worktree_path: str, pub host: str,
}
pub struct GraphNode {
    pub node_id: str, pub lane_id: str, pub kind: NodeKind, pub subject: str,
    pub sha: str, pub at_ms: u64, pub parent_ids: Vec<str>,
    pub clone_method: CloneMethod, pub clone_ms: u32,
}
pub struct WorktreeLaneGraph {
    pub base: ControlBase, pub lanes: Vec<GraphLane>, pub nodes: Vec<GraphNode>,
    pub selected_lane: str, pub selected_node: str, pub viewport_start: u64,
}
pub enum WorktreeGraphEvent {
    None,
    LaneSelected { lane_id: str },
    NodeSelected { node_id: str },
    WorktreeOpened { lane_id: str },
    DiffRequested { from_node: str, to_node: str },
}
```

**Keys and accessibility.** `↑ ↓` node, `← →` lane, `↵` open the worktree's thread, `d` diff against base. A row reads "wp-04, extended length, a41c9e2, 14:21".

**Screens and compliance.** S3; a three-node vertical form draws the S2 STACK. Chrome never shows a 40-character SHA. Paths are middle-truncated. `C109` rejects a node whose parent is missing.

### 3.10 `AgentLaneDeck`: the fleet as a multitrack

**Geometry.**
- Header 30px: column labels plus a time ruler.
- Each lane is 76px: a 360px attribute block, four 56px numeric cells (`ctx`, `cost`, `diff`, `elapsed`) and a time lane.
- The attribute block holds a state glyph and word, the agent name, the packet, then `driver · model · sandbox`.
- The time lane has three sub-tracks: git 16px (commit nodes), spans 28px, wait 16px.
- Spans are 12px blocks: violet for model turns, sky for tools. Tests are 2px green or coral ticks.
- Waits are a 45° amber hatch for gates and a dashed line for queues.
- Delegation is a 1px violet connector between lanes. The playhead is 1px crimson.
- The selected lane has L3 fill and a 2px crimson bar.

```ferro
@derive(Copy) pub enum AgentPhase { Queued, Running, Gated, Passed, Failed, Stopped }
@derive(Copy) pub enum AgentRole { Author, Verifier }
@derive(Copy) pub enum SandboxKind { Local, Ssh, Cloud }
@derive(Copy) pub enum SpanKind { ModelTurn, ToolCall, TestRun, GateWait, QueueWait, Commit, Delegation }

pub struct LaneSpan {
    pub span_id: str, pub kind: SpanKind, pub start_ms: u64, pub end_ms: u64,
    pub label: str, pub failed: bool, pub target_agent: str,
}
pub struct AgentLane {
    pub agent: str, pub role: AgentRole, pub packet: str, pub packet_title: str,
    pub driver_kind: str, pub model: str, pub sandbox: SandboxKind, pub host: str,
    pub phase: AgentPhase, pub elapsed_ms: u64, pub context_permille: u32,
    pub cost_micros: u64, pub added: u32, pub removed: u32,
    pub needs: Vec<str>, pub spans: Vec<LaneSpan>,
}
pub struct AgentLaneDeck {
    pub base: ControlBase, pub window_start_ms: u64, pub window_end_ms: u64, pub now_ms: u64,
    pub lanes: Vec<AgentLane>, pub selected_agent: str, pub selected_span: str,
}
pub enum AgentLaneEvent {
    None,
    LaneSelected { agent: str },
    SpanSelected { agent: str, span_id: str },
    ThreadOpened { agent: str },
    StopRequested { agent: str },
    WindowZoomed { start_ms: u64, end_ms: u64 },
}
```

Money is integer micro-dollars; there are no floats. `StopRequested` maps to the real command `subagent.stop`.

**Keys and accessibility.** `j k` lane, `h l` span, `↵` open the thread, `s` stop with `InlineConfirm`, `−` and `=` zoom, `0` fit. It is a grid. Each lane has a one-sentence summary.

**Screens and compliance.** S3. It has zero badges, because state is a glyph plus a word. `↵` replaces a per-row `Open` button. `C110` rejects spans outside the window and a lane without a state word.

### 3.11 `QuotaBurnGauge`: used, on-pace and projected in one bar

**Geometry.**
- 46px block. Line 1: `provider · window` and the percent.
- An 8px recessed track with ticks every 10%.
- A 1px `#f1f5f9` notch above the track marks elapsed window time. A dashed 1px line runs from the fill to a 5px open diamond at the projection.
- The fill is neutral under 80%, amber from 80%, coral at the limit.
- Line 3: `resets in 1 h 48 m · projected 95% at reset`.

```ferro
@derive(Copy) pub enum QuotaWindow { FiveHour, Daily, Weekly, Monthly }
@derive(Copy) pub enum QuotaBand { Clear, Tight, Limited }

pub struct QuotaBurnGauge {
    pub base: ControlBase, pub provider: str, pub window: QuotaWindow,
    pub used_permille: u32, pub elapsed_permille: u32,
    pub resets_at_ms: u64, pub now_ms: u64, pub show_remaining: bool,
}
impl QuotaBurnGauge {
    fn projected_permille(self) -> u32
    fn band(self) -> QuotaBand
}
pub enum QuotaGaugeEvent {
    None,
    UsageOpened { provider: str },
    SnoozeUntilResetRequested { provider: str },
}
```

`show_remaining` honors the PRD's "usage consumed vs remaining" setting. The app passes a `@ferro/charts@1` `LinearGauge` node for the TUI fallback; the control does not redraw chart geometry.

**Keys and accessibility.** One tab stop; `↵` opens `/usage`. It is a `role="meter"` with `aria-valuetext` "61 percent used, resets in 1 hour 48 minutes, projected 95 percent at reset".

**Screens and compliance.** S3. It is never placed in the composer. In rails under 260px it collapses to `5h 61%`. `C111` rejects a gauge without provider and window labels.

### 3.12 `ChordLegendRail`: the keys that work right now

**Geometry.**
- 22px on L1. Left: the region name in mono.
- Chords are 14px key caps (radius 2, 1px `#3e4860` border, top bevel, `data-micro`) with an 11px muted label.
- Groups are split by hairlines. At most nine chords show.
- Right: host pressure and toolchain.

```ferro
pub struct ChordHint { pub command: str, pub keys: str, pub label: str, pub enabled: bool }
pub struct ChordLegendRail {
    pub base: ControlBase, pub region: str,
    pub local: Vec<ChordHint>, pub global: Vec<ChordHint>,
    pub host: str, pub cpu_permille: u32, pub mem_permille: u32, pub toolchain: str,
}
pub fn ChordLegendRail.from_keymap<K: KeymapProvider>(
    id: str, region: str, keymap: K, commands: Vec<str>,
) -> ChordLegendRail

pub enum ChordLegendEvent { None, CommandInvoked { command: str }, KeybindingsOpened }
```

`from_keymap` reads the existing `KeymapProvider` (`keymap_motion.ferro:8`), so the rail always shows the user's own bindings.

**Keys and accessibility.** It is not a tab stop. `?` opens Settings → Keybindings filtered to the region. The focused region references it through `aria-describedby`.

**Screens and compliance.** All three. Chords that do not apply are hidden, not greyed. `C112` rejects more than nine chords and uppercase command ids.

### Handoff to `Helms-AI/ferro-ui`

This repo must not edit `ferro-ui`. A dedicated `ferro-ui` session needs three things:

1. **Contract:** the twelve structs and event enums above, the additive slots `composer.header`, `center.dock`, `terminal.gutter`, and the additive tokens `radius_xs = 2`, `border_hairline = #232938`, `reason = #a78bfa`.
2. **Verification:** `ferro check --json . && ferro test .` in `ferro-ui`, plus a red-then-green audit test per rule `C101`–`C112`.
3. **Stop boundary:** `ferro-ui` owns geometry, rendering and audits. Studio owns the data and consumes a released `@ferro/ui-control@1` through `plugger.lock`.

---

---

## Decisions before build

1. **`#6e7b91` and crimson cannot be body text.** Use `#7c879b` (the theme's `text_muted`) for meta text and keep `#6e7b91` for ticks and glyphs. I computed these ratios by hand with the WCAG formula, so confirm them with `run_theme_tck`:
   - `#6e7b91` is 4.54:1 on canvas, but 4.19:1 on `#131720` and 4.34:1 on `#101319`.
   - `#7c879b` is 4.95:1 on `#131720`, but 4.44:1 on `#1c212e`, so use `#a1adbf` on L3.
   - `#dc2626` is 4.02:1 on canvas, so it is never text. The wordmark is a logotype and exempt.
2. **Three PRD 06 deltas.** I recommend accepting all three.
   - The title bar is 40px on macOS; the PRD says 52px.
   - Five new static commands take the count from 99 to 104: `deck.thread`, `deck.review`, `deck.fleet` on `mod+alt+1/2/3` with `when: !usagePageOpen`, plus `gate.approveOnce` on `mod+shift+y` and `gate.deny` on `mod+shift+backspace`. The `when` clause is needed because `mod+alt+3` is already `usage.period.month` on Mac inside Usage.
   - Route `/` becomes the Fleet deck.
3. **Palette conflict in the repo.** PRD 06 §5 lists the `ferro` theme as `#0D0F12` / `#161A20` / `#C82838`. `docs/BRANDING.md` §6 and your brief say `#0b0d12` / `#131720` / `#dc2626`. I used the brief; PRD 06 needs the fix.
4. **Deletions and failures use the theme's `danger` `#f87171`,** which your brief's palette did not list. This keeps crimson for operator intent only.
5. **Some figures are placeholders.** I could not verify vendor limits or prices in this session. The 200k context window, every dollar figure, the quota percentages and the `ferro test` output format are illustrative. PR numbers and the non-repo SHAs are invented. Bind real values to provider-reported usage at runtime.
6. **Path mismatch to resolve.** `swarm-tasks.json` names `providers/macos/clonefile_ffi.ferro`; PRD 03 names `providers/macos-arm64/checkout_cloner.ferro`.
7. **Expect a second pass on small text.** These prompts hold about 250 strings each, and 11px text may garble. For final art, render the screens from `renderer-html-css` once the controls exist.

---

## Cross-Repo Handoff: `Helms-AI/ferro-ai-studio` -> `Helms-AI/ferro-ui`

Use this handoff block to implement the 12 custom `@ferro/ui-control@1` controls inside `Helms-AI/ferro-ui` (never edit `Helms-AI/ferro-ui` directly from this repository):

- **Target Repo & Branch:** `Helms-AI/ferro-ui` (`develop`)
- **Contract / Scope:** Add the 12 precision-instrument custom controls specified in Section 3 above under `@ferro/ui-control@1` (`UiNode.Custom` / `CustomControl`, zero vtables, strict named structs/enums, zero untyped maps):
  1. `TurnLedger`
  2. `ContextPressureRibbon`
  3. `ApprovalQueueDock`
  4. `ArtifactStage`
  5. `CommandBlockGutter`
  6. `HunkReviewStream`
  7. `ReviewGuideRail`
  8. `CheckpointScrubber`
  9. `WorktreeLaneGraph`
  10. `AgentLaneDeck`
  11. `QuotaBurnGauge`
  12. `ChordLegendRail`
- **Hard Gates:** Every control MUST pass `UiAuditVisitor` (`A001`–`A009`), `run_theme_tck` across all 6 `@ferro/theme@1` themes (`ferro`, `ferro-light`, `obsidian`, `paper`, `helms`, `high-contrast`), keyboard-only navigation tests, and Red-Green-Refactor unit tests.
- **Stop Boundary:** `Helms-AI/ferro-ui` owns generic reusable control primitives, layout math, focus management, and renderer lowering (`renderer-html-css` + `renderer-tui-ansi` + optional `renderer-swiftui-ir`). `Helms-AI/ferro-ai-studio` owns control-plane state binding, live telemetry data, and domain actions.
- **Verification Command:** `ferro check --json . && ferro test . && node .rules/sync.mjs --check`
- **Integration Gate:** Return commit SHA / release tag so `ferro-ai-studio` can pin it via verified `plugger.lock` (`ferro-architect` `G004`).

---

## Round 2 Visual Critique & Refinement Log (Claude Fable 5.2, `max` effort)

Session ID: `98c2a398-8bbd-4dd4-84c3-8e32fb23bb78` (`claude-fable-5-2`, `--effort max`).

> **Note on raster mockups vs. real `ferro-ui` rendering:** Diffusion image generators hit natural legibility limits on dense sub-10px monospace code/telemetry grids (`r` occasionally drawn as `z`, minor OCR drift inside dense tables). All layout geometry, pane ratios, custom control anatomy, color discipline, and hierarchy are locked below; the real pure-Ferro `ferro-ui` implementation will render every glyph mathematically crisp via native text shaping.

**Verdict: 7.6, 6.8 and 6.0. None is at 9 yet.** Layout, density and the custom controls landed. Small-text accuracy and cross-screen consistency did not: three different title bars (S2's 40px bar is right), mono `r` drawn as `z`, and facts that disagree between screens.

**Biggest risk: resolution.** Read showed me the PNGs at about 1344 px wide. If that is their real size, 11px type gets under 8 real pixels, and an edit pass is unlikely to hold these strings; regenerate at 4K first. Check calls marked `?` at full size.

| | S1 Thread | S2 Review | S3 Fleet |
|---|---|---|---|
| (a) Authenticity, density | 8 | 7 | 6 |
| (b) Beauty, craft | 8 | 8 | 7 |
| (c) Agentic ergonomics | 9 | 8 | 8 |
| (d) Legibility, zero defects | 5 | 4 | 3 |
| (e) A2 branding, crimson | 8 | 7 | 6 |
| **Mean** | **7.6** | **6.8** | **6.0** |

## Screen 1: Thread deck

**Keep:** the `TurnLedger` grid, the dock stack (approval row, one crimson `Approve once`, context ribbon) and the byte grid above the terminal.

**Defects**
- About 40 misspelled identifiers, worst in the terminal (six of eight test names) and file paths.
- Both failing `run` rows lost `exit 1` and the duration.
- The `think` starburst reads as a sparkle; three bordered chips share one row.
- 56px title bar, boxed cells, no crimson underline on the active tab.
- Stage ruler reads `0 80 160 320 400 660`?; the half-width table leaves the frame's lower right empty; the ribbon hatch covers all free space.
- Confirm: `+89 −9`?, `c46d806`?, `798 ln`?.

```text
Edit this image. Change only what is listed. Never draw r as z.
TITLE BAR: 40px tall. Remove the boxes around the five right-hand cells; divide them with 1px hairlines. Add a 2px #dc2626 underline under "Thread".
SPELL EVERYWHERE: ferro, providers, macos, errors, frame, verdict, MASK, WsError.TooLarge, WsParse.Len, max_frame_bytes, terminal:operate.
LEDGER: "websocket in docs/prd/". "docs/prd/02-providers-and-agent-protocols.md  796 ln". File names are "tls_ws_ffi.ferro" and "ws_frame_tests.ferro"; the test folder is "tests/net_pipes/". Plan line 3: "Enforce max_frame_bytes on the extended length". "ferro check --json providers/macos/". "PLAT-88". Checkpoint row: "+69 −9". Add right-aligned "exit 1  1.42 s" at 14:20:11 and "exit 1  1.38 s" at 14:21:16. Replace the starburst before "think" with a 6px violet dot. Ledger chips: plain mono text, no border.
LEFT RAIL: "c46d805", "796 ln", "stdio", "1password  op", "32 actions".
STAGE: left ruler 0, 80, 160, 240, 320, 400. Stretch the table to the full frame width.
RIBBON: hatch only the last 8% of the track.
TERMINAL: {"schema_version":1,"ok":true,"errors":0,"warnings":0}. Test names in order: frame_header_splits_fin_opcode_len, unmasked_client_frame_must_fail, fragmented_text_reassembles, ping_pong_roundtrip, close_handshake_echoes_code, queue_full_at_256_frames, len16_boundary_65535, then FAIL oversize_len64_must_fail.
```

## Screen 2: Review deck

**Keep:** the reading order (guide step `03`, hunks 5 and 6, evidence), the collapsed `@@` rows, the scrubber's `5 → 7 · +69 −9` range and the zero solid crimson.

**Defects**
- Hunks 9–12 clone hunks 1–4; the scrubber slices row 12.
- Current hunk 5 shows an accepted check and no crimson rail.
- CHECKS: green check on the failing row, one duplicate row, no result or time columns.
- Invented rows: seven test names, TIMELINE rows 2–6.
- Crimson text: `#142` in the PR title, the scrubber's `head` label.
- Code: `zeturn`, `NoPasse`, `Du64`; new line numbers `235`, `226`, `228`, `249`.
- Three bars above the diff, solid green gutter slabs, a floating comment card, evenly spaced scrubber stops.

```text
Edit this image. Change only what is listed. Never draw r as z.
TITLE BAR: "forge-mbp › ferro-ai-studio › #142 feat/wp-04-impl → develop", "agents 9".
CRIMSON: recolor "#142" in the PR title to #f1f5f9 and the scrubber label to gray "head a41c9e2".
CHROME: move the five tabs into the title row; delete the tab row.
SPELL EVERYWHERE: ferro, return, failed, max_frame_bytes, tls_ws_ffi.ferro, ws_frame_tests.ferro. Every failure call reads "WsParse.Fail(WsError.TooLarge)"; every success call "WsParse.Len".
LEFT: "RFC 6455", "+182 −22", "+1,204 −38", "+96 −4", "5 steps · a41c9e2". Step 02: "tls_ws_ffi.ferro:161 · hunk 3", "Rejects unmasked client frames, RFC 6455 §5.1." Step 05: "8 cases: mask, oversize, fragments, queue full." Stack: "#136 WP-00 scaffold", "unblocks WP-11, 12, 13, 15, 16, 17". Issues: "FER-150 Outbound queue bound", "FER-151", "FER-153", "PLAT-91 WebSocket close codes".
DIFF: "9 / 12 hunks". Progress cells: 1–4 green, 5 crimson outline, 6 amber, 7–11 green, 12 hollow. Hunk 5: no check mark; a 2px crimson rail down its full height. Added lines: faint green tint and a 2px green edge, no solid gutter block. Note and comment rows: flat, full code width, no card.
HUNK 5: the second removed line is old 159: "if len7 == 126u8 { return read_len16(buf) }". New 220 repeats it. New 221: "if len7 == 127u8 { return read_len64(buf) }". Last line: "160  225  WsParse.Len(len)".
HUNK 6: new line numbers 236, 237, 238, 239, 240; "!= 0u64".
ROWS 9–12: "@@ -40,3 +40,21 @@  mask and header cases  +18 −0"; "@@ -61,3 +79,19 @@  fragment cases  +16 −0"; "@@ -80,3 +114,17 @@  queue bound cases  +14 −0"; hollow ring "@@ -93,3 +141,19 @@  extended length cases  +16 −0". Show row 12 whole.
SCRUBBER: place stops at 13:41, 13:47, 13:55, 14:02, 14:09, 14:18, 14:21.
CHECKS: "6 passed · 1 failed". Row 3 "ferro-architect governance". Delete row 4. "node .rules/sync.mjs --check". Coral cross on the last row.
TEST OUTPUT rows 1–7: frame_header_splits_fin_opcode_len, unmasked_client_frame_must_fail, fragmented_text_reassembles, ping_pong_roundtrip, close_handshake_echoes_code, queue_full_at_256_frames, len16_boundary_65535. Path: "providers/macos/tls_ws_ffi.ferro:221:5".
TIMELINE rows 2–6: "14:02 pushed 5e1f0aa +71 −6"; "14:09 pushed 9b27c41 +113 −13"; "14:21 pushed a41c9e2 +182 −22"; "14:21 checks 6 / 7, 1 failed"; "14:21 verifier-1 assigned".
LINKS: "PLAT-88", "~/.worktrees/ferro-ai-studio/wp-04-impl".
```

## Screen 3: Fleet deck

**Keep:** the nine-lane `AgentLaneDeck` with its crimson playhead, the worktree rows with real SHAs and the cost table that sums to `$15.36`.

**Defects**
- TOOL CALLS is hallucinated: times like `12:35:39`, dollars under `size`.
- Lanes contradict the data: `wp-07-author` (elapsed `12:05`) starts near 13:50; gate hatches sit near 14:10; marks render past the playhead; `verifier-1` links to `wp-09`.
- Values sit a column left of their header labels?; states have no glyphs.
- EXIT GATE: six packet rows, counts like `2 / 1`.
- USAGE: `38%` and `44%` bars look longer than the `61%` bar?.
- Three bars of chrome, oversized icon and wordmark, a crimson tab outline, gapped card-like panes.

```text
Edit this image. Change only what is listed. All text razor sharp.
CHROME: delete the empty top strip. One 40px title bar holds the traffic lights, a 20px icon and a 13px wordmark. Tab "Fleet": #1c212e fill, 2px #dc2626 underline, no outline. Remove the boxes around the five right-hand cells. Panes meet at 1px hairlines: square corners, no gaps.
LANES: space the header labels CTX, COST, DIFF, ELAPSED so each sits above its value. Add a glyph before each state word: amber diamond "wait", sky half disc "run", hollow ring "queue", green dot "pass". Lane 1: "claude-opus-5-6". Lane 7: "38%".
TIME LANES: draw nothing right of the red playhead; label it "14:22:07". Lanes 1 and 2: move the amber block so it ends at the playhead. Lane 4: no amber. Lane 5: empty before 14:10. Lane 7: blocks from 13:40 to 14:18 only. Lane 8: blocks after 14:21 only, with its violet connector rising to lane 2. Lane 9: connector rises to lane 7.
TOOL CALLS: replace every row with these eight (time, agent, call, target, size, took):
14:22:07  wp-04-author  gate · ferro test  tests/net_pipes/  —  wait
14:22:03  wp-04-author  edit  providers/macos/tls_ws_ffi.ferro  +4 −3  12 ms
14:22:01  wp-05-author  run · ferro check --json  providers/macos/keychain_ffi.ferro  exit 0  0.74 s
14:21:58  verifier-2  ferro-ai-studio-mcp · studio_thread_wait  wp-09-author  —  4.1 s
14:21:52  wp-06-author  run · ferro check --json  providers/linux/crypto_ffi.ferro  exit 0  0.52 s
14:21:44  wp-07-author  read  providers/macos/pty_ffi.ferro  318 ln  9 ms
14:21:20  wp-04-author  ferro-ai-studio-mcp · delegate_task  verifier-1  —  96 ms
14:21:09  wp-04-author  atlassian · getJiraIssue  PLAT-88  1.9 kB  188 ms
EXIT GATE: seven packet rows: "WP-03 gate 41 / 44"; "WP-04 gate 7 / 8"; "WP-05 run 19 / 26"; "WP-06 run 12 / 30"; "WP-07 run 3 / 22"; "WP-08 queue —"; "WP-09 verifying 18 / 18". Then "ferro-architect governance", "ferro-architect verify", "ferro check --json .", "node .rules/sync.mjs --check", "branding gate".
USAGE: each bar's fill equals its percent: 61, 38, 44.
SANDBOXES: remove the sparkline from "sbx-7f3a".
WORKTREES: "4be9f13", "b318d02".
```

**Not in the blocks:** content that is absent, not wrong (CHECKS result columns, cost-table `in` and `out`, second lines in AUTOMATIONS, SANDBOXES and RELAY). Add it in round 3. I edited no files.

### Applied Refinement Pass Winners (`mockups/v2/`)
- **`screen-01-thread-deck.png`** (`s1-final`): Applied 2px `#dc2626` underline on `Thread`, 1px hairline dividers on right title-bar cells, 6px violet `think` dots (replacing starburst), `+69 −9` checkpoint diff, `796 ln` Knowledge count, `exit 1  1.42 s` / `1.38 s` run durations, and last-8%-only hatched context ribbon.
- **`screen-02-review-deck.png`** (`s2-v2`): Applied `#f1f5f9` `#142` title color, gray `head a41c9e2` playhead label, `agents 9`, `9 / 12 hunks` exact 12-cell progress strip, Hunk 5 crimson rail with no checkmark, removed duplicate Check row 4, coral cross on failing check, scrubber timestamps `13:41..14:21`, and corrected Timeline rows.
- **`screen-03-fleet-deck.png`** (`s3-v2`): Applied borderless title-bar status cells, `#1c212e` + crimson-underlined `Fleet` tab, lane state glyphs (`◆ wait`, half-disc `run`, `○ queue`, `● pass`), all 8 real `TOOL CALLS` rows, proportional USAGE gauge fills (`61%`, `38%`, `44%`), and crisp EXIT GATE table (selected over v3 to preserve cleaner LANES & RELAY typography).

---

## Round 3 — Screens 04–10 Extension (Single-Pass Fable 5.2 Blueprints)

Following the 3 refined master decks (`01`–`03`), Claude Fable 5.2 (`--effort max`, same session `98c2a398-8bbd-4dd4-84c3-8e32fb23bb78`) authored standalone single-pass blueprints for the remaining 7 surfaces — including a full replacement of the earlier Nano Banana-only `screen-04-systems-deck.png` draft. Each blueprint was rendered **exactly once** in Nano Banana (`image-generator`) with roomier 28–40px row rhythm to eliminate sub-10px raster drift.

| # | File | Surface | Renderer / Theme | Notable Design & Verification Details |
| :-: | :--- | :--- | :--- | :--- |
| **04** | `mockups/v2/screen-04-systems-deck.png` | Systems & Evals (`⌥⌘4`) | Desktop · `ferro` | Replaces Nano Banana-only draft; adds `SERVERS`, live `WIRE TRACE`, `PROVIDERS`, 8-suite `EVAL SUITES`, `RUN HISTORY`, `PERF BUDGETS`, `plugger.lock` SHA-256 digests, `STATIC GATES`, `UI AUDIT` (`A001`–`G004`), and `VOICE & RELAY`. |
| **05** | `mockups/v2/screen-05-workflows-browser-lab.png` | Workflows, Issues & Browser Lab | Desktop · `ferro` | Combines `workflows/pr-review.toml` + live DAG run view, unified Linear/Jira issue triage (`FER-*` / `PLAT-*`), responsive `ArtifactStage` preview (`1280`/`768`/`390`), and dual iOS/Android device streams. |
| **06** | `mockups/v2/screen-06-settings-command-palette.png` | Settings: Access & Relay + Palette | Desktop · `ferro` | 24-section Settings sidebar, floating `mod+k` command palette (`relay`), 4-scope Relay configuration matrix with truthful `On · Protected` lock on E2E encryption, QR pairing, authorized devices, voice input meter, and relay status. *(Minor single-pass raster typo: scope column 1 header `Zocge-mbp` vs `forge-mbp`.)* |
| **07** | `mockups/v2/screen-07-welcome-onboarding.png` | Welcome & Onboarding | Desktop · `ferro` | Concept A2 hero mark & 4-step setup checklist, `@ferro/harness-discovery@1` driver probe table, clonefile project setup, optional phone QR pairing, paired-phone capability bounds, and environments. |
| **08** | `mockups/v2/screen-08-tui-ansi-deck.png` | TUI ANSI Deck (`--tui`) | 24-bit ANSI · `ferro` | Faithful terminal parity with Thread Deck: `F>_` header, threads/environments/fleet rail, typed turn ledger, inline diff hunk (`WsParse.Fail(WsError.TooLarge)`), gate prompt, context bar, and `ChordLegendRail`. |
| **09** | `mockups/v2/screen-09-mobile-companion.png` | Mobile Companion Sheet | iOS SwiftUI + Android Compose · `ferro` | Flat 3-phone product sheet with registration crosshairs: iOS Inbox (`2 gates / 5 run` Dynamic Island), iOS Thread (`Approve once` + live voice bar), Android Review (12-cell hunk bar, `Accept`/`Comment` only, `zsh · wp-04-impl`). *(Minor single-pass raster glyphs: `14:18:54` on Phone 1, `failad` on Phone 3 summary.)* |
| **10** | `mockups/v2/screen-10-thread-deck-ferro-light.png` | Thread Deck (`ferro-light`) | Desktop · `ferro-light` | Full daylight parity of Screen 01 (`#f8fafc` canvas, `#ffffff` surfaces, `#0f172a` ink, `#b91c1c` crimson accent) with crisp RFC 6455 byte inspector and exact terminal test output. |

### Fable Round 3 Implementation Notes (Carry Into Wave 4 `WP-*` Packets)
1. **No leaked terminal engine names in user chrome:** Phone 3 (and desktop terminal headers) intentionally omit `libghostty-vt` and display `zsh · wp-04-impl`.
2. **State-honest mobile review actions:** Phone 3 renders `Accept` and `Comment` only because hunk 6 is already in `deferred` state (matching Anti-AI-Slop state-honest control rules).
3. **Cross-screen data derivation:** Hunk 5 diff delta derives as `+4 −1` (from `@@ -156,5 +218,8 @@`) and `WP-04` gate start time derives as `14:19:54` (`14:22:07 − 02:13`).
4. **`ferro-light` AA contrast fix:** Metadata text on `#f1f5f9` fills uses `#475569` rather than `#64748b` (which drops to `4.34:1` on `#f1f5f9`, below the `4.5:1` WCAG AA floor enforced by `run_theme_tck`).

