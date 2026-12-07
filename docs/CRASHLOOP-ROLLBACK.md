# Container Crashloop Rollback Procedure

> This repository maintains two deployment forms: the `docker-compose.yml` at the repository root (containers, default port 8990)
> and the systemd scripts under `deploy/` (the current production setup at `/opt/skiapi`). This document describes
> the crashloop criteria, rollback assets, and procedures for both forms, based entirely on the actual scripts in this repository.

## 1. Criteria: What Counts as a Crashloop

**Containers (compose)**: `restart: unless-stopped` restarts the container indefinitely. When the new version crashes immediately,
it appears as the container repeatedly showing `Restarting`. The determination has three elements:

```bash
# 1) The restart count continues increasing (check twice, several dozen seconds apart)
docker inspect kirostudio --format '{{.RestartCount}}'

# 2) The status remains unhealthy (the healthcheck runs at 30s intervals x 3 retries and becomes unhealthy after about 90s of failures)
docker compose ps

# 3) The same crash point repeatedly appears at the end of the logs (the log tail is identical after each restart)
docker logs --tail 50 kirostudio
```

Note: **“The process is alive but its behavior has degraded” does not count as a crashloop here** (a port is listening, and probes
returning 200/401 both pass). That falls under `deploy-watchdog.sh` (see §4).

**systemd deployment**: The counting semantics are provided by `deploy/rollback-guard.sh` (`ExecStartPre`) together with the process-side
`common::health_marker`:

- Before each startup, the `.boot_attempts` counter increases by 1; it is reset after the process successfully binds.
- Only a startup that crashes before it can bind causes the count to accumulate across restarts. A normal manual restart after a healthy state
  does not trigger a false positive.
- Criteria: if `kirostudio.bak` exists (an older version is available for rollback) and the count is >= the threshold (3 by default;
  with `RestartSec=3`, it takes about 10s to reach the threshold), the new version is considered to crash on startup and an automatic rollback occurs.
- systemd also provides a secondary safeguard: `StartLimitIntervalSec=60` / `StartLimitBurst=10`
  (written into the unit by `install-service.sh`).

## 2. Rollback Asset Inventory (Know Where They Are Before Upgrading)

| Asset                         | Location                                                                                     | Meaning                                                                                                                                 |
|-------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Old configuration/credentials | compose volume `./config` (host directory, mounted at `/app/config`)                         | The upgrade only replaces/rebuilds the image; the volume is untouched, so the old `config.json` and `credentials.json` remain available |
| Usage data                    | compose volume `./data` (mounted at `/app/data`, containing `traces.db` and `usage-*.jsonl`) | Rebuilding the container does not lose it; no special handling is needed for rollback                                                   |
| Configuration .bak            | `./config/config.json.bak` (`.bak.1`/`.bak.2`)                                               | `rotate_config_backup` rotates these before writing to disk, retaining 3 copies; **contains only the `config.json` file itself**        |
| Binary .bak (systemd)         | `kirostudio.bak` (the deployment script rotates and retains 5 copies), `kirostudio.bak.N`    | Older binaries maintained by the deployment script                                                                                      |
| Binary .prev (hotswap)        | `/opt/kirostudio/bin/kirostudio.prev`                                                        | Backed up before `hotswap.sh` installs the new binary; automatically used for rollback if handoff fails, and retained after rollback    |

Key note: `.at_rest.key` is in the **same directory** as the credentials (the configuration directory, not the data directory).
Any backup that packages the entire directory must exclude it; see `docs/SECURITY-BACKUP.md`.

## 3. Container (compose) Rollback Steps

Prerequisite: Confirm that both `./data` and `./config` volumes are present (the first item on the pre-upgrade checklist).

**Stop the new version and start the old version (most common case; the image itself is fine, but the configuration or startup parameters are wrong)**:

```bash
docker compose stop
# Point image back to the previous version tag (tag builds by version before upgrading, such as kirostudio:2026-08-14)
# Or, if the old image was kept locally: docker tag kirostudio:last-known-good kirostudio:latest
docker compose up -d
```

**Restore the configuration .bak (if the crash was caused by a corrupted configuration)**:

```bash
# Before writing, W2 rotates the old configuration to .bak/.bak.1/.bak.2 (in the config directory, visible both inside and outside the container)
cp ./config/config.json.bak ./config/config.json
docker compose restart
# Or simply delete the bad configuration and let the service initialize with defaults, then reconfigure it from the settings page
```

**Rebuild the image (if the image build artifact is broken or the code is faulty; return to the old code)**:

```bash
docker compose stop
docker compose build --no-cache   # This rebuilds the current code; to return to the old code, build and tag it in a
                                  # separate worktree at the old commit, then run up -d
docker compose up -d
```

> To return to the old code, use `git worktree add` to create another directory for the build, or use the previous version's image tag directly (switching commits in place can easily cause confusion).

**Verify recovery**:

```bash
docker compose ps                    # healthy
curl -s http://127.0.0.1:8990/healthz   # sqlite_writable=true
curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8990/v1/models  # 200 or 401
```

## 4. systemd Deployment (Current Production Setup) Rollback

A complete mechanism is already in place, so manual action is normally unnecessary:

- **Automatic**: When `rollback-guard.sh` (`ExecStartPre`) detects a crashloop, it renames the faulty version to
  `kirostudio.failed.<timestamp>` for evidence, replaces it with `kirostudio.bak`, deletes `.bak`, and resets the counter.
  The current `ExecStart` then starts the old version. Fail-safe behavior: if `.bak` is missing, this is the first deployment,
  or reading the counter fails, startup is allowed to proceed; the guard never blocks the service.
- **`hotswap.sh` semantics**: If zero-downtime handoff fails, it automatically runs `install` to restore `.prev` and retains
  the rollback point; `/opt/kirostudio/bin/kirostudio.prev` is the manual rollback point (also used by `kirostudio-update
  rollback`).
- **`deploy.sh`**: If health checks fail (`/admin` 200 + `/v1/models` 200|401 + an MD5 check of the running process),
  it automatically restores `.bak` as `${BIN}.rollback` and restarts. Manual intervention is required only if the service remains unhealthy.
- **`deploy-watchdog.sh`**: Continues monitoring after handoff. If any of the following occurs, it invokes hotswap rollback to the specified rollback point:
  the panic count is >0, the process is absent, no process is listening on the port, or the success rate on the gateway side drops beyond the tolerance threshold (excluding upstream-attributed failures).

Manual rollback fallback:

```bash
sudo systemctl stop kirostudio
sudo cp -a /opt/kirostudio/bin/kirostudio.prev /opt/kirostudio/bin/kirostudio
sudo systemctl start kirostudio
```

## 5. Prevention (Reduce Crashloops at the Source)

- HEALTHCHECK probes `/v1/models`: both 200 and 401 count as healthy (401 means the connection was established, the route was reached, and authentication blocked the request as expected). It does not probe `/admin` (which is heavyweight and requires `adminApiKey`).
- `GET /healthz` is an unauthenticated liveness probe; `sqlite_writable` indicates whether usage tracking is available.
- `hotswap.sh` performs two prechecks: `--version` must run successfully, and the binary must contain SO_REUSEPORT. These checks block handoffs that are certain to fail.
- `bluegreen.sh`: The new binary is first validated on temporary port 8995 using a copy of the main configuration, and is promoted only after manual confirmation.
- Pre-upgrade checklist: confirm the `./data` and `./config` mounts → build/pull → check `docker compose ps` for healthy → check `sqlite_writable` through `/healthz`.

## 6. Backup and Key Considerations

- This repository has **no standalone backup script** under `deploy/`: on the systemd side, backups consist of rotated binary
  `.bak` files; on the container side, the data backups are the volumes themselves (`./data`, `./config`).
- `config.json.bak` rotation (performed inside the W2 process) contains only the configuration itself, not credentials or
  the at-rest key file.
- The key file and credentials are in the same directory (inside the config volume). **Any backup operation that packages
  and transfers/uploads the entire config directory must exclude the key file first**. Backing up the key and ciphertext together means that a leaked backup exposes all credentials (see `docs/SECURITY-BACKUP.md`).
- If the key is lost, the ciphertext can never be decrypted: export plaintext credentials from the settings page before migrating or deleting.
