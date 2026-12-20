# MacPaws

A lightweight, customisable floating task bar for macOS, written in Rust and drawn directly with AppKit. The command panel, timers, settings, and shortcuts also run on Linux as a terminal panel.

See [`rust/README.md`](rust/README.md) for the full documentation, build instructions, configuration reference, and verification status.

## Quick start

macOS:

```sh
cd rust
brew bundle --file=requirements.txt
./scripts/make-app.sh
open MacPaws.app
```

Linux:

```sh
cd rust
cargo build --release
./target/release/macpaws
```

# SUPPORT ME ON SOLFLARE : 8Y8EWh13A1pHjTA7FSyQroj65WD3ks5kcw3QwQCS8a3

## License

MIT
