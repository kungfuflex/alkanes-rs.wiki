# Deployment

After building a *.wasm.gz file with the correct `__execute` export, deploying an ALKANE is done with a normal wallet transaction to the Bitcoin compatible network.

The gzipped WASM file is commit-revealed with the input to the deployment transaction, in a structure we refer to as the `witness envelope`. We make the distinction between this and the term `inscription` because we change the protocol ID from `ord` to `BIN` (protocol ID will change on mainnet release to {TBD}). Aside from this change, the only difference between the witness envelope and an inscription is that we only use the 0 tag for the content body, and no other fields are recognized.

When the witness envelope of a transaction is packed with a *.wasm.gz file, an OP_RETURN is created with the outputs of the transaction with a Runestone containing a Protostone for the protocol ID of the ALKANES metaprotocol (this is 1, on the canonical ALKANES deployment on Bitcoin mainnet). The Protostone contains a cellpack whose first two values, if we intend to interpret the witness envelope as a deployment payload, must either be [1, 0] or [3, n] where n can be any u128 value.

## [1, 0]

If the [1, 0] cellpack header is used, the WASM will be deployed at the address [2, n], where n is the next available sequence number, and the remaining values after the [1, 0] will be passed as inputs to the context object available in the alkane. By convention, alkanes interpret their first input after the cellpack header as an opcode, which determines which function will be invoked within the alkane. For initialization, we expect a 0 opcode to be implemented, although this is not enforced anywhere.

## [3, n]

Like the [1, 0] cellpack header, a [3, n] header can be used, which deploys the alkane to [4, n], if the number is not already occupied.

## Factory Opcodes

### [5, n]

Using a [5, n] header will clone the WASM stored at [2, n] and deploy to [2, next_sequence_number]

## [6, n]

Using a [6, n] header will perform the same logic as [5, n], but instead of cloning at [2, n] it will clone [3, n].

A useful pattern for alkanes that factory other alkanes from a known template is to deploy to a static address with [3, 0xffddffee], for example, and then define routines within the alkane which should spawn these with [6, 0xffddffee]. This way the results are reproducible across environments, and we gain a notion similar to a precompiled contract, as we are used to from EVM.

An example of this can be seen here:

[https://github.com/kungfuflex/alkanes-rs/blob/main/crates/alkanes-runtime/src/auth.rs](https://github.com/kungfuflex/alkanes-rs/blob/main/crates/alkanes-runtime/src/auth.rs)

With invocation here:

[https://github.com/kungfuflex/alkanes-rs/blob/main/crates/alkanes-std-owned-token/src/lib.rs#L51](https://github.com/kungfuflex/alkanes-rs/blob/main/crates/alkanes-std-owned-token/src/lib.rs#L51)

In this example we deploy, from a template, an auth token associated with an alkane that can be used to represent ownership and authorize privileged calls.