# Ferro AI Studio — Logo, Branding & Theme Guide

## 1. Visual Family Cohesion (Ferro Ecosystem)

**Ferro AI Studio** sits directly beside **FerroDisk**, **FerroCapture**, **FerroMemories**, and **FerroDesigner** in the Dock, Finder, and system tray:

- **Container:** Dark brushed gunmetal forged-steel rounded macOS squircle with a machined cool-silver beveled rim catching crisp top-left studio lighting.
- **Centerpiece:** Heavy, sculptural, faceted beveled brushed-steel uppercase **`F`** monogram matching the exact silhouette weight and industrial finish of the Ferro ecosystem.
- **Signature Signal:** Precision recessed **`#dc2626`** crimson terminal prompt chevron (`>`) and glowing horizontal cursor bar fused cleanly into the `F`'s inner spine and middle crossbar, layered over a recessed machined dark-obsidian terminal window frame.
- **Clean-Room Identity:** Canonical name **Ferro AI Studio** (`ai.ferro.studio`, URL scheme `ferro-studio://`). Zero reuse of `T3 Code`, `T3 Connect`, `T3Wordmark`, `t3code://`, or third-party logos/trade dress.

## 2. Locked App Icon & Concept Gallery

> **Locked Primary App Icon:**
> - **Concept A2 — Command Terminal** → promoted to `branding/ferro-ai-studio-icon-1024.png`, `branding/ferro-ai-studio-icon-512.png`, and `branding/AppIcon.icns` (full `16`–`1024` `@1x`/`@2x` macOS iconset).
> - **Tray Icons:** `branding/tray-idle.svg` (monochrome template) and `branding/tray-active.svg` (with `#dc2626` active chevron and pulse indicator).

| Concept | File | Motif | Assessment |
| :--- | :--- | :--- | :--- |
| **A2 — Command Terminal (Locked)** | [`branding/concepts/icon-concept-a2-command-terminal.png`](../branding/concepts/icon-concept-a2-command-terminal.png) | Concept A's faceted brushed-steel `F` and recessed `#dc2626` `>_` prompt set over a machined dark-obsidian terminal window (3 muted steel dots, hairline bezel, subtle etched line grooves) | Strongest Dock cohesion + unmistakable AI coding terminal & agent control-plane identity down to `32px` |
| **A — Command Chevron** | [`branding/concepts/icon-concept-a-command-chevron.png`](../branding/concepts/icon-concept-a-command-chevron.png) | Recessed `#dc2626` prompt chevron (`>`) and cursor bar milled into the heavy steel `F` on plain brushed gunmetal | Clean predecessor; superseded by A2's added terminal window framing |
| **B — Swarm Branch** | [`branding/concepts/icon-concept-b-swarm-branch.png`](../branding/concepts/icon-concept-b-swarm-branch.png) | Machined `#dc2626` Git worktree branching rails splitting from the `F` spine into two parallel agent endpoints | Strong branching motif; slightly close to `FerroMemories`'s node aesthetic at small sizes |
| **C — Forge Console** | [`branding/concepts/icon-concept-c-forge-console.png`](../branding/concepts/icon-concept-c-forge-console.png) | Chiseled `F` silhouette with dual crimson console bars and central forge core jewel | Tightest silhouette echo of `FerroMemories`; retired in favor of A2's sharper terminal identity |
| **D — Studio Deck** | [`branding/concepts/icon-concept-d-studio-deck.png`](../branding/concepts/icon-concept-d-studio-deck.png) | Etched split-pane grid grooves behind an upright steel `F` with a `#dc2626` active-pane beacon bar | Clean restrained workbench option |

## 3. Menu-Bar / System-Tray Glyph States

Crisp `24×24` geometric vector templates engineered for optical clarity at `16px–22px` across macOS `NSStatusItem`, Windows notification area, and Linux StatusNotifierItem:

| State | Asset | Visual Treatment |
| :--- | :--- | :--- |
| **Idle** | [`branding/tray-idle.svg`](../branding/tray-idle.svg) | Monochrome `currentColor` template (`1.75px` stroke): rounded forged frame, minimalist geometric `F`, and prompt chevron |
| **Active** | [`branding/tray-active.svg`](../branding/tray-active.svg) | `#dc2626` active command chevron plus upper-right crimson pulse ring while agent turns, workflows, or MCP calls execute |

## 4. Wordmark Lockups

- Dark surfaces: [`branding/wordmark-dark.svg`](../branding/wordmark-dark.svg) (`Ferro` in `#f1f5f9` + `AI Studio` in `#dc2626`, `IBM Plex Mono` subtitle `AGENT CONTROL PLANE`, Concept A2 emblem tile)
- Light surfaces: [`branding/wordmark-light.svg`](../branding/wordmark-light.svg) (`Ferro` in `#0f172a` + `AI Studio` in `#b91c1c`, `#64748b` subtitle, Concept A2 emblem tile)

## 5. Typography

| Role | Font Family | Usage |
| :--- | :--- | :--- |
| **Display / Brand** | `Syne` Bold (OFL) | Top-bar wordmark, `/welcome` hero heading, empty states |
| **UI Sans** | Native OS (`SF Pro` / `Inter Variable` / `Segoe UI Variable` / system sans) | Navigation rails, thread rows, forms, inspector cards, settings |
| **Technical Mono** | `IBM Plex Mono` / `SF Mono` | Contract IDs (`@ferro/shell@1`), branch slugs, diffs, PTY terminals, CLI flags, SHA-256 digests |

## 6. Official `@ferro/theme@1` Palettes

All 6 official theme providers mirror `Helms-AI/ferro-ui/src/ui/themes.ferro` and MUST pass `run_theme_tck` (`>= 4.5:1` WCAG 2.1 AA; `>= 7:1` for `high-contrast`) and `UiAuditVisitor` (`A001`–`A009`):

| Theme ID | Mode | `radius_sm` | Canvas | Surface | Elevated | Border Subtle | Border Strong | Text Primary | Text Secondary | Text Muted | Accent | Accent FG | Success | Warning | Danger |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `ferro` | Dark | `4` | `#0b0d12` | `#131720` | `#1c212e` | `#272e3f` | `#3e4860` | `#f1f5f9` | `#a1adbf` | `#7c879b` | `#dc2626` | `#ffffff` | `#34d399` | `#fbbf24` | `#f87171` |
| `ferro-light` | Light | `4` | `#f8fafc` | `#ffffff` | `#f1f5f9` | `#e2e8f0` | `#94a3b8` | `#0f172a` | `#475569` | `#64748b` | `#b91c1c` | `#ffffff` | `#15803d` | `#b45309` | `#b91c1c` |
| `obsidian` | Dark | `4` | `#0b0f17` | `#121826` | `#1b2436` | `#243047` | `#3b4c6e` | `#e6edf3` | `#9fb0c8` | `#7c8ea8` | `#38bdf8` | `#08121f` | `#34d399` | `#fbbf24` | `#f87171` |
| `paper` | Light | `4` | `#f8fafc` | `#ffffff` | `#f1f5f9` | `#e2e8f0` | `#94a3b8` | `#0f172a` | `#475569` | `#64748b` | `#1d4ed8` | `#ffffff` | `#15803d` | `#b45309` | `#b91c1c` |
| `helms` | Dark | `4` | `#090d16` | `#111827` | `#1c2538` | `#263248` | `#3f5273` | `#f1f5f9` | `#a5b4cf` | `#7b8ba6` | `#60a5fa` | `#07101f` | `#22c55e` | `#f59e0b` | `#ef4444` |
| `high-contrast` | Dark | `2` | `#000000` | `#0a0a0a` | `#161616` | `#767676` | `#ffffff` | `#ffffff` | `#e5e5e5` | `#cccccc` | `#ffd400` | `#000000` | `#4ade80` | `#fde047` | `#ff6b6b` |

## 7. Export Asset Checklist

- **Master PNG:** `branding/ferro-ai-studio-icon-1024.png` (`1024×1024` sRGB) + `branding/ferro-ai-studio-icon-512.png` (`512×512`).
- **macOS:** `branding/AppIcon.icns` (`16`–`1024` `@1x`/`@2x`) + `branding/tray-idle.svg` / `branding/tray-active.svg`.
- **Wordmarks:** `branding/wordmark-dark.svg`, `branding/wordmark-light.svg`.
- **UI Concept Mockups:** 16 branded views indexed in [`docs/MOCKUPS.md`](MOCKUPS.md) under `mockups/concepts/`.
