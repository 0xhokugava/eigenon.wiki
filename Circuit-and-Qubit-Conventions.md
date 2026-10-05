# Circuit and Qubit Conventions

These conventions are part of Eigenon's public behavior. Keep them explicit in code, tests, documentation and exported circuits.

## Qubit ordering

Eigenon uses little-endian qubit indexing:

```text
q0 = least significant bit
```

Printed basis states use standard binary order, so `q0` appears as the rightmost bit:

```text
X(q0) |0000> = |0001>
```

For two qubits, state-vector indices map as follows:

```text
index 0 -> |00>
index 1 -> |01>
index 2 -> |10>
index 3 -> |11>
```

## Controlled gates

Public APIs use control arguments before the target:

```text
cnot(control, target)
cz(control, target)
mcx(controls, target)
mcz(controls, target)
```

CLI examples follow the same order:

```text
cnot:0,1
cz:0,1
mcx:0,1:2
mcz:0,1:2
```

## Generic local gates

For a generic local `k`-qubit matrix:

```text
targets[0]     -> most significant local matrix bit
targets[k - 1] -> least significant local matrix bit
```

This local-matrix convention is distinct from global state-vector endianness and should be stated whenever target order matters.

## Where the convention applies

The convention must remain consistent across the Circuit API, CLI, dense baseline, matrix-free engine, Dirac output and OpenQASM export.

See the canonical [architecture document](https://github.com/0xhokugava/eigenon/blob/master/docs/ARCHITECTURE.md) for implementation details.
