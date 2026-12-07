# P2 Design Refinement: Family-Level Rate-Limit Scope (A5) + Response Model Observation (A3)

> Status: Design refinement draft (2026-08-15, research and design only; no code changes).
> Basis: `docs/model-compat-plan.md` (P2 §6.1/§6.2 + P1 §5.2), sub2api A5/A6 port candidates,
> line-by-line verification of the current code (line numbers are given in each section).
> The two conclusions differ: **Do not implement A5** (no upstream scenario); **implement A3 as an observation layer** (high value at zero cost). Leave the billing switch to P2 A6.

---

## Design 1: Aggregate Upstream 429 Rate-Limit Scope by Model Family (sub2api A5)

### 1.1 Current State Review (Verified, with Line References)

**RpmTracker model dimension (scheduling.rs:69-173)**:

- `model_hits: Mutex<HashMap<(u64, String), VecDeque<Instant>>>` — key = `(credential id, model name)`,
  where the model name is the **original client model name used during selection** (mapping occurs after selection; the selection side only has the original name,
  as explicitly stated in the scheduling.rs:66-67 module comments).
- A 60-second rolling window, with `prune` lazily evicted; **no independent TTL** (the window itself is the TTL).
- `record_model` (:104) has only two call sites in the entire repository: the `select_custom_api_inner` commit branch
  (token_manager.rs:3272) and the Kiro main path `commit_selection`. token_manager.rs:3370 contains a discipline comment:
  **Record only at these two locations; adding records elsewhere means double counting** (inflating RPM, while also corrupting the sort key and saturation check).
- `model_counts_for` (scheduling.rs:159) performs a batch read and is consumed as the fourth sort-key component
  (token_manager.rs:3211-3244: `priority → ramp_tier → rpm → model_calls → inflight`).
- **The model level is only used for traffic distribution and does not participate in saturation checks**: scheduling.rs:68 explicitly states, “Thresholds/limits are intentionally not added:
  the model level is only used for traffic distribution; saturation checks still reuse the per-credential rpm_limit.” rpm_limit is configured per credential
  (credentials.rs:97-102, with the global default `credential_rpm_limit` in config.rs:629).
  No model-level or family-level RPM threshold exists.

**429 handling path (provider.rs:1953-2063, verified)**:

- 429 ∈ `should_failover` (credential switching) + `cooldown_custom_api(id, 5)`: **5-second scheduling-level skip for the credential**.
- dwgx-defined semantics (provider.rs:2009-2018 comments): the alternate credential is a paid relay, and 429 only means “it is busy now.”
  An occasional 429 should trigger failover without leaving a lasting record. A 429 does not enter health tracking, count as a failure, or enter rate_limiter
  (`record_passthrough_result` has three states: a 429 counts as neither success nor failure, token_manager.rs:3356-3361).
- The model blacklist (`mark_model_unsupported`, token_manager.rs:3317) records **only model_not_found errors**
  (a stable property with a 30-minute TTL). A 429 **never enters the blacklist** (provider.rs:1962-1978 checks only the four keywords `model_not_found` /
  `no available channel` / `model not found` / `unknown model`).

**Clarifying the family concept (two easily confused families, both at the credential dimension)**:

- `family_key` (credentials.rs:947) = **credential family**: `m365:{tenant}` / `aws:{account}` /
  `clone:{group}` / `cred:{id}`, used for **account-level coupling** in health/circuit logic. This is unrelated to model families.
- `model_catalog::Family` (Opus/Sonnet/Haiku/DeepSeek/Glm/Qwen/Minimax/Auto) is **Kiro ecosystem parsing**:
  `resolve` directly returns None for unknown names (`gemini-*`, `claude-fable-5`, `gpt-*`, and other normal names in passthrough pools)
  (strict rejection in resolve_inner:823). **It cannot be used directly to derive model families for passthrough pools**.

### 1.2 Family Derivation Analysis

The task’s examples of “families” have these forms: `claude-fable-5` variants (claude-fable-5 / claude-fable-5-xxx normalized into one family),
and `gemini-*` (prefix family). These examples themselves imply two granularities:

| Granularity                     | Rule     | claude-fable-5 | claude-opus-5 | gemini-2.5-pro | deepseek-v4-flash |
|---------------------------------|----------|----------------|---------------|----------------|-------------------|
| One segment (first `-` segment) | `claude` | claude         | claude        | gemini         | deepseek          |
| Two segments (first two segments) | `claude-fable` | claude-opus | gemini-2.5 | deepseek-v4 |

- One-segment granularity handles the gemini-* example, but puts the entire Claude family (opus/sonnet/fable/mythos) in one bucket, creating a large blast radius;
- Two-segment granularity handles the claude-fable-5 example (grouping variants), but cannot group gemini-* into one family (gemini-2.5 and gemini-3 become separate families).
- The two granularities conflict, and neither is inherently correct. Covering both examples would require a configurable segment count (`family_depth` 1 or 2),
  adding a configuration surface for a scenario with unproven benefits.

### 1.3 Design (If Implemented: Outline Retained for the Rejection Record)

- **Key shape**: `family_hits: HashMap<(u64, String), VecDeque<Instant>>`, with key value
  `family:claude-fable` (prefix-derived; the segment count is configurable).
- **Recording point**: Add `record_family` at the same point as `record_model` (same lock and 60-second window, with no additional lock).
- **Sort key**: Insert the family count as the fifth component after `model_calls` (only lower priority; do not skip and do not use it for saturation checks—
  preserve the scheduling.rs:68 rule that thresholds are intentionally not added).
- **Cooldown decision**: When a family-level 429 counter (new structure) reaches its threshold, lower the sort priority for that credential × family (soft).
  Under the 429 philosophy (provider.rs:2009, “an occasional 429 should trigger failover without leaving a record”), **never implement family-level skipping/cooldown**.
  Otherwise, when the family is too broad, one healthy model could be dragged into a 5-second-or-longer scheduling skip by a sibling model, violating capacity conservation in the credential pool.
- **TTL**: The RPM window (60 seconds rolling) is sufficient. If the family 429 counter uses independent backoff, it needs a new TTL (30–60 seconds),
  on the same order as the credential-level 5-second cooldown.
- **Relation to the exact key**: Retain the existing exact-model counter as the first dimension. The family is an additional dimension that affects only priority reduction.

### 1.4 Risk and Benefit Scenarios

**Risks**:

- Excessively broad families can cause collateral damage: with one-segment granularity, a healthy claude-opus can be deprioritized because claude-fable receives 429s, sending requests
  to more expensive credentials and increasing costs without benefit.
- Conflict with the 429 philosophy: any “family-level skip” violates the established semantics that “429s leave no record” (the provider.rs comment reflects an explicit product decision).
  Only priority reduction is possible, but its benefit is weak because ramp_tier already controls rate increases before RPM handling.

**Benefit scenario review (our upstream patterns)**:

- #1 fuckopencode (DeepSeek chain): 429 = console weekly quota / IP daily window (200/day), which is **account-level**;
- #2 deepseekapi (api.deepseek.com/anthropic): account-level;
- #3 cursorapi (local 8008 pool): credential-level within the pool;
- #4 pigcode (GPT chain): account-level.
- **All are account-level or credential-level 429s. None involve an upstream continuously rate-limiting multiple models within one family.** The A5 scenario in sub2api, where an upstream aggregates quotas by model family (such as OpenRouter), does not exist in any of our four upstreams.

### 1.5 Conclusion: Do Not Implement

1. **No scenario**: 429s from all four upstreams are account-level, so family-level aggregation does not address a real problem;
2. **Existing coverage**: 429 failover + credential-level 5-second cooldown + ramp_tier protection against rate spikes + model-level traffic distribution
   (model_hits already exists) cover the useful form of “backoff after consecutive 429s”;
3. **No clear family granularity**: the two task examples conflict (one segment for gemini-* versus two segments for claude-fable-5),
   requiring a configuration surface for a feature with no current scenario;
4. **Asymmetric collateral damage**: priority reduction is safe but has little benefit; skipping could provide benefit but would violate the 429 philosophy.

**Retained item**: `model_hits` model-level traffic distribution remains unchanged. If an upstream with family-level rate limits is added in the future
(OpenRouter-style), implement the outline in §1.3 then, with the configuration disabled by default and no migration required.

---

## Design 2: Upstream Response Model Observation (sub2api A3, P1 §5.2 Refinement)

### 2.1 Current State Review (Verified)

**Response parsing in the passthrough path (passthrough_think_filter.rs)**:

- Streaming: `process_block` (:444-622) unconditionally `serde_json::from_str::<serde_json::Value>(&data)` for **every** SSE event (:464).
  The `message_start` branch (:597-612), when mock_cache is disabled, obtains `v` and directly `block.to_vec()` returns the original bytes.
  **v is already available; reading `v["model"]` is a field read only and adds no parsing cost**.
- Non-streaming: `filter_json_bytes_with` (:95-188) parses the entire `serde_json::from_slice` (:101).
  The top-level `v.get("model")` can be read as part of the same operation, also with no additional parsing.
- **Protocol fact**: In an Anthropic SSE stream, the `model` field is declared only once in `message_start`.
  `message_delta` has no model field. Therefore, the streaming path’s “initial declaration” is the only declaration. In practice, “final declaration” means comparing
  the top-level model in a non-streaming response body (the sole declaration) with message_start.model across response forms, or reading a nonstandard upstream extension
  that includes model in message_delta. **Initial ≠ final does not occur in a specification-compliant stream** (except if an upstream resends message_start in a noncompliant stream).
  The focus of conflict detection is therefore “the response’s self-reported model vs the name we sent.”

**Main path (Kiro pool): no data source**:

- The upstream uses AWS event-stream (Kiro protocol). The `src/kiro/model/events/*` event structure **has no model field**
  (verified by rg across the entire directory).
- `message_start` is generated locally by the gateway (stream.rs:1639-1669), and `"model": self.model` (:1669) is the request-side model name (StreamContext.model).
- **Conclusion: response model observation applies only to passthrough pools, which have a data source. The Kiro main path is excluded by design.**

**Record emit timing (key constraint)**:

- The successful passthrough path emits the record **before the response starts**: handlers.rs:2067-2087 — local input estimate,
  output=0, credits=None, `emit_record` followed by `return resp`. The response stream’s observed model is available only after the record has already been stored.
- Therefore, the observation result **cannot be written to the emitted RequestRecord**. The observation can only be recorded in upstream_trace-style logs or independent telemetry
  (P1 §5.2 + Guard #4 already decided: observation writes only to logs/telemetry fields; the usage instrumentation function signature remains unchanged).

### 2.2 Design

**Observer attachment points (reuse existing parsing, no additional parsing)**:

1. Streaming: Add two fields to `SseFilterState`:
   - `observed_model: Option<String>` (initial declaration, reading `v["model"]` from message_start);
   - `sent_model: Option<String>` (the rewritten name we sent, passed when constructing the filter).
   The `message_start` branch reads model and **still returns the original bytes** (block.to_vec() remains unchanged when mock is disabled).
2. Non-streaming: `filter_json_bytes_with` reads the top-level model without triggering additional serialization
   (the content early-return branch still `copy_from_slice` returns the original bytes when mock is disabled).
3. Add one parameter to each of `filter_sse_stream_with` / `filter_json_bytes_with`:
   `observed_sent_model: Option<String>` (there is an existing `mock_cache` parameter precedent, so the signature style remains consistent).
   The two passthrough.rs call sites (:521 / :531) pass the rewritten mapped name
   (`predict_passthrough_upstream_model` or mapped_model, which has already been computed at the call site).

**Recording (structurally separate observation from billing, Guard #4)**:

- Conflict detection (three states):
  - Response contains a model and it equals the sent name: consistent; increment the counter only;
  - Response contains a model and it differs from the sent name: **conflict**; rate-limited tracing::warn
    (credential_id / sent_model / response_model / is_streaming) plus a counter;
  - Response has no model (nonstandard upstream): do not record.
- Counter location: module-level `AtomicU64` (or reuse the upstream_trace channel, with zero overhead when disabled by default).
- **Do not add it to RequestRecord, change the usage instrumentation signature, or change the billed path**. Guard #4 applies directly.

**billing_model_source=response_model (billing switch)**:

- This design **only implements the observation layer, not the billing switch**. Reasons:
  1. The passthrough record is emitted before the response. To include the response name in by_model, we would need an “observation slot + backfill/delayed emit”
     channel, which conflicts with the current emit-timing architecture. This is the full P2 A6 topic (model-compat-plan §6.2);
  2. A6 depends on completion of registrations A/B/C (soft dependency), and the response name must first be validated for reliability (initial/final consistency + parseability gate).
     The sequence is: observation (this phase) → validation → backfill (P2 A6).
- Disabled by default means the current bytes remain unchanged, and the feature can be rolled back independently.

### 2.3 Performance and Semantic Risks

**Performance**:

- Parsing cost: zero (v is already available; field access only).
- Serialization cost: zero (observation is read-only; the message_start mock-disabled path still returns the original bytes;
  the non-streaming content early-return branch still uses copy_from_slice).
- The only additions are one string comparison per stream and at most one rate-limited warning per request.

**Semantic risk (which model name the response returns after gateway rewriting)**:

- Under the passthrough zero-transformation rule, the response is **unchanged from the upstream**. The name returned by the upstream is the model it actually served
  (in the DeepSeek chain, the relay returns deepseek-v4-flash even if the client sent claude-opus-5 and we rewrote it).
- Therefore, “response name != original client name” is **normal** when the rewriting chain is active and is **not a conflict**.
  A conflict exists only when “response name != the rewritten name we sent” (the upstream substituted a model, the upstream alias resolution overrode our name, or the upstream load-balanced across multiple models).
  The sent name must be the comparison baseline, not the original client name.
- This check provides exactly the evidence needed before A6 backfill: persistent disagreement between the response’s self-reported model and the name predicted by the rewriting chain is a root cause of inaccurate cost attribution
  (the key concern observed with fuckopencode-style upstreams).

### 2.4 Conclusion: Implement (Observation Layer, No Behavior Change)

- **Benefit**: Provides evidence before A6 backfill; detects upstream model substitution, one root cause of inaccurate cost attribution; fully matches the P1 §5.2 goal and belongs in P1 rather than P2 (observation precedes billing).
- **Cost**: Approximately 50 lines plus tests (three states for streaming/non-streaming, plus a byte-preservation guard).
- **Do not implement in the main path**: there is no data source (Kiro protocol events have no model field); documenting this is sufficient.
- **Do not implement the billing switch**: leave it to P2 A6, which depends on registrations A/B/C and observation reliability validation.

**Change list**:

| File                                   | Changes                                                                                                                                                                                                                                                    |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `src/kiro/passthrough_think_filter.rs` | Add observed/sent fields to SseFilterState; read model in the message_start branch; read the top-level model in filter_json_bytes_with; add sent_model parameters to both functions; add rate-limited conflict logging and a counter                       |
| `src/kiro/passthrough.rs`              | Pass the rewritten name at the two forward call sites (:521/:531)                                                                                                                                                                                          |
| Tests                                  | Streaming consistent/inconsistent/missing model; non-streaming consistent/inconsistent; **observed bytes must be byte-for-byte identical to unobserved bytes** (mock-disabled path); conflict detection must use the sent name rather than the client name |

---

## Self-Review

**Compatibility with existing mechanisms**:

1. **RpmTracker / sort key**: Rejecting A5 means zero changes to `model_hits` and zero changes to the 12/5-position sort key
   (token_manager.rs:3211-3244 and :3370’s double-recording discipline remain unaffected). The A3 observer operates on the response side;
   it is completely unrelated to selection (RpmTracker records the selection-time point), with no overlap.
2. **Passthrough zero-transformation rule**: A3 observation is **read-only**. The message_start mock-disabled path returns the original bytes
   (block.to_vec(), passthrough_think_filter.rs:611), and the non-streaming content early-return branch uses copy_from_slice (:136). Conflict detection only logs.
   Tests will lock in byte-for-byte equality after observation.
3. **Separation of observation and billing (Guard #4)**: The observation output goes to logs and counters. RequestRecord and the emit_record signature remain unchanged.
   The record’s early emit timing (handlers.rs:2067) provides a structural boundary: the observation value physically cannot reach the billed path.
   The billing switch remains in P2 A6 (§6.2, with soft dependency on registrations A/B/C).
4. **Blacklist key space (P2 §6.5)**: A3 conflict detection uses the “sent name” as its baseline, matching the blacklist key
   (the mapped name) in both convention and source (`predict_passthrough_upstream_model`), without introducing a third key space.
5. **Family scope and credential family_key**: Rejecting A5 introduces no new family concept. The credential family (credentials.rs:947)
   remains the sole “family” meaning, avoiding naming confusion.

**Disclosure**:

- A3’s “initial vs final” distinction is normally absent in the Anthropic specification stream because model is declared only in message_start.
  Cross-form comparison (streaming and non-streaming responses cannot coexist for the same request) is also invalid. In practice, conflict detection has only one state:
  “response name vs sent name.” The document places the focus there to avoid building mechanisms for a nonexistent “initial ≠ final” case.
- The A5 conclusion depends on the upstream pattern assessment (all four credential pools return account-level 429s). If an upstream with model-family rate limits is added in the future
  (OpenRouter-style), the outline in §1.3 can be reused, with the feature disabled by default and no migration required.
