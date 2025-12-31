# Rust Cross-Compilation with SSL

This Dockerfile provides a multi-stage build environment for cross-compiling Rust applications to musl targets (e.g., aarch64-unknown-linux-musl), with SSL support.

## Features

- Cross-compilation for musl targets
- SSL development libraries
- Development and production stages
- Binary compression with UPX
- Minimal runtime image using scratch + Alpine certs
- Optimized dependency caching with cargo-build-dependencies

Note: `cargo-build-dependencies` is a tool that caches build dependencies separately from source code, enabling faster rebuilds in Docker multi-stage builds by avoiding re-downloading dependencies when only source files change.

## Usage

Build for a specific target:

```bash
docker build --build-arg TARGET=aarch64-unknown-linux-musl -t my-rust-app .
```

Use in development:

```bash
docker build --target dev -t my-rust-app-dev .
```

