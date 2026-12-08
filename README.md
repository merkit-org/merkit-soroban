# merkit-soroban

A comprehensive testing and debugging toolkit for [Soroban](https://developers.stellar.org/docs/smart-contracts) smart contracts on the Stellar network.

**📖 Documentation: [Abolax123.github.io/merkit-soroban](https://Abolax123.github.io/merkit-soroban/)** · **Telegram: [t.me/+_tukd5_0gtM1MzA0](https://t.me/+_tukd5_0gtM1MzA0)**

[![Docs](https://img.shields.io/badge/docs-mdBook-1a2f6b.svg)](https://Abolax123.github.io/merkit-soroban/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.91%2B-orange.svg)](https://www.rust-lang.org)
[![Soroban SDK](https://img.shields.io/badge/soroban--sdk-28-purple.svg)](https://docs.rs/soroban-sdk)
[![CI](https://github.com/Abolax123/merkit-soroban/actions/workflows/ci.yml/badge.svg)](https://github.com/Abolax123/merkit-soroban/actions/workflows/ci.yml)
[![Budget baseline](https://github.com/Abolax123/merkit-soroban/actions/workflows/budget-baseline.yml/badge.svg)](https://github.com/Abolax123/merkit-soroban/actions/workflows/budget-baseline.yml)
[![Release](https://img.shields.io/github/v/release/Abolax123/merkit-soroban?label=release&color=brightgreen)](https://github.com/Abolax123/merkit-soroban/releases/latest)
[![crates.io](https://img.shields.io/crates/v/merkit-soroban-core?label=crates.io&color=brightgreen)](https://crates.io/crates/merkit-soroban-core)
[![Stellar Wave](https://img.shields.io/badge/Stellar%20Wave-Drips-5319E7.svg)](https://www.drips.network/wave/stellar)

> Part of the **Stellar Crucible** smart contract engineering suite:
> - **[merkit-soroban](https://github.com/Abolax123/merkit-soroban)** — Dynamic property testing, mock ledger harnesses, and event matchers.
> - **[soroban-guard](https://github.com/Abolax123/soroban-guard)** — AST static security auditing and testkit invariant synthesizer.
> - **[soroban-bench](https://github.com/Abolax123/soroban-bench)** — Macro-benchmarking, gas regression baselines, and storage rent simulations.

## Documentation

| Guide | Read it |
|-------|---------|
| Introduction & architecture | [Docs home](https://Abolax123.github.io/merkit-soroban/) |
| Installation | [Getting started](https://Abolax123.github.io/merkit-soroban/getting-started/installation.html) |
| First test in 5 minutes | [Quick start](https://Abolax123.github.io/merkit-soroban/getting-started/quick-start.html) |
| Troubleshooting | [Troubleshooting](https://Abolax123.github.io/merkit-soroban/getting-started/troubleshooting.html) |
| Crate references | [core](https://Abolax123.github.io/merkit-soroban/crates/core.html) · [assert](https://Abolax123.github.io/merkit-soroban/crates/assert.html) · [fixtures](https://Abolax123.github.io/merkit-soroban/crates/fixtures.html) · [generators](https://Abolax123.github.io/merkit-soroban/crates/generators.html) |
| Recipes | [Testing patterns](https://Abolax123.github.io/merkit-soroban/guides/testing-patterns.html) · [Worked example: counter](https://Abolax123.github.io/merkit-soroban/guides/counter-example.html) · [Worked example: token](https://Abolax123.github.io/merkit-soroban/guides/token-example.html) · [Budget-aware testing](https://Abolax123.github.io/merkit-soroban/guides/budget-testing.html) · [Property testing](https://Abolax123.github.io/merkit-soroban/guides/property-testing.html) |
| Contribute & earn | [Contributing guide](https://Abolax123.github.io/merkit-soroban/contributing.html) · [Roadmap](https://Abolax123.github.io/merkit-soroban/roadmap.html) |

## Why Testkit?

Soroban's official SDK provides solid testing primitives, but developers still face daily friction:

- **Verbose test setup** — every test manually creates environments, registers contracts, generates addresses
- **Raw event/auth assertions** — matching on tuples with no ergonomic helpers
- **No budget visibility** — tests pass locally but fail on-chain due to resource exhaustion
- **Heavyweight mocking** — writing full mock contracts just to stub a dependency
- **No property testing primitives** — building Soroban-aware generators from scratch

Testkit fills these gaps with domain-specific tooling that complements (not replaces) the official SDK.

## Crates

| Crate | Description |
|-------|-------------|
| [`merkit-soroban-core`](crates/merkit-soroban-core) | Budget snapshots, error decoding, memory pressure profiles, storage inspection |
| [`merkit-soroban-assert`](crates/merkit-soroban-assert) | Ergonomic assertion matchers for events and authorizations |
| [`merkit-soroban-fixtures`](crates/merkit-soroban-fixtures) | Reusable test context builder, ledger control, archival sweeps and declarative mock contracts |
| [`merkit-soroban-fixtures-macros`](crates/merkit-soroban-fixtures-macros) | `#[mock_contract]`, the attribute behind declarative mock contracts |
| [`merkit-soroban-generators`](crates/merkit-soroban-generators) | Soroban-aware property testing strategies for proptest, and `Arbitrary` impls for cargo-fuzz |
| [`merkit-soroban-mock`](crates/merkit-soroban-mock) | `#[mock_contract]`: generate mock dependency contracts from a trait |

## Quick Start

Add to your contract's `Cargo.toml`, from [crates.io](https://crates.io):

```toml
[dev-dependencies]
merkit-soroban-fixtures = "0.5.0"
merkit-soroban-assert = "0.5.0"
```

If you would rather pin the source, the same crates resolve from the release tag — a tag always points at a commit whose CI is green:

```toml
[dev-dependencies]
merkit-soroban-fixtures = { git = "https://github.com/Abolax123/merkit-soroban", tag = "v0.5.0" }
merkit-soroban-assert = { git = "https://github.com/Abolax123/merkit-soroban", tag = "v0.5.0" }
```

### Test Fixtures

Eliminate boilerplate with reusable test contexts:

```rust
use soroban_testkit_fixtures::builder::TestContextBuilder;

#[test]
fn test_transfer() {
    let ctx = TestContextBuilder::new()
        .with_users(3)
        .build();

    // ctx.env, ctx.admin, ctx.users are ready to use
    let sender = &ctx.users[0];
    let receiver = &ctx.users[1];

    // ... register contract, invoke, assert
}
```

### Event Assertions

Replace raw tuple matching with expressive matchers:

```rust
use soroban_testkit_assert::events::EventMatcher;

#[test]
fn test_emits_transfer_event() {
    let env = Env::default();
    env.mock_all_auths();

    // ... invoke contract function

    EventMatcher::new(&env)
        .from_contract(&contract_id)
        .with_topic("Transfer")
        .assert_emitted();

    // ... and assert on what the event carried, not only that it fired
    EventMatcher::new(&env)
        .with_topic("Transfer")
        .assert_data_matches(|data| data.deserialize::<i128>() == Some(1_000));
}
```

Each matcher reads the call that just ran. `EventLog` gathers several calls so one assertion speaks about the sequence:

```rust
use soroban_testkit_assert::events::EventLog;

let mut log = EventLog::new(&env);
client.transfer(&sender, &receiver, &100);
log.collect();
client.close_offer(&sender);
log.collect();

log.matcher().with_topic("Transfer").assert_count(1);
log.matcher().with_topic("Refund").assert_not_emitted();
```

### Budget Tracking

Catch resource issues before deployment:

```rust
use soroban_testkit_core::budget::BudgetGuard;

#[test]
fn test_budget_within_limits() {
    BudgetGuard::new("transfer")
        .cpu_ceiling(1_000_000)
        .mem_ceiling(100_000)
        .baseline(recorded_cost)      // from a committed JSON file
        .tolerance_percent(10)
        .run(&env, || client.transfer(&sender, &receiver, &1000));
}
```

A call that crosses a ceiling or grows past its recorded cost fails the test with
one parseable line per breach, so a budget regression shows up in CI as a diff
rather than as a surprise on mainnet.

### Property Testing

Generate realistic Soroban values:

```rust
use proptest::prelude::*;
use soroban_testkit_generators::strategies;

proptest! {
    #[test]
    fn test_balance_invariants(amount in strategies::token_amount()) {
        // amount is always a valid token balance (0..1e15)
    }
}
```

## Project Structure

```
merkit-soroban/
├── crates/
│   ├── merkit-soroban-core/         # Budget, error, storage utilities
│   ├── merkit-soroban-assert/       # Event and auth assertion matchers
│   ├── merkit-soroban-fixtures/     # Test context builder and fixtures
│   ├── merkit-soroban-generators/   # Property testing strategies, arbitrary impls
│   └── merkit-soroban-mock/         # #[mock_contract] proc macro
├── examples/
│   ├── counter/        # Contract + integration tests using every crate
│   │                   # + budget.json: the costs CI holds them to
│   ├── token/          # ERC-20 style contract, one test file per crate
│   ├── bounty_escrow/  # Bounty escrow with multi-signature release
│   ├── subscription/   # Recurring billing drawn from a token allowance
│   └── multisig_vault/ # Timelocked M-of-N treasury, one test file per crate
├── docs/                     # mdBook documentation source (theme/custom.css)
├── .github/                  # CI, docs deploy, budget baseline, templates, CODEOWNERS
├── Cargo.toml                # Workspace root
└── LICENSE                   # Apache-2.0
```

## Development

```bash
cargo test --workspace --locked      # 470 tests: all four crates + all four examples
                                     # 2 more are #[ignore]d — CI checks them against a pinned SDK
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo fmt --all --check
mdbook build docs                    # documentation site
cargo deny check all                 # advisories, licenses, duplicate versions, sources
```

[`examples/counter`](examples/counter) is a real contract with a test suite that
uses every crate in the workspace: fixtures for the environment and users,
`EventMatcher` for contract events and the data they carry, `BudgetGuard` and `budget_guard!` for CPU and
memory ceilings, and a `#[should_panic]` case that shows an unmocked
`require_auth` failing. Its [`budget.json`](examples/counter/budget.json) records
what `get` and `increment` cost, and the `Budget baseline` workflow re-measures
them on every pull request so a storage read nobody intended cannot slip in as a
free change.

[`examples/token`](examples/token) is an ERC-20 shaped token, and it is the
example for the parts a counter cannot reach: a three-field event payload
(`from`, `to`, `amount`), two contracts registered in the same environment, an
allowance a spender draws down, and a `proptest` suite over generated amounts
and both address formats. Its four test files split by crate — `src/test.rs` on
fixtures, `tests/assert_events.rs` on assertions, `tests/budget_and_storage.rs`
on core, `tests/property.rs` on generators — so each one reads as a page of the
documentation that happens to run. [Worked Example: Token](https://Abolax123.github.io/merkit-soroban/guides/token-example.html)
walks through them.

[`examples/subscription`](examples/subscription) is recurring billing, and it is
the example for what depends on both the ledger clock and a token allowance: a
subscriber fixes a fee and an interval, approves the contract as a spender, and
the merchant can draw exactly that fee once per period. Its suite advances the
clock with `advance_time`, measures each cycle against a budget ceiling, and
proves with a property test that repeated or premature calls cannot withdraw
more than the authorized fee. [Worked Example: Subscription](https://Abolax123.github.io/merkit-soroban/guides/subscription-example.html)
walks through it.

[`examples/domain_service`](examples/domain_service) is a name registry, and it is
the example for what depends on the ledger rather than on a value: a term is
validated by `env.ledger().timestamp()` instead of a stored flag, a grace period
keeps an expired name with its previous owner before anyone can claim it, and
records only resolve while the term lasts. Its suite also carries the storage
growth benchmark — every registration rewrites one `domains` map, so the test
measures bytes per name rather than keys per name — and the property that every
term length becomes claimable exactly one second past expiry plus grace.
[Worked Example: Domain Service](https://Abolax123.github.io/merkit-soroban/guides/domain-service-example.html)
walks through it.

## Community

Release notices and discussion happen in the [Telegram channel](https://t.me/+_tukd5_0gtM1MzA0). Bug reports and feature requests go to [GitHub issues](https://github.com/Abolax123/merkit-soroban/issues), which is also where the funded tasks live.

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

This project participates in the [Stellar Wave](https://www.drips.network/wave/stellar) program via [Drips](https://www.drips.network). Check our [issues](https://github.com/Abolax123/merkit-soroban/issues) for open tasks and roadmap items.

## Contributors

Everyone with a merged pull request appears in the [contributors graph](https://github.com/Abolax123/merkit-soroban/graphs/contributors), which GitHub derives from commit authorship. This README deliberately does not repeat that list — a hand-maintained one goes stale and leaves people out, and the graph cannot.

Attribution for the work itself lives in [CHANGELOG.md](CHANGELOG.md): every entry links the issue behind the change, and the pull request that closed it names its author.

## License

Licensed under the [Apache License 2.0](LICENSE).
