<div align="center">

# KiroStudio

<!-- kiro-studio-banner:BEGIN -->

<img src="docs/assets/banner.svg?t=457987eb662b" width="100%" alt="KiroStudio - Kiro / AWS Q Gateway - Anthropic Messages Compatible - Multi-account Pool - Admin Panel" />

<br/>

Rust - NOASSERTION - ★16

[releases](https://github.com/sant1ago-da-hanoi/kiro-studio/releases) - [issues](https://github.com/sant1ago-da-hanoi/kiro-studio/issues)

</div>
<!-- kiro-studio-banner:END -->
**A high-performance Anthropic protocol gateway that forwards Anthropic Messages requests to Kiro / AWS Q and includes a modern admin panel.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-orange.svg)](https://www.rust-lang.org/)
[![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)](#building-from-source)

</div>

---

KiroStudio is written in Rust with Axum. It accepts standard **Anthropic Messages API** requests, converts them, forwards them to **Kiro / AWS Q**, and translates upstream responses back to Anthropic format. Any Anthropic-compatible client, including Claude Code, SDKs, and custom applications, can use the gateway as its `base_url`.

The React + Vite admin panel is embedded into the binary at compile time with `rust-embed`. The final artifact is a **single executable** with no external static-resource directory.

## Original repository

This fork is based on [**hank9999/kiro.rs**](https://github.com/hank9999/kiro.rs), which provides the original Anthropic ↔ Kiro protocol conversion. The original project is licensed under the MIT License, and its copyright notice remains in [LICENSE](./LICENSE).

KiroStudio keeps the original project's protocol foundation and adds the following engineering work:

- **Multi-credential scheduling** - Load balancing, failover, failure cooldowns, session affinity, and soft RPM limits
- **Ingress security** - API key authentication, CORS allowlists, CIDR IP allowlists, per-IP rate limiting, and request-body limits
- **SSRF protection** - Outbound URL validation that blocks private-network and loopback destinations
- **Input compression** - Automatic compression near upstream limits, including whitespace folding and long `tool_result` truncation
- **Multiple login methods** - Social, IAM Identity Center (IdC), and External IdP login from the admin panel
- **Usage analytics** - Request instrumentation, SQLite persistence, aggregation by model / credential / client, and device identification
- **Admin panel** - Overview, credential management, usage analysis, and system settings
- **Deployment options** - Docker Compose, prebuilt static binaries, and systemd service scripts

## Features

| Capability                | Description                                                                                                                                                                           |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Protocol conversion       | Anthropic Messages `POST /v1/messages` ↔ Kiro / AWS Q with streaming and non-streaming responses, tool calls, thinking blocks, and image input                                        |
| Multi-account scheduling  | Multi-credential load balancing with `priority` and `balanced` modes, automatic failover, failure cooldowns, and session affinity                                                     |
| Admin panel               | React panel embedded in the binary with overview, credential management, usage analysis, and system settings                                                                          |
| Web login                 | Complete Social, IdC, and External IdP authorization from the panel with automatic credential storage                                                                                 |
| Usage analytics           | Request-level instrumentation, aggregation by model / credential / client, device identification, and SQLite persistence with configurable retention                                  |
| Ingress security          | API key authentication, CORS allowlists, IP allowlists, per-IP rate limiting, request-body limits, and credential redaction in logs                                                   |
| **Tool-parameter repair** | **Repairs Claude Code `Invalid tool parameters` failures at the gateway layer** by fixing invalid escapes, raw control characters, and truncated JSON before sending it to the client |
| Simple deployment         | Single binary, Docker startup, prebuilt GitHub Release artifacts, and systemd scripts                                                                                                 |

> **Key capability: tool-parameter repair.** When Claude Code receives malformed tool arguments caused by `\\U` escapes, raw control characters, or upstream truncation, KiroStudio repairs the JSON before sending it to the client. See [docs/INVALID-TOOL-PARAMETERS.md](docs/INVALID-TOOL-PARAMETERS.md) for the mechanism, its boundary with #70544 (model-side missing tags that the gateway cannot fix), and verification steps.

## Quick start

### One-command deployment

Both installers configure the port and keys interactively, generate a configuration, and start the service without overwriting existing configuration. Press Enter at the key prompt to generate a secure random key.

```bash
git clone https://github.com/sant1ago-da-hanoi/kiro-studio.git && cd KiroStudio

# Option A: Docker (requires Docker + Compose)
bash install.sh

# Option B: prebuilt binary + process supervision (Linux x86_64 / macOS arm64 + x86_64)
bash install-binary.sh
```

`install-binary.sh` selects the matching asset from `uname` and installs process supervision. Linux uses systemd with an OTA crash-rollback guard. macOS uses a launchd LaunchAgent with `KeepAlive` crash recovery.

For non-interactive use: `KIROSTUDIO_YES=1 KIROSTUDIO_PORT=8990 bash install.sh`. An empty key still generates a secure random key. Set `KIROSTUDIO_NO_SYSTEMD=1` with `install-binary.sh` to download the configuration without installing a service.

Open `http://<host>:<port>/admin` after startup to use the admin panel and log in.

---

The manual setup below gives you finer control. Docker is recommended because it does not require a local Rust or Node installation.

### Docker (recommended)

```bash
git clone https://github.com/sant1ago-da-hanoi/kiro-studio.git
cd KiroStudio

# Prepare configuration: copy the examples and replace the keys
mkdir -p config
cp config.docker.example.json config/config.json
cp credentials.example.social.json config/credentials.json   # Choose an example for your login method

# Start the service
docker compose up -d
```

The container listens on port **8990**. The host port comes from `KIROSTUDIO_PORT` in `.env`; see `docker-compose.yml`. Open `http://localhost:8990/admin` after startup.

### Prebuilt binaries (GitHub Release)

Download the binary for your platform from [Releases](https://github.com/sant1ago-da-hanoi/kiro-studio/releases). Release binaries use rustls and have no runtime dependencies. Assets use the `OS-architecture` naming scheme:

| Platform            | Asset                                         |
|---------------------|-----------------------------------------------|
| Linux x86_64        | `kirostudio-linux-x86_64` (static musl build) |
| macOS Apple Silicon | `kirostudio-macos-aarch64`                    |
| macOS Intel         | `kirostudio-macos-x86_64`                     |
| Windows x64         | `kirostudio-windows-x86_64.exe`               |

Each asset includes a matching `.sha256` file. The panel's OTA updater selects the asset for the current runtime platform.

```bash
# Download and verify a Linux x86_64 build
curl -LO https://github.com/sant1ago-da-hanoi/kiro-studio/releases/latest/download/kirostudio-linux-x86_64
curl -LO https://github.com/sant1ago-da-hanoi/kiro-studio/releases/latest/download/kirostudio-linux-x86_64.sha256
sha256sum -c kirostudio-linux-x86_64.sha256
chmod +x kirostudio-linux-x86_64

# Run after preparing configuration
./kirostudio-linux-x86_64 -c config/config.json --credentials config/credentials.json
```

### Building from source

You need Rust with the 2024 edition, Node 20+, and pnpm 9+. Build the frontend first so `rust-embed` can embed `admin-ui/dist` at compile time:

```bash
# 1. Build the frontend
cd admin-ui
pnpm install --frozen-lockfile
pnpm build
cd ..

# 2. Build the backend with rustls
cargo build --release --no-default-features

# 3. Run
./target/release/kirostudio -c config/config.json --credentials config/credentials.json
```

## Configuration

KiroStudio reads `config.json` for service and security settings and `credentials.json` for upstream login credentials. It searches the working directory by default. Use command-line arguments to specify other paths:

```bash
kirostudio -c <path-to-config.json> --credentials <path-to-credentials.json>
```

### config.json

Minimal configuration:

```json
{
  "host": "127.0.0.1",
  "port": 8990,
  "apiKey": "sk-replace-with-a-strong-client-key",
  "adminApiKey": "sk-replace-with-a-different-strong-admin-key",
  "tlsBackend": "rustls",
  "region": "us-east-1",
  "defaultEndpoint": "ide"
}
```

Common fields:

| Field               | Default     | Description                                                                 |
|---------------------|-------------|-----------------------------------------------------------------------------|
| `host`              | `127.0.0.1` | Listen address. Use `0.0.0.0` for Docker or external access                 |
| `port`              | `8080`      | Listen port. Change this value to use a custom port                         |
| `apiKey`            | Required    | Key clients send to `/v1/*`. Startup fails when it is empty                 |
| `adminApiKey`       | None        | Key for the admin panel and `/api/admin/*`. Keep it different from `apiKey` |
| `region`            | `us-east-1` | Upstream region. Override it separately with `authRegion` and `apiRegion`   |
| `tlsBackend`        | `rustls`    | TLS backend. Release binaries use `rustls`                                  |
| `defaultEndpoint`   | `ide`       | Endpoint used when a credential does not specify one                        |
| `loadBalancingMode` | `priority`  | Multi-credential scheduling mode: `priority` or `balanced`                  |
| `proxyUrl`          | None        | Outbound proxy using `http://`, `https://`, or `socks5://`                  |

Security fields recommended for external deployments:

| Field                    | Default             | Description                                                              |
|--------------------------|---------------------|--------------------------------------------------------------------------|
| `corsAllowedOrigins`     | `[]` (any)          | Allowed CORS origins. When non-empty, only matching origins are echoed   |
| `ipAllowlist`            | `[]` (unrestricted) | Entry IP allowlist with IPv4 / IPv6 CIDRs, such as `["10.0.0.0/8"]`      |
| `trustForwardedHeader`   | `false`             | Trust `X-Forwarded-For`. Enable this only behind a trusted reverse proxy |
| `ingressRateLimitPerMin` | `0` (unlimited)     | Maximum requests per IP per minute. Excess requests receive 429          |
| `maxBodyBytes`           | `52428800` (50 MiB) | Maximum request-body size                                                |

Scheduling and usage fields:

| Field                   | Default         | Description                                                                                                             |
|-------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| `cooldownEnabled`       | `true`          | Temporarily skip credentials after failures                                                                             |
| `affinityEnabled`       | `true`          | Reuse the same credential for a session when possible; applies to `balanced` mode                                       |
| `credentialRpmLimit`    | `0` (unlimited) | Soft per-credential RPM limit. Reaching it lowers scheduling priority instead of skipping the credential                |
| `usageEnabled`          | `true`          | Enable usage instrumentation and persistence                                                                            |
| `usageDataDir`          | `data/usage`    | Usage data directory                                                                                                    |
| `usageRetentionDays`    | `30`            | Number of days to retain usage details                                                                                  |
| `firstTokenTimeoutSecs` | `30`            | Maximum wait for the first upstream byte before reopening the stream with another credential. `0` disables this timeout |
| `firstTokenMaxRetries`  | `2`             | Transparent retries for first-token timeouts. Setting this or `firstTokenTimeoutSecs` to `0` disables the group         |

See `src/model/config.rs` for all fields and defaults. Fields not listed here use safe built-in defaults.

### credentials.json

Upstream login credentials support either one object or an array for multiple credentials. Credentials contain refresh tokens, so restrict the file permissions:

```bash
chmod 600 config/credentials.json
```

The repository includes examples for each login method:

- `credentials.example.social.json` - Social login
- `credentials.example.idc.json` - IAM Identity Center (IdC)
- `credentials.example.apikey.json` - Kiro API key
- `credentials.example.multiple.json` - Multiple credentials with `priority`, `disabled`, and `endpoint`

You can also add credentials through the admin panel instead of editing the file.

## Usage guide

### Open the admin panel

Open `http://<host>:<port>/admin` in a browser and sign in with `adminApiKey`. The panel has four main areas:

- **Overview** - Service status, credential health, live request rate, and usage summary
- **Credentials** - View, add, disable, delete, prioritize, inspect, and export credentials
- **Usage** - Analyze usage by time, model, credential, and client, including device identification
- **Settings** - Adjust service configuration online

### Log in

Open the Credentials page, select Add Credential, and choose a login method:

- **Social** - Browser-based OAuth authorization with automatic polling and storage
- **IdC (IAM Identity Center)** - Device authorization using IdC parameters
- **External IdP** - Login through an external identity provider

For Docker or server deployments where the browser cannot reach the backend's local callback port, set `callbackBaseUrl` in `config.json` to a publicly reachable address such as `https://kiro.example.com`. The browser callback then uses `{callbackBaseUrl}/api/admin/auth/callback`.

### Connect a client

Point any Anthropic-compatible client at the gateway and use the `apiKey` from `config.json`.

Example with **Claude Code**:

```bash
export ANTHROPIC_BASE_URL="http://localhost:8990"
export ANTHROPIC_API_KEY="sk-your-api-key"
claude
```

Direct API calls:

```bash
# List models
curl http://localhost:8990/v1/models \
  -H "x-api-key: sk-your-api-key"

# Create a message
curl http://localhost:8990/v1/messages \
  -H "x-api-key: sk-your-api-key" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-20250514",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

Main endpoints:

| Endpoint                         | Description                                                              |
|----------------------------------|--------------------------------------------------------------------------|
| `GET /v1/models`                 | List available models                                                    |
| `POST /v1/messages`              | Create a message with streaming or non-streaming output                  |
| `POST /v1/messages/count_tokens` | Count tokens                                                             |
| `POST /cc/v1/messages`           | Claude Code-compatible endpoint with slightly different streaming timing |
| `GET /admin`                     | Admin panel                                                              |

Authentication supports the `x-api-key` header or the `Authorization: Bearer <token>` header.

## Directory structure

```
KiroStudio/
├── src/
│   ├── main.rs            # Load configuration and credentials; assemble routes and background tasks
│   ├── model/             # Configuration and command-line argument models
│   ├── anthropic/         # Anthropic ingress: routing, authentication, handlers, and streaming
│   ├── kiro/              # Kiro/AWS Q upstream: protocol conversion, credentials, tokens, and scheduling
│   ├── admin/              # Admin API: credentials, login, usage queries, and configuration
│   ├── admin_ui/           # Static panel serving with embedded dist assets
│   ├── usage/              # Usage instrumentation, aggregation, and SQLite / JSONL persistence
│   └── common/             # Shared security components, including CORS, IP limits, and SSRF protection
├── admin-ui/               # React + Vite admin panel frontend
├── deploy/                 # systemd installation, deployment, and blue-green scripts
├── Dockerfile
├── docker-compose.yml
└── config.example.json     # Configuration example
```

## Development

```bash
# Backend
cargo run -- -c config/config.json --credentials config/credentials.json
cargo test                                   # Run tests

# Frontend (standalone hot reload through the backend; run pnpm build before embedding changes)
cd admin-ui
pnpm install
pnpm dev
```

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before contributing.

## License

This fork is based on [dwgx/KiroStudio](https://github.com/dwgx/KiroStudio), which is also released under the MIT License.

The dwgx/KiroStudio project is derived from [hank9999/kiro.rs](https://github.com/hank9999/kiro.rs), the original Anthropic ↔ Kiro protocol implementation. The original license notice is preserved in [LICENSE](./LICENSE).
