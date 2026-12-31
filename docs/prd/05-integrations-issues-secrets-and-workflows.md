# PRD 05 — Integrations: Issue Trackers, Secrets & Workflows

**Product:** Ferro AI Studio (pure-Ferro ecosystem; Workshop-aligned naming)
**Status:** Specification Ready for Implementation
**Traceability Prefix:** `INT-001` – `INT-044`
**SPI Contracts:** `@ferro/issue-tracker@1`, `@ferro/secret-provider@1`, `@ferro/secret-store@1`, `@ferro/workflow-runtime@1`, `@ferro/roadmap-provider@1`, `@ferro/notification-sink@1`
**Source Baseline:** `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` + `ferro` `0.2.0` / `ferro-plugger` `0.2.0`

---

## 1. Purpose & Architectural Position

This PRD specifies the complete integrations plane for **Ferro AI Studio**:
1. Unified **Issue Tracker** subsystem (`@ferro/issue-tracker@1`) covering both git-host trackers and standalone trackers (**Linear** and **Jira Cloud**), including multi-account credentials, project bindings, issue-to-thread linking, and ADF/Markdown safety.
2. Unified **Secret Provider & OS Keychain** subsystem (`@ferro/secret-provider@1` + real OS-backed `@ferro/secret-store@1`) covering `secret-provider-core`, `secret-provider-definitions`, `secret-provider-onepassword` (`op`), one-use in-chat secret request cards, scoped injection, and the zero-leak redaction pipeline.
3. Durable **Workflow Engine, Scheduled Tasks, Webhooks & Lifecycle Hooks** subsystem covering step execution, pools, signals/waits, triggers, webhook ingress/dedupe/rate-limiting, setup/teardown settlement scripts, and execution guardrails.

### 1.1 Grounded Ecosystem Gaps Addressed

| Gap in Baseline / Ecosystem | Grounded Reality | Ferro AI Studio Target Design |
| :--- | :--- | :--- |
| `ferro-plugger` `@ferro/secret-store@1` | Providers (`MacOsKeychainStore`, `LinuxLibsecretStore`, `WinDpapiStore`) are in-memory `Vec<SecretEntry>` adapters today. | Ship real OS FFI backends inside `providers/<os>/secret_store.ferro` (`Security.framework`, `libsecret`, Win32 DPAPI/Credential Manager) with `plugger.lock` SHA-256 verification and `run_secret_store_tck`. |
| `t3code` `apps/server` secret storage | Uses unencrypted `0o600` files in `secretsDir`; OS keychain (`ElectronSafeStorage`) existed only in Electron desktop. | Store secrets encrypted in OS Keychain / Credential Manager by default, with an explicit owner-only `0o600` sealed-file fallback only for headless Linux daemons without D-Bus/libsecret (sealed with a host-bound master key and clearly surfaced as degraded security). |
| `t3code` SCM webhooks | Zero inbound webhook receivers in SCM adapters; webhook ingress exists only in `scheduledTasks`. | Centralize all inbound webhook ingress at `/api/hooks/:hookId/:token` with replay protection, dedupe queue, and `60 req/min` rate limiting, feeding workflows and scheduled tasks uniformly. |
| `ferro/pkg/tls` & `std.ws` | No TLS 1.3 or WebSocket in pure-Ferro stdlib. | Route Linear GraphQL, Jira REST v3, and outbound webhook/relay traffic over the native host TLS/HTTP bridge (`@ferro/http-client@1`). |

### 1.2 Pluggable Integrations & Built-In Defaults (`PRD 00 §4.3`)

Every integration in this domain resolves through the 4-scope `providers.toml` registry (`Checkout` > `Project` > `Environment` > `Device`) and accepts out-of-process MCP/CLI plugin replacements without recompiling Binary 1:

| Seam Contract | Initial Built-In Default(s) | Replaceable Via |
| :--- | :--- | :--- |
| `@ferro/issue-tracker@1` | Linear, Jira Cloud, SCM-hosted issues (GitHub) | Multi-instance registry + MCP/CLI plugin |
| `@ferro/secret-provider@1` | 1Password (`op`), OS Keychain / `libsecret` / DPAPI | Multi-instance registry + MCP/CLI plugin (e.g., Vault, AWS Secrets Manager, SOPS) |
| `@ferro/workflow-runtime@1` | Ferro TOML DAG (`workflows/*.toml`, SQLite outbox, cron, webhooks) | `plugger.lock` + MCP/CLI plugin (e.g., Temporal, GitHub Actions, Dagger) |
| `@ferro/roadmap-provider@1` | Northstar (`refs/heads/northstar-roadmap`, Wiki, Milestones) | Multi-instance registry + MCP/CLI plugin (e.g., GitHub Projects v2, Linear Roadmaps) |
| `@ferro/notification-sink@1` | OS Native Notifications + CoreAudio / Web Audio Chimes | Multi-instance registry + MCP/CLI plugin (e.g., Slack, Discord, `agent-bus`, PagerDuty) |

---

## 2. Issue Tracker Subsystem (`@ferro/issue-tracker@1`)

### 2.1 Pure-Ferro SPI Contract

Contract ID exported as `pub fn issue_tracker_contract_id() -> str { "@ferro/issue-tracker@1" }`. Zero vtables, explicit named types, zero untyped maps.

```ferro
pub fn issue_tracker_contract_id() -> str { "@ferro/issue-tracker@1" }

pub enum IssueTrackerKind {
    GitHub,
    GitLab,
    AzureDevOps,
    Forgejo,
    GitCafe,
    TanStackSource,
    Linear,
    Jira,
}

pub enum IssueFailureReason {
    MissingTool,
    Unauthenticated,
    RateLimited,
    NotFound,
    Failed,
}

pub struct IssueTrackerError {
    pub tracker: IssueTrackerKind,
    pub operation: str,
    pub reason: IssueFailureReason,
    pub detail: str,
    pub retry_at_ms: Option<u64>,
}

pub struct IssueCapabilities {
    pub create: bool,
    pub edit: bool,
    pub comment: bool,
    pub labels: bool,
    pub assignees: bool,
    pub reactions: bool,
    pub templates: bool,
    pub linked_pull_requests: bool,
    pub events: bool,
    pub search: bool,
    pub internal_comments: bool,
}

pub enum IssueInvolvement { All, Assigned, Authored, Mentioned }
pub enum IssueListState { Open, Closed, All }
pub enum IssueListSort { Updated, Created }
pub enum IssueCommentAudience { Public, Internal }

pub struct IssueReactionContent {
    pub kind: ReactionKind, // ThumbsUp | ThumbsDown | Laugh | Hooray | Confused | Heart | Rocket | Eyes
}

pub struct IssueTrackerField {
    pub key: str,
    pub label: str,
    pub placeholder: str,
}

pub struct IssueTrackerCredential {
    pub token: str,
    pub fields: Vec<KeyValuePair>, // e.g., site, email for Jira
}

pub struct StandaloneTrackerProbe {
    pub account: str,
    pub workspace: Option<str>,
    pub scopes: Vec<IssueTrackerScope>, // { key, name }
}

pub trait IssueTracker {
    fn kind(self) -> IssueTrackerKind;
    fn capabilities(self) -> IssueCapabilities;
    fn get_viewer(self, target: ViewerTarget) -> Result<str, IssueTrackerError>;
    fn list_issues(self, req: ListIssuesRequest) -> Result<IssuePage, IssueTrackerError>;
    fn get_issue(self, req: GetIssueRequest) -> Result<IssueDetail, IssueTrackerError>;
    fn get_comments(self, req: GetCommentsRequest) -> Result<IssueCommentsPage, IssueTrackerError>;
    fn create_issue(self, req: CreateIssueRequest) -> Result<IssueCreateResult, IssueTrackerError>;
    fn add_comment(self, req: AddCommentRequest) -> Result<bool, IssueTrackerError>;
    fn update_issue(self, req: UpdateIssueRequest) -> Result<bool, IssueTrackerError>;
    fn set_state(self, req: SetIssueStateRequest) -> Result<bool, IssueTrackerError>;
    fn set_reaction(self, req: SetReactionRequest) -> Result<bool, IssueTrackerError>;
    fn list_templates(self, req: ScopeRequest) -> Result<IssueTemplateList, IssueTrackerError>;
    fn list_candidates(self, req: CandidatesRequest) -> Result<IssueCandidates, IssueTrackerError>;
}

pub trait StandaloneIssueTracker: IssueTracker {
    fn display_name(self) -> str;
    fn canonical_host(self) -> str;
    fn scope_noun(self) -> str;
    fn credential_fields(self) -> Vec<IssueTrackerField>;
    fn parse_issue_url(self, raw_url: str) -> Option<StandaloneIssueLink>; // includes workspace
    fn probe_credential(self, cred: IssueTrackerCredential) -> Result<StandaloneTrackerProbe, IssueTrackerError>;
}
```

### 2.2 Server Registry, Multi-Account Connections & Persistence

- **Unified registry (`IssueTrackerRegistry`):** Serves standalone trackers (`linear`, `jira`) lazily alongside git-host trackers attached to `@ferro/source-control@1` drivers.
- **Account-scoped credential host (`IssueTrackerHost`):** Every tracker call executes under an explicit `account_id: Option<IssueTrackerAccountId>` context wrapper (exhaustively wrapping every method on `IssueTracker` so multi-account requests never leak to the default account).
  - Secret store slot names:
    - Legacy/primary account: `issue-tracker-<base64url(kind)>-token`
    - Added accounts: `issue-tracker-<base64url(kind)>-account-<account_id>-token`
  - Encoding: raw UTF-8 token bytes when `fields` is empty; canonical JSON `{ token, fields }` when descriptor fields (such as Jira `site` + `email`) are required.
- **SQLite persistence tables:**
  - `issue_tracker_accounts(tracker, account_id, created_at)` — tracks added accounts beyond the primary slot.
  - `issue_tracker_bindings(project_id, tracker, account_id, scope, additional_scopes_json, updated_at)` — binds at most one standalone tracker per project (with primary + additional scopes), coexisting beside the project's git-host issue bindings (upstream + same-origin fork).
- **Connection lifecycle (`IssueTrackerConnections`):**
  - Serialize all credential mutations and disconnects under a single `Semaphore(1)`. Track `primary_disconnect_epoch` per tracker kind to reject stale connect probes racing a disconnect.
  - `connect`: verify required descriptor fields, run `probe_credential` **before** acquiring the mutation lock (avoiding global stalls on slow APIs), reject credentials already connected under another account, write secret, insert DB account row (rolling back secret on DB failure).
  - `disconnect`: atomically delete secret and clear all project bindings referencing that account (restoring state if either step fails; handle unreadable `PermissionDenied` entries safely).
- **Core service (`IssueService`):**
  - `list`: merge bound standalone scopes (leading) with git-host `issue_bindings`. Deduplicate identical `(host, account_id, scope)` entries across worktrees. Fetch viewer identity lazily (only when `involvement != All`). Execute scope reads with `SCOPE_CONCURRENCY = 4` and merge pages using opaque resume cursors. Mark a tracker host `configured: false` only when **every** account fails with `MissingTool` or `Unauthenticated`.
  - `detail`: `30 s` TTL cache (`capacity = 512`); a cached full detail satisfies `brief: true` requests; invalidate immediately after any write (`comment`, `update`, `set_state`, `react`).
  - `require_writable`: refuse mutations (`ReadOnly`) on issues outside the project's bound or repository scopes. Tag all mutations as `Interactive` for rate-limit priority.
  - `resolve_url`: recognize both git-host URLs (including GHES on known project hosts) and standalone URLs. For standalone URLs, probe candidate accounts in preference order and verify the returned issue's **canonical URL workspace** matches the input link's workspace (disambiguating repeated keys like `ENG-123` across workspaces). Unbound projects fall back to the primary standalone credential.
- **Issue <-> Thread linking (`list_linked_issue_threads`):**
  - Query SQLite `orchestration_v2_projection_threads` via `json_each(payload_json, '$.issues')`, excluding deleted threads and `sideChat`.
  - Apply Unicode-safe case folding outside SQLite's ASCII-only `lower()`, deduplicating threads linked under multiple historical casings.
- **Sync model:** On-demand reads + `30 s` detail cache + explicit client `refresh: true` invalidation; no background issue polling daemon or tracker webhooks.

### 2.3 Linear Adapter (`issue-tracker-linear`)

| Aspect | Exact Specification |
| :--- | :--- |
| **Identity & URL** | `kind: Linear`, `host: linear.app`, `scope_noun: team`. URL pattern: `https://linear.app/<workspace>/issue/<TEAM>-<n>[/<slug>]` (retains `workspace`). |
| **API & Auth** | GraphQL endpoint `FERRO_STUDIO_LINEAR_API_URL` (default `https://api.linear.app/graphql`). Personal API key sent raw in `Authorization: <token>` header (**no `Bearer` prefix**). |
| **Rate Limits & Errors** | Map HTTP `429` or GraphQL `RATELIMITED` (including HTTP `400` responses) to `RateLimited`, reading `x-ratelimit-requests-reset` / `x-ratelimit-complexity-reset` as UTC epoch milliseconds. HTTP `401`/`403` or `AUTHENTICATION_ERROR` -> `Unauthenticated`. `/not found/i` -> `null` / `NotFound`. |
| **Capabilities** | `create`, `edit`, `comment`, `labels`, `assignees`, `reactions`, `templates`, `linked_pull_requests`, `events`, `search` = `true`; `internal_comments` = `false`. |
| **Entities & Keys** | Scope = uppercase team key (`ENG`); issue key = `<TEAM>-<n>` validated and uppercased. All writes call `require_team_issue` to refuse mutations if the issue moved to another team. Single assignee max. |
| **Workflow States** | Order states by `triage -> backlog -> unstarted -> started -> completed -> canceled -> duplicate`, then `position`. `closed` = `{completed, canceled, duplicate}`. |
| **Actors & Bots** | Handle (`login`) = `displayName || id`; map `botActor` integrations cleanly when `user` is null. |
| **Reactions** | Write Unicode emojis (`👍`, `👎`, `😄`, `🎉`, `😕`, `❤️`, `🚀`, `👀`); read both Unicode and short names (`+1`, `-1`, `smile`, `tada`, etc.). Verify comment belongs to the requested issue before reacting/deleting. |
| **Linked PRs** | Extract from issue `attachments` whose URL matches GitHub PR or GitLab MR routes, reading `metadata.status` and `metadata.draft`. |
| **Templates** | Accept `templateData` as JSON string or object. Inline markdown templates without form fields; return external browser links (`linear.app/team/<key>/new?template=<id>`) for form-field or `descriptionData` templates. |
| **Search & Filters** | Translate `state`, `involvement` (`assigned` -> `assignee.displayName`, `authored` -> `creator.displayName`, `mentioned` -> `subscribers.some`), `assignee`, `labels`, `query` (title/description `containsIgnoreCase` + exact `number` on `<TEAM>-<n>` / `#<n>` / `<n>`), `sort` (`createdAt` / `updatedAt`). `COMMENTS_PAGE = 50`. |
| **Events** | Map `history.nodes` into `closed`, `reopened`, `state-changed`, `labeled`, `unlabeled`, `unassigned`, `assigned`, and `renamed`. |

### 2.4 Jira Cloud Adapter (`issue-tracker-jira`)

| Aspect | Exact Specification |
| :--- | :--- |
| **Identity & URL** | `kind: Jira`, `host: atlassian.net`, `scope_noun: project`. Required fields: `site` (`yourteam.atlassian.net`; bare slug `acme` expands to `acme.atlassian.net`, HTTPS enforced) and `email`. URL pattern: `https://<site>.atlassian.net/browse/<PROJECT>-<n>` (retains `<site>.atlassian.net` as `workspace`). |
| **API & Auth** | Jira Cloud REST v3 (`/rest/api/3/...`), HTTP Basic auth (`email:token`), `30 s` timeout covering body read, `PAGE = 100`, `MAX_PAGES = 5` cap for pickers (`truncated = true` past 500 items; `assignable` uses filtered-page termination because Jira hides users post-pagination). |
| **Rate Limits & Errors** | HTTP `429` (`retry-after` seconds) -> `RateLimited`; `401` -> `Unauthenticated`; `404` -> `NotFound`; `403` -> `Failed` (extracting messages from `errorMessages`, `errors`, `message`). |
| **Capabilities** | `create`, `edit`, `comment`, `labels`, `assignees`, `events`, `search`, `internal_comments` = `true`; `reactions`, `templates`, `linked_pull_requests` = `false`. |
| **Entities & Keys** | Scope = uppercase project key (`ENG`); key = `<PROJ>-<n>`. All writes call `require_project_key` enforcing prefix match. Labels cannot contain whitespace. Single assignee max (resolve displayName/email/accountId via `assignable` + `findUsers` fallback). |
| **States & Transitions** | `closed` iff `statusCategory.key == "done"`. `states` lists current status plus offered `transitions` ordered `new -> indeterminate -> done`. `set_state` accepts transition name or unique target status name; fail loudly if multiple transitions target the same status. |
| **Permissions** | Query `/rest/api/3/mypermissions` (`TRANSITION_ISSUES`, `ADD_COMMENTS`, `EDIT_ISSUES`, `ASSIGN_ISSUES`); degrade permissively on read error so Jira enforces server-side. |
| **Issue Creation** | Query `/rest/api/3/issue/createmeta/<project>/issuetypes`; pick `"Task"`, else first non-subtask type. |
| **Comments & Internal Notes** | `orderBy: "-created"`, `COMMENTS_PAGE = 50`. For `projectTypeKey == "service_desk"`, emit `properties: [{ key: "sd.public.comment", value: { internal: audience != Public } }]` (defaulting to internal unless `"public"` explicitly requested). Reject `Internal` audience on non-service-desk projects. Read `jsdPublic == false` as `internal: true`. |
| **Search & Filters** | Build JQL sent to `POST /rest/api/3/search/jql` (`nextPageToken` cursor). Involvement: `assigned` -> `assignee = currentUser()`, `authored` -> `reporter = currentUser()`, `mentioned` -> `watcher = currentUser()` (documented approximation). Retry without `key = "<PROJ>-<n>"` if Jira rejects an unknown key clause. |
| **Events** | Parse `changelog.histories` inspecting `resolution` field to separate `closed`/`reopened` from `state-changed`, plus `labels`, `assignee`, and `summary`. |
| **ADF <-> Markdown Safety** | Implement full pure-Ferro ADF v1 converter (`adf_to_markdown`, `markdown_to_adf`). **Block description edits** via `has_unwritable_content` whenever an existing document contains unsupported nodes (`media`, `mediaSingle`, `mediaGroup`, `mediaInline`, `extension`, `bodiedExtension`, `inlineExtension`, `layoutSection`, `decisionList`, `mention`, `emoji`, `status`, `date`, `expand`, `nestedExpand`, `panel`, `inlineCard`, `blockCard`, `embedCard`), merged table cells, non-standard header rows, or multi-paragraph/hard-break table cells so edits never silently destroy rich Jira content. |

---

## 3. Secret Providers, OS Keychain & Redaction Pipeline

### 3.1 Pure-Ferro Contracts (`@ferro/secret-provider@1` & `@ferro/secret-store@1`)

```ferro
pub fn secret_provider_contract_id() -> str { "@ferro/secret-provider@1" }

pub struct SecretReference {
    pub provider_id: str, // [a-zA-Z0-9][a-zA-Z0-9_-]*, max 64 chars (allows leading digit e.g. 1Password)
    pub reference: str,   // single-line, max 1024 chars
}

pub enum SettingsSecretValue {
    Literal(str),
    Reference(SecretReference),
}

pub struct SecretBatchResult {
    pub values: Vec<Option<str>>, // positional match to input references; None = unreadable
}

pub trait SecretProviderDefinition {
    fn kind(self) -> str;
    fn label(self) -> str;
    fn validate_config_json(self, raw_config: str) -> Result<str, str>;
    fn is_reference(self, reference: str) -> bool;
    fn reference_placeholder(self) -> str;
    fn invalid_reference_message(self) -> str;
}

pub trait SecretProviderDriver {
    fn kind(self) -> str;
    fn read_batch(self, config_json: str, references: Vec<str>) -> SecretBatchResult;
}
```

Reused from `ferro-plugger` (`@ferro/secret-store@1`): `SecretStore` (`store_id`, `put_secret`, `get_secret`, `delete_secret`, `redact_summary`) verified by `run_secret_store_tck` (6 checks).

### 3.2 Real OS Keychain Backends (Closing the `ferro-plugger` In-Memory Gap)

| Target OS | Backend Provider (`providers/<os>/secret_store.ferro`) | Native Mechanism | Headless / Fallback Behavior |
| :--- | :--- | :--- | :--- |
| **macOS ARM64** | `macos_keychain_store` | `Security.framework` Generic Password (`SecItemAdd` / `SecItemCopyMatching` / `SecItemDelete`), service `ai.ferro.studio`, `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`. | None needed on desktop; SSH headless sessions without unlocked login keychain surface explicit `KeychainLocked` error with unlock guidance. |
| **Linux x86_64 / aarch64** | `linux_libsecret_store` | `libsecret-1` via D-Bus Secret Service API (`secret_password_store_sync` / `lookup_sync` / `clear_sync`). | If no D-Bus Secret Service exists, opt into sealed file store (`0o700` dir, `0o600` atomic files) with explicit degraded-security indicator in Settings & `doctor`. |
| **Windows x86_64** | `windows_dpapi_store` | Win32 `CryptProtectData` / `CryptUnprotectData` (`DPAPI`, current-user scope) + Credential Manager index under `%LOCALAPPDATA%\FerroAIStudio\secrets`. | Atomic write-temp + rename with strict owner ACL. |
| **Browser Credential Import** *(desktop)* | `browser_secret` bridge | Encrypted storage key unwrap isolated under desktop native host (never exposed to core/agent processes). | Disabled on headless daemon. |

### 3.3 Secret Resolver Caching & Failure Semantics (`secret-provider-core`)

- **Cache key:** `${provider_id}\0${reference}` paired with canonical serialized `config_key` (any provider config change invalidates cached entries automatically).
- **Failure caching (biometric protection):** Cache **both** successful values and failed (`None`) reads for the server lifetime so settings rebuilds never spam Touch ID / unlock prompts.
- **Lock-free hits:** Cache hits bypass the `Semaphore(1)` resolver lock so a slow biometric unlock prompt never stalls unrelated cached reads.
- **Refresh & check semantics:**
  - `fresh: true` forces a live re-read, returning the fresh outcome, **but never overwrites an existing valid cached value with an empty/failed result**.
  - Settings "Check" button calls `read([ref], fresh=true)`, never returns the secret value over RPC/wire, and on success immediately refreshes dependent provider instances.
  - `invalidate(refs?)` clears selected references or the entire cache on Settings refresh (or when settings fail to parse).
- **Unresolved reference refusal:** `require_settings_secret_literal` fails with `SettingsSecretUnresolved` if a `SecretReference` could not be resolved. **Never** treat an unreadable reference as an empty/unset token — doing so would silently fall back to a different account or credential.

### 3.4 1Password Driver (`secret-provider-onepassword`)

- **Kind:** `one_password` (display label `"1Password"`).
- **Account validation:** Regex `^[A-Za-z0-9][A-Za-z0-9._-]*$` (max `253` chars; rejects leading `-` to prevent CLI flag injection).
- **Reference validation:** Regex `^op://<name>(?:/<name>){2,3}(?:\?[a-z-]+=[A-Za-z0-9_-]+)?$` (max `1024` chars; explicitly excludes `{{`, `}}`, and newlines to prevent `op inject` template injection).
- **Execution policy:**
  - Spawn `op --cache=false` (prevents `op daemon` from hanging background servers).
  - Single `READ_TIMEOUT = 45 s` covers both batch read and sequential fallback.
  - **Batch path (`len(refs) > 1`):** Write `{{ ref }}__fs-secret-<uuid>__` template to a scoped `0o600` temp file (avoiding piped stdin issues with `op`), invoke `op inject --account=<acct> -i <template_path>`, split on random UUID separator, and verify exact segment count and empty trailing chunk.
  - **Fallback path:** Sequential `op read --account=<acct> --no-newline <ref>` if batch fails.
  - **Whitespace fidelity:** Preserve leading/trailing whitespace on non-empty secrets; convert whitespace-only outputs to `None`.
  - **Safe logging:** Log only `stage`, `exit_code`, `error_tag`, and `reference_count` — never secret values or raw `op` stderr.

### 3.5 One-Use In-Chat Secret Requests (`SecretRequests`)

- Turn card answers (`secret_request`) never enter orchestration event payloads, transcripts, projections, client sync streams, or LLM context. Orchestration records only `secret_status: pending | saved | declined`.
- **HMAC-derived one-use refs:** Derive `secret-ref:<32-hex>` via HMAC-SHA256 over `(thread_id, turn_item_id, optional field)` using a persisted random salt (`secret-request-salt`). `TTL = 24 h`.
- **Concurrency & atomicity:** Serialize `answer` under `answer_lock` (`Semaphore(1)`) and `consume` / `save_to_file` / `save_pasted` under `consume_lock` (`Semaphore(1)`).
  - Validate `pending` status and non-terminal run before storing.
  - On `reference` answers, invalidate resolver cache before reading so retries after unlocking succeed.
  - On interruption, record failure, or card-closed race, immediately purge any written secret slots.
  - `consume` validates regex, `project_id` ownership, and `24 h` TTL, and **refuses to return the value if deletion fails** (strict one-use guarantee). Emit `fs_secret_refs_consumed_total`.
- **File delivery & pasted secrets:** For `delivery: "file"` requests and secrets pasted directly into chat (max `4096` chars), write atomically (`wx`, `0o600`) inside `<secrets_dir>/files` (`0o700`). Return the file path only. Include `SECRET_FILE_NOTE` advisory regarding `sudo -S` + `pam_fprintd` delays. Make retries with identical `(request_namespace, request_key)` idempotent.
- **Expiry sweep:** Run at startup and every `1 h` to delete `secret-request-*.bin` and `<secrets_dir>/files/*` older than `24 h`.

### 3.6 Secret Injection Scopes

| Consumer Scope | Exact Injection Boundary | Rules |
| :--- | :--- | :--- |
| **Source control hosts** | `get_settings_with_secrets(kind)` | Resolves declared secret slots strictly for that single `ScmProviderKind`; never cross-resolves unrelated hosts. |
| **Standalone issue trackers** | `IssueTrackerHost.get_credential(kind)` | Scoped strictly to active `IssueTrackerAccountId`. |
| **Agent subprocess env** | `AgentSourceControlEnvironment.for_checkout(cwd)` | Injects `Redacted<str>` env vars (e.g., GitHub `GH_TOKEN` for chosen login on `github.com` / `*.ghe.com`). Skipped if the provider instance explicitly defines `GH_TOKEN` or `GITHUB_TOKEN`. |
| **MCP servers** | `materialize_mcp_server_secrets` | Deterministic store names `mcp-{env\|project-<b64>}-<b64(server)>-{env\|header\|oauth}-<b64(var)>`. Materialized server-side only; supports rename tracking via `stored_as`. |
| **Provider auth blobs** | `ProviderCredentialStore` | Hashed filename `provider-auth-<sha256(len:driver+binding_id)>`; never exposed to other drivers. |

### 3.7 Zero-Leak Redaction Pipeline

1. **Settings & wire redaction:** Replace every secret field value with `""` / `SECRET_REDACTED = "••••••"` in persisted settings JSON and client responses (older clients without `secret_references` capability receive `SECRET_REDACTED` in place of `SecretReference` objects). Serialize sensitive MCP env vars, HTTP headers, and OAuth client secrets as `{ value: "", value_redacted: true }`.
2. **Removed-provider cleanup:** `without_removed_secret_provider_references` unsets every credential field referencing a deleted secret provider and strips matching provider env variables.
3. **Anti-exfiltration redirect clearing:** `without_redirected_secrets` clears any kept (`SECRET_REDACTED` or unchanged `SecretReference`) secret whenever its destination URL changes (`openCode.server_url`, `usage_limit_sources.url`, `text_generators.base_url`, `simlock_device_hosts.gateway_url`), guaranteeing saved credentials can never be forwarded to a new endpoint.
4. **Logger, span, URL & error redaction:**
   - Wrap all structured loggers with `redact_cause_credentials` (strips URL userinfo, query tokens, and bearer strings).
   - Configure signed HTTP routes with `redacted_params: ["*"]` and redact OTLP URLs before logging or exposing over RPC.
   - Redact clone snapshot URLs (`redact_remote_url`) and Git stderr (`redact_url_credentials`, fixed-text push failure details).
   - Strip `token:` and `token scopes:` lines from CLI discovery output.
   - Route all secret-bearing envelopes through `RedactorChain` before `AuditTap`, `DeadLetterSink`, or LLM prompt construction.

---

## 4. Workflow Engine, Scheduled Tasks, Webhooks & Lifecycle Hooks

### 4.1 Durable Workflow Engine (`@ferro/workflow-runtime@1`)

Recreates all durable semantics from `apps/server/src/workflows/*` and its 13 SQLite tables in pure Ferro over the control-plane SQLite store:

| Table | Role |
| :--- | :--- |
| `workflow_runs` | Durable run record (id, definition name/version, status, project_id, input/output, started/ended timestamps, title, tags, subject) |
| `workflow_steps` | Per-step execution state, idempotency key, retry count, bound thread_id, message metadata |
| `workflow_hooks` | Registered durable hooks awaiting external events or approvals |
| `workflow_mail` | Typed inter-step and inter-agent durable mailbox |
| `workflow_marks` | Named progress checkpoints within a run |
| `workflow_opened_run_receipts` | Idempotent receipts preventing duplicate auto-triggered runs |
| `workflow_pool_places` | Concurrency pool slot allocations (bounded parallelism across runs) |
| `workflow_run_references` | Cross-run typed lineage references |
| `workflow_run_result_previews` | Compact UI summary previews of completed runs |
| `workflow_signals` | Pending and delivered external signals |
| `workflow_store` | Scoped durable key-value state per workflow run |
| `workflow_triggers` | Schedule, webhook, `issues_opened`, and `pull_requests_opened` trigger bindings |
| `workflow_waits` | Durable sleep timers, human-answer waits, and signal waits |

- **Authoring & execution primitives:**
  - `workflow(name, version, params_schema, run_fn, on_end_fn)` — typed definition with explicit end-hook cleanup (`END_STEP = "on_end"`).
  - `step` (checkpointed, memoized across restarts), `claim` (exclusive named mutex), `within(timeout, op)`, `stop(reason)` / `skip(reason)` (`WorkflowStop`), `title`, `tags`, `subject`, `invoke` (child workflow), `ask` (typed human question paused cleanly in `workflow_waits`), `pool` (bounded concurrency), `mail` (send/recv), and `agent` step (spawns managed orchestration thread bound to step).
  - Crash recovery: On daemon restart, resume incomplete `workflow_runs` by replaying completed `workflow_steps` from SQLite without re-executing side effects.
  - Control API: `subscribe`, `counts`, `get`, `about`, `answer`, `resume`, `cancel`, `get_definition`, `save_definition`, `delete_definition`.
- **Sandboxed script authoring:** Workflow expressions/filters/templates run either as declarative pure-Ferro AST rules or inside `@ferro/js-runtime@1` (`ferro-js`, default strict sandbox: `8 MB` heap, `5 ms` timeout, `64 KB` script limit, `allow_eval: false`, `allow_host_bridge: false`).

### 4.2 Scheduled Tasks & Inbound Webhook Ingress

Backed by `scheduled_tasks`, `scheduled_task_webhook_deliveries`, `scheduled_task_webhook_relay_deliveries`, `scheduled_task_webhook_pending`, and `scheduled_task_webhook_replay_keys`:

- **Triggers:**
  - `every(interval)` — periodic interval trigger.
  - `daily(hour, minute, timezone)` — wall-clock calendar schedule.
  - `webhook(route, options)` — authenticated inbound HTTP trigger.
  - `issues_opened(filter)` / `pull_requests_opened(filter)` — deduplicated via `workflow_opened_run_receipts`.
- **Webhook ingress (`POST|PUT|PATCH|GET /api/hooks/:hook_id/:token`):**
  - Token param is always redacted in HTTP traces and logs (`redacted_params: ["*"]`).
  - Returns HTTP `202 Accepted` with `{ delivery_id }` immediately after durable enqueue.
  - **Rate limit:** `WEBHOOK_RATE_LIMIT_PER_MINUTE = 60` per hook, returning HTTP `429` with `Retry-After: 60` and `{ error: "rate_limited" }`.
  - **Signature & relay verification:** Verify optional HMAC-SHA256 webhook signature (`ct_eq` constant-time compare) and relay delivery proofs when forwarded from a remote relay.
  - **Dedupe & replay protection:** Record delivery keys in `scheduled_task_webhook_replay_keys` and buffer coalesced bursts in `scheduled_task_webhook_pending`.
  - **Allowlisted egress:** Enforce `FERRO_STUDIO_MCP_WEBHOOK_ALLOWED_HOSTS` on outbound webhook callbacks.
  - **Token rotation & inspection:** Provide `rotate_webhook_token`, `list_webhook_deliveries`, `get_webhook_delivery`, `run_now`, `set_enabled`, `upsert`, `delete`.
  - **Telemetry:** Emit `fs_webhook_deliveries_total`, `fs_webhook_delivery_duration`, `fs_webhook_held_delay`, and `fs_webhook_runs_total`.

### 4.3 Workspace Lifecycle Scripts, Layout Approvals & Settlement Hooks

- **Lifecycle hooks:** Support project-level `setup`, `pre_turn`, `post_turn`, `teardown`, and `settle` scripts (persisted in `pending_settle_scripts`).
- **Layout command approval gate:** Store human-approved exact command digests in `layout_command_approvals` per project. Any modified or unapproved setup/layout/push script **fails closed** until explicitly approved by the user in the UI or CLI.
- **Execution guardrails:**
  - Execute scripts strictly inside the bound worktree `cwd` with timeout enforcement, bounded output tail capture (`4` lines in setup tracker, full log streamed to process view), and cancellable process groups (`SIGTERM` -> grace -> `SIGKILL`).
  - Never expose raw OS keychain dumps or unrelated project secrets in script environments.
  - Record exit code, duration, and redacted diagnostics in audit logs.
  - Honor `WorktreeSetupTracker.mark_uncancellable` and `hold_workspace` so teardown scripts never race active agent runs.

---

## 5. Requirements & Acceptance Criteria (`INT-001` – `INT-044`)

### 5.1 Issue Tracker Subsystem
- **`INT-001`** *(Must)*: Export `@ferro/issue-tracker@1` pure-Ferro zero-vtable traits (`IssueTracker`, `StandaloneIssueTracker`) with explicit capability flags and typed errors.
- **`INT-002`** *(Must)*: Manage standalone tracker accounts via `IssueTrackerRegistry` and `IssueTrackerConnections`, wrapping every call with explicit `IssueTrackerAccountId` so multi-account requests never cross accounts.
- **`INT-003`** *(Must)*: Store primary and added standalone tracker credentials under stable slot names in `@ferro/secret-store@1`, encoding field-less tokens as raw bytes and field-bearing credentials as JSON.
- **`INT-004`** *(Must)*: Persist `issue_tracker_accounts` and `issue_tracker_bindings` in SQLite; serialize mutations under a single lock with `primary_disconnect_epoch` stale-probe rejection and duplicate-credential refusal.
- **`INT-005`** *(Must)*: Run `probe_credential` outside the account mutation lock; roll back secrets or bindings cleanly on partial failure during connect/disconnect.
- **`INT-006`** *(Must)*: Deduplicate shared issue scopes across worktrees, read viewer lazily (only for `involvement != All`), fetch scopes with concurrency `4`, and merge paginated slices via opaque cursors.
- **`INT-007`** *(Must)*: Cache issue details for `30 s` (`cap = 512`), satisfy `brief` reads from full cached entries, and invalidate immediately after any mutation.
- **`INT-008`** *(Must)*: Enforce `require_writable` on all mutations (`ReadOnly` for external scopes) and tag mutations as `Interactive` for rate-limit priority.
- **`INT-009`** *(Must)*: Disambiguate standalone issue URLs across multiple accounts/workspaces by confirming the returned canonical URL workspace matches the link.
- **`INT-010`** *(Must)*: Query linked threads via indexed SQLite `json_each` excluding deleted threads and `sideChat`, with Unicode-safe deduplication.
- **`INT-011`** *(Must)*: Implement Linear adapter over GraphQL using raw `Authorization: <token>` header, mapping HTTP `429`/GraphQL `RATELIMITED` with epoch-ms resets, and enforcing `require_team_issue` on all writes.
- **`INT-012`** *(Must)*: Support Linear workflow ordering, `botActor`, emoji + shortcode reactions with comment-ownership verification, GitHub/GitLab attachment PR links, inline vs external templates, and history events.
- **`INT-013`** *(Must)*: Implement Jira Cloud REST v3 adapter with Basic auth, HTTPS-only `site_origin`, `PAGE = 100` / `MAX_PAGES = 5` picker cap, `mypermissions` read, and `require_project_key` enforcement on writes.
- **`INT-014`** *(Must)*: Support Jira workflow transitions (refusing ambiguous status destinations), `"Task"`/non-subtask issue creation, whitespace-free labels, Service Management `internal` comments (rejected on non-service-desk projects), and JQL search with `watcher = currentUser()` mention approximation and nonexistent-key retry.
- **`INT-015`** *(Must)*: Implement pure-Ferro ADF v1 <-> Markdown conversion with `has_unwritable_content` blocking edits that would drop unsupported nodes, merged cells, or rich table structures.

### 5.2 Secret Providers, Keychain & Redaction
- **`INT-016`** *(Must)*: Export `@ferro/secret-provider@1` (`SecretProviderDefinition`, `SecretProviderDriver`, `SecretReference`, `SettingsSecretValue`) with strict slug/length validation.
- **`INT-017`** *(Must)*: Ship real native OS Keychain backends for `@ferro/secret-store@1`: macOS `Security.framework`, Linux `libsecret`, Windows DPAPI/Credential Manager — passing `run_secret_store_tck` (6 checks) on each OS.
- **`INT-018`** *(Must)*: Support explicit sealed-file fallback (`0o700` dir, `0o600` atomic files) solely on headless Linux without Secret Service, surfacing a clear degraded-security status.
- **`INT-019`** *(Must)*: Implement process-lifetime `SecretResolver` cache keyed by `(provider_id, reference, config_key)` that caches failures (`None`), serves hits lock-free, and never overwrites a valid cached value on failed `fresh: true` check.
- **`INT-020`** *(Must)*: Fail loudly (`SettingsSecretUnresolved`) when a `SecretReference` cannot be resolved — never treat an unresolved reference as empty/unset.
- **`INT-021`** *(Must)*: Implement `secret-provider-onepassword` (`op --cache=false`, `45 s` total timeout, account/ref regex blocking flag and template injection, UUID-delimited temp-file `op inject` batching, sequential `op read` fallback, whitespace preservation, zero secret/stderr logging).
- **`INT-022`** *(Must)*: Implement one-use in-chat `SecretRequests` behind HMAC-SHA256 `secret-ref:<32-hex>` refs (`24 h` TTL), refusing delivery if deletion fails, recording only status in orchestration events.
- **`INT-023`** *(Must)*: Deliver `file` secret requests and pasted chat secrets (max `4096` chars) atomically (`wx`, `0o600`) under `<secrets_dir>/files` (`0o700`) with hourly `24 h` expiry sweep and `SECRET_FILE_NOTE` advisory.
- **`INT-024`** *(Must)*: Scope secret resolution strictly per consumer (`get_settings_with_secrets(kind)`, `IssueTrackerAccountId`, `AgentSourceControlEnvironment`, MCP server secret names, hashed `ProviderCredentialStore` filenames).
- **`INT-025`** *(Must)*: Redact all secret fields (`SECRET_REDACTED`), MCP sensitive env/headers/OAuth secrets (`value_redacted: true`), and downgrade `SecretReference` objects for legacy clients.
- **`INT-026`** *(Must)*: Clear all references to removed secret providers (`without_removed_secret_provider_references`) and clear kept secrets whenever their target URL changes (`without_redirected_secrets`).
- **`INT-027`** *(Must)*: Redact credentials from logs, error causes, signed HTTP routes (`redacted_params: ["*"]`), OTLP URLs, clone snapshots, Git stderr, CLI auth lines, and audit/DLQ envelopes.
- **`INT-028`** *(Must)*: Power Settings "Check" action using `fresh: true` without ever returning secret values over RPC/HTTP.

### 5.3 Workflows, Scheduled Tasks, Webhooks & Lifecycle Hooks
- **`INT-029`** *(Must)*: Persist durable workflow state across all 13 `workflow_*` SQLite tables and resume incomplete runs by replaying completed steps on restart.
- **`INT-030`** *(Must)*: Support workflow primitives `step`, `claim`, `within`, `stop`/`skip`, `invoke`, `ask`, `pool`, `mail`, `agent`, and `on_end` cleanup hooks.
- **`INT-031`** *(Must)*: Support workflow triggers `every`, `daily`, `webhook`, `issues_opened`, and `pull_requests_opened` with idempotent `workflow_opened_run_receipts`.
- **`INT-032`** *(Must)*: Expose full workflow control API (`subscribe`, `counts`, `get`, `about`, `answer`, `resume`, `cancel`, `get_definition`, `save_definition`, `delete_definition`).
- **`INT-033`** *(Should)*: Evaluate custom workflow scripts/filters inside `@ferro/js-runtime@1` strict sandbox (`8 MB` heap, `5 ms` timeout, `64 KB` script, no eval/host bridge).
- **`INT-034`** *(Must)*: Implement inbound webhook endpoint `/api/hooks/:hook_id/:token` returning `202 { delivery_id }` after durable enqueue with token parameter redaction.
- **`INT-035`** *(Must)*: Enforce `60 req/min` per-hook webhook rate limit (`429`, `Retry-After: 60`), replay protection keys, pending burst dedupe, and constant-time HMAC signature verification.
- **`INT-036`** *(Must)*: Enforce `FERRO_STUDIO_MCP_WEBHOOK_ALLOWED_HOSTS` allowlist on outbound webhook callbacks.
- **`INT-037`** *(Must)*: Emit webhook telemetry metrics (`fs_webhook_deliveries_total`, `fs_webhook_delivery_duration`, `fs_webhook_held_delay`, `fs_webhook_runs_total`).
- **`INT-038`** *(Must)*: Provide webhook token rotation and delivery inspection APIs (`rotate_webhook_token`, `list_webhook_deliveries`, `get_webhook_delivery`).
- **`INT-039`** *(Must)*: Support project lifecycle hooks (`setup`, `pre_turn`, `post_turn`, `teardown`, `settle`) persisted in `pending_settle_scripts`.
- **`INT-040`** *(Must)*: Gate setup, layout, and push scripts behind exact command-digest human approval (`layout_command_approvals`); fail closed on modified or unapproved digests.
- **`INT-041`** *(Must)*: Run scripts strictly inside bound worktree `cwd` with timeouts, output caps, process-group kill escalation, and workspace hold coordination.
- **`INT-042`** *(Must)*: Never inject unrelated secret store entries or OS keychain contents into script or workflow environments.
- **`INT-043`** *(Must)*: Support `scheduled_tasks` management (`upsert`, `set_enabled`, `delete`, `run_now`, `subscribe`) across recurring, one-time, and webhook tasks.
- **`INT-044`** *(Must)*: Pass unit, adversarial (injection, replay, redirect-exfil, ADF-loss, cross-account, unapproved-hook), and TCK suites with `ferro check --json .`, `ferro test .`, and `ferro-architect governance --json`.

---

## 6. Adversarial Verification & Security Checklist

1. **Template & flag injection (`onepassword`):** Reject `--evil`, `op://v/i/{{ x }}`, and newline-containing references before spawning `op`.
2. **Redirect secret exfiltration:** Changing `base_url` / `server_url` / `gateway_url` while sending `SECRET_REDACTED` or an unchanged `SecretReference` clears the secret.
3. **Cross-account isolation:** Concurrent requests for Linear account A and account B never share credentials or cache entries; repeated team key `ENG-1` resolves only to the account whose canonical URL workspace matches.
4. **One-use secret ref guarantee:** Two concurrent `consume` calls on the same `secret-ref:` succeed at most once; simulated unlink failure refuses to return the secret.
5. **ADF data-loss guard:** Attempting to edit a Jira description containing a `panel`, `mention`, `mediaSingle`, or merged table cell fails with a clear message telling the user to edit in Jira.
6. **Webhook abuse & replay:** Sending 61 requests/min triggers HTTP `429`; replaying an already-seen delivery key is deduplicated without launching a duplicate workflow run.
7. **Unapproved script guard:** Modifying a single byte of an approved layout/setup/push hook invalidates its SHA-256 digest and blocks execution until re-approved.
