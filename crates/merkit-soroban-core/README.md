# merkit-soroban-core

Budget snapshots, budget guards, error decoding and storage inspection — the primitives the rest of [merkit-soroban](https://github.com/Abolax123/merkit-soroban) is built on.

```rust
use soroban_testkit_core::budget::BudgetGuard;
use soroban_testkit_core::error::{DecodedError, ErrorRegistry};
use soroban_testkit_core::storage::StorageSnapshot;

BudgetGuard::new("increment").cpu_ceiling(20_000_000).run(&env, || client.increment(&caller, &1));
let decoded = DecodedError::from_error_with(&error, &registry);
let diff = before.diff(&StorageSnapshot::capture(&env, &contract));
```

- Documentation: <https://Abolax123.github.io/merkit-soroban/crates/core.html>
- Source: [crates/merkit-soroban-core](https://github.com/Abolax123/merkit-soroban/tree/main/crates/merkit-soroban-core)
- Licence: Apache-2.0
