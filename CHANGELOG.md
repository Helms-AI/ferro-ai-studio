# Changelog

All notable changes to `Helms-AI/ferro-ai-studio` are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/) and GitFlow (`main` releases, `develop` integration).

## [Unreleased]

### Changed
- Builds, tests and releases use the shared Ferro pipeline. `VERSION` is the only version to edit, and a preview shows its own version.

## [0.1.0] — 2026-12-31

### Added
- Bootstrapped Layer-3 pure-Ferro workspace (`workspace.ferro`, `VERSION`, `.github/workflows/ferro.yml` on `Helms-AI/ferro-workflows@v1.2.0` with `atomic-guard: true` and `ferro-architect 0.5.0`).
- Built complete Layer-3 `src/app/ui/` Atomic Design tree (**1 component per `.ferro` file**, zero cycles, `@ferro/theme@2` parameterized via `ferro-theme v0.2.0+`, `ferro-ui v0.5.0`, and `ferro-charts v0.5.0`):
  - `src/app/ui/core/`: `version.ferro`, `routes.ferro` (all 47 `RouteId` variants + 3 canonical redirects), `state.ferro` (`StudioState`, `StudioMsg`, `RightPanelKind`, `SettingsScope`).
  - `src/app/ui/molecules/`: 5 domain molecules (`LedgerRow`, `ApprovalQueueDock`, `HunkCard`, `HarnessSelectorStrip`, `CockpitPromptRow`).
  - `src/app/ui/organisms/`: 10 domain organisms (`TurnLedger`, `ArtifactStage`, `HunkReviewStream`, `ReviewGuideRail`, `WorktreeLaneGraph`, `AgentLaneDeck`, `ProjectHostHub`, `EvalBenchmarkMatrix` composing `@ferro/charts@1` `Sparkline` in a named slot, `ScopeSettingsMatrix`, `TuiCockpitOverlay`).
  - `src/app/ui/templates/`: 5 Studio templates (`StudioDeckTemplate`, `ModalWorkspaceTemplate`, `OnboardingTemplate`, `TuiAnsiTemplate`, `MobileCompanionTemplate`).
  - `src/app/ui/pages/`: all 47 route pages (1 `.ferro` file per page).
  - `src/app/ui/router/`: `app_router.ferro` multi-renderer dispatcher.
- Added TDD suite `tests/studio_ui_tests.ferro` covering routes, molecules, organisms, templates, all 47 pages across HTML/TUI renderers, and adversarial contrast/lock checks.
