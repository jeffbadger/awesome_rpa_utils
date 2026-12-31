# Remove

[Find a method](../../../CrossReference.md#stackutils-remove) · [Exact signatures](../README.md#remove) · [All pages](README.md)

Push cleanup actions as resources are acquired, then pop them to release the
newest resource first. The same pattern supports undo, backtracking,
depth-first traversal, and returning through nested windows.

Methods return `true` with a null `message` on success. Recoverable errors, including calls after `Dispose`, return `false` with a message and initialized outputs.

**On this page:** [TryPop](#trypop) · [Clear](#clear)

## TryPop

Immediately removes and returns the next item.

**In:** nothing

**Out:** itemAvailable, itemKind, value

**Example.**

```csharp
while (stack.TryPop(out bool available, out StackItemKind kind, out string value, out string message) && available)
{
    // Perform the reverse-order action represented by value.
}
```

**Limits**

- **Methods never throw for recoverable failures.** Success has
  `message == null`; failure returns `False` with initialized outputs. Empty
  peek/pop is normal success with `itemAvailable == false`, the default enum,
  and null `value`/`message`.
- Removal is immediate. There is no lease, acknowledgement or retry.

## Clear

Discards all remaining items and reports how many it released.

**In:** nothing

**Out:** removedCount

**Example.**

```csharp
stack.Clear(out int removedCount, out string message);
```

**Limits**

- **Disposal releases the stack contents.** Later method calls return `False`
  with an actionable disposed message. `Clear` and disposal do not overwrite the
  text: it can stay in the memory of the process until .NET reuses that memory.
- Clearing file references leaves the files on disk.
