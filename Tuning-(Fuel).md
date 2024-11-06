A shared environment for user-defined programs to run, within a blockchain consensus model, requires a notion of metering as it relates to machine resource consumption. A composable system of turing complete smart contracts, if left unchecked, can exhaust the resources of all systems attempting to replay the complete history of state changes applied since its genesis. There must be a means by which resource limits are detected and cause a program halt, to prevent a DoS vector intrinsic to systems running untrusted code.

For ALKANES, we have the benefit of the `wasmi` runtime provided by paritytech, which is the same runtime used within the Substrate framework for authoring blockchain systems. The `wasmi` runtime provides an implementation of `fuel`, which is a metering system for units of compute and a mechanism to enforce its limits. Not only do we get `fuel` from the research efforts of the paritytech team, but `wasmi` happens to be able to be built to WASM itself, which is a requirement of a verifiable indexer program that can be run within the METASHREW framework.

In this way, we arrive at a software stack that can run a compact and ubiquitous executable format for both individual alkanes as well as the metaprotocol indexer itself, where the only remaining effort is to simulate resources limits and benchmark the alkanes runtime to determine various fuel costs of runtime functions, which `wasmi` cannot cover in its own tables of fuel costs per WASM operation.

The values we arrive at in our tests are fit to a Bitcoin-based blockchain system (including any Bitcoin fork) on a case-by-case basis, and the process by which we generate constants suitable to index an ALKANES-compatible metaprotocol that targets a given Bitcoin-like environment, we refer to as tuning.

For Bitcoin mainnet, the canonical ALKANES implementation is tuned to the following parameters:

```rs
pub const TOTAL_FUEL: u64 = 100_000_000;
pub const FUEL_PER_REQUEST_BYTE: u64 = 1;
pub const FUEL_PER_LOAD_BYTE: u64 = 2;
pub const FUEL_PER_STORE_BYTE: u64 = 8;
pub const FUEL_SEQUENCE: u64 = 5;
pub const FUEL_FUEL: u64 = 5;
pub const FUEL_EXTCALL: u64 = 500;
pub const FUEL_HEIGHT: u64 = 10;
pub const FUEL_BALANCE: u64 = 10;
pub const FUEL_EXTCALL_DEPLOY: u64 = 10_000;
```

The value of `TOTAL_FUEL` is the amount of fuel we permit a block to execute, which is split evenly across protomessages that target the protocol ID of the metaprotocol we are metering.

With these values we are tuned such that a conventional office desktop can index a block on the ALKANES metaprotocol in a timespan of 12 seconds. A worst case scenario for an increase in the sequence number for the provisioning of new alkanes contracts is 10000 per block. In the duration of 1 halving on Bitcoin mainnet, this means a theoretical limit for an increase in sequence number is 2,100,000,000. Most importantly, the worst case scenario for growth of user-defined storage within the metaprotocol is 12M per block, which is a realistic multiple of a worst case scenario for the growth of the Bitcoin blockchain itself.

For other networks, it is important to consider rates of block production to tune properly.

Refer to the following resource to study the manner in which fuel is handled within ALKANES:

[https://github.com/kungfuflex/alkanes-rs/tree/main/src/vm/fuel.rs](https://github.com/kungfuflex/alkanes-rs/tree/main/src/vm/fuel.rs)