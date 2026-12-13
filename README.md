# rsemu-cpu-z80

[![CI](https://github.com/rsemu/rsemu-cpu-z80/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-cpu-z80/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-cpu-z80.svg)](https://crates.io/crates/rsemu-cpu-z80)
[![docs.rs](https://img.shields.io/docsrs/rsemu-cpu-z80)](https://docs.rs/rsemu-cpu-z80)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Zilog Z80 CPU core for the rsemu emulator.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

Add these dependencies to `Cargo.toml`.

```toml
[dependencies]
rsemu-core = "0.2"
rsemu-cpu-z80 = { version = "0.2", features = ["cpu-z80"] }
```

Put this in `src/main.rs` and run `cargo run` to check the registered classes.

```rust
use rsemu_core::machine::Catalog;

fn main() -> rsemu_core::Result<()> {
    let mut catalog = Catalog::new();
    rsemu_cpu_z80::register(&mut catalog)?;
    assert!(catalog.registry().get("cpu.z80").is_some());
    Ok(())
}
```

Component features include `cpu-z80`, `machine-z80-mini`.
The default features are `std` and `cpu-z80`. See [Cargo.toml](Cargo.toml) for
the full feature list. For a `no_std` build with `alloc`, set `default-features
= false` on both dependencies and keep the component features you need.

This crate depends on `rsemu-core`.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-cpu-z80
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
