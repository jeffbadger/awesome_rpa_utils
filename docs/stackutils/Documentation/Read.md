# Read

[Find a method](../../../CrossReference.md#stackutils-read) · [Exact signatures](../README.md#read) · [All pages](README.md)

Peek when routing depends on the next item’s kind, then pop when processing can begin.

Methods return `true` with a null `message` on success. Recoverable errors, including calls after `Dispose`, return `false` with a message and initialized outputs.

**On this page:** [TryPeek](#trypeek)

## TryPeek

Returns the next item without removing it.

**In:** nothing

**Out:** itemAvailable, itemKind, value

**Example.**

```csharp
if (stack.TryPeek(out bool available, out StackItemKind kind, out string value, out string message) && available)
{
    stack.TryPop(out available, out kind, out value, out message);
}
```

**Limits**

- **Methods never throw for recoverable failures.** Success has
  `message == null`; failure returns `False` with initialized outputs. Empty
  peek/pop is normal success with `itemAvailable == false`, the default enum,
  and null `value`/`message`.
- Another caller can change the top item between calls. [TryPop](Remove.md#trypop) removes it immediately without a lease, acknowledgement or retry.
