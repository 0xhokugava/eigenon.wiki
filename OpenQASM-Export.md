# OpenQASM Export

Eigenon exports supported circuits as OpenQASM 2.0 or OpenQASM 3.0 while preserving qubit indices.

## Export from the CLI

OpenQASM 2.0 is the default:

```bash
cargo run --quiet -- export-openqasm \
  --qubits 2 \
  --gate h:0 \
  --gate cnot:0,1
```

Select OpenQASM 3.0 explicitly:

```bash
cargo run --quiet -- export-openqasm \
  --qubits 2 \
  --gate h:0 \
  --gate cnot:0,1 \
  --qasm-version 3
```

## Supported operations

Both exporters support:

* `I`, `X`, `Y`, `Z`, `H`, `S` and `T`
* CNOT and CZ
* classical registers
* measurement operations

## Current limitations

The exporters do not currently support:

* MCX or MCZ
* custom gates
* parameterized gates
* OpenQASM import

Unsupported operations return an explicit export error instead of generating invalid OpenQASM.

## Ordering and validation

Qubit `0` remains the least significant bit. See [[Circuit and Qubit Conventions]] before comparing exported state vectors with external tools.

The repository includes optional Qiskit validation. Follow the canonical [validation guide](https://github.com/0xhokugava/eigenon/blob/master/validation/qiskit/README.md) for setup and commands.

Implementation details and Rust examples live in [`src/export/openqasm.rs`](https://github.com/0xhokugava/eigenon/blob/master/src/export/openqasm.rs).
