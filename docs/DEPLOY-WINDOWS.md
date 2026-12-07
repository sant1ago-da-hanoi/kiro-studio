# KiroStudio - Windows local deployment guide

Run KiroStudio on Windows as a **persistent local gateway service**. Its core features (forwarding to the Kiro
upstream, the admin panel, credential and pool management, scheduling, rate limiting, and usage statistics) are
**identical** to the Linux server edition. The same Rust code is used, and every Unix-specific behavior (0600 file
permissions and SIGTERM handling) has a `#[cfg(unix)]` compatibility branch on Windows, so no `src/` code changes are required.

> **Design principle**: Windows support is a **pure additive layer**. Only scripts under `deploy/windows/`,
> `.cargo/config.toml` (effective only for Windows targets), and this document are involved; the upstream core code is never modified.
> Therefore, updates to this fork can be pulled with `git pull` with almost no merge conflicts. The Windows
> build stays aligned with the main line.

---

## 〇. Scope / system compatibility (important)

**Runtime environment (end users running the compiled exe):**
| Environment                                       | Support           | Notes                                                                                        |
|---------------------------------------------------|-------------------|----------------------------------------------------------------------------------------------|
| Windows 10 / 11 **x64**                           | ✅ Native         | Primary target; runs by double-clicking                                                      |
| Windows 11 **ARM64** (Snapdragon laptops, etc.)   | ✅ Emulated       | Runs x64 through the system Prism layer; slower but usable                                   |
| Windows Server 2016+                              | ✅                | Same kernel family as Windows 10                                                             |
| Windows **32-bit** (older Windows 10 and earlier) | ❌                | This project ships x64 only. Windows 11 has no 32-bit edition; this is a declining edge case |
| Windows 7 / 8                                     | ⚠️ Not guaranteed | UCRT is not included and TLS stack differs; untested                                         |

**No runtime-library dependency (verified)**: at build time, `.cargo/config.toml` uses `+crt-static` to statically link
the C runtime into the exe. The artifact **does not depend on `VCRUNTIME140.dll`**, so users do not need to preinstall
“Microsoft Visual C++ Redistributable.” The exe depends only on system DLLs included with Windows 10+ (kernel32 / ntdll /
ws2_32 / crypt32 / bcrypt, etc.), so it really runs by double-clicking on **any Win10+ x64 machine**. This avoids the
classic MSVC dynamic-linking problem where a clean machine reports that `VCRUNTIME140.dll` is missing.

> If you **do not use** `.cargo/config.toml` (for example, it was removed during an upstream merge conflict), a default MSVC build
> will depend on VCRUNTIME140.dll, and the exe will not open on machines without the VC++ runtime. Keep this file, or have the target machine install
> [VC++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe).

**Build environment (developers/package maintainers compiling the exe):** Rust + Node are required (see the next section), once only.
End users who receive the compiled exe need no toolchain.

---

## I. Prerequisites (one-time)

| Tool                        | Purpose                                                                            | Get it                                   |
|-----------------------------|------------------------------------------------------------------------------------|------------------------------------------|
| **Rust** (rustc/cargo)      | Compile the exe; requires the `x86_64-pc-windows-msvc` target (the rustup default) | https://rustup.rs                        |
| **Node.js** (including npm) | Build the admin-ui frontend (embedded into the exe at compile time by rust-embed)  | https://nodejs.org (LTS 20+ recommended) |

pnpm is optional: the build script detects it automatically, uses pnpm when available, and otherwise falls back to npm.

Verify the toolchain:
 ```bat
 cargo --version
 node --version
 npm --version
 ```

---

## 0. Scope of Applicability / System Compatibility (Important)

**Runtime environments (running the compiled exe as an end user):**
| Environment                                       | Support           | Notes                                                                                                       |
|---------------------------------------------------|-------------------|-------------------------------------------------------------------------------------------------------------|
| Windows 10 / 11 **x64**                           | ✅ Native         | Primary target; runs by double-clicking                                                                     |
| Windows 11 **ARM64** (Snapdragon laptops, etc.)   | ✅ Emulated       | Runs x64 through the system Prism layer; reduced performance but usable                                     |
| Windows Server 2016+                              | ✅                | Same kernel as Windows 10                                                                                   |
| Windows **32-bit** (older Windows 10 and earlier) | ❌                | This project only provides x64 builds. Windows 11 has no 32-bit edition, making this a deprecated edge case |
| Windows 7 / 8                                     | ⚠️ Not guaranteed | UCRT is not included by default and TLS stack differences; untested                                         |

**Zero runtime-library dependencies (verified in testing)**: At build time, `+crt-static` in
`.cargo/config.toml` statically links the C runtime into the exe, so the binary **does not depend on `VCRUNTIME140.dll`** (users do not need to preinstall the
“Microsoft Visual C++ Redistributable”). The exe only depends on system DLLs included with Windows 10+
(kernel32 / ntdll / ws2_32 / crypt32 / bcrypt, etc.), truly allowing it to run by double-clicking on **any Windows 10+ x64
machine**. This solves the classic problem where the default MSVC dynamic linking causes “VCRUNTIME140.dll
missing” errors on a clean machine.

> If you **do not use** `.cargo/config.toml` (for example, it was removed during an upstream merge conflict), the default MSVC build's
> exe will depend on VCRUNTIME140.dll. It will not open on machines without the VC++ runtime installed. Be sure to retain
> this file, or have the target machine install the
> [VC++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe).

**Build environment (compiling the exe for development/packaging)**: Rust + Node are required (see the next section), but only once.
End users who receive the compiled exe do not need any toolchain.

---

## I. Prerequisites (One-Time Setup)

| Tool                        | Purpose                                                                            | Download                                 |
|-----------------------------|------------------------------------------------------------------------------------|------------------------------------------|
| **Rust** (rustc/cargo)      | Compile the exe; requires the `x86_64-pc-windows-msvc` target (the rustup default) | https://rustup.rs                        |
| **Node.js** (including npm) | Build the frontend admin-ui (embedded into the exe at compile time by rust-embed)  | https://nodejs.org (LTS 20+ recommended) |

pnpm is optional: the build script detects it automatically. If pnpm is available, it uses pnpm; otherwise, it falls back to npm.

Verify the toolchain:
```bat
cargo --version
node --version
npm --version
```

---

## II. Getting Started from Scratch (First Run)

### 1. Compile
Run this from the project root (`D:\Project\KiroStudio`), or double-click `build.bat`:
```bat
deploy\windows\build.bat
```
It will: build the frontend into `admin-ui\dist` → run `cargo build --release` → produce
`target\release\kirostudio.exe` (approximately 14 MB; the frontend is bundled into the exe, so it runs as a single file).

### 2. Start by Double-Clicking (Automatic Configuration Setup)
Double-click `deploy\windows\start.bat` (recommended), or run this from the project root:
```bat
deploy\windows\start.bat
```
On the first launch, the bootstrap launcher will **automatically detect and generate the configuration**—you **do not need to prepare any files manually**:
- If `config.json` does not exist (or its key is invalid, a placeholder, or the file is corrupted), it automatically generates a config.json with a **strong random
  key** (`host=127.0.0.1`, `port=8990`). Before overwriting, it backs up the old file as
  `config.json.bak.<timestamp>`, so your existing configuration is never silently discarded.
- If `credentials.json` does not exist, it automatically creates an empty account pool `[]` (add accounts from the panel after startup).
- The console prints the generated `adminApiKey` / `apiKey` and the panel address in a **large bordered display**. Copy and save them.

On subsequent launches, if the configuration is valid, the launcher does not regenerate or print the keys. It directly starts the gateway (idempotently).

Seeing `Starting Anthropic API endpoint: 127.0.0.1:8990` means startup succeeded.

> Note: The bootstrap logic is entirely in `deploy\windows\start.ps1` (the PowerShell launcher) and **does not modify
> any `src/` code**—it only completes the configuration before starting the exe. Upstream updates therefore cause zero conflicts.

### 3. Access
- Admin panel: `http://127.0.0.1:8990/admin` (log in with the printed `adminApiKey`)
- After logging in, open the “Credentials / Account Pool” page and add a Kiro account (social / IDC / Microsoft SSO) to start using the service.
- Gateway address (for Claude Code / SDK): `http://127.0.0.1:8990`; include
  `x-api-key: <your apiKey>` or `Authorization: Bearer <your apiKey>` in the request headers.

The port is determined by the `port` in config.json (8990 by default).

> **Differences between the three scripts**:
> - `start.bat` (recommended): **Bootstrap-oriented**; automatically detects/generates configuration, prints keys, and starts with a supervision loop. Suitable for first use or moving to a new machine.
> - `run.bat`: **Start only**; does not touch the configuration, requires you to have prepared config.json, and starts with a supervision loop. Suitable for routine startup after configuration.
> - `update.bat`: **Follows upstream updates**; runs git pull and rebuilds the frontend and exe. See “III. Routine Maintenance”.
>
> Both start.bat and run.bat include a **supervision loop**, enabling the panel’s “one-click restart” and crash recovery on Windows.

### Manually Preparing the Configuration (Optional, if You Do Not Want to Use the Bootstrap)
If you want to write the configuration yourself: copy `config.example.json` to `config.json`, and change `apiKey` and `adminApiKey` to strong random values. ⚠️ **Two pitfalls**: ① `config.example.json` contains `//` comments, which the backend does not accept. Delete all comment lines so that it contains pure JSON. ② When saving, it must be **UTF-8 without BOM** (Notepad’s “Save As” option for UTF-8 may add a BOM, causing the backend to report `expected value at line 1 column 1`. In VSCode, select “UTF-8” rather than “UTF-8 with BOM”). Using the `start.bat` bootstrap avoids this issue.

---

## III. Routine Maintenance (Manual, No Automatic Startup)

### Stop
- **Stop the service completely**: Close the log window for start.bat / run.bat, or press `Ctrl-C` in the window
  (`run.bat` will ask `Terminate batch job (Y/N)?`; press `Y`). When the exe receives Ctrl-C, it
  performs a graceful shutdown and waits for in-flight requests to drain.

### Restart
Both methods are available:
- **Panel “One-Click Restart” (supported!)**: start.bat / run.bat now include a **supervision loop**
  (equivalent to Linux systemd `Restart=always`). After the gateway process exits cleanly (exit 0),
  the script automatically starts it again. Therefore, the “Restart Service” button on the admin panel settings page now **works normally** on Windows: click it → the process exits cleanly → the script restarts it after 2 seconds, and the service recovers automatically.
- **Manual restart**: Close the window → double-click start.bat / run.bat again.

> **How the supervision loop distinguishes “restart” from “stop”**: If the gateway exits cleanly after running for a while (panel restart/OTA), it restarts it.
> If the user presses Ctrl-C or closes the window, it stops without restarting. If the gateway exits within 10 seconds after startup (usually due to incorrect configuration or a port conflict), the script retries with backoff. After 5 consecutive failures, it stops and reports an error instead of printing indefinitely.

### Update / Repair (Follow Upstream)
**Recommended: double-click `deploy\windows\update.bat`** (one step):
```bat
deploy\windows\update.bat         REM Check for a clean working tree → git pull → rebuild frontend+exe
```
It will: confirm that there are no uncommitted changes (if there are, it prompts you to commit/stash them and never discards your changes) → check whether the gateway is running (if it is, it prompts you to stop it first, because Windows locks a running `.exe` and prevents overwriting it during recompilation)
→ `git pull --ff-only` → invoke `build.bat` to rebuild. After completion, follow the “Restart” procedure above and reopen the window
to load the new exe.

> **Why update.bat is more comprehensive than panel OTA replacement**: `git pull` obtains **all
> latest changes** on master, while panel OTA can only upgrade to the version corresponding exactly to a GitHub Release tag.

Manual step-by-step is also possible:
```bat
git pull
deploy\windows\build.bat
```
Because Windows support is a purely incremental layer, `git pull` generally does not conflict with `deploy/windows/`.

> ✅ **The admin panel’s “OTA Online Update” button is now available on Windows** (fixed as of v0.6.6; standalone self-restart supported as of v0.7.5): according to the platform, it downloads the **Windows binary** (`kirostudio-windows-x86_64.exe`),
> uses “rename the running exe → .bak, then place the new binary at the original path” to work around the Windows file lock. If replacement fails, it automatically rolls back (without leaving a missing exe); `.sha256` is verified only through a direct connection to github.com to prevent mirror poisoning.
> After a successful upgrade, it **automatically restarts and loads the new version**: when running the exe directly by double-clicking, the process itself spawns a background helper, waits for the old process to exit and the port to be released, then starts the new exe from the original path; when running under the start.bat/run.bat supervision loop, the script restarts it. Neither method requires a manual restart.
>
> `update.bat` (`git pull` + `build.bat`) is still **more comprehensive**: `git pull` obtains **all latest changes** on master, while panel OTA can only upgrade to the version corresponding exactly to a GitHub Release tag.
> Use `update.bat` to “track the latest master”; use panel OTA to “upgrade to the most recent release with one click”.

### View Logs
Foreground-mode logs appear directly in the window. To save them, redirect output when starting:
```bat
target\release\kirostudio.exe > kirostudio.log 2>&1
```
or set the log level before starting the window: `set RUST_LOG=debug` (`run.bat` defaults to info).

---

## IV. Differences Between the Windows and Linux Server Editions

| Item                                                    | Linux server             | Windows local                                                                        |
|---------------------------------------------------------|--------------------------|--------------------------------------------------------------------------------------|
| Core gateway functions                                  | ✅                       | ✅ Identical                                                                         |
| Admin panel / account pool / scheduling / rate limiting | ✅                       | ✅ Identical                                                                         |
| Sensitive file permissions                              | 0600 (owner read/write)  | Uses NTFS ACL (`#[cfg(unix)]` branch skipped; a non-shared directory is recommended) |
| Graceful-shutdown signals                               | Ctrl-C + SIGTERM         | Ctrl-C only (close window/stop process)                                              |
| Process supervision / auto-restart                      | systemd `Restart=always` | ✅ Built-in supervision loop in start.bat/run.bat (equivalent)                       |
| Admin “one-click restart” button                        | ✅ Started by systemd    | ✅ Started by the script supervision loop                                            |
| Admin “OTA online update” button                        | ✅ Replaces musl binary  | ❌ Not applicable; use `update.bat` (git pull + rebuild)                             |
| Start on boot                                           | systemd enable           | Not needed (start manually as needed)                                                |

**Conclusion**: As a local gateway, no functionality is missing. The only Windows-inapplicable feature is **replacing the binary through panel OTA**
(Linux musl format plus renaming a running exe does not work on Windows). `update.bat` (`git pull` + rebuild) provides an equivalent replacement and covers more changes. **One-click restart and crash recovery are supported by the script supervision loop**; automatic startup is intentionally not provided.

---

## V. Frequently Asked Questions

**Q: The window flashes and closes immediately.**
This is usually caused by a missing or malformed config.json, or by a port conflict. `run.bat` ends with `pause` and normally stays open to display the error. If it really exits immediately, run `target\release\kirostudio.exe` manually from a command prompt to see the error.

**Q: Port 8990 is already in use.**
Change the `port` in config.json to another port, such as 8991, and restart.

**Q: Other devices on the LAN cannot connect.**
Change `host` in config.json to `0.0.0.0` and allow the corresponding port through Windows Firewall. The gateway will then be exposed to the LAN, so make sure `apiKey` is a strong random value.

**Q: The build reports that admin-ui\dist cannot be found.**
Run `build.bat` first. It builds the frontend before compiling. Do not run `cargo build` directly: rust-embed requires `admin-ui\dist\index.html` to exist at compile time.

