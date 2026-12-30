# PRD 01: Core Control Plane & Orchestration Engine

| Metadata | Value |
| :--- | :--- |
| Product | **Ferro AI Studio** (pure-Ferro control plane for coding agents) |
| Document | `docs/prd/01-core-control-plane-and-orchestration.md` |
| Parity Baseline | `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` (`apps/server`, `packages/contracts`, `packages/shared`, `packages/client-runtime`) |
| Runtime Target | Pure Ferro `0.2.0` 3-binary architecture (zero Electron, zero React, zero Node core) |
| Core Contracts | `@ferro/control-plane@1`, `@ferro/orchestration@1`, `@ferro/storage-sqlite@1`, `@ferro/ws-rpc@1`, `@ferro/auth@1`, `@ferro/client-sync@1` |
| Status | Specification ready for implementation |

---

## 1. Architecture & Pure-Ferro 3-Binary Topology

Ferro AI Studio adopts the proven 3-binary Ferro application blueprint (`ferro-capture`, `ferro-memories`) and the compile-time dependency wiring of `ferro-plugger` (`0.2.0`):

1. **Compiler (`ferro` `v0.2.0`)**: External pinned release building `--plugger plugger.lock --target <t>`. Supported targets: `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, `wasm32`. Mobile clients (iOS/Android) operate as thin companion shells speaking HTTPS, RFC 6455 WebSocket, and NDJSON to the desktop/daemon host until native mobile compiler targets exist.
2. **Pure-Ferro Core (`ferro-ai-studio-core`)**: 100% pure `.ferro` modules under `src/core/`, zero `extern fn`, zero OS symbols, zero vtables. All interfaces are static `trait`/`impl` contracts monomorphized at compile time. Owns domain models, branded IDs, command validation, policy checks, event-sourcing state transitions, projection reducers, authorization scopes, RPC routing, wire compaction, client sync state machines, redaction, and `schema_version: 1` `--json` CLI formatting. Cross-namespace string constants are exported as `pub fn name() -> str { "..." }` (avoiding the self-host `pub const NAME: str` codegen defect). Filesystem walks use `std.sys.Fs.list_dir` and `std.sys.Fs.is_dir` directly with zero shell forks.
3. **Native Host & Daemon (`ferro-studio` / `FerroAIStudio.app`)**: Hosts OS-isolated `providers/<os>/` FFI modules declared in `plugger.lock` (verified by `ferro-architect governance --json` `G001`–`G004` and `PluggerKernelBuilder.with_strict_integrity(true)` with FIPS 180-4 SHA-256 digests and allowlisted `link_flags`). Owns system libraries that are not native in Ferro `0.2.0` stdlib:
   - **SQLite 3 + FTS5** (`-lsqlite3`, dedicated single-writer thread + pooled reader threads; replaces the 66 LOC `ferro/pkg/bsqlite` framing module).
   - **TLS 1.3 + RFC 6455 WebSocket server/client** (`Network.framework`/`Security.framework` on macOS, OpenSSL/rustls on Linux, Schannel on Windows). *Explicit boundary*: `ferro/std/ws.blood` is **workspace diagnostics** (`FileSpan`, `Diagnostic`, `TraceStep`), **not** WebSockets; plaintext HTTP/1.1 + SSE framing reuses `ferro/pkg/http/` behind the host TLS terminator.
   - **Production Cryptography & CSPRNG** (`CryptoKit`/`CommonCrypto`, OpenSSL, CNG) providing ES256/P-256 DPoP JWT signing/verification, Ed25519, X25519, AEAD, and CSPRNG alongside pure-Ferro `std.crypto` (SHA-256, BLAKE3, HMAC-SHA256, `ct_eq`).
   - **OS Secret Store, Kernel FS Watcher & Native IPC** (`Security.framework`/`libsecret`/DPAPI, `FSEvents`/`inotify`/`ReadDirectoryChangesW`, `AF_UNIX`/Named Pipes), replacing current in-memory/poll stubs in `ferro-plugger`.

### Core Architectural Invariants
- **Environment Ownership**: Every mutation runs on the environment that owns the target project/thread. Settings writes are never redirected across hosts; client preferences stay local.
- **Durable Intent Commit**: Command acknowledgement means events, projections, idempotency receipts, and effect outbox rows are committed in a single SQLite write transaction. Live subscribers are notified strictly **after** commit.
- **Ordered Per-Thread Execution Workers**: Each thread executes effects sequentially across lanes via FIFO keyed locks and outbox leases. A hung provider session never blocks `thread.stop`, `run.interrupt`, or resource cleanup. Lost-process leases are retired and reconciled on server restart.
- **Turn Completion vs. Checkpoint Commit**: Provider turn duration and activity stop when the provider completes; until checkpoint capture commits, readers report capture pending and subsequent commands wait behind it. Checkpoints never touch the user's active branch.
- **Guarded Pipeline**: Privileged RPCs, HTTP routes, MCP calls, and OS/IPC dispatches traverse `ferro-plugger`'s 9-stage `GuardedPipeline` (`GuardChain` -> `RedactorChain` -> `IdempotentReceiver` -> `Router` -> `Metrics` -> `CircuitBreaker` -> `AuditTap` -> `DeadLetterSink`).
- **Transport Separation**: Every mutation exposed over WebSocket RPC is backed by a pure-Ferro domain service reachable identically from HTTP REST, `/mcp`, scheduled tasks, workflows, and the `ferro-studio` CLI.

---

## 2. Domain Model & Branded Entity IDs

All contracts live in `src/contracts/` under `@ferro/control-plane@1` and `@ferro/orchestration@1`. Every exported struct/enum is concrete and strongly typed (zero untyped maps in public contracts).

### 2.1 Branded Entity IDs (29 IDs)

28 IDs are newtype wrappers `struct <Name>(str)` validated as trimmed non-empty strings (plus `RpcClientId(u64)` for monotonic per-connection numbering):

| Category | Branded ID Types |
| :--- | :--- |
| Core Topology | `EnvironmentId`, `ProjectId`, `ThreadId`, `AuthSessionId`, `RpcClientId(u64)` |
| Eventing & Commands | `CommandId`, `EventId`, `RawEventId` |
| Execution Hierarchy | `TurnId`, `RunId`, `RunAttemptId`, `NodeId`, `PlanId` |
| Messaging & Items | `MessageId`, `TurnItemId`, `ApprovalRequestId`, `RuntimeRequestId` |
| Provider Runtime | `ProviderSessionId`, `ProviderThreadId`, `ProviderTurnId`, `ProviderItemId` |
| Checkpoints & Transfers | `CheckpointId`, `CheckpointScopeId`, `ContextHandoffId`, `ContextTransferId` |
| Automation & Sharing | `ScheduledTaskId`, `HomeWidgetId`, `GuestShareId`, `GuestMessageId` |

Specialized validated string wrappers:
- `TrimmedString`, `TrimmedNonEmptyString` (rejects whitespace-only), `NonBlankString` (preserves interior/edge whitespace for JSON Schema parity), `CliArgsString` (preserves trailing backslash-escaped space), `GitRefName` (trims ASCII whitespace only, preserving Unicode whitespace permitted by Git), `IsoDateTime` (RFC 3339 UTC string), `NonNegativeInt(u64)`, `PositiveInt(u64)`, `PortNumber(u16)` (`1..=65535`).

### 2.2 Canonical Domain Entities

| Entity | Key Fields & Invariants |
| :--- | :--- |
| **Environment** | `environment_id`, `label`, `machine_kind` (`server\|cloud\|linux\|desktop\|laptop\|mac-mini\|mac-studio`), `platform` (`os`, `arch`), `orchestration_protocol_version: u32` (`= 2`), `capabilities: EnvironmentCapabilities`, `auth_descriptor: ServerAuthDescriptor`, `installation: ServerInstallation`. |
| **Project** | `project_id`, `title`, `workspace_root`, `repository_identity`, `default_model_selection`, `default_thread_env_mode` (`local\|worktree`), `auto_pull: bool`, `favicon_path`, `project_icon`, `scripts: Vec<ProjectScript>`, `tracked_folders`, `pinned_at`, `archived_at`. |
| **Workspace / Task Folder** | `task_folder_id`, `project_id`, `root_path`, `repositories`, `base_branch`, `lease_holder`, `layout_command_approvals` (exact command digest + human approver session ID). |
| **Thread** | `thread_id`, `project_id`, `title`, `title_renamed: bool`, `model_selection`, `runtime_mode`, `interaction_mode`, `branch`, `worktree_path`, `tool_overrides`, `group`, `tags: Vec<str>`, `pinned_at`, `pin_order_key`, `active_order_key`, `archived_at`, `settled_at`, `unsettled_at`, `auto_settle_disabled_at`, `snoozed_until`, `deleted_at`, `lineage` (`root\|fork\|subagent\|side_chat`), `forked_from`, `link_origin`, `delegated_from`, `launched_from`, `workflow_run`, `handoff_blocked: bool`, `last_visited_at`, `unread: bool`. Deleted threads become tombstones with `title = "Deleted thread"`. |
| **Run & RunAttempt** | `run_id`, `thread_id`, `attempt_id`, `command_id`, `status` (`preparing\|queued\|starting\|running\|waiting\|completed\|failed\|interrupted\|cancelled`), `delivery_mode` (`defer_start\|steer_active\|restart_active\|queue_after_active\|start_immediately`), `provider_instance_id`, `fresh_context: bool`, `queue_position`, `started_at`, `finished_at`, `output_submitted`. |
| **Execution Node & Subagent** | `node_id`, `thread_id`, `run_id`, `parent_node_id`, `kind` (`root_turn\|step`), `status`. `subagent_id`, `child_thread_id`, `provider_thread_id`, `parent_node_id`, `wake_policy`, `result_transfer_status`, `started_at`, `finished_at`. |
| **Turn, Message & TurnItem** | `message_id`, `thread_id`, `role` (`user\|assistant\|system`), `content`, `attachments`, `composer_context`, `citations`, `created_at`. `turn_item_id`, `node_id`, `ordinal`, `inline_work_output: bool`, `kind` (21 canonical kinds in Section 3.3). |
| **Plan & Todo List** | `plan_id`, `thread_id`, `turn_item_id`, `markdown`, `implementation_status`, `source_proposed_plan_id`. `todo_list` items preserve clean completed state (check mark, never strikethrough). |
| **Runtime Request / Approval** | `runtime_request_id`, `thread_id`, `run_id`, `kind` (`approval_request\|user_input_request\|secret_request\|link_request\|handoff_request\|feedback_request`), `status`, `payload`, `response`, `delivered_at`, `resolved_at`. |
| **Checkpoint & Scope** | `checkpoint_scope_id`, `thread_id`, `worktree_path`, `base_ref`. `checkpoint_id`, `turn_id`, `git_ref` (isolated off user branch), `diff_summary`, `capture_state` (`pending\|captured\|failed`). |
| **Compaction & Context Transfer** | `compaction` item records boundary sequence, summary, and `expired_output_mark`. `context_handoff_id` tracks cross-provider/cross-host handoffs; `context_transfer_id` tracks `fork` and `merge_back` (`pending\|applied\|dismissed`) edges. |
| **Branching / Forking / Side Chats** | Fork records `forked_from { type: "run"|"thread", thread_id, run_id?, turn_item_id? }`. Side chats set `lineage.side_chat = true` (excluded from PR links and step-retention deletion). |
| **Attachment & Media** | `attachment_id`, `thread_id`, `relative_path`, `mime_type`, `size_bytes`, `sha256`, `upload_state` (`pending\|committed\|expired`). Relayed uploads cap at `50 MiB`; direct uploads support larger streamed files with signed one-time tokens. |
| **PR & Issue Links** | `thread_pull_request_key` (canonicalized host/repo/number, watch flag, checks state, stack position, `source`), `thread_issue_key` (tracker binding, issue key, sync timestamp). |
| **Search & Titles** | FTS5 full-text + CJK trigram search hits (`thread_id`, `message_id`, `snippet`, `rank`). Title state tracks automatic vs. user-renamed (`title_renamed`), plus async title regeneration status. |
| **Prompt Suggestions** | Ephemeral per-thread suggested next prompt stream (`subscribePromptSuggestion`) tied to latest completed turn sequence. |
| **Scheduled Tasks & Workflows** | `scheduled_task_id`, `project_id`, `schedule` (`cron\|interval\|once\|webhook`), `send_mode`, `enabled`, `webhook_hook_id`, `webhook_token_hash`, `created_from`. `workflow_run_id`, `definition_id`, `status`, `steps`, `signals`, `waits`, `hooks`, `mail`, `marks`, `pool_places`. |
| **Home Widgets, Guest Shares & Peer Links** | `home_widget_id`, `inline_work_output`, layout metadata. `guest_share_id`, `token_hash`, `expires_at`, `active`, `connect_hostname`. `peer_link_id`, `peer_env_id`, `access_level`, `remote_url`, `session_expires_at`. |

---

## 3. SQLite Event-Sourcing & Projection Store (`@ferro/storage-sqlite@1`)

### 3.1 Engine Configuration & Pragmas
Database file: `<stateDir>/statev2.sqlite` (`-wal`, `-shm`). Directory receives `No_COW` hint before DB creation on copy-on-write filesystems and `chmod 0o700`.

- **Single-writer discipline**: One dedicated writer worker thread serializes all write transactions; a bounded pool of read-only worker threads serves queries without blocking writes or event loops. CLI commands execute with `workers: false` and acquire `ServerOwnership` exclusive lock before migrating.
- **Required PRAGMAs**:
  - `PRAGMA busy_timeout = 5000;`
  - `PRAGMA foreign_keys = ON;`
  - `PRAGMA synchronous = NORMAL;`
  - `PRAGMA auto_vacuum = INCREMENTAL;` (applied on empty DB creation)
  - `PRAGMA journal_mode = WAL;`
  - `PRAGMA checkpoint_fullfsync = ON;`
  - `PRAGMA journal_size_limit = 134217728;` (`128 MiB` WAL cap)
  - `PRAGMA temp_store = FILE;` during migrations; `MEMORY` during normal serving.
  - Drop stale `sqlite_stat1` and execute `ANALYZE sqlite_schema;` after opening to prevent degenerate small-table plans.
  - CLI read mode on up-to-date DB sets `PRAGMA wal_autocheckpoint = 0;`.
- **Corruption Detection**: SQLite primary error codes `11` (`SQLITE_CORRUPT`) and `26` (`SQLITE_NOTADB`) abort startup immediately with explicit recovery instructions preserving `-wal`/`-shm` evidence.

### 3.2 Atomic Commit & Migration Discipline
- **Single-transaction append**: `EventSink::commit` executes inside `BEGIN IMMEDIATE ... COMMIT`:
  1. Check `orchestration_v2_command_receipts` for `command_id` (return stored receipt on idempotent duplicate).
  2. Allocate monotonic `sequence` from `orchestration_events` / `orchestration_v2_events`.
  3. Insert domain/application event rows (with `event_id`, `aggregate_kind`, `aggregate_id`, `occurred_at`, `command_id`, `causation_event_id`, `correlation_id`, `metadata_json`, `payload_json`).
  4. Apply synchronous projection upserts/deletes to the owning projection tables.
  5. Record command receipt and enqueue any durable side effects into `orchestration_v2_effect_outbox`.
  6. Update `orchestration_v2_projection_metadata` high-water marks.
  7. After `COMMIT` returns success, publish committed events to post-commit subscriber fanout channels.
- **Safe Migrations**: Captures the semantics of all 203 `t3code` migrations (`001`–`191` + `OrchestrationV2/` helpers) in a clean baseline schema (`schema_version = 1`) plus forward-only numbered migrations. Drops legacy V1-only tables (`projection_thread_activities`, `projection_turns`, `projection_thread_proposed_plans`, `projection_pending_approvals`, `projection_state`, `checkpoint_diff_blobs`) from greenfield databases; keeps an optional V1 read-only importer (`orchestration_v2_legacy_imports`) for `t3code` migration.

### 3.3 Canonical Schema Inventory (71 Active Tables, 2 FTS5 Virtual Tables, 13 Triggers)

All 71 active tables from `t3code` map cleanly 1:1 into 6 logical table groups (224 index definitions distilled into covering, partial, and keyset-pagination indexes):

#### Group A — Event Logs, Receipts & Outbox (6 tables)
1. `orchestration_events` — unified append-only application event stream (`sequence PK`, `event_id UNIQUE`, `event_type`, `aggregate_kind`, `aggregate_id`, `command_id`, `correlation_id`, `causation_event_id`, `occurred_at`, `metadata_json`, `payload_json`; application sequence & high-water indexes).
2. `orchestration_command_receipts` — legacy/V1 command idempotency ledger.
3. `orchestration_v2_events` — domain event store indexed by `(provider_instance_id, sequence)`.
4. `orchestration_v2_command_receipts` — active command idempotency receipts (`command_id PK`, `sequence`, `result_json`, `created_at`).
5. `orchestration_v2_effect_outbox` — leased effect queue (`effect_id PK`, `command_id`, `thread_id`, `status`, `available_at`, `lease_expires_at`, `attempts`, `payload_json`, `created_at`; claim/command/thread-status indexes).
6. `orchestration_v2_legacy_imports` — `t3code` V1/V2 import cursor and pending transcript queue.

#### Group B — Orchestration Projections & Search Virtual Tables (25 tables)
7. `orchestration_v2_projection_metadata` — stores `schema_version`, `event-log-pruned-through`, `event-log-prune-mark`, `event-log-run:<hex>` (`eventLogId`), `expired-output:<threadId>`, `legacy-receipts-through`.
8. `orchestration_v2_projection_threads` — thread shells, lifecycle timestamps, lineage, metadata, tombstones; indexes for active groups, settled/archived listing, deleted worktrees, PR watch candidates.
9. `orchestration_v2_projection_runs` — runs with recovery, provider instance, fresh-context, and run-updated indexes.
10. `orchestration_v2_projection_run_attempts` — per-run execution attempt history.
11. `orchestration_v2_projection_nodes` — execution tree nodes (`root_turn`, steps) with live/recovery indexes.
12. `orchestration_v2_projection_subagents` — native & delegated subagents (thread, parent node, provider thread, child thread, running-native indexes).
13. `orchestration_v2_projection_provider_sessions` — active/detached provider sessions by `(provider_instance_id, status)`.
14. `orchestration_v2_projection_provider_session_bindings` — thread-to-provider session bindings.
15. `orchestration_v2_projection_provider_threads` — native provider thread IDs and session indexes.
16. `orchestration_v2_projection_provider_turns` — provider turn records and token usage index.
17. `orchestration_v2_projection_runtime_requests` — pending/resolved approvals, questions, secrets, links, handoffs, feedback.
18. `orchestration_v2_projection_messages` — user/assistant/system messages with latest-user, latest-authored, and resuming-message indexes.
19. `orchestration_v2_projection_turn_items` — timeline turn items with type, shell-pending, thread-run, and live-window indexes.
20. `orchestration_v2_turn_item_positions` — stable ordinal sort positions for turn items.
21. `orchestration_v2_projection_turn_item_counts` — trigger-maintained per-turn item counts.
22. `orchestration_v2_projection_thread_item_counts` — trigger-maintained per-thread item counts.
23. `orchestration_v2_projection_turn_item_ordinal_buckets` — trigger-maintained ordinal buckets for O(log n) history paging.
24. `orchestration_v2_projection_plans` — proposed & active plans.
25. `orchestration_v2_projection_checkpoint_scopes` — isolated checkpoint branch/worktree scopes.
26. `orchestration_v2_projection_checkpoints` — captured turn/thread checkpoints.
27. `orchestration_v2_projection_context_handoffs` — cross-provider/host context handoffs.
28. `orchestration_v2_projection_context_transfers` — fork and pending `merge_back` transfer edges.
29. `orchestration_v2_thread_launch_workflows` — thread creation workflow state.
30. `orchestration_v2_message_search` *(FTS5 virtual table)* — full-text index across thread titles & messages.
31. `orchestration_v2_message_cjk_search` *(FTS5 virtual table)* — CJK trigram/character search index synchronized with message writes.

#### Group C — Compatibility Project & Thread Tables (6 tables)
32. `provider_session_runtime` — runtime status & instance mapping for provider recovery.
33. `projection_projects` — project metadata, defaults, `auto_pull`, favicon, icon, scripts.
34. `projection_threads` — compatibility thread projection for import tooling.
35. `projection_thread_messages` — legacy transcript import source (purged on thread deletion).
36. `projection_thread_sessions` — legacy thread-session binding mirror.
37. `projection_thread_pull_requests` — thread-to-PR canonical link cache.

#### Group D — Auth, Pairing, Peer Links & Approvals (6 tables)
38. `auth_pairing_links` — one-time pairing codes, granted scopes, optional DPoP thumbprint, expiry, consumed flag.
39. `auth_sessions` — issued sessions, client metadata, exact permissions + compat scopes, DPoP thumbprint, `runtime_mode_ceiling`, `last_connected_at`, `revoked_at`.
40. `auth_connect_devices` — relay/Connect device approval & revocation records.
41. `peer_environment_links` — linked remote Ferro AI Studio environments & metadata.
42. `layout_command_approvals` — human-approved exact layout script digests per project.
43. `task_folders` — multi-repo task folders and base branches.

#### Group E — Scheduled Tasks, Webhooks & Workflows (18 tables)
44. `scheduled_tasks` — recurring/one-time/webhook schedules (`send_mode`, `created_from`, due index).
45. `scheduled_task_webhook_deliveries` — webhook delivery audit log & outcomes.
46. `scheduled_task_webhook_relay_deliveries` — held/relayed deliveries from remote relay.
47. `scheduled_task_webhook_pending` — webhook deduplication/coalescing queue.
48. `scheduled_task_webhook_replay_keys` — webhook replay-attack prevention keys.
49. `workflow_runs` — durable workflow runs (workflow/expiry/parent-wait indexes).
50. `workflow_steps` — workflow step state, thread links, and step messages.
51. `workflow_hooks` — workflow hook registrations.
52. `workflow_mail` — durable inter-step mailbox.
53. `workflow_marks` — workflow progress marks/checkpoints.
54. `workflow_opened_run_receipts` — idempotent workflow run creation receipts.
55. `workflow_pool_places` — workflow concurrency pool slot leases.
56. `workflow_run_references` — cross-run dependency references.
57. `workflow_run_result_previews` — persisted workflow output previews.
58. `workflow_signals` — pending/consumed external workflow signals.
59. `workflow_store` — scoped durable workflow key-value store.
60. `workflow_triggers` — workflow trigger registrations.
61. `workflow_waits` — durable wait/sleep/signal registrations.

#### Group F — Source Control, Issues, MCP, Widgets, Feedback & Notices (10 tables)
62. `pull_request_files_viewed` — per-viewer PR file viewed state.
63. `pull_request_review_guides` — generated AI PR review tour guides.
64. `issue_tracker_accounts` — connected standalone issue tracker accounts.
65. `issue_tracker_bindings` — project-to-issue-tracker bindings.
66. `mcp_app_model_context` — MCP app contextual state snapshots.
67. `agent_feedback` — agent feedback requests and reports.
68. `home_widgets` — dashboard home widgets with `inline_work_output`.
69. `pending_settle_scripts` — deferred thread settlement scripts.
70. `provider_auto_update_releases` — tracked provider CLI release auto-updates.
71. `launch_notices` — one-time system/MCP launch notices.

#### Required Triggers (13 triggers)
- `orchestration_v2_turn_item_counts_{insert,update,delete}` (3)
- `orchestration_v2_thread_item_counts_count_{insert,update,delete}` (3)
- `orchestration_v2_thread_item_counts_run_{insert,delete}` (2)
- `orchestration_v2_turn_item_ordinal_buckets_{insert,update,delete}` (3)
- `orchestration_v2_run_anchor_` (1) and `orchestration_v2_prompt_anchor_` (1) for turn-planning anchor maintenance.

### 3.4 Retention, Pruning & `eventLogId`
- **Bounded Event Log**: Covered events older than `RETAINED_EVENT_HISTORY = 24 hours` are pruned in bounded `50`-row transactions while preserving anchors referenced by `promptSequence`.
- **`eventLogId` Epoch Tracking**: Database restores or history resets generate a new `event-log-run:<16-hex>` entry (retaining the latest `1,000` run markers). Clients commit `(state, sequence, eventLogId)` atomically; any mismatch triggers full snapshot resync rather than corrupt delta replay.
- **Deleted Thread Purging**: Thread row stays as a tombstone (`title = "Deleted thread"`). Content rows are purged in `50`-row batches from all 11 content tables: `orchestration_v2_turn_item_positions`, `orchestration_v2_projection_turn_items`, `orchestration_v2_projection_messages`, `orchestration_v2_projection_nodes`, `orchestration_v2_projection_runs`, `orchestration_v2_projection_subagents`, `orchestration_v2_projection_context_handoffs`, `orchestration_v2_projection_runtime_requests`, `orchestration_v2_projection_plans`, `mcp_app_model_context`, `projection_thread_messages`. Metadata needed for usage/storage cleanup (checkpoints, provider sessions/turns, run attempts, context transfers) persists until storage cleanup reclaims refs.
- **Step & Output Retention**: Completed/interrupted/cancelled deferred work items (`inline_work_output = 0`, excluding `preview_recording_stop`) are pruned after `2 days` idle for subagents/delegated tasks and `30 days` idle for standard threads. Side chats, run-fork sources, pending merge-backs, and active threads are strictly protected. Tool outputs `>= 4 KiB` are expired `2 days` after compaction with an `expired-output:<threadId>` marker.

---

## 4. Complete Command, Event & Query Catalog

### 4.1 Command Contract & Error Codes
Every command implements `OrchestrationCommand`, carries `command_id: CommandId` (idempotency key), and returns `CommandDispatchResult { command_id, sequence, event_log_id, applied: bool, outcome }` or a typed `DispatchCommandError`:
`INVALID_COMMAND`, `THREAD_NOT_FOUND`, `PROJECT_NOT_FOUND`, `RUN_NOT_FOUND`, `INVALID_STATE_TRANSITION`, `CONFLICT_STALE_VERSION`, `SCOPE_REQUIRED`, `POLICY_DENIED`, `CHECKPOINT_PENDING`, `CHECKPOINT_ROLLBACK_UNSUPPORTED`, `THREAD_LINK_FENCED`, `PROVIDER_UNAVAILABLE`, `GUEST_SHARE_INACTIVE`, `STORAGE_ERROR`.

### 4.2 Complete Command Catalog (60 Commands)

| Domain | Command Type | Preconditions & Key Invariants | Idempotency Key |
| :--- | :--- | :--- | :--- |
| **Thread Lifecycle (13)** | `thread.create` | Valid `project_id`, `model_selection`, `runtime_mode`, `interaction_mode`. Server-only fields: `link_origin`, `delegated_from`, `launched_from`, `workflow_run`. | `command_id` + `thread_id` |
| | `thread.created.record` | Internal record of materialized thread creation event. | `command_id` |
| | `thread.stop` | Active or queued thread; `stop_delegated_tasks` defaults `true` to cascade cleanly without blocking behind hung providers. | `command_id` |
| | `thread.archive` | Non-deleted thread; sets `archived_at`, emits `thread.removed` to shell stream. | `command_id` |
| | `thread.unarchive` | Archived thread; clears `archived_at`. | `command_id` |
| | `thread.delete` | Marks tombstone, triggers 11-table purge & deferred worktree cleanup claim. | `command_id` |
| | `thread.settle` | Marks thread settled; triggers optional `pending_settle_scripts`. | `command_id` |
| | `thread.auto-settle` | Server-initiated settle when PR merges and opt-out is unset. | `command_id` |
| | `thread.unsettle` | Reopens settled thread, records `unsettled_at`. | `command_id` |
| | `thread.snooze` | Sets future `snoozed_until` timestamp. | `command_id` |
| | `thread.unsnooze` | Clears `snoozed_until`. | `command_id` |
| | `thread.auto-settle.set` | Toggles `auto_settle_disabled_at` opt-out. | `command_id` |
| | `thread.fork` | Forks from valid thread/run/item; writes `context_transfers` edge; supports `lineage.side_chat = true`. | `command_id` + target `thread_id` |
| **Organization & Metadata (11)** | `thread.pin` | Sets `pinned_at` and deterministic `pin_order_key`. | `command_id` |
| | `thread.unpin` | Clears `pinned_at` and `pin_order_key`. | `command_id` |
| | `thread.pin.reorder` | Rewrites `pin_order_key` using fractional lexicographic order key. | `command_id` |
| | `thread.active.reorder` | Rewrites `active_order_key`. | `command_id` |
| | `thread.tag.set` | Updates validated tag set on thread. | `command_id` |
| | `thread.group.set` | Sets thread group (no-op if `thread_groups_enabled == false`). | `command_id` |
| | `thread.tool-overrides.set` | Updates per-thread tool allow/deny overrides. | `command_id` |
| | `thread.visit` | Records `last_visited_at` and emits `thread.visit-recorded`. | `command_id` |
| | `thread.mark-unread` | Marks thread unread relative to last authored message. | `command_id` |
| | `thread.metadata.update` | Updates title/branch/worktree; enforces CAS `expected_branch` & `expected_worktree_path` when supplied. | `command_id` |
| | `thread.title.regeneration.complete` | Applies generated title only if `title_renamed == false`. | `command_id` |
| **Modes & Provider (5)** | `thread.runtime-mode.set` | Enforces session `runtime_mode_ceiling` and managed policy ceiling. | `command_id` |
| | `thread.interaction-mode.set` | Updates interaction mode (plan/ask/code/etc.). | `command_id` |
| | `thread.model-selection.set` | Validates model against provider instance catalog. | `command_id` |
| | `provider-session.detach` | Detaches live provider session binding without deleting thread history. | `command_id` |
| | `provider.switch` | Validates target provider capabilities, writes handoff record, warns on downgrades. | `command_id` |
| **PR & Issue Links (7)** | `thread.pull-request.link` | Canonicalizes PR key; rejects subagents if policy forbids. | `command_id` |
| | `thread.pull-request.unlink` | Removes PR link and stops any active watch. | `command_id` |
| | `thread.pull-request-link.sync` | Refreshes linked PR snapshot metadata. | `command_id` |
| | `thread.pull-request.watch` | Enables/disables background PR watch (forbidden from subagents). | `command_id` |
| | `thread.pull-request.sync` | Triggers targeted PR status/check reconciliation. | `command_id` |
| | `thread.issue.link` | Attaches canonical issue tracker key to thread. | `command_id` |
| | `thread.issue.unlink` | Detaches issue key from thread. | `command_id` |
| **Messaging, Queue & Execution (13)** | `message.dispatch` | Validates attachments, `providers:manage` if signing out provider, applies delivery mode: `defer_start`, `steer_active`, `restart_active`, `queue_after_active`, or `start_immediately`. | `command_id` |
| | `prepared-run.release` | Releases prepared run to effect outbox for execution. | `command_id` |
| | `prepared-run.progress` | Updates preparation progress (e.g., worktree setup stage). | `command_id` |
| | `prepared-run.fail` | Records preparation failure and terminal state. | `command_id` |
| | `prepared-run.retry` | Retries failed prepared run with new attempt. | `command_id` |
| | `notification.delivery.accept` | Marks runtime notification mailbox item accepted. | `command_id` |
| | `run.interrupt` | Signals active run interruption; emits `run_interrupt_request`/`result`. | `command_id` |
| | `queued-message.promote-to-steer` | Promotes queued message to active turn steer. | `command_id` |
| | `queue.resume` | Resumes paused per-thread run queue. | `command_id` |
| | `queued-run.start` | Starts specific queued run immediately when lane allows. | `command_id` |
| | `queued-run.reorder` | Reorders queued runs atomically. | `command_id` |
| | `queued-run.cancel` | Cancels queued run prior to provider start. | `command_id` |
| | `queued-run.edit` | Edits queued prompt/attachments; checks sign-out policy when attachments supplied. | `command_id` |
| **Subagents, Delegation & Context (6)** | `subagent.stop` | Terminates native or delegated subagent run. | `command_id` |
| | `thread.merge_back` | Creates/applies `merge_back` context transfer from fork to parent thread. | `command_id` |
| | `delegated_task.request` | Spawns delegated child task; checks `link_origin` fence and dispatch depth limit. | `command_id` |
| | `delegated_task.wake-policy` | Updates parent wake-up rule for delegated task completion. | `command_id` |
| | `delegated_task.completion-delivery.acknowledge` | Marks delegated result delivered to parent. | `command_id` |
| | `delegated_task.completion-delivery.dispose` | Discards undelivered delegated result without waking parent. | `command_id` |
| **Approvals, Input & Checkpoints (3)** | `runtime-request.respond` | Resolves pending approval/input/secret/link/handoff/feedback request; secret-ref answers require `providers:manage`. | `command_id` + `runtime_request_id` |
| | `thread.user-input.dismiss` | Dismisses pending user-input prompt cleanly. | `command_id` |
| | `checkpoint.rollback` | Rejects unsupported rollback **before** touching files; restores isolated checkpoint atomically. | `command_id` |
| **Guest Shares (2)** | `thread.guest-share.close` | Deactivates guest share and invalidates every issued guest token immediately. | `command_id` |
| | `thread.guest-message.dismiss` | Dismisses pending guest message submitted via share link. | `command_id` |

### 4.3 Stored Event Catalog (27 Events)
Every stored event carries envelope fields: `sequence: u64`, `event_id: EventId`, `aggregate_kind` (`"thread"|"project"`), `aggregate_id`, `occurred_at`, `command_id?`, `causation_event_id?`, `correlation_id?`, `metadata` (`deferred_turn`, `provider_turn_id`, `provider_item_id`, `adapter_key`, `request_id`, `ingested_at`, `origin`).

- **Orchestration Domain Events (24)**:
  `thread.created`, `thread.pull-request-link-updated`, `thread.visit-recorded`, `run.created`, `run.updated`, `run.background-work-cancelled`, `run.output-submitted`, `run-attempt.created`, `run-attempt.updated`, `node.updated`, `subagent.updated`, `provider-session.detached`, `provider-thread.updated`, `provider-turn.updated`, `runtime-request.updated`, `message.updated`, `turn-item.updated`, `plan.updated`, `checkpoint-scope.created`, `checkpoint.captured`, `checkpoint.rollback-requested`, `context-handoff.updated`, `context-transfer.created`, `context-transfer.updated`.
- **Application Project Events (3)**:
  `project.created`, `project.meta-updated`, `project.deleted`.

### 4.4 Canonical Turn Item Kinds (21)
`user_message`, `assistant_message`, `reasoning`, `proposed_plan`, `todo_list`, `user_input_request`, `file_change`, `command_execution`, `file_search`, `web_search`, `approval_request`, `run_interrupt_request`, `run_interrupt_result`, `system_notice`, `error`, `compaction`, `handoff`, `fork`, `thread_created`, `subagent`, `dynamic_tool`.

### 4.5 Projection Queries & Server-Side Reactors
- **Queries**: Shell snapshot (omitting full thread bodies, optional `omitIdleSubagents`, `omitOlderSettled`, `compactShell`, `compactIds`), archived shell snapshot, older settled thread pages, thread full/bounded snapshots (with `deferWork`, `deferTurns`, `compactTurnItems`, `dedupeBodies`, `compactItemBodies`, `pruneOffWindowMessages`, `historyGap`), keyset history pages (`view: conversation|activity|work`, `throughEntryId`, `throughStart`, `detach`), thread transcript, thread family, thread titles, thread link metadata, worktree thread IDs, single turn item fetch, turn diff & full thread diff, native child work, workflow script, cross-thread & in-thread streaming search (FTS5 + CJK).
- **Reactors**: `PullRequestSyncReactor`, `PullRequestWatchReactor`, `DelegatedTaskQuestionReactor`, `AgentPullRequestEnds`, `ThreadSettlementService`, `IdleCompactionService`, `BackgroundCompactionService`, `ThreadTitleRegenerationService`, `UsageLimitRecoveryWorker`, `ProviderRuntimeRecoveryService`.

---

## 5. Transport & API Contract Specification (385 Endpoints)

### 5.1 WebSocket RPC Transport (`@ferro/ws-rpc@1`)
- **Path**: `GET /ws?orchestrationProtocol=2&clientCapabilities=...&ackWindow=...&frameParts=1`
- **Protocol Negotiation**: Strict version check `ORCHESTRATION_PROTOCOL_VERSION = 2`. Mismatched upgrades return HTTP `426 Upgrade Required` with `{ "code": "orchestration_protocol_incompatible", "orchestrationProtocolVersion": 2 }`. Client capabilities (`settingsSecretReferences`, `httpUsageLimitSources`) negotiate additive wire shapes.
- **RFC 6455 Framing & Heartbeat**: Implemented by the native host TLS/WS adapter (not `std.ws`). JSON RPC envelope (`{ id, method, params }` / `{ id, result | error }` / `{ streamId, chunk | end }`). Server enables `perMessageDeflate` (disabled for local `desktop-bootstrap`). Idle heartbeat frame `{"_tag":"Pong"}` emitted every `20 s`; client drops silent socket after `15 s` (`PING_TIMEOUT`).
- **Backpressure & Large Frames**: Optional `ackWindow` applies sliding-window flow control to stream outputs (`subscribeCommandOutput`, `terminalAttach`, `subscribeThread`). Optional `frameParts` splits oversized frames into bounded chunks.
- **Cursor Replay & Resync**: `subscribeShell` and `subscribeThread` accept `(sequence, eventLogId)`. If within retained log and `THREAD_RESUME_MAX_REPLAY_EVENTS`, server streams missed deltas; otherwise sends a fresh bounded snapshot. Shell snapshots omit full bodies; archive emits `thread.removed`. `sessions.awaitInvalidation` races the socket fiber and closes immediately on session revoke/expiry.

### 5.2 Complete WebSocket RPC Method Catalog (285 Methods; 35 Streaming)

#### Orchestration Methods (23; 5 Streaming)
`orchestration.dispatchCommand`, `orchestration.getTurnDiff`, `orchestration.getFullThreadDiff`, `orchestration.searchThreads`, `orchestration.searchThread`, `orchestration.searchThreadStream` *(stream)*, `orchestration.getArchivedShellSnapshot`, `orchestration.getThreadFamily`, `orchestration.getThreadTitles`, `orchestration.getThreadLinkMetadata`, `orchestration.getWorktreeThreadIds`, `orchestration.getOlderSettledThreads`, `orchestration.getThreadProjection`, `orchestration.getWorkflowScript`, `orchestration.getNativeChildWork`, `orchestration.stopWorkflow`, `orchestration.forceStopThread`, `orchestration.getTurnItem`, `orchestration.launchThread`, `orchestration.subscribeShell` *(stream)*, `orchestration.subscribeThread` *(stream)*, `orchestration.subscribeCommandOutput` *(stream)*, `orchestration.subscribePromptSuggestion` *(stream)*.

#### Environment & Domain RPC Methods (262; 30 Streaming)
- **Root Subscriptions (13, all stream)**: `subscribeProjectClones`, `subscribeVcsStatus`, `subscribeVcsBranch`, `subscribeWorktreeSetup`, `subscribeTerminalMetadata`, `subscribePreviewEvents`, `subscribeHtmlPreviewTheme`, `subscribeDiscoveredLocalServers`, `subscribeDeviceState`, `subscribeServerConfig` *(supports `knownConfigDigest` -> `snapshotUnchanged`, `omitKeybindings`, `keybindingsOverridesOnly`)*, `subscribeServerLifecycle`, `subscribeAuthAccess`, `subscribeResourceTelemetry`.
- **`server` (46)**: `probe`, `getConfig`, `getNpmRelease`, `refreshProviders`, `getProviderRuntimeModeLimits`, `updateProvider`, `updateServer`, `updateServerWithProgress` *(stream)*, `commitDesktopUpdate`, `upsertKeybinding`, `removeKeybinding`, `runStorageCleanup`, `getStorageCleanupReport` *(stream)*, `getDatabaseStorage` *(stream)*, `reclaimDatabaseSpace`, `getSettings`, `updateSettings`, `discoverSourceControl`, `checkSecretSource`, `searchAcpRegistry`, `prepareAcpRegistryAgent`, `uninstallAcpRegistryManagedBinary`, `acceptAcpRegistryUrlAuth`, `listAcpRegistrySessions`, `importAcpRegistrySession`, `deleteAcpRegistrySession`, `listAcpRegistryProviders`, `setAcpRegistryProvider`, `disableAcpRegistryProvider`, `logoutAcpRegistry`, `getTraceDiagnostics`, `getProcessDiagnostics`, `getHostResources`, `getProcessResourceHistory`, `getResourceTelemetryHistory`, `retryResourceTelemetry`, `checkOtlpEndpoint`, `setTelemetryTier`, `reportClientError`, `listTextGeneratorModels`, `prepareTriage`, `signalProcess`, `reportClientActivity`, `getUsageSummary`, `refreshUsageRates`, `getWrappedHistory`.
- **`pullRequests` (36)**: `list`, `listStats`, `filterOptions`, `summary`, `routing`, `routingIdentity`, `stack`, `linkedThreads`, `detail`, `preview`, `checks`, `activity`, `artifacts`, `reviewGuide`, `generateReviewGuide`, `threadComments`, `diffFileContents`, `filesViewed`, `changeBreakdown`, `setFilesViewed`, `runAction`, `update`, `comment`, `updateComment`, `submitReview`, `replyToThread`, `setThreadResolution`, `setReaction`, `invalidate`, `reportState`, `subscribeRefreshes` *(stream)*, `subscribeLinkedThreadRefreshes` *(stream)*, `reviewerCandidates`, `requestReviewers`, `labelCandidates`, `setLabels`.
- **`provider` (18)**: `uploadFeedback`, `mcpSignIn.start`, `mcpSignIn.complete`, `auth.start`, `consumeResetCredit`, `auth.complete`, `chatgpt.reconnect-profile`, `chatgpt.import-profile`, `chatgpt.handoff.subscribe` *(stream)*, `auth.respond`, `auth.cancel`, `auth.removeMethod`, `auth.logout`, `auth.subscribe` *(stream)*, `install.start`, `install.cancel`, `install.subscribe` *(stream)*, `install.remove`.
- **`issues` (12)**: `list`, `detail`, `summaries`, `comments`, `templates`, `candidates`, `create`, `comment`, `update`, `setState`, `react`, `linkedThreads`.
- **`issueTrackers` (3)**: `list`, `connect`, `bindProject`.
- **`device` (10)**: `configure`, `list`, `testHost`, `easAccount`, `simlockIdentity`, `open`, `close`, `shutdown`, `detail`, `action`.
- **`peerLinks` (10)**: `list`, `names`, `link`, `unlink`, `answerRequest`, `subscribeThread` *(stream)*, `threadHistoryPage`, `threadItem`, `pairClient`, `pairLink`.
- **`projects` (10)**: `listEntries`, `listIgnoredFiles`, `readFile`, `searchContents`, `searchEntries`, `writeFile`, `mutate`, `ensureScratch`, `createNew`, `createFromThread`.
- **`sourceControl` (10)**: `lookupRepository`, `cloneRepository`, `publishRepository`, `publishHost`, `signInStart`, `signInWait`, `signInCancel`, `appAccess`, `starred`, `star`.
- **`workflows` (10)**: `subscribe` *(stream)*, `counts` *(stream)*, `get`, `about`, `answer`, `resume`, `cancel`, `getDefinition`, `saveDefinition`, `deleteDefinition`.
- **`preview` (9)**: `open`, `resize`, `adjust`, `close`, `list`, `clearProfile`, `reportProfiles`, `reportStatus`, `stopLocalServer`.
- **`vcs` (9)**: `pull`, `refreshStatus`, `listRefs`, `createWorktree`, `removeWorktree`, `createRef`, `switchRef`, `init`, `refreshBranch`.
- **`scheduledTasks` (8)**: `subscribe` *(stream)*, `upsert`, `setEnabled`, `delete`, `runNow`, `rotateWebhookToken`, `listWebhookDeliveries`, `getWebhookDelivery`.
- **`terminal` (7)**: `open`, `attach` *(stream)*, `observe` *(stream)*, `write`, `resize`, `clear`, `close`.
- **`workspace` (6)**: `listFolders`, `scanFolders`, `taskFolder`, `addTaskFolderRepository`, `layoutCommands`, `approveLayoutCommands`.
- **`mcpGateway` (5)**: `servers`, `serverIcons`, `signIn.start`, `signIn.complete`, `signOut`.
- **`mcpApps` (4)**: `callTool`, `toolInfo`, `readResource`, `updateModelContext`.
- **`threadHandoff` (4)**: `options`, `start`, `cancel`, `adopt`.
- **`git` (3)**: `runStackedAction` *(stream)*, `resolvePullRequest`, `preparePullRequestThread`.
- **`homeWidgets` (3)**: `subscribe` *(stream)*, `delete`, `applyEdits`.
- **`projectClone` (3)**: `start`, `cancel`, `retry`.
- **`review` (3)**: `getBranchCommits`, `getDiffPreview`, `getDiffFileContents`.
- **`agentSessions` (2)**: `scan`, `import`.
- **`assets` (2)**: `createUrl`, `persistChatAttachments`.
- **`attachments` (2)**: `createUploadUrl`, `delete`.
- **`cloud` (2)**: `getRelayClientStatus`, `installRelayClient` *(stream)*.
- **`filesystem` (2)**: `browse`, `getMetadata`.
- **`guestShare` (2)**: `create`, `list`.
- **`secrets` (2)**: `answerRequest`, `storePasted`.
- **`tools` (2)**: `list`, `agentMcpServers`.
- **`agentFeedback` (1)**: `answerRequest`.
- **`shell` (1)**: `openInEditor`.
- **`threads` (1)**: `moveWorkspace`.
- **`worktreeSetup` (1)**: `cancel`.

*(Note: Total streaming RPCs = 35: 13 root subscriptions + 17 namespaced methods marked `*(stream)*` above + 5 orchestration streams — matching `t3code`'s 35 `stream: true` declarations.)*

### 5.3 Typed HTTP REST API (74 Endpoints)
- **`metadata` (1)**: `GET /.well-known/t3/environment` (alias `/.well-known/ferro-studio/environment` optional in gateway).
- **`auth` (11)**: `GET /api/auth/session`, `POST /api/auth/browser-session`, `POST /oauth/token`, `POST /api/auth/websocket-ticket`, `POST /api/auth/websocket-ticket/:use`, `POST /api/auth/pairing-token`, `POST /api/auth/pairing-links/revoke`, `POST /api/auth/clients/revoke`, `POST /api/auth/connect-devices/approve`, `POST /api/auth/connect-devices/revoke`, `POST /api/auth/clients/revoke-others`.
- **`mcpOAuth` (9)**: `GET /.well-known/oauth-protected-resource`, `GET /.well-known/oauth-protected-resource/mcp`, `GET /.well-known/oauth-authorization-server`, `POST /oauth/mcp/register`, `GET /oauth/mcp/authorize`, `POST /oauth/mcp/approval`, `POST /oauth/mcp/decision`, `POST /oauth/mcp/token`, `POST /oauth/mcp/revoke`.
- **`orchestration` (5)** *(requires `x-ferro-orchestration-protocol: 2` / compat `x-t3-orchestration-protocol: 2`)*: `GET /api/orchestration/shell` (accepts `resumeFrom` + `eventLogId` -> returns snapshot or `resumable`), `GET /api/orchestration/threads/:threadId`, `GET /api/orchestration/threads/:threadId/transcript`, `GET /api/orchestration/threads/:threadId/bounded`, `GET /api/orchestration/threads/:threadId/history`.
- **`projects` (2)**: `GET /api/projects`, `POST /api/projects/mutate`.
- **`pullRequests` (1)**: `POST /api/pull-requests/diff`.
- **`preview` (1)**: `POST /api/preview/open` (accepts `http:`/`https:` URLs only, max 2048 chars).
- **`voice` (28)**: `GET /api/voice/synthesis/:provider/models`, `POST /api/voice/synthesis/:provider/stream`, `POST /api/voice/synthesis/timings`, `POST /api/voice/synthesis/math`, `POST /api/voice/synthesis/local/{prepare,models/download,models/cancel,models/link,models/remove}`, `GET /api/voice/cloud/keys`, `POST /api/voice/cloud/:provider/key`, `POST /api/voice/cloud/openrouter/{sign-in,sign-in/code,sign-in/status}`, `GET /api/voice/cloud/openrouter/callback`, `GET /api/voice/cloud/openrouter/models`, `POST /api/voice/cloud/:provider/transcribe`, `GET /api/voice/status`, `POST /api/voice/models/{prepare,unload,download,select,cancel,remove,link}`, `GET /api/voice/models`, `POST /api/voice/acceleration`, `POST /api/voice/model-unload-timeout`, `POST /api/voice/transcribe`, `POST /api/voice/post-process`.
- **`connect` (9)**: `POST /api/connect/{link-proof,relay-config,reachability,unlink,preferences,live-activity-preference}`, `GET /api/connect/link-state`, `POST /api/ferro-connect/health`, `POST /api/ferro-connect/mint-credential` *(mirroring `/api/t3-connect/*`)*.
- **`peerLink` (1)**: `POST /api/peer-link/client-pairing`.
- **`webhooks` (4)**: `POST|PUT|PATCH|GET /api/hooks/:hookId/:token` (redacted `token`, verifies optional HMAC signature on raw bytes, returns `202 { deliveryId }`).

### 5.4 Raw Router Routes (25) & MCP Server Endpoint (1)
- WebSocket RPC: `GET /ws`
- Voice streams: `GET /ws/voice`, `GET /api/voice/synthesis/audio`
- Assets & Uploads: `GET /api/assets/*` (signed URL, ETag, `206` byte ranges, strict CSP sandbox for HTML/SVG/XML, `nosniff`, canonical path recheck), `POST /api/attachments/upload/*` (signed token, `> 50 MiB` direct-route only, `Content-Length` match required)
- Observability & Readiness: `POST /api/observability/v1/traces` (`orchestration:operate`), `GET /.well-known/ferro-studio/desktop-readiness` (HMAC challenge proof)
- Guest Shares (10): `POST /api/guest/redeem`, `POST /api/guest/messages`, `GET /api/guest/{stream,session,render,item,history,command-output,attachment,media}`
- Peer-Link Thread Relay (3): `GET /api/links/thread/{stream,history,item}`
- Proxies & Tunnels: `* /api/device-hub/*`, `* /mcp/up/*`, `GET /api/preview/tunnel`
- OAuth Callback: `GET /callback`
- SPA/Static Catch-All: `GET *` (immutable asset compression cache `zstd`/`br`/`gzip`/`deflate`, `frame-ancestors 'none'`, `X-Frame-Options: DENY`)
- **MCP Endpoint (1)**: `POST|GET|DELETE /mcp` (Streamable HTTP MCP server; rejects browser `Origin` with `403`, enforces `Mcp-Mode-Limit` / `T3-Mode-Limit` ceiling header).

### 5.5 HTTP Middleware Defaults
- Default body limit: `1 MiB` (`API_MAX_BODY_BYTES`). Voice/upload routes override explicitly.
- Compression: `zstd`, `br`, `gzip`, `deflate` (`minSize = 512 B`). In-memory payloads `<= 64 KiB` compress synchronously to avoid thread-pool stalls.
- CORS: Packaged/originless serves non-credentialed wildcard; dev mode allows explicit dev origins + native renderer origins (`ferro-studio://app`) with credentials. `/mcp` and `/mcp/up/*` bypass browser CORS entirely.
- Signed URL paths redact bearer token segments from spans and request logs.

---

## 6. Client-Runtime Sync Engine (`@ferro/client-sync@1`)

Pure-Ferro client state & synchronization module reusable across desktop, TUI, CLI, and remote companion clients:

- **Single Connection Supervisor**: Only `ConnectionSupervisor` retries transports. Exponential backoff `1,000 ms` -> `300,000 ms`, resetting after `30,000 ms` connected. Approval-pending retries stay at `4,000 ms` for up to `150` attempts (10 minutes).
- **Liveness & Fast Resume**: Establishment timeout `15 s`; sync timeout `75 s`. On resume from sleep, send probe immediately; check host via fresh HTTP after `500 ms` silence; race replacement connection after `150 ms` on stale sockets. Unanswered request check triggers probe after `1 s`. Better-route discovery runs every `60 s` with `5 min` cooldown on failed upgrades and `30 min` max backoff on dead routes.
- **Snapshot + Delta Catch-Up**: On connect/reconnect, request `/api/orchestration/shell?resumeFrom=<seq>&eventLogId=<id>`. If `resumable`, subscribe for deltas; otherwise atomically replace shell state and update `(sequence, eventLogId)`. Preserve loaded thread history pages when refreshing the latest window.
- **Optimistic Updates & Zero Mutation Replay**: Pending sends live in `thread_outbox` with client `CommandId`. Disconnected edits and drafts persist locally. Mutations are **never** auto-replayed after ambiguous transport drops; user/UI reconciles against receipt status or explicit retry.
- **Offline & Background Discipline**: Disconnect preserves drafts, credentials, and caches; explicit environment removal clears them. Background reads use bounded HTTP instead of keeping WebSocket subscriptions (and provider sessions) alive. `alwaysOn: false` hosts are excluded from fleet waits.

---

## 7. Auth, Pairing, Scopes, RBAC & Rate Limiting (`@ferro/auth@1`)

### 7.1 Auth Policies & Session Methods
- **Policies**: `desktop-managed-local`, `loopback-browser`, `remote-reachable`, `unsafe-no-auth`.
- **Bootstrap**: `desktop-bootstrap` (one-time FD/secret), `one-time-token`.
- **Session Methods**: `browser-session-cookie`, `bearer-access-token`, `dpop-access-token`.
- **Token Exchange** (`POST /oauth/token`): `urn:ietf:params:oauth:grant-type:token-exchange` exchanging `environment-bootstrap` or renewing a DPoP-bound `access_token`.

### 7.2 Scopes & Default-Deny Authorization (17 Grantable + 1 Retired)
Grantable scopes:
`orchestration:read`, `orchestration:operate`, `settings:write`, `providers:manage`, `environment:maintain`, `preview:operate`, `diagnostics:read`, `source-control:write`, `terminal:read`, `terminal:operate`, `filesystem:read`, `filesystem:write`, `access:read`, `access:write`, `relay:read`, `relay:write`, `relay:configure`.
Retired compatibility scope: `review:write` (decoded on legacy tokens, grants zero access).

Key invariants:
- Exhaustive compile-time map `required_scope_for_rpc(method)` guarantees zero unguarded RPCs.
- Narrowing only: exchange never expands grants; empty grant intersection rejects before consuming a pairing link.
- Delegation requires `access:write` **plus every delegated scope** (e.g., `guestShare.create` requires `access:write` + `orchestration:read`; `peerLinks.pairLink` requires `access:write` + target `mcpClientScopes`).
- Dynamic payload checks: `server.updateSettings` with provider instance mutation adds `providers:manage`; secret references require `providers:manage`; `assets.createUrl` on workspace files requires `filesystem:read`; `git.preparePullRequestThread` in worktree mode adds `orchestration:operate`; saving project scripts requires `settings:write` + `orchestration:operate`.
- **DPoP (ES256 / P-256)**: `typ: "dpop+jwt"`, `alg: "ES256"`, max clock skew `300 s`. Verifies `htm`, `htu`, `jti`, `iat`, `ath`, key thumbprint. Replay markers (`dpop-proof-<sha256(thumbprint:jti)>`) stored in secret store. Invalid DPoP **never** falls back to bearer.
- **Session TTLs**: Renewable pairing access token `1 hour` (sliding window `30 days`); Connect session deterministic per device `3000–3600 s` (`3600 - (hash(thumbprint) % 601)`); MCP client token `30 days` (audience restricted to `/mcp` + peer routes); peer link renewal step `1 day`.
- **WebSocket Tickets**: Minted via `POST /api/auth/websocket-ticket/:use` (`rpc` vs `media`) so the DPoP `htu` covers the path segment and prevents ticket confusion.
- **Pairing Codes**: 12 chars from unambiguous alphabet `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`. MCP approval codes carry access prefix: `READ-`, `SUPERVISED-`, `EDITS-`, `AUTO-`, `FULL-`.
- **Non-Standard Principals**: Guest shares never authorize RPC/WS/MCP; closing/replacing/archiving immediately invalidates every guest token. Layout commands require exact-text human approval via a `terminal:operate` client. Outside MCP uses PKCE + stateless registration + `Mcp-Mode-Limit`.

### 7.3 Rate Limiting & Guardrails
- **Webhook Ingress**: `60 requests/minute` per hook (`WEBHOOK_RATE_LIMIT_PER_MINUTE = 60`), returning HTTP `429`, `Retry-After: 60`, `{ "error": "rate_limited" }`.
- **Payload Caps**: Default JSON/API body `1 MiB`; relayed attachment upload `50 MiB`; oversized uploads accepted only on verified direct routes.
- **Replay & Brute-Force Protection**: Pairing links are single-use atomic consumes; DPoP `jti` markers reject replays; `scheduled_task_webhook_replay_keys` reject duplicate deliveries.

---

## 8. CLI, Flags, Environment Variables, Layout & Observability

### 8.1 CLI Surface (`ferro-studio`)
All commands emit deterministic `--json` (`schema_version: 1`) with `file:line:col` spans on errors.
- **Public subcommands (26)**: default (`ferro-studio`), `help`, `serve`, `app`, `pair`, `auth`, `environment`, `mcp`, `browser`, `project`, `thread`, `usage`, `feedback`, `workflow`, `up`, `status`, `service`, `update`, `install`, `uninstall`, `theme`, `trace`, `doctor`, `policy`, `triage`, `connect` (when cloud config present).
- **Internal subcommands (8)**: `start`, `acp-mcp-bridge`, `acp-mcp-call`, `__service-launcher`, `__claude-history`, `__speech-worker`, `__ssh-helper`, `__service-preflight`.
- **Shared server flags**: `--mode <desktop|web>`, `--port <1..65535>` (default `3773`), `--host`, `--base-dir` (`FERRO_STUDIO_HOME`), positional `[cwd]`, `--dev-url`, `--no-browser`, `--bootstrap-fd`, `--auto-bootstrap-project-from-cwd`, `--log-websocket-events` (`--log-ws-events`), `--tailscale-serve`, `--tailscale-serve-port` (default `443`), `--lan`.

### 8.2 Environment Variable Mapping (`T3CODE_*` -> `FERRO_STUDIO_*`, All 68 Variables)

| Category | Canonical `FERRO_STUDIO_*` Variable | Legacy `T3CODE_*` Equivalent |
| :--- | :--- | :--- |
| Core / Server (26) | `FERRO_STUDIO_HOME`, `FERRO_STUDIO_MODE`, `FERRO_STUDIO_PORT`, `FERRO_STUDIO_PORT_DISCOVERY`, `FERRO_STUDIO_HOST`, `FERRO_STUDIO_HOST_ID`, `FERRO_STUDIO_LAN`, `FERRO_STUDIO_NO_BROWSER`, `FERRO_STUDIO_AUTO_BOOTSTRAP_PROJECT_FROM_CWD`, `FERRO_STUDIO_BOOTSTRAP_FD`, `FERRO_STUDIO_PROTECT`, `FERRO_STUDIO_VERSION`, `FERRO_STUDIO_FEATURE_FLAGS`, `FERRO_STUDIO_DEV_AUTH_TOKEN`, `FERRO_STUDIO_DEV_ALLOWED_ORIGINS`, `FERRO_STUDIO_DEV_MANAGED_POLICY_PATH`, `FERRO_STUDIO_ENVIRONMENT_LABEL`, `FERRO_STUDIO_ENVIRONMENT_MACHINE_KIND`, `FERRO_STUDIO_INSTALL_BIN_DIR`, `FERRO_STUDIO_CLI_PATH`, `FERRO_STUDIO_NPM_LAUNCHER_PATH`, `FERRO_STUDIO_REPOSITORY_URL`, `FERRO_STUDIO_WORKTREE_PATH`, `FERRO_STUDIO_WORKFLOWS`, `FERRO_STUDIO_THREAD_ID`, `FERRO_STUDIO_TERMINAL_SHELL` | Identical suffix with `T3CODE_` prefix |
| Desktop / SSH / Connect (12) | `FERRO_STUDIO_DESKTOP_CLI_LAUNCHER`, `FERRO_STUDIO_DESKTOP_HOST_SCOPE`, `FERRO_STUDIO_DESKTOP_SHELL_DISCOVERY_PENDING`, `FERRO_STUDIO_HOSTED_APP_URL`, `FERRO_STUDIO_RELAY_URL`, `FERRO_STUDIO_TAILSCALE_SERVE`, `FERRO_STUDIO_TAILSCALE_SERVE_PORT`, `FERRO_STUDIO_CLERK_CLI_OAUTH_CLIENT_ID`, `FERRO_STUDIO_CLERK_PUBLISHABLE_KEY`, `FERRO_STUDIO_SERVER_BROWSER_SANDBOX`, `FERRO_STUDIO_RESOURCE_MONITOR_PATH`, `FERRO_STUDIO_AGENT_SCOPE_UNIT` | Identical suffix with `T3CODE_` prefix |
| Providers / MCP / Git (8) | `FERRO_STUDIO_CLAUDE_CLI`, `FERRO_STUDIO_CODEX_LAUNCH_ARGS`, `FERRO_STUDIO_CODEX_LAUNCH_ARGS_ENV`, `FERRO_STUDIO_ANTIGRAVITY_SHARED_PROCESS`, `FERRO_STUDIO_GIT_PRESERVE_ASKPASS`, `FERRO_STUDIO_MCP_SERVER`, `FERRO_STUDIO_MCP_WEBHOOK_ALLOWED_HOSTS`, `FERRO_STUDIO_PROVIDER_COMMIT_BATCHING` | Identical suffix with `T3CODE_` prefix |
| Logging / Tracing / OTLP (22) | `FERRO_STUDIO_LOG_LEVEL`, `FERRO_STUDIO_LOG_WS_EVENTS`, `FERRO_STUDIO_DEBUG_HISTORY_READS`, `FERRO_STUDIO_STARTUP_PROFILE_DIR`, `FERRO_STUDIO_TRACE_FILE`, `FERRO_STUDIO_TRACE_MIN_LEVEL`, `FERRO_STUDIO_TRACE_TIMING_ENABLED`, `FERRO_STUDIO_TRACE_BATCH_WINDOW_MS`, `FERRO_STUDIO_TRACE_MAX_BYTES`, `FERRO_STUDIO_TRACE_MAX_FILES`, `FERRO_STUDIO_OTLP_TRACES_URL`, `FERRO_STUDIO_OTLP_METRICS_URL`, `FERRO_STUDIO_OTLP_LOGS_URL`, `FERRO_STUDIO_OTLP_HEADERS`, `FERRO_STUDIO_OTLP_PROTOCOL`, `FERRO_STUDIO_OTLP_EXPORT_INTERVAL_MS`, `FERRO_STUDIO_RELAY_CLIENT_OTLP_TRACES_URL`, `FERRO_STUDIO_RELAY_CLIENT_OTLP_TRACES_TOKEN`, `FERRO_STUDIO_RELAY_CLIENT_OTLP_TRACES_DATASET`, `FERRO_STUDIO_TELEMETRY_HOST`, `FERRO_STUDIO_TELEMETRY_FLUSH_BATCH_SIZE`, `FERRO_STUDIO_TELEMETRY_MAX_BUFFERED_EVENTS` | Identical suffix with `T3CODE_` prefix |

Standard OTel vars: `OTEL_RESOURCE_ATTRIBUTES`, `FERRO_STUDIO_OTEL_SDK_DISABLED` (compat: `T3CODE_OTEL_SDK_DISABLED`). `FERRO_STUDIO_*` takes precedence; legacy `T3CODE_*` is read only when explicitly opted into compatibility import mode.

### 8.3 Directory Layout (`~/.ferro-ai-studio/` & XDG)
Base directory resolves in order: `--base-dir` -> `FERRO_STUDIO_HOME` -> `$XDG_DATA_HOME/ferro-ai-studio` (on Linux when set) -> `~/.ferro-ai-studio`. `stateDir` is `<baseDir>/dev` when running with `--dev-url` and no explicit base dir, otherwise `<baseDir>/userdata` (`chmod 0o700`).
- `<stateDir>/statev2.sqlite` (`-wal`, `-shm`)
- `<stateDir>/settings.json`, `<stateDir>/keybindings.json`
- `<stateDir>/themes/`, `<stateDir>/attachments/` (stale pending uploads swept on startup), `<stateDir>/browser-artifacts/`
- `<stateDir>/logs/server.trace.ndjson`, `event-loop-stalls.ndjson`, `provider/events.log`, `terminals/`
- `<stateDir>/secrets/` (DPoP replay markers, server keys, OS fallback metadata)
- `<stateDir>/anonymous-id`, `<stateDir>/environment-id`, `<stateDir>/server-runtime.json`
- `<baseDir>/caches/worktree-checkouts/`, `<baseDir>/worktrees/`, `<baseDir>/workflows/`

### 8.4 Observability, Tracing & Metrics
- **Local Trace Log**: Always enabled (`server.trace.ndjson`, default `10 MiB × 10` files, `200 ms` batch flush). Event-loop stalls `> 2 s` emit `server.eventLoop.stall` spans and write `event-loop-stalls.ndjson`. Routine successful spans `< 10 ms` sample ~`1/256` at `Info+` (full traces at `Debug`). Summarized offline via `ferro-studio trace summary`.
- **OTLP Export**: Service name `ferro-studio-server`, `service.namespace = "ferro-ai-studio"`, `service.runtime = "ferro-studio"`. Implements `@ferro/telemetry@1` (`Noop`, `RingJsonl`, `OtlpJson`).
- **Heap Diagnostics**: `SIGUSR2` writes `<stateDir>/logs/server-<pid>-<timestamp>.heapsnapshot`.
- **Metrics Catalog (27 metrics)**:
  - RPC: `ferro_studio_rpc_requests_total`, `ferro_studio_rpc_request_duration`
  - Orchestration: `ferro_studio_orchestration_commands_total`, `ferro_studio_orchestration_command_duration`, `ferro_studio_orchestration_effect_claims_total`, `ferro_studio_orchestration_effect_queue_wait`, `ferro_studio_runs_total`, `ferro_studio_run_duration`, `ferro_studio_run_queue_wait`
  - Providers/Git/Terminal: `ferro_studio_provider_sessions_total`, `ferro_studio_provider_turns_total`, `ferro_studio_provider_turn_duration`, `ferro_studio_git_commands_total`, `ferro_studio_git_command_duration`, `ferro_studio_terminal_sessions_total`
  - Webhooks/Secrets/OTLP: `ferro_studio_webhook_deliveries_total`, `ferro_studio_webhook_delivery_duration`, `ferro_studio_webhook_held_delay`, `ferro_studio_webhook_runs_total`, `ferro_studio_secret_requests_total`, `ferro_studio_secret_refs_consumed_total`, `ferro_studio_otlp_export_attempt_failures_total`
  - Process Gauges: `ferro_studio_server_resident_bytes`, `ferro_studio_server_heap_used_bytes`, `ferro_studio_server_cpu_utilization`, `ferro_studio_server_event_loop_utilization`, `ferro_studio_server_event_loop_delay_max`

---

## 9. Shared Foundation Modules (`packages/shared` -> `src/shared/`)

Maps all 221 explicit subpath exports of `t3code`'s `packages/shared` (no barrel exports) into clean pure-Ferro micro-modules:

| `packages/shared` Group | Pure-Ferro Module (`src/shared/`) | Exact Responsibility & Reuse |
| :--- | :--- | :--- |
| Concurrency (`KeyedLock`, `KeyedCoalescingWorker`, `DrainableWorker`, `Quiescence`) | `shared/concurrency/` | FIFO non-reentrant per-key lock (`active_keys`, `with_lock`), per-key coalescing worker (`merge`, `enqueue`, `drain_key`, `flush_key`), isolated fault-tolerant drainable worker, zero-overhead `Quiescence` test settling hook built on `std.sync`/`Channel`/`Atomic`. |
| Crypto & Auth (`dpop`, `relaySigning`, `telemetryId`, `oauthScope`) | `shared/auth_crypto/` | ES256/P-256 DPoP JWT verifier (`DPOP_MAX_CLOCK_SKEW_SECONDS = 300`, `normalize_dpop_htu`, backed by host `CryptoProvider` FFI), `stable_stringify`, SHA-256 `hash_telemetry_id` (via `std.crypto`), OAuth scope encoding, pairing code parsing. |
| Paths & Atomic IO (`path`, `atomicWrite`, `symlink`) | `shared/fs_path/` | Cross-platform normalization, Windows drive/Git Bash/WSL share handling, NTLM UNC network-path guard, `workspace_relative_file_path` traversal guard, Latin diacritic/search folding, NFC basename, shell-quoted pasted path unquoting, `write_file_string_atomically` (symlink resolution, `0o600` mode preservation, `1 MiB` streaming writes, file + parent dir `fsync`, bounded 20×100 ms Windows lock retry). |
| SQLite Client (`nodeSqliteClient`) | `shared/sqlite_bridge/` | Pure-Ferro typed query builder + reader/writer thread pool contract backed by host `-lsqlite3` FFI provider. |
| Wire & Orchestration Helpers (`orchestrationV2*`, `socketFrameParts`) | `shared/wire/` | Compact ID table coding, shell wire deltas, deduped body packing, bounded snapshot shaping, timeline folding, large WS frame splitting/reassembly. |
| Observability (`observability`, `otelEnvironment`, `telemetryScrub`, `routineSpan`) | `shared/telemetry/` | Span sampling (~1/256 routine `< 10 ms`), URL query-param redaction, secret scrubbing, OTel resource attributes. |
| Formatting, Parsing & Runtime (`formatBytes`, `usageFormat`, `pinOrderKey`, `semver`, `url`, `cliArgs`, `markdown*`, `toolOutput`) | `shared/util/` | Human byte/usage formatting, fractional lexicographic `pin_order_key`, SemVer comparison, CLI arg tokenization, Markdown stream block parsing, diff/grep/command output shaping. |

---

## 10. Requirements & Verifiable Acceptance Criteria

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `CORE-001` | Pure-Ferro 3-binary build | `ferro check --json .` and `ferro test .` pass with zero `extern fn` outside `providers/` (`ferro-architect governance --json` reports zero `G001`–`G004` violations). |
| `CORE-002` | Zero vtables & strict typing | Every `@ferro/*@1` contract uses static `trait`/`impl` dispatch with monomorphized generics and zero untyped maps in public contracts. |
| `CORE-003` | Cross-namespace string safety | Zero `pub const X: str` exported across namespaces; all shared string literals exported via `pub fn name() -> str`. |
| `CORE-004` | Branded entity IDs | All 29 ID types are distinct newtype structs; tests verify cross-ID assignment fails compilation and blank IDs fail decoding. |
| `CORE-005` | Single-writer SQLite WAL + FTS5 | Opens `<stateDir>/statev2.sqlite` with all required PRAGMAs (`WAL`, `busy_timeout=5000`, `foreign_keys=ON`, `synchronous=NORMAL`, `auto_vacuum=INCREMENTAL`, `journal_size_limit=128 MiB`) and passes concurrent read+write stress tests with zero `SQLITE_BUSY` failures. |
| `CORE-006` | Complete schema & triggers | All 71 active tables (including both FTS5 virtual tables) and 13 triggers exist after fresh migration; trigger-maintained count and ordinal bucket tables stay exact under insert/update/delete fuzzing. |
| `CORE-007` | Atomic commit + post-commit notify | Forced crash mid-transaction leaves zero partial event/projection/receipt/outbox rows; subscribers never observe uncommitted sequences. |
| `CORE-008` | Idempotent command receipts | Re-submitting any of the 60 commands with an identical `command_id` returns the stored receipt without duplicate events or side effects. |
| `CORE-009` | All 60 orchestration commands | Every command in Section 4.2 decodes, validates preconditions, commits atomically, and emits exact domain events or typed `DispatchCommandError`. |
| `CORE-010` | All 27 stored events | All 24 domain events + 3 project events serialize/deserialize identically with full envelope metadata and remain backward-decodable. |
| `CORE-011` | Per-thread ordered effect worker | Concurrent effects for thread `T` execute strictly FIFO; a hung provider call on `T` does not delay `thread.stop`/`run.interrupt` or effects on thread `U`. |
| `CORE-012` | Outbox crash recovery | Restarting server with leased in-flight effects retires lost-process leases cleanly and preserves turn/checkpoint invariants. |
| `CORE-013` | Event log pruning & `eventLogId` | Pruner deletes covered events older than 24 h in `50`-row batches while retaining `promptSequence` anchors; DB restore generates new `eventLogId` triggering client resync. |
| `CORE-014` | Deleted thread purge | `thread.delete` creates `"Deleted thread"` tombstone and purges all 11 content tables while retaining checkpoint/usage metadata until cleanup. |
| `CORE-015` | Step & compacted output retention | Idle deferred steps expire at 2 d (subagent) / 30 d (thread), protecting side chats, run-fork sources, pending merge-backs, and active runs; compacted tool outputs `>= 4 KiB` expire at 2 d. |
| `CORE-016` | Real RFC 6455 WS server | Native host adapter passes RFC 6455 handshake, fragmentation, masking, ping/pong, close-frame, and `perMessageDeflate` conformance tests (zero use of `std.ws`). |
| `CORE-017` | Protocol version gating | `/ws` upgrades without `orchestrationProtocol=2` fail with HTTP `426` and structured `orchestration_protocol_incompatible` JSON. |
| `CORE-018` | Heartbeat & flow control | Idle sockets receive `{"_tag":"Pong"}` every `20 s`; `ackWindow` enforces stream backpressure; `frameParts` round-trips frames `> 1 MiB` intact. |
| `CORE-019` | Full 285-method WS RPC parity | All 23 orchestration + 262 environment RPCs (35 streaming) register in compile-time router with exact authorization scope entries. |
| `CORE-020` | Full 74-endpoint HTTP API parity | All 74 REST endpoints across 11 groups serve validated typed JSON/binary responses with exact status codes and error envelopes. |
| `CORE-021` | Raw HTTP/SSE/MCP routes | All 25 raw router routes plus `/mcp` Streamable HTTP serve correctly; `/mcp` rejects any browser `Origin` with HTTP `403`. |
| `CORE-022` | Asset sandbox & path safety | `/api/assets/*` enforces canonical path containment, `nosniff`, HTML/SVG/XML CSP sandbox, ETag `304`, and `206` byte ranges; `write_file` refuses symlink escapes outside workspace root. |
| `CORE-023` | Signed upload constraints | `/api/attachments/upload/*` validates signed token & exact `Content-Length`; rejects uploads `> 50 MiB` on non-direct relayed routes with HTTP `413`. |
| `CORE-024` | Client sync supervisor | `ConnectionSupervisor` executes exact retry ladder (`1s` -> `300s`), `30s` reset, `4s×150` approval retries, `500ms` silent check, `150ms` resume replacement, and zero automatic mutation replay. |
| `CORE-025` | Shell & thread delta replay | Reconnect with valid `(resumeFrom, eventLogId)` returns `resumable` and replays missed deltas without full snapshot; mismatched `eventLogId` forces atomic resync. |
| `CORE-026` | Background HTTP discipline | Inactive thread refreshes use bounded HTTP endpoints and never open persistent WS subscriptions that keep providers alive. |
| `CORE-027` | Default-deny RBAC middleware | Compile-time exhaustive check fails build if any WS RPC lacks an entry in `required_scope_for_rpc`; runtime tests deny missing scopes with structured `403`/`insufficient_scope`. |
| `CORE-028` | Scope narrowing & delegation | Token exchange never expands scopes or accepts retired `review:write`; pairing/delegation fails if caller lacks `access:write` + every delegated scope. |
| `CORE-029` | Dynamic payload authorization | `server.updateSettings` provider edits and secret references require `providers:manage`; workspace asset URLs require `filesystem:read`; project scripts require `settings:write` + `orchestration:operate`. |
| `CORE-030` | ES256 DPoP verification | Rejects expired/skewed (`> 300 s`), mismatched `htm`/`htu`/`ath`/thumbprint, and replayed `jti` proofs; never falls back to bearer auth. |
| `CORE-031` | Session TTLs & ticket separation | Pairing tokens expire at `1 h` (30 d window); Connect sessions use deterministic `3000–3600 s` TTL; `rpc` WS tickets are rejected on `media` routes and vice versa. |
| `CORE-032` | Pairing code & guest isolation | 12-char unambiguous pairing codes (`READ-`/`SUPERVISED-`/`EDITS-`/`AUTO-`/`FULL-`) work once; guest tokens never authorize RPC/WS/MCP and invalidate immediately on share close. |
| `CORE-033` | Webhook rate limit & replay guard | Hook ingress enforces `60 req/min` (`429` + `Retry-After: 60`), verifies optional raw-body HMAC signature, deduplicates replay keys, and returns `202 { deliveryId }`. |
| `CORE-034` | Complete CLI parity | All 26 public + 8 internal subcommands and 13 shared flags execute with deterministic `schema_version: 1` `--json` output and zero secret leaks. |
| `CORE-035` | Env var & XDG layout | All 68 `FERRO_STUDIO_*` env vars parse cleanly; base dir resolves `--base-dir` -> `FERRO_STUDIO_HOME` -> XDG -> `~/.ferro-ai-studio`; `stateDir` enforces `chmod 0o700`. |
| `CORE-036` | Local trace & stall monitor | Always writes `server.trace.ndjson` (`10 MiB × 10` rotation), samples routine `< 10 ms` spans ~`1/256` at `Info+`, and emits `event-loop-stalls.ndjson` for stalls `> 2 s`. |
| `CORE-037` | OTLP & metrics parity | Exports all 27 `ferro_studio_*` metrics and traces with `FERRO_STUDIO_OTLP_*` precedence and `redactingEveryUrlParam` safety. |
| `CORE-038` | Heap snapshot trigger | `SIGUSR2` writes `<stateDir>/logs/server-<pid>-<ts>.heapsnapshot` cleanly without crashing the server. |
| `CORE-039` | Atomic file writes | `write_file_string_atomically` preserves symlink target, enforces `0o600` on new files, `fsync`s file + dir, and retries Windows rename locks bounded `20×100 ms`. |
| `CORE-040` | Cross-platform path safety | Blocks UNC/NTLM network paths (`\\`, `//`) from agent inputs, normalizes Git Bash `/c/...` and WSL shares, folds Latin diacritics, and blocks `..` traversal. |
| `CORE-041` | Zero-fork filesystem walks | Repository directory scans and watcher diffs invoke `std.sys.Fs` / OS watcher FFI exclusively with zero `find`/`ls` subprocesses. |
| `CORE-042` | Lockfile integrity gate | `ferro-architect verify --json` verifies `schema_version: 1`, FIPS 180-4 SHA-256 digests, and allowlisted `link_flags` on every CI build. |
| `CORE-043` | Zero secret leakage | Adversarial tests inject canary API keys/tokens across logs, events, trace spans, error messages, and CLI JSON and verify zero raw occurrence. |
| `CORE-044` | FTS5 + CJK search accuracy | Search returns ranked matches across ASCII, accented Latin, and CJK text within thread/project scope, honoring deletion tombstones immediately. |
| `CORE-045` | Turn completion & checkpoint barrier | Commands dispatched while checkpoint capture is pending wait cleanly behind capture commit; failed rollbacks leave workspace files untouched. |
| `CORE-046` | Non-regression perf budgets | Compile time, binary size (`ferro-ai-studio-core`), idle RSS, SQLite p99 commit latency, and WS echo latency stay within pinned CI budgets. |
| `CORE-047` | Compression & CORS hygiene | JSON payloads `<= 64 KiB` compress synchronously; immutable assets cache encoded bytes; SPA HTML sends `frame-ancestors 'none'` and `X-Frame-Options: DENY`. |
| `CORE-048` | Clean branding & naming | All user-facing strings, identifiers, paths, and contracts use **Ferro AI Studio** (`ferro_studio_*`, `FERRO_STUDIO_*`, `ferro-studio://`) with zero forbidden catalog names or unresolved placeholders. |
