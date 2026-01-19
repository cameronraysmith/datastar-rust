# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is the official Rust SDK for [Datastar](https://data-star.dev), a hypermedia framework that uses Server-Sent Events (SSE) for real-time updates. The SDK provides framework integrations for Axum, Rocket, and Warp.

## Repository context

This is a fork. Remotes: `origin` is `cameronraysmith/datastar-rust`, `upstream` is `starfederation/datastar-rust`.
Sync upstream changes with `git fetch upstream && git merge upstream/main`.

The crate implements the SDK specification defined in the upstream Datastar framework repo
(`starfederation/datastar`), specifically `sdk/datastar-sdk-config-v1.json`.
A local clone lives at `~/projects/lakescope-workspace/datastar` for reference.

## Build and development commands

All commands are available via Makefile:

```bash
make check              # Shallow check of rust code (pre-compile)
make clippy             # Run clippy checks
make test               # Run all unit and doc tests
make fmt                # Run the rust formatter
make sort               # Sort TOML dependencies (cargo-sort)
make doc                # Build documentation
make hack               # Test feature matrix compatibility (cargo-hack)
make qa                 # Full quality assurance: lint+check+clippy+doc+test
```

Run examples:

```bash
make hello-axum         # Axum hello-world example
make activity-feed-axum # Axum activity-feed example
make test-suite-axum    # Axum test-suite runner
make hello-rocket       # Rocket hello-world example
make hello-warp         # Warp hello-world example
make activity-feed-warp # Warp activity-feed example
make test-suite-warp    # Warp test-suite runner
```

## CI pipeline

`.github/workflows/CI.yml` runs on push to `main` and on PRs:
format check, clippy, `cargo-sort --check`, `cargo-hack` feature matrix,
tests on ubuntu and macos, and `cargo-semver-checks`.

## Feature flags

- `axum` - Axum framework integration (includes serde, serde_json)
- `rocket` - Rocket framework integration
- `warp` - Warp framework integration (includes serde, serde_json, serde_urlencoded, bytes)
- `tracing` - Enable tracing support
- `http2` - HTTP/2 support

Examples require specific features, e.g. `cargo run --example axum-hello --features axum,tracing`.

## Architecture

The SDK is structured around three core event types that convert to SSE:

- `PatchElements` (`src/patch_elements.rs`) - Patches HTML elements into the DOM using CSS selectors and various modes (outer, inner, append, prepend, before, after, remove, replace)
- `PatchSignals` (`src/patch_signals.rs`) - Updates the client-side signal store with JSON data
- `ExecuteScript` (`src/execute_script.rs`) - Executes JavaScript in the browser (sugar for PatchElements with script tags)

All three convert to `DatastarEvent` (`src/lib.rs`), which implements `Display` for raw SSE output.

Framework-specific modules provide conversions to native SSE event types:
- `src/axum.rs` - `From<*> for axum::response::sse::Event` and `ReadSignals<T>` request extractor
- `src/rocket.rs` - `From<*> for rocket::response::stream::Event`
- `src/warp.rs` - `From<*> for warp::filters::sse::Event`, `read_signals()` filter, and `ReadSignals<T>` wrapper

### Request handling

Axum and Warp integrations provide signal extraction that deserializes Datastar signals from requests (GET via query param, POST/etc via JSON body). Axum uses the `ReadSignals<T>` extractor pattern while Warp provides a `read_signals::<T>()` filter.

## Code style

The crate enforces strict documentation: `#![forbid(missing_docs)]` and `#![forbid(missing_debug_implementations)]`. See `Cargo.toml` for clippy lint configuration.

Minimum supported Rust version: 1.85.0 (edition 2024).

## Gotchas

- `src/consts.rs` header says "auto-generated" but values are manually maintained.
  When the upstream SDK config changes, update this file to match
  `sdk/datastar-sdk-config-v1.json` from `starfederation/datastar`.
- Rocket integration has no `ReadSignals` extractor — only Axum and Warp support signal deserialization.
- The `http2` feature flag is defined but has no conditional compilation in the source.
- `README.md` does not mention Warp support (outdated relative to code).
- Published to crates.io as `datastar`. Known downstream consumer: ironstar (`datastar = "0.3.x"`, axum feature).
