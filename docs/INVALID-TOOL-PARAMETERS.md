# Permanently Fixing Claude Code’s `Invalid tool parameters`

> One of KiroStudio’s signature fixes. Competitors (`kiro2api` / `kiro-gateway`) do not address this layer.

Claude Code frequently reports **`Invalid tool parameters`** when calling tools, or renders tool parameters as
`{"__unparsedToolInput": …}`, causing the tool call to fail. At the gateway layer, KiroStudio **permanently fixes** one major category of these failures and provides explicit fallback behavior and observability for another. This article explains **two different root causes**. They look similar and are often confused, but one can be fixed by a gateway while the other is architecturally outside a gateway’s reach.

---

## First, distinguish the three layers (critical)

|                              | **Bug A: Invalid parameter content (gateway can fix ✅)**                                      | **Bug B: Invalid call envelope (gateway cannot fix ❌)**                                                                                    | **Bug C: Missing required field (implemented; must validate in Kiro form ✅)**                                  |
|------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Where it is broken           | The **content** of `partial_json` in a `tool_use` event is invalid                             | The tool-call **envelope** itself (the `antml:` prefix / tag) is malformed in the model output                                              | The block exists and the **JSON is completely valid**, but a field from the schema’s `required` list is missing |
| Typical causes               | Invalid JSON escapes such as `\U`, raw control characters, upstream truncation, or lost frames | A high density of multibyte characters (Chinese/Japanese) immediately adjacent to the tool tag causes the model to omit the `antml:` prefix | The model omits a required parameter when generating `tool_use` (wrong key name or missing key)                 |
| Symptom                      | The downstream service reports `Invalid tool parameters`                                       | The entire tool call is displayed as **plain text** and is not executed                                                                     | The client reports `The required parameter 'X' is missing` (for example, `command` is missing from Bash)        |
| Is there a `tool_use` event? | **Yes**. The gateway can access and repair the content                                         | **No**. The model outputs `<invoke>` as text, so there is nothing to repair                                                                 | **Yes**, and the JSON parses normally                                                                           |
| Official issue               | #20015 / #29715 / #69522, etc.                                                                 | **#70544** (not-planned)                                                                                                                    | —                                                                                                               |
| Who fixes it                 | **KiroStudio has permanently fixed it**                                                        | The model/client side; it cannot be fixed at the gateway architecture level                                                                 | **KiroStudio has implemented it** (2026-08-21: `required` in Kiro form, before outbound conversion)             |

In short: **A gateway can fix only cases where a `tool_use` block has already been produced (Bugs A and C).**
If the model does not output a `tool_use` block at all and outputs the entire tool call as text (Bug B), the gateway has no tool event to intercept. That is a model/client defect.

> ⚠️ Common misdiagnosis: When you see “the AI’s tool call turned into text and was not executed” in a **conversation full of Chinese**, that is Bug B
> (#70544), **not a failed KiroStudio fix**. It occurs on the model/client side and happens the same way whether or not KiroStudio is in the request path. To verify KiroStudio’s fix, test Bug A (see “How to verify” below).

### Bug C: Missing `required` field (identified on 2026-08-10; validation policy fixed on 2026-08-21)

`{"description":"..."}` is missing `command`. This is **completely valid JSON**, so:
- `tool_repair_json` (which repairs JSON syntax) **cannot fix it**: the JSON is not malformed.
- `tool_truncation_recovery` (which repairs truncation) **cannot fix it**: nothing was truncated.

Using `tools[].input_schema.required` from the client request, the gateway performs presence validation on **Kiro-form** parameters under `tool_stream_align_failure` (enabled by default). If a field is missing, it marks the input as `INVALID_TOOL_INPUT` and **does not send** that `partial_json`, causing the client to retry the entire turn. It does not mark the session number as failed.

**Strict policy (2026-08-21 P0-1)**: The keys in `tool_required_fields` and the names in `required` are the Kiro-form names sent to the model (`fs_write` / `path` + `text`). Validation must occur **before** `map_tool_input_from_kiro`. If the input is first converted back to `file_path`/`content` and then checked against `path`/`text`, the default configuration will incorrectly reject Write/Edit/Read/Glob/Grep/LS.
`fail_bug_c_if_missing` is applied in both the stop branch and the truncation fallback. `flush_tool_input` no longer handles Bug C.
Named regressions: `bug_c_mapped_builtin_tools_complete_kiro_params_do_not_fail`,
`bug_c_bash_missing_command_still_fails`.

> 2026-08-23 **v1.2.1**: Reorganized misses no longer send an empty `tool_use`; empty `assembled` is treated as `{}`; websearch accepts `web_search` or `WebSearch`. v1.2.0 still uses the P0-1 stop policy.

---

## Bug A: Why the client reports an error instead of repairing the input

A line-by-line inspection of the Claude Code client source (2.1.207) confirms that after receiving accumulated `partial_json`, the client **calls `JSON.parse` directly and performs no repair** (it only strips the BOM). If parsing fails, it wraps the result as
`{__unparsedToolInput:{raw,len}}` and renders `Invalid tool parameters`. The client source explicitly lists three causes:

1. **An unescaped backslash**, such as the Windows path `C:\Users` (`\U` is an invalid JSON escape).
2. **An unescaped control character**, such as a literal newline or tab inside a string value.
3. **Truncated output**, where the stream ends prematurely and lacks a closing `"` / `}` / `]`, or a `\uXXXX` escape is only partially emitted.

The corresponding official issues (#20015 / #29715 / #69522 …) are all **Open / not-planned**. The official implementation will not fix them.
When these requests pass through KiroStudio, we repair the invalid JSON **before sending it to the client**, allowing the client to parse it successfully.

---

## KiroStudio’s repair layers (`src/anthropic/stream.rs`)

Four processing layers provide fallbacks from permanent repair to observability:

### ④ JSON repair layer `repair_tool_json` (enabled by default, strictly additive)

Two repair stages intervene **only after `serde_json::from_str` has already failed**:

1. **Character-level** `repair_json_char_level`: A state-machine scan that repairs only invalid escapes inside **string literals**
   (`\U`/`\x`, etc., converted to literal `\\`) and raw control characters (escaped as `\n`/`\t`/`\uXXXX`). Structural characters are left unchanged.
2. **Structure-level** `repair_json_structure`: Completes truncated structures by closing unclosed `"`, `{`, and `[` in reverse stack order.

**Strict guarantees** (the safety contract ensures that “worst case = repair disabled”):

- It runs only when the JSON is already invalid. Valid JSON never enters the repair path, so normal streams are unaffected.
- The result is always revalidated with `from_str`. Only a successful parse is used. If repair fails, it returns `None` and passes the original input through unchanged.
- It repairs only character-level noise and structural truncation. It **never guesses semantics** and never modifies valid escapes (`\t`/`\n` remain unchanged even if they might not reflect the model’s intent, because changing them could break normal cases).

### ② Assemble an invalid-alignment failure state (enabled by default)

If streamed tool parameters assemble into invalid JSON and the repair layer cannot fix them, the current request is marked as failed. This matches non-streaming behavior and prevents it from being silently recorded as successful. **It never marks the session number as failed** (invalid tool input is not an invalid session).

### ③ Expose tool errors accurately to the client (enabled by default, paired with ②)

If the repair layer cannot fix the input, KiroStudio **does not send invalid JSON**. Instead, it sends an explicit SSE `error`, allowing the client to back off and retry rather than report `Invalid tool parameters` after receiving malformed parameters.

> ② and ③ must be enabled together. ② only marks the request as failed for accounting purposes; ③ prevents the invalid JSON from being sent.
> If ② is enabled while ③ is disabled, the invalid JSON is still sent to the client.

### ⑤ Cross-turn truncation recovery (disabled by default because it changes the conversation flow)

This applies only when layer ④ cannot restore the input (true truncation with an entire value missing) and the cause is attributed to truncation. Instead of sending partial parameters (which the client may execute as a complete call and which is more dangerous), it marks the request as failed so the client **retries the entire turn**. It is disabled by default because it changes “send a partial call” into “fail and retry the entire turn.”

### Appendix: Truncation diagnosis and attribution (observability only)

`classify_tool_json_defect` attributes each unrepairable string to a cause: `truncated` (lost frame/upstream truncation)
 / `illegal_chars` (model-side invalid escapes or raw control characters) / `truncated_and_illegal` / `malformed`.
It writes only to logs (`warn` + `KIRO_TOOL_TRACE`) and **never affects control flow**. This helps identify who is responsible for the remaining unrepairable cases.

---

## Architectural advantage

KiroStudio’s design of “buffer until stop, then send one delta” (since 0.6.7) is exactly the fix recommended by the reporter of official issue #69085 (“don't forward truncated/partial”), which **naturally avoids client accumulator shear**. The repair layer then handles character-level noise already present in upstream output, forming a complete defense.

---

## How to verify (test Bug A, not Bug B)

**Do not** verify this by having an AI assistant call a tool in a Chinese conversation and observing whether it behaves erratically. That tests Bug B
(#70544), which is unrelated to KiroStudio. The correct verification methods are:

1. **Unit tests** (`cargo test --bin kirostudio`, already passing in the release pipeline):
   - `test_repair_windows_path_backslash`: Converts the backslashes in `C:\Users\…` into valid JSON.
   - `test_repair_bare_control_chars`: Escapes raw newlines/tabs as `\n`/`\t`.
   - `test_repair_truncated_structure`: Completes truncated `"` / `}`.
   - `test_repair_truncated_unicode_escape`: Repairs a partial `\uXXXX` escape.
   - `test_repair_noop_on_valid_json`: Preserves valid JSON semantics on round trip (idempotent safety net).
   - `test_classify_defect_*` / `test_should_recover_truncation_decision`: Attribution and recovery criteria.
2. **End to end**: Point the real Claude Code client’s `base_url` at KiroStudio, trigger a tool call with a parameter containing `\U`, and verify that it **no longer reports** `Invalid tool parameters`.

---

## Settings overview (Settings → General → Tool-call fault tolerance; all changes take effect immediately through hot reload)

| Setting                                 | Default | Function                                                                                                                          |
|-----------------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------|
| JSON repair layer                       | **On**  | Permanent fix: repair invalid JSON before sending it (primary fix for Bug A)                                                      |
| Invalid-alignment failure state         | **On**  | Marks unrepairable input as failed instead of silently recording success                                                          |
| Accurately expose tool errors to client | **On**  | Does not send invalid JSON; sends an SSE error so the client can retry                                                            |
| Strip leaked control tokens             | **On**  | Removes control tokens leaked by the model at the beginning of text lines (`course/control-token` concatenation)                             |
| Cross-turn truncation recovery          | **Off** | When truncation cannot be repaired, marks the request as failed so the client retries the entire turn (changes conversation flow) |
| Tool description character limit        | 10000   | Safely truncates oversized inbound tool descriptions at a character boundary                                                      |
