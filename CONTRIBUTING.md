# Contributing

Thank you for your interest in contributing to **klpod221** projects!

## How to Contribute

1. **Fork** the repository you want to contribute to.
2. **Create a branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Make your changes** following the repository's existing conventions and architecture.
4. **Run checks locally** before opening a PR:
   ```bash
   # In Rust apps with xtask (kerminal, kreq, etc.)
   cargo xtask ci
   cargo clippy --workspace --all-targets

   # Or in library workspaces
   cargo test --workspace --all-features
   ```
5. **Commit** your changes using Conventional Commits:
   - `feat:` new feature
   - `fix:` bug fix
   - `refactor:` code refactoring without behavior change
   - `docs:` documentation updates
   - `chore:` tooling, dependencies, CI
6. **Open a Pull Request** describing what changed and why. Include screenshots for UI changes.

## Reporting Bugs & Requesting Features

- Search existing issues first to avoid duplicates.
- Use the provided issue templates so maintainers have the details needed to reproduce or evaluate your request.
- Do **not** open public issues for security vulnerabilities — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions will be licensed under the same license as the target repository (typically **MIT** for shared libraries like `klpod221-kit`, and **GPL-3.0-or-later** for desktop applications).
