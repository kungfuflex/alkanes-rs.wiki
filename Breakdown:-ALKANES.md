# Definitions

## alkanes

Alkanes are executable programs in the alkanes metaprotocol. Alkanes are also transferable assets. They conform to a standard of behavior for asset transfer, and exist as a first-class citizen of the alkanes subprotocol, meaning that they can hold a balance sheet of alkanes the way that a UTXO can. They are permissioned to mint units of themselves, but otherwise can only hold/transfer assets from their own balance sheet. In their runtime context, they have the ability to read/write to storage slots they own and execute against other alkanes with an external call.

Alkanes are triggered by edicts or a cellpack, which may or may not contain actual assets. An incoming transfer of assets always triggers the executable code of an alkane.

Alkanes are addressed by their AlkaneId, derived from ProtoruneRuneId. Their addresses are always [2, n] or [3, n], where n is a u128 value. Alkanes created with [1, 0], [5, n], or [6, n] acquire a [2, n] address, where n is the current sequence number. The value of the sequence number in the [2, n] identifier increases by 1 for each new alkane which is instantiated on the metaprotocol.

If an alkane is instantiated with the [3, n] cellpack, the value of n can be any u128 value that has not already been taken, and the address of the alkane will be [4, n].

The first two values of a cellpack are accepted to be either an AlkaneId being targeted with the transaction

## fuel

Fuel is the unit of measure with respect to compute, within alkanes.

At the time of writing, the ALKANES indexer is benchmarked and tuned to be able to evaluate 100,000,000 units of fuel in a given block, where the goal is to be able to index a single block, on conventional hardware, in approximately 12 seconds. Fuel available to an individual protomessage is split evenly across all protomessages with the protocol ID of the ALKANES metaprotocol.

The terminology for fuel is inherited from the wasmi specification, and we like it! In fact, the word "alkane" refers to a family of hydrocarbons that are often found in conventional fuels. We hope you will find a clever fuel powered name for your project on ALKANES.

## cellpack

A cellpack is a protomessage whose calldata is an encoded list of leb128 varints, for which the first two are always either the AlkaneId targeted with the protomessage, or they are a pair of varints which have the special meanings within the alkanes system, given above. The remaining varints in a cellpack after the target can be considered the inputs to alkane being targeted or otherwise instantiated with the transaction.