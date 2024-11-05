# Definitions

## alkanes

Alkanes are executable programs in the ALKANES metaprotocol. Alkanes are also transferable assets. They conform to a standard of behavior for asset transfer consistent with runes, and they exist as addressable first-class citizens of the alkanes subprotocol, meaning that they can hold a balance sheet of alkanes the way that a UTXO can. They are permissioned to mint units of themselves, but otherwise can only hold/transfer assets from their own balance sheet. In their runtime context, they have the ability to read/write to storage slots they own and execute against other alkanes with an external call, via a call, delegatecall, or staticcall.

## cellpack

A cellpack is a protomessage whose calldata is an encoded list of leb128 varints, for which the first two are always either the AlkaneId targeted with the protomessage, or they are a pair of varints which have the special meanings within the alkanes system, given below. The remaining varints in a cellpack after the target can be considered the inputs to the alkane being targeted with the protocol message. If a cellpack contains a reserved opcode in its header such as [1, 0], values following the header are still supplied as inputs and the WASM for the created alkane is invoked.

In general, alkanes code are always triggered by a protomessage within the ALKANES metaprotocol, which may be associated with a balance sheet of incoming assets, whether from an edict, pointer, or refund_pointer in a previous protomessage.

## Addressing / Opcodes

Alkanes are addressed by their AlkaneId, (same structure as ProtoruneRuneId). Their addresses are always [2, n] or [3, n], where n is a u128 value. Alkanes created with [1, 0], [5, n], or [6, n] acquire a [2, n] address, where n is the current sequence number. The value of the sequence number in the [2, n] identifier increases by 1 for each new alkane which is instantiated on the metaprotocol.

If an alkane is instantiated with the [3, n] cellpack, the value of n can be any u128 value that has not already been taken, and the address of the alkane will be [4, n].

The first two values of a cellpack are accepted to be either an AlkaneId being targeted with the message, or they will be one of the reserved opcodes given above. In every case, a cellpack will either instantiate or enter the executable code of an alkane and supply the cellpack inputs to the context it enters. Generally, the first input after the cellpack target will be interpreted within the program code of an ALKANE as an opcode, and the alkane may or may not interpret the remainder of u128 values following the opcode as supplementary arguments. By convention, the 0 opcode following the cellpack target should call the initialization logic for the alkane. Other opcodes exist within the standard alkanes for other conventions within the ecosystem, but it is up to the alkane author how the alkane interprets its inputs.

## fuel

Fuel is the unit of measure with respect to compute, within alkanes.

At the time of writing, the ALKANES indexer is benchmarked and tuned to be able to evaluate 100,000,000 units of fuel in a given block, where the goal is to be able to index a single block, on conventional hardware, in approximately 12 seconds. Fuel available to an individual protomessage is split evenly across all protomessages with the protocol ID of the ALKANES metaprotocol.

The terminology for fuel is inherited from the wasmi specification, and we like it! In fact, the word "alkane" refers to a family of hydrocarbons that are often found in conventional fuels. We hope you will find a clever fuel powered name for your project on ALKANES.
