# Getting Started

## Prerequisites

You need Git and a stable Rust toolchain with Rust 2024 edition support. Rust 1.85 or newer supports this edition. Eigenon CI follows the latest stable toolchain.

## Build and test

```bash
git clone https://github.com/0xhokugava/eigenon.git
cd eigenon
cargo test
```

Run the Bell-state example:

```bash
cargo run --example bell
```

Expected state:

```text
Bell state: (0.707 + 0.000i)|00> + (0.707 + 0.000i)|11>
```

## Run a circuit from the CLI

```bash
cargo run --bin eigenon -- run \
  --qubits 2 \
  --gate h:0 \
  --gate cnot:0,1
```

Install the local binary when you want to call `eigenon` directly:

```bash
cargo install --path .
eigenon run --qubits 2 --gate h:0 --gate cnot:0,1
```

## Generate local API documentation

```bash
cargo doc --no-deps --all-features --open
```

## Next steps

Read [[Circuit and Qubit Conventions]] before interpreting basis-state indices or adding controlled gates. The [README](https://github.com/0xhokugava/eigenon/blob/master/README.md) contains the complete CLI overview.
