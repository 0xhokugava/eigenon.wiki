# Contributing

Eigenon welcomes focused contributions to tests, documentation, CLI examples, circuit validation, OpenQASM interoperability and small behavior-preserving refactors.

## Choose a task

Start with the [prepared good first issues](https://github.com/0xhokugava/eigenon/contribute).

Before beginning:

1. Check that the issue has no assignee or linked pull request.
2. Comment on the issue to say that you would like to work on it.
3. Confirm the scope before starting an architectural change or large feature.
4. Keep one pull request focused on one problem.

## Development workflow

1. Fork the repository if you do not have write access.
2. Create a branch from the latest `master`.
3. Implement one focused change.
4. Add or update tests when behavior changes.
5. Run all required checks.
6. Open a pull request and link the issue when one exists.

Example branch names:

```text
docs/update-architecture
test/non-adjacent-cnot
fix/openqasm-ordering-comment
```

## Required checks

```bash
cargo fmt -- --check
cargo clippy --all-targets --all-features -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features
cargo test
```

The Qiskit integration tests are optional because they require an external Python environment.

## Canonical guide

Read the versioned [CONTRIBUTING.md](https://github.com/0xhokugava/eigenon/blob/master/CONTRIBUTING.md) before opening a pull request. It is the canonical source for contribution requirements and project conventions.
