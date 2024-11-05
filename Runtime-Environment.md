The execution environment for an alkane has the following set of host functions, which can be imported by languages which support a WASM build target, including AssemblyScript, Rust, or C. It is not necessary to work with the host ABI as a developer working on an alkanes-based system, since the repositories for ALKANES abstract this away.

For easier interoperability with AssemblyScript, memory containers for byte arrays within the ALKANES ABI are referenced by an i32 value representing the pointer value in the WASM memory region of the alkane, where the byte array begins its data segment. The value of the 4-byte memory region immediately preceding this pointer [(ptr - 4)..ptr] will contain a little endian representation of a uint32 value storing the length of the data segment of the byte array. Refer to the AssemblyScript memory layout documentation for more explanation, found below:

[https://www.assemblyscript.org/runtime.html#memory-layout](https://www.assemblyscript.org/runtime.html#memory-layout)

For a WASM program to be an alkane, it must export an `__execute` function that accepts no arguments and returns an i32 value representing a byte array. An alkane should import the list of host functions given in this page, and may choose to make use of their functionality to facilitate the desired application logic.

## Exports 

### __execute(): i32

Entrypoint function invoked either by a cellpack or by an internal call. Returns 0 on success and non-zero on failure. A failure should result in all assets supplied as inputs to be returned to the calling protomessage. If the execution frame is at the top-level cellpack context, failure results in input assets being transferred to the refund_pointer of the enclosing Protostone.

The return value of __execute() should always be a pointer in memory to an AssemblyScript-compatible ArrayBuffer type, where ptr - 4 represents the length, and ptr[0...length] represents data.

The ArrayBuffer should be decoded as a list of u128 values of the following arrangement:

The first u128 value present should be the number of assets should be transferred to the calling context from the balance sheet of the alkane, and in which quantities.

Triples of u128 values are then parsed representing the AlkaneId structure as the first u128[2] then the u128 quantity which should be credited to the calling context.

The calling context will be the `pointer` output associated with the Protostone, if it is a top level execution frame, or it will be the balance sheet of the alkane that is calling this alkane. This is always the AlkaneId in the context object labeled `caller`.

The next values serialized are a u32 of the quantity of key-value pairs to update in the storage of the alkane, followed by the key-value pairs themselves, with each pair prefixed by a u32 of the length in bytes of that key or value.

u128 values that follow the list of alkanes to be sent to the caller are accepted to be return data and can be interpreted programmatically by the caller.

## Imports

### __request_context(): i32

Returns the size in bytes of the read-only `context` object representing the current execution context. The `context` data structure is described below.

### __load_context(ptr: i32): void

Writes the read-only `context` object for the current execution context to the region of memory starting at `ptr`.

The `context` object does not have the requirements for space efficiency that we have on OP_RETURN, but is interpreted as a flat u128[] array, right zero padded, parsed in little endian.

The elements of the u128[] array representing the context, shown below before flattening to a 1-D array:

```js
[ self, caller, shadow vout, number_of_incoming_assets, incoming_asset[] ]
```

`self` `caller` and `incoming_asset` all have the AlkaneRuneId type and are thereby represented as a u128[2]
fuel_left is parsed as a single u128 but cast in the indexer to u64, since values for fuel do not need more than 8 bytes to represent.

### __request_storage(ptr: i32): i32

Requests the value stored at the key referenced by `ptr`. Alkane storage is isolated from other alkanes and can only be exposed via their API.

The first four bytes of `ptr` should refer to a bytesize in little-endian. The encoded bytesize is used as the amount of bytes to parse starting at `ptr + 4` by the indexer to construct the complete key to query the bytesize of the associated value.

### __load_storage(ptr: i32, result: i32): void

Loads a bytearray at the key referenced by `ptr`, accepting the first 4 bytes starting at `ptr` as a little-endian u32, and parsing that amount of bytes after as the complete key to query for an associated value. The value is written to the region of memory pointed to by `result`.

### __call(cellpack: i32, value: i32, checkpoint: i32, fuel: u64): i32

Executes an internal call to another alkane and transfers the balance sheet encoded at `value` in triples of AlkaneId uint128[2] + amount uint128, with cellpack as a u128[] bytearray at `cellpack`, using a maximum amount of fuel given by `fuel`. The `checkpoint` parameter should point to a region of memory that encodes a complete set of updates to the caller's storage context. If `fuel` is exceeded the action has no side-effects and returns failure (failure is represented by an empty bytearray). Any exception raised within the internal call returns a failure response. On success, the response has the same layout as the return value of the __execute call, defined above. The return value of __call will return the bytesize of the response which can be read with `__returndatacopy(ptr: i32)`.

### __delegatecall(cellpack: i32, value: i32, checkpoint: i32, fuel: u64): i32

Follows the same semantics as __call but retains the same context as the current execution frame. i.e. if an alkane is called with __delegatecall it will load the code of the target and execute it as if it were its own code.

The `value` balance sheet passed in has no actual effect on balances, but may be used for other purposes.

### __staticcall(cellpack: i32, value: i32, checkpoint: i32, fuel: u64): i32

Follows the same semantics as __call but does not effect any changes on state. The balance sheet returned with __staticcall may be thought of as a hypothetical result of a given internal call, were it called with __call. Unlike EVM, __staticcall does not create a context that enforces a revert on state changes; it is only true that side effects within a __staticcall context do not persist once that context returns to its caller.

### __returndatacopy(ptr: i32): void

Writes the bytes of the return data from the last internal call (__call, __delegatecall, __staticcall) to the memory starting at `ptr`.

### __request_block(block: i32): i32

Returns the size in bytes of the binary encoding of the block within which the current context is being executed.

### __load_block(block: i32): void

Writes the bytes of the binary encoding of the current block to the pointer supplied in `block`

### __request_transaction(tx: i32): i32

Returns the size in bytes of the binary encoding of the transaction within which the current context is being executed.

### __load_transaction(tx: i32): void

Writes the bytes of the binary encoding of the current transaction to the pointer supplied in `tx`.

It is possible to use the transaction payload enclosing the execution context to parse out the inscription envelope, for example.

### __sequence(output: i32): void

Writes the big-endian encoding of the u128 representing the next available sequence number. If a new alkane were created in a subsequent step, it would have this sequence number as part of its AlkaneId.

### __balance(who: i32, what: i32, ptr: i32): void

Queries the balance held by the alkane whose 32 byte u128[2] AlkaneId is encoded at memory location `who`, of the alkane whose AlkaneId is encoded at `what`.

The 16 bytes representing the u128 balance is written to `ptr`.


### __fuel(ptr: i32): void

Queries the environment for available fuel as a u64. The u64 value is written to the 8 bytes following the pointer at `ptr`.

### ___height(ptr: i32): void

Queries the environment for the current block height as a u64. The u64 value is written to the 8 bytes following the pointer at `ptr`.