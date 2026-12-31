# PRD 03 — Git, Worktrees, Checkpointing & Source Control

**Product:** Ferro AI Studio (pure-Ferro ecosystem; Workshop-aligned naming)
**Status:** Specification Ready for Implementation
**Traceability Prefix:** `SCM-001` – `SCM-056`
**SPI Contracts:** `@ferro/source-control@1`, `@ferro/project-host@1`, `@ferro/roadmap-provider@1`
**Source Baseline:** `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360` + `ferro` `0.2.0` / `ferro-plugger` `0.2.0`

---

## 1. Purpose & Architectural Position

This PRD specifies the complete pure-Ferro Git, worktree, checkpointing, diff generation, pull/change request lifecycle, and multi-host source control subsystem for **Ferro AI Studio**. It establishes full functional parity with all 12 `packages/source-control-*` packages and the `apps/server/src/{git,vcs,checkpointing,pullRequest,review,sourceControl}` modules, rebuilt on **Ferro AI Studio**'s 3-binary topology (pure-Ferro core binary + native OS host shell + CLI/MCP adapter) with zero Electron, zero React, and zero Node runtime dependencies.

### 1.1 Grounded Ecosystem Constraints & Containment

| Constraint | Grounded Reality | Architectural Decision |
| :--- | :--- | :--- |
| `ferro/pkg/git` (51 LOC) | Framing/OID micro-module only; no worktree, diff, rebase, or status engine. | Implement an allowlisted, zero-shell-interpolation `git` subprocess driver behind pure-Ferro `VcsDriver` traits inside the native host / `providers/<os>/git_proc` layer; keep all state machines, guards, caching, patch parsing, and PR logic in pure `.ferro`. |
| `ferro/pkg/tls` (39 LOC) & `std.ws` (22 LOC) | No TLS 1.3 handshake/X.509/AEAD; `std.ws` is workspace diagnostics, not WebSockets. | Route HTTPS REST, GraphQL, and outbound SSE calls (`changeRequestEvents`) through the native OS TLS/HTTP client bridged by `@ferro/http-client@1` (never shelling out to `curl` for authenticated writes). |
| macOS `clonefile(2)` CoW | Optional accelerator for worktree checkout cloning. | Isolate behind `providers/macos-arm64/checkout_cloner.ferro` with `plugger.lock` SHA-256 verification and `ferro-architect` `G002`/`G003`/`G004` enforcement; clean fallback to standard `git worktree add` on Linux/Windows or cross-volume targets. |
| Cross-namespace strings | Self-hosted compiler codegen bug on `pub const NAME: str`. | Export all contract IDs, prefixes, ref namespaces, and env keys as `pub fn ...() -> str`. |
| Filesystem walks | Never invoke `std.sys.Process.capture_sh("find ...")` or `popen("ls")`. | Use native `std.sys.Fs.list_dir` / `is_dir` for all cache pruning, cleanup, and directory checks. |

### 1.2 Architecture Overview

```mermaid
flowchart TB
    subgraph Core["Pure-Ferro Core (src/core/)"]
        SCDef["SourceControlRegistry\n(pure metadata, URL grammar, remote matching)"]
        GitWf["GitWorkflowEngine\n(leases, sharedCheckoutGuard, stacked actions)"]
        WorktreeMgr["WorktreeLifecycle\n(paths, container detect, setup tracker, restore)"]
        CkptEngine["CheckpointEngine\n(capture index cache, targeted restore, diff budget)"]
        PrService["PullRequestService\n(read cache, watch coordinator, viewed files, review guide)"]
        RateLimit["SourceControlRateLimit\n(per-host/scope cooldowns, quota reserve, leases)"]
        Adapters["9 Host Adapters + TCK Harness\n(@ferro/source-control@1)"]
    end

    subgraph Host["Native Host / Providers (providers/<os>/ & hosts/<os>/)"]
        GitProc["GitProcessRunner\n(env scrub, semaphores, streaming stdout, timeout)"]
        CowClone["CheckoutCloner\n(macOS clonefile(2) FFI optional)"]
        RmWorker["WorktreeRemovalWorker\n(detached child process delete)"]
        TlsHttp["NativeHttpsSseClient\n(OS TLS 1.3, REST/GraphQL, SSE stream)"]
        CliExec["HostCliRunner\n(gh, glab, az, fj, gt, cafe, origin, src)"]
    end

    GitWf --> GitProc
    WorktreeMgr --> GitProc
    WorktreeMgr --> CowClone
    WorktreeMgr --> RmWorker
    CkptEngine --> GitProc
    PrService --> Adapters
    PrService --> CkptEngine
    Adapters --> SCDef
    Adapters --> RateLimit
    Adapters --> TlsHttp
    Adapters --> CliExec
```

---

## 2. Git & Worktree Engine Specification

### 2.1 Process Isolation, Environment Scrubbing & Concurrency

Every Git and host-CLI subprocess MUST execute through `GitProcessRunner` with strict argument-array spawning (never shell interpolation).

- **Inherited Git variable stripping:** Always unset `GIT_DIR`, `GIT_WORK_TREE`, `GIT_COMMON_DIR`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY`, and `GIT_ALTERNATE_OBJECT_DIRECTORIES` before spawning.
- **Hardened injected environment:** Set `LANGUAGE=C`, `safe.bareRepository=explicit`, `maintenance.auto=false`, `gc.auto=0`, `fetch.hideRefs=worktrees`, and `GIT_CEILING_DIRECTORIES` bounded at `<studio_base_dir>`. Disable CLI update/telemetry checks (e.g., `GLAB_CHECK_UPDATE=false`, `SRC_NO_TELEMETRY=1`).
- **Concurrency pools (bounded semaphores):**
  - `VCS_PROCESS_CONCURRENCY = 8` (foreground Git operations)
  - `NON_GIT_PROCESS_CONCURRENCY = 4` (host CLI subprocesses)
  - `BACKGROUND_PROCESS_CONCURRENCY = 3` (all background VCS/CLI work)
  - `BACKGROUND_GIT_CONCURRENCY = 2` (background Git fetches/status)
  - Per-key semaphores for hosts that throttle CLI bursts (e.g., GitHub `gh` limit `4`).
  - `CheckpointPreparation` runs on a dedicated 1-permit lane so background preparation never starves user operations.
- **Retry & lock normalization:** Retry transient lock/stat failures during checkpoint capture up to `2` times with `75 ms` backoff. Normalize `index.lock` stderr to the canonical `GitIndexLocked` error code.
- **Safe index lock release:** Before unlinking any stale `index.lock` created by Ferro AI Studio, verify exact file identity tuple `(dev, ino, birthtime_ns)` via stat so another Git process's lock is never deleted. On Windows, retry `EPERM`/`EBUSY`/`EACCES` up to `6` times with exponential backoff starting at `50 ms`.
- **Index refresh copies:** Name temporary refresh index copies `index.fs-refresh-<created_at_ms>-<pid>-<id>`. Always remove both the copy and its `.lock` sibling on exit or failure.
- **Fsync mount fallback:** Use `core.fsync=objects,reference` (`batch`/`fsync`), falling back to `writeout-only` on macOS when network-mount filesystems reject strict fsync.

### 2.2 Canonical Worktree Paths, Isolation & Container Detection

- **Managed root resolution:** Expand leading `~`, reject relative paths, and reject filesystem roots (`/` or drive roots). The managed root set equals `{ current_worktrees_dir } ∪ previous_worktrees_dirs ∪ { default_worktrees_dir }`.
- **Path-depth invariant:** `is_managed_worktree_path(candidate)` resolves symlinks via the nearest existing real ancestor and returns `true` **only** when the resolved path lies strictly **2 segments** below a managed root: `<managed_root>/<repo_slug>/<branch_slug>`.
- **Bare & worktree container detection:** `is_worktree_container(root)` checks:
  1. `.git` is a gitfile whose `gitdir:` target points inside `root`.
  2. The repository is either bare (`git rev-parse --is-bare-repository`) or has commits without an `index`.
  3. `git worktree list --porcelain` (falling back to `-z` on pre-2.36 Git) reports at least one linked worktree inside `root`.
- **Project VCS configuration:** Support upward search for `.ferro-studio/vcs.json` (with read-only compatibility for `.t3code/vcs.json` when importing repositories) specifying `vcs.kind`. Cache repository detection (`capacity = 2048`, `TTL = 5 min`), validating `.git` existence and `metadata_path` on disk before serving hits.

### 2.3 Copy-on-Write Checkout Cache

Accelerate repeated worktree creation without risking index corruption or LFS mismatches.

- **Preconditions (all required):** Git `>= 2.42`, SHA-1 object format, cache and target on the same filesystem device (`dev`), `core.sparseCheckout` disabled, no `filter` gitattribute (LFS/clean/smudge filters), and no `hooks/post-index-change` executable.
- **Optional macOS accelerator:** Bind `clonefile(2)` with `CLONE_NOFOLLOW = 0x0001` on a dedicated worker thread via `providers/macos-arm64/checkout_cloner.ferro`. On Linux/Windows or when preconditions fail, fall back transparently to `git worktree add`.
- **Bucket layout & retention:**
  - Key format: `<tree_sha>-<16_hex_config_fingerprint>`.
  - Retain `KEEP_PER_REPOSITORY = 3` buckets per repo.
  - Rebuild cache only when `>= 500` files changed since the last cached tree (`REBUILD_AFTER_CHANGED_FILES`).
  - Garbage-collect unused buckets after `30 days`; clean abandoned staging directories after `24 h` and abandoned trash directories after `10 min`.
- **Create sequence:**
  1. Speculative background `prepare` populates the cache when idle.
  2. `create` runs `git worktree add --no-checkout`, swaps cloned `files/` into place via atomic `rename`, and runs `git read-tree -m -u` if shifting trees.
  3. Check case collisions on case-insensitive volumes.
  4. Rewrite Git index v2 stat metadata in-process (verify SHA-1 trailer; reject unsafe extensions `link`, `FSMN`, `sdir`, `UNTR`).
  5. Backdate directory mtimes to detect out-of-band file additions before invoking `post-checkout` hook explicitly.
  6. Disabling `fast_worktree_checkout` clears the cache immediately.

### 2.4 Worktree Setup Tracker & Branch Sync

- **Setup tracker state machine:** Track ordered stages (`PREPARING` -> `CLONING` -> `INSTALLING_DEPS` -> `RUNNING_SCRIPTS` -> `READY` | `FAILED` | `CANCELLED`) with monotonic `sequence` per thread, unique `attempt_id`, 4-line output tail buffer, clamped detail/error strings, and `FINISHED_RETENTION = 30 s`.
  - `mark_uncancellable(thread_id)` prevents late cancellation once agent dispatch starts.
  - Ref-counted `hold_workspace` / `await_workspace_release` prevents cleanup from deleting a worktree while an active reader/build holds it.
  - Stream updates over a 1-slot sliding broadcast channel that drops stale sequences.
  - Support retry coordination (`track_workspace_retry` / `stop_workspace_retries`).
- **Branch sync:** Subscribe to `VcsStatusBroadcaster.branch_changes`, serialize per `cwd` with a keyed lock, resolve real paths, re-verify `current_branch(cwd) == expected_ref_name`, and emit `ThreadMetadataUpdate` guarded by `(expected_branch, expected_worktree_path)` in recency order.

### 2.5 Saved-Head, Safe Async Removal & Missing-Worktree Restore

- **Saved-head preservation:** Before removing a non-thread worktree, record its `HEAD` commit under `refs/ferro-studio/removed-worktrees/<sha256(workspace_key)>/<branch_or_detached>` using the ref name (never symref, preventing dangling refs when branches are deleted). Provide `find_saved_worktree_head` and `forget_worktree_head`.
- **Pre-removal safety checks:** Mirror Git's checks before removing a linked worktree: verify registered admin-dir backlink, check `locked` file (recognizing internal `fs-create-<uuid>` creation locks), reject populated submodules unless forced, and report dirty working trees. Support git-annex symlinked `.git` directories.
- **Detached removal worker:** Delegate large directory deletion (e.g., `node_modules`) to a detached worker invocation (`ferro-ai-studio internal remove-worktree-contents`) so server event loops never stall.
  - Refuse mount points and cross-device protected paths.
  - Stage worktree into `<worktree>.removing-*` and persist `<admin_dir>/fs-removing` (`REMOVAL_MARK`). Move `.git` last so interruption preserves metadata.
  - On Windows, clear read-only flags / handle hardlink `EPERM` and unlink junctions before recursive deletion.
  - Provide `remove_rebuildable_folders` (honoring `CACHEDIR.TAG` and refusing directories containing `.git`).
  - `undo_stopped_removal` restores interrupted removals from `REMOVAL_MARK`.
- **Restore missing worktree:** Guarded by a per-workspace lease.
  - Detect deleted directories or directories containing only leftover artifact folders (`node_modules`, `.next`).
  - Clear leftovers without removing the root directory itself (preserves Windows `cwd` handles).
  - Recover `REMOVAL_MARK` and `<admin_dir>/fs-submodules-pending`.
  - Recreate checkout following strict priority: (1) saved checkout ref -> (2) local branch -> (3) published remote branch -> (4) base (`HEAD` / `remote/HEAD`). Also recreate empty scratch folders inside `scratch_folder_root`.
  - Persist pending setup markers under `<state_dir>/pending-worktree-setup/<sha256(resolved_path)>` so `run_setup_once` executes setup scripts exactly once across threads sharing a checkout. Integrate with terminal `cwd` recovery.

### 2.6 Workflow Leases, Shared Checkout Guard, Stacked Actions & Push Hooks

- **`sharedCheckoutGuard` (`assert_checkout_idle`):** Before any ref switch (`switch_ref`, `create_ref --switch`, local PR checkout), refuse the operation if **any** active or archived thread with non-null `activity_run_status` shares the checkout (matching via real paths, symlinks, subdirectories, task folders, and nested repo probes; cap concurrent `realpath` calls at `2` to avoid thread-pool starvation; skip Windows network paths; fail open on transient metadata lookup failure).
- **Per-repository leases:** Wrap `pull_current_branch`, `auto_pull_default_branch`, `create_ref(switch=true)`, `switch_ref`, and local PR checkout in `with_git_checkout_lease(repo_realpath)`. Wrap `run_stacked_action` in `with_git_action_lease(repo_realpath)` (covering local uncommitted mutations).
- **Stacked Git action (`branch -> commit -> push -> pr`):** Emit progress events per stage, enforce `expected_branch`, verify PR head is not equal to base (`ensure_pr_head_is_not_base`), persist base tracking in `branch.<name>.fs-merge-base`, and honor separate `pushRemote` when deciding whether a push is required before opening a PR.
- **Approved push hooks:** Inspect `pre-push` and `reference-transaction` hooks, compute their SHA-256 digests, require explicit approval records (`GitPushHooksUnapproved` error if unapproved or digest changed), and execute approved hooks through temporary shims under `<state_dir>/push-hooks/push-*`.
- **Pull, auto-pull & paused states:** `pull_current_branch` uses `--ff-only`, coordinates with background `status_fetches` keyed by `<common_dir>\0<remote>` to avoid lock races, and reports clean conflict/divergence errors. Detect all paused Git operations: `rebase-merge`, `rebase-apply`, `MERGE_HEAD`, `MERGE_AUTOSTASH`, `CHERRY_PICK_HEAD`, `REVERT_HEAD`, `sequencer`, and `BISECT_LOG`.
- **Status broadcaster & automatic fetch:** Read `default_auto_pull` per project and `automatic_git_fetch_interval` globally. `VcsStatusBroadcaster` caches compact local/remote status, watches `HEAD`, backs off exponentially on remote failures, and streams `status`, `branch_status`, and `branch_changes`.
- **Remote ref parsing:** Pure helpers `parse_remote_names`, `parse_remote_ref_with_remote_names`, and `extract_branch_name_from_remote_ref` handling remotes containing slashes.
- **Repository clone & publish service:** Expose `lookup_repository`, `prepare_clone`, `clone_repository`, `discard_clone`, `publish_repository`, and `publish_host`. Redact URL userinfo and query strings from client clone snapshots and error messages. Support SSH->HTTPS fallback on authentication rejection (and HTTPS->SSH on GitHub when no embedded URL credentials exist).

---

## 3. Checkpointing, Snapshots & Diff Engine

### 3.1 Isolated Checkpoint Store

- **Ref namespace:** `refs/ferro-studio/orchestration/checkpoints/<scope>/<id>`.
- **Operations (`VcsCheckpointOps`):** `prepare_checkpoint`, `capture_checkpoint` (returns `CheckpointRange { from_sha, to_sha, start_head, end_head, unchanged }`), `resolve_clean_head`, `capture_head_checkpoint` (fast path when working tree matches `HEAD`), `mark_checkpoint_scope`, `has_checkpoint_ref`, `list_checkpoint_refs`, `copy_checkpoint_ref`, `copy_checkpoint_ref_if_unchanged`, `prepare_restore`, `is_index_locked`, `restore_checkpoint`, `save_index`, `diff_checkpoints`, `list_authored_paths`, `delete_checkpoint_refs`.
- **Zero-touch user index:** Checkpoint captures NEVER modify the user's `.git/index`. Every capture writes into a temporary `GIT_INDEX_FILE` (`fs-checkpoint-index-*`) and a private `GIT_OBJECT_DIRECTORY` (`<objects>/tmp_objdir-fs-checkpoint-*`) with `GIT_ALTERNATE_OBJECT_DIRECTORIES` pointing at the main object store.

### 3.2 Capture Index Cache

- Persist per-scope scratch indexes at `<git_common_dir>/fs-checkpoint-indexes/<hex(scope)>-<hex(cwd)>/` containing `index.<tree_sha>` and `meta.json` (`scope`, `cwd`, `tree_sha`, `checksum`, `config_fingerprint` hashing relevant Git config plus global/parent `.gitattributes` stat signatures).
- **Claim path:** Hard-link saved index, diff `meta.tree_sha..HEAD`, reset excluded/changed gitlinks/ignored/respelled paths (case and Unicode NFC checks), verify retained blobs via `cat-file --batch-check`, and restore index `mtime` to preserve Git's racy-entry detection.
- **Unchanged fast path:** Run `git status --porcelain=v2` plus in-process `index_has_additional_entries` (capped at `1 MiB` index size) to skip rehashing when clean.
- **Pruning:** Remove idle scratch indexes older than `14 days` and evict LRU beyond `MAX_INDEXES = 32`. `pre-rewind` shares the scope's `ordinal/` index.

### 3.3 Targeted Restore

- Compute `to_delete` and `to_restore` from `git diff-tree -r -z --raw --no-renames` plus `git clean -n -d` dry-run parsing (`parse_clean_dry_run_dirs`).
- Apply targeted restore only when total affected paths `<= 512` (`MAX_TARGETED_RESTORE_PATHS`).
- Automatically fall back to full checkout restore when any condition triggers: `.gitignore`/`.gitattributes` modifications, submodule (`160000`) entries, non-UTF-8 replacement chars (`\u{FFFD}`), case-insensitive path collisions, or file/directory ancestor overlaps.

### 3.4 Diff Generation (Staged, Unstaged, Branch, Checkpoint, Binary & UTF-16)

- **Hardened patch rendering:** Always pass canonical `PATCH_RENDER_PREFIX_ARGS` (disabling external diff drivers, textconv, mnemonic prefixes, and user color settings) so parsers remain deterministic.
- **Checkpoint/turn diff queries:** Cap combined output at `CHECKPOINT_DIFF_MAX_OUTPUT_BYTES = 10_000_000`. Use `list_authored_paths` + `numstat` import detection to exclude commits pulled/rebased from upstream before requesting patches. Batch pathspecs under `MAX_PATHSPEC_CHARS = 24_000` (Windows command-line safety). For multi-repository threads, run diffs with concurrency `6`, sharing the remaining byte budget and appending the truncation marker on a valid UTF-8 boundary.
- **Binary format detection & collapsing:** Treat `pdf`, image (except `.svg`), video, audio, font, archive, `sqlite` (except `.db`), `docx`, `xlsx`, `pptx`, `odt`, `ods`, `odp`, and `epub` files as binary even without NUL bytes in the first 8 KB. Rewrite text hunks to `Binary files <a> and <b> differ` while leaving symlinks (`120000`), gitlinks (`160000`), and truncation markers intact.
- **UTF-16 review diffs:** Decode `utf-16le` and `utf-16be` strictly (rejecting embedded NUL). Render unified patches with `context = 3`, `timeout = 20 ms`, and whitespace-insensitive comparison for `-w` mode.
- **Diff patch parser helpers:** Pure-Ferro `parse_diff_file_revisions`, `parse_diff_file_paths`, `diff_file_section`, and `truncate_long_diff_lines` (preserving headers and UTF-8 scalar boundaries).
- **Review service:** Enforce workspace-bound `cwd` validation against known project roots; expose `get_branch_commits`, `get_diff_preview`, and `get_diff_file_contents`.

---

## 4. Pull Request / Change Request Lifecycle Service

- **Provider registry & facade (`PullRequestService`):** Unifies all built-in `@ferro/source-control@1` drivers and exposes: `list`, `list_stats`, `filter_options`, `routing` / `routing_identity` / `with_routing_credential`, `summary`, `batches_reads`, `merge_lands_stack`, `stack`, `link_stack`, `detail`, `preview`, `checks`, `polls_checks`, `watch_fingerprint`, `activity`, `artifacts`, `changes`, `thread_comments`, `diff`, `diff_file_contents`, `files_viewed` / `set_files_viewed`, `change_breakdown`, `run_action`, `check_logs`, `rerun_checks`, `update`, `comment` / `update_comment`, `submit_review`, `reply_to_thread`, `set_thread_resolution`, `respond_to_thread`, `set_reaction`, `reviewer_candidates` / `request_reviewers`, `label_candidates` / `set_labels`, `invalidate`, `refresh_after_turn`, plus sliding event streams for merges, state changes, refreshes, and linked-thread updates.
- **HTTP streaming diff endpoint:** Serve `GET /api/pull-requests/diff` over HTTP/1.1 with streaming compression and flow control for large patches, gated by orchestration-read scope.
- **Persistent read cache:** Backed by filesystem KV store (`store_id = "pr-v2"`, `ENTRY_TTL_MS = 60_000`, `CONCURRENT_READS = 512`, automatic memory fallback on write error). Use scope-revision invalidation keys; reset cleanly on corrupt schema; prune entries older than `24 h` hourly.
- **Watch service:** `set_watching` records watch state on the thread (rejects subagents with `PullRequestWatchFromSubagent`), seeds `checks_pending_at_start`, short-circuits already-merged/closed PRs, and orders concurrent start/stop mutations with a keyed lock + stop-sequence guard so a stale start cannot resurrect a stopped watch.
- **Target & sync keys:** Canonicalize PR identity `(host, repository, number)` across aliases (Azure DevOps bare names & `visualstudio.com`, GitCafe `/pull/` vs `/pulls/`, `.private` companion repos on TanStack Source, forks via `own_pull_request_repositories`).
- **Linked threads:** Query persisted thread projections via indexed SQLite JSON table lookup excluding deleted threads, side chats, and `stack-dismissed` links; deduplicate after key canonicalization; emit `changed` vs `reordered` notifications.
- **Viewed files tracking:** Support both `"host"` (forge-native) and `"environment"` (local SQLite per-viewer marks) modes. In `"environment"` mode, cache head file revisions (`TTL = 60 s`, stale window `10 min`, cap `64` scopes / `1000` paths, stale-while-revalidate on reads, fresh fetch on write), serialize writes per PR, and mark changed revisions `"dismissed"`.
- **AI Review Guide generator:** Gated by `review_guides_enabled`. Fetch PR base into isolated `refs/ferro-studio/review-guide/<run_id>/base` (removed in finalizer), check out detached worktree `review-guide-*` with `core.hooksPath=/dev/null` (supporting merged PRs via `commit_before_landing` when non-shallow), run guide text generation concurrently with `diff --name-only -z` + `--unified=0`. Normalize output by clamping/merging excerpts (`<= 25` lines), verifying notes fall inside excerpts, deduplicating files, and appending an `"Other files"` stop. Map `(path, line, side)` review positions cleanly across unified patches including renames.
- **Agent credit footer stripping:** `remove_agent_credits(message)` strips known agent `Co-Authored-By:` trailers and `Generated with/by` footers outside fenced and indented code blocks when `remove_agent_credits_on_merge` is requested.
- **Check deduplication & log tailing:** `dedupe_checks` identifies checks by `(workflow_name, name)` with sub-millisecond timestamp comparison and sequence tie-breaking; `rollup_check_statuses` produces `failing | pending | passing | none`; `tail_log_lines` caps check logs at `32_000` chars without splitting UTF-8/surrogate boundaries.
- **CLI close-command detector:** `change_requests_closed_by(cmd)` parses shell wrappers (`<shell> -lc "..."`) and quoted args to detect PR/MR numbers closed or merged via external CLI calls so linked threads refresh promptly.

---

## 5. `@ferro/source-control@1` SPI Contract

Pure-Ferro zero-vtable static dispatch (`ferro` `0.2.0`). Contract ID is exported via function (`pub fn source_control_contract_id() -> str { "@ferro/source-control@1" }`) to avoid cross-namespace string-constant codegen bugs. No untyped maps or stringly-typed escapes appear in public signatures.

### 5.1 Core Types & Error Taxonomy

```ferro
pub fn source_control_contract_id() -> str { "@ferro/source-control@1" }

pub enum ScmProviderKind {
    GitHub,
    GitLab,
    Bitbucket,
    BitbucketDataCenter,
    AzureDevOps,
    Forgejo,
    GitCafe,
    CursorOrigin,
    TanStackSource,
    Unknown,
}

pub enum ScmFailureReason {
    MissingTool,
    Unauthenticated,
    Forbidden,
    RateLimited,
    NotFound,
    Failed,
}

pub struct ScmError {
    pub provider: ScmProviderKind,
    pub operation: str,
    pub reason: ScmFailureReason,
    pub detail: str,
    pub retry_at_ms: Option<u64>,
    pub rate_limit_resource: Option<str>,
    pub access_hint: Option<str>,
}

pub enum ChangeRequestAction {
    Merge,
    Ready,
    Draft,
    Close,
    Reopen,
    DeleteBranch,
    UpdateBranch,
    EnableAutoMerge,
    DisableAutoMerge,
    Revert,
    ApproveWorkflows,
}

pub enum MergeMethod { Merge, Squash, Rebase, FastForward }
pub enum UpdateMethod { Merge, Rebase }
pub enum ReviewVerdict { Comment, Approve, RequestChanges }
pub enum ViewedFilesMode { None, Host, Environment }

pub struct ScmReviewCapabilities {
    pub inline_comment: bool,
    pub range_comment: bool,
    pub reply: bool,
    pub resolve: bool,
    pub verdicts: Vec<ReviewVerdict>,
}

pub struct ScmPullRequestCapabilities {
    pub diff: bool,
    pub comment: bool,
    pub actions: Vec<ChangeRequestAction>,
    pub merge_methods: Vec<MergeMethod>,
    pub update_methods: Vec<UpdateMethod>,
    pub delete_branch: bool,
    pub search: bool,
    pub reactions: bool,
    pub mentions: bool,
    pub labels: bool,
    pub stacks: bool,
    pub stack_actions: bool,
    pub stack_auto_merge: bool,
    pub artifacts: bool,
    pub checks_always_report: bool,
    pub withheld_file_diff: bool,
    pub viewed_files: ViewedFilesMode,
    pub review: ScmReviewCapabilities,
    pub request_reviewers: bool,
    pub list_reviewer_candidates: bool,
    pub search_reviewer_candidates: bool,
    pub edit_change_request: bool,
    pub edit_comment: bool,
    pub maintainer_edits: bool,
    pub reference_sigils: Vec<str>,
}

pub struct HostAccountChoice {
    pub account: Option<str>,
    pub enabled: bool,
    pub owners: Vec<NamedAccountRule>,       // lowercased owner -> login
    pub repositories: Vec<NamedAccountRule>, // lowercased owner/name -> login
}

pub struct ScmMediaUrl {
    pub fetch_url: str,
    pub file_name: str,
    pub kind: MediaPreviewKind, // Image | Video | Unknown
    pub immutable: bool,
}
```

### 5.2 Traits (Zero-Vtable Static Dispatch)

```ferro
pub trait SourceControlDefinition {
    fn kind(self) -> ScmProviderKind;
    fn label(self) -> str;
    fn picker_label(self) -> str;
    fn public_host(self) -> Option<str>;
    fn default_clone_transport(self) -> CloneTransport; // Https | Ssh
    fn change_request_url(self, input: ChangeRequestUrlInput) -> Option<str>;
    fn parse_change_request_url(self, raw_url: str) -> Option<ParsedChangeRequestUrl>;
    fn commit_url(self, input: CommitUrlInput) -> Option<str>;
    fn parse_commit_url(self, raw_url: str, known_host: bool) -> Option<CommitLink>;
    fn parse_issue_url(self, raw_url: str, known_host: bool) -> Option<IssueLink>;
    fn repository_url_from_page(self, raw_url: str, known_host: bool) -> Option<str>;
    fn change_request_head_ref(self, number: u64) -> Option<str>;
    fn checkout_command(self, input: CheckoutInput) -> Option<str>;
    fn recognize_remote(self, remote: GitRemoteHost) -> Option<ScmProviderInfo>;
    fn canonical_repository_key(self, key: str, known_host: bool) -> Option<str>;
    fn media_url(self, raw_url: str) -> Option<ScmMediaUrl>;
    fn review_summary_required(self, verdict: ReviewVerdict) -> bool;
}

pub trait SourceControlProvider {
    fn kind(self) -> ScmProviderKind;
    fn list_change_requests(self, req: ListCrRequest) -> Result<Vec<ChangeRequest>, ScmError>;
    fn get_change_request(self, req: GetCrRequest) -> Result<ChangeRequest, ScmError>;
    fn create_change_request(self, req: CreateCrRequest) -> Result<Option<CreatedChangeRequest>, ScmError>;
    fn get_repository_clone_urls(self, req: CloneUrlsRequest) -> Result<RepoCloneUrls, ScmError>;
    fn create_repository(self, req: CreateRepoRequest) -> Result<RepoCloneUrls, ScmError>;
    fn get_default_branch(self, req: RepoContextRequest) -> Result<Option<str>, ScmError>;
    fn checkout_change_request(self, req: CheckoutCrRequest) -> Result<bool, ScmError>;
}

pub trait PullRequestProvider {
    fn kind(self) -> ScmProviderKind;
    fn capabilities(self) -> ScmPullRequestCapabilities;
    fn get_viewer(self, req: ViewerRequest) -> Result<str, ScmError>;
    fn get_viewer_permissions(self, req: PermissionsRequest) -> Result<CrViewerPermissions, ScmError>;
    fn list_change_requests(self, req: PrListRequest) -> Result<PrPage, ScmError>;
    fn get_change_request(self, req: PrRefRequest) -> Result<PrDetail, ScmError>;
    fn get_activity(self, req: ActivityRequest) -> Result<PrActivity, ScmError>;
    fn get_diff(self, req: DiffRequest) -> Result<DiffSlice, ScmError>;
    fn get_diff_file_contents(self, req: DiffFileRequest) -> Result<DiffFileContents, ScmError>;
    fn run_action(self, req: PrActionRequest) -> Result<Option<PrSummary>, ScmError>;
    fn update_change_request(self, req: UpdateCrRequest) -> Result<bool, ScmError>;
    fn post_comment(self, req: CommentRequest) -> Result<bool, ScmError>;
    fn submit_review(self, req: SubmitReviewRequest) -> Result<bool, ScmError>;
    fn reply_to_thread(self, req: ThreadReplyRequest) -> Result<bool, ScmError>;
    fn set_thread_resolution(self, req: ThreadResolveRequest) -> Result<bool, ScmError>;
    fn set_reaction(self, req: ReactionRequest) -> Result<bool, ScmError>;
    fn list_reviewer_candidates(self, req: ReviewerQuery) -> Result<ReviewerPage, ScmError>;
    fn set_reviewer_request(self, req: ReviewerMutation) -> Result<bool, ScmError>;
    fn subscribe_change_request_events(mut self, req: PrRefRequest) -> Result<Option<EventStreamId>, ScmError>;
}

pub trait SourceControlHost {
    fn get_settings(self) -> Result<StudioSettings, str>;
    fn get_settings_with_secrets(self, kind: ScmProviderKind) -> Result<StudioSettings, str>;
    fn update_settings(self, patch: SettingsPatch) -> Result<StudioSettings, str>;
    fn run_process(self, spec: ProcessSpec) -> Result<ProcessOutput, ScmError>;
    fn run_git(self, spec: GitCommandSpec) -> Result<ProcessOutput, ScmError>;
}
```

### 5.3 Registry Ordering Rules

Exact registration, URL-claim, and remote-recognition precedence preserved from `source-control-definitions`:

- **Display & default order:** `github`, `cursor-origin`, `gitlab`, `gitcafe`, `tanstack-source`, `forgejo`, `bitbucket`, `bitbucket-data-center`, `azure-devops` (GitHub is the fallback default for unknown hosts).
- **URL claim priority (`claim_change_request_urls_first`):** `gitcafe`, `tanstack-source`, `cursor-origin`, `azure-devops`, `gitlab` — ensures specific routes (e.g., GitLab `/-/`) claim before GitHub/Forgejo's generic path patterns.
- **Remote recognition priority (`recognize_remotes_in`):** `gitcafe`, `tanstack-source`, `cursor-origin`, `forgejo`, `github`, `gitlab`, `azure-devops`, `bitbucket-data-center`, `bitbucket` — ensures self-hosted Bitbucket Data Center is matched before Bitbucket Cloud.
- **Host credential precedence:** `host_accounts_for` resolves login rules most-specific-first: `repositories[owner/name]` -> `owners[owner]` -> `account`.
- **Rate-limit coordinator:** Per-`(provider, host, credential_scope)` cooldown tracker (`FALLBACK_COOLDOWN = 30 s`, `MAX_FALLBACK_COOLDOWN = 15 min`, exponential doubling, generation/lease deduplication across concurrent 429s, `Interactive` flag bypasses background pauses, parses `Retry-After` seconds or HTTP-date).
- **Discovery safety:** Check executable presence on `PATH` before spawning; apply `5 s` CLI / `3 s` API probe timeouts; support `rejected_version_means_missing` for binary name collisions (e.g., `gt` = Graphite vs Gitea); emit macOS `EBADARCH (-86)` wrong-CPU repair hints; scrub `token:` and `token scopes:` lines from auth probe output.
- **Error transport sanitization:** `transport_safe_scm_error_value` strips ASCII control chars, URL userinfo, query strings, and fragments, capping at `256` code units without splitting UTF-8/surrogate boundaries.

---

## 6. Complete Host Adapter Specifications & Capability Matrix (All 10 Packages)

### 6.1 Cross-Host Capability Matrix

| Host (`kind`) | Public Host / Scope | CR Term | Auth Precedence | Transport | PR Actions | Merge Methods | Stacks | Viewed Files | Review (`inline / range / reply / resolve`) | Search / React / Labels | Issue Tracker | Outbound Events |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub** (`github`) | `github.com`, `*.ghe.com`, GHES | PR | Settings token > App device flow > `FERRO_GITHUB_TOKEN` / `GH_TOKEN` / `GITHUB_TOKEN` (or `GH_ENTERPRISE_TOKEN` w/ `GH_HOST`) > `gh auth token` | GraphQL + REST; `gh` CLI (limit 4), HTTP (limit 8) | merge, ready, draft, close, reopen, delete-branch, update-branch, auto-merge±, revert, approve-workflows | merge, squash, rebase | Yes (`stack_actions`, `stack_auto_merge`) | Host | Y / Y / Y / Y (`comment, approve, request-changes`) | Y / Y / Y | Full (10/10) | **SSE** |
| **GitLab** (`gitlab`) | `gitlab.com`, `altssh.gitlab.com`, `gitlab` label | MR | `glab` CLI stored login only (strips env tokens, disables CI autologin) | `glab api` REST `/api/v4/...` (+ selective GraphQL), `glab mr checkout` | merge, ready, draft, close, reopen, delete-branch, update-branch (`rebase`), auto-merge±, revert | merge, squash, rebase | No | Environment | Y / Y / Y / Y (`comment, approve, request-changes`) | Y / Y / Y | Full (10/10) | None (poll) |
| **Bitbucket Cloud** (`bitbucket`) | `bitbucket.org`, `*.bitbucket.org` | PR | Settings (`access_token` > `email`+`api_token`) > env (`FERRO_BITBUCKET_*`) | REST `api.bitbucket.org/2.0` (limit 4, 8 MiB) | merge, close | merge, squash, rebase | No | Environment | Y / N / Y / Y (`comment, approve, request-changes`) | Y / N / N | None | None (poll) |
| **Bitbucket Data Center** (`bitbucket-data-center`) | Self-hosted (`server_url` setting) | PR | Settings-only (`server_url` + `access_token`, `x-atlassian-token: no-check`) | REST `<base>/rest/api/latest/...` (limit 4, 16 MiB) | merge, ready, draft, close, reopen, delete-branch, update-branch (`rebase`), auto-merge± | merge, squash, rebase, fast-forward | No | Environment | Y / N / Y / Y (`comment, approve, request-changes`) | Y / Y / N | None | None (poll) |
| **Azure DevOps** (`azure-devops`) | `dev.azure.com`, `*.visualstudio.com` | PR | `az` CLI session (`az devops login`) | `az repos pr` & `az devops invoke` (120 s timeout) | merge, ready, draft, close, reopen, auto-merge± | merge, squash, rebase | No | Environment | N / N / N / N (verdicts: `[]`; `comment: false`, `request_reviewers: true`) | N / N / N | 9/10 (`templates: false`; reactions comment-only) | None (poll) |
| **Forgejo / Gitea** (`forgejo`) | `codeberg.org`, `gitea.com`, self-hosted | PR | `fj` `keys.json` token OR `gt auth status --json` | Hybrid: HTTP (`Authorization: token`) for `fj`; `gt` CLI (16 MiB) | merge, ready, draft, close, reopen, update-branch (`merge, rebase`), auto-merge± | merge, squash, rebase, fast-forward | No | Environment | Y / N / N / N (`request-changes` requires summary) | N / Y / Y | Full (10/10) | None (poll) |
| **GitCafe** (`gitcafe`) | Closed allowlist: `git.cafe`, `staging.git.cafe` | PR | Settings `token` (`git.cafe` only) > `CAFE_TOKEN` > `cafe auth http credential` (stdin) | REST `https://<host>/api/...` (Bearer); `cafe` CLI auth/checkout | merge, ready, draft, close, reopen, update-branch (`rebase`) | merge, squash, rebase | Yes (`stack_actions`) | None | N / N / Y / Y (line comments via revision-fenced drafts) | Y / Y / Y | Read-only (`search` only) | None (poll) |
| **Cursor Origin** (`cursor-origin`) | Git: `origin.cursor.com`; Web: `cursor.com/codebase` | PR | `origin auth token` CLI session (`Semaphore(1)`, `session_epoch` guard) | REST `api.cursor.com/v1/origin/repos/...` (keep-alive, 8 MB) | merge, ready, draft, close, reopen | merge, squash | No | None | Y / N / Y / Y (`comment, approve, request-changes`; no reviewers) | N / N / N | None | None (poll) |
| **TanStack Source** (`tanstack-source`) | `source.tanstack.com` | PR | Settings token > `SRC_TOKEN` (scoped to `SRC_HOST`) > `src auth token` | REST `source.tanstack.com/api/v1/...`; `src` CLI auth/checkout | merge, ready, draft, close, reopen, update-branch (`merge, rebase`), auto-merge±, revert | merge, squash | Yes (`stack_actions: false`; merge lands lower layers) | None | Y / Y / Y / Y (`approve, request-changes, comment`) | Y / N / Y | 8/10 (`reactions: false`, `templates: false`) | **SSE** |
| **Testing Harness** (`source-control-testing`) | Synthetic / local Git | PR | In-memory settings ref | In-memory mocks OR real `git` subprocess | Full mock defaults | merge | Configurable | Configurable | Full mock defaults | Full mock defaults | Optional | Optional |

### 6.2 Webhook Policy (All 10 Packages)

Zero inbound webhook receivers exist inside `@ferro/source-control@1` host adapters. Inbound webhooks (for automated workflow/task triggers) are owned exclusively by the control-plane webhook ingress (`/api/hooks/:hookId/:token`, specified in PRD 05). Within source-control adapters, realtime change-request updates use outbound SSE subscriptions strictly on **GitHub** and **TanStack Source**; the remaining 7 host adapters use watch-coordinated polling with `get_change_request_watch_fingerprint`.

### 6.3 Individual Host Adapter Engineering Specs

1. **GitHub (`source-control-github`):**
   - API URLs: `github.com` -> `api.github.com`; `*.ghe.com` -> `api.<host>`; GHES -> `https://<host>/api/v3` and `/api/graphql`. Headers: `x-github-api-version: 2022-11-28`, `user-agent: ferro-ai-studio`.
   - Quota & ETag: Per-`(host, resource, credential_scope)` balance tracking retaining `RESERVE_RATIO = 0.1` for interactive requests; multiple concurrent reset windows tracked independently. Classify HTTP 429, GraphQL `RATE_LIMITED` (even on HTTP 200), and 403 remaining=0/abuse text into primary vs secondary rate limits. Revalidate checks/statuses/actions runs with `If-None-Match` ETag (304 consumes 0 quota; `30 min` TTL, cap `128`, keyed by `credential_fingerprint`).
   - App sign-in & access: OAuth device-code flow (configured via `github_app_client_id`), refresh `5 min` pre-expiry under mutex, installation/repo coverage cache (`2 min` TTL / `30 s` failure; defaults to `"covered"` on outage to prevent noisy fallback). Skipped when personal mode or owner/repo account rules apply.
   - Media proxy: Handle `raw.githubusercontent.com`, LFS `media.githubusercontent.com`, `/user-attachments/assets/...`, legacy assets, private release assets (via API asset ID), and SAML SSO fallback rendering `POST /markdown` (`mode: "gfm"`) to extract signed `private-user-images.githubusercontent.com?jwt=` URLs (`4 min` cache, cap `64`).
   - Stacked PRs: Support `/stacks?pull_request=<n>` plus local temp-dir `git rebase --onto` cascade push with `--force-with-lease`, `commit.gpgsign=false`, and token passed via `http.<remote>.extraheader` (never in URL or argv).
   - SSE events: `POST /event-subscriptions` subscribing to `review.submitted`, `head.changed`, `state.changed`, `merge_conflict`, and `check_suite.status.changed`. Verify `events_url` origin equals `https://api.github.com`. Silence limit `45 s`, pause `1 h` on 403/404 (falling back to personal credential once), pause `10 min` on 422, max `6` failures / `60 s` backoff.
   - Agent environment injection: Inject `GH_TOKEN` for chosen login on `github.com` / `*.ghe.com` checkouts when not overridden by the provider instance.
   - URLs & flags: `/<repo>/pull/<n>`, `/<repo>/commit/<sha>`, `refs/pull/<n>/head`, `/issues/<n>` autolink candidate rewrite, `change_request_list_scope = host`, `github_emoji`, `page_relative_links`, `hard_line_breaks`, `checks_always_report`, `withheld_file_diff`, `artifacts`.

2. **GitLab (`source-control-gitlab`):**
   - Exclusively via `glab` CLI; scrub `GITLAB_TOKEN`, `GITLAB_ACCESS_TOKEN`, `OAUTH_TOKEN`, and `CI_JOB_TOKEN`, and force `GLAB_ENABLE_CI_AUTOLOGIN=false` so remote URLs never leak ambient tokens. Verify stored token is host-specific (not top-level default) before trusting `--host`. Refresh OAuth2 via `glab api --hostname <login> user`. Cache `5 min` / `10 s` missing.
   - Output cap `8_000_000` bytes (accounts for `\u003c`-escaped descriptions). Support `glab mr accept` merge alias.
   - URLs: Require `/-/` separator, exclude `/groups/`, canonicalize `altssh.gitlab.com` -> `gitlab.com`, support `/-/issues/incident/<iid>` and `/-/work_items/<iid>`, `+`/`+s` reference format suffixes, `refs/merge-requests/<n>/head`, and `omits_review_verdicts = true`.
   - Media proxy: Project-relative `/uploads/<32-hex>/<name>` fetched via GitLab 17.4+ `/api/v4/projects/<id>/uploads/<secret>/<file>` (manual redirects max `3`, fallback on 401 / pre-17.4).

3. **Bitbucket Cloud (`source-control-bitbucket`):**
   - Dual credential model: scoped Bearer `access_token` OR Atlassian Basic `email:api_token`, validated strictly against `HEADER_SAFE = /^[\x21-\x7e]+$/`.
   - Cloud-only unless `FERRO_STUDIO_BITBUCKET_API_BASE_URL` overrides `https://api.bitbucket.org/2.0`. Canonicalize `ssh.bitbucket.org` and `altssh.bitbucket.org` -> `bitbucket.org`.
   - No CLI; `checkout_command` emits `git clone --single-branch --branch <head> ...`. Background GETs honor `SourceControlRateLimit` pauses; interactive calls and writes bypass.

4. **Bitbucket Data Center (`source-control-bitbucket-data-center`):**
   - Settings-only (`server_url`, `access_token`). Attach `Authorization: Bearer <token>` and `x-atlassian-token: no-check`. Resolve viewer identity from `x-ausername` response header on `/rest/api/latest/application-properties`.
   - Parse mount subpaths, `/projects/KEY/repos/slug`, `/users/name/repos/slug` (`~name`), and `/scm/KEY/slug.git`; preserve HTTP port in `authority`.
   - Rewrite Bitbucket's `src://` / `dst://` diff headers back to `a/` / `b/` while tracking hunk line counts so body lines matching `-- src://x` are never corrupted.
   - Manual redirects max `3` constrained below configured `server_url`. Parse `retry-after` and `x-ratelimit-interval-seconds`. Page size `100`, max `20` pages. `new_repository_owner` maps to `~<lowercased_account>`.

5. **Azure DevOps (`source-control-azure-devops`):**
   - `az` CLI subprocess (`AZ_TIMEOUT_MS = 120_000` to tolerate endpoint security scanning overhead). On Windows, bypass `.cmd`/`.bat` shims for MSI (`wbin\az.cmd`) and ZIP (`bin\az.cmd`) installs by spawning `<install>\python.exe -IBm azure.cli` directly with `AZ_INSTALLER`.
   - Pure-Ferro ZIP reader for Azure deflate blob batch responses (`--area git --resource blobs`): reject ZIP64, enforce `max_entry_bytes` / `max_total_bytes`, detect UTF-16 BOM / binary NUL bytes, strip UTF-8 BOM strictly.
   - Client-side unified patch synthesis pinned by `<iteration_id>:<file_index>` cursor with budgets: `MAX_FILE_BYTES = 512 KiB`, `MAX_FILE_DIFF_EDITS = 2_000`, `MAX_FILE_DIFF_MILLIS = 2_000`, `MAX_DIFF_SLICE_EDITS = 6_000`, `MAX_DIFF_SLICE_BYTES = 256 KiB`, `MAX_DIFF_SLICE_FILES = 300`.
   - Canonicalize `ssh.dev.azure.com/v3/...`, `vs-ssh.visualstudio.com/v3/...`, and `*.visualstudio.com/[DefaultCollection/]<proj>/_git/<repo>` -> `dev.azure.com/<org>/<proj>/_git/<repo>`; keep `.git` suffixes; percent-decode `repository_selector` (`az` treats escapes literally -> 404). `can_read_change_request_on_host` returns `false`.

6. **Forgejo / Gitea (`source-control-forgejo`):**
   - Dual CLI support: `fj` (`>= 0.6`, reads token directly from platform `keys.json` and calls HTTP with `Authorization: token <t>`, max `5` redirects within API base, maps TLS errors to `NODE_EXTRA_CA_CERTS`/CA trust hint) and `gt` (`>= 2.0`, subprocess with `gt auth status --json`, `rejected_version_means_missing` prevents Graphite CLI collision). Recognize legacy `tea` in CLI close regexes.
   - Require review summary text when verdict is `RequestChanges`. Enforce mount-path prefix in `can_read_change_request_on_host`. `checkout_command` fetches `refs/pull/<n>/head` directly (`fj` lacks checkout-by-number).

7. **GitCafe (`source-control-gitcafe`):**
   - Closed 2-host allowlist (`git.cafe`, `staging.git.cafe`). Settings `token` applies to `git.cafe` only; falls back to `CAFE_TOKEN` then `cafe auth http credential --host https://<host>/api get` over stdin (keeping token out of argv/logs; invalidates on 401).
   - `canonicalize_pull_request_url` normalizes `/pull/<n>` and `/pulls/<n>` -> `/pulls/<n>`. Follow 307/308 redirects within same-origin `/api/` preserving method/body (handles provisional PR renumbering after GitHub sync). Line comments use revision-fenced review drafts (`inline_comment = false`).

8. **Cursor Origin (`source-control-cursor-origin`):**
   - Split hostnames: Git remotes use `origin.cursor.com`; web UI uses `cursor.com/codebase/<owner>/<repo>/pull/<n>` (`www.cursor.com` accepted).
   - Direct REST to `https://api.cursor.com/v1/origin/repos/<owner>/<repo>/...` with keep-alive, `30 s` timeout, `8 MB` cap. Borrow token from `origin auth token` serialized by mutex (`5 min` cache / `10 s` missing; single 401 refresh guarded by `session_epoch` to prevent stale invalidation).

9. **TanStack Source (`source-control-tanstack-source`):**
   - Host restricted to `source.tanstack.com`; register unconditionally behind the standard driver registry (no hidden beta flag discrepancy).
   - Auth: Settings `token` > `SRC_TOKEN` (scoped to `SRC_HOST`) > `src auth token` (strips `SRC_TOKEN`, sets `SRC_NO_TELEMETRY=1`).
   - Normalize `@owner` / `%40owner` URL prefixes and `.private` companion repositories (`<owner>/<name>.private` maps to PRs on `<owner>/<name>`).
   - Fetch `/[@]<owner>/<repo>/assets/<path>[?v=<digits>]` with bearer token; **never** mark `immutable` so revoked private assets aren't cached past access loss.
   - Merge separately paginated `open`/`closed` lists newest-first with watermark cursor `<created_at>.<number>~<state>:(-|0|p<base64url>)`.
   - SSE events: `GET /api/v1/repos/<repo>/events?scope=pr&number=<n>` with custom line-by-line frame reader supporting id-only cursor frames and `: ok` keep-alives every `15 s`. Treat `60 s` server stream close as healthy reconnect (`HEALTHY_AFTER = 30 s`, `SILENCE_LIMIT = 45 s`, stop on 401/403/404, max `6` failures / `60 s` backoff).

10. **Testing Harness (`source-control-testing`):**
    - Ship pure-Ferro `TestSourceControlHost` (in-memory settings ref, configurable process/Git handlers that fail loudly when unexpected, plus `with_real_git` mode running real `git` with `1 MB` cap and truncation marker).
    - Ship `FakeSourceControlDriver` (full-capability PR provider defaults, configurable `pull_requests: None` for readless hosts, scripted errors/rate-limits/SSE streams) and executable `run_source_control_tck<D: SourceControlDriver>` verifying URL round-trips, error sanitization, rate-limit backoff, capability honesty, and checkout/diff contracts.

### 6.4 Native GitHub Project Management (`GitHubProjectService`)

> **Pluggable Seam Boundary (`PRD 00 §4.3`):** `GitHubProjectService` is the **initial built-in default provider** for **`@ferro/project-host@1`** (`ProjectHostProvider`), and Northstar is the initial default for **`@ferro/roadmap-provider@1`** (`RoadmapProvider`). GitLab, Forgejo/Gitea, Bitbucket Cloud/DC, Azure DevOps, local Git, or external MCP/CLI plugins can replace or run alongside GitHub per scope (`providers.toml`) behind explicit capability flags with zero hard-coded UI coupling.

Extends the GitHub adapter from pull-request operations into a full native project control surface backing the **`Projects ⌥⌘4`** deck ([`docs/DESIGN-VISION-V3.md`](../DESIGN-VISION-V3.md)):

- **Multi-repo portfolio discovery:** Enumerate authenticated user and organization repositories (`Orgs` / `Repos` / `Local`) with visibility, default branch, latest CI rollup, open PR/issue counts, topics, and local checkout correlation.
- **GitFlow provisioning & CoW clone-to-project:** Create repositories (with optional private/public policy, default GitFlow branches, and topic metadata) or clone existing GitHub repositories directly into managed Studio projects using `clonefile(2)` CoW worktree roots (`~/.worktrees/<repo>/<task>-<slug>`) and one-click `New Worktree & Thread`.
- **Branches, tags & GitHub Rulesets:** List and inspect branch roles (`main`, `develop`, `feat/*`, `release/*`, orphan `northstar-roadmap`), tags, and active branch rulesets (displaying ID, target ref, deletion/non-fast-forward blocks, PR requirement, required status checks, and bypass actors — e.g., `northstar-roadmap-protection`).
- **GitHub Actions CI/CD control:** Inspect workflow runs for thin-caller `.github/workflows/ferro.yml` (`Helms-AI/ferro-workflows@v1`) and project workflows, tail step logs (capped at `32_000` chars), trigger `workflow_dispatch`, and rerun failed jobs.
- **Issues, Milestones, Projects v2, Discussions & Northstar sync:** Unified read/write access to repository issues, Wave/release milestones (`Wave 0`–`Wave 5`), Projects v2 item statuses, Discussions enablement, and `/wiki/Trajectory` sync indicator without editing sibling repositories.
- **SemVer Releases:** List releases, draft release notes from merged PRs, and inspect attached checksum assets (`SHA256SUMS.txt`).
- **Webhooks & Actions secret-names inventory:** Display configured repository topics, webhook delivery statuses, and **secret names only** (never values, headers, or tokens).
- **Auth, quota & SSE telemetry:** Surface GitHub App OAuth device-flow state (`5 min` pre-expiry refresh), repo-scoped `GH_TOKEN` injection state, REST core / GraphQL quota meters with `10%` reserve tick, ETag 304 hit rate, and live outbound SSE event stream health (`review.submitted`, `check_suite.status.changed`, `head.changed`, `push`).

---

## 7. Requirements & Acceptance Criteria (`SCM-001` – `SCM-056`)

### 7.1 Git Process, Worktrees & Isolation
- **`SCM-001`** *(Must)*: Strip inherited `GIT_DIR`, `GIT_WORK_TREE`, `GIT_COMMON_DIR`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY`, and `GIT_ALTERNATE_OBJECT_DIRECTORIES`; inject `LANGUAGE=C`, `safe.bareRepository=explicit`, `maintenance.auto=false`, `gc.auto=0`, `fetch.hideRefs=worktrees`, and `GIT_CEILING_DIRECTORIES` on every Git spawn.
- **`SCM-002`** *(Must)*: Spawn all Git and host-CLI commands via argument arrays without shell interpolation.
- **`SCM-003`** *(Must)*: Enforce bounded concurrency pools (`8` VCS foreground, `4` non-Git CLI, `3` background, `2` background Git, per-host keyed pools) and dedicated 1-permit `CheckpointPreparation` lane.
- **`SCM-004`** *(Must)*: Verify `(dev, ino, birthtime_ns)` before removing any `index.lock` file; retry Windows `EPERM`/`EBUSY`/`EACCES` `6x` exponential (`50 ms` base).
- **`SCM-005`** *(Must)*: Name refresh index copies `index.fs-refresh-<ts>-<pid>-<id>` and delete copy + `.lock` on all exit paths.
- **`SCM-006`** *(Must)*: Enforce managed worktree root validation (absolute, non-root, `~`-expanded) and strict 2-segment resolved path invariant `<managed_root>/<repo_slug>/<branch_slug>`.
- **`SCM-007`** *(Must)*: Detect bare and worktree-container repositories accurately via gitfile target + `worktree list --porcelain` (with `-z` fallback).
- **`SCM-008`** *(Should)*: Implement macOS `clonefile(2)` CoW worktree checkout cache behind isolated `providers/macos-arm64/checkout_cloner.ferro` with Git `>= 2.42`, SHA-1, same-device, non-sparse, non-LFS, and index-v2 checksum checks; retain `3` buckets/repo, rebuild at `>= 500` changed files, GC at `30 days`.
- **`SCM-009`** *(Must)*: Fall back seamlessly from CoW checkout cache to standard `git worktree add` on Linux/Windows, cross-volume targets, or when disabled.
- **`SCM-010`** *(Must)*: Implement `WorktreeSetupTracker` with ordered stages, monotonic per-thread sequence, 4-line tail buffer, `mark_uncancellable`, ref-counted workspace holds, and `30 s` finished retention.
- **`SCM-011`** *(Must)*: Sync live branch changes into thread metadata via keyed per-`cwd` lock and `(expected_branch, expected_worktree_path)` compare-and-swap.
- **`SCM-012`** *(Must)*: Preserve non-thread `HEAD` under `refs/ferro-studio/removed-worktrees/<sha256(workspace_key)>/<branch_or_detached>` prior to worktree removal.
- **`SCM-013`** *(Must)*: Execute large worktree deletions via detached child worker using `REMOVAL_MARK` staging, moving `.git` last, refusing mount points/cross-device paths, and supporting `undo_stopped_removal`.
- **`SCM-014`** *(Must)*: Restore missing or leftover-only worktrees via priority order (saved checkout -> local branch -> remote branch -> base) without deleting root directory, persisting `run_setup_once` markers.
- **`SCM-015`** *(Must)*: Enforce `sharedCheckoutGuard` (`assert_checkout_idle`) blocking ref switches when any active or archived thread with active run status shares the checkout.
- **`SCM-016`** *(Must)*: Serialize checkout-mutating operations with `with_git_checkout_lease` and stacked actions with `with_git_action_lease`.
- **`SCM-017`** *(Must)*: Execute `run_stacked_action` (`branch -> commit -> push -> pr`) with progress streaming, `expected_branch` verification, base-equals-head refusal, and `pushRemote` awareness.
- **`SCM-018`** *(Must)*: Digest `pre-push` and `reference-transaction` hooks, reject unapproved/changed digests (`GitPushHooksUnapproved`), and run approved hooks via isolated temp shims.
- **`SCM-019`** *(Must)*: Perform `--ff-only` pulls coordinated with background status fetches per `<common_dir>\0<remote>` and report all 8 paused Git operation states accurately.
- **`SCM-020`** *(Must)*: Provide `VcsStatusBroadcaster` with `HEAD` watching, configurable auto-fetch interval, exponential remote-poll backoff, and change streams.

### 7.2 Checkpoints & Diffs
- **`SCM-021`** *(Must)*: Store checkpoints under `refs/ferro-studio/orchestration/checkpoints` using isolated temp `GIT_INDEX_FILE` and `tmp_objdir` so user `.git/index` is never modified.
- **`SCM-022`** *(Must)*: Persist per-scope capture index caches under `<git_common_dir>/fs-checkpoint-indexes/` with config/gitattributes fingerprinting, blob verification, racy-entry `mtime` restore, `14 d` idle / `32` max pruning.
- **`SCM-023`** *(Must)*: Use targeted restore when affected paths `<= 512` and fall back to full restore on ignore/attribute edits, submodules, non-UTF-8 paths, case collisions, or ancestor overlaps.
- **`SCM-024`** *(Must)*: Cap combined checkpoint diff output at `10_000_000` bytes, exclude imported upstream commits via `list_authored_paths`, batch pathspecs under `24_000` chars, and truncate on valid UTF-8 boundaries.
- **`SCM-025`** *(Must)*: Always pass `PATCH_RENDER_PREFIX_ARGS` when generating diffs for parsing.
- **`SCM-026`** *(Must)*: Collapse binary format patches (`pdf`, images except `.svg`, media, fonts, archives, office, `sqlite` except `.db`) to `Binary files <a> and <b> differ` while preserving symlinks and gitlinks.
- **`SCM-027`** *(Must)*: Render strict UTF-16 LE/BE review diffs (rejecting embedded NUL) with `context = 3`, `20 ms` timeout, and whitespace-ignore option.
- **`SCM-028`** *(Must)*: Enforce workspace-bound `cwd` checks on all `ReviewService` read endpoints.

### 7.3 Pull Request Lifecycle Service
- **`SCM-029`** *(Must)*: Implement persistent PR read cache (`pr-v2`, `60 s` TTL, `512` concurrent reads, revision invalidation, `24 h` hourly prune, automatic memory fallback).
- **`SCM-030`** *(Must)*: Implement `PullRequestWatchService` rejecting subagent watches and guarding concurrent start/stop races with keyed locks and stop sequence numbers.
- **`SCM-031`** *(Must)*: Canonicalize PR keys across hosts, aliases, `.private` companion repos, and forks; deduplicate linked threads via indexed SQLite JSON queries excluding side chats and `stack-dismissed` links.
- **`SCM-032`** *(Must)*: Support both `"host"` and `"environment"` viewed-file tracking with head revision caching (`60 s` TTL / `10 min` stale) and automatic `"dismissed"` transition on file change.
- **`SCM-033`** *(Should)*: Implement AI Review Guide generator over detached `review-guide-*` worktrees with `core.hooksPath=/dev/null`, `<= 25`-line excerpt clamping, and rename-aware `(path, line, side)` position mapping.
- **`SCM-034`** *(Must)*: Serve `GET /api/pull-requests/diff` with streaming compression and orchestration-read authorization.
- **`SCM-035`** *(Must)*: Strip known agent `Co-Authored-By:` and `Generated with/by` footers outside code blocks when `remove_agent_credits_on_merge` is enabled.
- **`SCM-036`** *(Must)*: Deduplicate CI checks by `(workflow_name, name)` with sub-millisecond timestamps and cap check log tails at `32_000` chars without splitting UTF-8/surrogate pairs.

### 7.4 Unified `@ferro/source-control@1` & All 10 Host Packages
- **`SCM-037`** *(Must)*: Export `@ferro/source-control@1` as pure-Ferro zero-vtable traits (`SourceControlDefinition`, `SourceControlProvider`, `PullRequestProvider`, `SourceControlHost`) with zero untyped maps.
- **`SCM-038`** *(Must)*: Enforce exact URL-claim order (`gitcafe`, `tanstack-source`, `cursor-origin`, `azure-devops`, `gitlab`, then defaults) and remote-recognition order (`bitbucket-data-center` before `bitbucket`).
- **`SCM-039`** *(Must)*: Implement `SourceControlRateLimit` per `(provider, host, credential_scope)` with `30 s`–`15 min` exponential backoff, concurrent 429 lease coalescing, and `Interactive` bypass.
- **`SCM-040`** *(Must)*: Scrub URL credentials/query/fragments, control chars, `token:` auth output lines, and clamp transport error values to `256` code units across all adapters and clone/publish flows.
- **`SCM-041`** *(Must)*: Implement GitHub adapter with hybrid GraphQL/REST, `0.1` quota reserve, ETag 304 check revalidation, optional OAuth device-code app sign-in with installation coverage fallback, SAML media proxy, stacked PR rebase cascade, `GH_TOKEN` agent injection, and SSE `changeRequestEvents`.
- **`SCM-042`** *(Must)*: Implement GitLab adapter over `glab` CLI with env-token scrubbing, `GLAB_ENABLE_CI_AUTOLOGIN=false`, `/-/` URL parsing, `altssh.gitlab.com` canonicalization, and GitLab 17.4+ upload media proxy.
- **`SCM-043`** *(Must)*: Implement Bitbucket Cloud (dual Bearer/Basic auth, `ssh`/`altssh` canonicalization, Cloud-only default) and Bitbucket Data Center (`server_url` + `x-atlassian-token: no-check`, `x-ausername` viewer, `src://`/`dst://` patch rewrite, subpath mount parsing).
- **`SCM-044`** *(Must)*: Implement Azure DevOps adapter with Windows direct-Python launcher bypass, pure-Ferro deflate ZIP blob reader (ZIP64 rejected, BOM/binary handling), client-side diff budgets, `120 s` CLI timeout, and `visualstudio.com` canonicalization.
- **`SCM-045`** *(Must)*: Implement Forgejo/Gitea adapter supporting `fj` (`keys.json` direct HTTP) and `gt` (collision-checked CLI), subpath mounts, and mandatory review summary for `RequestChanges`.
- **`SCM-046`** *(Must)*: Implement GitCafe adapter (closed 2-host allowlist, stdin git-credential helper, 307/308 renumber redirects, revision-fenced review drafts, read-only issue search) and Cursor Origin adapter (split git/web hostnames, keep-alive REST, `session_epoch`-guarded token refresh).
- **`SCM-047`** *(Must)*: Implement TanStack Source adapter unconditionally registered (no dead beta flag), `@owner` and `.private` companion repo normalization, non-immutable media fetch, merged open/closed watermark cursor pagination, and custom-framed SSE `changeRequestEvents`.
- **`SCM-048`** *(Must)*: Ship `source-control-testing` (`TestSourceControlHost`, `FakeSourceControlDriver`, `run_source_control_tck`) and pass 100% of TCK checks for all 9 host adapters plus `ferro check --json .`, `ferro test .`, and `ferro-architect governance --json`.

### 7.5 Native GitHub Project Management (`GitHubProjectService`)
- **`SCM-049`** *(Must)*: Discover user and organization GitHub repositories with visibility, default branch, CI rollup, PR/issue counts, topics, and local checkout correlation.
- **`SCM-050`** *(Must)*: Provision or clone GitHub repositories directly into managed Ferro AI Studio projects with GitFlow defaults, managed CoW worktree roots, and one-click `New Worktree & Thread` launch.
- **`SCM-051`** *(Must)*: List and inspect GitFlow branches, tags, and active GitHub Rulesets (ID, target ref, deletion/non-fast-forward blocks, required checks, bypass policy) cleanly in typed structs.
- **`SCM-052`** *(Must)*: List GitHub Actions runs (including thin-caller `.github/workflows/ferro.yml`), inspect capped failure logs, trigger `workflow_dispatch`, and rerun failed jobs with rate-limit awareness.
- **`SCM-053`** *(Must)*: Synchronize GitHub Issues, Wave/release Milestones, Projects v2 item states, Discussions enablement, and Northstar `/wiki/Trajectory` status into the `Projects` deck.
- **`SCM-054`** *(Should)*: List SemVer Releases, draft release notes from merged PRs, and inspect checksum/asset metadata (`SHA256SUMS.txt`).
- **`SCM-055`** *(Must)*: Inventory repository topics, webhook statuses, and Actions **secret names only** — never reading, caching, logging, or returning secret values.
- **`SCM-056`** *(Must)*: Surface live GitHub App OAuth connection status, repo-scoped `GH_TOKEN` injection state, REST core / GraphQL quota meters with `10%` reserve tick, ETag 304 hit rate, and outbound SSE health.

---

## 8. Non-Functional Requirements & Verification

- **Zero-secret-leakage:** Tokens, auth headers, and query parameters never appear in logs, error payloads, clone snapshots, or argv lists.
- **Cross-OS determinism:** All 3 desktop targets (`macos-arm64`, `linux-x86_64`/`linux-aarch64`, `windows-x86_64`) compile with zero cross-OS symbol bleed (`G003`).
- **Verification suite:** Every adapter requires unit tests covering URL parsing/canonicalization, auth precedence, rate-limit pause/recovery, malformed JSON handling, and truncation boundaries alongside `run_source_control_tck`. Worktree/checkpoint tests run against real temporary Git repos covering dirty trees, symlinks, submodules, case collisions, locked indexes, and interrupted removals.
