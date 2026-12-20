# SigmaOS-anything-as-a-service

Service supervisor for SigmaOS — lifecycle state machine (idle → running → stopped) for arbitrary commands exposed as services.

- **Category:** System
- **Engine:** supervision
- **Language:** Rust

## Usage

```sh
sigmaos-anything-as-a-service <command>
```

`supervisor.rs` implements fail-fast state transitions; pairs with the SigmaOS service layer.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
