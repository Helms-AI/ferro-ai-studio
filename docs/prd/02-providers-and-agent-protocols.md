# PRD 02 — Providers and Agent Protocols (`@ferro/agent-provider@1`)

- **Product:** Ferro AI Studio
- **Document:** `docs/prd/02-providers-and-agent-protocols.md`
- **Status:** Specification Ready (Baseline v1.0)
- **Target Architecture:** Pure-Ferro core (`ferro 0.2.0`, zero Electron, zero React, zero Node.js runtime) compiled with `--plugger plugger.lock` under the 3-binary desktop blueprint (`ferro` compiler + pure-Ferro core binary + native OS host shell).
- **Primary Reference Inputs:**
  - `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` (all 13 provider/protocol/testing packages + 3 built-in server drivers)
  - Ferro Ecosystem contracts (`ferro-acp 0.1.0`, `ferro-harness-detection 0.1.0`, `ferro-plugger 0.2.0`)
- **Related PRDs:**
  - `01-core-architecture-and-orchestration.md` (run loop, SQLite projection store, commit batcher)
  - `05-integrations-issues-secrets-and-workflows.md` (secret resolution & redaction)
  - `08-evals-testing-tck-and-observability.md` (all 8 eval suites & provider-backed eval runner contracts)

---

## 1. Goals, Non-Goals & Architectural Principles

### 1.1 Goals
1. Define `@ferro/agent-provider@1` as a zero-vtable, monomorphized Ferro SPI supporting every coding agent harness and protocol present in the `t3code` reference architecture (**11 built-in drivers / 12 runtime matrix entries**, including OpenCode v1 & v2 and all ACP Registry specialists).
2. Reuse existing Ferro ecosystem contracts cleanly: `@ferro/acp-transport@1` (`ferro-acp`), `@ferro/harness-discovery@1` (`ferro-harness-detection`), `@ferro/secret-store@1`, and `@ferro/telemetry@1` (`ferro-plugger`), closing the exact streaming/TLS/subprocess gaps via isolated native host modules under `hosts/<os>/` or `providers/<os>/`.
3. Guarantee strict, deterministic event normalization (`raw wire frame -> StudioProviderEvent -> OrchestrationDomainEvent`) with monotonic sequence numbers, secret redaction, error classification, and a `DeadLetterSink` for malformed or unknown frames.
4. Provide an executable Ferro Technology Compatibility Kit (`run_agent_provider_tck<P: AgentProvider>`) and deterministic scripted/replay fake provider enforcing honest capability reporting and lifecycle safety.

### 1.2 Non-Goals
- Running Node.js, Electron, V8, or vendor npm SDK packages (`@anthropic-ai/claude-agent-sdk`, `@cursor/sdk`, `@microsoft/copilot-sdk`, `@muse-code/sdk`, `@opencode-ai/sdk`, `@opencode/client`). Ferro AI Studio speaks each provider's native wire protocol (stdio JSON-RPC, LF-delimited JSONL, ACP v1/v2, MSP, HTTP/1.1+SSE over OS TLS) directly from Ferro + native host transport primitives.
- Storing, logging, or exposing plaintext API keys, OAuth tokens, or environment credentials in core snapshots, event logs, or discovery results.
- Implementing eval suite datasets, graders, or prompt rubrics inside this document (owned by `08-evals-testing-tck-and-observability.md`; see Section 7).

### 1.3 Pure-Ferro Implementation Rules
- **Static dispatch only:** All provider, session, transport, and sink contracts use `trait`/`impl` with monomorphized generics (`fn run_turn<P: AgentProvider>(...)`). Zero vtables, zero dynamic casts.
- **Namespace-safe constants:** Export cross-namespace string identifiers via `pub fn name() -> str { "..." }`, never `pub const NAME: str`.
- **Zero-fork discovery:** Directory and binary checks use `std.sys.Fs.list_dir` and `std.sys.Fs.is_dir` (never shell `find`/`ls`).
- **Explicit named wire types:** Every public API boundary, event envelope, capability struct, and error variant is a named Ferro `struct` or `enum` with `schema_version: 1` JSON serialization. Zero untyped maps in public contracts.
- **Lockfile integrity:** Native OS host adapters (bidirectional pipes, TLS 1.3/HTTP streaming, Keychain/DPAPI/libsecret) live exclusively under `providers/<os>/` or `hosts/<os>/`, pinned in `plugger.lock` (`schema_version: 1`) with FIPS 180-4 SHA-256 digests verified by `ferro-architect governance --json` (`G001`–`G004`).

---

## 2. Ecosystem Contract Reuse & Gap Remediation

| Existing Contract | Source Repo | How Ferro AI Studio Reuses It | Required Additive Upgrade / Host Bridge |
| :--- | :--- | :--- | :--- |
| `@ferro/harness-discovery@1` | `ferro-harness-detection 0.1.0` | Baseline 16-harness catalog and zero-secret binary/directory probing (`RegistryFile`, `LiveSystem`, `Composite`, `Mock`). | Extend catalog metadata with `driver_kind`, `protocol_family`, and `install_source` (npm/uv/standalone/brew/mise) without reading credential files. |
| `@ferro/acp-transport@1` | `ferro-acp 0.1.0` | Shared JSON-RPC 2.0 ACP frame codec, `ACP_MAX_FRAME_BYTES` (`10 MiB`), and allowlist model (`opencode`, `claude-agent-acp`, `codex-acp`, plus registry entries). | **Critical gap closed here:** Current `StdioProcessAcpTransport` uses `/tmp/facp_in_*` + blocking `exec_sh` and rejects `PermissionRequest` fail-closed. Introduce `StreamingPipeHost` (`providers/<os>/stdio_pipe`) implementing non-blocking bidirectional `pipe`/`posix_spawn` (POSIX `kqueue`/`epoll`, Win32 ConPTY/pipes + Job Objects) for real-time token streaming and live permission round-trips. |
| `@ferro/secret-store@1` | `ferro-plugger 0.2.0` | Scoped credential storage for provider OAuth tokens, API keys, and instance bindings (`owner: "studio"` vs `"provider"`). | Wire real OS backends in `hosts/<os>/` (macOS `Security.framework`, Linux `libsecret`, Windows DPAPI / Credential Manager) replacing current in-memory `Vec<SecretEntry>`. |
| `@ferro/telemetry@1` | `ferro-plugger 0.2.0` | Trace spans for probe latency, session open, time-to-first-token, tool counts, retry budgets, and DLQ counts. | Pure-Ferro `RingJsonl` / `OtlpJson` sinks are ready for direct use. |
| `@ferro/llm-transport@1` | `ferro-plugger 0.2.0` | Used only by lightweight text-generation tasks when no provider session owns them. | Replace current `curl` shell-out (`stream: false`) with native host TLS 1.3 + `ferro/pkg/http` HTTP/1.1 SSE streaming client (`providers/<os>/tls_http`). |

---

## 3. `@ferro/agent-provider@1` SPI Specification

```ferro
pub fn agent_provider_contract_id() -> str { "@ferro/agent-provider@1" }
pub fn provider_retry_budget_ms() -> u64 { 600_000 }       // 10 minutes
pub fn default_probe_timeout_ms() -> u64 { 4_000 }
pub fn auth_probe_timeout_ms() -> u64 { 10_000 }
pub fn enrichment_refresh_timeout_ms() -> u64 { 25_000 }
pub fn failed_check_recheck_delay_ms() -> u64 { 30_000 }
pub fn viewed_idle_session_timeout_ms() -> u64 { 480_000 } // 8 minutes
```

### 3.1 Core Identity & Selection Types

```ferro
pub enum ProviderDriverKind {
    Codex,
    ClaudeAgent,
    Antigravity,
    GithubCopilot,
    Cursor,         // Display name: "Grok Build"
    Fx,
    Kiro,
    Muse,           // Display name: "Muse Code"
    OpenCode,       // Dual-generation runtime: v1 (HTTP per-cwd) or v2 (shared HTTP)
    Pi,
    AcpRegistry,    // Dynamic ACP Registry & local ACP executables
}

pub enum NativeRefStrength { Strong, Weak, None }
pub enum TerminalStatusQuality { Strong, Weak, None }
pub enum PolicyEnforcement { Native, ClientBoundary }

pub struct ProviderInstanceConfig {
    pub instance_id: str,
    pub driver_kind: ProviderDriverKind,
    pub display_name: Option<str>,
    pub accent_color: Option<str>,
    pub enabled: bool,
    pub binary_path: str,
    pub home_path: str,
    pub launch_args: Vec<str>,
    pub environment: Vec<EnvBinding>,     // Redacted secret refs resolved at spawn
    pub usage_access_allowed: bool,
    pub custom_models: Vec<CustomModelSpec>,
    pub server_url: Option<str>,          // External HTTP providers (e.g. OpenCode)
    pub auth_method_id: Option<str>,      // ACP Registry explicit auth method
    pub acp_agent_id: Option<str>,        // Registry ID or empty for local binary
}

pub struct ContinuationIdentity {
    pub driver_kind: ProviderDriverKind,
    pub continuation_key: str,            // Default: "<driver>:instance:<instance_id>"
}

pub struct ModelOptionValue {
    pub id: str,                          // e.g. "effort", "mode", "thought_level"
    pub value: str,
}

pub struct ModelSelection {
    pub instance_id: str,
    pub model: str,
    pub options: Vec<ModelOptionValue>,
}

pub enum RuntimeMode {
    ApprovalRequired,
    Auto,
    FullAccess,
}

pub enum InteractionMode {
    Default,
    Plan,
}

pub struct RuntimeWorkspaceFolder {
    pub name: str,
    pub path: str,
    pub is_git_repository: bool,
}

pub struct RuntimeWorkspace {
    pub folders: Vec<RuntimeWorkspaceFolder>,
    pub extra_roots: Vec<str>,
}

pub struct ProviderRuntimePolicy {
    pub runtime_mode: RuntimeMode,
    pub interaction_mode: InteractionMode,
    pub cwd: Option<str>,
    pub approval_policy: Option<str>,
    pub sandbox_policy: Option<SandboxPolicy>,
    pub max_runtime_mode: Option<RuntimeMode>, // Admin ceiling
    pub workspace: Option<RuntimeWorkspace>,
    pub env_digest_sha256: str,                // Process-reuse key (no secret values)
    pub env_account_key: str,                  // Label-based key (token renewal safe)
}
```

### 3.2 Capability Struct (12 Groups, Zero Ambiguity)

`ProviderCapabilities` mirrors the complete 12-group contract so orchestration, UI, and the TCK never guess provider support.

```ferro
pub struct SessionCapabilities {
    pub supports_multiple_threads_per_session: bool,
    pub supports_model_switch_in_session: bool,
    pub supports_provider_switching_via_handoff: bool,
    pub supports_runtime_mode_switch_in_session: bool,
    pub pending_requests_survive_restart: bool,
}

pub struct ThreadCapabilities {
    pub can_create_empty_thread: bool,
    pub can_read_thread_snapshot: bool,
    pub can_rollback_thread: bool,
    pub can_fork_thread: bool,
    pub can_fork_from_turn: bool,
    pub can_fork_while_source_running: bool,
    pub can_fork_from_subagent_thread: bool,
    pub exposes_native_thread_id: bool,
}

pub struct TurnCapabilities {
    pub supports_native_goals: bool,
    pub exposes_native_turn_id: bool,
    pub emits_turn_started: bool,
    pub emits_turn_completed: bool,
    pub supports_interrupt: bool,
    pub supports_native_resume: bool,
    pub supports_active_steering: bool,
    pub active_steering_interrupts_tools: bool,
    pub active_steering_accepts_attachments: bool,
    pub active_steering_during_compaction: bool,
    pub supports_steering_by_interrupt_restart: bool,
    pub supports_queued_messages: bool,
    pub terminal_status_quality: TerminalStatusQuality,
}

pub struct StreamingCapabilities {
    pub streams_assistant_text: bool,
    pub streams_reasoning: bool,
    pub streams_tool_output: bool,
    pub streams_plan_text: bool,
    pub emits_message_completed: bool,
}

pub struct ToolCapabilities {
    pub exposes_tool_item_ids: bool,
    pub emits_tool_started: bool,
    pub emits_tool_completed: bool,
    pub emits_tool_output: bool,
    pub supports_mcp_tools: bool,
    pub supports_dynamic_tool_callbacks: bool,
    pub supports_background_wait: bool,
}

pub struct ApprovalCapabilities {
    pub supports_command_approval: bool,
    pub supports_file_read_approval: bool,
    pub supports_file_change_approval: bool,
    pub supports_apply_patch_approval: bool,
    pub approvals_have_native_request_ids: bool,
    pub approval_callbacks_are_live_only: bool,
    pub approvals_can_originate_from_subagents: bool,
}

pub struct PlanningCapabilities {
    pub emits_plan_updated: bool,
    pub emits_todo_list: bool,
    pub emits_proposed_plan: bool,
    pub supports_structured_questions: bool,
    pub plan_deltas_have_item_ids: bool,
}

pub struct SubagentCapabilities {
    pub supports_subagents: bool,
    pub exposes_subagent_thread_ids: bool,
    pub emits_subagent_lifecycle: bool,
    pub can_wait_for_subagents: bool,
    pub can_close_subagents: bool,
    pub can_fork_subagent_thread: bool,
}

pub struct ContextCapabilities {
    pub accepts_system_context: bool,
    pub accepts_developer_context: bool,
    pub accepts_synthetic_user_context: bool,
    pub can_generate_summaries: bool,
    pub can_consume_handoff_summaries: bool,
    pub supports_delta_handoff: bool,
    pub supports_full_thread_handoff: bool,
    pub max_recommended_handoff_chars: Option<u32>,
}

pub struct CheckpointCapabilities {
    pub app_can_checkpoint_filesystem: bool,
    pub supports_nested_checkpoint_scopes: bool,
    pub provider_can_rollback_conversation: bool,
    pub provider_rollback_returns_snapshot: bool,
    pub provider_can_read_conversation_snapshot: bool,
}

pub struct IdentityCapabilities {
    pub native_thread_ids: NativeRefStrength,
    pub native_turn_ids: NativeRefStrength,
    pub native_item_ids: NativeRefStrength,
    pub native_request_ids: NativeRefStrength,
}

pub struct ProviderCapabilities {
    pub sessions: SessionCapabilities,
    pub threads: ThreadCapabilities,
    pub turns: TurnCapabilities,
    pub streaming: StreamingCapabilities,
    pub tools: ToolCapabilities,
    pub approvals: ApprovalCapabilities,
    pub planning: PlanningCapabilities,
    pub subagents: SubagentCapabilities,
    pub context: ContextCapabilities,
    pub checkpointing: CheckpointCapabilities,
    pub identity: IdentityCapabilities,
    pub runtime_policy_enforcement: PolicyEnforcement, // Default on legacy decode: ClientBoundary
}
```

### 3.3 Provider, Session, Auth & Usage Traits

```ferro
pub trait AgentProvider {
    fn driver_kind(self) -> ProviderDriverKind;
    fn display_name(self) -> str;
    fn supports_multiple_instances(self) -> bool;
    fn checks_version_at_handshake(self) -> bool;
    fn requires_installation_while_running(self) -> bool;
    fn capabilities(self) -> ProviderCapabilities;

    fn probe_status(mut self, cfg: ProviderInstanceConfig) -> Result<ProviderSnapshot, ProviderError>;
    fn probe_workspace(mut self, cfg: ProviderInstanceConfig, cwd: str) -> Result<WorkspaceSnapshot, ProviderError>;
    fn plan_selection_transition(self, req: SelectionTransitionRequest) -> SelectionTransitionPlan;
    fn needs_own_turn(self, text: str, provider_thread_id: str) -> bool; // Pure, zero I/O

    fn open_session(mut self, req: OpenSessionRequest) -> Result<SessionHandle, ProviderError>;
    fn ensure_thread(mut self, sess: SessionHandle, req: EnsureThreadRequest) -> Result<ProviderThreadRef, ProviderError>;
    fn resume_thread(mut self, sess: SessionHandle, req: ResumeThreadRequest) -> Result<ProviderThreadRef, ProviderError>;
    fn unload_thread(mut self, sess: SessionHandle, req: UnloadThreadRequest) -> Result<bool, ProviderError>;
    fn inject_history(mut self, sess: SessionHandle, req: HistoricalContextRequest) -> Result<bool, ProviderError>;

    fn start_turn(mut self, sess: SessionHandle, req: StartTurnRequest) -> Result<u64, ProviderError>;
    fn resume_turn(mut self, sess: SessionHandle, req: ResumeTurnRequest) -> Result<u64, ProviderError>;
    fn steer_turn(mut self, sess: SessionHandle, req: SteerTurnRequest) -> Result<bool, ProviderError>;
    fn interrupt_turn(mut self, sess: SessionHandle, req: InterruptTurnRequest) -> Result<bool, ProviderError>;
    fn compact_thread(mut self, sess: SessionHandle, req: StartTurnRequest) -> Result<bool, ProviderError>;
    fn prepare_compaction(mut self, sess: SessionHandle, req: PrepareCompactionRequest) -> Result<Option<PreparedCompaction>, ProviderError>;
    fn apply_prepared_compaction(mut self, sess: SessionHandle, req: ApplyCompactionRequest) -> Result<Option<ProviderThreadRef>, ProviderError>;
    fn discard_prepared_compaction(mut self, sess: SessionHandle, prepared: PreparedCompaction);

    fn apply_model_selection(mut self, sess: SessionHandle, thread_ref: ProviderThreadRef, sel: ModelSelection) -> Result<bool, ProviderError>;
    fn apply_thread_title(mut self, sess: SessionHandle, thread_ref: ProviderThreadRef, title: str) -> Result<bool, ProviderError>;
    fn respond_runtime_request(mut self, sess: SessionHandle, req: RuntimeRequestResponse) -> Result<bool, ProviderError>;
    fn read_thread_snapshot(mut self, sess: SessionHandle, thread_ref: ProviderThreadRef) -> Result<ThreadSnapshot, ProviderError>;
    fn rollback_thread(mut self, sess: SessionHandle, req: RollbackThreadRequest) -> Result<ThreadSnapshot, ProviderError>;
    fn fork_thread(mut self, sess: SessionHandle, req: ForkThreadRequest) -> Result<ProviderThreadRef, ProviderError>;

    fn stop_task(mut self, sess: SessionHandle, thread_ref: ProviderThreadRef, task_id: str) -> Result<bool, ProviderError>;
    fn stop_subagent(mut self, sess: SessionHandle, req: StopSubagentRequest) -> Result<Option<SubagentOutcome>, ProviderError>;
    fn await_background_tasks(mut self, sess: SessionHandle, req: AwaitBackgroundTasksRequest) -> Result<BackgroundWaitMatch, ProviderError>;
    fn read_steers(mut self, cwd: Option<str>, thread_ref: ProviderThreadRef, steers: Vec<SteerLookup>) -> Vec<str>;
    fn poll_events(mut self, sess: SessionHandle, max_events: u32) -> Result<Vec<RawProviderFrame>, ProviderError>;
    fn close_session(mut self, sess: SessionHandle);
}

pub trait ProviderAuthController {
    fn credential_binding_key(self) -> str;
    fn start_auth(mut self, req: AuthStartRequest) -> Result<ProviderAuthState, ProviderSetupError>;
    fn complete_auth(mut self, flow_id: str, callback_url: str) -> Result<ProviderAuthState, ProviderSetupError>;
    fn respond_auth(mut self, flow_id: str, response: AuthPromptResponse) -> Result<ProviderAuthState, ProviderSetupError>;
    fn cancel_auth(mut self, flow_id: str) -> Result<ProviderAuthState, ProviderSetupError>;
    fn logout(mut self) -> Result<ProviderAuthState, ProviderSetupError>;
}

pub trait ProviderUsageReader {
    fn usage_driver_kind(self) -> ProviderDriverKind;
    fn read_usage_limits(mut self, cfg: ProviderInstanceConfig, access_granted: bool) -> Result<Option<UsageLimitsReport>, ProviderError>;
    fn consume_reset_credit(mut self, credit_id: Option<str>) -> Result<ResetCreditOutcome, ProviderError>;
}

pub trait ProviderTextGenerator {
    fn supports_checkout_investigation(self) -> bool;
    fn generate_commit_message(mut self, req: CommitMessageRequest) -> Result<CommitMessageResult, TextGenError>;
    fn generate_pr_content(mut self, req: PrContentRequest) -> Result<PrContentResult, TextGenError>;
    fn generate_branch_name(mut self, req: BranchNameRequest) -> Result<BranchNameResult, TextGenError>;
    fn generate_thread_title(mut self, req: ThreadTitleRequest) -> Result<ThreadTitleResult, TextGenError>;
    fn generate_review_guide(mut self, req: ReviewGuideRequest) -> Result<ReviewGuideResult, TextGenError>;
    fn cleanup_transcription(mut self, req: TranscriptionCleanupRequest) -> Result<TranscriptionCleanupResult, TextGenError>;
}
```

### 3.4 Discovery, Health Probing, Maintenance & Version Gating
1. **Discovery Pipeline:** Calls `@ferro/harness-discovery@1` (`scan()`) first to locate installed CLIs without touching credential files or spawning processes. Background probes MUST inject `MISE_OFFLINE=1` so `mise` shims never initiate downloads during status refreshes.
2. **Probe Deadlines & Limits:**
   - Default status/version probe timeout: `4_000 ms`; auth probe timeout: `10_000 ms`; extensible **upward only** via `FERRO_STUDIO_<PROVIDER>_PROBE_TIMEOUT_MS` (capped at `2_147_483_647 ms`).
   - Hard output cap: `8 MiB` per stream (stdout/stderr); timed-out probes send `SIGTERM` and force-kill (`SIGKILL` / `TerminateProcess`) after `1_000 ms`.
   - Windows command-not-found detection recognizes exit code `9009` and localized shell patterns across English, Portuguese, Italian, French, Spanish, and German.
3. **Managed Snapshot Lifecycle:**
   - Serialized status refreshes per instance (`refresh_lock`); separate `usage_refresh_lock` for usage-only polling.
   - Transient check failure over a previously `Ready` provider defers publishing the error state and schedules a recheck in `30_000 ms` (`failed_check_recheck_delay_ms()`).
   - Preserves previously resolved `latest_version` advisory across probes while the installed version string is unchanged.
   - Explicit refresh awaits bounded enrichment up to `25_000 ms`.
   - Never overwrites newer `usage_limits` readings with older probe snapshots unless the authenticated account email or workspace ID changed.
4. **Compatibility Policy & Version Gating:**
   - Each `(driver_kind, studio_semver_range)` entry maps reported provider semver (after optional `version_pattern` capture group extraction) to `CompatibilityStatus`: `Supported`, `Graceful`, `Unsupported`, `Broken`, or `Unknown`.
   - `Broken` versions fail closed before session spawn with a curated actionable message naming the `recommended_version` or `recommended_range`.
   - When the updater is Homebrew and both current and latest cached versions are `Unsupported`/`Broken`, the advisory recommends running `brew update && <upgrade_cmd>`.
   - Adapters that negotiate version during handshake (`checks_version_at_handshake() == true`) are authoritative over cached probe versions.
5. **Lazy Initialization & Process Retirement:**
   - Provider protocol handlers are initialized lazily on first `open_session` or dynamic capability read. Failed loads are NOT cached (immediate retry on next open).
   - `before_update` stops idle processes holding binaries; `after_update` restarts long-lived services (e.g. OpenCode 2 shared server) before re-reading the version.
6. **Usage Reader Priority Order:** When aggregating duplicate usage records across drivers, preserve the first hit in deterministic order: `ClaudeAgent`, `Codex`, `Pi`, `GithubCopilot`, `OpenCode`, `Muse`, `Antigravity`, `Cursor`.

### 3.5 Typed Error Hierarchy (`ProviderError`)
Every failure across the SPI returns a named discriminated enum variant (never raw strings or leaked defects):
- `CapabilitiesError { driver, cause_code }`
- `OpenSessionError { driver, session_id, requires_sign_in: bool, cause_code }`
- `CloseSessionError { driver, session_id, cause_code }`
- `ResumeThreadError { driver, session_id, provider_thread_id, cause_code }`
- `ThreadInUseError { driver, provider_thread_id, detail }` (never fall back or fork a replacement — would split native conversation)
- `EnsureThreadError { driver, thread_id, cause_code }`
- `ReadThreadSnapshotError { driver, provider_thread_id, cause_code }`
- `RollbackThreadError { driver, provider_thread_id, checkpoint_id, cause_code }`
- `ForkThreadError { driver, provider_thread_id, cause_code }`
- `TurnStartError { driver, thread_id, provider_thread_id, run_id, refused_before_prompt: bool }`
- `ResumeUnsupportedError { driver, provider_thread_id }`
- `CompactionUnsupportedError { driver, provider_thread_id }`
- `SteerUnsupportedError { driver, provider_thread_id }`
- `SteerDeclinedError { driver, provider_thread_id, provider_turn_id }`
- `SteerError { driver, provider_thread_id, provider_turn_id, cause_code }`
- `InterruptError { driver, provider_thread_id, provider_turn_id, cause_code }`
- `InterruptTimeoutError { driver, provider_thread_id, provider_turn_id, timeout_ms }`
- `RuntimeRequestResponseError { driver, request_id, cause_code }`
- `EventStreamError { driver, session_id, detached_thread_id, raised_by_studio: bool }`
- `ProtocolError { driver, detail_code, reason: Option<ProtocolFailureReason> }` (`PreviousTurnActive`, `AttachmentUnreadable`)
- `SessionStoppedError { driver }`

### 3.6 Shared Transport Engines (Pure-Ferro + Host Pipe/TLS)

#### A. ACP Transport Engine (`ferro-acp` extended)
- Wire format: newline-delimited JSON-RPC 2.0 over bidirectional stdio pipes (`ACP_MAX_FRAME_BYTES = 10 MiB`).
- Per-kind `session/update` fast dispatch table (avoids scanning every schema variant on every streamed token delta).
- Extension shapes accepted alongside standard ACP v1/v2:
  - ACP v2 `state_update` with optional `error`, `stopReason`, `usage`, and `background` snapshot array.
  - FX `tool_call` / `tool_call_update` with `command_result` payload.
- Outgoing write acknowledgements (`OutgoingQueued`) signal strictly when a request is queued on stdout before blocking for its reply.
- Undecodable notifications route to `DeadLetterSink` without terminating the reader loop.
- Shared subprocess pool (`SharedAcpProcess`) multiplexes sessions across threads only when all safety invariants match (binary path, version, process env digest, sorted MCP endpoints).
- POSIX process tree teardown kills the full process group (`SIGTERM`, grace `1_000 ms`, then `SIGKILL`) on stop/crash.
- Optional **MCP-over-ACP Bridge**: proxies `connect` / `message` / `notification` / `disconnect` RPCs to Studio's local HTTP MCP endpoint (`MAX_CONNECTIONS = 16`, `MAX_MESSAGE_BYTES = 8 MiB`, `DISCONNECT_TIMEOUT = 5_000 ms`, injects `ferro-tool-exposure` header, aborts in-flight calls on Stop).

#### B. Codex App-Server Transport Engine
- Wire format: LF-delimited JSONL JSON-RPC over bidirectional stdio pipes to `codex app-server`.
- Limits: `MAX_INCOMING_MESSAGE_BYTES = 128 MiB`, `MAX_BUFFERED_RAW_MESSAGES = 32` (sliding queues), `MAX_CONSECUTIVE_STRAY_LINES = 100`, `EXIT_STATUS_GRACE = 250 ms` (waits after stdout EOF for exit code before classifying termination).
- Replay support: deterministic wire transcript capture/replay compatible with the TCK (Section 6).

---

## 4. Complete Per-Provider Engineering Specifications

### 4.1 Capability Matrix (All 12 Provider Entries)

| Capability | Codex | Claude | Antigravity | Copilot | Cursor (Grok Build) | FX | Kiro | Muse | OpenCode v1 | OpenCode v2 | Pi | ACP Registry |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Driver Kind** | `codex` | `claudeAgent` | `antigravity` | `githubCopilot` | `cursor` | `fx` | `kiro` | `muse` | `opencode` | `opencode` | `pi` | `acpRegistry` |
| **Policy Enforcement** | `Native` | `Native` | `ClientBoundary` | `Native` | `Native` | `ClientBoundary` | `ClientBoundary` | `Native` | `Native` | `Native` | `ClientBoundary` | `ClientBoundary` |
| Multi-thread/session | YES | NO | NO | NO | NO | NO | NO | NO | NO | YES | NO | NO |
| Model switch in session | YES | YES | YES | YES | YES | YES | YES | YES | YES | YES | YES | NO* |
| Mode switch in session | YES | NO | YES | YES | NO | NO | NO | NO | NO | YES | NO | NO |
| Read thread snapshot | YES | NO | NO | YES | YES | YES | NO | YES | YES | YES | YES | NO |
| Native rollback | YES | YES | NO** | YES | YES | NO** | NO** | NO | YES | YES | YES | NO** |
| Fork thread / from turn | YES/YES | YES/YES | NO/NO | YES/YES | NO/NO | NO/NO | YES/YES | NO/NO | YES/YES | YES/YES | YES/YES | NO/NO |
| Fork while running | YES | YES | NO | NO | NO | NO | NO | NO | NO | NO | NO | NO |
| Native turn ID | Strong | Weak | Weak | Strong | Strong | Weak | Weak | Strong | Weak | Weak | Weak | Weak |
| Native resume | YES | YES | NO | YES | YES | NO | NO | NO | YES | YES | NO | NO |
| Active steering | YES | YES | NO | YES | YES | NO | YES (text) | YES | YES | YES | YES | NO |
| Steer interrupts tools | NO | NO | N/A | YES | YES | N/A | NO | NO | NO | NO | NO | N/A |
| Steer w/ attachments | YES | YES | N/A | YES | NO | N/A | NO | YES | YES | YES | YES | N/A |
| Steer during compaction | YES | YES | N/A | NO | NO | N/A | NO | NO | NO | NO | NO | N/A |
| Interrupt-restart steer | YES | NO | YES | YES | YES | YES | YES | NO | YES | YES | NO | YES*** |
| Stream assistant / reason | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES | YES/YES |
| Stream tool output | YES | NO | YES | YES | YES | YES | YES | YES | YES | NO | YES | YES |
| Stream plan text | YES | NO | NO | YES | YES | NO | NO | NO | NO | NO | NO | NO |
| MCP tools | YES | YES | YES | YES | YES | YES | YES | YES | YES | NO | YES | NO* |
| Dynamic tool callbacks | YES | YES | NO | NO | NO | NO | NO | NO | NO | NO | NO | NO |
| Background wait | NO | YES | YES | YES | YES | NO | NO | NO | NO | YES | NO | NO |
| Approvals (Cmd/Rd/Wr/Patch) | Y/Y/Y/Y | Y/Y/Y/N | Y/Y/Y/N | Y/Y/Y/N | N/N/N/N | Y/Y/Y/N | Y/Y/Y/N | Y/Y/Y/N | Y/Y/Y/Y | Y/Y/Y/Y | Y/N/Y/N | Y/Y/Y/N |
| Structured questions | YES | YES | YES | YES | NO | YES | YES | YES | YES | YES | YES | YES |
| Subagents / thread IDs | YES/YES | YES/NO | YES/NO | YES/NO | YES/NO | YES/NO | YES/NO | YES/NO | YES/YES | YES/YES | YES/NO | NO* |
| Wait / close subagents | YES/YES | NO/NO | NO/NO | YES/YES | YES/NO | NO/NO | NO/NO | NO/NO | YES/NO | YES/NO | NO/NO | NO/NO |
| Compaction mechanism | Native RPC | Native + copy | `/compact` | Native RPC | Native RPC | `/compact` | `/compact` | Native RPC | Native + copy | Native RPC | Native RPC | `/compact` |
| System / Dev context | YES/YES | YES/YES | NO/NO | YES/NO | NO/NO | NO/NO | NO/NO | NO/NO | NO/NO | NO/NO | NO/NO | NO/NO |
| Text generation | Full | Full | Gated**** | Full | Full | None | None | Full | Full | Full | Full | Agent-dep |

Notes:
- `*` Baseline `AcpCapabilities` is conservative (`false`), upgraded dynamically when an ACP Registry specialist negotiates MCP transport, subagent events, or in-session model selection.
- `**` ACP lacks native history truncation: `can_rollback_thread = true` with `provider_can_rollback_conversation = false`. Rollback clears the native session ID and the next turn opens a fresh session seeded with retained history.
- `***` Copilot ACP overrides `supports_steering_by_interrupt_restart = false` because cancelling a Copilot prompt terminates its background subagents.
- `****` Antigravity text generation is disabled whenever user `hooks.json` or `mcp_config.json` contains active entries, preventing hooks/servers from executing before the helper denies tool calls.

### 4.2 Detailed Per-Provider Engineering Specs

#### 4.2.1 Codex (`codex`)
- **Transport:** Bidirectional stdio JSON-RPC to `codex app-server` (Section 3.6B).
- **Binary Resolution:** Standalone (`<home>/packages/standalone/...`), npm `@openai/codex`, or `mise` (`codex`). Standalone update metadata queries `https://releases.openai.com/codex/channels/latest` (`rust-vX.Y.Z`), distinct from npm `latest`.
- **Auth:** ChatGPT OAuth (local callback page + session lock + handoff), CLI auth, API key, or managed token broker (`setupMode = managed`).
- **Models & Effort:** Live server catalog merged with static manifest & user custom models; supports reasoning effort option switching live via `apply_model_selection`.
- **Streaming & Tools:** Full delta streaming (assistant, reasoning, tool output, plan text); native dynamic tool callbacks; MCP registration includes a **direct-only** endpoint carrying `ferro-direct-tools` header exposing only `studio_thread_wait` and `delegate_task`.
- **Permissions & Sandbox:** Native enforcement across all 4 approval classes (`command`, `file-read`, `file-change`, `apply-patch`), respecting managed `requirements.toml` (`approval_policy`, `sandbox_mode`) and `0.177+` `allowed_permission_profiles`. Policy rejections translate to curated messages naming the disallowed mode/profile.
- **Subagents / Lifecycle:** Exposes native subagent thread IDs; supports `wait`, `close`, and `fork` of subagent threads and forking from a running source thread. Supports native goals (`thread/goal/set`) with fixed-shape length validation.
- **Resume / Fork / Rewind / Compaction:** Native thread resume, rollback, fork, native compaction, active steering (including during compaction), and crash-safe steer receipt verification (`read_steers`).
- **Attachments / Audio:** Local file/image attachments plus native audio metadata handling.
- **Cancellation & Timeouts:** Native turn interrupt; 8-minute viewed idle keepalive (`viewed_idle_session_timeout_ms()`).
- **Quirks:** Hook-stopped turns may terminate as `completed` or `interrupted` depending on CLI version; standalone `CODEX_HOME` must resolve to the executable's owning home during self-update so shadow/account overlay homes do not corrupt installs.

#### 4.2.2 Claude Code (`claudeAgent`)
- **Transport:** Bidirectional stdio JSON/control stream matching the `claude` CLI protocol (replacing `@anthropic-ai/claude-agent-sdk 0.3.326`). Lazy process spawn on `start_turn` (NOT `open_session`).
- **Binary Resolution:** `claude` on `PATH` or custom `binary_path`; supports vendor installer script when `binary_path` is default (`""` or `"claude"`).
- **Auth:** Claude OAuth / `CLAUDE_CONFIG_DIR` isolation, in-app sign-in flow, organization ID read strictly when `usage_access_allowed == true`.
- **Models & Effort:** Dynamic catalog with settings-keyed model routes (`user`/`project`/`local` sources; custom home drops `user` source so host settings do not leak). Supports in-session model switching.
- **Streaming & Tools:** Streams assistant text and reasoning; tool outputs emit on completion (`streams_tool_output = false`). Native `ToolSearch` handles MCP tool deferral natively (no proxy header required). Supports dynamic tool callbacks, background wait, Chrome integration, and skill dispatch.
- **Permissions & Sandbox:** Native enforcement fixed for the lifetime of a query process (`supports_runtime_mode_switch_in_session = false`). Supports command, file-read, and file-change approvals (including from subagents) and structured questions.
- **Subagents / Lifecycle:** Emits subagent lifecycle events; no exposed subagent thread IDs, no wait/close/fork on subagents.
- **Resume / Fork / Rewind / Compaction:** Native resume, rollback (including auto-memory rollback), fork (including while source is running), and **prepared background compaction** (`prepare_compaction` clones the native session at the last completed item, compacts offline while the live session continues, and `apply_prepared_compaction` splices the tail when idle or discards if the source diverged).
- **Attachments / Images:** Native image and extracted document text attachments.
- **Cancellation & Timeouts:** Native interrupt; retry budget measures silence since the latest attempt (not whole window). 8-minute viewed idle keepalive; never invalidated externally because running Claude follows external login updates itself.
- **Quirks:** Process exits report `process_killed_by_signal` or `process_exited_nonzero`. Active steers wait during automatic compaction and join the same turn. `needs_own_turn` guards non-steerable commands.

#### 4.2.3 Antigravity (`antigravity`)
- **Transport:** ACP stdio via extended `ferro-acp` (`agy acp`). Supports shared process pooling (`shared_process_key`: executable path + version + process env + sorted MCP URLs) on non-Windows when `agy >= 1.6.1`, auth method is not `agent-platform`, and zero raw `command` MCP servers are present.
- **Binary Resolution:** Official standalone (`~/.local/bin/agy` on POSIX, `%LOCALAPPDATA%\agy\bin\agy.exe` on Windows) eligible for `agy update`; package-managed/wrapped/read-only binaries stay manual-only. Strips `AGY_CLI_DISABLE_AUTO_UPDATE` (case-insensitive) when running updates.
- **Auth:** Browser OAuth callback flow or `agent-platform`.
- **Models & Effort:** `configOptions` select `"model"` plus separate `category: "thought_level"` select (`agy >= 1.4`). Legacy `1.3` IDs embed effort suffix (e.g. `gemini-3.8-flash-high`); pass saved legacy IDs through cleanly and match longest listed family prefix.
- **Streaming & Tools:** Standard ACP streaming + MCP tools + background wait. Usage updates arrive at end of reply (`reply_ends_with_usage_update = true`). Supports detached request wake (`wake_on_detached_request = true`).
- **Permissions & Sandbox:** Client-boundary containment policy (Section 5.2). Mode mapping forces `yolo` and `auto_edit` back to `default` unless explicitly permitted; maps `auto` to `default` if runtime does not advertise `auto`.
- **Subagents / Lifecycle:** Emits subagent child work tracking; no subagent wait/close/fork. Post-settle continuation and deferred finalize enabled for background work.
- **Resume / Fork / Rewind / Compaction:** Session-clear rollback with history replay; compaction via advertised `/compact` command.
- **Attachments / Images:** Standard ACP content blocks + extracted text.
- **Cancellation & Timeouts:** Standard ACP cancel; `agy` holds turn starts across all sessions in a shared process for up to 10s while connecting dead HTTP MCP servers (hence MCP URL equality in `shared_process_key`).
- **Quirks:** `>= 1.5.1` required for open model access to non-allowlisted ACP clients; `>= 1.5.26` required for per-session MCP header isolation; `>= 1.5.30` expands `~` in `skills.json`; `>= 1.6.1` fixes resumed session cwd. Long inline HTML tool arguments truncate to `[Earlier output truncated]\n\n` + 8,000-char tail — matched by tail hash in the MCP render cache. Text generation refused if `hooks.json` or `mcp_config.json` is non-empty.

#### 4.2.4 GitHub Copilot (`githubCopilot`)
- **Transport:** Bidirectional stdio JSON-RPC matching Copilot CLI's RPC server (replacing `@microsoft/copilot-sdk 2.0.16`).
- **Binary Resolution:** `copilot` CLI on `PATH` or configured `binary_path`.
- **Auth:** `GITHUB_TOKEN` environment override (`can_authenticate = false`) or in-app GitHub / GitHub Enterprise Cloud OAuth flow + MCP server sign-in.
- **Models & Effort:** `listModels` merged with user-saved custom providers (`providers.config.read`) and discovered custom agents. Empty probe replies MUST retain prior models so running threads do not lose context-window metadata.
- **Streaming & Tools:** Streams assistant text, reasoning, tool output, and plan text. Supports MCP tools, SQL-backed todo lists, background wait, and `assistant.turn_retry` reason extraction.
- **Permissions & Sandbox:** Native enforcement with live in-session mode switching (`permissions.mode`), URL allow/deny lists, assisted approval instructions, `onRequest` permission handler, user input requests, and elicitation requests.
- **Subagents / Lifecycle:** Subagent lifecycle with wait & close (no exposed subagent thread IDs, no fork).
- **Resume / Fork / Rewind / Compaction:** Native resume, rollback, fork (including from turn), active steering (moves running command to background), and native compaction.
- **Attachments / Images:** Native image encoding + file attachments.
- **Cancellation & Timeouts:** Native interrupt; background tasks tracked via `tasks.list`.
- **Quirks:** Rejects stdio MCP servers in ACP mode (requires HTTP transport). Probe runs in an isolated cache directory (`copilot-status-probe`) because Copilot scans `cwd` for skills.

#### 4.2.5 Cursor / Grok Build (`cursor`, Display Name: `"Grok Build"`)
- **Transport:** Isolated worker subprocess speaking framed IPC to the Cursor Agent backend (replacing `@cursor/sdk 1.7.0`).
- **Binary Resolution / API:** Configured endpoint (default Cursor API) + worker launcher.
- **Auth:** `CURSOR_API_KEY` env override or isolated credential store (`provider-auth/<instance_id>/cursor.json`) with account reader & usage cache.
- **Models & Effort:** Dynamic SDK catalog + enabled plugins + workspace skill discovery.
- **Streaming & Tools:** Streams assistant text, reasoning, tool output, and plan text. Supports inline workspace MCP servers and background wait.
- **Permissions & Sandbox:** Native enforcement; **exposes zero interactive approval callbacks and zero structured questions**. Sandbox availability verified at runtime (`sandboxing is not supported` -> typed `CursorSandboxUnavailableError` when `cursorsandbox` is absent).
- **Subagents / Lifecycle:** Subagent lifecycle with wait support (no close, no fork, no subagent thread IDs).
- **Resume / Fork / Rewind / Compaction:** Native resume, rollback, snapshot read, active steering (text-only; moves foreground subagent to background), native compaction. No fork.
- **Attachments / Images:** Turn-start attachments; active steering rejects attachments (`active_steering_accepts_attachments = false`).
- **Cancellation & Timeouts:** Native interrupt; rate-limit errors detected via HTTP `429`, `RateLimitError`, or codes matching `^(?:resource_exhausted|rate_limited(?:_changeable)?|\w*_usage_limit|\w*_rate_limit(?:_exceeded)?)$`.
- **Quirks:** Team policy can reject inline MCP servers with `InlineMcpServersBlockedError` — extract offending server names and surface clear error without crashing the session.

#### 4.2.6 FX (`fx`)
- **Transport:** ACP stdio via extended `ferro-acp`. Always sends session meta `{ "fx": { "profileMcpServers": true } }` so user `~/.fx/mcp.json` servers load.
- **Binary Resolution:** `fx` CLI; maintenance fetches latest FX version from upstream release endpoint.
- **Auth:** CLI-managed.
- **Models & Effort:** Slug `default` (reads `fx status`) or `<backend>:<model>` (`gateway`, `google`, `codex`, `grok`, or custom endpoint ID; first `:` delimits backend). Effort select prepends `auto` when model advertises any effort levels (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; defaults to `medium` if available else `auto`).
- **Streaming & Tools:** Standard ACP streaming, thread snapshot read, MCP tools, subagent lifecycle (no wait/close).
- **Permissions & Sandbox:** Client-boundary. Mode mapping: `approval_required` -> `ask`, `auto` -> `auto` (fallback `code` for `0.0.13`), `full_access` -> `full-access` (`0.0.14+`). Any explicit approval/sandbox override forces `ask`. In `auto` mode, every prompt FX sends reaches the user (FX only asks about actions it refused itself).
- **Resume / Fork / Rewind / Compaction:** Session-clear rollback; advertised `/compact`; no fork, no active steering.
- **Cancellation & Timeouts:** `wait-for-prompt` cancel behavior (`stopReason: cancelled`).
- **Quirks:** `fx 0.0.13` reports `ask` on new/loaded sessions while enforcing its saved default until explicitly written — `with_fx_session_mode` MUST force the initial `set_config_option` write even when the reported mode already matches. Tool cancellation arrives via `command_result` (`exit_code: null, signal: null, timed_out: false, termination_indeterminate: true`) or JSON `"Cancelled"` errors (distinguished from truncated real JSON errors). Zero text generation.

#### 4.2.7 Kiro (`kiro`)
- **Transport:** ACP stdio via extended `ferro-acp`: MUST pass `["acp", "--agent-engine=v3", "--auth-method=cli"]` (default engine is unsupported v2; v3 rejects v2 flags).
- **Binary Resolution:** `kiro-cli`; manual-only maintenance (Kiro self-updates in background).
- **Auth:** CLI-managed (`--auth-method=cli` keeps tokens inside Kiro).
- **Models & Effort:** `configId: "model"`, `configId: "effortLevel"` (advertised only for effort-capable models), and agent selection exposed under `configId: "mode"` (bundled, `~/.kiro/agents`, `.kiro/agents`).
- **Streaming & Tools:** Standard ACP streaming, MCP tools, subagent lifecycle.
- **Permissions & Sandbox:** Client-boundary. `autopilot` is `"on"` ONLY for unrestricted `full_access` (no approval/sandbox overrides); otherwise `"off"` (Supervised).
- **Resume / Fork / Rewind / Compaction:** Fork from turn via `_meta.kiro.messageId` (`Kiro >= 2.27`). Text-only active steering via `_session/steer` (waits for running tool; does not interrupt). Session-clear rollback; advertised `/compact`.
- **Quirks:** Kiro's `allow_always` persists a workspace-or-wider consent rule outliving the thread; policy auto-approvals MUST only select `allow_once` and MUST escalate to the user if only `allow_always` is offered. End-of-turn `"Review changes"` cards arrive in `_meta.kiro.files`; consent cards without tool paths fall back to `_meta.kiro.consent.resource` and `toolId` (`fs_write`/`fs_read`). Zero text generation.

#### 4.2.8 Muse Code (`muse`, Display Name: `"Muse Code"`)
- **Transport:** Bidirectional stdio MSP (Muse Session Protocol) replacing `@muse-code/sdk 1.4.6`.
- **Binary Resolution:** `muse` CLI; sets `MUSE_NO_AUTO_UPDATE=1`.
- **Auth:** Login-based; strips inherited `META_API_KEY` (case-insensitive) unless explicitly supplied by instance config.
- **Models & Effort:** Dynamic `model_catalog` with in-session switching.
- **Streaming & Tools:** Native items (`MuseItem` with monotonic `revision`), streaming assistant/reasoning/tool output, todo lists, MCP tools, structured questions (`MuseUserInput`).
- **Permissions & Sandbox:** Native enforcement (`protectedWrite`, `judgeEscalated`, `availableChoices`, `currentRequirementId`). Approvals can originate from subagents (`subagentOrigin`).
- **Subagents / Lifecycle:** Subagent lifecycle events with workflow child failure reasons (`failureKind` present even when `terminal == "completed"`). No wait/close/fork.
- **Resume / Fork / Rewind / Compaction:** Thread snapshot read, active steering (no interrupt-restart), native compaction, no rollback, no fork, no native resume.
- **Usage:** Only running CLI emits `MuseTokenUsageEvent` / `MuseContextUsage` / quota resets (`resetsAtMs`); status probes cannot fetch usage limits.
- **Quirks:** On Windows, turn workspace roots MUST be converted to verbatim `\\?\` (or `\\?\UNC\`) paths via native `realpath`, while `.cmd`/`.bat` launchers execute via `cmd.exe /d`.

#### 4.2.9 OpenCode v1 (`opencode`, Generation 1.x)
- **Transport:** HTTP/1.1 + SSE over OS TLS (or loopback HTTP) to a per-directory `opencode` server (replacing `@opencode-ai/sdk ^1.3.15`).
- **Binary Resolution & Generation Probe:** `version_probe` distinguishes v1 vs v2 dynamically; hot reads use last successful probe, `open_session` awaits authoritative probe.
- **Auth:** `OPENCODE_SERVER_PASSWORD` (not forwarded to external servers unless explicitly configured).
- **Models & Effort:** Dynamic catalog per server; in-session switch.
- **Streaming & Tools:** Assistant/reasoning/tool output streaming, MCP tools, all 4 approval types (including apply-patch), structured questions.
- **Subagents / Lifecycle:** Full subagent thread IDs, lifecycle, wait, and fork.
- **Resume / Fork / Rewind / Compaction:** Full rollback, fork (from turn & subagent), native resume, active steering, interrupt-restart steering, native + prepared copy compaction.
- **Quirks:** No native turn object — correlate activity by initiating user message and settle on session idle. Startup stderr matching `SQLITE_BUSY|database is locked` classifies as `databaseLocked`. Upgrades MUST stay within `opencode-ai` (1.x) — `mise` upgrade disabled for v1 because `mise` jumps across to 2.x and converts the shared SQLite DB in place.

#### 4.2.10 OpenCode v2 (`opencode`, Generation 2.x)
- **Transport:** HTTP/1.1 + SSE to a **single shared server** serving all directories (replacing `@opencode/client`, `@opencode/protocol`, `@opencode/schema` `2.0.28`).
- **Binary Resolution:** `@opencode/cli`, curl native `~/.opencode/bin/opencode` (`upgrade --method curl`), or `mise` (`opencode`).
- **Auth:** Generates a fresh 32-byte base64url `OPENCODE_PASSWORD` in memory per owned server (strips inherited `OPENCODE_SERVER_PASSWORD`). Verifies readiness strictly via `server.info()` (`5_000 ms` timeout); rejects empty `401` or non-OpenCode-2 `2xx` HTML responses.
- **Models & Effort:** Shared catalog + live per-directory catalog watch (`workspace_models_pending` preserves prior catalog on transient scan failure).
- **Streaming & Tools:** Multi-thread per session, in-session model & mode switching, background wait, all 4 approval types, structured questions. `streams_tool_output = false`, `supports_mcp_tools = false`.
- **Subagents / Lifecycle:** Exposes subagent thread IDs, lifecycle, and wait (no close, no subagent fork).
- **Resume / Fork / Rewind / Compaction:** Native resume, rollback, fork (from turn), active steering, interrupt-restart steering, native compaction.
- **Quirks:** OpenCode `2.3.1+` enables background compaction precomputation by default; when Studio disables background compaction, inject `"compaction": { "background": false }` into `OPENCODE_CONFIG_CONTENT` without overwriting unrecognized inline JSON. Goal length rejection matches exact fixed message (`A goal objective is limited to N characters (got M).`).

#### 4.2.11 Pi (`pi`)
- **Transport:** LF-delimited JSONL RPC over bidirectional stdio pipes (MUST NOT split on Unicode `U+2028`/`U+2029` line separators).
- **Binary Resolution:** `pi` CLI; probe runs inside isolated `pi-status-probe` cache dir (Pi executes extensions' `session_start` in `cwd`).
- **Auth:** CLI / `~/.pi/agent` state.
- **Models & Effort:** Slugs `<provider>/<model_id>` MUST be matched against reported `{ provider, id }` pairs from `get_available_models` because both halves may contain `/`.
- **Streaming & Tools:** Streams assistant text, reasoning, and tool output; supports MCP tools via injected extension.
- **Permissions & Sandbox:** Client-boundary. Permission hook retains one immutable lifetime policy — **restart session on runtime mode change** (`supports_runtime_mode_switch_in_session = false`). Supports command and file-change approvals (no file-read/apply-patch).
- **Subagents / Lifecycle:** Emits subagent lifecycle; no exposed IDs, wait, close, or fork.
- **Resume / Fork / Rewind / Compaction:** Native rollback, fork (from turn), snapshot read, active steering (no interrupt-restart), native compaction. No native resume.
- **MCP Injection:** Injects Studio-owned extension file via `FERRO_PI_MCP_EXTENSION_PATH`, `FERRO_MCP_URL`, `FERRO_MCP_BEARER`, `FERRO_MCP_BROWSER_TOOLS`, and `FERRO_PI_RUNTIME_MODE`. Reserves CLI flags `--continue`, `-c`, `--export`, `--fork`, `--help`, `-h`, `--list-models`, `--mode`, `--no-session`, `--print`, `-p`, `--resume`, `-r`, `--session`, `--session-id`, `--version`, `-v`, and positional `--`. Splits `--opt=val` for built-in flags because Pi treats `=` form as extension flags.
- **Quirks:** Maximum frame buffer `MAX_PI_RECORD_CHARS = 2 * MAX_TOOL_OUTPUT_IMAGES * MAX_TOOL_OUTPUT_IMAGE_BASE64_LENGTH + 8 MiB` (oversized records drop cleanly with 256-char diagnostic head rather than OOMing).

#### 4.2.12 ACP Registry & Specialist Agents (`acpRegistry`)
- **Transport:** Extended `ferro-acp` stdio spawning registry-distributed (`npm`, `uv`, binary) or user-configured local ACP executables.
- **Registry Index:** Fetches `https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json` (`MAX_REGISTRY_BYTES = 1 MiB`, `30_000 ms` timeout, `5 min` search cache). Exposes session management (`list_sessions`, `logout`, `delete_session`, `list_providers`, `set_provider`, `disable_provider`).
- **Runtime Coordinator:** Serializes foreground startups per agent key, publishes normalized live commands/skills/config options, deduplicates catalog updates via catalog key, handles browser URL auth elicitations (`on_url_elicitation`).
- **Specialist Overrides (every built-in ACP Registry adapter preserved):**
  1. **Claude ACP (`claude-acp` / `claude-agent-acp`):** Sets `CLAUDE_AGENT_ACP_EXPERIMENTAL_V2=1`; native tool deferral (no proxy header); extracts Claude subagent updates & provisional subagent tools; reads prompt failures on `state_update: idle`.
  2. **GitHub Copilot CLI ACP (`github-copilot-cli` / `copilot`):** Uses HTTP MCP transport (1.0.105 rejects stdio); uses `defer_mcp_tools: dynamic` (`tools/list_changed`); sets `always_set_model = true` (works around `session/new` reporting built-in default); maps `agentId`-only subagent deltas (`1.0.114+`); disables interrupt-restart steering (cancelling prompt kills background agents); restarts runtime on lost-session error; propagates unset reasoning defaults from live config.
  3. **Devin ACP (`devin`):** Enables client terminals with `shell_commands = true`; sends meta `cognition.ai/subagentSupport` and `cognition.ai/messageGrouping`; normalizes session updates, tool calls, subagents, answerable permission options, and skill mentions.
  4. **Factory Droid ACP (`factory-droid` / `droid`):** Custom elicitation form extractor (`extract_droid_elicitation_form`); proxy MCP deferral.
  5. **Kimi Code ACP (`kimi-code` / `kimi`):** `kimi_prompt_outcome_watch` inspects `KIMI_CODE_HOME` to catch silent turn failures after `prompt` returns; proxy MCP deferral.
  6. **Mistral Vibe ACP (`mistral-vibe` / `vibe`):** Registers `_session/retrying` extension notification (emits typed retry events) and classifies `-31001` as `usage_limit`.
  7. **OMP ACP (`omp`):** Custom elicitation form extractor (`extract_omp_elicitation_form`).
  8. **OpenCode ACP (`opencode` / `opencode-v2`):** Custom elicitation form extractor (`extract_opencode_elicitation_form`).
  9. **Hermes Agent (`hermes-agent`):** Identified dynamically by `initializeResult.agentInfo.name == "hermes-agent"`; enables post-settle continuation & deferred finalize debounce for background processes.
  10. **Local Antigravity CLI (`agy` / `antigravity`):** Enables `wake_on_detached_request`, `reply_ends_with_usage_update`, post-settle continuation, and deferred finalize.
- **Standard ACP Error Handling:** `-32000` -> sign-in required (hides agent text); `-32003` -> `usage_limit` with validated ISO-8601 `resetsAt` (offset required, real calendar date verified); `-32602`/`-32603` MCP init/unsupported refusals -> curated non-leaking messages.

---

## 5. Canonical Event Normalization Pipeline

```text
[Provider Raw Wire Frame (stdio JSON-RPC / JSONL / MSP / HTTP SSE)]
    │
    ▼  (1) Framing, Size Bounds & UTF-8 Validation
    │      - Malformed JSON / oversized / undecodable frame ──► DeadLetterSink (non-fatal!)
    ▼  (2) Adapter-Local Normalization & Text Delta Coalescing
    │      - Per-(turn_id, item_id) coalescer flushes deltas on interval or boundary
    │      - Assigns monotonic per-session `seq: u64`
    ▼  (3) StudioProviderEvent (canonical envelope + redaction)
    │      - Ephemeral path (NOT persisted): BackgroundWorkUpdated, BackgroundWorkLost,
    │        CommandOutputDelta, PromptSuggestionUpdated
    ▼  (4) Markdown-Aware Streaming Gate + Commit Batcher
    │      - Incremental fence/heading/list scanner holds incomplete boundaries
    │      - Batch limits: MAX_EVENTS=64, MAX_BYTES=1 MiB, MAX_QUEUED=256,
    │        MAX_HOLD=100 ms, STARVATION=30 s
    │      - Priority tiers: waiting command (-1) > viewed thread (0) > main (1) > subagent (2)
    │      - Coalesces superseding full-state snapshots if no new entity interleaved
    │      - TurnTerminal & ProviderTurnUpdated bypass batching immediately
    ▼  (5) Orchestration Event Ingestor -> OrchestrationDomainEvent
    │      - Deduplicates unchanged nodes & repeated ended root turns
    │      - Caps tool item payloads, bounds file changes, strips unserved image bytes
    │      - Dismisses open native requests except `retained_runtime_request_ids`
    │      - Promotes process OOM kills to `code: "oom_kill"`
    │      - Resolves fallback quota `reset_at` from reset-tracker when CLI omits it
    ▼  (6) SQLite Projection Commit (WAL) + Live Client Stream Fan-Out
```

### 5.1 Canonical `StudioProviderEvent` Variants (17 Variants)
1. `AppThreadCreated` (subagent child thread; `create_only` guard)
2. `ProviderSessionUpdated`
3. `ProviderThreadUpdated` (`pending_background_work`, `session_scoped`, `retained_native_turn_ids`)
4. `ThreadModelSelectionUpdated` (CAS guard: applies only when current value equals `from`)
5. `ProviderTurnUpdated` (`retained_runtime_request_ids`)
6. `NodeUpdated`
7. `SubagentUpdated` (`session_scoped`)
8. `MessageUpdated`
9. `TurnItemUpdated` (`rate_limited`, `retry_model`, `session_scoped`)
10. `SteerUpdated` (`Pending` | `Completed` | `Cancelled`, `at_prompt_start`) — unread delegated results & launch notices stay `Pending` for requeue
11. `BackgroundWorkUpdated` (ephemeral)
12. `BackgroundWorkLost` (ephemeral)
13. `CommandOutputDelta` (ephemeral; supports `replace` and recovery snapshot closure)
14. `PromptSuggestionUpdated` (ephemeral; empty string withdraws)
15. `RuntimeRequestUpdated`
16. `PlanUpdated` (computes step durations for `todo_list` diffs)
17. `TurnTerminal` (either `Completed | Interrupted | Cancelled` with `failure: None`, or `Failed` with `ProviderFailure`, `rate_limited`, `model_cooldown`, `retry`; both carry `thread_disposition: Reusable | Broken`, `prompt_dropped`, `child_turns_continue`, `retained_runtime_request_ids`)

### 5.2 Error Classification & Secret Redaction
- `ProviderFailureClass`: `UsageLimit`, `ProviderError`, `TransportError`, `AuthRequired`, `Unknown`.
- Cause-chain walker traverses at most **16 levels** and extracts **only curated domain messages** (never raw stderr or arbitrary stack traces).
- Redaction pipeline masks:
  - URLs: strips `username`, `password`, `search`, `hash` (malformed URLs -> `[REDACTED_URL]`).
  - `Bearer <tok>` / `Basic <tok>` -> `$1 [REDACTED]`.
  - JSON/KV keys matching `(access_token|api_key|authorization|credential|password|secret|token)` -> `[REDACTED]`.
  - `sk-[A-Za-z0-9_-]{16,}` -> `[REDACTED]`.
  - Strips ASCII control characters (`<= 0x08`, `0x0B–0x0C`, `0x0E–0x1F`, `0x7F`).
  - Hard caps: `MAX_FAILURE_MESSAGE_LEN = 4_096` graphemes, `MAX_FAILURE_CODE_LEN = 128`.
- HTTP `413` / `Payload Too Large` always marks `retryable = false` with `/clear` or new-thread guidance.
- `EPERM` / `Operation not permitted` emits macOS privacy folder guidance.
- Process exits report structured signal/exit code only (`process_killed_by_signal`, `process_exited_nonzero`, `process_exited`).

### 5.3 `DeadLetterSink` for Malformed / Unknown Frames
- Every transport frame that fails JSON parsing, exceeds frame byte caps, violates schema decoding, or carries an unknown mandatory discriminator is pushed to `DeadLetterSink` with `{ driver, session_id, seq, reason_code, truncated_head_256, ts_ns }` **after secret redaction**.
- Malformed notification frames increment telemetry counters and MUST NOT tear down an otherwise healthy session stream.

---

## 6. Tool Execution, Approvals, Sandbox & Mid-Thread Switching

### 6.1 Approval & User-Input Flows
1. Provider emits `RuntimeRequestUpdated` (`CommandApproval`, `FileReadApproval`, `FileChangeApproval`, `ApplyPatchApproval`, `StructuredQuestion`, `McpApproval`, `ElicitationForm`).
2. Each request includes `request_id`, `kind`, `subject`, `options` (`Accept`, `AcceptForSession`, `Decline`, `Cancel`), and optional `subagent_origin`.
3. Interactive decisions:
   - `Accept` (one-time allow — always preferred for automated policy approvals).
   - `AcceptForSession` (`always allow` — NEVER auto-selected for Kiro or any provider whose persistent grant outlives the thread).
   - `Decline` (with optional user feedback string passed back to the agent).
   - `Cancel` (cancels request without approving).
4. **Native MCP Approval Correlation:** When Studio's own MCP tool raises an approval prompt, the MCP session cache tracks up to `8` open requests per thread (`record` / `find` / `answer` / `forget` / `take`). When the adapter displays Studio's request directly, the user's answer in the app overrides any client-level reply. First answer wins.
5. **Turn-End Cleanup:** Ending a provider turn automatically dismisses unresolved native requests except those explicitly listed in `retained_runtime_request_ids`.

### 6.2 Sandbox & Client-Boundary Containment Policy
- **Native Enforcement Providers (`Codex`, `ClaudeAgent`, `GithubCopilot`, `Cursor`, `Muse`, `OpenCode`):** Enforce `runtime_mode`, `approval_policy`, and `sandbox_policy` natively inside the agent runtime. Studio also passes `max_runtime_mode` when an admin ceiling applies so native pickers cannot exceed it.
- **Client-Boundary Enforcement Providers (`Antigravity`, `Fx`, `Kiro`, `Pi`, `AcpRegistry`):** Enforce policy inside Studio's permission handler before replying to the agent:
  - Read kinds (`read`, `search`, `think`) are auto-allowed unless the sandbox policy is unrecognized (fail-closed `Deny`).
  - Mutating kinds inspect **all** changed paths from `locations`, `content[].diff` (`add`, `delete`, `modify`, `copy`, `move`), and `rawInput.{path, filePath, file_path}` (max `256` paths).
  - Canonicalizes existing parent directories via native `realpath` + `lstat` (resolving symlinks before `..` to defeat traversal).
  - Rejects blank paths, NUL bytes, leading `~`, URL schemes, drive prefixes, and backslashes on POSIX as `Unknown`.
  - Any `Unknown` change or path outside `{ cwd, sandbox_policy.writable_roots, workspace.extra_roots }` escalates to `Ask`.

### 6.3 MCP Injection, Deferral & Caching
- **Exposure Header (`ferro-tool-exposure`):**
  - `deferred`: core set + `tool_search` (for clients honoring `notifications/tools/list_changed`, e.g. Copilot ACP).
  - `deferred-proxy`: fixed core set + `tool_search` (with schemas) + `tool_call` (for clients freezing toolbox per turn, e.g. most ACP agents).
  - Native deferral: Claude Code (`ToolSearch`).
  - Direct-only header (`ferro-direct-tools`): Codex secondary registration exposing only `studio_thread_wait` and `delegate_task`.
- **Lazy Command MCP Relay:** `with_commands_on_first_use` rewrites stdio command MCP servers behind local Studio HTTP endpoints that spawn lazily on first tool invocation (isolates shared `agy acp` processes and fixes Windows quoted executable paths).
- **Per-Thread Render & Result Cache:** Bounded at `64` HTML renders (with 8,000-char tail hash for Antigravity truncation recovery) and `64` tool results / `32 MiB` per thread (evicts all sibling entries sharing `(tool_name, input_hash)` together to prevent misattribution).

### 6.4 Mid-Thread Model & Provider Switching Semantics
- `plan_selection_transition(req)` returns one of:
  - `ApplyOnNextTurn` (default for native SDK/HTTP/multi-model providers; live push via `apply_model_selection` where supported).
  - `RestartSession` (when runtime mode or env digest changed on a provider with `supports_runtime_mode_switch_in_session == false`, e.g. `ClaudeAgent`, `Pi`, `Muse`).
  - `CreateWithHandoff` (cross-provider switch or incompatible continuation identity).
  - `Reject { reason }` (e.g. ACP session without `supports_model_switch_in_session`).
- **Handoff Execution & Guards:**
  - Checks target has zero active background work (`ContextHandoffBackgroundWorkError`) and fits remaining context budget (`ContextHandoffBudgetError`).
  - Selects `supports_delta_handoff` when source/target share history origin, else `supports_full_thread_handoff`.
  - Records `inline_context_length` so UI distinguishes injected handoff context from user prose.
  - Emits a non-blocking **capability downgrade notice** whenever switching to a target that drops an active capability (e.g. `approvals`, `supports_subagents`, `can_fork_thread`, `supports_mcp_tools`, `streams_tool_output`, or `Native -> ClientBoundary` enforcement).
  - Agent-initiated model/option changes (e.g. refusal fallback or exiting plan mode) use `ThreadModelSelectionUpdated` with compare-and-swap on `from` so newer user picks always win.

---

## 7. Provider-Testing Port & Eval Integration

### 7.1 Executable Ferro TCK (`run_agent_provider_tck<P: AgentProvider>`)
Ported directly from `packages/provider-testing` (`TestProviderHost`, `adapterHarness`, `adapterContract`, `fakeCli`, `replayGate`, `replayTranscript`, `replayWorkspace`) into pure Ferro package `ferro-provider-testing`:

```ferro
pub struct ProviderTckReport {
    pub driver_kind: ProviderDriverKind,
    pub passed: u32,
    pub failed: u32,
    pub skipped: u32,
    pub checks: Vec<ProviderTckCheckResult>,
}

pub fn run_agent_provider_tck<P: AgentProvider, F: FakeProviderScript>(
    mut provider: P,
    mut script: F,
    opts: TckOptions,
) -> ProviderTckReport
```

**Mandatory 14 TCK Scenarios (run against every built-in driver):**
1. **Capabilities & honest rejections:** `driver_kind` matches across adapter/session/thread; unsupported `rollback_thread`, `fork_thread`, and `steer_turn` fail with typed `ProviderError` (`SteerUnsupportedError` for steering).
2. **Basic single turn:** Emits canonical events (`ProviderTurnUpdated`, `TurnItemUpdated`/`MessageUpdated`, `TurnTerminal { status: Completed, thread_disposition: Reusable }`) and invokes `on_prompt_offer` once.
3. **Offer refusal safety:** When `on_prompt_offer` fails, zero prompt bytes reach the provider.
4. **Multi-turn identity:** Two sequential turns on one thread produce distinct turn identities and maintain monotonic `seq`.
5. **Symlinked workspace `cwd`:** Turn succeeds against a symlinked directory with canonical path containment intact.
6. **Active turn interrupt:** `interrupt_turn` settles cleanly without hanging or leaking child processes.
7. **Session close mid-turn:** Closing session scope while a turn is active terminates cleanly and releases all pipes/handles.
8. **Runtime request round-trip:** Approval/input request arrives -> response dispatched -> provider verifies exact decision receipt -> turn completes.
9. **Turn failure:** Provider error produces `TurnTerminal { status: Failed, failure: Some(_) }` with redacted message.
10. **Usage-limit classification:** Quota/429 failure classifies as `failure.class == UsageLimit` with optional ISO-8601 `reset_at`.
11. **Transport crash mid-turn:** Forced pipe EOF/crash settles cleanly without hang or orphaned subprocess.
12. **Hung handshake timeout:** Hanging `open_session`/`ensure_thread` fails with `OpenSessionError` under virtual clock advance (skipped only by lazy-open providers like `ClaudeAgent`).
13. **Live steering:** When `supports_active_steering == true`, delivers steer into running turn and emits `SteerUpdated`.
14. **Fork & rollback:** When `can_fork_thread` / `can_rollback_thread == true`, fork creates isolated child thread and rollback succeeds with clean follow-up turn.

**Additional TCK Invariants & Test Utilities:**
- **Malformed frame resilience:** Injecting corrupt JSON, invalid UTF-8, and oversized frames routes them to `DeadLetterSink` without breaking subsequent valid turn completion.
- **Scripted Fake Provider & Replay Transcripts:** NDJSON transcript format (`transcript_start` header on line 1, `<workspace>` placeholder substitution in `expect_outbound` frames), deterministic `ReplayGate` barriers (`before_emit`, `wait_for_reached`, `release`, `release_all`, `finish_armed`), cross-platform fake CLI shim writer (POSIX shell + Windows `.cmd` with JSON env sidecar), and disposable git checkpoint workspaces (`maintenance.auto=false`, `gc.auto=0`).

### 7.2 Eval Suites Cross-Reference
All **8 evaluation suites** (`mcp-tool-use` [415 cases], `pr-content`, `prompt-suggestions`, `test-signal` [16 cases], `thread-search` [10 cases, CI/no-model], `thread-titles` [18 cases], `voice-cleanup` [5 cases], `workflow-authoring` [3 cases]) and their datasets, runners, proxy config, graders, rubrics, and thresholds are specified in **`docs/prd/08-evals-testing-tck-and-observability.md`**.
- **Provider contract link:** Provider-backed eval runners invoke `ProviderTextGenerator` (`pr-content`, `thread-titles`, `voice-cleanup`), `PromptSuggestion` sampling (`prompt-suggestions`), or real MCP/instruction builders over mocked harnesses (`mcp-tool-use`) — never duplicated prompt copies.

---

## 8. Requirements & Verifiable Acceptance Criteria

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| **PRV-001** | Define `@ferro/agent-provider@1` using zero-vtable `trait`/`impl` and monomorphized generics with all 12 capability groups. | `ferro check --json .` passes with zero vtables/untyped public maps; `ProviderCapabilities` JSON round-trips all 12 groups cleanly, defaulting missing `runtime_policy_enforcement` to `ClientBoundary`. |
| **PRV-002** | Reuse `@ferro/harness-discovery@1` for zero-secret binary/directory probing and enforce `MISE_OFFLINE=1` + probe timeouts (`4s` status, `10s` auth, `8 MiB` stream cap, `1s` force kill). | Unit tests prove no credential files are opened during `scan()`, `MISE_OFFLINE=1` is present in probe env, upward-only env timeout override works, and hanging probes terminate within `timeout + 1.5s`. |
| **PRV-003** | Implement non-blocking bidirectional streaming stdio pipe transport (`providers/<os>/stdio_pipe`) closing `ferro-acp`'s batch/non-streaming gap. | Token deltas emit incrementally before subprocess exit; `PermissionRequest` round-trips live without blocking reader; process tree exits cleanly on interrupt/close on macOS, Linux, and Windows. |
| **PRV-004** | Enforce `plugger.lock` (`schema_version: 1`) SHA-256 verification and OS symbol isolation for all host transports (`stdio_pipe`, `tls_http`, `secret_store`). | `ferro-architect governance --json` and `verify --json` exit `0` (`G001`–`G004` clean); tampering with a provider source byte fails verification. |
| **PRV-005** | Implement managed snapshot lifecycle with serialized refreshes, `30s` recheck on transient failure over `Ready`, `25s` enrichment deadline, and `usage_limits` account-switch isolation. | Tests verify transient errors do not flip `Ready -> Error` immediately, stale probes never overwrite newer usage windows, and account email/workspace changes reset usage limits. |
| **PRV-006** | Enforce compatibility policy semver gating (`Supported`/`Graceful`/`Unsupported`/`Broken`/`Unknown`) failing closed on `Broken` versions. | Starting a session on a `Broken` version returns a curated error naming `recommended_version`/`recommended_range` before spawning the CLI; Homebrew stale-metadata advice appends when applicable. |
| **PRV-007** | Implement all **11 built-in drivers** (`Codex`, `ClaudeAgent`, `Antigravity`, `GithubCopilot`, `Cursor` ["Grok Build"], `Fx`, `Kiro`, `Muse`, `OpenCode` [v1 + v2], `Pi`, `AcpRegistry`) matching the Section 4.1 capability matrix. | Every driver compiles in pure Ferro (plus isolated host transports), registers in `BUILT_IN_DRIVERS`, and passes `run_agent_provider_tck`. |
| **PRV-008** | Preserve Codex app-server transport limits (`128 MiB` max line, `32` sliding queue, `100` max stray lines, `250 ms` EOF exit grace) and managed requirement error translation. | Replay tests pass oversized/stray-line bounds, EOF exit-code resolution, standalone `CODEX_HOME` update resolution, and `requirements.toml` / `allowed_permission_profiles` rejection messages. |
| **PRV-009** | Preserve Claude lazy query start, route-keyed model catalog, and prepared background compaction (`prepare`/`apply`/`discard`). | Session open spawns zero subprocess until `start_turn`; background compaction compacts a copy without halting live turn and discards cleanly if source diverges. |
| **PRV-010** | Preserve Antigravity version gates (`>=1.5.1`, `>=1.5.26`, `>=1.5.30`, `>=1.6.1`), shared-process keying, HTML truncation tail match, and text-generation safety gate. | Shared process merges only when exe/version/env/sorted MCP URLs match on non-Windows non-`agent-platform` without command MCPs; non-empty `hooks.json`/`mcp_config.json` disables text generation. |
| **PRV-011** | Preserve OpenCode v1/v2 generation probe, DB-lock classification, v1 upgrade pinning, v2 in-memory `OPENCODE_PASSWORD`, and `compaction.background: false` opt-out. | Probe routes v1/v2 accurately; `SQLITE_BUSY` classifies as `databaseLocked`; v1 refuses `mise` cross-major upgrade; v2 rejects invalid `2xx` HTML responses on `server.info()`. |
| **PRV-012** | Preserve Kiro v3 launch flags, `allow_once`-only auto-approval guard, FX forced initial mode write & indeterminate cancel detection, and Pi LF-only framing + reserved CLI flags. | Kiro rejects `allow_always`-only auto-approval (escalates to user); FX writes initial mode even when matching reported default; Pi keeps `U+2028`/`U+2029` intact inside JSONL frames and rejects `--fork`/`--mode`/`--session` overrides. |
| **PRV-013** | Support all 10 ACP Registry specialist customizations (`claude-acp`, `github-copilot-cli`, `devin`, `factory-droid`, `kimi-code`, `mistral-vibe`, `omp`, `opencode`, `hermes-agent`, local `agy`) + `1 MiB` registry index fetch. | Per-agent contract tests pass specialist meta, subagent routing, elicitation forms, silent-failure watch (`kimi`), `-31001` rate-limit (`mistral-vibe`), and HTTP MCP fallback (`copilot`). |
| **PRV-014** | Implement the 6-stage canonical event normalization pipeline (17 `StudioProviderEvent` variants, `MAX_EVENTS=64`, `MAX_BYTES=1 MiB`, `MAX_QUEUED=256`, `MAX_HOLD=100 ms`, `STARVATION=30 s`, priority tiers `-1..2`). | Integration tests verify monotonic `seq`, snapshot coalescing without dropping interleavings, terminal bypass, ephemeral exclusion from persistence, and subagent starvation promotion at `30s`. |
| **PRV-015** | Enforce error redaction (`4_096` grapheme cap, depth-16 cause walk, URL/token/`sk-*` masking) and non-fatal `DeadLetterSink` routing for malformed/unknown frames. | Adversarial tests inject API keys, Bearer headers, signed URLs, corrupt JSON, and unknown enum tags; zero secrets appear in emitted failures or DLQ entries, and subsequent valid frames deliver normally. |
| **PRV-016** | Implement client-boundary symlink-aware containment policy (`max 256 paths`, native `realpath` + `lstat`, fail-closed on uncheckable paths) for all non-native providers. | Adversarial tests with symlink escape, `..` traversal, `~`, URL scheme, NUL byte, POSIX backslash, and `>256` paths all resolve to `Ask` (never auto-`Allow`). |
| **PRV-017** | Implement MCP exposure modes (`deferred`, `deferred-proxy`, direct-only `ferro-direct-tools`), lazy command MCP relay, and bounded render/result caches (`64` entries / `32 MiB`). | Tests confirm header propagation, lazy spawn on first call, sibling eviction on byte cap, and HTML tail-hash recovery. |
| **PRV-018** | Implement mid-thread model/provider switching (`ApplyOnNextTurn`, `RestartSession`, `CreateWithHandoff`, `Reject`), background-work & context-budget guards, CAS agent-initiated updates, and capability downgrade warnings. | Tests verify blocked handoff on active background work or budget overflow, stale agent model updates losing to newer user picks, and downgrade notices emitted for `Native -> ClientBoundary` or dropped capabilities. |
| **PRV-019** | Deliver `ferro-provider-testing` executable TCK (`run_agent_provider_tck<P: AgentProvider>`) covering all 14 scenarios + malformed-frame test + NDJSON replay + `ReplayGate` + disposable git workspaces. | Running `ferro test .` executes all 14 TCK scenarios across every driver with zero flaky timing assertions and zero mocked internals beyond scripted wire fakes. |
| **PRV-020** | Bind provider usage readers in deterministic priority order (`ClaudeAgent`, `Codex`, `Pi`, `GithubCopilot`, `OpenCode`, `Muse`, `Antigravity`, `Cursor`) gated by `usage_access_allowed`. | Duplicate usage records resolve to the highest-priority driver; setting `usage_access_allowed = false` prevents reading local provider usage or org ID files. |
| **PRV-021** | Expose pure-Ferro `ProviderTextGenerator` across capable drivers and document eval runner binding to `08-evals-testing-tck-and-observability.md`. | `Fx` and `Kiro` return typed unsupported errors; `Antigravity` gates on empty `hooks.json`/`mcp_config.json`; `08-evals-testing-tck-and-observability.md` consumes shared prompt generators directly. |
