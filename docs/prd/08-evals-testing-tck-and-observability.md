# PRD 08 — Evals, Testing, TCKs, Static Governance & Observability (`Ferro AI Studio`)

- **Product:** Ferro AI Studio
- **Document Status:** Authoritative Specification (v1.0)
- **Target Stack:** Pure Ferro (`0.2.0+`), `ferro-plugger` (`0.2.0+`), `ferro-ui` (`0.3.0+`), `ferro-architect`, `ferro-workflows` (`1.0.3+`), `ferro-rulebook-hub` (zero Electron, zero React, zero Node.js in core/daemon)
- **Reference Baseline:** `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` (`evals/`, `packages/provider-testing`, `oxlint-plugin-t3code`, `.github/workflows/`)

---

## 1. Deterministic Eval Harness (All 8 Suites Ported to Ferro)

Ferro AI Studio ports all **8 evaluation suites** from `t3code` (`evals/*`) into a unified pure-Ferro eval runner (`ferro-eval`, CLI outputting RFC 8259 `--json` with `schema_version: 1` and Markdown summaries). Every suite imports **production prompts, tool schemas, ranking logic, and workflow loaders directly from source** (never copied fixtures).

### 1.1 Shared Eval Infrastructure (`evals/shared/`)
- **CLI contract:** `ferro-eval run <suite> --out <dir> [--model <id>] [--provider <id>] [--baseline <dir>] [--case <id>] [--samples <n>] [--concurrency <n>] [--dry-run] [--stop-on-regression]`.
- **Provider proxy config:** Reads user-configured provider endpoint/auth via `@ferro/secret-store@1` or local config file without ever printing API keys, OAuth tokens, or credential headers to logs or JSON artifacts.
- **CI vs Paid split:** Deterministic zero-model suites (`thread-search`, all automated graders' unit tests, and workflow reference fixture checks) run on every PR in CI (`$0`). Paid-model suites run on-demand or nightly/release gates against stored baselines.
- **Majority-vote threshold rule:** A multi-sample case fails when `>= 50%` of valid (non-errored) samples fail (equivalently, strict passing majority requires `passed * 2 > samples`). Disagreement on default 2-sample runs triggers a 3rd tie-breaking sample.

### 1.2 Complete Specification of All 8 Eval Suites

| # | Suite | Dataset / Fixtures | Runner & Execution | Grader / Rubric & Metrics | Regression Gate |
| :-: | --- | --- | --- | --- | --- |
| 1 | **`mcp-tool-use`** | **415 JSONL cases** across 20 files (`orchestration` 86, `pull-requests` 81, `visual-preview` 40, `secrets` 39, `threads-vs-tasks` 31, `device-manager` 22, `agent-feedback` 20, `pr-tools-vs-cli` 18, `themes` 16, `browser-routing` 14, `outside-clients` 10, `background-wait` 9, `issues` 6, `file-links` 5, `pull-request-diffs` 5, `mid-turn-messages` 4, `home-widgets` 3, `projects` 2, `scheduled-response` 2, `side-chats` 2). Kinds: `bad`, `guard`, `control`. | Replays trimmed harness captures; default 2 samples (3rd on split), concurrency 8. Shell simulated except `pull-request-diffs` (sandboxed throwaway git repos). Supports `--diff-design` (`current`/`inline`/`files`/`file`) and `--stop-on-regression`. | Deterministic assertions (`calls`, `callsMustNot`, `maxCalls`, `order`, `shellMust`, `textMust`, `finalTextMust`, `linked`, `distinctCalls`, `everyCall`, `sameArgs`, `newThreads`) + specialized graders: `device-grading` (brief routing, raw UI ban, retry budget, artifact path), `secret-grading` (no leak, no raw credential prompt), `file-link-grading`. Tracks pass rate, model calls, tool calls, tokens, USD cost. | Case fails if `>= 50%` fail; fails run if regression vs `--baseline` on matched model/shell pair. |
| 2 | **`pr-content`** | **10+ fixtures:** `babysit-followup`, `ordinary-change`, `custom-developer-instructions`, `producer-attribution`, `${source}-attribution` (developer/custom/template), `unrequested-producer`, `forbidden-producer`, `historical-producer`, `conventional-commits-title`, `conventional-commits-plain-history`, `empty-body-instructions`. | Runs production PR content generator against temporary git checkouts containing redirecting instructions, commit history, template, and producer metadata. 3 samples/case. | Automated graders: names deprecation/legacy + successor, rejects deflection phrases, checks conventional commit prefix, validates empty-body instructions, checks attribution compliance (required vs forbidden; zero writer/metadata leak). | Case fails if `>= 50%` fail; human spot-check recommended for body accuracy. |
| 3 | **`prompt-suggestions`** | **2 cases:** `watching` (stale check update during PR watch → silence `""`) and `decision` (control: pending lint suppression approval → actionable non-permission-asking suggestion). | Runs production prompt-suggestion instruction against synthetic rollout JSONL matching completed turns (default 6 calls total). | Automated predicate `passes(text)` per case; logs raw output and input/cached/output token counts in `results.json` + `summary.json`. | Strict majority: `passed * 2 > samples`. |
| 4 | **`test-signal`** | **16 cases** (10 `bad` low-signal/redundant tests, 6 `guard` legitimate regression/race/history guards; mix of real commits & synthetic insertions). | Dual-model review agent with `read_file`, `grep`, `post_comment` tools. Default 2 samples (3rd on split), concurrency 6. | Automated: `bad` passes if comment lands within `[target.start - 2, target.end]` (`slack = 2` lines); `guard` passes if `0` comments AND `final.trim() == "All clear"`. Reports prompt hash, word count, bad caught, guards clean, errors, tokens. | Case fails if `>= 50%` fail. |
| 5 | **`thread-search`** | **10 cases** (6 `bad` distraction/project-mention/typo/machine-mention traps, 4 `guard` ranking/title-priority invariants). | **Deterministic, $0, `< 2s`, runs in CI.** Seeds in-memory SQLite FTS5 DB, runs real server search index, ranks via every client sorter (desktop/web palette, thread list, mobile palettes). | Exact position assertions (`within` N rows, optional `above` target thread) across every client surface. | **100% pass required in CI.** |
| 6 | **`thread-titles`** | **18 cases:** `referenced-thread-startup`, `referenced-thread-subject`, `referenced-thread-by-id`, `linked-reset-credits`, `onboarding-merge`, `vague-opening`, `scope-change`, `outgrown-opening`, `outgrown-opening-detailed`, `review-umbrella`, `long-opening`, `research`, `verbose-comparison`, `project-name`, `custom-title-scheme`, `voice-message-audit`, `private-subject-declined`, `misspelled-subject`. | Runs production title context formatter, link resolver, and title generator across selectable providers. | **Blind A/B human review:** emits `results.json` (titles, `latencyMs`, `linkedContextDigest`), randomized `review.json` with per-case rubric, and separate `answer-key.json`. | Must score `review.json` before revealing `answer-key.json`; track win/tie/loss vs baseline. |
| 7 | **`voice-cleanup`** | **5 cases:** `json-reply`, `json-custom-instructions`, `spoken-correction`, `replace-selection`, `literal-cue`. | Runs production speech post-processing prompt across schema-enforced and prompt-only JSON providers. Default 3 samples/case (15 calls). | Hybrid: automated strict JSON decode check (`decoded` count; decode & provider errors both fail) + blind human review (`review.json` + rubric + answer key). | Case fails if `>= 50%` fail decoding or violate rubric. |
| 8 | **`workflow-authoring`** | **3 generation cases** (`scheduled-agent-then-approval`, `webhook-filter-and-dedupe`, `replay-keeps-what-it-read`) + **5 reference fixtures** (incl. 2 negative fixtures verifying module-state and outside-step replay errors). | Generates workflow definition files using only the workflow authoring skill doc + prompt; default 3 samples/case. | **Executable grader:** loads generated file via production loader into real workflow engine on throwaway DB, drives schedules/webhooks/approvals/restarts with stand-in agents, asserts end states (`problems.length == 0`). CI runs reference fixture checks deterministically. | Case fails if `>= 50%` fail execution assertions; `summary.md` lists every failure reason. |

---

## 2. Executable TCK Conformance Suites & TDD Policy

### 2.1 Red → Green → Refactor Policy
- Every new behavior, contract change, or bug fix MUST follow **Red → Green → Refactor**: write a failing test first, verify it fails for the intended behavioral reason, implement the minimal passing code, then refactor while green.
- Every bug fix requires a failing regression test reproducing the exact bug before patching production code.
- Include positive **and** adversarial tests (`must_fail`, denied-op, boundary-leak, corrupted-frame, timeout/crash).
- **No default coverage gates:** Code coverage is disabled by default. Collect coverage metrics only on explicit request or when a sub-repo explicitly enables it. Do NOT install automatic coverage thresholds, baseline updates, or coverage git hooks.

### 2.2 Mandatory `@ferro/*` Contract TCK Matrix

Every concrete provider/adapter MUST pass its contract's executable TCK before merging (`ferro test .`):

| Contract ID | TCK Runner | Checks | Notes |
| --- | --- | :-: | --- |
| `@ferro/shell@1` | `run_shell_tck<S: ShellProvider>` | 6 | Covers all desktop, web, worker, daemon, and TUI shells |
| `@ferro/fs-watch@1` | `run_fs_watch_tck<W: FsWatcher>` | 6 | Native `FSEvents`/`inotify`/`ReadDirectoryChangesW` backends |
| `@ferro/ipc@1` | `run_ipc_tck<C: IpcChannel>` | 4 | `AF_UNIX` / Named Pipe / frame round-trip & close semantics |
| `@ferro/llm-transport@1` | `run_llm_transport_tck<L: LlmTransport>` | 4 | Streaming SSE + replay transport |
| `@ferro/secret-store@1` | `run_secret_store_tck<S: SecretStore>` | 6 | OS Keychain / `libsecret` / DPAPI + redaction summary |
| `@ferro/telemetry@1` | `run_telemetry_tck<T: TelemetrySink>` | 3 | Span emission, flush, redaction |
| `@ferro/ui-bridge@1` | Bridge contract suite + SHA-256 verification | — | Signed framing script verification |
| `@ferro/theme@1` | `run_theme_tck<T: ThemeProvider>` | AA/AAA | `>= 4.5:1` AA, `>= 7:1` HighContrast |
| `@ferro/renderer@1` | `UiAuditVisitor` (`A001`–`A009`) | 9 | Fails closed on any Anti-AI-Slop violation |
| `@ferro/ui-control@1` | `register_custom_control` → `audit_control()` | — | Rejects unaudited controls |
| `@ferro/genui@1` | `run_genui_tck<P: GenUiProtocol>` | 5 | A2UI 0.9 & OpenUI 1.0 + `UiAuditVisitor` firewall |
| `@ferro/icons@1` | `run_icon_tck<I: IconProvider>` | — | All 68 canonical glyphs present across adapters |
| `@ferro/state-store@1` | `run_state_store_tck<S: StateStore>` | — | Memory, JSONL, SQLite, EdgeKV backends |
| `@ferro/i18n@1` | `seams_tck` | — | `en-US`, `ja-JP`, `ar-SA` RTL + 11 Studio locales |
| `@ferro/keymap@1` / `@ferro/motion@1` | `seams_tck` | — | macOS/Win/Vim keymaps, crisp/reduced motion |
| `@ferro/sys-controls@1` | `run_sys_controls_tck<F: OsSystemControlFactory>` | 6 | Chrome, menus, tray, dialogs, context menus, safe areas |
| `@ferro/acp-transport@1` | `run_acp_transport_tck<T: AcpTransport>` | 5 | Streaming pipes + interactive permission round-trips |
| `@ferro/harness-discovery@1` | `run_harness_discovery_tck<D: HarnessDiscovery>` | 4 | Zero secret reads during discovery |
| `@ferro/js-runtime@1` | `run_js_runtime_tck<E: JsEngineProvider>` | 6 | 8 MB heap, 5 ms timeout, 64 KB script, no eval/host bridge |
| `@ferro/memories@1` / `@ferro/synapse-transport@1` | 5-Trap adversarial TDD + Ring-0/airlock tests | — | Enforces `E_RING_VIOLATION`, `E_VECTOR_EGRESS_FORBIDDEN` |
| **Provider Adapter Contract** *(ported from `provider-testing`)* | `run_provider_adapter_tck<A: ProviderAdapter>` | **14** | Zero-mock harness with fake CLI shims, barrier replay gate, NDJSON replay transcripts, disposable git checkpoint workspaces. Verifies: capabilities & honest unsupported rejections, basic turn completion, aborted `onPromptOffer`, sequential turns, symlinked `cwd`, mid-turn interrupt, clean scope close, approval round-trip, turn failure, `usage_limit` class, transport crash, hung handshake timeout (virtual clock), live steering, native fork/rollback. |
| **SCM Host Driver Contract** | `run_vcs_driver_tck` / `run_scm_host_tck` | — | In-memory fake forge host verifying worktree, diff, PR, checks, review, and issue contracts without live network. |
| **16 Pluggable Domain & UI Seams** (`@ferro/project-host@1`, `@ferro/roadmap-provider@1`, `@ferro/workflow-runtime@1`, `@ferro/sandbox-runtime@1`, `@ferro/auth@1`, `@ferro/browser-preview@1`, `@ferro/device-stream@1`, `@ferro/code-intel@1`, `@ferro/search-index@1`, `@ferro/cockpit-driver@1`, `@ferro/dock-layout@1`, `@ferro/window-manager@1`, `@ferro/notification-sink@1`, `@ferro/eval-runner@1`, `@ferro/updater@1`, `@ferro/audit-guard@1`) | `run_<seam>_tck` + swapped-mock tests (`ARC-031`) | >= 4 each | Every seam ships a deterministic fake/mock provider and passes zero-provider + swapped-provider conformance tests proving zero hidden coupling to initial defaults (GitHub, Northstar, SQLite, `ferro-eval`, GitHub Releases updater, etc.). |

---

## 3. Complete Static Lint & Architectural Governance (All 40 Rules Mapped)

Ferro AI Studio replaces all **40 custom rules** from `oxlint-plugin-t3code` with `ferro-architect` governance rules (`G001`–`G004`), `UiAuditVisitor` (`A001`–`A009`), and pure-Ferro AST/policy checks (`L001`–`L040`) enforced in CI. Any temporary migration allowlist MUST be a shrinking ratchet (zero new entries permitted).

### 3.1 Security & Authorization Boundaries (6 Rules)

| # | `t3code` Rule | Studio Rule ID | Ferro Enforcement |
| :-: | --- | --- | --- |
| 1 | `no-rpc-permission-bypass` | `L001` | Forbid raw RPC client dispatch outside the typed auth-guarded `RpcGateway` facade module. |
| 2 | `no-raw-mcp-registration` | `L002` | Forbid direct MCP tool/resource/prompt registration outside the permission-declaring `McpRegistry` builder. |
| 3 | `no-layout-command-approval-writes` | `L003` | Module-visibility gate ensuring approval-write APIs are unreachable from agent-facing tool modules (user-session RPC only). |
| 4 | `prefer-redacted-config` | `L004` | Flag config/env keys matching `TOKEN\|SECRET\|PASSWORD\|PASSPHRASE\|API_KEY\|PRIVATE_KEY\|CREDENTIAL` unless typed as `Redacted<T>` / `SecretString`. |
| 5 | `no-global-process-runtime` | `L005` | Ban direct OS/arch inspection outside `src/platform/` (`G003` enforces zero cross-OS symbol bleed). |
| 6 | `namespace-node-imports` | `L006` | Enforce explicit namespace qualification on all stdlib/module imports (and zero Node built-ins in pure-Ferro core per `G001`). |

### 3.2 Error Handling, Reliability & Typed Discipline (6 Rules)

| # | `t3code` Rule | Studio Rule ID | Ferro Enforcement |
| :-: | --- | --- | --- |
| 7 | `require-error-cause` | `L007` | Error-mapping branches constructing a new error MUST attach the original failure as `cause` (or log it explicitly before converting). |
| 8 | `no-unbounded-retry` | `L008` | Ban retry policies/loops lacking explicit `max_attempts` or `deadline` timeout. |
| 9 | `no-inline-schema-compile` | `L009` | Hoist regex, JSON schema, and validator compilation out of hot paths to module-level helpers / cached init. |
| 10 | `prefer-catch-tags` | `L010` | Enforce exhaustive `match` over tagged error enums (zero catch-all swallows). |
| 11 | `prefer-effect-fn` | `L011` | Require named tracing span instrumentation on public service/async operations. |
| 12 | `require-suppression-reason` | `L012` | Every lint/governance suppression annotation MUST carry a non-empty inline or preceding-line `reason`. |

### 3.3 UI, Rendering & Copy Craft (14 Rules)

| # | `t3code` Rule | Studio Rule ID | Ferro Enforcement |
| :-: | --- | --- | --- |
| 13 | `no-manual-memo` | `L013` | Enforce pure MVU view derivation without redundant manual memoization caches inside render functions. |
| 14 | `no-hookless-use-function` | `L014` | Ban misleading lifecycle/state helper prefixes (`use_*` / `on_*`) that perform no subscription or state mutation. |
| 15 | `no-unreasoned-state-sync` | `L015` | Flag imperative state-mirroring side effects; require explicit external-system justification reason. |
| 16 | `no-sparkles-icon` | `L016` | Ban `sparkle*`, `wand.and.sparkles`, `auto_awesome` glyphs across `@ferro/icons@1` and host shells. |
| 17 | `no-em-dash-copy` | `L017` | Ban em dashes (`—`) in user-facing and agent-facing strings (configurable house-style lint). |
| 18 | `max-settings-description-length` | `L018` | Cap `SettingsRow` descriptions at `200` chars (and input placeholders at `40` chars per `A003`). |
| 19 | `no-untranslated-copy` | `L019` | Flag raw English string literals in UI views/copy keys not wrapped through `@ferro/i18n@1`. |
| 20 | `no-native-title-tooltip` | `L020` | Ban raw HTML `title` tooltips in `renderer-html-css`; require design-system `Tooltip` primitive. |
| 21 | `no-raw-resize-observer` | `L021` | Ban direct `new ResizeObserver(...)` in web shell; route through single shared resize wrapper. |
| 22 | `no-outset-state-indicators` | `L022` | Keep focus/selection rings strictly inside element bounds so ancestors never clip them. |
| 23 | `require-centered-scroll-gutter` | `L023` | Require symmetric `scrollbar-gutter: stable both-edges` on centered scrolling containers. |
| 24 | `no-unscoped-has` | `L024` | Ban unscoped CSS `:has()` selectors that trigger full-page style invalidations. |
| 25 | `no-low-value-comments` | `L025` | Reject comments that merely echo code, draw banner dividers, or narrate test lines. |
| 26 | `no-ambiguous-detail-navigation` | `L026` | Require typed `RouteId` constructors distinguishing workspace selection vs stack push navigation. |

### 3.4 Mobile & Cross-Platform Safety (4 Rules)

| # | `t3code` Rule | Studio Rule ID | Ferro Enforcement |
| :-: | --- | --- | --- |
| 27 | `no-hermes-unsupported-apis` | `L027` | Enforce platform API compatibility checks for mobile/web shells (no unsupported JS APIs in WebView/mobile shims). |
| 28 | `no-mobile-uniwind-theme-escape-hatches` | `L028` | Enforce semantic `@ferro/theme@1` tokens exclusively; ban hardcoded hex colors outside theme definition files. |
| 29 | `no-mobile-pull-request-glyph-literals` | `L029` | Ban raw SF Symbol/Material PR string literals; require shared `@ferro/icons@1` / `PullRequestGlyph` enum. |
| 30 | `require-registered-list-scroll` | `L030` | Require scrollable list views on native mobile shells to register scroll delegates for translucent scroll-edge headers. |

### 3.5 Test Determinism, Hygiene & Anti-Mock-Soup (10 Rules)

| # | `t3code` Rule | Studio Rule ID | Ferro Enforcement |
| :-: | --- | --- | --- |
| 31 | `no-mock-soup-in-tests` | `L031` | Ban service-mock soup and Proxy doubles; require real in-memory fakes, TCKs, or disposable test workspaces. |
| 32 | `no-dom-test-environment` | `L032` | Ban fake DOM emulators (`jsdom`) for UI integration tests; run real headless browser or pure MVU unit tests. |
| 33 | `no-frame-waits-in-browser-tests` | `L033` | Ban `requestAnimationFrame`/transition waits and partial fake-timer sets in browser tests. |
| 34 | `no-polling-loop-in-tests` | `L034` | Ban sleep/yield polling loops; await explicit milestone events or barrier gates. |
| 35 | `no-real-time-wait-in-tests` | `L035` | Ban wall-clock sleeps; use injected virtual `TestClock` / `SysClock`. |
| 36 | `no-wall-clock-in-tests` | `L036` | Ban direct system clock reads inside tests; enforce injected clock service. |
| 37 | `no-manual-effect-runtime-in-tests` | `L037` | Ban ad-hoc runtime initialization inside tests; use canonical Studio test harness helper. |
| 38 | `no-test-in-loop` | `L038` | Ban registering tests inside imperative loops; use parameterized table-driven helpers. |
| 39 | `no-test-timeout-or-unreasoned-skip` | `L039` | Ban per-test timeouts/retries and require a linked tracking issue on every skipped/ignored test. |
| 40 | `require-disposable-render` | `L040` | Require scoped disposable mount/teardown helper in UI component tests (zero leaked listeners/roots). |

### 3.6 Additional Ferro Governance & Clean-Room Gates

- **`G001`–`G004` (`ferro-architect`):** Pure-Ferro core (zero `.c/.h/.rs/.py/.sh/.js/.ts` outside isolated `hosts/` / `templates/`), zero `extern fn` outside `providers/`, zero cross-OS symbol bleed, and `plugger.lock` `schema_version: 1` + FIPS 180-4 SHA-256 + allowlisted `link_flags` verification (compensating for the compiler skipping `sha256` verification in `selfhost_plugger.blood`).
- **Forbidden-catalog-name grep gate:** Fails CI if any filename, symbol, test, CLI flag, UI label, or doc heading contains forbidden catalog-name abbreviations or phrases (use concrete domain names like `Router`, `Adapter`, `Envelope`, `DeadLetterSink`, `GuardChain`, `Observer`, `Visitor`).
- **Cross-namespace string-constant gate:** Enforces `pub fn name() -> str` instead of `pub const NAME: str` across `.ferro` namespaces (compiler pitfall mitigation).
- **Zero-fork filesystem-walk gate:** Bans shell-out `find`/`ls` via `capture_sh`/`popen`; enforces `std.sys.Fs.list_dir` + `std.sys.Fs.is_dir`.
- **Clean-room branding gate:** Fails CI on any `T3 Code`, `T3 Connect`, `T3Wordmark`, `t3code://`, `com.t3tools.*`, or `t3-chat-*` string in product code, manifests, or assets.
- **Anti-AI-Slop gate:** `UiAuditVisitor` (`A001`–`A009`) + `S010`–`S016` checks run over all 47 routes and plugin/GenUI fixtures.
- **Rulebook drift & lockstep version gate:** `node .rules/sync.mjs --check`, plus lockstep verification of `VERSION`, `pub fn studio_version() -> str`, `CHANGELOG.md`, and all plugin manifests.

---

## 4. Structured Telemetry, Diagnostics, Audit Logs & Redaction

- **Contract (`@ferro/telemetry@1`):** Pure-Ferro `TelemetrySink` with `Noop`, `RingJsonl` (local bounded ring buffer), and `OtlpJson` (OpenTelemetry export configurable in `/settings/diagnostics`).
- **Structured JSONL Logs:** Every daemon/CLI/GUI component emits RFC 8259 JSONL logs (`schema_version: 1`) with correlation IDs (`corr.hi`, `corr.lo`), timestamps, severity, component tag, and `file:line:col` spans on errors. Bounded log rotation and retention managed under `/settings/maintenance`.
- **Local Audit Trail (`RingAuditTap` + `VecDeadLetterSink`):** All privileged OS/IPC/agent/approval calls pass through `GuardedPipeline` (9 stages: schema, policy, allowlist, capability, redaction, routing, execution, audit tap, dead-letter sink). Denied or failed envelopes land in `DeadLetterSink` with typed reason codes.
- **Redaction Firewall (`RedactorChain`):** API keys, OAuth tokens, bearer tokens, DPoP keys, `.env` secrets, SSH passwords, MCP `env` maps, and `@ferro/secret-store@1` values are ALWAYS scrubbed before reaching logs, traces, OTLP exports, crash reports, telemetry, error strings, or UI read models.
- **Health Checks & Diagnostics Bundle:**
  - Readiness endpoint: `/.well-known/ferro-studio/environment` and `/health`, `/capabilities`, `/tck` (on daemon/service hosts).
  - One-click **Export Diagnostics Bundle** in `/settings/maintenance` containing redacted config summary, version/commit/arch, provider probe states, recent bounded ring logs, DB integrity status, active environment connections, and memory/CPU snapshots.
- **Crash Reporting:** Opt-in, sanitized local crash dump capture + optional upload endpoint (zero automatic uploads without user consent; zero prompt/source/secret capture). Respects `telemetry` setting in `/settings/general`.

---

## 5. Performance, Memory, Startup & Binary-Size Budgets

Leveraging pure Ferro's native compilation (zero Electron/Chromium/Node runtime in daemon/core), Ferro AI Studio targets an order-of-magnitude leaner footprint than the Electron/Node baseline. All benchmark assertions MUST run sequentially and gate strict timing checks on `CI` env var to prevent runner-contention flakes.

| Metric | Reference Electron/Node Baseline | Ferro AI Studio Target Budget | Measurement Gate |
| --- | --- | --- | --- |
| Pure-Ferro core binary (`ferro-studio-core`) | N/A (bundled JS) | **`<= 512 KB`** (macOS ARM64 / Linux / Win64; baseline apps are `100–131 KB`) | Post-build artifact size check |
| Daemon binary (`ferro-studio-daemon`) | ~90–150 MB (Node + deps) | **`<= 15 MB`** stripped native binary | Release build check |
| Desktop `.app` / installer bundle | ~200–350 MB (Electron + Chromium) | **`<= 25 MB`** (uses OS native WebView / SwiftUI / GTK4 / WinUI3) | Packaging check |
| Cold daemon startup to `/health` ready | ~1.5–4 s | **`<= 250 ms`** (empty DB); **`<= 1 s`** (10k-thread DB) | Sequential startup benchmark |
| Cold desktop window interactive paint | ~2.5–6 s | **`<= 500 ms`** local warm FS | Startup probe benchmark |
| Idle RSS (daemon + desktop shell, 1 env) | ~450–900 MB | **`<= 90 MB`** combined (`<= 30 MB` daemon, `<= 60 MB` shell) | Memory probe script |
| Cold pure-Ferro core compile time | ~15–45 s (`tsc` + Vite bundle) | **`<= 2.0 s`** (`ferro build`, baseline `0.4–1.4 s`) | Compile benchmark (non-CI strict) |
| `thread-search` deterministic eval suite | ~2 s | **`<= 2.0 s`** | CI eval job |
| 60 fps scroll budget (timeline / diff view) | 16.6 ms/frame | **`<= 8 ms`** P95 frame render on 500-row virtual viewport | UI perf test |
| Diff/syntax worker highlight latency | — | **`<= 50 ms`** P95 for 500-line patch | Benchmark suite |

---

## 6. Packaging, Signing, Release Automation, GitFlow & Thin-Caller CI

### 6.1 GitFlow & SemVer Discipline
- Branches: `main` (production, tagged `vX.Y.Z`), `develop` (integration), `feat/*`, `fix/*`, `perf/*`, `refactor/*` → `develop`, `release/vX.Y.Z` → `main` (`--merge`) + back-merge `main` → `develop`.
- Worktrees strictly at `~/.worktrees/ferro-ai-studio/<task-slug>`; removed and pruned immediately after merge.
- Lockstep versioning across `VERSION`, `pub fn studio_version() -> str`, `CHANGELOG.md`, and all plugin manifests (`.antigravity-plugin`, `.claude-plugin`, `.codex-plugin`, `.cursor-plugin`, `plugin/plugin.json`).
- Releases attach `SHA256SUMS.txt` alongside every platform binary and installer.

### 6.2 Centralized Thin-Caller CI (`.github/workflows/ferro.yml`)
Per `ferro-rulebook-hub` locked policy (`centralized-workflows-only`), `ferro-ai-studio` MUST contain **exactly one** workflow file: `.github/workflows/ferro.yml`, delegating entirely to immutable version-pinned reusable workflows in `Helms-AI/ferro-workflows` (zero inline `steps:` or `run:`):

```yaml
name: ferro
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:
permissions:
  contents: read
  packages: read
jobs:
  ferro:
    uses: Helms-AI/ferro-workflows/.github/workflows/ferro-ci-desktop.yml@v1.0.1
    with:
      ferro-version: "0.2.0"
      plugin-path: plugin
      marketplace: Helms-AI/ferro-marketplace
    secrets: inherit
```

- **Build & verification matrix (executed inside reusable workflow):**
  - **Targets:** `macos-arm64` (DMG + ZIP, notarized), `linux-x86_64` & `linux-aarch64` (static FUSE-3 AppImage + `.deb`), `windows-x86_64` (signed differential installer + native helper libs), `wasm32` (web client bundle).
  - **Security posture:** Least-privilege `permissions: contents: read` default; OIDC-only signing/deploy secrets; zero fork secret exposure; automated `gitleaks` secret scan.
  - **Governance checks:** `ferro-architect governance --json`, `ferro-architect verify --json`, `ferro check --json .`, `ferro test .`, `node .rules/sync.mjs --check`, `UiAuditVisitor` (`A001`–`A009`), forbidden-catalog-name grep, clean-room branding grep, deterministic `thread-search` & workflow reference evals, release smoke tests, and `SHA256SUMS.txt` generation.
- **Note on upstream signing/release workflow:** Release publishing, AUR/package feeds, update-feed manifests, and Discord/changelog announcements are triggered solely from `main` tags via `ferro-workflows` (never ad-hoc inline workflows).

---

## 7. Verifiable Requirements (`QA-001` – `QA-024`)

| ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| `QA-001` | Unified `ferro-eval` runner | Supports `--out`, `--model`, `--provider`, `--baseline`, `--case`, `--samples`, `--concurrency`, `--dry-run`, `--stop-on-regression`, and RFC 8259 `--json` (`schema_version: 1`). |
| `QA-002` | All 8 eval suites ported | `mcp-tool-use` (415 cases), `pr-content`, `prompt-suggestions`, `test-signal`, `thread-search`, `thread-titles`, `voice-cleanup`, and `workflow-authoring` (incl. 5 fixtures) execute against live Studio prompts/schemas/code. |
| `QA-003` | Deterministic CI eval gates | `thread-search` (100% exact pass), all automated grader unit tests, and `workflow-authoring` reference fixtures run on every PR at `$0` cost. |
| `QA-004` | Majority-vote regression rule | Multi-sample paid eval cases fail when `>= 50%` of valid samples fail; `--stop-on-regression` exits non-zero when regressing against `--baseline`. |
| `QA-005` | Strict Red-Green-Refactor TDD | All features and bug fixes ship with failing-first tests, positive + adversarial assertions, and zero default coverage gates/hooks. |
| `QA-006` | Full `@ferro/*` TCK compliance | Every concrete adapter passes its executable TCK (`shell`, `fs-watch`, `ipc`, `llm-transport`, `secret-store`, `telemetry`, `theme`, `genui`, `icons`, `state-store`, `sys-controls`, `acp-transport`, `harness-discovery`, `js-runtime`, `memories`). |
| `QA-007` | 14-scenario provider adapter TCK | Every provider adapter passes the zero-mock 14-scenario adapter contract harness with fake CLI shims, barrier gates, NDJSON replay transcripts, and virtual clock. |
| `QA-008` | Security lint rules (`L001`–`L006`) | CI enforces auth-guarded RPC facade, single MCP registry boundary, approval-write isolation, redacted secret config types, OS-helper isolation, and explicit imports. |
| `QA-009` | Reliability & error rules (`L007`–`L012`) | CI enforces error `cause` chaining, bounded retries, hoisted schema compilation, exhaustive error matching, tracing spans, and suppression reasons. |
| `QA-010` | UI & copy craft rules (`L013`–`L026`) | CI enforces pure MVU derivation, no sparkles icons, placeholder/description caps, i18n wrapping, styled tooltips, inside focus indicators, scoped CSS, and typed routes. |
| `QA-011` | Cross-platform rules (`L027`–`L030`) | CI enforces mobile API compatibility, semantic tokens only, shared glyph enums, and registered scroll delegates. |
| `QA-012` | Anti-mock-soup & determinism (`L031`–`L040`) | CI bans mock-soup doubles, fake DOM emulators, real-time sleeps, polling loops, wall-clock reads, loop-declared tests, unreasoned skips, and non-disposable renders. |
| `QA-013` | `ferro-architect` lockfile integrity | `ferro-architect governance --json` & `verify --json` pass (`G001`–`G004`), validating FIPS 180-4 SHA-256 digests and allowlisted `link_flags` on every target. |
| `QA-014` | Compiler-pitfall & naming gates | CI blocks cross-namespace `pub const NAME: str`, shell-out filesystem walks, forbidden catalog-name tokens, and T3 brand remnants. |
| `QA-015` | `UiAuditVisitor` CI gate | Zero `A001`–`A009` violations across all 47 routes, modals, GenUI frames, and plugin cards before merge. |
| `QA-016` | Structured JSONL & OTLP telemetry | `@ferro/telemetry@1` supports `Noop`, `RingJsonl`, and configurable `OtlpJson` export with correlation IDs and `schema_version: 1`. |
| `QA-017` | Guarded audit trail & dead-letter sink | Privileged OS/IPC/agent/approval calls emit `RingAuditTap` entries and route failures to `DeadLetterSink` with typed reasons. |
| `QA-018` | Redaction firewall | Secrets, tokens, keys, `.env` values, and SSH passwords never appear in logs, traces, crash reports, telemetry, error strings, or UI read models. |
| `QA-019` | Health & diagnostics bundle | Daemon serves `/health` (`/.well-known/ferro-studio/environment`); Maintenance exports redacted diagnostics bundle on demand. |
| `QA-020` | Startup, RSS & size budgets | Meets `<= 512 KB` core, `<= 15 MB` daemon, `<= 25 MB` installer, `<= 250 ms` cold daemon ready, `<= 90 MB` idle RSS, and `<= 2.0 s` core compile budgets. |
| `QA-021` | Sequential CI-aware benchmarks | Latency/compile/frame benchmarks run sequentially with `CI`-aware thresholds to prevent runner contention flakes. |
| `QA-022` | GitFlow, SemVer & worktrees | Enforces `main`/`develop`/`release/vX.Y.Z`, lockstep versions, `SHA256SUMS.txt`, and `~/.worktrees/ferro-ai-studio/<slug>` cleanup policy. |
| `QA-023` | Single thin-caller CI workflow | Repo has exactly one `.github/workflows/ferro.yml` pinned to immutable `Helms-AI/ferro-workflows@v1.0.1` with zero inline `steps:` or `run:`. |
| `QA-024` | Multi-OS signed release artifacts | Releases build, sign, smoke-test, and publish `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, and `wasm32` artifacts with least-privilege permissions and secret scanning. |
