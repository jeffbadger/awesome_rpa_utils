# Reset

[Find a method](../../../CrossReference.md#datacontractutils-reset) · [Exact signatures](../README.md#reset) · [All pages](README.md)

Use the same contract for the next transaction.

## ResetValues

Gives every item that is not read-only its default value again. A write-once item can then be set again.

**In:** nothing

**Out:** resetCount

**Example.** The definitions are initialized once. Each transaction starts with the defaults.

```csharp
bag.ResetValues(out int resetCount, out string message);
bag.SetString("CustomerId", nextCustomer, out message);
```

The contract stays ready, with the same items and types.

**Limits**

- **The values of the last transaction are gone.** Save what you need first.
- Read-only items do not change, and are not in `resetCount`.
- It returns `false` when the contract is not ready, also while an initialization is open.
