In this section we discuss the basic techniques for architecting an ALKANE which can be interacted with on-chain.

Complete examples of alkanes can be browsed within the `crates/` directory of the alkanes-rs repository in crates prefixed with `alkanes-std-`

Building alkanes can be done with officially supported libraries using the Rust crates within this repository.

## A boring ALKANE

Below is a minimal example of an ALKANE which does absolutely nothing. It will never mint a balance of itself and if you send it ALKANES, it will not give them back. Don't send your ALKANES to this!

```rs
use alkanes_runtime::{runtime::AlkaneResponder};
use metashrew_support::compat::{to_ptr, to_arraybuffer_layout};
use alkanes_support::response::{CallResponse};

#[derive(Default)]
pub struct MinimalExample(());

impl AlkaneResponder for MinimalExample {
    fn execute(&self) -> CallResponse {
      CallResponse::default()
    }
}

#[no_mangle]
pub extern "C" fn __execute() -> i32 {
    let mut response = to_arraybuffer_layout(&MinimalExample::default().execute().serialize());
    to_ptr(&mut response) + 4
}
```

The `__execute` function export must exist for the ALKANE to be usable. Otherwise, a protomessage that targets or even tries to instantiate this ALKANE will revert at the top level and funds will be output to the `refund_pointer` (see the protorunes documentation).

To provide light bindings to a developer attempting to architect a meaningful ALKANE without having to work directly with the binary format or raw runtime functions, the `AlkaneResponder` trait is provided which can make things easier. A structure implementing the AlkaneResponder trait need only implement a `execute(&self)` function which will let us return a standard CallResponse object containing the return data bytes in its `data` field as well as the AlkaneTransferParcel in the `alkanes` field, which should contain the list of ALKANES we want to respond to the caller with. If the calling context is a top level protomessage, this will mean that the list of ALKANES supplied with the CallResponse object will be output to the UTXO specified by the `pointer` field of the protomessage, provided that the ALKANE does not try to respond with more ALKANES than it currently possesses. Since ALKANES is a protorunes compatible protocol, a `pointer` in a protomessage can be chained into another protomessage, if it does not target a normal spendable UTXO. So, transaction scripts can be very interesting if the alkanes we consume are interesting, unlike this one above.

An ALKANE can freely issue an arbitrary amount of itself to the caller. A mint, therefore, is implicit by adding an `AlkaneTransfer` object to the `Vec<AlkaneTransfer>` with a reference to itself and the desired quantity, encapsulated within the `AlkaneTransferParcel` owned by the CallResponse.

## An ALKANE that doesn't rob us

For the sake of completeness, let's describe an ALKANE which can be transacted with and will at least give us back the ALKANES we send when we call it.

```rs
use alkanes_runtime::{runtime::AlkaneResponder};
use metashrew_support::compat::{to_ptr, to_arraybuffer_layout};
use alkanes_support::response::{CallResponse};

#[derive(Default)]
pub struct RefunderAlkane(());

impl AlkaneResponder for RefunderAlkane {
    fn execute(&self) -> CallResponse {
      let context = self.context().unwrap();
      CallResponse::forward(&context.incoming_alkanes)
    }
}

#[no_mangle]
pub extern "C" fn __execute() -> i32 {
    let mut response = to_arraybuffer_layout(&RefunderAlkane::default().execute().serialize());
    to_ptr(&mut response) + 4
}

```

This is a little better.

The `CallResponse::forward` method will create a CallResponse object that is populated with the list of ALKANES that was sent with the call, so we can choose to start with a CallResponse constructed this way depending on the situation.

We see here the `self.context().unwrap()` expression, which will give us an `alkanes_support::context::Context` object that has useful data points, including the `incoming_alkanes` parcel which we can use to decide what action we want to take in our contract, as well as `caller` which refers to the ALKANE that is the caller of the current execution frame and `myself` which is the AlkaneId corresponding to the ALKANE we are currently operating within. If we `self.delegatecall()` to another ALKANE, these two AlkaneId values will remain the same, and only the executable code we are running changes. For calls to other ALKANES made with `self.call()` or `self.staticcall()` these values will change to indicate we are in a new storage context and operating a new balance sheet. Calls made with `self.staticcall()`, unlike on EVM, can effect side effects as part of their execution, but they simply do not persist once the context returns to the caller. Only a CallResponse object will be returned to the caller containing the simulated result of this execution. Of course, we still spend fuel to execute in a `staticcall` the same as we would normally.

## An ALKANE where we can actually mint

Now let's get rich:

```rs
use alkanes_runtime::runtime::AlkaneResponder;
use alkanes_support::{parcel::AlkaneTransfer, response::CallResponse, utils::shift};
use metashrew_support::compat::{to_arraybuffer_layout, to_ptr};

#[derive(Default)]
pub struct MintableAlkane(());

const MINT_AMOUNT: u128 = 50_000;

impl AlkaneResponder for MintableAlkane {
    fn execute(&self) -> CallResponse {
        let context = self.context().unwrap();
        let mut inputs = context.inputs.clone();
        let mut response = CallResponse::forward(&context.incoming_alkanes);
        if inputs.len() == 1 && shift(&mut inputs).unwrap() == 77 {
            response.alkanes.0.push(AlkaneTransfer {
                id: context.myself.clone(),
                value: MINT_AMOUNT,
            });
        }
        response
    }
}

#[no_mangle]
pub extern "C" fn __execute() -> i32 {
    let mut response = to_arraybuffer_layout(&MintableAlkane::default().execute().serialize());
    to_ptr(&mut response) + 4
}
```

This ALKANE mints 50,000 units of itself for every protomessage it receives with a single input in the cellpack which is just `77`.

An ALKANE may handle many opcodes to determine what action it should take, and some opcodes we formalize for certain purposes for standardization of structures we like, such as a way to retrieve a ticker for an alkane, if it is supported. By convention, `alkanes-std-*` makes use of opcode `0` for initialization code. A cellpack of `[1, 0, 0]` supplied with a witness envelope of a WASM binary will likely be taken to mean an ALKANE deployment of the WASM contained in that envelope, addressable by [2, sequence_number] by subsequent cellpacks. An ALKANE can programmatically fetch the next available sequence number which will be assumed as an addressable identifier for that ALKANE with the `self.sequence()` method invocation. In this way, ALKANES can deploy and atomically transact with an ALKANE within its program code. See the example `alkanes-std-owned-token` which uses the `AuthenticatedResponder` trait from `alkanes-runtime`. This trait provides helpers methods to provision a secondary ALKANE to define ownership semantics. Indeed, in ALKANES we can model just about anything using another ALKANE, including authentication schemes, rebasing assets, LP positions, or really anything at all! Since Bitcoin state is expressed by scripts on the UTXOs, and ALKANES live on the UTXOs, this is a nice layer of account abstraction we can make use of, being a native Bitcoin metaprotocol.