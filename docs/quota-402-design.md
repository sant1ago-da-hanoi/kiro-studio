# QUOTA_EXHAUSTED_ALL → 402 Refactoring Design (Research Conclusions)

> **2026-08-22: Completed (Wave G / public v1.2.0).** 402 + `billing_error` full-pool quota output is now in the active code.
> The “Implementation status: Not implemented” text below is from the 2026-08-15 research draft and does not mean the work is incomplete. Related `.opencode/ISSUES.md (d)` has been superseded.
> Related: `.opencode/ISSUES.md (d)` “QUOTA_EXHAUSTED_ALL→402 (k2cc)” entry. This entry originally recorded “bind to the cross-month recovery decision.”
> Cross-month recovery is complete (W5, token_manager.rs:6445-6500). This document evaluates the accompanying 402 changes.
> The criteria are semantically equivalent (ISSUES wording): our `quota_exhausted_all=1` and k2cc `QUOTA_EXHAUSTED_ALL_MARKER` are semantically identical
> (both are machine markers for “100% confirmed quota exhaustion within the scope”).

## 1. Current state: What quota exhaustion maps to

### 1.1 Criteria chain (four stages from upstream to client)

**① Endpoint-layer criteria** (`src/kiro/endpoint/mod.rs:325-347`)

```rust
const QUOTA_EXHAUSTED_REASONS: &[&str] =
    &["MONTHLY_REQUEST_COUNT", "OVERAGE_REQUEST_LIMIT_EXCEEDED"];
```

`default_is_monthly_request_limit` recognizes the top-level `reason` and nested `error.reason` literals, with substring fallback.
**Status codes are intentionally not required**: upstream testing (2026-08-05, six-hour window) recorded **0** instances of `402` and **564** instances of `400 + OVERAGE_REQUEST_LIMIT_EXCEEDED`.
Upstream has switched from 402 to 400 to represent quota exhaustion. The source guard `quota_exhausted_must_not_be_gated_on_status_code`
(provider.rs:5089) enforces that quota detection **must not be gated by `status == 402`**.

**② Provider-layer handling** (`src/kiro/provider.rs:3501-3542`, before the generic 400 branch)

- When `is_monthly_request_limit` matches → `report_quota_exhausted` (disable the account + record `quota_exhausted_at` + persist) → continue with the next account
- **If the last account is also exhausted, `!has_available`** → bail with an explicit marker:

```rust
"{} API 请求失败（所有凭据已用尽）quota_exhausted_all=1: {} {}"
```

(provider.rs:3528. The marker is emitted only for `has_available == false`. This was finalized on 2026-08-10; a bare string cannot impersonate it. Test
`quota_exhausted_all_marker_distinguishes_pool_wide_from_single_credential` enforces this.)

**③ Absorption-layer classification** (`src/anthropic/handlers.rs:1466 absorb_class_of`)

The `quota_exhausted_all=1` string is **inherently non-absorbable**: the bail string contains neither `retry_after_secs=` nor
`USER_REQUEST_RATE_EXCEEDED`/`Too many requests` (the criterion is case-sensitive, and the status Display value `Too Many Requests`
does not match lowercase m), nor `temporarily is suspended` → `absorb_class_of` records `None` → propagates upward.
Retrying quota exhaustion is pointless. The existing behavior is correct, and **the absorption layer does not need to change** (see §3.3).

**④ HTTP-layer translation** (`src/anthropic/handlers.rs:1086-1182 translate_quota_subscription`,
through the `translate_upstream_error` chain, ultimately called by branch 10 of `map_provider_error:1539`)

| Branch                                  | Criteria                                                            | Current status code | error_type         | Retry-After |
|-----------------------------------------|---------------------------------------------------------------------|---------------------|--------------------|-------------|
| Full-pool quota exhausted               | `quota_exhausted_all=1` (handlers.rs:1110-1117)                     | **429**             | `rate_limit_error` | None        |
| Single-account/unknown-scope quota      | Bare string `MONTHLY_REQUEST_COUNT`/`QUOTA` (handlers.rs:1128-1135) | **429**             | `rate_limit_error` | None        |
| Subscription does not cover the request | `subscription_unsupported=1` (handlers.rs:1093)                     | 404                 | `not_found_error`  | None        |
| Model capacity                          | `MODEL_TEMPORARILY_UNAVAILABLE`/`INSUFFICIENT_MODEL_CAPACITY`       | 503                 | `overloaded_error` | None        |

Quota-related 429 responses **intentionally omit Retry-After**. The `is_upstream_rate_limited` criterion comment in handlers.rs:932-933 says: “Although this is also 429, it should not include
Retry-After. The client must wait for the next billing cycle; providing seconds would encourage it to repeatedly hit disabled accounts.” Test `test_quota_exhausted_stays_429_without_retry_after`
at handlers.rs:5339 enforces this.

### 1.2 Current forms (the two outputs the change must cover)

- **Form a (primary path)**: An account is available in the pool → accounts are tried one by one → all fail → `quota_exhausted_all=1` bail → **429 without Retry-After**
- **Form b (secondary path)**: All accounts are already disabled when the request arrives (persistent month-end state) → `acquire_context` lazy recovery (W5, guaranteed to fail within the current month) →
  NoCandidate bail (token_manager.rs:5103) `"所有凭据均已禁用（0/N）pool_permanently_exhausted=1 retry_after_secs=10"`
  → `map_provider_error` full-pool cooldown branch (handlers.rs:1678) → **429 + Retry-After=10** → the client backs off and retries every 10 seconds until the next month.

**The bail string for form b has no quota marker.** If only form a is changed, persistent month-end requests will continue through the 429 loop, so the 402 goal of “making the client stop”
will be only half achieved. k2cc uses `describe_unavailable` (a decomposed reason string plus a marker when all accounts are quota-exhausted) to cover the equivalent case.

### 1.3 Current messages

- Full pool: `"Monthly request quota exhausted (all credentials in the pool). Troubleshooting: ① Check each credential's usage in the dashboard; ② wait for the quota cycle to reset; ③ add new credentials to the pool."`
- Single-account fallback: `"Request quota exhausted. Troubleshooting: ① Check each credential's usage in the dashboard and switch to an account with remaining quota; ② wait for the quota cycle to reset; ③ add new credentials to the pool."`

## 2. Client behavior with 402 (empirical/source-level evidence)

### 2.1 Official Anthropic semantics: 402 = billing_error (important)

Official error table: [platform.claude.com/docs/en/api/errors](https://platform.claude.com/docs/en/api/errors)
**402 - `billing_error`: There's an issue with your billing or payment information.**
→ 402 is a **valid** status code in the Anthropic protocol. Claude Code and the SDK recognize it; it is not an unknown code. Borrowed semantics (as used by k2cc):
“Upstream account quota exhausted” ≈ “billing issue.” The client stops retrying, which is the intended behavior.

### 2.2 anthropic-sdk-typescript (embedded in Claude Code, source evidence)

`src/client.ts shouldRetry` (GitHub anthropics/anthropic-sdk-typescript): the retry set is 408 / 409 / 429 / **status >= 500**;
**402 is not retried** (falls through to return false). For 402, the SDK generates a `BillingError` type, with the message taken from the response body `error.message`
(so we control the wording). Claude Code behavior: **it stops the request immediately after receiving 402 and does not automatically back off and retry**, then displays the error message.

### 2.3 opencode (source evidence)

`packages/opencode/src/session/retry.ts retryable()`:
- `!isRetryable && status < 500 && !matchesRetryableMessage(...)` → not retried
- Matching patterns: `/429|500|502|503|504|524/i`, rate-limit classes, overloaded, and timeout classes. **402 matches none of these**, and our 402 message contains none of those terms → **not retried; the error is displayed directly**.
- Note: opencode displays a subscription prompt when the response body contains `FreeUsageLimitError`/`GoUsageLimitError`. We will not use these terms, so the prompt will not be triggered.

### 2.4 curl / generic HTTP clients

No automatic retry occurs unless explicitly configured in a script. The 402 response has no cache headers. The dynamically generated error body will not be cached as a 4xx response.

### 2.5 Our downstream custom client, sub2api (local source evidence)

- `openai_gateway_grok_405_test.go:20`: failoverCodes = {401, **402**, 403, 405, 429, 529, 500, 502, 503, 504}. **402 triggers account-level failover and cooldown** (`TestResponsesGrok402FailoverCooldown`: accounts receiving 402 enter cooldown and are excluded).
- If all sub2api upstream accounts return 402 → sub2api applies its own terminal mapping. `billingErrorDetails` is sub2api’s mapping for **its own user quota**, unrelated to consuming an upstream 402. Its semantics are “quota → 429 + RA so the SDK backs off,” because its quota uses a short window and differs from Kiro’s monthly quota model. **There is no need to align with sub2api.**
- **Conclusion for sub2api**: Receiving our 402 causes account switching and cooldown, which is correct. What the end user sees depends on sub2api’s mapping after all accounts fail. This is tracked on the sub2api side and is outside this change.

### 2.6 External kiro_shield.py (production path: Caddy → shield → KiroStudio)

`RETRYABLE={429,500,502,503,504}`: **4xx responses are not retried** (CLAUDE.md:244), so 402 is passed through without retry. ✓ This does not interfere with the existing “absorption-layer 503 load-bearing message” behavior. 402 contains no `COOLING_MARKERS` term and will not be misclassified by shield as cool/auth; it is not an absorption-layer condition in the first place.

### 2.7 k2cc empirical behavior

k2cc v2.9.6: `QUOTA_EXHAUSTED_ALL_MARKER` (token_manager.rs:812, emitted when the entire quota is exhausted) →
`map_provider_error_with_context` top-level 402 branch (**before** 429, handlers.rs:121-133, error type `quota_exceeded_error`) plus two guard tests:
- `test_map_provider_error_quota_marker_returns_402` (marker → 402)
- `test_map_provider_error_mixed_marker_and_429_prefers_402` (**H2 regression: the 402 branch must precede the 429 branch so mixed strings are not claimed by 429 first**)
- `test_map_provider_error_bare_monthly_request_count_does_not_trigger_402` (H1 regression: bare strings do not produce 402)
k2cc’s cross-month recovery documentation calls the cost “one 402 only”: 402 makes the client stop → the first request after the month changes triggers recovery → succeeds.
k2cc has not published quantitative data on the effect of 402. Source code and tests are the evidence for behavior.

## 3. Changes

### 3.1 Primary path: add a 402 branch to map_provider_error

**Location**: Inside `src/anthropic/handlers.rs` `map_provider_error`, after the `ABSORB_BUDGET_EXHAUSTED_MARKER` branch
(:1596) and before `inbound_admission_timeout` (:1635).

Reasons:
1. **It must precede full-pool cooldown (`parse_retry_after_secs` :1678)**. After form b is changed (§3.3), the quota bail string **will contain** `retry_after_secs=10`. If the order is reversed, the request will be handled by 429 + RA and 402 will be ineffective.
2. **It must precede `is_upstream_rate_limited` (:1730)**. Lesson from k2cc H2: a mixed string (429 text + quota marker) must not be claimed by the rate-limit branch first. Form a currently contains no rate-limit text, but this is a defensive contract enforced by a guard.
3. **It must precede `is_upstream_temporarily_suspended` (:1759)** for the same reason, preventing future mixed-string regressions.
4. Place it after the absorb branch: quota bails and absorb markers are mutually exclusive (different bail strings), and the existing absorb guard
   `absorb_exhausted_branch_is_first_in_map_provider_error` (:5843) must retain its semantics.

**New branch content** (recognize only the explicit marker, following the k2cc pattern):

```rust
if err_str.contains("quota_exhausted_all=1") {
    return (
        StatusCode::PAYMENT_REQUIRED,
        Json(ErrorResponse::new(
            "billing_error",
            "号池内所有凭据的月度请求配额均已耗尽（当月内不可恢复）。\
             排障：①面板查看各凭据用量；②等待配额周期重置——跨月后自动恢复，无需人工介入；\
             ③为号池补充新凭据可立即恢复。",
        )),
    ).into_response();
}
```

Key points:
- Use **`billing_error`** for error_type (the official Anthropic 402 semantics; the SDK generates BillingError). k2cc’s custom `quota_exceeded_error` is not an official type and will not be adopted.
- **Do not include Retry-After**. Including it would encourage the client to back off and retry, contrary to the “stop” goal. This is consistent with the existing quota-related 429 responses without RA.
- The message must explicitly state “**automatically restored after the month changes**.” The W5 recovery mechanism is live, and the 402 message must communicate how 402 works with cross-month recovery.

**Also update the quota_exhausted_all=1 branch in translate_quota_subscription** (handlers.rs:1110-1117):
change it to return 402 as well, keeping the two locations consistent and preventing silent regression if someone later moves the top-level branch. The bare-string branch (:1128) **remains 429**.
The bare-string semantics are “single account/unknown scope.” 402 must be used only for “full-pool exhaustion confirmed,” matching the k2cc H1 constraint.

### 3.2 Ordering guards (add two tests, equivalent to k2cc H2)

- Source-level guard: the `quota_exhausted_all=1` branch must precede `parse_retry_after_secs` / `is_upstream_rate_limited` /
  `is_upstream_temporarily_suspended`. Reuse the style of `absorb_exhausted_branch_is_first_in_map_provider_error`,
  with the needle constructed at runtime to avoid include_str! self-matching.
- Runtime guard: mixed error string `"429 Too Many Requests … quota_exhausted_all=1"` → assert 402.

### 3.3 Form b: mark full-pool quota exhaustion for NoCandidate (token_manager.rs)

**Change**: In the NoCandidate all-disabled branch of `src/kiro/token_manager.rs` (:5103, the location containing `pool_permanently_exhausted=1`),
before bailing, check whether “all disabled-account reasons on the Kiro path are QuotaExceeded.” If so, append the `quota_exhausted_all=1` marker:

```rust
// Add helper (available while entries is locked):
fn all_kiro_quota_exhausted(&self) -> bool {
    let entries = self.entries.lock();
    let kiro: Vec<_> = entries.iter()
        .filter(|e| !e.credentials.is_custom_api_credential())
        .collect();
    !kiro.is_empty()
        && kiro.iter().all(|e| {
            e.disabled && e.disabled_reason == Some(DisabledReason::QuotaExceeded)
        })
}
// Change the bail string to:
"所有凭据均已禁用（0/{}）quota_exhausted_all=1 pool_permanently_exhausted=1 retry_after_secs={}"
```

Key points and boundaries:
- **Change only :5103.** The :5097 branch (`any_healable=true`) is not involved. When the entire pool is QuotaExceeded, there are no enabled custom_api accounts,
  and QuotaExceeded is not included in `is_self_healable_reason`
  (:1726, which recognizes only TooManyFailures/SuspiciousActivityAuto/TooManyRefreshFailures)
  → any_healable is always false → execution always reaches :5103. The :5198 refresh-failure path is not involved. Refresh failures disable accounts for
  TooManyRefreshFailures/InvalidRefreshToken, not QuotaExceeded. The :4642 token-acquisition-exhaustion path is not involved. When the entire pool is disabled,
  select returns None immediately and does not reach attempt exhaustion.
- In mixed custom_api scenarios (:5088 branch, all Kiro accounts are quota-exhausted but an enabled external account remains), retain the current 429 behavior. Those requests generally already use the passthrough path
  (custom_api is routed first); a bail means passthrough also failed, so 429 is reasonable.
- Keep `pool_permanently_exhausted=1` in the marker string as well: the absorption layer must remain unable to absorb it. `absorb_class_of` first recognizes
  `pool_permanently_exhausted=1` and returns None, before retry_after_secs (:1478). The two markers coexist without conflict.

**No absorption-layer changes** (key argument): quota errors are currently inherently non-absorbable (§1.1③). After the change, the form b string contains two markers,
and the `absorb_class_of` `pool_permanently_exhausted=1` branch (:1478) still rejects it first. 402 does not need to and should not enter the absorption layer.
Retrying quota exhaustion within the 45-second budget of a single request is pointless. The existing “non-absorbable” behavior is correct. Add a test to pin this down:
`absorb_class_of(form a string) == None` (there is currently no such test; the behavior is structural and worth making explicit).

### 3.4 Cross-month recovery support (no code changes, verify the relationship)

- W5 `recover_expired_quota_disables` (token_manager.rs:6445-6503) lazy trigger points: startup + `acquire_context` no candidate
  (:4686-4691). **402 makes the client stop → zero requests during the month → zero probing cost**. Under the current form b, the client retries every 10 seconds and continues harassing the service for the entire month.
- First request after the month changes: acquire_context finds no candidate → lazy recovery → account revived → request succeeds. **The “402 stop → automatically return to the pool next month” flow works as designed**
  (equivalent to k2cc’s “one 402 only”).
- Known window: During the 12-hour early-month buffer (:6453, covering western time zones), cross-month recovery is blocked. The client receives 402 → stops → the user tries again after 12 hours and succeeds.
  This is an intentional conservative design. Delaying recovery is preferable to restoring too early, hitting the quota again, and disabling the account with the current month’s timestamp. Under 402 semantics, this adds no cost; the request would fail with 429 as well.
- The 402 branch **does not include Retry-After**, which also matches the recovery schedule. The 12-hour buffer is not a “wait a few seconds” condition; providing seconds would be misleading.

### 3.5 Passthrough path (no code changes)

The passthrough pool (custom_api) already handles upstream 402 as QuotaExhausted (provider.rs:1863) and passes through the error body unchanged (M7).
**Upstream 402 already reaches the client as 402.** After the Kiro-path change, both paths will have consistent 402 semantics (“quota/balance exhausted”), which is an additional benefit. No passthrough changes are needed.

## 4. Risks

| Risk                                                                                                                                                      | Assessment                                                                                                                                                                                                           | Mitigation                                                                                                                                                            |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Client caches 402 as a permanent 4xx error                                                                                                                | **Not applicable**: the error response has no cache headers, and curl/proxies do not cache 4xx error bodies. anthropic-sdk’s shouldRetry returns false for 402 to mean “do not retry automatically,” not “cache it.” | None required                                                                                                                                                         |
| Client displays a “billing issue,” alarming users (OpenClaw-like behavior: displays a depleted-balance warning and stops requests, openclaw issue #30484) | **Possible**, but our main clients (Claude Code / opencode / sub2api) all stop correctly. Claude Code displays our message.                                                                                          | State “account-pool quota exhausted / automatically restored after the month changes” in the message so users do not mistake it for a problem with their own billing. |
| opencode’s subscription prompt (FreeUsageLimitError/GoUsageLimitError) is triggered incorrectly                                                           | Not applicable: the response body contains neither term.                                                                                                                                                             | None required                                                                                                                                                         |
| A mixed string is claimed by the preceding 429 branch, silently disabling 402                                                                             | Form a currently contains no rate-limit text, but the changed form b will contain retry_after_secs.                                                                                                                  | Pin the location in §3.1 and the guard in §3.2 (equivalent to k2cc H2).                                                                                               |
| A bare string is incorrectly mapped to 402 (single-account exhaustion presented as full-pool exhaustion)                                                  | The criterion recognizes only `quota_exhausted_all=1` emitted by the provider after `!has_available` is confirmed. Bare strings remain 429.                                                                          | Existing finalization test + new test equivalent to H1.                                                                                                               |
| Terminal mapping after all sub2api accounts return 402                                                                                                    | This is sub2api behavior and outside this repository. 402 is already in its failoverCodes, which is correct.                                                                                                         | Track on the sub2api side (verify terminal mapping after all accounts fail).                                                                                          |
| An unusual status code outside 404/429 confuses some clients                                                                                              | 402 is part of Anthropic’s official error table (billing_error), not an unusual code.                                                                                                                                | Document it                                                                                                                                                           |
| 402 causes false-positive monitoring/alerts                                                                                                               | Gateway internal alerts do not depend on HTTP status codes. Quota disabling already has the `credential_disabled` alert (token_manager.rs:6379).                                                                     | None required                                                                                                                                                         |
| Frontend panel relies on 429 for detection                                                                                                                | The panel consumes the admin API (cooldownReason, etc.), not messages API error codes.                                                                                                                               | No impact                                                                                                                                                             |

## 5. Conclusion

**Proceed conditionally (recommended)**: Cross-month recovery is live (W5), and 402 is the accompanying “stop” signal. Under the current behavior (429 without RA + form b 429+RA),
the client continuously backs off and retries during the month. In the month-end form b, it retries every 10 seconds. After the change, there are no requests during the month and the account automatically returns to the pool after the month changes. The criteria are semantically equivalent
(`quota_exhausted_all=1` versus the k2cc marker), and the main clients (Claude Code SDK / opencode / sub2api / kiro_shield) all
“do not retry 402 or handle it correctly.” Risk is controllable. **Not proceeding** would also preserve a functional system. Client-side retrying costs the gateway nothing upstream, but creates noise for customers.
Therefore, proceed conditionally: first confirm that the main traffic consists of Claude Code and opencode, which stop correctly, and accept the user-perception cost of displaying 402 as a
billing error.

### Change list (file and line level)

| # | File                      | Change                                                                                                                                                                                                                         | Effort    |
|---|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 1 | src/anthropic/handlers.rs | Add a 402 branch at `map_provider_error` (after :1596 and before :1635), recognizing `quota_exhausted_all=1` → 402 with `billing_error` and no Retry-After. Message includes “automatically restored after the month changes.” | ~15 lines |
| 2 | src/anthropic/handlers.rs | Change the `quota_exhausted_all=1` branch of `translate_quota_subscription` (:1110-1117) from 429 to 402 for consistency. Keep the bare-string branch (:1128) at 429.                                                          | ~5 lines  |
| 3 | src/kiro/token_manager.rs | Before the NoCandidate all-disabled branch (:5103), add the `all_kiro_quota_exhausted` helper and append the marker to the bail string.                                                                                        | ~25 lines |
| 4 | Tests                     | See below                                                                                                                                                                                                                      | ~8 tests  |

### Test strategy

1. `test_map_provider_error_quota_marker_returns_402` (equivalent to k2cc: form a string → 402)
2. `test_map_provider_error_mixed_marker_and_429_prefers_402` (equivalent to k2cc H2: mixed string → 402)
3. `test_bare_monthly_request_count_stays_429` (equivalent to k2cc H1: bare string does not produce 402)
4. 402 response assertions: error_type=billing_error, no Retry-After header
5. Source guard: the 402 branch must precede `parse_retry_after_secs` / `is_upstream_rate_limited` / `is_upstream_temporarily_suspended`
6. token_manager-level test: NoCandidate bail for a full-pool QuotaExceeded case contains `quota_exhausted_all=1`, plus a counterexample where a full-pool AccountSuspended case does not
7. `absorb_class_of(form a string) == None` (pin quota errors as non-absorbable)
8. **Update existing tests**: `test_quota_exhausted_stays_429_without_retry_after` (:5339) and
   `test_translate_quota_exhausted` (:6208). The quota_exhausted_all=1 semantics change from 429 to 402, so their assertions must change accordingly.
   Preserve the portions that assert the unchanged bare-string 429 semantics.

### Self-review (compatibility analysis)

- **Cross-month recovery compatibility**: Lazy recovery occurs in acquire_context, earlier than HTTP translation, so the 402 branch does not affect its trigger. 402 causes the client to stop → zero requests during the month → recovery on the first request after the month changes. Stopping with 402 during the 12-hour buffer adds no cost.
- **Absorption-layer compatibility**: Quota errors are structurally non-absorbable. The form b string retains `pool_permanently_exhausted=1`, and `absorb_class_of` rejects it first. The 402 branch comes after the absorb-marker branch and does not break the `absorb_exhausted_branch_is_first_in_map_provider_error` guard. That guard constrains only the relative order of the absorb branch and later branches.
- **Error-translation guard compatibility**: The new guards constrain only “402 before rate-limit/cooldown detection.” They do not conflict with existing guards (absorb first, quota detection not gated by status code, rate-limit handling must not swallow quota errors). `quota_exhausted_must_not_be_gated_on_status_code` (provider.rs:5089) is unaffected. That guard constrains **upstream detection** (it must not be gated on 402), whereas this change affects **gateway output** (emit 402 after confirming full-pool exhaustion). The directions differ and do not overlap.
- **Passthrough-path compatibility**: Passthrough 402 responses remain unchanged. The new Kiro-path 402 makes the semantics consistent across both paths.
- **kiro_shield compatibility**: 4xx responses are not retried, so 402 is passed through directly.
