[types/filters](../modules/Module:-types/filters).LOT_SIZE

The LOT_SIZE filter defines the quantity (aka "lots" in auction terms) rules for a symbol.

## Table of contents

### Properties

- [filterType](./Interface:-LOT_SIZE#filtertype)
- [maxQty](./Interface:-LOT_SIZE#maxqty)
- [minQty](./Interface:-LOT_SIZE#minqty)
- [stepSize](./Interface:-LOT_SIZE#stepsize)

## Properties

### filterType

• **filterType**: ``"LOT_SIZE"``

Defined in: [types/filters.ts:26](https://github.com/daniel-brenot/node-binance-fast/blob/b46be64/src/types/filters.ts#L26)

___

### maxQty

• **maxQty**: *string*

defines the maximum quantity/icebergQty allowed.

Defined in: [types/filters.ts:30](https://github.com/daniel-brenot/node-binance-fast/blob/b46be64/src/types/filters.ts#L30)

___

### minQty

• **minQty**: *string*

defines the minimum quantity/icebergQty allowed.

Defined in: [types/filters.ts:28](https://github.com/daniel-brenot/node-binance-fast/blob/b46be64/src/types/filters.ts#L28)

___

### stepSize

• **stepSize**: *string*

defines the intervals that a quantity/icebergQty can be increased/decreased by.

Defined in: [types/filters.ts:32](https://github.com/daniel-brenot/node-binance-fast/blob/b46be64/src/types/filters.ts#L32)
