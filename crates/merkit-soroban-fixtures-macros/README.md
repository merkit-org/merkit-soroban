# merkit-soroban-fixtures-macros

Procedural macros backing `merkit-soroban-fixtures`' declarative mock contracts (`#[mock_contract]`).

Part of the [Stellar Crucible](https://github.com/Abolax123/merkit-soroban) testing toolkit for Soroban smart contracts.

## Usage

This crate is re-exported through `merkit-soroban-fixtures` and is not usually depended on directly. Enable declarative mock contracts via `merkit-soroban-fixtures`:

```rust
use soroban_testkit_fixtures::{mock_contract, MockContractBuilder};
```

See the [merkit-soroban documentation](https://Abolax123.github.io/merkit-soroban/) for worked examples and API reference.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](../../LICENSE) for details.
