# Contributing to IEEE 754 Explorer

Thank you for your interest in contributing to **IEEE 754 Explorer**!

## Tech Stack

- Rust workspace (`crates/ieee754-core`, `apps/desktop`, `tests`)
- Tauri 2 desktop app & WebAssembly React web app

## Getting Started

1. Fork the repository and create a topic branch from the default branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Set up your local development environment:
   ```bash
   cargo fetch
   ```
3. Run verification before opening a pull request:
   ```bash
   cargo test --workspace
   ```

## Guidelines

- Preserve bit-exact IEEE 754 (`binary32` / `binary64`) conversion behavior and step-by-step explanations.
- Keep pull requests focused on a single logical change.
- Follow existing formatting and lint conventions in the repository.
- Add or update tests whenever you fix a bug or introduce new behavior.
