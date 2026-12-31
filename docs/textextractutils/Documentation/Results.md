# Results

[Find a method](../../../CrossReference.md#textextractutils-run) · [Exact signatures](../README.md#run) · [All pages](README.md)

Run the template on a text, and read what was found: one field, every field, the rows of a table, or everything as JSON.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **`true` does not mean that a value was found.** Look at `found`, `hasItem` or `reason`.
- **Without results, all methods but `ExtractFromText` and `ClearResults` return `false`**, with a message that says to run `ExtractFromText` first. See [What discards results](#what-discards-results).
- **The values are text from outside.** The component checks the form of a value, not whether it is true. See [What each value means](#what-each-value-means).

**On this page:** [ExtractFromText](#extractfromtext) · [GetField](#getfield) · [GetResultJson](#getresultjson) · [ResetFieldCursor, TryReadNextField](#resetfieldcursor-tryreadnextfield) · [TryReadNextRow, GetRowValue](#tryreadnextrow-getrowvalue) · [ClearResults](#clearresults) · [What each value means](#what-each-value-means) · [Reason codes](#reason-codes) · [Repeated labels](#repeated-labels-occurrence) · [The result JSON](#the-result-json) · [What discards results](#what-discards-results)

## ExtractFromText

Looks for every field and table of the template in a text.

**In:** text

**Out:** foundCount, the number of fields that were found; missingRequiredCount, the number of required fields that were not

**Example.** Send an email to a person when it could not be read, or when a required field is missing.

```csharp
bool ran = extract.ExtractFromText(emailBody, out int foundCount, out int missingRequiredCount, out string message);
if (!ran || missingRequiredCount > 0)
{
    // a person must look: message says why it did not run, and the reason of each field says why it is missing
}
```

**Limits**

- **The sender controls the whole text, also the labels.** The component checks the form of a value, not whether it is true. Before a payment, compare the IBAN with your supplier record and the amount with the order. See [Text from outside](Labels.md#text-from-outside).
- **`true` means that the extraction ran, also when nothing was found.** Look at `missingRequiredCount`, and at the `reason` of each field.
- **`missingRequiredCount` is also 0 when it returns `false`.** So test the result first.
- `missingRequiredCount` counts required fields that were not found, whatever the reason. Optional fields and tables never count, also not a table that was not found.
- It returns `false` for a null text, a template without fields and tables, and a text over the limit (1,000,000 characters, or what `ConfigureLimits` sets). An empty text is allowed.
- Each call discards the results from before, also a call that fails.
- While it runs, a call from another thread to the same component waits until it ends.

## GetField

Reads one field of the last extraction.

**In:** name, ignoring case

**Out:** found; value, normalized, or null; raw, the text as it was; reason, null when the field was found; lineNumber, counted from 1

**Example.** Pay only when the IBAN is the one in your own supplier record (upper case, without spaces).

```csharp
bool ok = extract.GetField("Iban", out bool found, out string value, out string raw, out string reason, out int lineNumber, out string message);
if (!ok || !found || value != supplierIban)
{
    // do not pay: a person must look at it
}
```

**Limits**

- **A value that was found has the right form, but it can be false.** The sender controls the whole text, also the labels. Before a payment, compare the IBAN with your supplier record and the amount with the order. See [Text from outside](Labels.md#text-from-outside).
- **A value that a character in it or next to it could change is `InvalidValue`**: `100¹`, `2½`, `100l`, `100·50`, `100|200`, `éric@example.com`, or a single border `100|`. A pair of borders `|100|` gives `100`. See [Characters that can change a value](Types.md#characters-that-can-change-a-value).
- **A damaged number, date or IBAN stops a `RequireUnique` field**, also when another label has a valid value. See [Repeated labels](#repeated-labels-occurrence).
- **`raw`, and the `value` of a `Text` field, can hold formulas for Excel and invisible characters.** Write them to a cell that has the format Text, and compare `value`, not `raw`. See [What each value means](#what-each-value-means).
- `true` with `found` `false` is a normal result: `reason` says why. See [Reason codes](#reason-codes).
- It returns `false` for a name that is not a field of the template, and also for the name of a table: read that with `TryReadNextRow`.
- `lineNumber` is the line of the label when the value is missing, and 0 when there is no line.
- Without results it returns `false`.

## GetResultJson

Gives every field and table of the last extraction as JSON. It also has what the other methods do not give: the label that matched, the currency, the number of occurrences, and why a table has no rows.

**In:** nothing

**Out:** resultJson. See [The result JSON](#the-result-json)

**Example.** Put the whole result in a work queue, so that a person can see each reason.

```csharp
if (extract.GetResultJson(out string resultJson, out string message))
{
    // add resultJson to the queue
}
```

**Limits**

- **It has data from the text.** Handle it as carefully as the text itself.
- **`raw`, and the `value` of a `Text` field or column, can hold formulas for Excel and invisible characters.** Write them to a cell that has the format Text, and compare `value`, not `raw`. See [What each value means](#what-each-value-means).
- **A table can end before its last row, without a reason.** `firstUnreadLine` is a hint that rows are missing, and 0 does not prove that all rows were read. See [How a table is found](Tables.md#how-a-table-is-found).
- Without results it returns `false`.

## ResetFieldCursor, TryReadNextField

`TryReadNextField` reads the next field of the last extraction, in the order of the template. `ResetFieldCursor` starts again at the first field.

**In:** nothing

**Out:** `TryReadNextField`: hasItem, `false` when there are no more; name; value; raw; reason, null when the field was found; lineNumber. `ResetFieldCursor`: nothing besides `message`

**Example.** Write a line in the log for each field that was not found.

```csharp
extract.ResetFieldCursor(out string message);
while (extract.TryReadNextField(out bool hasItem, out string name, out string value, out string raw, out string reason, out int lineNumber, out message) && hasItem)
{
    if (reason != null)
    {
        // log name, reason and lineNumber
    }
}
```

**Limits**

- `TryReadNextField`: **a value that was found has the right form, but it can be false.** Before a payment, compare the IBAN with your supplier record and the amount with the order. See [Text from outside](Labels.md#text-from-outside).
- `TryReadNextField`: **`raw`, and the `value` of a `Text` field, can hold formulas for Excel and invisible characters.** Write them to a cell that has the format Text, and compare `value`, not `raw`. See [What each value means](#what-each-value-means).
- `TryReadNextField`: `true` does not mean that there was a field. At the end the result is `true` and `hasItem` is `false`, and it stays so until `ResetFieldCursor` or a new extraction.
- `TryReadNextField`: it does not give tables. Read them with `TryReadNextRow`.
- `ResetFieldCursor`: it does not start the rows of a table again. Only a new extraction does that.
- Without results it returns `false`. A loop such as the one above then ends too, and that is not the same as "no more fields".

## TryReadNextRow, GetRowValue

`TryReadNextRow` reads the next row of a table. `GetRowValue` then reads one cell of that row.

**In:** `TryReadNextRow`: table, ignoring case. `GetRowValue`: column, the header, ignoring case

**Out:** `TryReadNextRow`: hasItem, `false` when there are no more rows; rowNumber, counted from 1 in the table; rowJson, every cell of the row. `GetRowValue`: found; value, normalized, or null; raw, the text as it was; reason, `MissingValue` or `InvalidValue`, or null when the cell was read

**Example.** Add up the amounts, and compare the sum with the total of the invoice.

```csharp
decimal sum = 0;
bool complete = true;
bool ok;
while ((ok = extract.TryReadNextRow("Lines", out bool hasItem, out int rowNumber, out string rowJson, out string message)) && hasItem)
{
    if (extract.GetRowValue("Amount", out bool found, out string value, out string raw, out string reason, out message) && found)
        sum += decimal.Parse(value, CultureInfo.InvariantCulture);
    else
        complete = false;
}
if (!ok || !complete || sum != invoiceTotal)
{
    // rows can be missing: a person must look
}
```

**Limits**

- `TryReadNextRow`: **a table can end before its last row, without a reason.** `firstUnreadLine` in the result JSON is a hint that rows are missing, but 0 does not prove that all rows were read. Compare the number of rows with the number of items, or their sum with the total. See [How a table is found](Tables.md#how-a-table-is-found).
- `TryReadNextRow`: **no rows is not always an empty table.** `hasItem` is also `false` when the header line was not found, or when the table has more than 10,000 rows. The result JSON has the reason: `MissingLabel` or `TooManyRows`.
- `TryReadNextRow`: `rowJson` has the `raw` of each cell. It, and the `value` of a `Text` column, can hold formulas for Excel and invisible characters. See [What each value means](#what-each-value-means).
- `TryReadNextRow`: at the end the result is `true` and `hasItem` is `false`, and it stays so. Only a new extraction starts at the first row again. Each table has its own place.
- `TryReadNextRow`: it returns `false` for a table that is not in the template. The row that you read last then stays the current row.
- `GetRowValue`: **a value that a character in it or next to it could change is `InvalidValue`**: `100¹`, `2½`, `100l`, `100·50`, `100|200`, `éric@example.com`, or a single border `100|`. A pair of borders `|100|` gives `100`. See [Characters that can change a value](Types.md#characters-that-can-change-a-value).
- `GetRowValue`: **a value that was found has the right form, but it can be false.** Compare the values that matter with your own records. See [Text from outside](Labels.md#text-from-outside).
- `GetRowValue`: **`raw`, and the `value` of a `Text` column, can hold formulas for Excel and invisible characters.** Write them to a cell that has the format Text, and compare `value`, not `raw`. See [What each value means](#what-each-value-means).
- `GetRowValue`: it reads the row that `TryReadNextRow` gave last, of any table. With two tables, read all cells of a row before you read a row of the other table.
- `GetRowValue`: it returns `false` before you read a row, after the last row, and for a column that the table does not have.
- Without results it returns `false`.

## ClearResults

Removes the results of the last extraction. It also returns `true` when there are none.

**In:** nothing

**Out:** nothing besides `message`

**Example.** Do not keep the data of an email in memory longer than you need it.

```csharp
extract.ClearResults(out string message);
```

## What each value means

- `value`: normalized, culture-independent (`1234.50`, `2026-09-26`, an IBAN without spaces); null unless found.
- `raw`: exactly the text that was read (`EUR 1.234,50` from `Amount Due: EUR 1.234,50 incl. VAT`). Also given for an `InvalidValue`, so a person can
  see what was there.
- **`raw`, and the `value` of a `Text` field, are text from outside.** Take care when you pass them on:
  - Text that starts with `=`, `+`, `-` or `@` can be a formula for Excel. Write it to a cell that has the format Text.
  - `raw` can hold invisible characters and characters that change the reading direction. Compare `value`, not `raw`.
- `lineNumber`: 1-based; the value's line, or the label's line when the value is missing, or 0.

## Reason codes

`reason` is null when the field was found. Otherwise (a table's header line not found is `MissingLabel`, and a table cell can be `MissingValue`
or `InvalidValue`):

| Reason | Meaning |
|---|---|
| `MissingLabel` | None of the field's labels was found (for a pattern field: no match). |
| `MissingValue` | The label is there, but there is no text where the value should be. |
| `InvalidValue` | Text is there, but it is not a valid value of the field's type, or a character next to it could change it (see [Types](Types.md#characters-that-can-change-a-value)); `raw` shows it. |
| `AmbiguousValue` | The label appears more than once with different valid values, and the field is `RequireUnique`. |
| `PatternTimeout` | A pattern field took too long and was stopped, or all pattern fields together did (see [Patterns](Patterns.md)). |
| `TooManyMatches` | A pattern field matched more than 10,000 times. |
| `TooManyRows` | A table has more than 10,000 rows; it has no rows (tables only, see [Tables](Tables.md)). |

`missingRequiredCount` counts required fields that were not found, whatever the reason; optional fields never count.

## Repeated labels (occurrence)

- `RequireUnique` (the default): a label found more than once is fine when every valid occurrence has the **same** value (a total in a header and a
  footer); two **different** valid values are `AmbiguousValue`, never a guess. Occurrences without a value of the type (`n/a`, `see page 2` for
  a date) do not count. When none is valid, the first occurrence's reason is reported.
- **`RequireUnique` and a damaged value:** it never guesses between a damaged value and a valid one. The field is `InvalidValue`, also when another occurrence is valid, because the damaged one can be the real one:
  - each value that a character in it or next to it could change (`100¹`, `100l`, `éric@example.com`; see [Types](Types.md#characters-that-can-change-a-value));
  - a number with wrong thousands groups or in the other decimal style, a number that is too large, and a number with a fraction in an `Integer` field;
  - a date in one of the field's formats that does not exist (`2026-02-31`), or that has a character in it that cannot be read;
  - an IBAN of a known country that is too short, fails the check, or has a character in it that cannot be read.
- `First` / `Last`: that occurrence, as it is (if it is invalid, the field is invalid).

## The result JSON

```json
{
  "foundCount": 1,
  "missingRequiredCount": 0,
  "fields": [
    { "name": "Total", "found": true, "required": true, "value": "1234.50", "raw": "EUR 1.234,50", "reason": null, "explanation": null,
      "lineNumber": 3, "label": "Amount Due", "labelSlipped": false, "currency": "EUR", "occurrences": 1 }
  ]
}
```

`explanation` says in words why a field was not found; like every message, it never quotes the text. When the template has tables, there is also a
`tables` array: see [Reading rows](Tables.md#reading-rows).

## What discards results

Results belong to the template and text that produced them:

- **Discards results** (and the cursors): every accepted template change (`AddLabelFieldSimple`, `AddLabelField`, `AddPatternField`, `AddTableColumn`,
  `ClearTemplate`, `LoadTemplateJson`, `ConfigureLimits`), `ClearResults`, and every call to `ExtractFromText`, even one that fails.
- **Keeps results**: a refused template change, `GetTemplateJson`, `ValidateTemplateJson` and the read methods.

Before the first extraction (or after results are discarded), every reader returns `False` with a message saying to run `ExtractFromText` first.
