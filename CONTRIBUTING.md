# Contributing Guide

Thank you for your interest in KiroStudio. Contributions are welcome, whether you are fixing a defect, improving documentation, or proposing a new feature. Please take a few minutes to read this guide before submitting changes so collaboration runs smoothly.

## Development environment

- Rust (2024 edition; installing the latest stable release with `rustup` is recommended)
- Node.js 20+ and pnpm 9+ (frontend)

The frontend artifact `admin-ui/dist` is embedded into the binary at compile time through `rust-embed`, so after changing the frontend you must run `pnpm build` again for the changes to appear in the backend artifact.

```bash
# Backend
cargo run -- -c config/config.json --credentials config/credentials.json
cargo test
cargo fmt         # Format before submitting
cargo clippy      # Static checks

# Frontend
cd admin-ui
pnpm install
pnpm dev          # Local hot reload
pnpm build        # Produce dist/
```

## Submission process

1. Fork this repository to your own account.
2. Create a feature branch from `master`. Use a descriptive name such as `feat/credential-export` or `fix/stream-timeout`.
3. Make your changes and ensure that `cargo fmt`, `cargo clippy`, and `cargo test` all pass.
4. Commit using the convention below.
5. Push the branch and open a Pull Request. Fill in the PR template with the changes, motivation, and test results.
6. Wait for CI and Review, then adjust the changes based on feedback before merging.

Do not push directly to `master`.

## Commit message convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/), using the following format:

```
<type>(<scope>): <description>
```

- **type**: Commit type, as shown in the table below.
- **scope**: Optional affected area, such as `scheduling`, `admin-ui`, `kiro`, `usage`, or `docs`.
- **Description**: Briefly explain the change, start with a verb, and do not add a period at the end. Commit descriptions should follow the project's Chinese-language convention.

| type       | Purpose                                                                             |
|------------|-------------------------------------------------------------------------------------|
| `feat`     | Add a feature                                                                       |
| `fix`      | Fix a defect                                                                        |
| `docs`     | Documentation changes                                                               |
| `style`    | Formatting changes that do not affect logic (spaces, indentation, semicolons, etc.) |
| `refactor` | Refactoring (neither fixes a defect nor adds a feature)                             |
| `perf`     | Performance improvements                                                            |
| `test`     | Add or correct tests                                                                |
| `build`    | Build-system or dependency changes                                                  |
| `ci`       | CI configuration and script changes                                                 |
| `chore`    | Miscellaneous maintenance changes that do not affect source code or tests           |

Examples:

```
feat(scheduling): 均衡模式新增每凭据 RPM 软限流
fix(stream): 修复流式响应缺失 thinking 签名
docs(readme): 补充 Docker 部署示例
refactor(kiro): 抽取协议转换公共逻辑
```

Requirements:

- Each commit should do one thing; avoid mixing unrelated changes.
- Do not use meaningless commit messages such as `update`, `fix bug`, `修改`, or `123`.
- Explain breaking changes in the body under a `BREAKING CHANGE:` section.

## Code style

- Rust changes must pass `cargo fmt` and `cargo clippy` before submission, without introducing new warnings.
- Keep comments and documentation primarily in Chinese, and make them clear and necessary.
- Include corresponding tests for new features and defect fixes; changes must not break existing tests.
- Follow the project’s existing module structure and naming conventions. Do not add dependencies casually; when a new dependency is necessary, explain why in the PR and pin its version.

## Reporting issues

If you find a defect or have a feature suggestion, submit it through [Issues](https://github.com/sant1ago-da-hanoi/kiro-studio/issues) and use the appropriate template to provide reproduction steps, environment details, and expected behavior whenever possible. Do not disclose security issues publicly; contact the maintainers through a private channel.
