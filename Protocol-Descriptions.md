## Protostones

We first describe the basic structures inherited from protorunes, which are the same in alkanes.

To transact with alkanes, it is necessary to construct the protorunes-extended Runestone message and include it as an OP_RETURN output.

The protorunes-extended Runestone message, like runes, is constructed by concatenating a series of data pushes after the OP_RETURN opcode. The first data push must be OP_13 to be considered a Runestone. The remaining data pushes are interpreted as a list of pairs of LEB128 values, which are accepted as a field tag followed by a value, until a complete set of pairs are parsed. Repeated occurrences of the field tag will concatenate its value onto the existing value for that tag. In the protorunes design, the tags within Runestone are extended to include the Protocol tag, which is 16383. The complete list of tags is as follows:

```rs
enum Tag {
  Body = 0,
  Flags = 2,
  Rune = 4,
  Premine = 6,
  Cap = 8,
  Amount = 10,
  HeightStart = 12,
  HeightEnd = 14,
  OffsetStart = 16,
  OffsetEnd = 18,
  Mint = 20,
  Pointer = 22,
  Cenotaph = 126,
  Divisibility = 1,
  Spacers = 3,
  Symbol = 5,
  Nop = 127,
  Protocol = 16383,
}
```

The final concatenated value of the Protocol field is concatenated to a flat bytearray which is, once more, parsed as a list of u128 values from a leb128 encoding.

The leb128 values are parsed to a Protostone[] structure, i.e. the array of Protostones packed in the message, each labeled by a protocol tag (u128) which declares the indexer it should target. In interpreting the leb128[] array, a protorunes-compatible indexer will parse the protocol tag first, followed by a number which declares the amount of leb128 values to be parsed which belong to the Protostone, before it attempts to parse a protocol tag for the next Protostone or otherwise meets the end of the bytearray.

```js
[ ...[ protocolTag, varIntsToParse, ...[ u128[] for Protostone ] ] ]
```

For the canonical alkanes indexer, the protocol tag is simply 0x01 (alkanes).

A Protostone is constructed in the same way as a Runestone, and fields in a Protostone are defined below:

```rs
enum ProtoTag {
  Body = 0,
  Message = 81,
  Burn = 83,
  Pointer = 91,
  Refund = 93,
  From = 95,
  Cenotaph = 126,
  Nop = 127
}
```

Similar to the process of concatenating the Protocol field of Runestone to form a bytearray, the Message field of a Protostone is concatenated to a bytearray which represents a concept of calldata as far as an interaction with the surface level runtime of the indexer is concerned.

In alkanes, this calldata bytearray packed in the Message field of a Protostone is decoded as the final layer of leb128[] values we pack as part of the protocol specification. The list of leb128[] values, this time, is not used to parse a Runestone-type structure. It is interpreted as a cellpack, which we describe next.

## Cellpack

An alkanes transaction uses the cellpack as it's concept of a transaction payload. It is a flat list of u128[] values, for which the first two values have significance as an identifier for the recipient of an action, and the remaining u128[] values are passed as inputs. The first u128[2] interpreted from the cellpack is modeled to fit a RuneId structure, which is traditionally parsed as a pair of u128 values, and for alkanes it can be one of the following:

1) a RuneId representing an actual runes asset protoburned onto the alkanes metaprotocol
2) A RuneId of [0, 0] indicating deployment of an alkane. The alkane can afterwards be referenced by its AlkaneId [ 1, alkane_sequence_number ]
3) A RuneId of [2, number_to_claim ] indicating deployment of an alkane at a specific number, which can afterwards be referenced by its AlkaneId [ 3, number_to_claim ]

The first inscription envelope used with the inputs of the transaction has its content body stored, which can later be referenced by an AlkaneId in the manner described above.

u128 values in the cellpack following the u128[2] header are sent as inputs to the respective protocol message. In the case that an alkane is being executed with some input of edicts or preceding Protostones which target it, the WASM bytecode stored at that AlkaneId is loaded, an execution context constructed for it, and its `__execute(): i32` export invoked by the host.

The complete set of functions provided to the alkane runtime environment are described in the next sections.
