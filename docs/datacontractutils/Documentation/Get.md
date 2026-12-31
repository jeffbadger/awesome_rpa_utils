# Get

[Find a method](../../../CrossReference.md#datacontractutils-get) · [Exact signatures](../README.md#get) · [All pages](README.md)

Read the values of the contract.

Use the getter of the type that the item has. Use `TryGetValue` when you do not know the type.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **A missing name is a normal result:** the method returns `true`, and `found` is `false`.
- They return `false` when the contract is not ready: before [`Initialize`](Initialization.md#initialize), and **while an
  initialization is open**, also when the contract was ready before.
- **They return sensitive values as they are**, and values are plain text in memory. Do not write the result to a log. For a
  log, use [`GetSnapshotJson`](Query.md#getsnapshotjson).

**On this page:** [TryGetValue](#trygetvalue) · [TryGetString, TryGetBoolean, TryGetInt32, TryGetInt64, TryGetDecimal, TryGetDouble, TryGetDateTime, TryGetJson](#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson)

## TryGetValue

Reads an item of any type as text, and tells its type.

**In:** name

**Out:** found, valueType, value

**Example.** The automation types a field into a form, and does not need to know what kind of field it is.

```csharp
bag.TryGetValue("Total", out bool found, out DataContractValueType valueType, out string value, out string message);
if (found && value != null) TypeIntoField(value);          // "1234.56", with valueType = Decimal
```

The text is the same in every language of Windows: `true` or `false` for a Boolean, a `.` in a number, and a date such as
`2026-01-31T14:30:00.0000000`.

**Limits**

- **It returns a sensitive value as it is.** Do not write it to a log.
- `value` is null when the item has no value. `found` is then still `true`.
- When `found` is `false`, `valueType` has no meaning.

## TryGetString, TryGetBoolean, TryGetInt32, TryGetInt64, TryGetDecimal, TryGetDouble, TryGetDateTime, TryGetJson

Each one reads an item of the type in its name. `TryGetJson` gives the JSON as text.

**In:** name

**Out:** found, value (valueJson for `TryGetJson`)

**Example.** The automation reads the fields of the invoice, each with its own type.

```csharp
bag.TryGetDecimal("Total", out bool found, out decimal total, out string message);
bag.TryGetString("CustomerId", out found, out string customerId, out message);
bag.TryGetBoolean("RequiresReview", out found, out bool requiresReview, out message);
bag.TryGetInt32("AttemptNumber", out found, out int attempt, out message);
bag.TryGetInt64("ExternalReference", out found, out long reference, out message);
bag.TryGetDouble("ConfidenceScore", out found, out double score, out message);
bag.TryGetDateTime("ReceivedUtc", out found, out DateTime received, out message);
bag.TryGetJson("InvoicePayload", out found, out string payloadJson, out message);
```

**Limits**

- **They return sensitive values as they are.** Do not write them to a log.
- **They never convert.** An item of another type gives `false` with a message, and `found` is `true`. `TryGetInt32` fails
  for an `Int64` item, although the number fits.
- **An item without a value looks like `0`, `false` or the earliest date**, with the result and `found` both `true`. To see
  the difference, use [`TryGetValue`](#trygetvalue): its `value` is then null. `TryGetString` and `TryGetJson` give null.
