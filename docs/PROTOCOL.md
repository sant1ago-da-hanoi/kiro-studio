# Kiro Upstream Protocol Documentation

> Communication protocol specification between KiroStudio and the Kiro upstream (AWS CodeWhisperer Streaming API).

---

## 1. AWS Event Stream Binary Frame Format

Kiro uses the **AWS Event Stream** binary protocol to transmit streaming responses. All multi-byte integers use **Big Endian (network byte order)**.

### 1.1 Complete Frame Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            MESSAGE FRAME                                     │
├──────────────┬──────────────┬──────────────┬──────────┬──────────┬──────────┤
│ Total Length │ Header Length│ Prelude CRC  │ Headers  │ Payload  │ Msg CRC  │
│   (4 bytes)  │   (4 bytes)  │   (4 bytes)  │  (variable)   │  (variable)   │ (4 bytes)│
│   u32 BE     │   u32 BE     │   u32 BE     │          │          │  u32 BE  │
└──────────────┴──────────────┴──────────────┴──────────┴──────────┴──────────┘
│◄──────────── PRELUDE (12 bytes) ──────────►│                     │          │
│                                             │                     │          │
│◄─────────── Prelude CRC coverage ──────────►│                     │          │
│  (first 8 bytes: total_length + header_length)  │                     │          │
│                                                                              │
│◄──────────────── Message CRC coverage ──────────────────────────►│          │
│  (entire message except the final 4 bytes)                          │          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Prelude (Fixed 12 Bytes)

| Offset | Length | Field           | Description                                               |
|--------|--------|-----------------|-----------------------------------------------------------|
| 0      | 4      | `total_length`  | Total byte length of the message frame (including itself) |
| 4      | 4      | `header_length` | Byte length of the Headers section                        |
| 8      | 4      | `prelude_crc`   | CRC32 checksum of the first 8 bytes                       |

**Constraints:**
- `total_length` minimum: 16 bytes (12-byte Prelude + 4-byte Message CRC)
- `total_length` maximum: 16 MB (16,777,216 bytes)
- `payload_length = total_length - 12 - header_length - 4`

### 1.3 Headers (Variable Length)

Headers immediately follow the Prelude. The total byte length is specified by `header_length`.

**Individual Header Format:**

```
┌────────────┬──────────┬───────────┬────────────┐
│ Name Length│   Name   │Value Type │   Value    │
│  (1 byte)  │(variable UTF-8)│ (1 byte)  │  (variable)     │
└────────────┴──────────┴───────────┴────────────┘
```

**10 Value Types (HeaderValueType):**

| Type ID | Name      | Value Encoding                     | Size  |
|---------|-----------|------------------------------------|-------|
| 0       | BoolTrue  | No additional data                 | 0     |
| 1       | BoolFalse | No additional data                 | 0     |
| 2       | Byte      | 1-byte signed integer (i8)         | 1     |
| 3       | Short     | 2-byte signed integer (i16 BE)     | 2     |
| 4       | Integer   | 4-byte signed integer (i32 BE)     | 4     |
| 5       | Long      | 8-byte signed integer (i64 BE)     | 8     |
| 6       | ByteArray | u16 length prefix + raw bytes      | 2 + N |
| 7       | String    | u16 length prefix + UTF-8 string   | 2 + N |
| 8       | Timestamp | 8-byte signed integer (i64 BE, ms) | 8     |
| 9       | UUID      | 16 bytes fixed                     | 16    |

**AWS Standard Header Keys:**
- `:message-type` — Message type (`"event"` / `"exception"` / `"error"`)
- `:event-type` — Event type (`"messageStart"` / `"contentBlockDelta"`, etc.)
- `:content-type` — Payload format (usually `"application/json"`)

### 1.4 Payload

Located after the Headers and before the Message CRC. Usually in JSON format.

```
payload_start = 12 + header_length
payload_end   = total_length - 4
payload       = buffer[payload_start..payload_end]
```

### 1.5 Message CRC (4 Bytes)

The last 4 bytes of the frame contain the CRC32 checksum of the **entire message, excluding the final 4 bytes themselves**.

### 1.6 CRC32 Algorithm

- **Standard**: ISO-HDLC (Ethernet/ZIP CRC32)
- **Polynomial**: `0xEDB88320` (reversed representation)
- **Verification value**: `CRC32("123456789") = 0xCBF43926`
- **Rust implementation**: Use the precomputed `CRC_32_ISO_HDLC` instance from the `crc` crate

---

## 2. Kiro Event Types

The upstream response stream consists of multiple frames. The `:message-type` and `:event-type` headers in each frame determine the event type.

### 2.1 AssistantResponseEvent

**Trigger condition**: `:event-type = "assistantResponseEvent"`

```json
{
  "content": "这是模型输出的一段文字"
}
```

- `content`: Text fragment, delivered incrementally in the stream
- High-frequency event: A single conversation may produce hundreds of these frames

### 2.2 ToolUseEvent

**Trigger condition**: `:event-type = "toolUseEvent"`

```json
{
  "name": "Read",
  "tool_use_id": "toolu_abc123",
  "input": "{\"file_path\": \"/src/main.rs\"}",
  "stop": true
}
```

- `name`: Tool name
- `tool_use_id`: Unique identifier, used to associate the tool_result
- `input`: Tool input as a JSON string; this may be partial JSON when streamed in chunks
- `stop`: Whether this is the final chunk for the tool call (`true` indicates that the input is complete)

### 2.3 MeteringEvent

**Trigger condition**: `:event-type = "meteringEvent"`

```json
{
  "unit": "credit",
  "unit_plural": "credits",
  "usage": 0.15
}
```

- Appears at the end of the response stream
- `usage`: Number of credits consumed by the request

### 2.4 ContextUsageEvent

**Trigger condition**: `:event-type = "contextUsageEvent"`

```json
{
  "context_usage_percentage": 42.5
}
```

- Appears near the beginning of the response stream, before or after message_start
- Indicates the percentage of the context window in use

### 2.5 Error

**Trigger condition**: `:message-type = "error"`

```json
{
  "error_code": "RATE_LIMIT_EXCEEDED",
  "error_message": "Too many requests"
}
```

Common error codes:
- `RATE_LIMIT_EXCEEDED`: Rate limited
- `CONTENT_LENGTH_EXCEEDS_THRESHOLD`: Request body too large
- `BAD_REQUEST`: Invalid request format
- `MONTHLY_REQUEST_COUNT`: Monthly quota exhausted
- `INVALID_BEARER_TOKEN`: Invalid token

### 2.6 Exception

**Trigger condition**: `:message-type = "exception"`

```json
{
  "exception_type": "InternalServerError",
  "message": "An internal error occurred"
}
```

---

## 3. Kiro Request Format (KiroRequest)

The request body is JSON. **The host depends on the credential type**. This repository has two endpoint implementations, which are **bound to specific credential types and are not interchangeable** (interchanging them has been tested to return 403):

| Endpoint                             | Credential type                              | Request line                                                            | Operation routing method                                                                   |
|--------------------------------------|----------------------------------------------|-------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| **IDE** (`src/kiro/endpoint/ide.rs`) | social / idc / external_idp (OAuth accounts) | `POST https://runtime.{region}.kiro.dev/generateAssistantResponse`      | **URL path**                                                                               |
| **CLI** (`src/kiro/endpoint/cli.rs`) | Kiro API Key (`ksk_` prefix)                 | `POST https://q.{region}.amazonaws.com/` (**service root, empty path**) | **`X-Amz-Target` header**: `AmazonCodeWhispererStreamingService.GenerateAssistantResponse` |

> ⚠️ This section previously listed only `q.{region}.amazonaws.com/generateAssistantResponse`. That value was **assembled by combining half of each endpoint and does not exist on either request path** (the CLI endpoint path is `/`, not `/generateAssistantResponse`). Corrected on 2026-08-06.

Other protocol differences (`tokentype: API_KEY`, whether profileArn is injected, and User-Agent) are documented in the header comments of the two modules. Both endpoints use AWS event-stream responses and share the same `parser/` decoder.
The following sections in 3.x describe the **request body structure**, which is shared by both endpoints. Differences are limited to profileArn and a few top-level fields.

### 3.1 Top-Level Structure

```json
{
  "conversationState": { /* ... */ },
  "profileArn": "arn:aws:codewhisperer:..."
}
```

### 3.2 ConversationState

```json
{
  "conversationId": "uuid-v4",
  "agentTaskType": "vibe",
  "chatTriggerType": "MANUAL",
  "currentMessage": { /* CurrentMessage */ },
  "history": [ /* Message[] */ ]
}
```

### 3.3 CurrentMessage

```json
{
  "userInputMessage": {
    "content": "用户消息文本",
    "modelId": "14",
    "userInputMessageContext": {
      "tools": [ /* Tool[] */ ],
      "assistantContinuation": null,
      "assistantResponseContinuation": null
    }
  },
  "messageId": "uuid",
  "origin": "USER"
}
```

### 3.4 History (Message Array)

Historical messages alternate between User and Assistant types:

**User message:**
```json
{
  "userInputMessage": {
    "content": "...",
    "modelId": "14",
    "userInputMessageContext": {
      "tools": [],
      "assistantContinuation": {
        "toolResults": [
          {
            "toolUseId": "toolu_abc",
            "content": [{"text": "工具执行结果"}],
            "status": "success",
            "isError": false
          }
        ]
      }
    }
  }
}
```

**Assistant message:**
```json
{
  "assistantResponseMessage": {
    "content": [
      {"text": "我来帮你..."},
      {"toolUse": {"toolUseId": "toolu_abc", "name": "Read", "input": {"path": "/file"}}}
    ]
  }
}
```

### 3.5 Tool Definitions

```json
{
  "toolSpecification": {
    "name": "Read",
    "description": "读取文件内容",
    "inputSchema": {
      "json": {
        "type": "object",
        "properties": {
          "file_path": {"type": "string", "description": "文件路径"}
        },
        "required": ["file_path"]
      }
    }
  }
}
```

### 3.6 ToolResult Format

```json
{
  "toolUseId": "toolu_abc123",
  "content": [
    {"text": "文件内容..."}
  ],
  "status": "success",
  "isError": false
}
```

---

## 4. Anthropic → Kiro Format Mapping

### 4.1 Model ID Mapping

| Anthropic model name         | Kiro model ID |
|------------------------------|---------------|
| `claude-sonnet-4-20250514`   | `14`          |
| `claude-opus-4-20250514`     | `13`          |
| `claude-sonnet-3-7-20250219` | `12`          |
| `claude-haiku-3-5-20241022`  | `10`          |

### 4.2 Message Format Conversion Rules

**Anthropic (flat sequence):**
```json
{
  "messages": [
    {"role": "user", "content": "你好"},
    {"role": "assistant", "content": "你好！"},
    {"role": "user", "content": "帮我写代码"}
  ]
}
```

**Kiro (hierarchical structure):**
```json
{
  "conversationState": {
    "history": [
      {"userInputMessage": {"content": "你好", ...}},
      {"assistantResponseMessage": {"content": [{"text": "你好！"}]}}
    ],
    "currentMessage": {
      "userInputMessage": {"content": "帮我写代码", ...}
    }
  }
}
```

**Key differences:**
- Anthropic: All messages are flattened into a single array
- Kiro: The final user message is promoted to `currentMessage`, and earlier messages become `history`

### 4.3 tool_use / tool_result Conversion

**tool_use in an Anthropic assistant message:**
```json
{"role": "assistant", "content": [
  {"type": "text", "text": "让我查看文件"},
  {"type": "tool_use", "id": "toolu_abc", "name": "Read", "input": {"path": "/f"}}
]}
```

**→ Kiro assistantResponseMessage:**
```json
{"assistantResponseMessage": {"content": [
  {"text": "让我查看文件"},
  {"toolUse": {"toolUseId": "toolu_abc", "name": "Read", "input": {"path": "/f"}}}
]}}
```

**tool_result in an Anthropic user message:**
```json
{"role": "user", "content": [
  {"type": "tool_result", "tool_use_id": "toolu_abc", "content": "文件内容"}
]}
```

**→ Kiro userInputMessage.context.assistantContinuation.toolResults:**
```json
{"userInputMessageContext": {
  "assistantContinuation": {
    "toolResults": [{"toolUseId": "toolu_abc", "content": [{"text": "文件内容"}]}]
  }
}}
```

### 4.4 Thinking Handling

- Anthropic's `thinking` blocks are **ignored** in the request and are not sent to Kiro
- Kiro triggers model thinking through the configuration parameter `enable_extended_thinking`
- The model's thinking content in the response is embedded in the text as a `<thinking>...</thinking>` tag
- If `extract_thinking = true` is configured, stream.rs extracts the tagged content into a separate ContentBlock

---

## 5. Kiro → Anthropic SSE Mapping

### 5.1 SSE Event Sequence

SSE output sequence for a complete conversation:

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_xxx","model":"claude-sonnet-4-20250514","role":"assistant","content":[],"usage":{"input_tokens":150,"output_tokens":0}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"你好"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"！我来"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":42}}

event: message_stop
data: {"type":"message_stop"}
```

### 5.2 Kiro Event → SSE Event Mapping

| Kiro event                            | Generated SSE event                                            |
|---------------------------------------|----------------------------------------------------------------|
| First `contextUsageEvent`             | Triggers `message_start` (injects input_tokens)                |
| `assistantResponseEvent` (first)      | `content_block_start` + `content_block_delta`                  |
| `assistantResponseEvent` (subsequent) | `content_block_delta`                                          |
| `toolUseEvent` (stop=false)           | `content_block_start`(type:tool_use) + `input_json_delta`      |
| `toolUseEvent` (stop=true)            | `input_json_delta` + `content_block_stop`                      |
| `meteringEvent`                       | Triggers `message_delta` (with output_tokens) + `message_stop` |
| `error` / `exception`                 | Error response or SSE error event                              |

### 5.3 /cc/v1 Endpoint Differences (Claude Code Compatibility)

The standard `/v1` endpoint immediately sends `message_start`, with input_tokens estimated.

The `/cc/v1` endpoint uses `BufferedStreamContext`:
1. Buffer `message_start` instead of sending it immediately
2. Wait for `contextUsageEvent` to obtain the exact `input_tokens`
3. Correct `message_start.usage.input_tokens` before sending
4. Stream subsequent events normally

---

## 6. Decoder State Machine

### 6.1 State Transition Diagram

```
                   feed()
    ┌──────────────────────────────┐
    │                              │
    ▼                              │
┌─────────┐     decode()      ┌─────────┐
│  Ready  │ ──────────────→  │ Parsing │
└─────────┘                   └────┬────┘
    ▲                              │
    │         Ok(Some(frame))      │
    ├──────────────────────────────┤
    │                              │
    │         Ok(None)             │
    ├──────────────────────────────┤
    │                              │
    │         Err(e)               │
    │         error_count++        │
    │                              ▼
    │                       ┌────────────┐
    │   error_count < 5     │ Recovering │
    ├───────────────────────┘            │
    │   (skip 1 byte)                       │
    │                                    │
    │         error_count >= 5           │
    │                              ┌─────┴───┐
    └──────────────────────────── │ Stopped  │
              (unrecoverable)           └──────────┘
```

### 6.2 Four States

| State        | Meaning                            | Permitted operations               |
|--------------|------------------------------------|------------------------------------|
| `Ready`      | Ready to receive data              | `feed()` / `decode()`              |
| `Parsing`    | Parsing a frame in the buffer      | `decode()`                         |
| `Recovering` | Recovering, skipping corrupt bytes | `decode()` (retry)                 |
| `Stopped`    | Terminated; no longer accepts data | None (requires `reset()` to reset) |

### 6.3 Fault-Tolerance Mechanisms

**Single-byte skip recovery:**
- When frame parsing fails, such as due to a CRC mismatch or malformed header, the decoder skips 1 byte
- It then attempts to resynchronize the frame boundary from the next byte position
- This is equivalent to using a “sliding window” to find the next valid frame header in the binary stream

**Error count protection:**
- After each successfully decoded frame, `error_count` is reset to 0
- `error_count` increments after consecutive parsing failures
- After reaching the threshold, 5 by default, the decoder enters the `Stopped` state

### 6.4 Buffer Protection

| Parameter                  | Default | Description                     |
|----------------------------|---------|---------------------------------|
| Initial capacity           | 8 KB    | BytesMut preallocation          |
| Maximum buffer             | 16 MB   | Rejects feed() when exceeded    |
| Maximum consecutive errors | 5       | Stops the decoder when exceeded |

### 6.5 Iterator Mode

```rust
// Typical usage
decoder.feed(&chunk)?;
for result in decoder.decode_iter() {
    match result {
        Ok(frame) => process_frame(frame),
        Err(e) => log::warn!("Frame parsing error: {}", e),
    }
}
```

`decode_iter()` returns an iterator that repeatedly calls `decode()` until it returns `None` (insufficient data) or enters the `Stopped`/`Recovering` state.
