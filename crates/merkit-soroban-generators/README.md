# merkit-soroban-generators

proptest strategies that produce Soroban values inside the ranges the chain actually accepts: token amounts, ledger sequences, timestamps, storage tiers, and account or contract addresses.

```rust
use proptest::prelude::*;
use soroban_testkit_generators::strategies::{ledger_sequence, token_amount};

proptest! {
    #[test]
    fn transfer_never_overflows(amount in token_amount()) {
        // amount: i128 inside a range the chain accepts
    }

    #[test]
    fn ledger_reads_are_bounded(seq in ledger_sequence()) {
        // seq: u32
    }
}
```

- Documentation: <https://Abolax123.github.io/merkit-soroban/crates/generators.html>
- Source: [crates/merkit-soroban-generators](https://github.com/Abolax123/merkit-soroban/tree/main/crates/merkit-soroban-generators)
- Licence: Apache-2.0
