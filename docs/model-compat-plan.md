# Overall Design Plan for the Model Compatibility Layer

> Status: **Planning draft + phased schedule** (finalized on 2026-08-15; **P0 implemented (W6, CI 1921/0)**, P1/P2 not implemented).
> Basis: `.opencode/ISSUES.md` (five categories, a-e, including research conclusions for sub2api/NewAPI), `.opencode/state.md` (W6 model-name path audit), `docs/ref-ZyphrZero-kiro.rs.md`, `docs/ref-kiro2cc-proxy.md`.
> Verified code anchors: `predict_passthrough_upstream_model` (provider.rs:1381, consumer at :1607), `mark_model_unsupported` (token_manager.rs:3317, key = client's original name), `is_model_blacklisted` (token_manager.rs:3328, consumed by select_custom_api_inner :3125), `fetch_upstream_models` (passthrough.rs:579, the intelligent candidate path already supports stripping /anthropic), `effective_model` (deepseek_normalize.rs:328, shared by selection and rewriting layers), `model_catalog` (src/anthropic/model_catalog.rs, authoritative Family/ModelSpec/CATALOG directory), `MODEL_BLACKLIST_TTL_SECS = 30*60` (token_manager.rs:1062).

## 1. Vision

The model compatibility layer addresses a fundamental contradiction: **the same model name carries three conflicting meanings inside the gateway**.

- **The client-facing layer should be permissive**: accept whatever name the client sends whenever possible and find an available credential whenever possible, rather than wasting a retry or returning an error because the name is nonstandard. Permissiveness includes alias, wildcard, and path-segment matching, `/v1/models` dynamic aggregation, and returning the model name in errors.
- **The credential-selection layer should be semantically strict**: selection must use the **rewritten, actual upstream name**, rather than guessing from the client's original name. Strictness includes shared evaluation through `effective_model` (implemented), positive-routing cache keys, and using the same source for blacklist keys and the rewrite chain.
- **The statistics layer should report reality**: `requested_model` (client's original name) and `mapped_model` (actual service name) must each be recorded in the correct field, and `by_model` cost attribution must not use the wrong name. This includes mapped_model prediction (fixed in P0), fixes to registration A/B/C record layers (P0), and response-model observation and write-back (P1/P2).

Each semantic has a **single authoritative function**. All other consumers must reuse it, structurally eliminating divergence in definitions:

| Semantic                                     | Authoritative function                                                                                      | Consumers                                                                                               |
|----------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Permissive matching (name → name)            | `model_catalog::resolve` (alias table)                                                                      | `/v1/models` aggregation, `supports_thinking`, rewrite-chain mapping                                    |
| Strict rewriting (name → upstream name)      | `effective_model` + `predict_passthrough_upstream_model` (unified in P0)                                    | Selection prediction, allowlist checks, blacklist key (switched in P2), positive routing (reused in P1) |
| Accurate recording (name → statistics field) | `record.rs` contract (requested_model is always the original name; mapped_model is always the service name) | Success/failure instrumentation, usage attribution                                                      |

Phasing principle: **each phase must be deliverable and verifiable independently, without depending on later phases**. P0 fixes definitions (nearing completion), P1 adds positive evidence (inspection, observation, and normalization), and P2 upgrades policies (scope, write-back, effort, error echoing, and key switching).

## 2. Current State (Design Baseline)

| Mechanism                                     | Location                       | Current state                                                                                                                                                 |
|-----------------------------------------------|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Model blacklist                               | token_manager.rs:3317          | (id, **original name**) with a 30-minute TTL; sole source of negative evidence; **key is not aligned with the rewrite chain** (registration D, fixed in P2)   |
| Strict semantics                              | deepseek_normalize.rs:328      | fallback applies only to claude-*; selection and rewrite layers share the `effective_model` implementation                                                    |
| mapped_model prediction                       | provider.rs:1381               | Full-chain prediction (mapping → normalize → allowlist → per-credential override), wired at :1607, with 13+ tests                                             |
| model_catalog                                 | src/anthropic/model_catalog.rs | Authoritative alias table with Family/version/multiplier/[1m]/thinking semantics                                                                              |
| fetch_upstream_models                         | passthrough.rs:579             | Existing data source; intelligent candidate path (strips /anthropic and /v1); pinned-client SSRF protection; currently called only by the admin test endpoint |
| 12-position sort key                          | token_manager.rs               | Includes model_calls; allowlist-aware selection (allowed_models hard gate); **inserting support_rank at the front is an intentional P1 behavior change**      |
| Model-level throttling/family-level cascading | token_manager.rs               | The cooldown layer already has family-level cascading; RPM buckets are per model (A5 family scope pending, P2)                                                |

## 3. Phased Roadmap Overview

| Phase  | Theme                          | Contents                                                                                                                                                                                                                                          | Delivery criteria                                                                                                               |
|--------|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **P0** | Definition fixes (in progress) | mapped_model prediction fix (complete), statistics alignment (registrations A/B/C), wildcard matching (A1, ported), path-segment matching (A2, ported), test matrix                                                                               | CI fully green + guards in place; registration A/B/C record-layer fields each use the correct meaning                           |
| **P1** | Positive evidence              | Upstream model inspection + positive routing (combined with NewAPI inspection design), response-model observation (record first, bill later), generic normalization layer (FormatMatchingModelName-style single function with multiple consumers) | All three-state cache behavior tests green; guards separating observation and billed paths; single-function normalization guard |
| **P2** | Policy upgrades                | Family throttling scope (A5), response-body model-name write-back (A6), effort embedded in model names (A7), enhanced error echoing (group + model name + ErrorCode), blacklist key changed to rewritten name (B1 + registration D)               | Independent toggle and tests for each item; guards separating ErrorCode enum from error text                                    |

## 4. P0: Definition Fixes (Completed/In Progress This Phase)

### 4.1 mapped_model Prediction Fix (Complete)

**Goal**: Let the statistics layer predict the upstream model name that will actually serve the request before sending it, so mapped_model is not None in failure records and success instrumentation.

**Approach** (implemented): `predict_passthrough_upstream_model` (provider.rs:1381) fully replicates the rewrite chain: mapping → DeepSeek normalization (allowlist-aware + per-credential fallback_model override + model_mapping_exempt) → preserve gpt-* unchanged. Wired into the failure-record path at :1607. Tested with 13+ cases (provider.rs:7852-8004 test matrix: normalize fallback / allowlist preservation / mapping only without normalize / mapping followed by normalization / mapping to DeepSeek / exempt still normalized / gpt unchanged / per-credential override / empty name and None).

**Risk and mitigation**: The prediction function and rewrite chain are separate code paths, so branch drift could make predictions inaccurate. Mitigation = pin the correspondence between “prediction == rewrite” for every branch in the test matrix (complete), then upgrade this to a source-level guard (see §8-1). **This cannot make the problem worse**: prediction is an additive field change (mapped_model changes from None to Some); it does not modify any request bytes. Even an incorrect prediction would only make a statistics field inaccurate, and the P0 test matrix prevents that.

**Acceptance**: All 13+ provider.rs prediction tests pass; a guard ensures that every new rewrite-chain branch is also added to prediction.

### 4.2 Statistics Alignment (Registrations A/B/C, In Progress)

**Goal**: Assign `requested_model` and `mapped_model` to their correct fields, eliminating definition divergence between Kiro's main path and the passthrough path (state.md W6 audit conclusion).

**Approach**:
- **Registration A (MAJOR)**: Kiro main path `requested_model` currently records the Kiro ID after converter normalization, violating the record.rs contract requiring the “client's original name.” Fix: add the `client_model` parameter to `call_api_stream`/`call_api_with_retry` (for failure records); add `requested_model = payload.model` to the four success-instrumentation sites in handlers.rs (2383/3163/3291/3980). **Both changes must be made together**. Otherwise, mixing success and failure definitions would be worse than the current state.
- **Registration B (MAJOR)**: The `overload_fallback_model` success path (provider.rs:4350) passes `CallMeta.model = fallback name`, violating the contract that “model” must be the client's original name. Fix: keep model as the original name and use `mapped_model = Some(fallback name)`.
- **Registration C (MAJOR)**: The websearch replay path `upstream_model` is always None (websearch.rs:1569, run_round discards CallMeta.mapped_model). Fix: add a mapped_model field to `WebSearchLoopSuccess` and write it in `emit_websearch_loop_usage` (handlers.rs:531).

**Risk and mitigation**:
- Coupling risk (Registration A): The four success-instrumentation sites and failure-record path are in separate files. Fixing only one side would create mixed definitions. Mitigation: acceptance tests must assert requested_model on both success and failure paths.
- Behavior-change risk (Registration B): requested_model will change from the fallback name to the original name. Queries relying on the old definition, such as frontend usage pages grouped by model, will see new keys. Mitigation: this is a contract correction; the old value was already a bug. List the change in the release notes.
- **This cannot make the problem worse**: all three changes replace incorrect fields with correct ones. The key values already fit the existing schema, with no new fields or definitions.

**Acceptance**: A guard asserts that the four success-instrumentation sites in handlers.rs and the failure path share the `payload.model` source; Registration B test (CallMeta.model remains the original name on the fallback success path); Registration C test (mapped_model is not None in replayed websearch usage).

### 4.3 Wildcard Matching (A1, Ported)

**Goal**: Support wildcard forms in model mapping, such as `gpt-*` → a specific credential, reducing the need to enumerate names individually.

**Approach** (implemented): model_mapping matching rules support wildcards and share the decision logic with the allowlist/prediction chain.

**Risk**: An overly broad wildcard could expand the rewrite scope. Mitigation: rewrite decisions remain subject to strict semantic constraints (gpt-* is not rewritten into the DeepSeek chain); wildcards affect only mapping matches and do not change the `effective_model` ecosystem gate. **This cannot make the problem worse**: A1 only expands matching capability; the decision chain is unchanged.

**Acceptance**: Tests for wildcard matches, non-matches, and boundaries (empty and all-star patterns).

### 4.4 Path-Segment Matching (A2, Ported)

**Goal**: Match model names by path segment, such as `deepseek-v4-*` segment matching, to tolerate version-number changes.

**Approach** (implemented): Split model names by `-` and support segment-level wildcards.

**Risk**: Segment wildcards could conflict with exact-alias priority. Mitigation: exact matches take priority over segment wildcards, reusing model_catalog's MatchKind precedence semantics. **This cannot make the problem worse**: the failure path is unchanged (a non-match passes through the original name and checks the allowlist against that name).

**Acceptance**: Segment-match priority tests (exact > segment wildcard > no match).

### 4.5 Test Matrix

**Goal**: Pin every correspondence among the prediction, rewrite, and recording chains in tests.

**Approach**: Use the provider.rs prediction test matrix as the foundation, add linked tests for registrations A/B/C, and create a compatibility-layer baseline matrix with columns for name, branch, and assertion. For each new consumer introduced in P1/P2, add a row to the matrix before implementing it.

**Risk**: The matrix could grow into ceremony. Mitigation: every row must correspond to a real branch (one rewrite-chain branch = one matrix row). Rows added only “for testing” are not accepted. Guard discipline follows CURRENT.md's needle rules: do not write the complete literal of the guarded code.

## 5. P1: Positive Evidence (Inspection + Observation + Normalization)

### 5.1 Automatic Upstream Model Inspection and Synchronization + Model-Aware Positive Routing (Combined Design)

**Goal**: Upgrade the “negative blacklist” into two parallel tracks: a “positive directory + negative evidence” model. Credentials whose upstream `/models` directory confirms the target model are preferred; credentials explicitly confirmed not to contain it are deprioritized; credentials without directory data retain current behavior. This naturally combines with NewAPI `channel_upstream_update` (1,106 lines) “automatic synchronization of upstream model inspection” (all model-routing items in ISSUES.md (d) and all review enhancements adopted).

**Key approach** (file/function level):

1. **Data source**: Reuse `fetch_upstream_models` (passthrough.rs:579). It already provides an intelligent candidate path (strips `/anthropic`/`/v1`, then tries candidates ordered by proximity to base), pinned-client SSRF protection, read_json_capped rate limiting, `{base}/models` and `{base}/v1/models` forms, parsing for `data[].id` / `models[]` / plain-array forms, and sorting/deduplication. **No new network code**.
2. **Three-state cache** (ported from zyphr `cached_model_support`): New module `src/kiro/model_support_cache.rs` (suggested), `HashMap<(credential_id, normalized_model), SupportState>`, `SupportState ∈ {Confirmed, Unsupported, Unknown}`.
   - Confirmed: the directory contains the target model, case-insensitively.
   - Unsupported: the directory explicitly does not contain it (zyphr semantics); **TTL 30 minutes to 1 hour** (review enhancement: do not skip forever after directory changes), on the same order as the blacklist TTL.
   - Unknown: no directory data (not inspected, inspection failed, or empty list); **must not be cached** (review enhancement: an empty list may indicate a temporary upstream failure, and caching it would turn “temporarily empty” into “model unavailable”).
   - Use the generic normalization function from §5.3 for keys (case-insensitive, with the same semantics as `effective_model`).
3. **Inspection trigger**: Background task (tokio spawn), triggered at startup and periodically; **never perform synchronous fetches on the hot selection path** (review enhancement). Singleflight: at most one in-flight inspection per credential at a time (credential-level `AtomicBool` or an “inspection in progress” set).
4. **Failure backoff** (review enhancement): Exponential backoff after consecutive failures (1 minute → 2 minutes → 4 minutes → maximum 30 minutes), reset on success. Backoff state does not affect sorting (failure = Unknown, so current sorting is preserved).
5. **Selection integration**: In `select_custom_api_inner` (token_manager.rs:3125), insert **support_rank at the front** of the sort key: Confirmed=0 (preferred), Unknown=1 (current behavior), Unsupported=2 (last, **not skipped**; incomplete directory data may cause false negatives, so deprioritizing is safer than skipping). “Allow fallback when all candidates are Unsupported” (review enhancement): candidates still remain after sorting, and the final Unsupported credential is still tried; do not return a no-credential error merely because all candidates are Unsupported.
6. **Scope**: Inspect only custom_api passthrough credentials (Kiro/ksk credentials have no `/models` semantics). **Skip credentials normalized as DeepSeek** (review enhancement, ISSUES (d) ⑤): their OpenAI-style `/models` list is not equivalent to the model set supported by the Anthropic compatibility layer, so directory data would mislead the decision.
7. **Coexistence with the blacklist**: The blacklist, as runtime negative evidence, has higher priority than the positive cache. Credentials in the blacklist are skipped directly, preserving current behavior. The positive cache only affects sorting and does not hard-filter candidates (Unsupported is deprioritized, not skipped).
8. **Integration points with NewAPI inspection** (absorbed from the channel_upstream_update design):
   - **Diff/notification**: After a successful inspection, compare the directory with the previous result and log added/removed models. Directory changes may optionally trigger notifications through the alerting channel, disabled by default. Do not actively clear the blacklist when a model is removed; the 30-minute blacklist TTL already provides self-healing.
   - **Lease**: NewAPI uses a lease to prevent duplicate inspection across instances. We run a single instance, so singleflight is equivalent and no lease complexity is needed.
   - **Synchronization semantics**: One inspection refreshes both the directory cache and the diff record. There is no second pipeline, avoiding synchronization drift.

**Risk and mitigation**:
- **Incomplete directory causes false Unsupported results**: The upstream `/models` is an advertising surface, not a guarantee. An omitted model may be supported but deprioritized. Mitigation: ① Unsupported is only deprioritized, not skipped; ② recheck automatically after a 30-minute to 1-hour TTL; ③ runtime blacklist evidence remains higher priority. **This cannot make the problem worse**: deprioritized does not mean unavailable. In the worst case, requests try a credential a few more times.
- **Inspection increases upstream load**: A four-credential pool inspected at minute-level intervals is low frequency; singleflight, backoff, and avoiding the hot path limit the load. **This cannot make the problem worse**.
- **Inserting the sort key at the front disrupts balancing**: This is an **intentional behavior change** (confirmed in review: disrupting balance is the point, because credentials confirmed to support the model should be preferred). The risk is over-concentration on Confirmed credentials. Mitigation: support_rank affects only the first dimension; all subsequent 12 key positions retain their original semantics. During observation, add a metric for the success/failure ratio of Confirmed credentials. An unusually high failure rate indicates inaccurate directory data, with the blacklist as the fallback.
- **Self-check for conflicts with new mechanisms**: The allowlist hard gate (allowed_models) is applied at the `is_entry_selectable` layer before sorting, so the inspection cache does not change allowlist semantics. Strict semantics (effective_model) belong to the rewrite layer, while inspection belongs to the selection layer; they are orthogonal. The absorption layer does not participate in selection. No conflict.
- **Self-check for definition divergence**: The inspection key is the **rewritten name** after generic normalization (§5.3), as determined by prediction, and shares its source with the P2 blacklist-key switch (§7-5). The key space is defined in P1, so the P2 switch requires no migration.

**Acceptance** (tests/guards):
- Three-state transition tests: directory contains → Confirmed; does not contain → Unsupported; no data → Unknown.
- TTL test: re-inspect after Unsupported expires.
- Empty-list cache test (upstream returns an empty array → state remains Unknown and Unsupported is not cached).
- All-candidates-Unsupported fallback test (selection still succeeds and does not return a no-credential error).
- Backoff tests (consecutive failures increase backoff; success resets it).
- Singleflight test (concurrent triggers for the same credential issue only one network request, using a mock fetch counter).
- support_rank sorting test (Confirmed < Unknown < Unsupported; blacklist hits take priority over everything).
- Test that DeepSeek-normalized credentials are not inspected.
- Guard: a comment and test for support_rank at the front of the sort key, aligned with CURRENT.md sort-key guard discipline.

**Estimated effort**: 2–3 person-days (review-adjusted, not 0.5–1).

### 5.2 Response-Model Observation (Initial/Final Declarations + Conflict Logging)

**Goal**: Collect evidence of the “model name actually served upstream.” For streaming, compare `message_start.model` (initial declaration) with the final model name and log a conflict when they differ. **Record first, bill later**: P1 observes only and changes no billing path.

**Key approach**:
- Observation points: the streaming passthrough path (where `message_start` is parsed) and the non-streaming path (the model field in the response body). Both points already parse these values: message_start is an existing streaming event branch, and the non-streaming path parses usage.
- Recording: log through `(credential_id, rewritten name sent by us, upstream initial declaration name, upstream final declaration name, conflict)` and optionally add structured fields (upstream_trace is already wired; write the model-name classification there or use a separate counter).
- Conflict detection: initial ≠ final (the upstream changed models mid-response), or initial ≠ the rewritten name we sent (the upstream overrode our name).
- **Billing isolation**: the observation path writes only logs/observability fields and **does not enter the usage source-of-truth path**. P2 §7-2 decides whether to adopt it for statistics.

**Risk and mitigation**:
- **Observation changes billing** (the primary risk): If the observation value is inadvertently written to usage, it creates a new definition split. Mitigation: structural separation. Observation writes call only `upstream_trace`/logging, and usage-instrumentation function signatures remain unchanged. A guard (§8-4) pins the separation between observation and billed paths.
- **Log noise**: Two observation log lines per request can be noisy at peak traffic. Mitigation: emit a full log only for conflicts; for non-conflicts, increment only a counter or use upstream_trace, disabled by default.
- **This cannot make the problem worse**: this only adds observation. It does not change request bytes, usage fields, or error responses.

**Acceptance**: Silent-count test for matching initial/final declarations; conflict-log test with a stream where initial ≠ final; guard separating the observation-write path from the billed path.

### 5.3 Generic Normalization Layer (FormatMatchingModelName-Style Single Function with Multiple Consumers)

**Goal**: NewAPI `FormatMatchingModelName` uses a “single function with multiple consumers” pattern: normalize once, then reuse the result for blacklist, inspection, throttling, and routing. We will port this pattern while **retaining our case-insensitive semantics** (`eq_ignore_ascii_case`, `effective_model` already have this behavior). This eliminates divergence where the same model name uses different keys in different layers.

**Key approach**:
- New function `normalize_model_key(name) -> String` (suggested location: `src/anthropic/model_catalog.rs` or the model_mapping module): lowercase + trim. **Do not strip semantic suffixes** (`[1m]`/`-thinking` represent semantic differences; merging cooldowns would cause collateral impact). This differs from `model_catalog::resolve`: resolve parses a name into the canonical kiro_id, while normalize only canonicalizes a key. They have different responsibilities and must not call each other.
- P1 consumer: inspection-cache key (§5.1).
- P2 consumers: blacklist key (§7-5) and throttling-bucket key (§7-1, if model-level dimensions are involved).
- Allowlist checks (`effective_model`) retain their current behavior, which is already case-insensitive. P2 wraps them with normalize to provide a unified entry point.

**Risk and mitigation**:
- **Regression from the new function**: Switching multiple consumers creates multiple regression surfaces. Mitigation: P1 uses it only for the new inspection cache path, with zero migration. Switch blacklist/allowlist paths in P2 together with the rewritten-name key change (§7-5), followed by one validation cycle.
- **Accidental merging of semantic suffixes**: normalize does not strip suffixes, ruling this out by design.
- **Confusion with model_catalog**: Comments must clearly distinguish normalize from resolve. A guard asserts that resolve does not call normalize, preventing key canonicalization from being inserted into alias resolution and breaking MatchKind precedence.
- **This cannot make the problem worse**: during P1, this is only a new function and a new consumer path; existing paths remain unchanged.

**Acceptance**: normalize unit tests (case, trim, suffix preservation); guard ensuring all consumers call the same function (§8-3); resolve does not call normalize.

## 6. P2: Policy Upgrades (Independent Toggle and Verification for Each Item)

### 6.1 Family Throttling Scope (sub2api A5)

**Goal**: Let model-level throttling buckets aggregate by family (model → family), so inexpensive and expensive families use separate buckets while models in the same family share a bucket.

**Approach**: Extend the throttling-bucket key from model to configurable `(scope, key)`: `model` (current behavior, default) or `family` (aggregated). Family source = the Family in `model_catalog::resolve`. Keep model as the default for zero behavior change; family is an optional toggle.

**Risk**: This overlaps in terminology with existing “family-level cascading” in the cooldown layer. Cascading handles failure cooldowns, while scope handles capacity buckets. The layers differ, but similar names can cause confusion. Mitigation: documentation and comments explicitly state “cascading = cooldown; scope = RPM bucket.” Keep the family toggle disabled by default and observe the 429 distribution when enabled. **This cannot make the problem worse**: disabled by default means current behavior and bytes remain unchanged.

**Acceptance**: Test that default model scope is unchanged; family-scope aggregation test (two models in one family share a bucket); unknown family falls back to model scope.

### 6.2 Response-Body Model-Name Write-Back (sub2api A6)

**Goal**: When P1's observed upstream model name is trusted, write it back to the `by_model` field in usage for cost attribution based on the actual service name.

**Approach**: Use P1 observation data and trust criteria: the initial and final declarations must match **and** the name must be parseable by `model_catalog::resolve` (so its multiplier can be looked up). On conflict or parse failure, retain mapped_model (the current value) and mark it. Disabled by default and configurable.

**Risk**:
- **Definition change**: by_model will change from mapped_model to the observed upstream name, potentially changing cost-accounting keys. Mitigation: the catalog parseability gate blocks unknown names; keep the feature disabled by default; when enabled, collect diff metrics for the “write-back rate.”
- Relationship to registrations A/B/C: those registrations fix bugs where the wrong name is used in a field. Write-back is a policy upgrade that replaces a predicted name with the real observed name. They are orthogonal. Enabling write-back before the registrations are complete could mask registration defects. **Dependency order: complete registrations A/B/C before enabling write-back**. This is the only cross-phase dependency and is a soft dependency: if write-back is disabled, there is no dependency.
- **This cannot make the problem worse**: disabled by default, gated by parseability, and conflicts do not write back.

**Acceptance**: Test that matching and parseable initial/final declarations write back; conflict does not write back; unknown name does not write back; disabled-by-default test.

### 6.3 Effort Embedded in Model Names (sub2api A7)

**Goal**: Let clients express effort semantics through model names, such as `claude-sonnet-4-5-effort-high` or an existing `-thinking` variant. The gateway parses the name and injects `output_config.effort`, replacing or supplementing the explicit parameter.

**Approach**: Parse a model-name suffix, such as `-effort-{low|medium|high}`, and inject the effort field. Match `native_effort_whitelist_models` (converter.rs:5267 guard, effective only for allowlisted models). **An explicit effort parameter takes precedence over the model-name suffix**. If the client supplies the parameter explicitly, use that value. Disabled by default.

**Risk**: Conflict with existing effort propagation between explicit parameters and suffixes; accidental parsing when a model name happens to contain `-effort-`. Mitigation: explicit parameter precedence, allowlist gate, and exact suffix matching rather than substring matching. Disabled by default. **This cannot make the problem worse**: disabled by default, with both an allowlist gate and explicit-parameter precedence.

**Acceptance**: Suffix parsing test; explicit-parameter precedence test; models outside the allowlist are not parsed; disabled-by-default test.

### 6.4 Enhanced Error Echoing (NewAPI ③: Group + Model Name + ErrorCode)

**Goal**: Structure error responses with a stable ErrorCode enum grouped by category and the rejected model name, so clients/frontends can make programmatic decisions without relying on message text.

**Approach**: **Add** the `error.code` field to the error response body (stable enum: `model_not_found` / `rate_limit` / `auth` / `context` / `upstream` and others, reusing existing category logic) plus `error.model` (the client's original name). **Add only; change nothing**: existing fields (type/message) remain byte-for-byte unchanged.

**Risk**:
- **Recreating frontend language coupling** (CURRENT.md recently fixed cooldownReason Chinese-language detection): ErrorCode is an enum and does not transmit prose, excluding this structurally. Frontends should switch to `error.code`.
- Client parsing compatibility: new fields are harmless to old clients because the Anthropic error schema permits additional fields. **Leaving the message text unchanged** means third parties that rely on message text are unaffected.
- **This cannot make the problem worse**: only fields are added; existing fields and messages do not change.

**Acceptance**: ErrorCode mapping tests for each group; byte-for-byte regression tests for existing error fields; guard separating the ErrorCode enum from message text (§8-5).

### 6.5 Change Blacklist Keys to Rewritten Names (sub2api B1 + Registration D)

**Goal**: Change blacklist keys from the client's original name to the **rewritten name** (sharing the source with `predict_passthrough_upstream_model`), so multiple original names with the same rewrite target share cooldown. For example, if `claude-opus-5` and `claude-opus-4-6` are both rewritten to `deepseek-v4-flash`, an upstream rejection of the latter also skips the former, avoiding a wasted retry.

**Approach**:
- Mark side: at provider.rs:1916, pass the **actual upstream name sent** to `mark_model_unsupported` (the final output of the rewrite chain, already available at the call site, so no duplicate computation).
- Select side: at the `select_custom_api` call site on the provider side, first run `predict_passthrough_upstream_model` to obtain the rewritten name and pass it as the blacklist lookup key. `is_model_blacklisted` (token_manager.rs:3328) and `mark_model_unsupported` (:3317) keep their signatures unchanged; only the **key supplied by the caller** changes.
- A guard ensures key-space consistency: the actual name sent by the mark side equals the predicted name on the select side, using the same rewrite chain. The P0 test matrix already pins “prediction == rewrite.”
- Allowlist checks continue to use `effective_model`. Mapping is intentionally excluded from selection prediction, as documented in the existing design. Blacklist and allowlist key spaces intentionally differ: blacklist = negative cooldown, using the final name for accuracy; allowlist = authorization filtering, using the ecosystem name for clarity. Each remains internally consistent.

**Risk**:
- **Behavior change**: Original names with the same rewrite target share cooldown. This is the purpose, avoiding wasted retries, but it means one original name may be temporarily delayed by a sibling's failure. Mitigation: the 30-minute TTL automatically re-enables it. This is negative cooldown; it can only reduce incorrect retries, not increase them.
- **Key mismatch fallback**: If prediction drifts from the rewrite chain, blacklist lookups will all miss, falling back to “no blacklist” behavior, which is more permissive than the current state rather than stricter. Mitigation: the P0 test matrix and the §8-1 guard provide two layers of protection.
- **Self-check for conflicts with new mechanisms**: This does not affect the allowlist hard gate, because they are different layers. It does not affect strict semantics, because rewrite decisions are unchanged and only the key changes. It does not affect the absorption layer, which has no interaction.
- **This cannot make the problem worse**: the worst case is that blacklist protection falls back to current behavior, causing a few extra retries within 30 minutes, not a permanent regression. Guard tests also catch drift.

**Acceptance**: Test that two original names with the same rewrite target share cooldown (mark with name A → select with name B, both sharing the same rewrite target); test that different rewrite targets do not affect each other; guard for mark/select key-space consistency (§8-2).

## 7. Explicitly Out of Scope (With Reasons)

| Item                              | Source         | Reason for exclusion                                                                                                                                                                                                                                                                                                                                          |
|-----------------------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Chained mapping + cycle detection | NewAPI         | Our model_mapping uses **single-hop resolution** (A→B in one step, with no multi-hop expansion). Chained mapping adds cycle-detection complexity, while real use cases such as direct name → proxy name are fully covered by one hop. Add it only if a genuine multi-hop requirement appears; the detection cost will remain manageable then.                 |
| Four-track billing                | sub2api        | sub2api's channel concept (four tracks for channel-based pricing, throttling, and accounting) does not match our architecture. We have no channel entity; the credential pool and model_catalog multipliers already cover cost attribution. A direct port would introduce a pseudo-channel layer with no benefit.                                             |
| OAuth vendor-prefix blacklist     | NewAPI         | There is no OAuth Codex upstream (the four production credentials are all custom_api passthrough credentials, with ksk planned for the future). A prefix blacklist protects against OAuth vendors adding prefixes to model names, a form of upstream we do not have.                                                                                          |
| Composite alias routing           | NewAPI/sub2api | ModelSpec includes owned_by/family, but we do not perform family-based composite routing. That would conflict with allowlist hard-gate semantics: the allowlist is explicit authorization, while composite routing is implicit inference. Selection already has a 12-position key and positive routing in P1, so composite routing adds no independent value. |

## 8. Guard Plan (Source Level)

| # | Guard                                              | Content                                                                                                                                                                                                          | Protects against                                                                                  |
|---|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1 | Prediction and rewriting share one function        | `predict_passthrough_upstream_model` corresponds branch by branch with the forward rewrite chain (pinned by the test matrix and guard comments); every new rewrite-chain branch must also be added to prediction | Prediction drift → inaccurate statistics / P2 blacklist-key misses                                |
| 2 | Inspection and blacklist share a source            | Inspection-cache keys, blacklist keys (P2), and allowlist checks share the same “rewritten name + normalize_model_key” key space; actual name sent by mark equals predicted name from select                     | Two evidence layers using different definitions → divergent selection criteria                    |
| 3 | One normalization function with multiple consumers | Every consumer (inspection cache/blacklist/throttling bucket) calls the same `normalize_model_key`; `model_catalog::resolve` does not call normalize                                                             | Each layer implements its own lowercase conversion → key-space drift                              |
| 4 | Observation does not change billing                | Response-model observation writes only logs/observability fields; the usage-instrumentation function signature remains unchanged                                                                                 | Observation accidentally entering usage → a new definition split, the primary risk of this design |
| 5 | ErrorCode enum is separate from message text       | Error echo `error.code` is an enum constant decoupled from message text; frontends use only the enum for decisions                                                                                               | Recreated language coupling, as with the cooldownReason lesson                                    |
| 6 | Empty lists are not cached                         | An empty inspection result leaves the state Unknown                                                                                                                                                              | A temporary upstream failure becoming permanently “model unavailable”                             |
| 7 | Allow fallback when all candidates are Unsupported | Selection does not return a no-credential error when all candidates are Unsupported                                                                                                                              | Directory false negatives causing service interruption                                            |
| 8 | support_rank is first in the sort key              | support_rank is inserted at the front; the semantics of the remaining 12 key positions do not change, following CURRENT.md sort-key guard discipline                                                             | Positive routing silently changing existing sort semantics                                        |

Guard discipline follows CURRENT.md: construct needles at runtime, do not write the complete literal of guarded code in test sections, and truncate include_str with `#[cfg(test)]`.

## 9. Self-Review Conclusions

**Conflict check with existing mechanisms**:
- Blacklist: P1 positive cache coexists with the blacklist, with the blacklist taking priority. P2 changes the key without changing the structure. No conflict.
- Allowlist hard gate: the `is_entry_selectable` layer runs before sorting. Inspection caches and P1/P2 do not touch this layer. No conflict.
- Strict semantics: the `effective_model` implementation remains unchanged. All new paths use it or its same-source function, prediction, as the key source. No conflict.
- Absorption layer: it does not participate in selection or the model-name path. All designs have zero interaction with it. No conflict.

**New definition-split check**: Each of the three semantics has one authoritative function (§1 table). All new consumers, including the inspection cache, observation records, error echoing, and blacklist keys, point to existing authoritative functions. The only new function, `normalize_model_key`, performs pure key normalization. It is used only in the new P1 path and validated once when switched in P2. The observation path (P1-2) is structurally separate from the billing path (guard #4), which is the highest-risk split point. It has two safeguards: the function signature remains unchanged and a guard enforces separation.

**Verifiability check**: Every item has tests or guards in its acceptance criteria (§5/§6 list them individually). Intentional behavior changes, including support_rank insertion and shared blacklist keys, are explicitly identified and accompanied by arguments that they cannot make the problem worse. Every P2 item is disabled by default or leaves bytes unchanged by default, and can be toggled and rolled back independently.

**Cross-phase dependencies**: There is only one soft dependency: §6.2 write-back depends on registrations A/B/C being complete, otherwise it could mask a field bug. All other phases are fully independent. The soft dependency is handled through “disabled by default + dependency-side checks” and is not a hard blocker.

**Remaining risks (disclosed plainly)**: ① The P1 inspection directory is an advertising surface, not a guarantee. Unsupported deprioritization depends on the upstream list being complete, so the production observation period must monitor the failure rate of Confirmed credentials; ② disrupting balance through support_rank is intentional and requires real-traffic validation of its benefits; ③ the A7 effort suffix depends on upstream testing (native_thinking_effort_enabled has not yet been validated in production), so it remains disabled by default until tested.
