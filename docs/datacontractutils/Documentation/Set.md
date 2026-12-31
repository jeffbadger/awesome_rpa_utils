# Set

[Find a method](../../../CrossReference.md#datacontractutils-set) · [Exact signatures](../README.md#set) · [All pages](README.md)

Give new values to the items of the contract, while the automation works on a transaction.

Use `SetValue` when the data is text, from OCR, an application control or a configuration source. Use `SetDecimal`,
`SetBoolean` and the other typed methods when you have a value of that type already.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and the old value stays.
- **They never make an item and never change its type.** A misspelled name fails.
- They return `false` when the contract is not ready: before [`Initialize`](Initialization.md#initialize), and **while an
  initialization is open**, also when the contract was ready before.
- A read-only item cannot be set. A write-once item can be set one time, until [`ResetValues`](Reset.md#resetvalues).
- When a value cannot be converted, the message has the name of the item and its type, and not the value.

**On this page:** [SetValue](#setvalue) · [SetString, SetBoolean, SetInt32, SetInt64, SetDecimal, SetDouble, SetDateTime](#setstring-setboolean-setint32-setint64-setdecimal-setdouble-setdatetime) · [SetJson](#setjson) · [SetNull](#setnull) · [SetFromJsonObject](#setfromjsonobject) · [SetFromDataRow](#setfromdatarow) · [How text and cells are converted](#how-text-and-cells-are-converted)

## SetValue

Sets an item of any type from text. The text is read as the type that the item has.

**In:** name, value

**Example.** The automation reads the total from a screen.

```csharp
if (!bag.SetValue("Total", "1,234.56", out string message))
    Log(message);          // for example: the value for 'Total' is not a valid Decimal
```

**Limits**

- **The conversion is strict, and does not follow the language of Windows.** A decimal point is always `.`, so `1,5` fails.
  Read [How text and cells are converted](#how-text-and-cells-are-converted).
- Empty text fits only a `String` or a `Null` item. To clear another item, use [`SetNull`](#setnull).
- An item of type `Null` refuses every text that is not empty.
- The text for an item that is not a `String` can have at most
  [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) characters.

## SetString, SetBoolean, SetInt32, SetInt64, SetDecimal, SetDouble, SetDateTime

Each one sets an item of the type in its name.

**In:** name, value

**Example.** The automation has the values in variables of the right type.

```csharp
bag.SetString("CustomerId", "C-1", out string message);
bag.SetBoolean("RequiresReview", true, out message);
bag.SetInt32("AttemptNumber", 2, out message);
bag.SetInt64("ExternalReference", 5000000000, out message);
bag.SetDecimal("Total", 1234.56m, out message);
bag.SetDouble("ConfidenceScore", 0.97, out message);
bag.SetDateTime("ReceivedUtc", DateTime.UtcNow, out message);
```

**Limits**

- **The type must be exactly the type of the item.** `SetInt32` fails for an `Int64` item, although the number fits.
- `SetDouble`: The number must be finite. NaN and Infinity are refused.
- `SetString`: Empty text is accepted, but an item with `mustHaveValue` then still counts as missing.

## SetJson

Checks JSON text, and stores it in a `Json` item.

**In:** name, valueJson

**Example.** The automation keeps the lines of the invoice together with its other fields.

```csharp
bag.SetJson("InvoicePayload", """{ "lines": [ { "amount": 12.5 } ], "currency": "USD" }""", out string message);
```

**Limits**

- It fails for an item of another type, also for a `String` item.
- Text that is not valid JSON is refused. JSON can be nested 64 levels deep.
- The text can have at most [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) characters.

## SetNull

Removes the value of an item. The item stays in the contract, with its type.

**In:** name

**Example.** The confirmation number of the last try is no longer valid.

```csharp
bag.SetNull("ConfirmationNumber", out string message);
```

**Limits**

- It does not bring back the default. [`ResetValues`](Reset.md#resetvalues) does that, for all items.
- For a write-once item it counts as the one time: after it, the item cannot be set until `ResetValues`.
- For an item with `mustHaveValue`, the value is then missing.
- After it, the typed getters give `0`, `false` or the earliest date with `found` = `true`. See the limits of the
  [typed getters](Get.md#trygetstring-trygetboolean-trygetint32-trygetint64-trygetdecimal-trygetdouble-trygetdatetime-trygetjson).

## SetFromJsonObject

Sets several items from one JSON object. A property goes to the item with the same name.

**In:** valuesJson, unknownNamePolicy. The policy says what happens with a name that is not in the contract: `Fail` or `Ignore`.

**Out:** updatedCount, skippedCount

**Example.** A web service gives the invoice. The contract does not have all of its fields.

```csharp
bag.SetFromJsonObject("""{ "CustomerId": "C-1", "Total": 1234.56, "Theme": "dark" }""",
    DataContractUnknownNamePolicy.Ignore, out int updatedCount, out int skippedCount, out string message);
// updatedCount = 2, skippedCount = 1
```

**Limits**

- **All or nothing:** when one value does not fit, or one item is read-only or was set already (write-once), no item changes
  and both counts are 0. `Ignore` is only for unknown names. Those are counted in `skippedCount`.
- With `Ignore`, a misspelled name is not noticed. Look at `skippedCount`.
- An item can be in the JSON only one time. Without [`CaseSensitiveNames`](Properties.md#casesensitivenames), `a` and `A` are
  the same item.
- The JSON type must fit: a number for the number types, text for `String` and `DateTime`, and `true` or `false` for
  `Boolean`. A number as text (`"12"`) fails, and `1.0` fails for a whole-number item. `null` removes the value.
- It does not recognize the mask `***` of a snapshot: it stores it as the value.
- A text with more characters than [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) is refused before it is
  parsed. JSON can be nested 64 levels deep.

## SetFromDataRow

Sets several items from one row of a table. A cell goes to the item with the name of its column.

**In:** table, rowIndex (the first row is 0), unknownNamePolicy. The policy says what happens with a column that is not in the contract: `Fail` or `Ignore`.

**Out:** updatedCount, skippedCount

**Example.** The automation works on the rows of an Excel sheet, one after the other.

```csharp
for (int row = 0; row < table.Rows.Count; row++)
{
    bag.ResetValues(out int resetCount, out string message);
    if (!bag.SetFromDataRow(table, row, DataContractUnknownNamePolicy.Ignore, out int updated, out int skipped, out message))
        Log("Row " + row + ": " + message);
}
```

**Limits**

- **All or nothing:** when one cell does not fit, or one item is read-only or was set already (write-once), no item changes
  and both counts are 0. `Ignore` is only for unknown columns. Those are counted in `skippedCount`.
- With `Ignore`, a misspelled column is not noticed. Look at `skippedCount`.
- **An empty cell (a database null) removes the value** that the item had, also a default. Only
  [`ResetValues`](Reset.md#resetvalues) brings the default back.
- Two columns for the same item make it fail. Without [`CaseSensitiveNames`](Properties.md#casesensitivenames), `a` and `A`
  are the same item.
- Number, date and Boolean cells have rules of their own. Read
  [How text and cells are converted](#how-text-and-cells-are-converted).
- The text of a cell for an item that is not a `String` can have at most
  [`MaximumInputCharacters`](Properties.md#maximuminputcharacters) characters.

## How text and cells are converted

The rules are strict, and the same in every language of Windows. A value that does not fit is refused, and the old value
stays. The rules for cells are for `SetFromDataRow`. The definition tables have
[one more rule](Initialization.md#loaddatatable-loaddatatablemapped).

- **`Int32`, `Int64`:** a fraction is refused. A number cell with `1.7` fails, and one with `1.0` is 1. The texts `1.0` and
  `1,500` fail.
- **`Decimal`:** in text, a comma only separates groups of three digits. `1,234.56` is valid, `1,5` fails, and **`1,500` is
  1500**. A comma whose first group starts with `0`, such as `0,125` or `001,234.56`, also fails: that is a decimal comma.
- **`Double`:** the number must be finite. NaN, Infinity and `1e999` are refused, from text, JSON or a cell. A text cell can
  have commas between groups of three digits; the same rule holds there, so a cell with `0,125` fails. `SetValue` refuses a comma.
- **`Boolean`:** the text is `true` or `false`, in any case. A number cell must be 0 or 1. The text `1` fails.
- **`DateTime`:** use ISO text such as `2026-01-31T14:30:00`, or a DateTime, DateTimeOffset or DateOnly cell.
  - A date needs a date part. Times alone and numbers such as `5.3` fail.
  - `5/3` means May 3 of the current year.
  - A date with an offset becomes the same moment in local time.
  - To keep UTC in a table, use an object column or `DateTimeMode = Utc`.
- **`Null`:** only null, a database null or empty text.
