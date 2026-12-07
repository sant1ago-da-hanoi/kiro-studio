# KiroStudio System Architecture

> **Positioning**: KiroStudio is an Anthropic API-compatible reverse-proxy gateway (**90,032 lines of Rust**, measured on 2026-08-07 with
> `find src -name '*.rs' | xargs wc -l`; ⚠️ the former “about 35,800 lines” is outdated by roughly 2.5x / Axum 0.8 / Tokio),
> transparently converting standard Anthropic-format requests from downstream clients into Kiro's AWS event-stream binary protocol,
> then converting responses back to Anthropic SSE in real time. It aggregates multiple Kiro credentials for multi-account scheduling,
> rate limiting, circuit breaking, anti-correlation controls, and login management.
> The upstream has two endpoints by credential type: OAuth credentials (social/idc/external_idp) use the **IDE** endpoint
> `runtime.{region}.kiro.dev`; `ksk_` API-key credentials use the **CLI** endpoint `q.{region}.amazonaws.com`
> (service root `/` plus the `X-Amz-Target` header). ⚠️ The former wording “old `q.*` is decommissioned” was **unsupported and contradicted by evidence**
> (in August 2026, `ksk_` credentials returned HTTP 200 from `q.*`); corrected on 2026-08-06. See the header comment in `src/kiro/endpoint/ide.rs`.
> The current version is **v0.7.46** (read directly from `Cargo.toml`; ⚠️ the former v0.4.0 claim is three minor versions behind,
> and several passages below still say “v0.4.0 removed …”; read those as historical notes).
> This document is calibrated against the current code (evidence collected one by one with the `tools/codegraph/` index and source;
> see `tools/codegraph/README.md` for index boundaries; edges tagged **`[ambig]` must not be treated as conclusions**).

---

## I. System overview

```
Downstream clients (Claude Code / Cursor / any Anthropic SDK)
  │  POST /v1/messages or /cc/v1/messages (Anthropic JSON)
  ▼
┌────────────────────────────────────────────────────────────────┐
│               KiroStudio single static binary process (single port) │
├────────────────────────────────────────────────────────────────┤
│ 0. Ingress security  IP allowlist - per-IP rate limit - optional (rightmost XFF) middleware │ ← common/security.rs
│ 1. CORS + body limit CorsLayer + DefaultBodyLimit (default 256MiB) │ ← anthropic/router.rs
│ 2. Authentication    constant_time_eq validates x-api-key / Bearer │ ← anthropic/middleware.rs
│ 3. Conversion        Anthropic → Kiro format conversion (state machine) │ ← anthropic/converter.rs
│ 4. Compression       ConversationState multi-layer compression (avoid upstream ~5MiB limit) │ ← anthropic/compressor.rs
│ 5. Scheduling        affinity - 12-key ascending selection - retry/failover │ ← kiro/provider.rs + token_manager.rs
│ 6. Health/rate limit circuit breaker (AIMD) - cooldown - per-credential RPM - family penalties │ ← kiro/{health,cooldown,rate_limiter,scheduling}.rs
│ 7. Token management  multi-credential pool - Social/IDC/ExternalIdP refresh - pre-refresh │ ← kiro/token_manager.rs
│ 8. Protocol          AWS event-stream binary frame decoding (dual CRC) │ ← kiro/parser/*
│ 9. Return conversion Kiro events → Anthropic SSE conversion in real time │ ← anthropic/stream.rs
│ 10. Usage            async pipeline (dedicated OS thread) → SQLite + JSONL + memory │ ← usage/*
├────────────────────────────────────────────────────────────────┤
│ /api/admin/*  credential CRUD - balance - three login methods - config - usage - OTA │ ← admin/* (nested on main port)
│ /admin        rust-embed embedded React SPA                                     │ ← admin_ui/* (nested on main port)
└────────────────────────────────────────────────────────────────┘
  │ HTTPS + AWS event-stream binary stream (each credential may use a separate proxy)
  ▼
Kiro upstream  conversation runtime.{region}.kiro.dev/generateAssistantResponse
              balance app.kiro.dev (Web Portal, rpc-v2-cbor)
```

> **Port**: one port (default `port=8080`, `host=0.0.0.0`). Admin API and Admin UI are mounted on the same port through
> `.nest("/api/admin", ...)` / `.nest("/admin", ...)`; there is **no separate :8992** anymore.
> Admin is mounted only when `admin_api_key` is non-empty.

---

## I. System Overview

```
Downstream clients (Claude Code / Cursor / any Anthropic SDK)
  │  POST /v1/messages or /cc/v1/messages (Anthropic JSON)
  ▼
┌────────────────────────────────────────────────────────────────┐
│             KiroStudio single static binary process (single port) │
├────────────────────────────────────────────────────────────────┤
│ 0. Entry security  IP allowlist - per-IP rate limiting - optional middleware (rightmost XFF segment) │ ← common/security.rs
│ 1. CORS + body limits  CorsLayer + DefaultBodyLimit (default 256MiB) │ ← anthropic/router.rs
│ 2. Authentication  constant_time_eq validates x-api-key / Bearer │ ← anthropic/middleware.rs
│ 3. Conversion  Anthropic → Kiro format conversion (state machine) │ ← anthropic/converter.rs
│ 4. Compression  Multi-level ConversationState compression (avoids upstream ~5MiB limit) │ ← anthropic/compressor.rs
│ 5. Scheduling  Affinity - ascending selection by 12-key - retry/failover │ ← kiro/provider.rs + token_manager.rs
│ 6. Health/rate limiting  Circuit breaker (AIMD) - cooldown - per-cred RPM - family-level collateral impact │ ← kiro/{health,cooldown,rate_limiter,scheduling}.rs
│ 7. Token management  Multi-credential pool - Social/IDC/ExternalIdP refresh - pre-refresh │ ← kiro/token_manager.rs
│ 8. Protocol  AWS event-stream binary frame decoding (dual CRC) │ ← kiro/parser/*
│ 9. Reverse conversion  Real-time Kiro events → Anthropic SSE conversion │ ← anthropic/stream.rs
│ 10.Usage  Asynchronous Pipeline (dedicated OS thread) → SQLite + JSONL + memory │ ← usage/*
├────────────────────────────────────────────────────────────────┤
│ /api/admin/*  Credential CRUD - balance - three login methods - configuration - usage - OTA │ ← admin/*   (nested into the main port)
│ /admin        rust-embed embedded React SPA                    │ ← admin_ui/* (nested into the main port)
└────────────────────────────────────────────────────────────────┘
  │  HTTPS + AWS event-stream binary stream (each credential can use a separate proxy)
  ▼
Kiro upstream  Conversation runtime.{region}.kiro.dev/generateAssistantResponse
               Balance app.kiro.dev (Web Portal, rpc-v2-cbor)
```

> **Port**: Single port (default `port=8080`, `host=0.0.0.0`). The Admin API and Admin UI are mounted on the same port through
> `.nest("/api/admin", ...)` / `.nest("/admin", ...)`; there is **no longer a separate :8992**.
> Admin is mounted only when `admin_api_key` is non-empty.

---

## II. Startup Flow (`main.rs` Sequence)

```
main()
 ├─ 1. Args::parse()                              -c config / --credentials
 ├─ 2. tracing_subscriber initialization          RUST_LOG, default info
 ├─ 3. Config::load(path)                         JSON configuration (held by ArcSwap, supports hot reload)
 ├─ 4. CredentialsConfig::load(path)              Single-object or array format → into_sorted_credentials()
 │      └─ KIRO_API_KEY environment variable → automatically insert the API Key credential at the highest priority
 ├─ 5. api_key empty-value validation              Reject blank apiKey values at startup (prevent fail-open anonymous usage)
 ├─ 6. Build endpoint registry                    IdeEndpoint("ide") + CliEndpoint("cli")
 ├─ 7. MultiTokenManager::new(config, creds, ...)  Multi-credential manager (including cache loading + per-account RateLimiter)
 ├─ 8. token_manager.respawn_refresh_task()        TIER2: managed background pre-refresh task (abort+respawn on configuration change)
 ├─ 9. spawn affinity cleanup(5min) + trash cleanup(6h)  Proactive cleanup beyond lazy TTL expiration
 ├─10. set_login_background_r18 + spawn_bg_prefetch Login-page background image prefetch (R18 switch, see PROJECT-SELF)
 ├─11. set_collect_client_fingerprint              Seed the fingerprint-collection switch into the hot-path mirror
 ├─12. KiroProvider::with_proxy(...)               Core provider (endpoint registry + client cache)
 ├─13. init_usage_pipeline (if usage_enabled)      Dual sinks: TraceDb(SQLite) + UsageStats(JSONL+in-memory)
 ├─14. token::init_config()                        count_tokens remote/local estimation configuration
 ├─15. create_router_with_provider(...)            /v1 + /cc/v1 (TIER3 hot-switch seeding)
 ├─16. (if admin_key is non-empty) nest /api/admin + /admin AdminService + respawn_balance_task()
 ├─17. SecurityState::from_config(...)             IP allowlist/rate limiting/XFF; if none of the three is configured, attach no middleware at zero cost
 ├─18. TcpListener::bind → clear_boot_attempts()   Clear OTA startup count immediately after a successful bind (pass the crash-loop gate)
 │      spawn_health_confirm()                     After 30s of stability, write .health + delete the .bak rollback point
 └─19. axum::serve(...).with_graceful_shutdown()   SIGTERM/Ctrl-C → drain in-flight requests (including SSE)
```

---

## III. Complete Request Path (`/v1/messages`)

```
Client POST /v1/messages
 ├─ [Security layer] (optional) IP allowlist → per-IP token-bucket rate limiting   client_ip takes the rightmost XFF segment (when trust_forwarded is enabled)
 ├─ [CORS + Body] CorsLayer → DefaultBodyLimit (256MiB by default; set to 0 for unlimited)
 ├─ [Authentication] auth_middleware: x-api-key / Authorization: Bearer (constant_time_eq)
 ├─ [Parsing] JsonExtractor<MessagesRequest> (buffered, loaded into memory in one operation)
 ├─ [WebSearch] Detect web_search / MCP search tools → use the websearch branch
 ├─ [Conversion] converter::convert_request()
 │   ├─ map_model(): "sonnet"→claude-sonnet-4.5 / "opus 4.x"→claude-opus-4.x / "haiku"→4.5 (contains matching + fallback)
 │   ├─ normalize_tools(): Fix MCP tool JSON Schema
 │   ├─ convert_messages_to_state(): Flattened messages → Kiro layered ConversationState (three-state machine)
 │   └─ (strip_env_noise) Strip per-request drifting noise such as <env>/gitStatus (save tokens + improve cache hits + reduce correlation)
 ├─ [Compression] compressor: whitespace folding + tool_result truncation + empty-compression repair + oversized truncation (avoid upstream ~5MiB 400 errors)
 ├─ [Scheduling] provider.call_once_streaming / retry loop:
 │   ├─ token_manager.acquire_context(model, user_id) —— select account + reserve an in-flight slot + ensure token
 │   │   ├─ Session affinity: if session_id is bound and not at RPM capacity → reuse; if saturated, temporarily unbind and use balanced selection
 │   │   ├─ is_entry_selectable hard gate: !disabled && !cooldown && !rate_limited && Opus subscription
 │   │   │   (⚠️ inflight is not a hard gate; it only contributes to the sort key to avoid false queuing)
 │   │   ├─ Select by ascending 12-key sort order (see §IV); priority mode uses the same keys, with prio_first always true
 │   │   └─ commit_selection: increment inflight + rpm.record under the same entries lock (fundamentally prevents thundering herds)
 │   ├─ endpoint.decorate_api: Authorization Bearer + tokentype(API_KEY/EXTERNAL_IDP) + UA/host/machineId
 │   ├─ transform_api_body: inject effective_profile_arn (for external_idp, the dynamically resolved actual tenant ARN)
 │   └─ Response dispatch:
 │       ├─ 2xx → establish affinity + health.on_success + reset_failure → return bytes_stream
 │       ├─ 401 → token expired; refresh and retry
 │       ├─ 429 → health.on_429 + cooldown (RateLimitExceeded 15s) + switch accounts; detect suspicious-activity risk control → family-level backoff
 │       ├─ Truncation counts as success → upstream stream was truncated but content was already produced; pass through as success (do not amplify by retrying)
 │       └─ 5xx/network error → increment_failure + backoff retry; when the 45s wall-clock budget expires, pass through the last error to limit damage
 ├─ [Stream processing] stream.rs:
 │   ├─ EventStreamDecoder decodes AWS event-stream binary frames (prelude + headers + payload + dual CRC32)
 │   ├─ Each frame → Event(AssistantResponse/ToolUse/Metering/ContextUsage/Error/Exception)
 │   ├─ StreamContext state machine → Anthropic SSE:
 │   │   message_start → content_block_start → delta×N → block_stop → message_delta → message_stop
 │   └─ Timed :ping keepalive
 ├─ [Usage] usage::record(RequestRecord) — non-blocking try_send enqueue (drop and count when full)
 └─ Client receives SSE stream (text/event-stream)
```

### 3.1 Differences Between `/v1` and `/cc/v1`

| Endpoint          | Context                 | Behavioral difference                                                                                |
|-------------------|-------------------------|------------------------------------------------------------------------------------------------------|
| `/v1/messages`    | `StreamContext`         | Send `message_start` immediately; `input_tokens` is an estimated value                               |
| `/cc/v1/messages` | `BufferedStreamContext` | **Buffer** `message_start`; send it only after `contextUsageEvent` provides the exact `input_tokens` |

Reason: Claude Code relies on `message_start.usage.input_tokens` to display the context progress bar, so the value must be exact.

---

## 4. Scheduling: balanced credential selection algorithm (`token_manager::select_next_credential`)

The historical documentation's `(priority, consecutive_failures)` two-key description is **obsolete**. The current implementation uses a **12-key ascending** `min_by_key` (the authoritative definition is the sorting-key closure comment in `token_manager.rs`; any tuple change must be synchronized there):
Within the same `entries` lock critical section, it performs “read candidates (including inflight/RPM) → select → inflight+1 → rpm.record”,
guaranteeing atomic concurrent selection (eliminating thundering-herd effects and Top5 hotspots):

```
Sorting keys (ascending; smaller values are selected first):
  ① unusable            —— Truly unavailable (p_avail=0 or RPM saturated) goes to the bottom —— graceful overflow
  ② starved             —— ⭐Anti-starvation forced probe (0=already starved, ranked first); placed after ①, so it does not bypass the hard gate
  ③ prio_key            —— If the priorityInBalanced switch is enabled: tier by priority; if disabled: always 0
  ④ health_tier         —— Three-tier coarse health gate (p_avail = circuit-breaker gate × health × (1-RPM pressure) × (1-load))
  ⑤ ramp_tier           —— ⭐Ramp-pressure tier (mitigates slew-rate 429s)
  ⑥ whitelist_hit       —— Model explicitly listed in this credential's whitelist → 0 (preferred); catch-all credential → 1
  ⑦ inflight_now        —— ⭐Within the same tier, prefer the credential with the fewest in-flight requests (core anti-thundering-herd mechanism)
  ⑧ model_calls_now     —— ⭐Number of calls to the current model by this credential in the recent window (lower first; spreads popular-model traffic across the entire pool)
  ⑨ slot_pressure_permille —— ⭐In-flight requests / credential capacity in per mille (distinguishes large pools at high base capacity)
  ⑩ rpm_usage_permille  —— Select lower RPM utilization first (distribute traffic proportionally to capacity)
  ⑪ neg_p_fine          —— Fine-grained p_avail tiebreaker (including balance weighting)
  ⑫ success_count       —— Lifetime success count
```

> Note: ⑬ `priority_tiebreaker` was once the 13th key and used the same expression as ③ `prio_key`; it was a dead key and has been removed
> (full review on 2026-08-14: the tuple changed from 13 to 12 elements; the final anchor is the only occurrence of `e.success_count`).

- **Meaning of ⑥ `whitelist_hit`**: Whitelist routing is a soft factor for the “preferred credential group.” Among credentials with the same health and ramp tiers,
  credentials that explicitly list the model in `allowed_models` are preferred; when all whitelisted credentials are saturated, traffic gracefully overflows to catch-all credentials.
  If the entire pool has no whitelist entries, the value is always 1 (uniform distribution) → zero regression.
  **N=1 boundary**: When the pool contains one whitelisted credential and catch-all credentials, catch-all credentials always rank behind the whitelisted credential while it is not saturated,
  resulting in zero traffic in practice. This is intentional “explicit route first” semantics, not a bug; catch-all credentials receive traffic only when the whitelisted credential is saturated or unavailable.
- ⚠️ Health tiering is **not** the primary key (historical comments described it that way, but that is no longer true): ① and ② precede it.
  Truly unavailable credentials must go to the bottom, and starved credentials must receive probe opportunities; both take precedence over “which is healthier.”
- `p_avail ∈ [0,1] = circuit-breaker gate × health score × (1 - RPM pressure) × (1 - load)` (`health.rs::p_avail`).
- **Per-credential RPM capacity**: If a credential has its own `rpm_limit` (>0), use it; otherwise fall back to the global `rpm_limit`.
- **Priority mode** (the default `load_balancing_mode`): after normalization, it uses the **same sorting keys**, with only `prio_first` permanently true (= tier by priority, balance within each tier, and **overflow** to the next priority tier only after the **entire tier is overloaded**, rather than fixating on one bad credential). The old description of “directly using `min_by_key(priority)` to pin traffic to a primary credential” is no longer valid (see `effective_scheduling`).
