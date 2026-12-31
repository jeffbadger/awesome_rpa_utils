# Validation

[Find a method](../../../CrossReference.md#datacontractutils-validation) · [Exact signatures](../README.md#validation) · [All pages](README.md)

Check that nothing is missing before you give the work to another system.

`GetSnapshotJson` is on the page [Query](Query.md#getsnapshotjson).

## ValidateRequiredValuesPresent

Tells if every item with the flag `mustHaveValue` has a value, and names the ones that do not.

**In:** nothing

**Out:** ready, missingCount, missingNamesJson

**Example.** The automation checks the invoice before it submits it.

```csharp
if (!bag.ValidateRequiredValuesPresent(out bool ready, out int missingCount, out string missingNamesJson, out string message))
    Log("error: " + message);
else if (!ready)
    Log(missingCount + " values are missing: " + missingNamesJson);          // ["CustomerId"]
else
    Submit();
```

**Limits**

- **`true` means only that the check ran.** It is also `true` when values are missing. The answer is in `ready`.
- A `String` is missing when it is null or empty. Another type is missing when it is null. A text with only spaces counts as a
  value, and so do `0` and `false`.
- It looks only at items with `mustHaveValue`. Items without that flag are never in the list.
- It returns `false` when the contract is not ready, also while an initialization is open. `ready` is then `false` too.
