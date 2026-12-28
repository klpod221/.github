# klpod221/.github

Default community health files (`FUNDING.yml`, future `ISSUE_TEMPLATE/`, `SECURITY.md`) and reusable GitHub Actions workflows for the `klpod221` desktop app ecosystem (`kerminal`, `kreq`, `klpod221-kit`, DB Client, Mail Client).

## Contents

- `FUNDING.yml`: Account-wide default funding links (GitHub Sponsors, Buy Me a Coffee).
- `.github/workflows/rust-ci.yml`: Shared CI (optional GPUI deps, `cargo xtask <cmd>`, `cargo test --workspace`, `cargo clippy`).
- `.github/workflows/gpui-release.yml`: Cross-platform release matrix (Linux x86_64/aarch64, macOS aarch64/x86_64, Windows x64) for Pure-Rust GPUI apps.
- `.github/workflows/tauri-release.yml`: Cross-platform release template for Tauri + Vue apps (e.g. Mail Client).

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
      app-package: kreq-app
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
