# Build from source

Requirements: Rust 1.95 (pinned in `rust/rust-toolchain.toml`, so `rustup` picks it up).

```sh
git clone https://github.com/damt-xyz/ocy.git
cd ocy/rust
cargo build -p ocy-app --release
cargo test --workspace
# cross-compiling from Linux or WSL:
cargo xwin build --target x86_64-pc-windows-msvc
```

The C# 0.1.x source (`src/`, `Ocy.slnx`) stays in the repo for reference.

## Contributing

Issues and ideas are welcome. Before a larger change, open an issue so we can agree on the approach. The build must
stay at 0 warnings, and new behaviour needs tests. Project conventions are in [AGENTS.md](../../AGENTS.md), and the
rest of the documentation is listed in [docs/README.md](../README.md).
