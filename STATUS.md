# KiroStudio status

Public Latest: **v1.2.5** (`4dee202`, 2026-10-14; all four platform artifacts present + OTA loop closed with `has_update=false`) - [Release](https://github.com/sant1ago-da-hanoi/kiro-studio/releases/tag/v1.2.5) - [CHANGELOG](./CHANGELOG.md)

**2026-10-13 revival line (current era)**:

- **master merged**: `3300f81` = repo-kit tools (banner / regeneration workflow) + the v1.2.2–4 product line.
  Before that, the two lines diverged from `510e0dd` (master contained only 4 repo-kit commits; the v1.2.2–4 release line had tags but no branch).
- **HMC live service**: workspace `kirostudio` (container 8990 → `127.0.0.1:18001`), currently **`v1.2.5`** (official release, `4dee202`; previous dev version `dev-a6a1ba8`)
  (`/healthz` `ok:true` - model table 32 - `pool_count=11`, including **8 available and 3 locally disabled due to upstream account-level risk controls**);
  rollback = `KIROSTUDIO_VERSION=v1.2.4 bash ops/kirostudio/deploy.sh --allow-downgrade` (downgrades require explicit approval). Deployment/upgrade = `deploy.sh` (idempotent).
- **Delivered this round (2026-10-14, v1.2.5 window, 109 product commits; 1 additional release commit)**: ① **merge** (`3300f81`, repo-kit + v1.2.2–4
  release line merged into master, one line and one remote); ② **full-repository OCR audit** (`src/` 347 triage items: 112 fixes / 41 deferred /
  124 false positives / 70 design items + six coverage gaps + first-time coverage of 33k lines in `admin-ui/` with 27 fixes) + multiple independent verification passes;
  ③ **competitor comparison** (`ZyphrZero/kiro.rs` + `hj01857655/kiro-account-manager` + update scan across 146 repositories) -
  millisecond-level 429 rate-limit headers, root-level union flattening and merging, closing no-argument tools, anti-starvation, automatic quota return to the pool, equal-header timeout 504, and more;
  ④ **unified revival/enabling paths** (four runtime paths + the fifth legacy migration path, clearing all three penalty layers);
  ⑤ **P2**: model “first seen” date self-check, one-click cc-switch import, late sticky unbinding (3 or more consecutive 429s in the same session);
  ⑥ **observability surface**: usage endpoint dimensions, hidden-context metering (observation only), cache truth observability, risk-control blind-spot fixes,
  `messageMetadataEvent` alias tolerance; ⑦ **credential pool 3 → 11** (imported ACFarm output + revived three accounts previously misdiagnosed as “token invalid”
  with the correct client pairing). Full local run: **2639 passed / 0 failed**, CI fully green (CI caught one compile failure, fixed in the next commit).
  Ledger: `C:/Users/dwgx1/.dwgx/ops/research-2026-10-13-kiro/dives/CONSOLIDATED-BACKLOG.md` (**outside the repository**, machine-local path; §8–§21).
- **Delivered (early morning 2026-10-14, earlier in the same window)**: 11 high-priority fixes from the code-audit wave went live -
  `countTokensApiUrl` SSRF bypass - atomic-write fallback truncating empty credentials - reopening on first byte without switching accounts - a persistence race that incorrectly disabled healthy accounts -
  lost accounting on live disconnects; the model table also gained 5.5 generation/Fable 5.1 (`9377b0a`) - transparent first-token-timeout retries (`46948e5`) -
  P1-1 read-only login import from the official kiro-cli (`f53d07f`), and more.
- **Egress decision (2026-10-15)**: account-origin egress tunnels (127.0.0.1:18888-18892) are down; the Owner decided **“do not restore yet”**, so the existing accounts remain in use (three recovery options are posted on the board - do not restore them independently).
- **Unresolved (requires Owner decision)**: `trustPrivatePeerAsProxy` defaults to `true` (a host on the same network can forge
  `X-Forwarded-For` to bypass ipAllowlist/ipBlocklist; this is an intentional LAN-compatibility default, and changing it would break deployments that depend on a reverse proxy).
- **Not connected**: newapi channel (awaiting the Owner’s request); skiapi integration (Owner: do it later); three accounts blocked by upstream risk controls awaiting re-enablement.
Do not retarget tags **v1.2.0** / **v1.1.2** / **v1.1.1** — OTA compares GitHub tags with `CARGO_PKG_VERSION`, and the two must match.
Maintainer dirty-tree notes stay off this repository.
