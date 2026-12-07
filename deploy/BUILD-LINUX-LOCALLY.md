# Build a Linux Binary Locally (Without GitHub Actions)

> Established through testing on 2026-08-07. **An independent path for switching servers, losing network access, or unavailable Actions.**
> The local machine is macOS arm64; the target is Linux x86_64 (VPS).

## One command

```bash
cd <worktree>
export PATH="$HOME/.cargo/bin:$PATH"      # ⚠️ Required; see “Pitfall 1” below
cargo zigbuild --release --no-default-features --target x86_64-unknown-linux-musl
# Artifact: target/x86_64-unknown-linux-musl/release/kirostudio
# Tested: 3m03s (cold cache), 15.6MB
```

Prerequisites (already installed; check with `brew list`): `zig` 0.16.0 + `cargo-zigbuild`,
and the rustup `x86_64-unknown-linux-musl` target.

`cargo zigbuild` uses zig as the C cross-linker ⇒ avoids `rusqlite`(bundled)'s requirement for
`x86_64-linux-musl-gcc`; **`musl-cross` is not needed** (it is not in the default brew tap
and takes about 20 minutes to compile from source).

## Pitfall 1: `cargo` points to Homebrew's Rust by default, which has no musl std

```
which -a cargo  →  /opt/homebrew/bin/cargo      ← selected by default
rustc --print sysroot → /opt/homebrew/Cellar/rust/1.97.1
```

`.cargo/bin` is **not** on the PATH in `~/.zshrc`, so the Homebrew version always takes precedence.
Cross-compiling with it reports:

```
error[E0463]: can't find crate for `core`
  = note: the `x86_64-unknown-linux-musl` target may not be installed
```

**This error is misleading**: the target is installed under the rustup toolchain
(`~/.rustup/toolchains/stable-aarch64-apple-darwin/lib/rustlib/x86_64-unknown-linux-musl/`,
where `libcore`/`libstd` are present), but Homebrew's rustc cannot see it.
⇒ **Before cross-compiling, you must run `export PATH="$HOME/.cargo/bin:$PATH"`.**

(`cargo` from either installation is fine for local tests/clippy; this constraint applies only to cross-compilation.)

## Pitfall 2: The artifact's SHA differs from CI's SHA. This is normal, not drift

| Source                   | `file` output                             | First 8 of sha256 |
|--------------------------|-------------------------------------------|-------------------|
| CI (Actions, musl-tools) | `ELF ... **static-pie** linked, stripped` | `8d056859`        |
| Local (cargo zigbuild)   | `ELF ... **statically** linked, stripped` | `61f2c91d`        |

The same source and target can produce different bytes because the linker and toolchain differ.
**Do not compare SHA values to check whether “the local build == the CI build”; they will never match.**
SHA has one purpose: **proving that “the uploaded file == the locally compiled file”** (the same file is identical at both ends).

To prove that “this binary contains this change,” use a content assertion:

```bash
deploy/has_literal.py <binary> "$(printf '%s' 'the Chinese literal specific to this change' | base64 | tr -d '\n')"
```

## Pitfall 3: `target/` may contain an outdated artifact

This has happened in testing: `target/x86_64-unknown-linux-musl/release/kirostudio` was `205cc0bb`
(the one explicitly marked “outdated and must be rebuilt” in the handoff document), and it was nearly pushed to production by mistake.

**After compiling, check the mtime and SHA; do not assume that cargo rebuilt the artifact.**
`cargo` may report `Finished` while reusing the cache. The “1/5 local binary assertion” in
`verified-deploy.sh` exists specifically to catch this (the incremental-build trap).

## Complete deployment flow (including content assertions)

```bash
cd <worktree>
export PATH="$HOME/.cargo/bin:$PATH"
cargo zigbuild --release --no-default-features --target x86_64-unknown-linux-musl

# Four gates (run in the same worktree; either cargo installation is fine)
cargo test --no-default-features
cargo clippy --no-default-features --all-targets
cd admin-ui && npx tsc -b && \
  node --import ./tests/tsx-loader-register.mjs --test 'tests/*.test.ts' && cd ..
#   ⚠️ Frontend tests must include --import ...tsx-loader-register.mjs; otherwise fire-candidates
#      reports ERR_UNKNOWN_FILE_EXTENSION for .tsx (a false red result). The invocation in the test-file header is outdated.
#   ⚠️ admin-ui/dist must exist (rust-embed embeds it at compile time); without it, cargo reports E0599.

deploy/verified-deploy.sh target/x86_64-unknown-linux-musl/release/kirostudio \
  --must 'the Chinese literal specific to this change' \
  --must-not 'the replaced old wording'
```
