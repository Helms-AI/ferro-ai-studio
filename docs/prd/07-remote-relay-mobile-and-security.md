# PRD 07: Remote Relay, Cloud Infra, Mobile Supervision Clients & Security

| Field | Value |
| :--- | :--- |
| **Product** | **Ferro AI Studio** (companion relay: **Ferro AI Studio Relay**) |
| **Contract IDs** | `@ferro/relay-protocol@1`, `@ferro/remote-transport@1`, `@ferro/mobile-bridge@1`, `@ferro/secret-store@1`, `@ferro/telemetry@1`, `@ferro/theme@1` |
| **Document Status** | Approved Engineering Specification (Zero TBDs) |
| **Reference Inputs** | `scratch/sweep/mobile-and-infra.md`, `scratch/sweep/ferro-ecosystem.md` |
| **Clean-Room Origin** | Independent pure-Ferro / native specification replacing `t3code`'s `apps/mobile`, `apps/mobile-nitro`, `infra/relay`, `infra/state-key`, `infra/status`, `infra/task-cache`, `SECURITY.md`, `LICENSE`, and `TRADEMARK.md` |
| **Canonical Branding** | Bundle IDs `ai.helms.ferrostudio(.dev\|.preview)`, URL schemes `ferro-studio://` (`ferro-studio-dev://`, `ferro-studio-preview://`), domains `relay.ferrostudio.dev`, `app.ferrostudio.dev`, `status.ferrostudio.dev`, `status-admin.ferrostudio.dev` |

---

## 1. Architectural Strategy & Ferro Target Reality Check

### 1.1 Compiler Target Constraint (Explicit Mitigation)
The Ferro `0.2.0` compiler (`selfhost_main.blood`) compiles natively for **five** targets only: `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, and `wasm32`. It does **not** yet have `ios-arm64` or `android-arm64` backend targets. Furthermore, the Ferro `0.2.0` stdlib lacks production TLS 1.3, RFC 6455 WebSockets (`std/ws.blood` is workspace diagnostics, not WebSockets), Ed25519/X25519/AEAD, and OS CSPRNG (`ferro/pkg/noise` is procedural 2D graphics noise, not a cryptographic protocol).

**Chosen architecture (zero React Native, zero Expo, zero Electron, zero Node.js in daemon/core):**

| Layer | Implementation Technology | Build Target | Rationale |
| :--- | :--- | :--- | :--- |
| **Relay Control Plane & Proxy** | Pure Ferro (`src/relay/`) with isolated OS/TLS crypto providers (`providers/<os>/crypto_tls`) **plus** optional Cloudflare Workers edge adapter (`hosts/cloudflare-relay/`) | `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`, `wasm32` | Self-hostable zero-cloud-dependency binary for teams; horizontally scalable edge SaaS deployment for hosted users. |
| **Shared Client Protocol & State Machine** | Pure Ferro (`src/mobile_core/`) exporting typed schemas, JSON codecs, E2E framing logic, outbox reconciliation rules, and canonical wire vectors | `wasm32` + host-checked golden JSON fixtures & C-ABI-equivalent spec generator | Single source of truth for wire contracts and offline-queue invariants without blocking on `ios-arm64`/`android-arm64`. |
| **iOS Supervision Client** | Thin native **SwiftUI 6 + UIKit** shell (`hosts/ios-swiftui/`, iOS `18.0+`, `ios-arm64`) using native `CryptoKit`, `Security.framework`, `URLSessionWebSocketTask`, `ActivityKit`, `WidgetKit`, `AVAudioEngine`, Apple `Speech` | `ios-arm64` | Eliminates React Native / Expo / Hermes overhead while matching 100% of `apps/mobile` and `apps/mobile-nitro` capabilities. |
| **Android Supervision Client** | Thin native **Kotlin + Jetpack Compose** shell (`hosts/android-compose/`, API `26+`, `android-arm64`) using Android Keystore, `OkHttp` WebSocket, FCM + Live Updates, Glance widgets, `AudioRecord`, `SpeechRecognizer` | `android-arm64` | Native Material You, predictive back, minimal memory footprint, and direct parity with iOS. |
| **Forward Migration Path** | Keep all mobile protocol/state logic aligned with `ferro-plugger/templates/{ios-swiftui,android-compose}` NDJSON framing | Future `ios-arm64` / `android-arm64` | When `Helms-AI/ferro` ships mobile targets, `src/mobile_core/` compiles directly into an XCFramework / `.so` behind the exact same bridge interface with zero server or wire changes. |

### 1.2 System Topology

```mermaid
flowchart LR
    subgraph Mobile["Mobile Companion (Native SwiftUI / Compose)"]
        MUI["Screens & Composer"]
        MCRYPTO["OS Keychain / Keystore\nX25519 + Ed25519 + ES256 DPoP"]
        MOUT["Persistent Outbox\n(SQLite)"]
    end

    subgraph Relay["Ferro AI Studio Relay (Self-Hosted Binary or CF Worker)"]
        RAPI["Control API\n(Pairing, Mint, Devices, Hooks)"]
        RPROXY["Zero-Knowledge E2E\nForwarder (WS / HTTP)"]
        RDO["HookInbox\n(Offline Hold)"]
        RDB["Postgres / SQLite\n(Links, Proofs, Limits)"]
        RQ["Push & Teardown\nQueues + DLQ"]
    end

    subgraph Host["Ferro AI Studio Daemon (macOS / Linux / Windows)"]
        HAPI["Control Plane & WS RPC\n(Direct LAN / Tailnet / Tunnel)"]
        HCRYPTO["Host Keypair & Policy\n(Ed25519 + X25519)"]
        HENG["Orchestration, Agents,\nPTY, Git & Secrets"]
    end

    MUI --> MCRYPTO
    MCRYPTO -- "1. DPoP Token + Proof" --> RAPI
    RAPI -- "2. Signed Mint JWT" --> HAPI
    HAPI -- "3. Direct TLS / Tailnet / Tunnel (Default)" --> MUI
    MCRYPTO -. "4. Optional E2E Ciphertext\n(XChaCha20-Poly1305)" .-> RPROXY
    RPROXY -. "Opaque Sealed Frames" .-> HCRYPTO
    RAPI --> RDB
    RAPI --> RDO
    RAPI --> RQ
    RQ -- "APNs / Live Activity / FCM" --> Mobile
    HCRYPTO --> HENG
```

---

## 2. `@ferro/relay-protocol@1` & End-to-End Encrypted Relay

### 2.1 Dual Transport Modes (Direct Control-Plane + Zero-Knowledge E2E Proxy)
Unlike `t3code`'s relay (which acts strictly as a control-plane broker over TLS + managed tunnels), **Ferro AI Studio Relay** supports two selectable, mutually compatible transport modes:

1. **Direct Brokered Mode (Default — lowest latency):** The relay handles discovery, pairing, signed credential minting, host health checks, webhook holding, and push/Live Activity delivery. After minting, API and RFC 6455 WebSocket RPC traffic goes **directly** between client and host over LAN, Tailnet, or a managed tunnel. The relay never transits session tokens, prompts, diffs, or PTY bytes.
2. **Zero-Knowledge E2E Proxied Mode (Fallback / restricted NAT):** When direct LAN/Tailnet/tunnel reachability fails or policy enforces relay-only egress, client and host establish an end-to-end encrypted WebSocket channel **through** the relay. Every frame is sealed with **XChaCha20-Poly1305** using keys derived solely on client and host; the relay sees only routing IDs, frame lengths (padded to 64-byte buckets), timestamps, and opaque ciphertext.

### 2.2 Cryptographic Primitives & Key Hierarchy
All primitives MUST be provided by vetted OS/native libraries (`CryptoKit`, `CommonCrypto`, OpenSSL 3 / libsodium, Android Keystore/BoringSSL, Cloudflare WebCrypto) behind `providers/<os>/crypto_tls` — never custom pure-Ferro toy curves.

| Purpose | Algorithm / Standard | Key Lifetime & Storage |
| :--- | :--- | :--- |
| **Host Identity Key** | **Ed25519** signing keypair (`host_pub`, `host_priv`) | Long-lived per environment; private key in OS Keychain / Credential Manager / `0600` file (DPAPI-sealed on Windows). |
| **Relay Mint Signing Key** | **Ed25519** (with `kid` + signed rotation manifests at `/v1/cloud-mint-keys`) | Rotatable; hosts pin initial key at link time and follow only manifests signed by a currently trusted key. |
| **Device Auth Key (DPoP)** | **ECDSA P-256 (ES256, RFC 9449)** | Per installation; hardware-backed Secure Enclave / StrongBox where supported; prewarmed at launch (success-only cache). |
| **E2E Session Key Exchange** | **X25519** ephemeral ECDH authenticated by host **Ed25519** & device **DPoP** signatures | Ephemeral per WebSocket session; zeroized on disconnect for forward secrecy. |
| **Key Derivation** | **HKDF-SHA256** (`info = "ferro-studio-relay-e2e-v1\|\|<session_id>\|\|<dir>"`) | Separate directional keys `k_c2h`, `k_h2c`, and ratchet chain key `ck`. |
| **Frame Encryption (AEAD)** | **XChaCha20-Poly1305** (192-bit random nonce, 128-bit tag) | Rekeyed every `10,000` frames or `1 hour` (whichever comes first) via HKDF ratchet step. |
| **At-Rest Connector Token Sealing** | **XChaCha20-Poly1305** with `tunnel_id` as AAD | Keyed by SHA-256 of relay's KMS-protected `connector_token_key`; failure degrades cleanly to cache miss. |
| **Address & Network Digests** | **SHA-256** salted with deployment pepper | Host enrollment stores digests only; plaintext user emails are never persisted in `host_requests`. |
| **CSPRNG** | OS `SecRandomCopyBytes` / `getrandom(2)` / `BCryptGenRandom` | Minimum 256-bit nonces, `jti` values, and pairing challenges. |

### 2.3 Canonical Pure-Ferro Contract Signatures (`@ferro/relay-protocol@1`)

```ferro
pub fn relay_protocol_contract_id() -> str { "@ferro/relay-protocol@1" }

pub enum TransportMode {
    DirectBrokered,
    E2ERelayed,
}

pub enum AuthPrincipalKind {
    Anonymous,
    FullSession,
    ScopedSession,
    McpClient,
    PeerLink,
    AgentRun,
    GuestShare,
    SignedAsset,
    WebhookSender,
    RelayBroker,
    EnrollmentHost,
}

pub struct RelayFrameEnvelope {
    pub schema_version: u32,        // Always 1
    pub correlation_id: str,        // Propagated trace/correlation ID
    pub session_id: str,            // UUIDv4 bound to X25519 exchange
    pub environment_id: str,        // Target host ID
    pub direction: u8,              // 1 = client->host, 2 = host->client
    pub seq: u64,                   // Strictly monotonic per direction
    pub key_epoch: u32,             // Increments on HKDF ratchet
    pub nonce_b64: str,             // 24-byte random nonce (base64url)
    pub ciphertext_b64: str,        // Padded plaintext + 16-byte Poly1305 tag
}

pub struct RelayMintClaim {
    pub iss: str,                   // Relay canonical origin
    pub aud: str,                   // "ferro-env:<environment_id>"
    pub sub: str,                   // Account user ID
    pub jti: str,                   // Unique UUIDv4
    pub iat: u64,
    pub exp: u64,                   // iat + 120s max
    pub environment_id: str,
    pub client_dpop_jkt: str,       // P-256 JWK SHA-256 thumbprint
    pub device_id: Option<str>,
    pub nonce: str,
    pub scope: Vec<str>,            // ["environment:connect"] | ["environment:status"]
}

pub struct RelayError {
    pub code: str,
    pub message: str,
    pub trace_id: str,
    pub retry_after_sec: Option<u32>,
}

pub trait RelayCryptoProvider {
    fn random_bytes(mut self, len: u32) -> Result<Vec<u8>, RelayError>;
    fn ed25519_sign(self, priv_key: Vec<u8>, msg: Vec<u8>) -> Result<Vec<u8>, RelayError>;
    fn ed25519_verify(self, pub_key: Vec<u8>, msg: Vec<u8>, sig: Vec<u8>) -> Result<bool, RelayError>;
    fn x25519_derive(self, priv_key: Vec<u8>, peer_pub: Vec<u8>) -> Result<Vec<u8>, RelayError>;
    fn aead_seal(self, key: Vec<u8>, nonce: Vec<u8>, aad: Vec<u8>, plain: Vec<u8>) -> Result<Vec<u8>, RelayError>;
    fn aead_open(self, key: Vec<u8>, nonce: Vec<u8>, aad: Vec<u8>, sealed: Vec<u8>) -> Result<Vec<u8>, RelayError>;
    fn hkdf_sha256(self, ikm: Vec<u8>, salt: Vec<u8>, info: Vec<u8>, out_len: u32) -> Result<Vec<u8>, RelayError>;
}

pub trait RelayTransport {
    fn transport_id(self) -> str;
    fn mint_session(mut self, env_id: str, dpop_proof: str, device_id: Option<str>) -> Result<str, RelayError>;
    fn check_health(mut self, env_id: str) -> Result<bool, RelayError>;
    fn send_e2e_frame(mut self, frame: RelayFrameEnvelope) -> Result<bool, RelayError>;
    fn recv_e2e_frame(mut self) -> Result<Option<RelayFrameEnvelope>, RelayError>;
    fn close(mut self);
}
```

### 2.4 Pairing, Connect & E2E Handshake Sequences

```mermaid
sequenceDiagram
    participant C as Mobile / Client
    participant R as Ferro AI Studio Relay
    participant H as Host Daemon

    Note over C,H: A. Environment Linking (QR / CLI / Challenge)
    C->>R: POST /v1/client/environment-link-challenges
    R-->>C: Signed challenge JWT (60s TTL, nonce)
    C->>H: Deliver challenge (QR scan or pairing URL)
    H->>R: POST /v1/client/environment-links (Ed25519 proof + host_pub + descriptor)
    R->>R: Verify proof, nonces, caps; provision tunnel/route; store link + cred hash
    R-->>H: Link confirmation + pinned relay manifest

    Note over C,H: B. Session Connect (Proof-Safe Non-Burning Mint)
    C->>R: POST /v1/environments/:id/connect (DPoP token + fresh ES256 proof)
    R->>R: Verify DPoP proof WITHOUT consuming jti yet
    R->>H: mint-credential (signed 2m mint JWT, cnf.jkt, nonce, manual redirect)
    H->>H: Verify relay key manifest + check require_device_approval
    H-->>R: Ephemeral credential + Ed25519 response proof
    R->>R: Verify response proof; NOW spend DPoP jti in replay table
    R-->>C: Endpoint(s) + short-lived credential + E2E relay ticket (if needed)

    Note over C,H: C. Optional Zero-Knowledge E2E Upgrade (WS RFC 6455)
    C->>R: WSS /v1/relay/ws/:session_id (E2E ticket + c_eph X25519 pub)
    R->>H: Forward c_eph + c_sig
    H-->>R: h_eph X25519 pub + Ed25519 sig over (session_id || c_eph || h_eph)
    R-->>C: Forward h_eph + h_sig
    C->>C: Verify h_sig, derive k_c2h / k_h2c via HKDF-SHA256
    H->>H: Derive k_c2h / k_h2c via HKDF-SHA256
    C<<->>H: XChaCha20-Poly1305 sealed frames (monotonic seq, 64B padding)
```

**Replay protection invariant:** Both the relay (`relay_dpop_proofs`, PK `(thumbprint, jti)`) and the E2E frame receiver (sliding 1,024-bit bitmap window per `(session_id, direction, key_epoch)`) reject duplicate or expired sequence/nonce values fail-closed.

**Key-proof preservation rule:** During `connect`, the relay MUST NOT consume the client's DPoP `jti` until the host returns a valid signed mint response. Retrying against an offline host therefore does not exhaust or invalidate the client's proof.

### 2.5 HTTP API Surface (Relay Control Plane)
Router limits: `max_param_length = 512`. Request deadlines: `9,000 ms` standard API (finishes before mobile's `10,000 ms` client timeout so spans flush cleanly), `25,000 ms` webhook ingress/hold. CORS allows `authorization`, `b3`, `traceparent`, `content-type`, `dpop` (disabled on webhook paths).

| Group | Method & Path | Auth | Notes |
| :--- | :--- | :--- | :--- |
| Health | `GET /health` | None | `SELECT 1` DB readiness probe |
| Metadata | `GET /v1/cloud-mint-keys` | None | `Cache-Control: no-store`; signed key manifests |
| Metadata | `GET /.well-known/oauth-authorization-server` | None | Token exchange & ES256 DPoP metadata |
| Metadata | `GET /.well-known/oauth-protected-resource` | None | Declares `dpop_bound_access_tokens_required: true` |
| Token | `POST /v1/client/dpop-token` | Account Bearer | Exchanges for 30-min ES256 DPoP token (`environment:connect`, `environment:status`, `mobile:registration`) |
| Connect | `POST /v1/environments/:envId/connect` | DPoP | Proof-safe mint broker (10s host timeout, `redirect: manual`) |
| Connect | `POST /v1/environments/:envId/status` | DPoP | Signed health challenge/response |
| Relay WS | `GET /v1/relay/ws/:sessionId` (RFC 6455 Upgrade) | E2E Ticket | Zero-knowledge opaque frame forwarder (15s idle ping, 64B padding) |
| Mobile | `POST /v1/mobile/devices` | DPoP | Registers APNs/FCM tokens, platform, app version, prefs |
| Mobile | `POST /v1/mobile/live-activities` | DPoP | Registers ActivityKit push token |
| Mobile | `GET /v1/mobile/agent-activity` | DPoP | Snapshot of active thread activity aggregate |
| Mobile | `DELETE /v1/mobile/devices/:deviceId` | DPoP | Unregisters device & removes push tokens |
| Client | `GET /v1/environments` | Account Bearer | Lists linked hosts & tunnel status |
| Client | `GET /v1/client/devices` \| `GET /v2/client/devices` | Account Bearer | Lists registered mobile/desktop devices |
| Client | `POST /v1/client/environment-link-challenges` | Account Bearer | Issues single-use link challenge JWT |
| Client | `POST /v1/client/environment-links` | Account Bearer | Links host + provisions managed route/tunnel |
| Client | `DELETE /v1/client/environment-links/:envId` | Account Bearer | Atomic revoke + credential hash invalidation + inbox clear + tunnel teardown |
| Client | `DELETE /v1/client/environment-links/:envId/tunnel` | Account Bearer | Tears down managed tunnel without deleting link |
| Client | `GET /v1/client/host-requests` | Account Bearer | Lists pending join requests matching verified email digest |
| Client | `POST /v1/client/host-requests/:reqId/{approve,reject}` | Account Bearer | Approves exact `host_pub` thumbprint or rejects |
| Server | `POST /v1/environments/:envId/tunnel/recovery` | Env Bearer | Registers tunnel origin for auto-recovery |
| Server | `POST /v1/environments/:envId/tunnel` | Env Bearer | Recovers managed tunnel (DNS/origin reconcile) |
| Server | `POST /v1/environments/:envId/threads/:threadId/agent-activity` | Env Bearer | Publishes bounded agent state (`jti` replay window + tombstones) |
| Server | `POST /v1/environments/:envId/link-preferences` | Env Bearer | Updates notification / offline webhook hold flags |
| Server | `POST /v1/environments/:envId/live-activity-preference` | Env Bearer | Toggles Live Activity push updates |
| Server | `POST /v1/environments/:envId/mint-key-readiness` | Env Bearer | Reports host's supported key manifest version |
| Server | `POST /v1/environments/:envId/hooks/wake` | Env Bearer | Flushes held offline webhooks for this host |
| Enrollment | `POST /v1/host-requests` | Host Ed25519 Proof | Files machine join request (no account credential required) |
| Enrollment | `POST /v1/host-requests/:reqId/{poll,cancel,link}` | Host Ed25519 Proof | Polls status, cancels, or claims single-use approval |
| Hooks | `GET\|POST\|PUT\|PATCH /v1/hooks/:endpointKey/:hookId/:token` | Capability URL | Forwards immediately or holds in `HookInbox` (strips private headers) |
| Telemetry | `POST /v1/mobile/observe/:projectId/v1/:signal` | Project Key | OTLP ingest + bounded R2 source-map symbolication |
| Webhooks | `POST /v1/webhooks/account` | HMAC Signature | Account deletion / lifecycle cascade |

### 2.6 Persistence Schema, Queues & Abuse Protection
- **Relational tables (Postgres on hosted Cloudflare / SQLite WAL on self-hosted):**
  `relay_mobile_devices`, `relay_live_activities`, `relay_environment_links`, `relay_managed_endpoint_allocations`, `relay_upstream_api_pauses` (cross-isolate shared 429 pause window), `relay_managed_tunnel_limits`, `relay_environment_credentials`, `relay_agent_activity_rows` (with JSON-null tombstones + proof `jti` window arrays), `relay_delivery_attempts`, `relay_dpop_proofs`, `relay_account_deletions`, `relay_host_requests` (address/network digests only), `relay_host_request_addresses`, `relay_e2e_sessions` (ephemeral metadata only; zero payloads).
- **Queues & Dead-Letter Retention:**
  - `apns-delivery` (`batchSize=10`, `maxRetries=5`, `retryDelay=30s`) + DLQ (`24h` retention — contains push tokens/titles).
  - `fcm-delivery` (`batchSize=100`, `maxWait=1s`, `maxRetries=5`, `retryDelay=30s` — coalesces stale bursts per device) + DLQ (`24h` retention).
  - `tunnel-release` (`batchSize=20`, `maxConcurrency=3`, `retryDelay=60s`) + DLQ (default retention — IDs only).
- **Cron schedules:**
  - Every `1 min`: tunnel reaper (follows `5 min` grace period).
  - Every `5 min`: prune expired proofs/attempts/host-requests, execute pending account deletions, sample DB/pool health, retire idle Live Activities.
- **Rate Limits (all fail-open on limiter outage so webhooks/telemetry are never dropped silently):**
  - Webhook per URL: `60 / 60s`
  - Webhook per endpoint: `600 / 60s` (prevents URL-minting bypass)
  - Agent activity publish: `120 / 60s` + isolate-level slow-publish shedder (returns HTTP `429`)
  - Host enrollment create: `20 / 60s` (+ `MAX_PENDING_PER_ADDRESS = 10`, `MAX_PER_NETWORK_DAY = 5`, `7d` lifetime, `+7d` retention, proof max age `300s` ± `60s`)
  - Connect unspent proof guard: `1 / 60s` (prevents parallel mint stampedes)
  - E2E relay WS frame rate: `240 frames/s` burst / `1 MiB` max single frame
- **Webhook Inbox Limits:** Max request body `1 MiB`; max upstream response `64 KiB`; TTL `24h`; max `1,000` held requests; max `50 MiB` per inbox; max `100` per hook; exponential retry cap `10 min`; max `25` counted failures. Always strip `host`, `cookie`, `x-real-ip`, `proxy-*`, `cf-*`, `x-forwarded-*`, `x-b3-*`, `traceparent`, `tracestate`, `b3`, and internal relay delivery headers before upstream forwarding.
- **Agent Activity & Push Payload Limits:** Summary `<= 120` chars, status `<= 40` chars, deep link `<= 512` chars, max `5` rows, APNs Live Activity JSON `<= 4,096` bytes, running row TTL `2h`, waiting row TTL `24h`, terminal display TTL `15m`, max delivery job age `10m`.
- **Telemetry Symbolication Limits:** Max compressed source map `16 MiB`, max decoded `32 MiB`, max `2` maps per request, growth cap `1 MiB`, negative cache TTL `5m` (missing) / `30s` (failed).

### 2.7 Dual Deployment Profiles
| Dimension | Hosted SaaS Profile | Self-Hosted Profile (Zero Cloud Lock-In) |
| :--- | :--- | :--- |
| **Runtime** | Cloudflare Worker (`nodejs_compat`, Smart/regional placement near DB) | Single pure-Ferro binary `ferro-ai-studio-relay` (`~1.5 MB` w/ TLS) |
| **State Store** | PlanetScale Postgres via Hyperdrive (`prepare: false`) | Embedded SQLite (`-lsqlite3`, WAL mode, single-writer channel) |
| **Offline Hook Inbox** | Cloudflare Durable Object (SQLite-backed) | SQLite `held_hooks` table + bounded ring/FIFO sweep |
| **Queues** | Cloudflare Queues + 24h DLQ | Persistent SQLite job queue + worker thread pool + dead-letter table |
| **Artifacts / Maps** | R2 bucket | Local disk directory or S3-compatible endpoint |
| **SLA Target** | `99.9%` control-plane availability; p95 `/connect` `< 800 ms` (excluding host latency) | Best-effort operator SLA; p95 `/connect` `< 150 ms` on same region |

---

## 3. Supporting Cloud & Infrastructure Services

### 3.1 Deploy-State Key Service (replacing `infra/state-key`)
- **Purpose:** Isolated envelope encryption isolating deployment secrets (signing private keys, API tokens, random webhook secrets) from CI deploy roles so a preview job can never decrypt production state.
- **Hosted Profile (AWS KMS + OIDC):**
  - Dedicated stack owning KMS alias `alias/ferro-studio-deploy-state` (yearly automatic key rotation, `30-day` deletion window, delete protection enabled).
  - Client-side per-stage data keys bound via KMS `EncryptionContext` (`stack`, `stage`). Every decrypt is logged in CloudTrail.
  - Per-environment IAM roles (`max_session_duration = 1h`, GitHub Actions OIDC `sub` pinned to `repo:Helms-AI/ferro-ai-studio:environment:<env>`): `production` -> `prod`, `relay-staging` -> `staging`, `relay-preview` / `relay-preview-cleanup` -> `pr-*`.
- **Self-Hosted Fallback:** `age` (X25519) or HKDF-SHA256 master key stored in OS Keychain / HashiCorp Vault Transit engine, encrypting env-secret bundles at rest with per-stage AAD.

### 3.2 Independent Status & Uptime Service (replacing `infra/status`)
- **Purpose:** Completely decoupled public status site (`status.ferrostudio.dev`) and protected admin console (`status-admin.ferrostudio.dev`) sharing **no database, auth, secrets, or deploy pipeline** with the relay so outages remain visible even when the relay is down.
- **API & Surfaces:**
  - Read-only public surface: HTML page, `status.json` (`connect.state` ∈ `{working, problems, down, unknown}` + `incidents[]`), and `feed.xml` RSS/Slack feed (one entry per incident update; `author = "backfill"` entries suppressed). Cached `15s`.
  - Protected admin surface (Cloudflare Access / OIDC restricted to verified maintainer domains): incident create/update/resolve forms + 1-minute probe scheduler.
- **Probe Hysteresis & Safety Rule:**
  - Probes `relay./health`, `app.`, and download endpoints every `60s`.
  - Relay `/health` latency **`>= 4,000 ms`** counts as failing (because `/health` runs 1 DB query while `/connect` runs 2 inside a `9,000 ms` deadline).
  - State transitions: `2` consecutive bad minutes -> `Problems`; `3` consecutive failing minutes -> `Down`; `5` consecutive good minutes -> `Working`.
  - **Hard rule:** Automated probes **never** auto-declare a banner outage. Only maintainer-posted incidents flip the top banner and `status.json` alert flag.
  - Rolling `90-day` history; only `Down` minutes reduce uptime percentage.
- **Storage & Self-Hosted Fallback:** D1 (hosted) or SQLite (self-hosted single binary `ferro-studio-status`, ~300 KB). Target availability: `99.95%` (independent failure domain).

### 3.3 Shared Build & Native-Client Cache Service (replacing `infra/task-cache`)
- **Purpose:** Accelerates monorepo builds and distributes portable simulator/emulator development binaries across developers and CI runners without sharing write credentials with fork PRs.
- **API & Storage:**
  - Task cache entries: content-addressed key -> streaming artifact upload/download (8 `entries_per_key`, **9-day** age retention, `64 GB` budget, `1-day` multipart abort).
  - Portable native-client store: `/projects/ferro-ai-studio/native-clients/<platform>/<variant>/<fingerprint>` (**30-day** retention, `64 MiB` multipart parts, SHA-256 bundle digest stored in object metadata and verified by client before install).
  - Auth credentials: `<role>/<name>` -> SHA-256 hex digest in KV/SQLite (`60s` edge cache). Adding or revoking a contributor takes effect within 60s with zero redeployment. Managed solely via admin CLI; deploys never overwrite credentials.
  - Rate limits: `600 / 60s` reads, `600 / 60s` writes.
  - Per-isolate admission control: `reads = 4`, `stores = 2`, `readWaitMs = 10,000`, `storeWaitMs = 30,000`, `pollMs = 50` using **self-polling timers** (never cross-request semaphore wakeups on Workers).
- **Privacy-Preserving Savings Telemetry:** Records package/task name, hit source (`local` / `remote` / `miss`), avoided runtime ms, developer/CI identity, host label, OS/arch, and miss category (`cold`, directory entries, file content, config/env, HTTP status class, unknown). **Never** transmits commands, arguments, source paths, env vars, error messages, or task output. Local queue caps at `2,000` reports (`3s` per-request timeout, `15s` flush budget).
- **Self-Hosted Fallback:** Local HTTP binary backed by filesystem/S3-compatible bucket + SQLite index (disabling remote cache cleanly falls back to local execution).

---

## 4. Mobile Supervision Clients (Full Parity with `apps/mobile` & `apps/mobile-nitro`)

### 4.1 Screen & Navigation Tree
Both iOS (SwiftUI/UIKit) and Android (Jetpack Compose) use **4 semantic route presets** (`Page`, `Sheet`, `Modal`, `Immersive`) so individual screens never hardcode platform presentation flags. Compact phones use push navigation; wide iPads and foldables use docked split-view (minimum center width `>= 480 pt`). Active `Thread` renders on the root stack above tabs so navigation chrome never wastes timeline height. Every screen is wrapped in an error-recovery boundary (`Go back` / `Open settings` / `Return home`).

```mermaid
flowchart TD
    Root["Root Stack"] --> Welcome["Welcome / Onboarding (Immersive)"]
    Root --> Tabs["Primary Tabs / Split Rail"]
    Tabs --> Home["Home: Threads, Filters, Search, Host Pressure, Archive"]
    Tabs --> PRs["Pull Requests List & Saved Views"]
    Tabs --> Issues["Issues List & Saved Views"]
    Tabs --> SettingsTab["Settings Root (35+ Pages)"]

    Root --> Thread["Thread Screen (Above Tabs)\nTimeline, Approvals, Queue, Composer, Dictation"]
    Thread --> TReview["Review Diff (Native Self-Scrolling + Inline Comment)"]
    Thread --> TTerm["Terminal (libghostty-vt + Accessory Key Bar)"]
    Thread --> TFiles["Files Tree / File Viewer (Code, MD, PDF, Media, EPUB, CSV, ZIP)"]
    Thread --> TGit["Git Overview / Commit / Branches / Confirm"]
    Thread --> TSheets["Thread Settings / Queue / Agents / Linked / Guest Share / Handoff / BgWork"]
    Thread --> TMcp["MCP App Sandbox (Modal, Top-Frame Only)"]
    Thread --> TPreview["Browser Proxy / Device Stream Preview (Immersive)"]

    Root --> NewTask["New Task (Project -> Env -> Branch -> Repos -> Draft)"]
    Root --> AddProj["Add Project (Source -> Repo -> Dest -> Local/New)"]
    Root --> Conn["Connections & Pairing (QR Scanner / Direct URL / Host Requests)"]
    Root --> Workflow["Workflow Run & Step Inspector"]
    Root --> Usage["Usage & Quotas + Wrapped Summary"]
```

**Settings Hierarchy (complete parity):** Environments & Detail & Route & Diagnosis, Sharing & Access (Clients, Permissions, New Pairing Link, Link Environment, Linked Environments, PR Routing), Threads & Worktrees & Diffs & Source Control/Hosts & Issue Trackers & Maintenance & Labs, Providers & Accounts & Models & Native Sessions & Text Generator & Usage Source, Tools & MCP Servers & Scheduled Tasks (New/Edit/Branch/Thread/Model pickers), General/Grouping, Appearance/Theme, Navigation Tabs, Thread Rows, Language, Projects, Keyboard, Voice & Advanced & Models, Follow-Ups/Chat, Notifications, Archive, Client Storage, Diagnostics, Usage & Account, About, Legal, Open Source Licenses, Optional Cloud Sign-In.

### 4.2 Feature-by-Feature Functional Specification
1. **Remote Thread Control & Streaming Timeline:** Reverse-anchored timeline with streaming Markdown + tree-sitter syntax highlighting + RaTeX math; collapsible tool calls, reasoning traces, sub-thread cards, and child-thread approval banners; undo notice for thread archive/delete; draft persistence per project/environment.
2. **Inline Approvals & Deny Flows:** First-class approval cards for tool permissions, plan execution, runtime-mode escalation, and new Connect device keys (`require_device_approval`). One-tap `Allow Once`, `Allow for Thread`, or `Deny` with optional reason note; zero ambiguity between passive status indicators and actionable buttons.
3. **Diff Viewing & Review Comments:** Native self-scrolling diff view supporting file collapse, viewed-file tracking, selected line range highlighting, visible-row-first syntax tokenization (`setTokensPatchJson` with stale-key discard), inline comment composer, and pull-to-refresh.
4. **Composer & Voice Dictation:** Multi-line native editor with `@` file/symbol mentions, `/` slash commands, attachment picker (camera/photos/files/videos with progress + cancel), secret entry sheet (values never hit draft persistence), effort/model/mode sheet (minimum `620 pt` detent on phones), and dual-path voice dictation: on-device Apple `SpeechTranscriber` (iOS 26+) / Android `SpeechRecognizer`, with seamless fallback to host-side STT, Bluetooth/wired audio route picker, live dBFS metering, and screen keep-awake. Includes read-aloud TTS bar following Markdown paragraphs.
5. **Terminal View:** Embedded `libghostty-vt` terminal surface (`writeOutput(data, reset)` imperative feed — never React/UI state prop churn), shared PTY grid dimensions (`sharedCols`, `sharedRows`), native keyboard avoidance, configurable accessory key bar (`Esc`, `Tab`, `Ctrl`, arrows, paste, capture), and read-only mode for restricted scopes.
6. **Multi-Host Switching & Pairing:** Unified host switcher showing live status dots, latency/route (LAN / Tailnet / Tunnel / E2E Relay), and host pressure indicator. Pairing via camera QR scan, pasteable `ferro-studio://pair?...` deep link, direct URL entry, or pending host-request approval (`ferro-studio connect --for`).
7. **Auth Flows (Local-First + Optional Cloud):** Self-hosted and LAN/Tailnet pairings require **zero cloud account**. Hosted relay accounts support optional OIDC / Sign in with Apple / Passkeys (stored in Keychain/Keystore, isolated from host session tokens).
8. **Push Notifications, Live Activities & Widgets:**
   - **iOS:** APNs alerts, ActivityKit `AgentActivity` Live Activity (push-to-start & update tokens), `SubscriptionUsage` and `AgentActivity` Home Screen widgets (`WidgetKit`, App Group `group.ai.helms.ferrostudio`), foreground suppression when the matching thread deep link is already open.
   - **Android:** FCM data messages, ongoing Live Updates / promoted notifications (API 36+), resizable Glance widgets (`SubscriptionUsage` + `WidgetExpiryReceiver`), dynamic launcher shortcuts.
9. **Offline Command Queue & Reconnect Reconciliation:** Persistent SQLite outbox stores queued prompts, approval decisions, triage actions, and attachment uploads with client-generated idempotency keys (`op_id`). On network path restoration or foreground transition, delivers FIFO in dependency order with bounded exponential backoff, lets users edit/cancel queued runs, reconciles against server event sequence cursors, and resolves conflicts without duplicating turns.
10. **Backgrounding, Deep Links & Share Extension:** Native app-state listener records `getLastBackgroundDurationMs()` (immune to OS suspension clock skew) to decide delta catch-up vs full snapshot refresh on resume. Deep links (`ferro-studio://` + Universal/App Links `https://app.ferrostudio.dev/threads/...`) consume launch intents natively so process reloads never replay stale links, filter out dev-client/cloud-unconfigured paths, and **strip `branch` and `worktreePath` query params** from draft links. Share Extension / Android Share Intent accepts text, 1 URL, up to 8 images/videos/files via App Group inbox.
11. **Themes, Haptics & Anti-AI-Slop Mobile Hygiene:** Forged-iron dark/light palettes (`@ferro/theme@1`: `#0D0F12` canvas / `#161A20` surface / `#C82838` accent) plus optional Android Material You dynamic palettes and High Contrast (`>= 7:1`). Subtle system haptics on copy, picker detent, markdown interaction, and optional streaming haptics toggle (disabled by default). Strict badge cap (`<= 2` per row), zero sparkles icons, single primary CTA per sheet, middle-truncation on identifiers/paths, and `<= 40` char placeholders.

### 4.3 Native Bridge Parity Specification (Replacing All `mobile` & `mobile-nitro` Modules)

| New Ferro AI Studio Bridge | Replaces (`mobile-nitro` / `mobile`) | Platform Impl (iOS / Android) | Exposed Capabilities |
| :--- | :--- | :--- | :--- |
| **`StudioPlatform`** | `T3Platform` / `t3-native-controls`, `t3-web-socket`, `t3-widget-expiry` | Swift (`CryptoKit`, `NWPathMonitor`, `UserDefaults`/App Group, `URLSessionWebSocketTask`) / Kotlin (`Keystore`, `ConnectivityManager`, `OkHttp`, `AlarmManager`) | Startup phase marks & cold-start GET prefetch; CSPRNG, digests (`MD5`/`SHA-1`/`SHA-256`/`SHA-384`/`SHA-512`), Keychain/Keystore (`afterFirstUnlockThisDeviceOnly`), P-256 DPoP keygen/match/sign, X25519 + Ed25519 + XChaCha20-Poly1305; atomic cache/doc files & background upload w/ progress/cancel; app state + `getLastBackgroundDurationMs`; network path; ~20 Hz accelerometer (shake); WebSocket w/ custom headers & binary frames; APNs/FCM + Live Activity + Android Live Updates; widget snapshots/edits/pinning; incoming share inbox; Quick Actions & App Intents; clipboard w/ haptic; store review/update. |
| **`StudioAuth`** | `T3Clerk` / `@clerk/expo-native-components` | Swift (OIDC / `ASWebAuthenticationSession` / Sign in with Apple) / Kotlin (Custom Tabs / Credential Manager) | `configure(issuer, clientId)`, `presentSignIn()`, `presentAccount(connectPage)`, `getToken(scope)`, `getUser()`, `signOut()`. Optional — never loaded for pure local/self-hosted installs. |
| **`StudioHighlights`** | `T3Highlights` / `t3-highlights` | Shared C/C++ lexer (compiled w/ `-O2`, gnu99, simde) | `tokenize(source, language) -> (endUtf16, tokenId)[]` (`0xffffffff` = EOL). Graceful plain-text fallback if unavailable. |
| **`StudioMarkdown`** | `T3Markdown` / `react-native-enriched-markdown` | Swift (`UIView` + tree-sitter + RaTeX) / Kotlin (`Compose`/native + tree-sitter + RaTeX) | Streaming block holdback, link variants/pills, custom link long-press menus, literal math vs typeset math, soft-break preservation, dynamic image height `invalidateLayout`, recycled-row `mathScrollKey`, block slots. |
| **`StudioReviewDiff`** | `T3ReviewDiff` / `t3-review-diff` | Swift (`UIScrollView`/Metal/CoreText) / Kotlin (`RecyclerView`/Canvas) | Imperative `setRowsJson(rows, resetKey)`, `setTokensJson`, `setTokensPatchJson` (stale check), `scrollToFile`, `scrollToTop`, `onVisibleFileChange`, `onVisibleRowRange`, `onToggleFile`, `onToggleViewedFile`, `onPressLine(rowId, fileId, gesture)`, `onToggleComment`, `onPullToRefresh`. |
| **`StudioTerminal`** | `T3Terminal` / `t3-terminal` | Swift (`libghostty-vt` xcframework) / Kotlin (`libghostty-vt` `.so`) | Imperative `writeOutput(data, reset)`, `resetInput`, `dismissKeyboard`, `sharedCols`/`sharedRows`, `themeConfig`, `accessoryJson`, `onInput`, `onPaste`, `onResize`, `onCapture`, `onAccessoryAction`. |
| **`StudioVoice`** | `T3Voice` / `t3-voice-transcription` | Swift (`AVAudioRecorder`, `SpeechTranscriber` iOS 26+) / Kotlin (`AudioRecord`, `SpeechRecognizer`) | Permission flow, Bluetooth audio session & input routing, keep-awake, live `{ durationMillis, metering }`, raw recording read & 16 kHz mono s16le PCM decode, on-device availability/model prep/transcribe. |
| **`StudioPreviewTunnel`** | `t3-preview-tunnel` / `TunnelWebView` | Swift (local SOCKS listener + `WKWebView`) / Kotlin (local proxy + `WebView`) | `resolveAccess(requestId, url)`, `loadUrl`, `goBack`, `goForward`, `reload`, `onAccessRequest`, `onNavigationChange`, `onLoadError`, `onPageScroll`. |
| **`StudioUIKit`** | `T3UIKit` (22 specs) / `t3-composer-editor` | SwiftUI / UIKit / Jetpack Compose | Native sheets/modals, `KeyboardInsetView` (`keyboardLayoutGuide`-synced), `NavigationBarItems` (search + filter menu), `ComposerEditorView`, `QrScannerView`, `PdfView`, `VideoPlayerView` (w/ frame copy), `ImageGalleryView`, `AudioPlayer`, `ContextMenuView`, `SwipeActionsView`, `SecureTextFieldView`, `SegmentedControlView`, `SwitchView`, `UsageChartView`, `SymbolIconView`, `ShimmerView`, sandboxed `WebView` (`ephemeral`, `allowedURLs`, top-frame `postToPage`, trusted-doc-only `runScript`). |
| **`StudioWidgets`** | `t3-agent-notifications`, `t3-subscription-widget`, `t3-widget-expiry` | Swift (`WidgetKit` + `ActivityKit`) / Kotlin (`Glance` + `AlarmManager`) | `AgentActivity` Lock Screen/Dynamic Island/Home widget; `SubscriptionUsage` multi-period quota widget (Session/Weekly/Both); scheduled expiry refresh. |

---

## 5. Security & Zero-Trust Model (Incorporating `SECURITY.md`)

### 5.1 Core Security Premise
A Ferro AI Studio host daemon runs as an OS user (not a container sandbox) because full-scope sessions execute terminals and coding agents with that user's privileges. Security therefore guarantees: **(1) who can obtain a session, (2) strict enforcement of scope/mode/policy ceilings, (3) immediate revocation, (4) zero credential exposure, and (5) strict untrusted-content isolation.**

### 5.2 Nine Hard Vulnerability Boundaries
1. **No credential -> session:** Every route and socket requires a valid credential; one-time pairing tokens MUST never be redeemable twice.
2. **Scope escalation:** Every RPC, HTTP route, and MCP tool validates its declared scope (`filesystem:read`, `filesystem:write`, `terminal:operate`, `orchestration:operate`, `access:write`, `providers:manage`). `mcp-client` tokens are confined to `/mcp`; read-only MCP grants reject write tools; narrow sessions cannot widen themselves.
3. **Mode / policy escalation:** Agents, MCP clients, and peer links MUST obey runtime-mode ceilings, `linkOrigin`, mode-limit headers, and admin-deployed managed policy locks.
4. **Guest escape:** Guest HMAC share tokens read one thread and propose messages only; rejected on all RPC/WS/MCP paths; invalidated immediately when the share closes or rotates.
5. **Revocation failure:** Revoking a session, device key, pairing link, or peer link immediately denies access. Only two documented exceptions are permitted: (a) signed single-file asset URLs remain valid until expiry, and (b) a relay Worker isolate cache may accept a revoked environment credential for at most **30 seconds**.
6. **Credential exposure:** Tokens, API keys, private keys, and webhook URL secrets MUST never reach logs, traces, telemetry, error messages, the relay (for session tokens), socket URLs (outside short-lived tickets), or access read models. Clients MUST verify host identity before sending tokens and MUST reject HTTPS -> HTTP downgrades.
7. **Impersonation & SSRF:** Host/relay identity verified by pinned Ed25519 keys; endpoint discovery, previews, and outbound webhooks enforce SSRF allow/deny rules and disable automatic redirects (`redirect: manual`) on authenticated mint calls.
8. **Client-side code execution:** Preview pages, HTML renders, file previews, MCP apps, and agent output are untrusted; WebViews run ephemeral, sandboxed iframes where only the top frame reaches the native bridge (never raw IPC/Node/host shell).
9. **Workspace write escape:** Filesystem writes MUST remain constrained by workspace path rules (canonicalization + symlink escape checks).

### 5.3 Intentional Non-Vulnerabilities (Explicit Design Boundaries)
- Full-scope session = OS user shell (token leak is critical; shell capability itself is intended).
- `filesystem:read` covers what the host OS account can read.
- `Access-Control-Allow-Origin: *` on bearer-authenticated host APIs (no cookie auth).
- Plain HTTP on a private LAN/Tailnet when explicitly configured (DPoP binds credentials; E2E Relay mode encrypts traffic when traversing untrusted networks).
- Remote media/images inside rendered Markdown (provided no credentials or environment IDs are sent).
- Webhook capability URL triggers its single bound task unless HMAC signature verification is enabled for that task.
- In Direct Brokered Mode, a compromised relay signing key can request mints unless `require_device_approval` is enabled (mitigated by pinned key manifests and optional E2E Relay Mode).

### 5.4 Static Enforcement & Auditability
- **Secret redaction pipeline:** All secret-named config keys require `Redacted<T>` wrappers (enforced by static lint).
- **Trace hygiene:** Strip caller IP, `user-agent`, hook token paths, and sender-supplied `traceparent`/`b3` headers at the relay ingress boundary.
- **Audit logs:** Every pairing, mint, device approval/revocation, scope change, policy block, and DLQ rejection emits a structured audit record carrying `correlation_id` and `principal_kind` (zero secret material).

---

## 6. Licensing & Clean-Room Obligations (`LICENSE` & `TRADEMARK.md`)

- **`LICENSE` (MIT, `Copyright (c) 2026 T3 Tools Inc.`):** Grants source-code reuse rights **only** with attribution notices preserved. Because Ferro AI Studio is built independently in pure Ferro + native Swift/Kotlin, **no `t3code` source code is copied**.
- **`TRADEMARK.md` (Mandatory Hard Constraints):** The MIT license grants **zero** rights to T3 Tools, Inc. trademarks, service marks, trade names, trade dress, or brand assets (`T3 Code`, `T3 Connect`, `T3 Tools`, `T3` wordmark, `assets/`, `T3Wordmark`, `t3.codes`, `app.t3.codes`, `com.t3tools.*`).
- **Clean-Room Release Checklist (blocks release if any fail):**
  1. Zero occurrences of `T3 Code`, `T3 Connect`, `T3 Tools`, `t3code`, `t3nitro`, `t3.codes`, or `com.t3tools.*` in user-facing UI, bundle IDs, URL schemes, domains, manifests, or app store metadata.
  2. 100% original Ferro AI Studio branding, forged-iron icons (`assets/icons/`), splash screens, and `@ferro/theme@1` palette names (do **not** ship `t3-chat-*` themes).
  3. Zero copied binary/image/SVG brand assets from `t3code/assets/` or `apps/mobile/assets/`.
  4. Independent implementations of relay, E2E framing, native bridges, and mobile UI.
  5. Optional factual plain-text disclosure only where legally desired; never imply affiliation or endorsement by T3 Tools, Inc.

---

## 7. Numbered Requirements & Verifiable Acceptance Criteria

### 7.1 Relay Protocol & E2E Encryption (`REM-001`–`REM-022`)
- **REM-001 (Dual Modes):** Relay supports both `DirectBrokered` (default, data off relay) and `E2ERelayed` (zero-knowledge proxied WS). *AC:* Integration test verifies zero prompt/diff bytes transit relay in `DirectBrokered`, and relay captures only opaque ciphertext in `E2ERelayed`.
- **REM-002 (Crypto Provider Contract):** All crypto flows through `RelayCryptoProvider` backed by vetted OS/native libraries (Ed25519, X25519, P-256 ES256, HKDF-SHA256, XChaCha20-Poly1305, CSPRNG). *AC:* Zero custom curves or toy noise modules in `providers/`; deterministic RFC test vectors pass on all targets.
- **REM-003 (E2E Forward Secrecy & Ratchet):** Each `E2ERelayed` WS session performs ephemeral X25519 ECDH signed by host Ed25519, derives directional HKDF keys, and rekeys every `10,000` frames or `3,600 s`. *AC:* Compromising session key epoch `N` fails to decrypt captured epoch `N-1` and `N+1` frames in TCK test.
- **REM-004 (E2E Padding & Replay Window):** E2E frames pad plaintext to 64-byte buckets and enforce a 1,024-bit sliding replay bitmap per `(session_id, direction, key_epoch)`. *AC:* Replayed, tampered-AAD, or wrong-direction frame returns closed error and increments DLQ/audit metric.
- **REM-005 (DPoP Token Exchange):** `POST /v1/client/dpop-token` mints 30-min ES256 DPoP-bound access tokens covering `environment:connect`, `environment:status`, and `mobile:registration`. *AC:* Unbound bearer call to DPoP endpoints returns `401` with `WWW-Authenticate: DPoP`.
- **REM-006 (Proof-Safe Connect Minting):** `POST /v1/environments/:id/connect` verifies DPoP proof before minting and spends `jti` **only after** host returns a valid signed response proof. *AC:* Simulated offline host fails with timeout/502 while retry using same unspent proof succeeds when host comes online.
- **REM-007 (Manual Redirect on Mint):** Relay-to-host mint and health requests MUST set `redirect: manual`. *AC:* Adversarial test returning `302` to arbitrary URL fails closed without following redirect or leaking proof JWT.
- **REM-008 (Key Manifest Rotation):** Relay serves `GET /v1/cloud-mint-keys` with `Cache-Control: no-store`; hosts accept successor keys only when signed by an already-trusted key. *AC:* Unsigned or revoked-key manifest is rejected; relinking clears prior link's trusted keys.
- **REM-009 (Link Revocation Cascade):** `DELETE /v1/client/environment-links/:id` atomically revokes link + credential hashes, clears offline webhook inbox, and triggers tunnel teardown. *AC:* Post-revocation mint returns `401`/`403` immediately (and `<= 30s` across warm edge isolate caches).
- **REM-010 (Host Enrollment Zero-Credential Flow):** `POST /v1/host-requests` accepts host Ed25519 proof, stores only salted SHA-256 email/network digests, enforces `MAX_PENDING_PER_ADDRESS=10`, `MAX_PER_NETWORK_DAY=5`, `7d` expiry, and requires verified-email approval of exact `host_pub` thumbprint. *AC:* Database inspection shows zero plaintext email addresses; duplicate active key rejected with conflict.
- **REM-011 (Connector Token Sealing):** Cached managed-tunnel connector tokens are encrypted at rest using XChaCha20-Poly1305 with `tunnel_id` AAD; decrypt failure degrades cleanly to cache miss. *AC:* Swapping `tunnel_id` or key fails decryption and forces re-provision without panic.
- **REM-012 (Request Deadlines & Shedding):** Standard relay API enforces `9,000 ms` deadline; webhook routes enforce `25,000 ms`; agent-activity publishes apply rate-limit + slow-publish shedding (`429` + `Retry-After`). *AC:* Fault-injected slow DB returns `504` at `<= 9.5s` with trace span intact.
- **REM-013 (Rate Limit Fail-Open):** All 6 relay rate limiters fail open on limiter backend outage while emitting warning log + span annotation. *AC:* Simulated limiter exception allows request through and sets `rate_limiter_failed_open=true`.
- **REM-014 (Shared Upstream 429 Pause):** Upstream Cloudflare/provider `429` persists `paused_until_ms` in shared DB so all isolates pause together and emit `Retry-After`. *AC:* Two-isolate test stops issuing upstream calls after first `429`.
- **REM-015 (Webhook Forwarding & Header Hygiene):** Strips `host`, `cookie`, `x-real-ip`, `proxy-*`, `cf-*`, `x-forwarded-*`, `x-b3-*`, `traceparent`, `tracestate`, `b3`, and internal relay headers; caps body `1 MiB` and response `64 KiB`. *AC:* Echo server test confirms zero stripped headers reach upstream; `> 1 MiB` body returns `413`.
- **REM-016 (Offline Webhook Inbox):** Holds undeliverable webhooks (`502`/`503`/`504`/`530`) for `24h`, capped at `1,000` requests, `50 MiB` total, `100` per hook, retry backoff cap `10m`, max `25` counted failures; flushes on `/hooks/wake`. *AC:* Held hook survives relay restart and delivers exactly once after host wakes.
- **REM-017 (Push Queues & 24h PII DLQ):** APNs (`batch=10`), FCM (`batch=100`, `1s` wait to coalesce stale updates), and tunnel-release (`batch=20`, `concurrency=3`) use dedicated DLQs; push DLQs expire in `24h`. *AC:* Queue config validation confirms 24h retention on APNs/FCM DLQs and stale burst coalescing.
- **REM-018 (Agent Activity Bounds & Tombstones):** Enforces `summary<=120`, `status<=40`, `deepLink<=512`, `rows<=5`, APNs payload `<=4,096 B`, row TTLs (`2h` running / `24h` waiting / `15m` terminal), and JSON-null tombstones with proof `jti` arrays. *AC:* Replaying an older publish after deletion cannot resurrect the activity row.
- **REM-019 (Telemetry Redaction & Symbolication):** Strips caller IP, `user-agent`, secret hook path tokens, and sender `traceparent`; caps source maps `16 MiB` compressed / `32 MiB` decoded / `2` per request / `1 MiB` growth. *AC:* Span snapshot contains zero IP/UA/hook-token strings.
- **REM-020 (Self-Hosted Pure-Ferro Relay Binary):** Builds and runs standalone `ferro-ai-studio-relay` with SQLite WAL, OS TLS, and zero cloud credentials required. *AC:* End-to-end test links local host + mock mobile client purely over localhost/LAN.
- **REM-021 (Hosted Edge Deployment Profile):** Supports Cloudflare Workers + Hyperdrive Postgres (`prepare: false`) + Durable Object inbox + Queues + R2 + `aws:us-west-2` placement. *AC:* Staging deploy + live smoke test passes before `prod` promotion.
- **REM-022 (Router Param Length):** Relay router supports `max_param_length >= 512` for delegated IDs. *AC:* 400-char delegated `thread_id` routes cleanly without truncation/404.

### 7.2 Supporting Cloud & Infra Services (`REM-023`–`REM-032`)
- **REM-023 (Isolated State-Key Stack):** Deploy-state encryption key lives in a separate stack with yearly rotation, 30-day deletion window, delete protection, and per-environment OIDC roles pinned via `EncryptionContext`. *AC:* Preview role fails `kms:Decrypt` against a `prod` ciphertext.
- **REM-024 (Self-Hosted Secret Sealing Fallback):** Supports `age`/Vault Transit secret sealing for operators without AWS KMS. *AC:* Round-trip seal/open succeeds offline with local key.
- **REM-025 (Isolated Status Plane):** Status service shares zero DB, auth, secrets, or deploy pipeline with the relay; public site is read-only (`15s` cache); admin site sits behind Access/OIDC domain allowlist. *AC:* Killing relay DB leaves `status.ferrostudio.dev` and `/admin` fully operational.
- **REM-026 (Probe Hysteresis & Manual Banner):** 1-min probes treat relay `/health >= 4,000 ms` as failing; `2` bad -> `Problems`, `3` bad -> `Down`, `5` good -> `Working`; probes NEVER auto-flip incident banner; `feed.xml` suppresses `backfill` entries. *AC:* Deterministic simulation verifies exact transition counts and unchanged banner flag.
- **REM-027 (Status Machine Output & Uptime):** Serves `status.json` (`working|problems|down|unknown`) and `feed.xml`; only `Down` minutes reduce 90-day uptime percentage. *AC:* Schema test validates `status.json` and confirms `Problems` minutes keep uptime `100%`.
- **REM-028 (Task Cache & Retention):** Content-addressed remote cache retains `8` entries per key, `9d` artifact TTL, `64 GB` budget, `1d` multipart abort. *AC:* Cold checkout restores cached artifact; mutating input invalidates key cleanly.
- **REM-029 (Native-Client Portable Store):** Fingerprint-keyed iOS/Android dev binaries stored with `30d` retention, `64 MiB` multipart parts, and SHA-256 digest checked before install. *AC:* Tampered download fails digest check and aborts install.
- **REM-030 (Cache Auth & Fork Isolation):** Token SHA-256 digests live in KV/SQLite (`60s` cache) never touched by deploys; fork PRs receive zero cache credentials and degrade to read-only fallback. *AC:* Revoked token returns `401` within `60s`; anonymous read/write returns `401`.
- **REM-031 (Worker Self-Polling Admission):** Task cache caps per-isolate concurrency (`reads=4`, `stores=2`, `10s`/`30s` waits, `50ms` self-poll timer). *AC:* Burst test queues without cross-request hangs and returns bounded timeout rejection when exhausted.
- **REM-032 (Privacy-Safe Build Telemetry):** Spools `<= 2,000` reports (`3s` timeout, `15s` flush), tracks miss category + avoided time, and emits zero commands/paths/env/logs. *AC:* Payload audit test asserts absence of sensitive field keys and command strings.

### 7.3 Mobile Supervision Clients & Native Bridges (`REM-033`–`REM-049`)
- **REM-033 (Native Mobile Companions, Zero RN/Expo):** Ship native SwiftUI/UIKit (`ios-arm64`, iOS `18.0+`) and Kotlin/Jetpack Compose (`android-arm64`, API `26+`) shells with zero React Native, Expo, or Hermes dependency. *AC:* Dependency graph audit confirms zero JS bundle runtime in mobile release artifacts.
- **REM-034 (Shared Wire Contract Parity):** Both mobile shells validate against golden JSON fixtures generated from `src/mobile_core/` (`@ferro/relay-protocol@1` & `@ferro/control-plane@1`). *AC:* CI runs fixture decode/encode tests on both Swift and Kotlin builds.
- **REM-035 (Semantic Route Presets & Adaptive Layout):** All mobile screens use `Page`/`Sheet`/`Modal`/`Immersive` presets; split-view preserves `>= 480 pt` center width; active `Thread` covers tab bar; error boundary provides recovery CTA. *AC:* Snapshot tests on iPhone, iPad split, and Android foldable verify zero clipped headers or trapped errors.
- **REM-036 (Remote Thread & Streaming Timeline):** Renders streaming Markdown, syntax highlighting, RaTeX math, reasoning, tool calls, sub-threads, and child-thread approvals with zero layout jitter. *AC:* 200-chunk streaming fixture renders at `>= 55 fps` on mid-tier reference device.
- **REM-037 (Inline Approvals & Device Approval):** Supports `Allow Once`, `Allow for Thread`, `Deny`, and new Connect device-key approval cards when `require_device_approval` is enabled. *AC:* Tapping `Deny` sends signed decision once and transitions card to resolved state without strikethrough.
- **REM-038 (Native Review Diff Surface):** `StudioReviewDiff` provides imperative `setRowsJson`, incremental `setTokensPatchJson` (stale discard), visible-row highlighting, collapse/viewed toggles, and inline comments. *AC:* 50-file diff scrolls smoothly with zero full-list re-render on token patch arrival.
- **REM-039 (Composer, Attachments & Voice):** Supports `@` mentions, `/` commands, secret input sheet (non-persisted), attachments with cancelable progress, and dual-path dictation (on-device Speech + host STT fallback + audio routing + dBFS meter) plus read-aloud bar. *AC:* Revoked mic permission shows graceful Settings CTA; secret value never appears in SQLite draft table.
- **REM-040 (Native Terminal Surface):** `StudioTerminal` embeds `libghostty-vt` with imperative `writeOutput`, shared PTY dimensions, keyboard avoidance, and configurable accessory bar. *AC:* High-throughput `yes | head -n 5000` output updates cleanly without dropping input focus.
- **REM-041 (Multi-Host Switching & Pairing):** Supports camera QR scan, `ferro-studio://` pairing links, direct LAN/Tailnet URLs, host requests approval, and live route/latency indicators. *AC:* Switching hosts preserves each host's draft, scroll position, and pending approvals.
- **REM-042 (Local-First Auth & Optional Cloud):** Works fully without any cloud account on LAN/Tailnet/self-hosted relay; `StudioAuth` loads lazily only when hosted relay is configured. *AC:* Fresh install pairs with local daemon in zero sign-in screens.
- **REM-043 (Push, Live Activities & Widgets):** iOS supports APNs, ActivityKit `AgentActivity`, and `WidgetKit` (`AgentActivity` + `SubscriptionUsage`); Android supports FCM, ongoing Live Updates, and Glance widgets; foreground suppression silences active-thread alerts. *AC:* Background push wakes/updates Lock Screen activity; active thread suppresses duplicate alert.
- **REM-044 (Offline Outbox & Reconciliation):** Persistent SQLite outbox queues prompts, approvals, and triage actions with `op_id` idempotency keys, delivers FIFO on reconnect, supports edit/cancel, and reconciles against event cursors. *AC:* Toggle airplane mode -> enqueue 3 actions -> reconnect -> server receives each action exactly once in order.
- **REM-045 (Background Resume Tracking):** Records `getLastBackgroundDurationMs()` natively to avoid OS suspension skew; triggers delta catch-up for short pauses and snapshot refresh for stale pauses. *AC:* Mock 5s vs 30m background durations select delta vs full sync deterministically.
- **REM-046 (Deep Links & Share Extension):** Native consumption prevents replay on reload; blocks cloud-only paths when unconfigured; strips `branch`/`worktreePath` from draft links; share extension accepts text, 1 URL, up to 8 images/videos/files. *AC:* Unit tests verify param stripping and single-consumption intent handling.
- **REM-047 (Themes, Haptics & Anti-AI-Slop):** Ships `@ferro/theme@1` forged-iron dark/light + High Contrast (`>= 7:1`) + Material You; respects `streamingHapticsEnabled` (off by default); `<= 2` badges/row; `<= 40` char placeholders; zero sparkles icons. *AC:* `run_theme_tck` and mobile UI audit pass cleanly.
- **REM-048 (Full Native Bridge Coverage):** All 10 bridge modules (`StudioPlatform`, `StudioAuth`, `StudioHighlights`, `StudioMarkdown`, `StudioReviewDiff`, `StudioTerminal`, `StudioVoice`, `StudioPreviewTunnel`, `StudioUIKit`, `StudioWidgets`) compile cleanly with typed error returns and graceful Android/iOS capability fallbacks. *AC:* Each bridge passes its platform harness smoke suite; no unhandled crashes on denied permissions.
- **REM-049 (Hardware Keyboard & Shortcuts):** iPad/Android tablet builds support `CommandPalette`, thread jump hints, and native hardware keyboard bindings. *AC:* `Cmd/Ctrl+K` opens palette; arrow navigation selects and opens target thread.

### 7.4 Security, Zero-Trust & Clean-Room Legal (`REM-050`–`REM-060`)
- **REM-050 (Session & Pairing Exclusivity):** Zero unauthenticated RPC/WS/MCP access; one-time pairing tokens fail on second redemption. *AC:* Replay test receives `401`/`403` on second redeem.
- **REM-051 (Scope & MCP Isolation):** Enforces declared scopes per RPC/HTTP/MCP tool; `mcp-client` rejected on non-`/mcp`; read-only MCP rejects write tools. *AC:* Matrix test confirms 100% negative cases denied.
- **REM-052 (Policy & Mode Ceilings):** Runtime-mode ceilings, `linkOrigin`, and managed policy locks cannot be bypassed by narrow clients, agents, or peer links. *AC:* Escalation attempt emits `policy_denied` audit event and returns `403`.
- **REM-053 (Guest Share Isolation):** Guest HMAC tokens read one thread and propose messages only; rejected on RPC/WS/MCP and after share close/rotate. *AC:* Cross-thread ID probe returns `403`/`404`.
- **REM-054 (Host Identity & Downgrade Protection):** Clients validate pinned host identity before sending credentials and refuse HTTPS -> HTTP downgrades. *AC:* MITM cert/key mismatch aborts connection with zero credential header sent.
- **REM-055 (Sandboxed Preview & MCP WebViews):** Ephemeral WebViews restrict URLs via `allowedURLs`, confine native bridge to top frame only, and disable direct IPC/shell/Node access. *AC:* Cross-origin iframe calling bridge receives undefined/no-op.
- **REM-056 (Workspace Write Containment):** File writes canonicalize paths and reject symlink escapes outside workspace roots. *AC:* Traversal (`../`) and escaping symlink write tests fail closed.
- **REM-057 (Zero Secret Leakage):** Secrets never appear in logs, traces, error strings, relay metadata, or draft DBs; config readers enforce `Redacted<T>`. *AC:* Canary secret injected through full request/error/log pipeline yields `0` grep hits.
- **REM-058 (Audit Trail Integrity):** All pairing, mint, device approval, revocation, and policy-denial actions emit structured redacted audit events with `correlation_id`. *AC:* Security smoke suite verifies exact audit event sequence.
- **REM-059 (Clean-Room Branding Gate):** CI grep gate verifies zero T3 trademarks (`T3 Code`, `T3 Connect`, `T3 Tools`, `t3code`, `t3nitro`, `t3.codes`, `com.t3tools`, `t3-chat-`) across source, manifests, assets, and generated metadata. *AC:* CI fails immediately on any match.
- **REM-060 (Legal & Asset Independence):** Zero copied binary icons, wordmarks, or source files from `t3code`; independent `@ferro/theme@1` palettes and Ferro AI Studio assets shipped under repository license. *AC:* Release checklist verifies asset provenance table and zero third-party trademark hits.
