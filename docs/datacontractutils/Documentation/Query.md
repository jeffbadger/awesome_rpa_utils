# Query

[Find a method](../../../CrossReference.md#datacontractutils-query) · [Exact signatures](../README.md#query) · [All pages](README.md)

Ask what is in the contract, and if it is ready.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- They change nothing.

**On this page:** [Contains](#contains) · [GetState](#getstate) · [GetSnapshotJson](#getsnapshotjson)

## Contains

Tells if an item is defined.

**In:** name

**Out:** exists

**Example.** One automation works with two contracts, and only one of them has a purchase order number.

```csharp
bag.Contains("PurchaseOrder", out bool exists, out string message);
if (exists) bag.SetString("PurchaseOrder", number, out message);
```

**Limits**

- It returns `false` when the contract is not ready, also while an initialization is open. `exists` is then `false` too, and
  says nothing about the item.
- `exists` = `true` does not mean that the item has a value.

## GetState

Tells in which phase the contract is, and how many active items it has.

**In:** nothing

**Out:** dataContractState, itemCount

**Example.** Several automations can be the first one. Only the first one initializes.

```csharp
bag.GetState(out DataContractState state, out int itemCount, out string message);
if (state == DataContractState.NotInitialized)
    bag.Initialize(out int loadedCount, out message);
```

| State | Meaning |
|---|---|
| `NotInitialized` | There is no contract yet. The properties can be set. |
| `Initializing` | An initialization is open. Items can be defined, but not read or set. |
| `Ready` | The items can be read and set. |
| `Disposed` | The component can no longer be used. |

**Limits**

- `itemCount` counts the active items. While an initialization is open, the staged items are not in it.
- After `Dispose` it returns `false`, with `dataContractState` = `Disposed`.

## GetSnapshotJson

Gives all items with their types, flags and current values as JSON. The values of sensitive items are hidden.

**In:** nothing

**Out:** snapshotJson

**Example.** The automation logs the whole contract when a transaction fails.

```csharp
bag.GetSnapshotJson(out string snapshotJson, out string message);
Log(snapshotJson);
// {"values":[{"name":"Total","type":"Decimal","value":"1234.56","mustHaveValue":false,"readOnly":false,"writeOnce":false,"sensitive":false}]}
```

**Limits**

- **Only items with the flag `sensitive` are hidden.** Their value is always `***`, also when they have no value. Their names,
  types and flags are shown. All other values are in the text as they are.
- **Use it only for diagnosis, not to save and load the contract.** Numbers are text in it and can fail on import, and
  [`LoadTypedJson`](Initialization.md#loadtypedjson) refuses to store the mask in a sensitive item. Use the original
  definitions for import.
- It returns `false` when the contract is not ready, also while an initialization is open.
