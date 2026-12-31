# Configuration

[Find a method](../../../CrossReference.md#stackutils-configuration) · [Exact signatures](../README.md#configuration) · [All pages](README.md)

Each dragged component begins empty with capacity 10,000. Set `MaximumItems` in the Property Grid at design time. Use the methods at runtime.

Methods return `true` with a null `message` on success. Recoverable errors, including calls after `Dispose`, return `false` with a message and initialized outputs.

**On this page:** [MaximumItems, SetMaximumItems, GetMaximumItems](#maximumitems-setmaximumitems-getmaximumitems) · [GetCount](#getcount) · [GetSnapshotJson](#getsnapshotjson)

## MaximumItems, SetMaximumItems, GetMaximumItems

- `MaximumItems` sets or reads the maximum number of items.
- `SetMaximumItems` changes the capacity and reports failure through its result and message.
- `GetMaximumItems` reads the capacity through an output port.

**In:** maximumItems (only `SetMaximumItems`)

**Out:** maximumItems (only `GetMaximumItems`)

**Example.**

```csharp
using var fresh = new StackUtils();
fresh.MaximumItems = 500;
if (fresh.SetMaximumItems(750, out string message))
    fresh.GetMaximumItems(out int maximumItems, out message);
```

**Limits**

- `MaximumItems`: Setting a value outside 1 to 1,000,000 throws `ArgumentOutOfRangeException`. Setting a valid number below the current count throws `InvalidOperationException`. No item is removed.
- `MaximumItems`: Reading or setting it after `Dispose` throws `ObjectDisposedException`. Any of these exceptions can stop the automation.
- `SetMaximumItems`: Both invalid settings return `false` and leave capacity unchanged.
- `GetMaximumItems` and `SetMaximumItems` return `false` after `Dispose`.

## GetCount

Returns the current item count.

**In:** nothing

**Out:** count

**Example.**

```csharp
stack.GetCount(out int count, out string message);
```

**Limits**

- Another caller can change the count before your next call. Use `TryPop` and check `itemAvailable` when taking an item.

## GetSnapshotJson

Returns a JSON array of `kind` and `value` pairs in next-to-pop order for inspection.

**In:** nothing

**Out:** snapshotJson

**Example.**

```csharp
stack.GetSnapshotJson(out string snapshotJson, out string message);
```

**Limits**

- **JSON stays scalar.** Snapshot `value` fields contain raw JSON text rather
  than embedding it as a nested value.
- **The snapshot holds every value as it is.** Do not write it to a log when the
  stack can hold passwords or personal data.
- **Limit large inputs before pushing.** Individual values and their combined
  length have no push limit. Above 10,000,000 combined value characters (UTF-16 code units),
  `GetSnapshotJson` returns `False` with a message and a null snapshot.
  JSON escaping can take six characters per unit, plus the fields for each item.
  The stack stays intact. Use `TryPop` to read and remove individual items.
  When .NET has no memory left, the call does throw: `OutOfMemoryException` is
  not a recoverable failure. In the tests the stack was unchanged after it.
