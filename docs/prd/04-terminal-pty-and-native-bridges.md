# PRD 04: Terminal, PTY, Audio/Speech, Remote Transport & Native Bridges

- **Product:** Ferro AI Studio
- **Status:** Draft — Ready for Implementation
- **Document ID:** `PRD-04`
- **Contracts Defined:** `@ferro/terminal@1`, `@ferro/audio-speech@1`, `@ferro/remote-transport@1`, `@ferro/resource-monitor@1`, `@ferro/window-capture@1`, `@ferro/hotkey-chord@1` (plus real OS bindings for existing `@ferro/secret-store@1`)
- **Primary Reference Baseline:** `t3code` commit `37fa649a4332d91a379a3fe9ad9f8edc3600a360`
- **Target Architecture:** Pure Ferro 3-binary blueprint (zero Electron, zero React, zero Node.js runtime)
- **Target Platforms:** `macos-arm64`, `linux-x86_64` (glibc), `linux-aarch64` (glibc), `windows-x86_64`, `wasm32` (web client rendering only)
- **Rulebook Governance:** `G001` (pure `.ferro` core), `G002` (no `extern fn` outside `providers/`), `G003` (zero cross-OS symbol bleed), `G004` (`plugger.lock` FIPS 180-4 SHA-256 + allowlisted `link_flags`)

---

## 0. Purpose & Ecosystem Reality Check

This PRD specifies every native, terminal, audio/speech, remote-host, capture, hotkey, secret-retrieval, and process-telemetry bridge required for **Ferro AI Studio** to achieve full functional parity with the `t3code` baseline without Electron, React, or Node.js.

### 0.1 Existing Pure-Ferro Assets vs. Real OS Gaps

Per the Phase 1 Ferro ecosystem audit, several `ferro/pkg/*` modules are **small algorithmic/framing micro-modules** rather than complete OS engines. Ferro AI Studio reuses their pure data types and helpers inside the core binary, while placing real OS interactions strictly behind compile-time DI contracts in `providers/<os>/` or inside the native host binary (`hosts/<os>/`):

| Subsystem | Existing Ecosystem Asset | Actual Scope Today | Ferro AI Studio Strategy |
| :--- | :--- | :--- | :--- |
| PTY geometry & termios flags | `ferro/pkg/pty` (`34 LOC`) | `WinSize`, `winsize_clamp`, `make_raw_lflag`, `is_raw_lflag` | Reuse `WinSize` / raw-flag helpers in core; implement `openpty`/`forkpty` & ConPTY in `providers/<os>/terminal/` or `hosts/<os>/`. |
| VT100 CSI parser | `ferro/pkg/vt` (`44 LOC`) | `parse_csi` for `ESC [ p0 ; p1 <final>` only | Keep as lightweight test/filter helper; embed `libghostty-vt` `1.0.2` C ABI for full emulation, reflow, scrollback, Kitty keyboard, OSC 8/52, grapheme clusters. |
| Terminal cell grid | `ferro/pkg/terminal` (`52 LOC`) | `TermGrid` (`Vec<u8>` ASCII grid, basic scroll-up) | Use as headless mock backend in TCKs only; production rendering uses `libghostty-vt` render snapshots. |
| Audio PCM & WAV | `ferro/pkg/audio` (`54 LOC`) | `clamp_pcm16`, `apply_gain`, `rms_energy`, 44-byte `wav_header` | Reuse for PCM normalization, WAV framing, and VU metering; bind real audio I/O, `audio.cpp`, `transcribe-cpp`, and Apple `Speech` via `@ferro/audio-speech@1`. |
| OS secret store | `ferro-plugger` `@ferro/secret-store@1` | Contract + TCK complete; providers are in-memory `Vec<SecretEntry>` | Wire real macOS `Security.framework`, Linux `libsecret-1` / Secret Service D-Bus, and Windows DPAPI (`CryptUnprotectData`) behind `@ferro/secret-store@1`. |
| Window capture & feedback | `ferro-capture` (`v0.2.0`) | Production 3-binary app (`ferro-capture-core` + SwiftUI/GTK4/WinUI3 hosts, ScreenCaptureKit, OCR, PII redaction) | **Reuse/align** with `ferro-capture` for desktop screenshot capture; wrap Wayland Hyprland & KDE KWin restricted-interface helpers only where compositor-native active-window capture is required. |
| SSH & Tailscale | None in `ferro` / `ferro-plugger` | No existing transport package | Implement `@ferro/remote-transport@1` wrapping system `ssh`/`ssh.exe` and `tailscale`/`tailscale.exe` with strict allowlists and fail-closed host-key verification. |
| Process telemetry | None in `ferro` / `ferro-plugger` | No existing process-table/footprint contract | Implement `@ferro/resource-monitor@1` with OS-native `/proc`, `sysctl`/`proc_pid_rusage`, and Win32 Toolhelp32 collectors (or crash-isolated Rust sidecar speaking NDJSON v3). |

### 0.2 The 3-Binary Isolation Boundary

1. **Core Binary (`ferro-studio-core`, pure `.ferro`):** Owns PTY session state machines, `BoundedTerminalHistory`, VT replay sanitization, multi-viewer grid negotiation, query-reply ownership, adaptive output windowing, speech pipeline orchestration, voice cleanup decoding, SSH config/known_hosts parsing, Tailscale status/route analysis, history rings, policies, redaction, and `schema_version: 1` `--json` outputs. Zero `extern fn`, zero OS headers, zero `.c/.rs/.swift/.ts/.py/.sh` files.
2. **Compile-Time OS Providers (`providers/<os>/`, `.ferro` + `plugger.lock`):** Own minimal, audited `extern fn` bindings for `libghostty-vt`, PTY syscalls, `Security.framework` / `libsecret` / DPAPI, `CGEventTap`, `sysctl` / `proc_pid_rusage` / Toolhelp32, and non-blocking pipes/sockets. Selected strictly per target via `--plugger plugger.lock` with zero cross-OS symbol bleed (`G003`).
3. **Native Host & Isolated Worker Binaries (`hosts/<os>/` and optional sidecars):** Host UI shell (`SwiftUI`/`AppKit`, `GTK4`/`Wayland`, `WinUI 3`), crash-isolated inference workers (`audio.cpp` TTS/alignment, `transcribe-cpp` STT, ONNX cleanup tagger), OS-identity-bound helpers (`ferro-kde-snap-shot`, `ferro-hyprland-snap-shot`), and `ferro-apple-speech` (macOS 26+ Swift CLI/XPC helper).

### 0.3 Naming Conventions

- Canonical product name: **Ferro AI Studio** (CLI: `ferro-studio`, state dir: `~/.ferro-studio/`, deep link: `ferro-studio://`).
- Native helper binaries (when out-of-process): `ferro-apple-speech`, `ferro-browser-secret`, `ferro-hyprland-snap-shot`, `ferro-kde-snap-shot`, `ferro-mac-modifier-pair`, `ferro-resource-monitor[.exe]`.
- All exported identifiers, filenames, and CLI flags follow concrete domain abstractions only.

---

## 1. `@ferro/terminal@1` SPI

Replaces `t3code`'s `packages/terminal-ghostty`, `native/libghostty-vt`, and `apps/server/src/terminal/{Manager,NodePtyAdapter,OutputProtocol,browserCommand}.ts`.

### 1.1 Contract Definition (`contracts/terminal.ferro`)

```ferro
namespace contracts.terminal;

pub fn terminal_contract_id() -> str { "@ferro/terminal@1" }

@derive(Copy, Eq)
pub struct TerminalSize {
    pub cols: u16,         // clamped [1, 65535]
    pub rows: u16,         // clamped [1, 65535]
    pub cell_width_px: u16,
    pub cell_height_px: u16,
}

@derive(Copy, Eq)
pub enum TerminalStatus {
    Starting,
    Running,
    Exited,
    Closed,
    Error,
}

@derive(Copy, Eq)
pub enum CursorStyle {
    Bar,
    Block,
    Underline,
    HollowBlock,
}

pub struct PtySpawnRequest {
    pub shell: str,
    pub args: Vec<str>,
    pub cwd: str,
    pub env_overrides: Vec<EnvPair>,
    pub env_unset: Vec<str>,
    pub size: TerminalSize,
}

pub struct EnvPair {
    pub key: str,
    pub value: str,
}

pub struct PtyHandle {
    pub slot: u64,
    pub generation: u64,
    pub pid: u32,
    pub device_path: Option<str>, // POSIX ptsName; None on Windows
}

pub struct PtyExitInfo {
    pub exit_code: i32,
    pub signal: Option<i32>,
}

pub struct TerminalSnapshot {
    pub thread_id: str,
    pub terminal_id: str,
    pub session_generation: str,
    pub status: TerminalStatus,
    pub pid: Option<u32>,
    pub cwd: str,
    pub worktree_path: Option<str>,
    pub history: str,
    pub incremental: bool,
    pub sequence: u64,
    pub size: TerminalSize,
    pub label: str,
    pub has_running_subprocess: bool,
    pub exit_code: Option<i32>,
    pub exit_signal: Option<i32>,
    pub error: Option<str>,
}

pub struct TerminalHyperlink {
    pub kind: LinkKind,      // Url | FilePath
    pub text: str,
    pub start_col: u16,
    pub start_row: u32,
    pub end_col: u16,
    pub end_row: u32,
    pub resolved_target: Option<str>,
}

@derive(Copy, Eq)
pub enum LinkKind { Url, FilePath }

pub struct TerminalSearchMatch {
    pub row: u32,            // screen-coordinate row (including scrollback)
    pub occurrence_index: u32,
    pub start_col: u16,
    pub end_col: u16,
}

pub struct TerminalScrollbar {
    pub total_rows: u32,
    pub offset_row: u32,
    pub viewport_rows: u32,
}

pub trait TerminalPtyProvider {
    fn provider_id(self) -> str;
    fn spawn(mut self, req: PtySpawnRequest) -> Result<PtyHandle, TerminalError>;
    fn read_nonblocking(mut self, h: PtyHandle, max_bytes: u64) -> Result<Option<Bytes>, TerminalError>;
    fn write_bytes(mut self, h: PtyHandle, data: [u8]) -> Result<u64, TerminalError>;
    fn resize(mut self, h: PtyHandle, size: TerminalSize) -> Result<bool, TerminalError>;
    fn poll_exit(mut self, h: PtyHandle) -> Result<Option<PtyExitInfo>, TerminalError>;
    fn terminate(mut self, h: PtyHandle, signal: Option<i32>) -> Result<bool, TerminalError>;
    fn close(mut self, h: PtyHandle);
}

pub trait TerminalEmulator {
    fn abi_version(self) -> str;
    fn create(mut self, size: TerminalSize, scrollback_max_bytes: u64) -> Result<u64, TerminalError>;
    fn vt_write(mut self, handle: u64, data: [u8]) -> Result<bool, TerminalError>;
    fn reset_and_replay(mut self, handle: u64, sanitized_history: [u8]) -> Result<bool, TerminalError>;
    fn resize(mut self, handle: u64, size: TerminalSize) -> Result<bool, TerminalError>;
    fn set_theme(mut self, handle: u64, theme: TerminalTheme) -> Result<bool, TerminalError>;
    fn scroll_viewport(mut self, handle: u64, delta_rows: i32) -> Result<bool, TerminalError>;
    fn scroll_to_bottom(mut self, handle: u64) -> Result<bool, TerminalError>;
    fn scrollbar(self, handle: u64) -> Option<TerminalScrollbar>;
    fn encode_key(self, handle: u64, evt: TerminalKeyEvent) -> Result<Bytes, TerminalError>;
    fn encode_paste(self, handle: u64, text: str) -> Result<Bytes, TerminalError>;
    fn encode_mouse(self, handle: u64, evt: TerminalMouseEvent) -> Result<Bytes, TerminalError>;
    fn encode_focus(self, handle: u64, focused: bool) -> Result<Bytes, TerminalError>;
    fn hyperlink_at(self, handle: u64, col: u16, row: u32) -> Option<str>;
    fn search(self, handle: u64, query: str) -> Vec<TerminalSearchMatch>;
    fn serialize_state(self, handle: u64) -> Result<Bytes, TerminalError>;
    fn restore_state(mut self, handle: u64, snapshot_bytes: [u8]) -> Result<bool, TerminalError>;
    fn render_frame(mut self, handle: u64) -> Result<RenderSnapshot, TerminalError>;
    fn dispose(mut self, handle: u64);
}
```

### 1.2 Cross-OS PTY Spawning Strategy

| Platform | Mechanism | Platform-Specific Requirements |
| :--- | :--- | :--- |
| **macOS (`macos-arm64`)** | POSIX `openpty` / `forkpty` (or `posix_spawn` with slave fd wired via `posix_spawn_file_actions_adddup2` + `TIOCSCTTY`) | Set `O_NONBLOCK` and `FD_CLOEXEC` on master fd; monitor via `kqueue` (`EVFILT_READ` + `EVFILT_PROC` `NOTE_EXIT`). Start login shells (`zsh -l -o nopromptsp`, `bash -l`) so `~/.zprofile` and `~/.bash_profile` load. Apply `TIOCSWINSZ` using clamped `pkg.pty.WinSize`. |
| **Linux (`linux-x86_64`, `linux-aarch64`, glibc)** | POSIX `openpty` / `forkpty` (`-lutil` or glibc built-in) | Monitor via `epoll` + `pidfd_open` (fallback `waitpid(WNOHANG)`). Read `/proc/<pid>/stat` field 8 (`tpgid`) to distinguish interactive foreground jobs from async prompt helpers. Export `BROWSER=<stateDir>/bin/ferro-browser` only when script path contains no whitespace/quotes/metacharacters. |
| **Windows (`windows-x86_64`)** | Win32 ConPTY (`CreatePseudoConsole`, `ResizePseudoConsole`, `ClosePseudoConsole`) with `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` | Set `TERM=xterm-256color` explicitly (ConPTY ignores terminal-name options). Wait for valid child PID before exposing handle; cancel hung startups by closing pseudo-console + terminating process handle. **Initial clear rewriter:** rewrite ConPTY's initial `CSI 2 J` to `CSI 22 J` so restored session history scrolls into scrollback instead of erasing in place (stop rewriting after alt-screen enter `47`/`1047`/`1049`). Default PowerShell args inject `[Console]::OutputEncoding = $OutputEncoding = [System.Text.UTF8Encoding]::new()`. Terminate process tree via Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`). |

**Inherited Environment Hygiene (all OSes):** Always inherit the user's full environment (never an allowlist that breaks developer tooling), minus the explicit blocklist: `PORT`, `ELECTRON_RENDERER_PORT`, `ELECTRON_RUN_AS_NODE`, `TMUX`, `TMUX_PANE`, `STY`, `WINDOW`, `ZELLIJ`, `ZELLIJ_SESSION_NAME`, `ZELLIJ_PANE_ID`, plus any provider-instance `env_unset` keys (e.g., unresolved secrets).

### 1.3 `libghostty-vt` Emulation & Rendering Strategy

1. **Upstream Pin & ABI:** Pin `libghostty-vt` headers `1.0.2` (revision `573c4a21e02311ae87844af26b6a7a179f82858e`, MIT license). Check `ghostty_version()` / `ghostty_build_info()` at initialization against header major/minor version; fail fast with `TerminalError::AbiMismatch` on incompatibility.
2. **Native Targets (`macos-arm64`, `linux-*`, `windows-x86_64`):** Statically or dynamically link `libghostty-vt` compiled **WITH** `snapshot`, `search`, and `color` features enabled (unlike `t3code`'s WASM build, which strips `-snapshot,-search,-color`). This unlocks zero-copy native `ghostty_search_*`, `ghostty_snapshot_*` (one-shot, compressed scrollback, and page-by-page restore), and `ghostty_color_*` directly from the C ABI.
3. **Web Target (`wasm32`):** Use `ghostty-vt.wasm` (`ReleaseSmall`, `~774 KB`, `-Dvt-features=-snapshot,-search,-color`) + `ghostty-write-pty.wasm` trampoline (`137 B`). Compile both WASM modules once globally; instantiate **one `WebAssembly.Instance` per terminal** because WASM linear memory never shrinks and dropping the instance is the only way to free memory. Install the `write_pty` trampoline into `__indirect_function_table` using `table.grow(1); table.set(idx, fn)` (avoiding `grow(1, fn)` for WebKit compatibility). Client-side search falls back to `selectAll()` + `selectionText({ unwrap: false })` capped at `1 MiB` cacheable text when WASM `-search` is disabled.
4. **Core Emulation Parameters:**
   - Default scrollback cap: `10,000,000` bytes (`10 MB`, matching Ghostty default).
   - Default cursor blink: `true` (`500 ms` interval), reapplied after `RIS` resets while letting explicit `DECSCUSR` / DEC mode `12` win.
   - Synchronized output (DEC mode `2026`): defer frame flushes up to `500 ms`; split incoming buffers before any escape sequence that could reopen DEC `2026` (plain `SGR`, `CUP`, `EL`, `CHA` pass through).
   - Raw bulk cell reads: verify packed 64-bit `GhosttyCell` bit layout via `ghostty_type_json()` (WASM) or compile-time header check (native) before enabling `CELLS_RAW` fast-path; fall back to per-cell iterator on layout mismatch.
   - Replay safety: detach the `write_pty` reply callback during `reset_and_replay` so replayed escape queries never echo back to the live shell.
   - Input compatibility: W3C `GhosttyKey` mapping, consumed-modifier emulation (macOS Option composition), Kitty keyboard release reporting (flag bit `2`), legacy xterm control-byte fixes (`Ctrl+` `` ` ``/`@`/`I`/`M`/`[` when Kitty flags = 0), modified F3 (`CSI 13;m~` -> `CSI 1;mR` under `smkx` mode `66`), CRLF->LF paste normalization with DEC `2004` bracketed paste, DEC `1004` focus events, and DEC `1016` SGR pixel-coordinate mouse reports.
   - Hyperlinks: explicit OSC 8 via `ghostty_grid_ref_hyperlink_uri` plus implicit regex extraction for `http(s)://`, `file://`, quoted paths, spaced paths, and route-aware paths (`[id]`, `(home)`, Next.js `(.)`/`(..)`/`(...)`) with `:line:col`, `(line,col)`, and `line N` suffixes. Wrapped logical lines are joined before matching. Activation modifier: `Cmd` on macOS, `Ctrl` on Linux/Windows.
   - Rendering: Canvas 2D (web/WebView) and native GPU/CoreText/Cairo/Direct2D or 24-bit ANSI (TUI) renderers procedurally draw Powerline (`U+E0B0..U+E0BF`), block elements (`U+2580..U+259F`, snapped outward to whole device pixels), and light/heavy/rounded box-drawing glyphs (`U+2500..U+257F`). Bundle `SymbolsNerdFontMono-Regular.woff2` (MIT) lazily per document/window.

### 1.4 Server-Side PTY Multiplexing, History & Output Backpressure

- **Multi-viewer smallest-grid resize:** Track `viewers: Map<viewer_id, TerminalViewer>` per `(thread_id, terminal_id)`. Multiple streams from the same `viewer_id` share one viewer slot. Effective PTY size is `min(cols) × min(rows)` across all attached viewers that reported a grid so every client renders the complete TUI. When a viewer detaches, recompute and grow the PTY immediately. Broadcast resize changes via `activity` metadata events.
- **Single query-reply owner:** The first attached viewer that sends a reply with `behind_streams == 0` owns query replies until it detaches or overflows. Replies from non-owner or detached viewers are dropped.
- **Bounded chunked history & persistence:**
  - In-memory defaults: `5,000` lines, `8 MiB` UTF-8 bytes, `16 KiB` max chunk length, `4,096` max output delta entries, `4,096` bytes max `omitted_queries` ring, `128` max retained inactive sessions.
  - Persist to `<stateDir>/terminal-logs/` with eCryptfs-safe `<= 143`-byte filenames (SHA-256 hashed fallback for long IDs). Debounce writes (`250 ms`); append incrementally until on-disk size exceeds `2 × max_bytes`, then compact atomically.
  - Track VT parser state across evictions so trimming never cuts mid-escape sequence or mid-UTF-16 surrogate pair.
  - Incremental attach: serve only delta chunks when `(session_generation, after_sequence)` matches, no control sequence is pending, and no delta was evicted; otherwise send full sanitized tail.
- **History replay sanitization (`neutralize_inherited_history`):** Strip query/reply traffic (`CSI n`, `CSI R`, `CSI c`, `DECRQM`/`DECRPM`, `XTVERSION >q`, Kitty `?u`, `DECRQSS`/`XTGETTCAP` DCS, `OSC 10/11/12` queries/reports, `OSC 4` all-`?` queries) while preserving setters and executed C0 controls (`0x00–0x0F`). Append `INHERITED_INPUT_RESET` (exits active alternate screen `47`/`1047`/`1049`, pops Kitty stacks, disables mouse/focus/bracketed-paste modes).
- **Adaptive byte-windowed output protocol:**
  - Terminal output streams start at `64 KiB` in-flight window and dynamically scale up to `1 MiB` (`64` chunks max) targeting `<= 60 ms` link queue delay using 1-for-1 Ack RTT measurement.
  - Non-terminal streams (config, shell, thread snapshots) use count-only windows (`8` chunks max) to avoid double-serializing multi-MB payloads.
  - Coalesce burst output chunks over a `10 ms` window; flush immediately on lifecycle events (`started`, `exited`, `closed`, `error`, `cleared`, `restarted`, `activity`).
  - Per-stream queue cap: `8 MiB`. Overflow triggers `resync` from current snapshot without terminating the PTY.
- **Subprocess detection & cleanup:**
  - Query `@ferro/resource-monitor@1` `process_table` (fallback: `/bin/ps -eo pid=,ppid=,comm=` on POSIX, PowerShell `Get-CimInstance Win32_Process` on Windows).
  - Adaptive backoff on slow queries (`min(max(interval * 2^failures, query_ms * 4), 60_000 ms)`).
  - Register discovered descendant PIDs with port scanner; unregister on exit/close.
  - On close: send `SIGTERM` (POSIX) or close ConPTY/Job (Windows), wait `1,000 ms` grace period, then escalate to `SIGKILL`.
- **State serialization (native):** `serialize_state()` delegates to `libghostty-vt`'s `ghostty_snapshot_encode`, enabling full screen + scrollback + style + mode capture for seamless daemon restarts and cross-device handoff.

---

## 2. `@ferro/audio-speech@1` SPI

Replaces `t3code`'s `packages/audio-cpp`, `native/apple-speech`, `apps/desktop/src/speech/AppleSpeech.ts`, and `apps/server/src/speech/`.

### 2.1 Contract Definition (`contracts/audio_speech.ferro`)

```ferro
namespace contracts.audio_speech;

pub fn audio_speech_contract_id() -> str { "@ferro/audio-speech@1" }

pub struct PcmAudio {
    pub samples_f32_le: Bytes, // interleaved samples clamped [-1.0, 1.0]
    pub sample_rate: u32,      // 16000 for STT/VAD, model-native (e.g. 24000) for TTS
    pub channels: u16,         // 1 = mono for dictation/alignment
}

@derive(Copy, Eq)
pub enum SpeechBackend {
    Metal,
    Vulkan,
    CoreMl,
    Cpu,
    AppleSpeech,
    CloudOpenAi,
    CloudXai,
    CloudOpenRouter,
    CloudElevenLabs,
}

pub struct AlignedWord {
    pub word: str,
    pub start_seconds: f64,
    pub end_seconds: f64,
}

pub struct TranscribeOptions {
    pub language: Option<str>,       // BCP-47 or None for auto
    pub vocabulary: Vec<str>,
    pub translate_to_en: bool,
    pub filter_silence: bool,
    pub remove_filler_words: bool,
    pub correction_word: Option<str>,
}

pub struct SynthesisRequest {
    pub text: str,
    pub model_id: str,
    pub voice_id: Option<str>,
    pub language: Option<str>,
    pub speed: f32,
    pub voice_clone_clip: Option<PcmAudio>,
}

pub struct CleanupRequest {
    pub transcript: str,
    pub draft: str,
    pub asr_source: AsrSource,
    pub protected_terms: Vec<str>,
    pub correction_word: Option<str>,
    pub custom_instructions: Option<str>,
}

@derive(Copy, Eq)
pub enum AsrSource { Qwen3, Parakeet, Apple, Whisper, Cloud }

pub trait AudioCaptureDevice {
    fn list_input_devices(self) -> Result<Vec<AudioDeviceInfo>, AudioSpeechError>;
    fn start_capture(mut self, device_id: Option<str>, sample_rate: u32) -> Result<u64, AudioSpeechError>;
    fn read_chunk(mut self, stream_id: u64) -> Result<Option<PcmAudio>, AudioSpeechError>;
    fn stop_capture(mut self, stream_id: u64);
}

pub trait SpeechRecognizer {
    fn backend_kind(self) -> SpeechBackend;
    fn supported_locales(self) -> Result<Vec<str>, AudioSpeechError>;
    fn prepare_model(mut self, model_or_locale: str) -> Result<str, AudioSpeechError>;
    fn transcribe_batch(mut self, audio: PcmAudio, opts: TranscribeOptions) -> Result<str, AudioSpeechError>;
    fn begin_stream(mut self, opts: TranscribeOptions) -> Result<u64, AudioSpeechError>;
    fn feed_stream(mut self, stream_id: u64, pcm: PcmAudio) -> Result<StreamTranscriptUpdate, AudioSpeechError>;
    fn finish_stream(mut self, stream_id: u64) -> Result<str, AudioSpeechError>;
    fn abort_stream(mut self, stream_id: u64);
}

pub trait SpeechSynthesizer {
    fn backend_kind(self) -> SpeechBackend;
    fn list_voices(self, model_id: str) -> Result<Vec<VoiceDescriptor>, AudioSpeechError>;
    fn synthesize_stream(mut self, req: SynthesisRequest) -> Result<u64, AudioSpeechError>;
    fn next_chunk(mut self, stream_id: u64) -> Result<Option<SynthesisChunk>, AudioSpeechError>;
    fn align_words(mut self, audio: PcmAudio, text: str, language: str) -> Result<Vec<AlignedWord>, AudioSpeechError>;
    fn cancel_stream(mut self, stream_id: u64);
}

pub trait VoiceCleanupPipeline {
    fn cleanup_transcript(mut self, req: CleanupRequest) -> Result<str, AudioSpeechError>;
}
```

### 2.2 Local TTS & Forced Alignment (`audio.cpp` Integration)

- **Upstream pin:** `pingdotgg/audio.cpp` release **`t3-2026.12.19-signed`**, SHA-256 verified before extraction into `<stateDir>/speech/runtime/`:
  - `darwin-arm64`: `metal` (`libaudiocpp.0.1.0.dylib`, `18.9 MB`)
  - `darwin-x64`: `cpu` (`libaudiocpp.0.1.0.dylib`, `20.2 MB`)
  - `linux-x64`: `vulkan` + CPU fallback, glibc `>= 2.28` (`libaudiocpp.so.0.1.0`, `53.1 MB`)
  - `linux-arm64`: `vulkan` + CPU fallback, glibc `>= 2.28` (`libaudiocpp.so.0.1.0`, `45.2 MB`)
  - `win32-arm64`: `vulkan` + CPU fallback (`audiocpp.dll`, `38.5 MB`)
  - `win32-x64`: `vulkan` + CPU fallback (`audiocpp.dll`, `37.9 MB`)
- **eSpeak-ng data:** Pin `audio-t3-2026.12.19-signed-espeak-ng-data.bin` (`18.4 MB`, SHA-256 verified) required for Kokoro, Piper, Kitten TTS, and Inflect models.
- **ABI & memory safety:** Assert `(audiocpp_abi_version() >>> 16) == 0` at load. **Always copy returned PCM buffers** out of `audiocpp_result_audio` / `audiocpp_result_named_audio` before freeing the result handle; never expose borrowed native pointers to UI layers.
- **Backend fallback:** Attempt configured GPU backend (`metal` / `vulkan`); on session creation error, transparently fall back to `cpu` and record fallback status in diagnostics.
- **Model catalog:** Support the 37 local TTS model configs (Kokoro 82M default, Qwen3-TTS 1.7B/0.6B, Supertonic 3, Pocket TTS EN/FR/DE/IT/PT/ES/Small, M5-TTS, Chotu TTS 0.3, GigaEdge TTS, Libra TTS, LongCat AudioDiT2, Piper Lessac, Inflect Micro v2, Kitten TTS Mini/2, NeuTTS 2E, Chatterbox Turbo, etc.) plus forced word-alignment model (`align`, `offline`).
- **Crash isolation:** Run native `audio.cpp` inference inside an isolated child worker process communicating over `AF_UNIX` / Named Pipe / stdio NDJSON + binary PCM frames. Abort cancels by sending `SIGKILL` (never calling native `dispose()` while inference is active).

### 2.3 On-Device Apple Speech (`native/apple-speech` Wrapper)

- **Target:** macOS 26.0+ (Darwin kernel `>= 25`), built via `xcrun swiftc -O -swift-version 5 -parse-as-library -target <arch>-apple-macos26.0` linking `AVFoundation`, `Foundation`, and `Speech`.
- **Helper binary:** `ferro-apple-speech` bundled under `Contents/Resources/apple-speech/` (macOS universal or host arch). Dev builds without Xcode 26 skip compilation cleanly and surface `SpeechBackend::AppleSpeech` as unavailable.
- **Subcommands & exit codes:**
  - `available` -> `{"value":"en-US,fr-FR,..."}` (BCP-47 locales from `SpeechTranscriber.supportedLocales`)
  - `prepare <locale>` -> installs on-device model assets via `AssetInventory.assetInstallationRequest`, returns resolved BCP-47 locale (`10 min` timeout, serialized with 1-permit lock).
  - `transcribe <locale> <wav-path>` -> runs `SpeechAnalyzer` (`Preset.timeIndexedTranscriptionWithAlternatives`, alternatives subtracted) on 16 kHz mono 16-bit WAV encoded via `pkg.audio.wav_header`, returns final transcript (`max(5 min, audio_duration)` timeout).
  - Exit codes: `0` ok, `1` failure, `2` unsupported locale, `3` unavailable, `64` usage.
- **Cache invalidation:** Cache `supported_locales` only on definitive `available` / `unavailable` responses. Invalidate `prepared_locales` entry if a subsequent `transcribe` fails.

### 2.4 Cross-OS Local STT & VAD Pipeline (`transcribe-cpp` + Silero)

- **Supported platforms:** `darwin-arm64`, `darwin-x64`, `win32-x64`, `linux-x64` (glibc), `linux-aarch64` (glibc). Linux `musl` reports unsupported explicitly.
- **Isolated inference worker:** Spawn `transcribe-cpp` inside a dedicated child process.
  - Default thread count: `min(cores, max(2, floor(cores / 2)))` to prevent spin-wait contention with concurrent coding agents.
  - GPU device discovery runs in a bounded `10 s` probe worker. `acceleration = "auto"` retries on CPU (`TRANSCRIBE_BACKENDS=cpu`) if GPU initialization fails.
  - Enable low-latency `parakeet_buffered` (`chunkMs: 560`, `rightMs: 560`) **only** on dedicated GPUs; CPU and iGPU keep model defaults.
  - On abort or disconnect: **`SIGKILL`** worker immediately (never invoke native teardown during active decode).
- **Model catalog:** Support the 64 GGML/GGUF ASR models from `catalog.json` (Cohere Transcribe 2/Nano/Arabic, Parakeet Unified/Ultra/TDT/Multitalker, Nemotron 3.5 Streaming, Canary 180M/1B/Qwen, Whisper Small/Medium/Large-v3-Turbo, Voxtral Mini 3B/4B, Qwen3-ASR 0.6B/1.7B, Fun-ASR Nano, GigaAM v3, Granite Speech, MedASR, SenseVoice Small). Default: `handy-computer/parakeet-unified-en-0.6b-gguf`. Verify SHA-256 on download and allow linking pre-existing local model files.
- **VAD & chunking:** Silero VAD v6.2 (`silero-vad-v6.2-F32.gguf`, `1.24 MB`, CPU, 1 thread, 16 kHz / 512-sample frames). Threshold `0.3`, `450 ms` prefill, `60 ms` onset, `450 ms` offline tail / `1,650 ms` streaming tail. Non-streaming/non-long-form models cut on pause midpoints (`min 5 s`, `target 30 s`, `max 40 s`) and recursively bisect on `OutputTruncated` / `InputTooLong`. On VAD failure, fall back transparently by replaying raw audio without VAD.
- **Input decoding & unload policy:** Accept `float32` (16 kHz mono, finite, range `[-1.0, 1.0]`), `pcm16`, or `m4a` (host native decoder). Honor idle unload timeouts: `immediately`, `min_2`, `min_5`, `min_10`, `min_15`, `hour_1`, `never`.

### 2.5 Cloud STT & TTS Providers

All cloud keys are stored in `@ferro/secret-store@1`, resolved freshly per request (invalidating cached references), sent with HTTP redirects disabled (`redirect: error`) and tracing propagation stripped:

| Provider | STT Endpoint & Model | TTS Endpoint & Model | Auth Header |
| :--- | :--- | :--- | :--- |
| **OpenAI** | `POST https://api.openai.com/v1/audio/transcriptions` (`gpt-transcribe`, `keywords[]`, `languages[]`) | Optional BYO | `Authorization: Bearer <key>` |
| **xAI** | `POST https://api.x.ai/v1/stt` (`grok-voice-transcribe-2.0`, `keyterm`, `filler_words`, `vad_threshold`) | `POST https://api.x.ai/v1/tts` (`grok-tts`, 24 kHz PCM -> MP3) | `Authorization: Bearer <key>` |
| **OpenRouter** | `POST https://openrouter.ai/api/v1/audio/transcriptions` (ZDR catalog cached `10 min`, base64 `wav`/`m4a`, `provider: { zdr: true }`, OAuth callback `/api/voice/cloud/openrouter/callback`) | `POST https://openrouter.ai/api/v1/audio/speech` (default `qwen/qwen-audio-3.0-tts-flash`, raw PCM -> MP3) | `Authorization: Bearer <key>` |
| **ElevenLabs** | `POST https://api.elevenlabs.io/v1/speech-to-text` (`scribe_v3`, `keyterms`) | `POST https://api.elevenlabs.io/v1/text-to-speech/{voice}/stream/with-timestamps?output_format=mp3_44100_64` (`eleven_multilingual_v2`, default voice `JBFqnCBsd6RMkjVDRZzb`) | `xi-api-key: <key>` |

Cloud TTS splits text into `<= 1,000`-character spans, pipelines with concurrency `2`, enforces a `30 s` per-body stall timeout, and enforces a global synthesis byte limit.

### 2.6 Dual-Stage Voice Cleanup Post-Processing

1. **Stage 1 — Local ONNX Cleanup Tagger (low-latency deterministic cleanup):**
   - Bundle: `HexCleanupTagger-3-onnx.zip` (`26,975,342 B`, SHA-256 `e8e468e3e36b45a0c62f6aab136a49ecb0de451e43690f02bffe5303140c42ce`, MIT code / ModernBERT-base Apache-2.0 weights), containing `cleanup_tagger_v3.int8.onnx`, `tokenizer.json`, and schema-v3 `runtime.json`. Extract with zip-bomb caps (`16` entries, `64 MiB` model, `16 MiB` tokenizer, `1 MiB` runtime JSON).
   - Execution: Dedicated worker thread/process with `256`-token sliding window and `16`-atom overlap. Center-most window wins each atom's logits.
   - Five output heads: 15-label action CRF (`KEEP`, `B/I_OPENER`, `S/B/I/E_FILLER`, `S/B/I/E_RESTART`, `B/I_REPARANDUM`, `B/I_CUE`), 64-dim left/right punctuation pair projection (`[9][131]` f32 bilinear readout), 4-label case head, and 11-label span head (`NUMBER`, `EMAIL`, `URL`, `CODE`, `UNIT`) paired with Inverse Text Normalization (`itn`).
   - Safety: Honor ASR prefixes (`<asr:qwen3>`, `<asr:parakeet>`, `<asr:apple>`), protect user dictionary terms verbatim, validate all output head tensors are finite with exact dimensions, and enforce strict latency budgets (`350 ms` base + `250 ms`/extra window, capped at `1,000 ms`; `1,000 ms` cold-load budget; `10 s` stalled-worker kill). On miss or error, return original transcript unchanged.
2. **Stage 2 — Optional LLM Cleanup Pass:**
   - Runs configured text-generation model inside an **empty temporary directory** (`ferro-voice-cleanup-*`) so the model cannot inspect any repository checkout.
   - Supplies system instructions (default or user custom), raw transcript, existing composer draft, and `correction_word`; applies `apply_speech_aliases()` to non-empty output.

### 2.7 Permissions & Graceful Degradation

- **macOS:** Check `AVCaptureDevice.authorizationStatus(for: .audio)` and request microphone consent only when user clicks record (never at app launch). `SpeechTranscriber` requires no separate mic TCC prompt because audio arrives as PCM.
- **Linux:** PipeWire / PulseAudio (fallback ALSA) capture; surface actionable inline status if no input device or daemon is present.
- **Windows:** WASAPI capture; detect Windows privacy setting denial (`E_ACCESSDENIED`) and deep-link to `ms-settings:privacy-microphone`.
- **Degradation ladder:** Apple Speech (macOS 26+) / Local `transcribe-cpp` -> Configured Cloud STT (if consented & key present) -> Disabled voice button with inline missing-capability cue (never a dead button or silent error).

---

## 3. `@ferro/remote-transport@1` SPI

Replaces `t3code`'s `packages/ssh`, `packages/tailscale`, `apps/desktop/src/ssh/`, `apps/desktop/src/backend/tailscaleEndpointProvider.ts`, and `apps/server/src/environment/RemoteOpenTargets.ts`.

### 3.1 Contract Definition (`contracts/remote_transport.ferro`)

```ferro
namespace contracts.remote_transport;

pub fn remote_transport_contract_id() -> str { "@ferro/remote-transport@1" }

pub struct SshTarget {
    pub alias: str,
    pub hostname: str,
    pub username: Option<str>,
    pub port: Option<u16>,
}

pub struct DiscoveredSshHost {
    pub target: SshTarget,
    pub source: SshHostSource, // SshConfig | KnownHosts
}

@derive(Copy, Eq)
pub enum SshHostSource { SshConfig, KnownHosts }

pub struct RemoteBootstrapResult {
    pub target: SshTarget,
    pub http_base_url: str,    // http://127.0.0.1:<local_port>/
    pub ws_base_url: str,      // ws://127.0.0.1:<local_port>/
    pub local_port: u16,
    pub remote_port: u16,
    pub remote_server_kind: RemoteServerKind, // Managed | External
    pub pairing_token: Option<str>,
    pub tunnel_claim: Option<str>,
}

@derive(Copy, Eq)
pub enum RemoteServerKind { Managed, External }

pub struct TailscaleStatus {
    pub running: Option<bool>,
    pub stopped: bool,
    pub magic_dns_name: Option<str>,
    pub tailnet_ipv4: Vec<str>,
    pub https_serve_enabled: Option<bool>,
}

pub struct TailscaleServeRoute {
    pub serve_port: u16,
    pub mount: Option<str>,
    pub host: Option<str>,
    pub ambiguous: Option<str>,
    pub owner: Option<str>,
}

pub trait SshTransport {
    fn discover_hosts(self, home_dir: Option<str>) -> Result<Vec<DiscoveredSshHost>, RemoteError>;
    fn resolve_target(self, alias: str) -> Result<SshTarget, RemoteError>;
    fn ensure_environment(mut self, target: SshTarget, issue_pairing: bool, claim_tunnel: bool) -> Result<RemoteBootstrapResult, RemoteError>;
    fn finish_tunnel_claim(mut self, claim: str, retain: bool);
    fn mark_tunnels_unverified(mut self);
    fn disconnect(mut self, target: SshTarget) -> Result<bool, RemoteError>;
    fn close_all_tunnels(mut self);
}

pub trait TailscaleTransport {
    fn read_status(self) -> Result<TailscaleStatus, RemoteError>;
    fn read_exit_node(self) -> Result<Option<TailscaleExitNode>, RemoteError>;
    fn read_ssh_enabled(self) -> Result<bool, RemoteError>;
    fn read_serve_routes(self, target_host: str, target_port: u16) -> Result<Vec<TailscaleServeRoute>, RemoteError>;
    fn ensure_serve(mut self, local_host: str, local_port: u16, serve_port: u16) -> Result<bool, RemoteError>;
    fn disable_owned_serve(mut self, serve_port: u16, target_host: str, target_port: u16) -> Result<bool, RemoteError>;
    fn probe_https_endpoint(self, base_url: str, expected_env_id: str) -> TailscaleProbeResult;
}

@derive(Copy, Eq)
pub enum TailscaleProbeResult { Matched, OtherHttps, Unreachable }
```

### 3.2 SSH Discovery, Execution & Host-Key Trust Store

- **Config discovery (`~/.ssh/config` + `known_hosts`):** Pure-Ferro parser mirroring OpenSSH `readconf` / `argv_split()`: handles `Host`, `Match`, `HostName`, `Port`, recursive `Include` globs sorted by UTF-8 bytes, `%h` expansion, `ELOOP` symlink loops, and cycle-safe `visited` sets. Parses `known_hosts` (`[host]:port`, comma-separated hosts, `@cert-authority`; skips hashed `|...` and `@revoked`). Deduplicates `known_hosts` entries against `ssh-config` aliases.
- **Direct spawn policy:** Always invoke `ssh` / `ssh.exe` directly via `exec` (never `cmd.exe` or `/bin/sh -c`). Mandatory flags: `-o BatchMode=<yes|no>`, `-o ConnectTimeout=10`, `-o RemoteCommand=none`, `-o RequestTTY=no`, `-o ServerAliveInterval=15`, `-o ServerAliveCountMax=3`, optional `-p <port>`, and `--` before `hostSpec`. Default command timeout: `60 s`. Redact `access_token`, `bearerToken`, `credential`, `pairingToken`, and `token` JSON values from error outputs; cap error logs at `4,000` chars.
- **Host-key verification (fail-closed):** Never set `StrictHostKeyChecking=no`, never use `UserKnownHostsFile=/dev/null`, and never answer host-key prompts programmatically. Trust relies strictly on the user's OS `~/.ssh/known_hosts` store. When OpenSSH reports `Host key verification failed` or `REMOTE HOST IDENTIFICATION HAS CHANGED`, emit a typed `RemoteError::HostKeyVerificationFailed` carrying exact terminal remediation instructions (`ssh-keygen -R` + `ssh ...`) so the user verifies the fingerprint out-of-band.
- **Authentication & `SSH_ASKPASS`:** Never spawn native OS dialogs. Materialize a private askpass helper (`0o700` script on POSIX, dedicated helper on Win32-OpenSSH) reading solely from `FERRO_SSH_AUTH_SECRET` with `SSH_ASKPASS_REQUIRE=force`. Route interactive prompts through the host UI (`3 min` timeout, max `2` attempts). Distinguish `is_ssh_agent_signing_failure` from password auth failures so broken SSH agents do not trigger futile password prompts.

### 3.3 Remote Daemon Bootstrap, Port Forwarding & Reconnect

- **Atomic runtime provisioning:**
  - Release mode checks for a matching system `ferro-studio --version`; otherwise downloads the portable release archive (`ferro-studio-<ver>-{darwin-arm64,linux-arm64,linux-x64}.tar.gz`) via `curl`/`wget` into `~/.ferro-studio/runtime/versions/<ver>`, verifies `SHA256SUMS`, extracts, smoke-tests `--version`, writes `.install-complete`, and atomically swaps under a `flock` (fallback Perl `LOCK_EX`) + PID-break lockfile (`360 s` lock wait, `240 s` download timeout, `30 s` checksum timeout).
  - Dev mode invokes the remote binary path directly after probing standard bin directories.
- **Ownership & port selection:** Track remote managed servers by persistent 32-hex `launcher_id` and verified `(pid, ruid == uid, euid == uid)` via `ps` or `/proc/<pid>/status` (`Tgid == pid`). Scan remote ports starting at `3773` (window `200`), checking both bindability and loopback connectability (macOS allows binding while another process listens on `*:port`).
- **Port forwarding:**
  - Reserve a local loopback port, preferring the host's previously assigned local port so stored loopback URLs stay valid across reconnects.
  - Direct tunnel: `ssh -o ExitOnForwardFailure=yes -o ControlMaster=no -o ControlPath=none -o ControlPersist=no -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -n -N -L <local>:<remote_host>:<remote_port> -- <hostSpec>`.
  - `ControlMaster` reuse (preserves 2FA/Duo sessions): probe `ssh -G` for `ControlPath`, verify with `-F none -o ControlPath=... -o ProxyCommand=false -O check`, forward with `-T -L 127.0.0.1:<local>:<remote> -- <hostSpec> "sh -c 'exec cat >/dev/null'"`, and cancel via `-O cancel -L ...` on scope close.
- **Sleep/resume & reconnect:** Subscribe to host power `resume` events -> call `mark_tunnels_unverified()`. On subsequent `ensure_environment`, probe open forwards (`5,000 ms` timeout). Keep slow forwards that are still listening when *not* marked unverified; tear down and replace stale/unverified forwards **without** stopping the remote managed server.
- **Remote repo & file discovery:** `@ferro/remote-transport@1` performs **zero** ad-hoc SSH `git`/`ls`/`find` commands. Once the loopback HTTP/WS tunnel is ready, all filesystem browsing, worktree operations, git diffs, and PTY sessions flow exclusively over the authenticated remote Studio daemon RPC API.

### 3.4 Tailscale Connectivity & Serve Management

- **CLI wrapper:** Invoke `tailscale` / `tailscale.exe` directly (`3.5 s` status timeout, `10 s` serve timeout, `500 ms` `SIGTERM -> SIGKILL` grace).
- **Log sanitization:** Map stderr strictly to bounded diagnostic literals (`no-existing-handler`, `not-logged-in`, `not-running`, `permission-denied`, `unsupported-target`, `unknown`) so `tskey-…` auth keys and node names never appear in logs.
- **Capabilities parsed:** `BackendState == "Running"`, `stopped`, normalized `MagicDNS` name, CGNAT IPv4 (`100.64.0.0/10`), `CapMap.https` (`https_serve_enabled`), active exit node (`ExitNodeStatus.Online` + DNS label), and `RunSSH && WantRunning !== false` (`tailscale debug prefs`).
- **Safe `tailscale serve` lifecycle (`manage_tailscale_serve`):**
  - Abort with typed error when `https_serve_enabled == false` (CLI otherwise exits `0` or hangs printing notice).
  - Parse `tailscale serve status --json` across `Web`, `TCP`, `Services`, `Foreground`, and `AllowFunnel` (handling `::ffff:7f00:1` mapped IPv6 and Go `url.Parse` quirks).
  - Claim root route on `serve_port` **only** when empty or held by dead routes (never overwrite another live server or Funnel port).
  - Run a `30 s` background repair loop re-claiming empty/dead routes.
  - On shutdown, remove **only** the root route proven to forward to `(target_host, target_port)` under the current MagicDNS name (`750 ms` cleanup cap on macOS).
  - Probe endpoint health via `GET /.well-known/ferro-studio/environment` over HTTPS and assert matching `environment_id`.
- **Direct endpoint & remote-open target discovery:** Detect `tailscale\d+|ipv[46]` interfaces and `fd7a:115c:a1e0:` IPv6 ULAs; distinguish `tailscale-ip` vs unclaimed `vpn-ip`. Discover SSH targets via Tailscale MagicDNS + sshd/Tailscale SSH check and mDNS (`scutil --get LocalHostName` on macOS) skipping VPN tunnel interfaces; batch TCP port-22 probes in groups of `4` to respect sshd `MaxStartups`. Cache with `60 s` stale-while-revalidate.

### 3.5 Security Boundaries

- Tunnel binds strictly to `127.0.0.1` (never `0.0.0.0`).
- Reject empty, control-char, or leading-`-` SSH host aliases/usernames before constructing `ssh` argv.
- All remote shell bootstrap scripts pass paths and values via single-quoted literals or `argv`, never unescaped interpolation.
- Tailscale Serve refuses to proxy to non-loopback targets if the local Tailscale installation lacks `SO_MARK` / remote proxy support (`unsupported-target`).
- Unpaired or revoked tunnel claims close their forward immediately via `finish_tunnel_claim(claim, false)` while retaining the preferred local port.

---

## 4. Remaining `native/*` Modules: Ferro FFI & Replacement Specs

*(Covers the 5 modules outside `native/libghostty-vt` and `native/apple-speech`.)*

### 4.1 `native/browser-secret` -> Real `@ferro/secret-store@1` Backend

| Attribute | Baseline (`t3code`) | Ferro AI Studio Plan |
| :--- | :--- | :--- |
| **Language / Deps** | C11 + `libsecret-1` (GLib/GIO/D-Bus), 60 LOC | **Linux:** Direct `org.freedesktop.secrets` D-Bus binding or thin `ferro-browser-secret` C11 helper linked against `libsecret-1`. **macOS:** In-process `Security.framework` FFI (`SecItemCopyMatching`). **Windows:** In-process `CryptUnprotectData` (DPAPI) FFI — eliminates PowerShell spawn! |
| **Build System** | `build-browser-secret.mjs` (`cc -std=c11 -O2 -Wall -Wextra -Werror` + `pkg-config`, ELF64 machine check) | Registered under `providers/<os>/secret_store/` in `plugger.lock` (or packaged helper binary on Linux if avoiding `libsecret-1` runtime dep on core). |
| **Exported API / ABI** | `t3-browser-secret <application>` -> raw secret bytes on stdout (no newline). Exit codes: `0` ok, `2` missing, `3` locked/denied/cancelled, `4` read failed, `64` usage. | Wired into existing `@ferro/secret-store@1` (`put_secret`, `get_secret`, `delete_secret`, `redact_summary`) plus Chromium import lookup (`chrome_libsecret_os_crypt_password_v2` with `SECRET_SCHEMA_DONT_MATCH_NAME` to match legacy `libgnome-keyring` items). |
| **OS Permissions** | Desktop Secret Service / GNOME Keyring / KWallet unlock prompt. D-Bus `AccessDenied`/`PermissionDenied` -> locked/denied. | In-process macOS Keychain access attributes TCC/Keychain consent directly to **Ferro AI Studio**; Linux keeps native desktop unlock dialog. |
| **Failure Modes** | Missing `libsecret-1-dev` at build; absent/locked keyring; user cancelling unlock (returns locked item — must check `secret_item_get_locked`). | Typed `SecretStoreError` variants (`ItemMissing`, `LockedOrDenied`, `Unavailable`, `ReadFailed`). Linux missing keyring still allows Chromium v10 fallback (`"peanuts"` / `""` PBKDF2); explicit denial/lock **must not** bypass consent error. |

### 4.2 `native/hyprland-snap-shot` -> `@ferro/window-capture@1` (Hyprland Provider)

> **Reuse / Alignment Note (`ferro-capture`):** Ferro AI Studio should **reuse `ferro-capture` (`v0.2.0`)** as its primary cross-platform capture engine (OCR, PII redaction, vault storage, annotation). Only the compositor-specific active-window capture, window-identity verification, and layer-shell feedback below are needed as an optional Hyprland backend plugin behind `@ferro/window-capture@1`.

| Attribute | Baseline (`t3code`) | Ferro AI Studio Plan |
| :--- | :--- | :--- |
| **Language / Deps** | Rust 2024 (`wayland-client`, `wayland-scanner`, `wayland-protocols`, `wayland-protocols-wlr`, `smithay-client-toolkit`, `png`, `serde`, `serde_json`, `rustix`, `bitflags`) | **Keep as standalone Rust Wayland sidecar** (`ferro-hyprland-snap-shot`) invoked by `providers/linux/window_capture/`. Do not rewrite Wayland XML scanners in pure Ferro. |
| **Build System** | Cargo release (`codegen-units=1`, `lto="thin"`, `panic="abort"`, `strip=true`) | Built in thin-caller release workflow for `linux-x86_64` / `linux-aarch64`; bundled and installed to `<dataHome>/ferro-studio/hyprland-capture/` with byte-equality auto-update and symlink rejection. |
| **Exported CLI / ABI** | JSON stdout, stderr error, exit `1`: `check` -> `{"feedbackAvailable": bool}`; `capture <dir>` -> `<dir>/capture.png` (`0o600`, max `32 MiB`, deflate L2->L6, max raw `128 MiB` / `16384×16384`) + `{"window": ...}`; `activate <pid> <title>` (`3 s` event-driven wait via `.socket2.sock`); `feedback <dir> <options>` (`zwlr_layer_shell_v1` + `wp_presentation`). | Wrap identically behind `@ferro/window-capture@1` (`check`, `capture_active_window`, `activate_destination`, `run_feedback`). Optional direct IPC bridge to `ferro-capture` for post-capture OCR/annotation. |
| **OS Permissions & Guards** | Rejects Flatpak/Snap (`FLATPAK_ID`/`SNAP`); validates `XDG_CURRENT_DESKTOP` contains `hyprland` and `HYPRLAND_INSTANCE_SIGNATURE` charset; fails closed if locked (`j/locked`); `15 s` screen-sharing consent timeout. | Preserve every guard unchanged; never capture through a lock screen. |
| **Failure Modes** | Old Hyprland lacking `hyprland-toplevel-mapping-v1` v1 or `hyprland-toplevel-export-v1` v2; unsupported `wl_shm` pixel format; consent timeout; window changed mid-capture (metadata dropped unless only leading Braille spinner ticked); ambiguous `(pid, title)` on activate; PNG `> 32 MiB`. | Surface typed `WindowCaptureError` variants (`UnsupportedCompositor`, `SessionLocked`, `ConsentTimedOut`, `AmbiguousWindow`, `BufferTooLarge`) with inline setup instructions in UI. |

### 4.3 `native/kde-snap-shot` -> `@ferro/window-capture@1` (KDE KWin Provider)

> **Reuse / Alignment Note (`ferro-capture`):** Reuse `ferro-capture` (`v0.2.0`) for post-capture processing, OCR, PII redaction, and vault storage. Keep this standalone binary strictly because **KDE KWin authorizes `org.kde.KWin.ScreenShot2` by matching the installed desktop entry's `Exec=` executable path** — an in-process binary or AppImage mount cannot satisfy KWin's restricted-interface check.

| Attribute | Baseline (`t3code`) | Ferro AI Studio Plan |
| :--- | :--- | :--- |
| **Language / Deps** | Rust 2024 (`zbus` `5.19` blocking API, `async-channel`, `png`, `serde`, `serde_json`) + embedded KWin JS (`activate.js`) & QML (`feedback.qml`, `feedbackGeometry.js`) | **Keep as dedicated installed Rust executable** (`ferro-kde-snap-shot`) paired with `ai.ferro.Studio.KdeCapture.desktop` (`X-KDE-DBUS-Restricted-Interfaces=org.kde.KWin.ScreenShot2`, marker `X-FerroStudio-Capture-Helper=true`). |
| **Build System** | Cargo release (same lean profile as Hyprland helper) | Built in Linux release CI; installer stages binary + desktop entry atomically (rejecting symlinks and foreign desktop entries) and refreshes KService cache via `kbuildsycoca6 --noincremental` (directly + `systemd-run --user` for AppImage/container parity). |
| **Exported CLI / ABI** | `check` (expects `InvalidWindow` probe on `CaptureWindow` to confirm authorization; introspects `loadDeclarativeScript`); `capture <dir>` (temp KWin JS script calling sender-verified `/com/t3tools/KdeCapture`, raw pixels over `UnixStream` FD in Qt formats `4,5,6,17,18`, PNG deflate L2->L6, max `32 MiB`); `feedback <dir> <options>` (checks `kreadconfig6` `AnimationDurationFactor` & `org.freedesktop.ScreenSaver.GetActive`, sender-verified bridge, `12 s` timeout); `activate <dir> <pid> <title>` (`4 s` `QTimer`). | Re-namespace D-Bus object/interface paths to `/ai/ferro/StudioKdeCapture` and `ai.ferro.StudioKdeCapture`. Always unload temporary KWin scripts and unlink temp `.js`/`.qml` files in cleanup paths even on error. |
| **OS Permissions & Guards** | KWin restricted D-Bus interface authorization via desktop entry; sender unique-name verification on every callback; refuses capture when screen locked; max `64 KiB` metadata callback payload. | Preserve all sender checks, size bounds, and lock-screen guards verbatim. |
| **Failure Modes** | `NoAuthorized` (stale `kbuildsycoca6` cache or missing desktop entry); Plasma lacking `loadDeclarativeScript`; unsupported pixel format; screen locked; ambiguous `(pid, caption)`. | Map to typed `WindowCaptureError::AuthorizationRequired` with single-click "Reinstall KDE Helper" action in capture setup UI. |

### 4.4 `native/mac-modifier-pair` -> `@ferro/hotkey-chord@1` (macOS Provider)

| Attribute | Baseline (`t3code`) | Ferro AI Studio Plan |
| :--- | :--- | :--- |
| **Language / Deps** | C11 + `ApplicationServices`, `CoreFoundation`, `CoreGraphics`, `libdispatch` (`285 LOC`) | Port `ModifierPairState` (`~35 LOC`) to **pure Ferro** (`src/core/hotkey_chord.ferro`). Wrap `CGEventTap` + `dispatch_source` polling via `providers/macos/hotkey_chord/` FFI (or keep `ferro-mac-modifier-pair` helper process for run-loop isolation in headless daemon mode). |
| **Build System** | `build-mac-modifier-pair.ts` (`xcrun clang -std=c11 -O2 -Wall -Wextra -Werror -mmacosx-version-min=11.0`, `arm64`/`x64`/`universal`) | Built inside macOS target only (`G003`). Dev builds without Xcode CLT degrade gracefully to polling / disabled chord hotkey. |
| **Exported API / ABI** | `t3-mac-modifier-pair <left-mask-u64> <right-mask-u64>` (exit `64` bad args); line-buffered stdout emits `ready\n`, then `trigger\n` when both modifiers pressed with **zero typing since press start** (`shift`: `0x2/0x4`, `control`: `0x1/0x2000`, `alt`: `0x20/0x40`, `meta`: `0x8/0x10`). | Trait `@ferro/hotkey-chord@1`: `start(left_mask: u64, right_mask: u64) -> Result<u64, HotkeyError>`, `poll_trigger(handle: u64) -> bool`, `stop(handle: u64)`. Linux/Windows providers map to Wayland/X11/Win32 keyboard hooks or return `Unsupported` cleanly. |
| **OS Permissions** | Preflights `CGPreflightListenEventAccess() || AXIsProcessTrusted()` **without prompting** — never pops an unexpected macOS permission dialog. | Preserve silent preflight; when denied, automatically drop to `20 ms` `CGEventSourceFlagsState` polling and retry tap install every `250` ticks (`5 s`). |
| **Failure Modes** | Event tap disabled (`kCGEventTapDisabledByTimeout` / `ByUserInput`); parent exit race before `DISPATCH_PROC_EXIT` registration; `SIGPIPE`/EOF on stdout. | Re-enable tap or fall back to polling; explicitly verify `getppid() != parent_pid` in registration handler; exit `0` on EOF/`SIGPIPE`. |

### 4.5 `native/resource-monitor` -> `@ferro/resource-monitor@1`

| Attribute | Baseline (`t3code`) | Ferro AI Studio Plan |
| :--- | :--- | :--- |
| **Language / Deps** | Rust 2024 (`sysinfo` `0.39.3`, `serde`, `serde_json`), macOS `process_identities.c` (`42 LOC`, `libproc.h`/`sys/sysctl.h`), Windows `windows` `0.62.2` (`ToolHelp`, `Threading`, `Foundation`) | **Phase A (Launch):** Keep `ferro-resource-monitor[.exe]` Rust sidecar speaking exact NDJSON v3 protocol for immediate cross-OS parity and crash isolation. **Phase B (Native FFI Optimization):** Optionally move Linux `/proc/<pid>/stat`, macOS `sysctl`/`proc_pid_rusage`, and Win32 Toolhelp32 collectors directly into `providers/<os>/resource_monitor/`. |
| **Build System** | Cargo release (`codegen-units=1`, `lto="thin"`, `panic="abort"`, `strip=true`) + `cc` build script on macOS | Built in release CI for `macos-arm64`, `linux-x86_64`, `linux-aarch64`, `windows-x86_64`. Reject Linux `musl`. Env override `FERRO_RESOURCE_MONITOR_PATH` for development. |
| **Exported Protocol / ABI** | NDJSON stdio, `PROTOCOL_VERSION = 3`: `hello` (capabilities), commands (`configure`, `setExternalProcesses`, `setSampleInterval` `[250..60000]` or `0` on-demand, `setStreaming`, `sampleNow`, `processTable` with macOS `identities`/`footprints`, `readHistory`, `memoryPressure`, `shutdown`), events (`snapshot`, `processTable`, `historyChunk` 32/chunk, `memoryPressure` `1/2/4`, `error`). | Mirror exact schema in pure-Ferro `contracts/resource_monitor.ferro` with `NativeHistoryRing` (`1 h` / `3,600` snapshots / `20,000` entries / `16 MiB` server mirror, `64 MiB` sidecar cap) and sequence-gap reseeding. |
| **Platform Optimizations** | **Linux:** Direct `/proc/<pid>/stat` read (~3× less CPU than `sysinfo`); two-stage refresh preserves CPU baselines. **macOS:** Atomic `sysctl(CTL_KERN, KERN_PROC, KERN_PROC_ALL)` (3 `ENOMEM` retries) + `proc_pid_rusage(RUSAGE_INFO_V2).ri_phys_footprint` (includes compressed memory, excludes clean shared pages); `sysctlbyname("kern.memorystatus_vm_pressure_level")` syscall (no fork under OOM pressure). **Windows:** `CreateToolhelp32Snapshot` instead of `sysinfo` full scan (avoids `PROCESS_VM_READ`, which anti-cheat software flags); opens only candidate descendants with `PROCESS_QUERY_LIMITED_INFORMATION` for `GetProcessTimes`. | Preserve every single platform optimization and PID-reuse check (`start_time_ms` 1 s precision on external roots, descendants `child >= parent`, and boot-epoch offset compensation). |
| **Host Power Adaptation** | `0 ms` (on-demand) when 0 subscribers; `1,000 ms` active; `5,000 ms` on battery; `15,000 ms` suspended/locked/low-power/thermal-serious-or-critical. | Preserve exact adaptive intervals inside `ResourceTelemetryService`. |
| **Failure Modes** | Non-executable binary or directory path; protocol version mismatch (non-recoverable); `inaccessible_process_count` on sandboxed/foreign-UID PIDs; crash loop. | Exponential restart backoff `500 ms -> 10 s`, max `5` failures per `60 s` window, handshake timeout `5 s`, request timeouts `1 s` (`memoryPressure`) / `5 s` (`sampleNow`/`processTable`) / `15 s` (`readHistory`). Fall back to `/bin/ps` or PowerShell for terminal subprocess detection when unavailable. |

---

## 5. Strict FFI Safety, ABI Containment & Governance Rules

All code under `providers/**/*.ferro` and every native host / sidecar boundary **must** enforce `ferro-rulebook-hub/rules/stacks/provider-ffi-safety.md` and `ferro-architect` governance gates:

1. **OS Symbol Isolation (`G003`):** Never reference another OS's symbols (`objc_msgSend`, `objc_getClass`, `webkit_web_view_new`, `gtk_window_*`, `CreateWindowExA`, `CreateCoreWebView2EnvironmentWithOptions`, `CreatePseudoConsole`, `forkpty`, `libsecret`, `dom_*`) outside the owning `providers/<os>/` directory.
2. **Zero `extern fn` in Core (`G002`):** No `extern fn` declarations outside `providers/` or audited host libraries.
3. **Opaque Handles & Generation Counters:** Expose native resources to pure Ferro strictly as `(slot: u64, generation: u64)` handles stored in a provider-local `SlotMap`. Validate both slot bounds and generation equality on every call so stale/double-freed handles fail cleanly with `Err(InvalidHandle)` instead of dereferencing dangling pointers.
4. **Pointer & String Safety:** Null-check every returned `Ptr` before dereferencing or converting with `Ptr.to_str`. Pass explicit NUL-terminated UTF-8 buffers (`s.as_cstr()`) and reject embedded `\0` bytes in paths, shell args, and hostnames. Copy borrowed audio/pixel/text buffers into Ferro-owned `Bytes`/`Vec<u8>` before returning across the boundary.
5. **Deterministic Cleanup (All Exit Paths):** Every allocated handle, fd, socket, Wayland pool, temp script, `CGEventTap`, or C buffer must be freed/closed on both success and error exit paths (no early-return leaks).
6. **Crash & Panic Containment:**
   - Native inference libraries (`audio.cpp`, `transcribe-cpp`, ONNX Runtime) **always** execute in isolated worker processes/threads; aborting active inference kills the worker via `SIGKILL` rather than calling native teardown routines that can segfault.
   - Sidecar protocols validate `schema_version` / `PROTOCOL_VERSION` strictly on handshake and reject oversized frames (`MAX_PNG_BYTES = 32 MiB`, `MAX_RAW_PIXELS = 128 MiB`, `MAX_METADATA = 64 KiB`, `MAX_OUTPUT_QUEUE = 8 MiB`).
7. **Bounds & Overflow Safety:** Compute `stride * height`, `width * 4`, and audio `frames * channels * sizeof(f32)` with checked multiplication before allocating buffers. Validate pixel formats, audio sample finiteness (`[-1.0, 1.0]`), and PNG dimensions (`[1, 16384]`).
8. **Permission Preflight Discipline:** Never trigger surprise OS permission prompts on startup. Preflight `CGPreflightListenEventAccess` / `AXIsProcessTrusted`, microphone status, and KDE `CaptureWindow(fake)` authorization silently; request consent only on explicit user action or setup wizard step.
9. **macOS GUI Bootstrap Order:** Whenever a native provider opens AppKit/SwiftUI/WKWebView surfaces, initialize `NSApplication.sharedApplication`, call `setActivationPolicy:(0)`, and call `finishLaunching` **before** creating windows or webviews, then `center` + `orderFrontRegardless` + `activate`.
10. **Lockfile Integrity Gate (`G004`):** Because `ferro`'s compiler (`selfhost_plugger.blood`) currently validates `schema_version`, target presence, source existence, and `link_flags` characters *without* checking `sha256`, every build and CI pipeline **must** run `ferro-architect governance --json` and `ferro-architect verify --json` to enforce FIPS 180-4 SHA-256 digest matching on `plugger.lock` and allowlisted `link_flags` (`[A-Za-z0-9_.,/+:-]+`).
11. **Deterministic Headless CI Mocking:** Every contract defined in this PRD ships a pure-Ferro in-memory/mock provider (`MockTerminalPty`, `MockTerminalEmulator` wrapping `pkg.terminal`, `MockAudioSpeech`, `MockRemoteTransport`, `MockResourceMonitor`, `MockWindowCapture`, `MockHotkeyChord`) so full unit, integration, and TCK suites run on headless Linux/macOS/Windows CI without GPUs, microphones, Wayland compositors, SSH servers, or OS keychains.

---

## 6. Numbered Requirements & Acceptance Criteria

### Terminal & PTY (`NAT-001` – `NAT-016`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `NAT-001` | `@ferro/terminal@1` exposes `TerminalPtyProvider` and `TerminalEmulator` traits with zero `extern fn` in core. | `ferro-architect governance --json` passes `G001`–`G003` with `0` violations. |
| `NAT-002` | POSIX PTY spawning uses `openpty`/`forkpty` (or `posix_spawn`+`TIOCSCTTY`) with `O_NONBLOCK`, `FD_CLOEXEC`, and clamped `WinSize`. | Unit & integration tests spawn interactive shell on macOS/Linux, verify non-blocking read/write, and verify `WinSize` clamps `[1..65535]`. |
| `NAT-003` | Windows ConPTY provider sets `TERM=xterm-256color`, waits for valid PID, and rewrites initial `CSI 2 J` to `CSI 22 J`. | ConPTY test feeds leading `CSI 2 J` + history and asserts rewritten `CSI 22 J` preserves scrollback; stops rewriting after alt-screen enter `47/1047/1049`. |
| `NAT-004` | Inherited terminal environment strips the exact blocklist (`PORT`, `ELECTRON_RENDERER_PORT`, `ELECTRON_RUN_AS_NODE`, `TMUX*`, `STY`, `WINDOW`, `ZELLIJ*`) plus `env_unset`. | Spawn test sets all blocklisted vars + custom `FOO=bar`; asserts blocklisted keys are absent and `FOO=bar` is preserved. |
| `NAT-005` | Native builds link `libghostty-vt` `1.0.2` (SHA `573c4a21e02311ae87844af26b6a7a179f82858e`) with `snapshot`, `search`, and `color` enabled and verify ABI version at load. | Startup test asserts version check succeeds for matching `1.0.x` and returns `AbiMismatch` on incompatible major version. |
| `NAT-006` | `wasm32` web build compiles `ghostty-vt.wasm` once and instantiates one `WebAssembly.Instance` per terminal with `table.grow(1); table.set(...)` trampoline. | Browser test opens 3 terminals, closes 2, asserts independent linear memories and zero WebKit `call_indirect` traps. |
| `NAT-007` | Scrollback defaults to `10,000,000` bytes and cursor blink defaults to `true` (reapplied after `RIS`, overridden by explicit `DECSCUSR`/DEC `12`). | Emulator TCK asserts `RIS` restores blink default and `CSI ? 12 l` overrides it. |
| `NAT-008` | Synchronized output (DEC `2026`) defers rendering up to `500 ms` and splits writes at boundaries that could reopen DEC `2026`. | Test writes `CSI ? 2026 h`, asserts render defers, writes `CSI ? 2026 l` followed by reopening frame, asserts intermediate flush fires. |
| `NAT-009` | `reset_and_replay` detaches `write_pty` during replay and reattaches in all exit paths. | Replay test feeds `CSI 6 n` and `DA1` queries during history replay and asserts `0` bytes emitted to live PTY. |
| `NAT-010` | Keyboard, paste, mouse, and focus encoders match Kitty protocol + legacy xterm compatibility (`LEGACY_CTRL_CSI_U`, modified F3, CRLF->LF paste, DEC `2004`, `1004`, `1016`). | Encoder TCK verifies every chord in `LEGACY_CTRL_CSI_U`, modified F3 under mode `66`, CRLF paste normalization, and pixel mouse coordinates. |
| `NAT-011` | Multi-viewer multiplexing sizes shared PTY to `min(cols) × min(rows)` across attached viewers and regrows when smaller viewer detaches. | Multiplex test attaches `(120×40)` and `(80×24)` viewers -> PTY resizes to `(80×24)`; detaching second viewer resizes back to `(120×40)`. |
| `NAT-012` | Single query-reply owner drops marked replies from non-owner, detached, or overflowed (`behind_streams > 0`) viewers. | Ownership test sends replies from viewer A and B -> only A reaches PTY; when A overflows, B acquires ownership. |
| `NAT-013` | `BoundedTerminalHistory` caps at `5,000` lines / `8 MiB`, tracks VT state and surrogate pairs across trims, persists with `<= 143`-byte filenames, and compacts past `2 × max_bytes`. | Fuzz/unit test appends multi-MB UTF-8 + split surrogates + partial CSI sequences; asserts valid replay boundary and filename length `<= 143`. |
| `NAT-014` | History sanitization strips query/reply sequences (`CSI n/R/c`, `DECRQM`, `XTVERSION >q`, Kitty `?u`, `DECRQSS`, `OSC 10/11/12`, `OSC 4` all-`?`) and appends `INHERITED_INPUT_RESET`. | Sanitizer TCK verifies all query forms stripped, colour setters preserved, executed C0 controls retained, and alt-screen exit emitted only when entered. |
| `NAT-015` | Adaptive output window scales `64 KiB -> 1 MiB` (`64` chunks, `60 ms` queue target), coalesces output over `10 ms`, flushes lifecycle events immediately, and triggers `resync` above `8 MiB`. | Backpressure test simulates slow/fast ACKs and burst > `8 MiB`; verifies window scaling, immediate exit flush, and clean `resync` recovery. |
| `NAT-016` | Hyperlink detector extracts OSC 8, `http(s)://`, `file://`, quoted/spaced/route paths with line/col suffixes across soft-wrapped lines. | Link TCK validates URL, `file://#L12C3`, `[id]/page.tsx:4:9`, spaced paths, and wrapped 2-row logical URLs. |

### Audio & Speech (`NAT-017` – `NAT-028`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `NAT-017` | `@ferro/audio-speech@1` defines `AudioCaptureDevice`, `SpeechRecognizer`, `SpeechSynthesizer`, and `VoiceCleanupPipeline` traits. | All mock and native implementations pass `run_audio_speech_tck`. |
| `NAT-018` | `audio.cpp` binding pins release `t3-2026.12.19-signed` with SHA-256 verification, verifies major ABI `== 0`, copies audio samples before freeing results, and falls back GPU -> CPU. | Binding test rejects mismatched ABI major, verifies zero use-after-free after `result_free`, and verifies CPU fallback when GPU backend fails. |
| `NAT-019` | Local TTS supports all 37 cataloged model configs (plus `espeak-ng` data verification) and word-level forced alignment. | Catalog integrity test asserts valid URL, size, SHA-256, and voice definitions for every entry; aligner mock returns monotonic `{ word, start, end }`. |
| `NAT-020` | Apple Speech helper (`ferro-apple-speech`) gates on macOS 26+ (Darwin `>= 25`), encodes 16 kHz mono WAV, caches locales/prepared state, and invalidates cache on failure. | Unit test on `AppleSpeech` adapter verifies exit codes `0/1/2/3/64`, unaligned buffer copy, prepare semaphore serialization, and failure cache eviction. |
| `NAT-021` | Local STT (`transcribe-cpp`) runs in an isolated child worker, defaults to `min(cores, max(2, floor(cores/2)))` threads, supports 64 catalog models, and kills via `SIGKILL` on abort. | Abort test confirms worker receives `SIGKILL` (never hangs in native `dispose()`) and thread calculation matches formula across 1/2/4/16 cores. |
| `NAT-022` | Silero VAD v6.2 (`1.24 MB`, 512-sample frames, `0.3` threshold, `450 ms` prefill, `60 ms` onset, `450/1650 ms` tail) chunks offline audio (`5–40 s`) and falls back to raw audio on VAD failure. | Chunking test verifies pause-midpoint split, recursive bisect on `OutputTruncated`, and full raw replay when VAD fails mid-stream. |
| `NAT-023` | Cloud STT/TTS supports OpenAI, xAI, OpenRouter (ZDR), and ElevenLabs with keys fetched fresh from `@ferro/secret-store@1`, `redirect: error`, and zero tracer propagation. | HTTP fake tests assert exact auth headers (`Bearer` vs `xi-api-key`), ZDR payload flag, redirect rejection, and 1,000-char TTS span chunking. |
| `NAT-024` | Input PCM validation accepts finite 16 kHz mono `float32` in `[-1.0, 1.0]`, even-length `pcm16`, and `m4a`; rejects `NaN`, `±Inf`, out-of-range, and empty buffers. | Negative tests assert typed `InvalidAudio` error for each malformed input shape. |
| `NAT-025` | Local ONNX cleanup tagger (`HexCleanupTagger-3-onnx.zip`) verifies exact byte size + SHA-256, caps zip extraction (`16` entries, `64 MiB` model), validates 5 finite output heads, and enforces `350 + 250*(w-1) <= 1,000 ms` deadline. | Cleanup test rejects bad SHA/zip-bomb/non-finite head, respects protected terms, applies ASR prefix, and returns original text on timeout. |
| `NAT-026` | LLM voice cleanup runs in an isolated empty temp directory (`ferro-voice-cleanup-*`) and applies `apply_speech_aliases()` post-cleanup. | Test verifies temp dir contains no repo files and aliases rewrite only non-empty cleaned output. |
| `NAT-027` | Microphone/speech permission checks never prompt at app launch; denied permissions degrade to next available backend or disabled control with inline cue. | Permission matrix test verifies launch triggers `0` OS consent dialogs and UI surfaces actionable denial state. |
| `NAT-028` | Linux `musl` reports local STT unsupported explicitly without attempting to load incompatible glibc binaries. | Platform gate test asserts `is_speech_platform_supported("linux", "x64", "musl") == false`. |

### Remote Transport (`NAT-029` – `NAT-038`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `NAT-029` | `@ferro/remote-transport@1` defines `SshTransport` and `TailscaleTransport` traits with pure-Ferro mocks. | Both mock and live wrappers pass `run_remote_transport_tck`. |
| `NAT-030` | SSH config discovery parses `Host`, `Match`, `HostName`, `Port`, recursive UTF-8-sorted `Include` globs, `%h`, `ELOOP` loops, and deduplicated `known_hosts`. | Parser suite covers quotes, escapes, negated patterns, circular `Include`, `ELOOP`, `[host]:port`, `@cert-authority`, and hashed `|` skipping. |
| `NAT-031` | SSH spawns `ssh`/`ssh.exe` directly (never via shell) with `RemoteCommand=none`, `RequestTTY=no`, `ConnectTimeout=10`, `ServerAliveInterval=15`, `ServerAliveCountMax=3`, and `--` before `hostSpec`. | Fake launcher test inspects exact argv for spaces in paths, leading-`-` host rejection, and redacted error output (`<= 4,000` chars). |
| `NAT-032` | Host-key verification is strictly fail-closed; unknown or changed keys return `HostKeyVerificationFailed` with manual terminal instructions. | Fake SSH stderr tests assert zero attempts to disable `StrictHostKeyChecking` and verify `ssh-keygen -R` guidance on changed key. |
| `NAT-033` | Password prompts use private `0o700` `SSH_ASKPASS` reading only `FERRO_SSH_AUTH_SECRET` with `SSH_ASKPASS_REQUIRE=force`, max `2` attempts, and skip password retry on agent-signing failure. | Auth test confirms no native dialog invoked, max 2 prompts, and immediate error on `sign_and_send_pubkey` agent failure. |
| `NAT-034` | Remote daemon bootstrap verifies `SHA256SUMS`, atomic swap under `flock`/Perl `LOCK_EX` lock, persistent 32-hex `launcher_id`, and PID/UID ownership check. | Bootstrap harness test verifies checksum mismatch abort, lock contention wait, stale PID recovery, and foreign-UID rejection. |
| `NAT-035` | Port forwarding binds strictly to `127.0.0.1` (`ExitOnForwardFailure=yes`), preserves preferred local port across reconnects, and supports live `ControlMaster` reuse with `-O cancel` cleanup. | Tunnel test verifies direct + mux forward argv, loopback-only bind, and `-O cancel` executed on scope teardown. |
| `NAT-036` | Power `resume` marks open tunnels unverified; stale/unverified forwards are replaced without stopping the remote managed server. | Reconnect test simulates resume + failed probe -> old forward closed without remote stop RPC, new forward established. |
| `NAT-037` | Remote file, git, and repository discovery runs exclusively over the tunneled Studio RPC API (zero ad-hoc SSH shell scraping). | Static audit asserts `@ferro/remote-transport@1` contains no `git`, `ls`, or `find` remote discovery calls. |
| `NAT-038` | Tailscale wrapper sanitizes stderr to bounded literals, refuses Serve when `CapMap.https == false`, leaves live foreign Serve routes intact, runs `30 s` repair loop, and removes only owned routes on exit. | Tailscale test suite verifies redacted `tskey-` stderr, foreign-route preservation, dead-route claim, `750 ms` macOS cleanup cap, and `environment_id` probe check. |

### Remaining Native Modules (`NAT-039` – `NAT-048`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `NAT-039` | `@ferro/secret-store@1` uses real macOS `Security.framework`, Linux `libsecret-1` (or D-Bus Secret Service), and Windows `CryptUnprotectData` DPAPI (zero PowerShell spawn). | Platform tests roundtrip put/get/delete, verify zero secrets in `redact_summary()`, and test consent denial propagation. |
| `NAT-040` | Linux browser secret lookup matches `chrome_libsecret_os_crypt_password_v2` with `SECRET_SCHEMA_DONT_MATCH_NAME`, checks `secret_item_get_locked`, and emits raw bytes with no trailing newline. | Helper test validates exit codes `0/2/3/4/64` and confirms explicit lock denial does not silently fall back to `"peanuts"`. |
| `NAT-041` | `@ferro/window-capture@1` aligns with `ferro-capture` (`v0.2.0`) for OCR/PII/vault/annotation while wrapping compositor-native Hyprland and KDE helpers on Linux. | Integration test verifies captured PNG handoff matches `ferro-capture` input schema (`<= 32 MiB`, `0o600`). |
| `NAT-042` | Hyprland capture helper rejects Flatpak/Snap and locked sessions, enforces `toplevel-mapping-v1` + `toplevel-export-v1` v2, caps raw `128 MiB` / PNG `32 MiB` (deflate L2->L6), and drops metadata on window change (allowing Braille spinner ticks). | Cargo test suite passes buffer bounds, pixel format flip/unpremultiply, deflate fallback, and spinner-vs-identity tests. |
| `NAT-043` | KDE capture helper runs as a dedicated installed executable registered with `X-KDE-DBUS-Restricted-Interfaces=org.kde.KWin.ScreenShot2`, verifies KWin D-Bus sender on callbacks, and unloads temp scripts unconditionally. | Cargo + D-Bus fixture tests prove non-KWin callers receive `AccessDenied` and temp `.js`/`.qml` files are removed on both success and failure. |
| `NAT-044` | `@ferro/hotkey-chord@1` runs `ModifierPairState` in pure Ferro, preflights `CGPreflightListenEventAccess() || AXIsProcessTrusted()` silently, falls back to `20 ms` polling, and exits on parent termination. | State-machine unit tests verify typing suppression (`Cmd+Tab` does not trigger), preflight causes `0` dialogs, and parent exit terminates helper cleanly. |
| `NAT-045` | `@ferro/resource-monitor@1` speaks NDJSON `PROTOCOL_VERSION = 3` with handshake capability reporting, power-aware sampling (`0/1/5/15 s`), and exact `NativeHistoryRing` with sequence-gap reseeding. | Protocol test verifies version mismatch error, adaptive interval transitions, ring eviction caps, and gap-triggered reseed. |
| `NAT-046` | Linux resource monitor reads `/proc/<pid>/stat` directly; macOS uses atomic `sysctl(KERN_PROC_ALL)` + `proc_pid_rusage(RUSAGE_INFO_V2).ri_phys_footprint` + `sysctlbyname` memory pressure; Windows uses `CreateToolhelp32Snapshot` (zero `PROCESS_VM_READ`). | Platform tests confirm `ps` parity on macOS, `memoryPressure` in `{1, 2, 4}`, and zero `PROCESS_VM_READ` calls on Windows. |
| `NAT-047` | Resource monitor enforces PID-reuse protection via `start_time_ms` (1 s precision) across external roots, descendants, and two-stage refreshes with boot-epoch compensation. | Unit test feeds reused parent PID with older child `start_time_ms` and asserts child is excluded. |
| `NAT-048` | Resource monitor restart policy uses `500 ms -> 10 s` exponential backoff (max `5` failures / `60 s`) and Linux `musl` is rejected explicitly. | Fault-injection test verifies backoff curve, cap after 5 crashes in 60 s, and clean fallback for terminal subprocess inspection. |

### FFI Safety, ABI & Governance (`NAT-049` – `NAT-055`)

| ID | Requirement | Verifiable Acceptance Criterion |
| :--- | :--- | :--- |
| `NAT-049` | Every native handle crosses the FFI boundary as an opaque `(slot: u64, generation: u64)` pair validated on every call. | Adversarial double-free and stale-handle tests return `Err(InvalidHandle)` with zero crash. |
| `NAT-050` | All pointer returns are null-checked, all UTF-8 C strings reject embedded `\0`, and all borrowed native buffers are copied before freeing. | Boundary tests pass null/invalid UTF-8/embedded-NUL inputs and assert typed `Err(...)` without UB. |
| `NAT-051` | Checked arithmetic guards all image (`stride * height`, `width * 4`) and audio (`frames * channels * 4`) allocations before calling `alloc`. | Overflow tests with `u32::MAX` dimensions return `Err(InvalidDimensions)` cleanly. |
| `NAT-052` | `plugger.lock` integrity is verified via `ferro-architect governance --json` and `ferro-architect verify --json` on every CI run (compensating for `selfhost_plugger.blood` skipping `sha256`). | CI test tampers 1 byte of a provider file without updating `sha256` and asserts build gate fails. |
| `NAT-053` | macOS GUI providers call `NSApplication.sharedApplication` -> `setActivationPolicy:(0)` -> `finishLaunching` before creating windows/webviews, then `center` + `orderFrontRegardless` + `activate`. | macOS smoke test asserts window launches visible and frontmost with active responder chain. |
| `NAT-054` | Every `@ferro/*` contract in this PRD has a pure-Ferro mock implementation passing its executable TCK on headless CI without OS permissions or hardware. | `ferro test .` runs all 6 TCK suites green on headless `linux-x86_64` and `macos-arm64` runners. |
| `NAT-055` | Zero Electron, zero React, zero Node.js core dependencies exist anywhere in the runtime or build graph of these bridges. | Repository dependency audit confirms `0` references to `electron`, `react`, `node-pty`, `koffi`, or `node` runtime modules in Studio targets. |

---

## 7. Executable TCK Matrix

| Contract ID | TCK Entrypoint | Core Conformance Checks |
| :--- | :--- | :--- |
| `@ferro/terminal@1` | `run_terminal_tck` | PTY spawn/RW/resize/exit, ConPTY `CSI 2 J -> 22 J`, env blocklist, ABI check, blink/RIS, DEC `2026`, replay writer detach, Kitty/xterm encoding, smallest-viewer resize, reply owner, history trim & sanitization, backpressure & `8 MiB` resync, hyperlink extraction. |
| `@ferro/audio-speech@1` | `run_audio_speech_tck` | PCM bounds validation, WAV header parity, ABI major check, sample copy lifetime, GPU->CPU fallback, locale cache invalidation, worker `SIGKILL` abort, Silero VAD hysteresis & fallback, cloud auth/redirect/ZDR policy, cleanup tagger 5-head validation & deadline fallback. |
| `@ferro/remote-transport@1` | `run_remote_transport_tck` | SSH config `Include`/glob/dedup, direct argv (no shell), fail-closed host-key error, askpass secret isolation & agent-failure split, bootstrap lock/checksum/UID check, loopback-only `-L` & `ControlMaster` cancel, sleep/resume reconnect, Tailscale stderr redaction, foreign-route safety, owned-route cleanup. |
| `@ferro/window-capture@1` | `run_window_capture_tck` | Environment guard, lock-screen refusal, PNG `32 MiB` / raw `128 MiB` bounds, deflate L2->L6 fallback, pixel format conversion, spinner-aware identity check, sender-verified callback rejection, temp script cleanup. |
| `@ferro/hotkey-chord@1` | `run_hotkey_chord_tck` | Simultaneous press trigger, typing suppression (`Cmd+Tab`), held-at-start resync, stale-timestamp rejection, silent permission preflight, `20 ms` fallback polling, parent-exit termination. |
| `@ferro/resource-monitor@1` | `run_resource_monitor_tck` | Protocol v3 handshake, capability flags, PID-reuse filtering, power-aware interval transitions, history ring caps & sequence-gap reseed, restart backoff ceiling, graceful `ps` fallback. |
