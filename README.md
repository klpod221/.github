# klpod221/.github

Default community health files and reusable GitHub Actions workflows for the `klpod221` ecosystem (`kerminal`, `kreq`, `klpod221-kit`, DB Client, Mail Client).

## Default Community Health Files

Automatically inherited by any public repository under `klpod221` that does not define its own override:

- [.github/FUNDING.yml](.github/FUNDING.yml): GitHub Sponsors and Buy Me a Coffee links.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1.
- [CONTRIBUTING.md](CONTRIBUTING.md): Contribution guide and Conventional Commits note.
- [SECURITY.md](SECURITY.md): Private vulnerability reporting policy.
- [SUPPORT.md](SUPPORT.md): Where to ask questions and get help.
- [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md): Standard PR checklist.
- [ISSUE_TEMPLATE/bug_report.yml](ISSUE_TEMPLATE/bug_report.yml): Bug report form.
- [ISSUE_TEMPLATE/feature_request.yml](ISSUE_TEMPLATE/feature_request.yml): Feature request form.
- [ISSUE_TEMPLATE/config.yml](ISSUE_TEMPLATE/config.yml): Issue chooser links.

## Reusable Workflows

- [.github/workflows/rust-ci.yml](.github/workflows/rust-ci.yml): Shared CI (optional GPUI deps, `cargo xtask <cmd>`, `cargo test --workspace`, `cargo clippy`).
- [.github/workflows/gpui-release.yml](.github/workflows/gpui-release.yml): Cross-platform release matrix (Linux x86_64/aarch64, macOS aarch64/x86_64, Windows x64) for Pure-Rust GPUI apps.
- [.github/workflows/tauri-release.yml](.github/workflows/tauri-release.yml): Cross-platform release template for Tauri + Vue apps (e.g. Mail Client).

## Caller Examples

### CI (`.github/workflows/ci.yml`)

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: klpod221/.github/.github/workflows/rust-ci.yml@main
    with:
      xtask-cmd: arch
      run-clippy: true
```

### GPUI Release (`.github/workflows/release.yml`)

```yaml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  release:
    uses: klpod221/.github/.github/workflows/gpui-release.yml@main
    with:
      app-name: KReq
      bin-name: kreq
      app-package: kreq-app
      flatpak-app-id: com.klpod221.KReq
      enable-aur: true
      aur-repos: '["kreq","kreq-bin"]'
    secrets: inherit
```

### Tauri + Vue Release (`.github/workflows/release.yml`)

```yaml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  release:
    uses: klpod221/.github/.github/workflows/tauri-release.yml@main
    with:
      app-name: KMail
```
