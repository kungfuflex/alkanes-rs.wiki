In this page we provide terms exclusive to the alkanes metaprotocol. Terms may be referenced from the protorunes specification, hosted at [https://github.com/kungfuflex/protorune/wiki](https://github.com/kungfuflex/protorune/wiki).

## alkanes

Alkanes are executable programs in the alkanes metaprotocol. Alkanes are also transferable assets. They conform to a standard of behavior for asset transfer, but hold a balance sheet of their own. They are permissioned to mint units of themselves, but otherwise can only hold/transfer assets from their own balance sheet. In their runtime context, they have the ability to read/write to storage slots they own, execute against other alkanes with an external call, and log events.

Alkanes are triggered by edicts or a cellpack, which may or may not contain actual assets. An incoming transfer of assets always triggers alkane code.

Alkanes are addressed by their ProtoruneRuneId, as described in a dedicated section.

## fuel

Fuel is the unit of measure with respect to compute, within alkanes. A fuel limit exists within the indexer state which is applied to the sum of execution of a given transaction.

The terminology for fuel is inherited from the wasmi specification.

## cellpack

A cellpack is a protomessage which contains the Cell structure detailed in a later section. It is encoded as a list of varints, for which the first two are always either the alkane ID targeted with the protocol message with the balance sheet it carries, or they are a pair of varints which have special meaning within the alkanes system, including alkane creation. The remaining varints in a cellpack after the target can be considered the inputs to the protocol message.