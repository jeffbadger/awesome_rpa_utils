# TextExtractAutomation

A Pega Robot Studio component (`TextExtractUtils`) that pulls labelled, typed business fields (an invoice number, a total, a due date, an IBAN)
out of text such as email bodies, OCR output and terminal screens, **without writing regular expressions**. Describe each field the way a person
sees it (the labels in front of it, where the value sits and what type it is) and read back a validated, normalized value or a stable reason code.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `TextExtractAutomation`
- Assembly: `TextExtractAutomation`
- No NuGet dependencies. Everything is in memory; messages never contain the text being read.

## Documentation

The [Documentation](Documentation/README.md) folder has the [QuickStart](Documentation/QuickStart.md), an example and the limits of each method
([Template](Documentation/Template.md), [Results](Documentation/Results.md)), a worked [EmailIntake](Documentation/EmailIntake.md) example with
`LocalQueueUtils`, and these pages: [Labels](Documentation/Labels.md), [Types](Documentation/Types.md), [Tables](Documentation/Tables.md),
[Patterns](Documentation/Patterns.md) and [Limits](Documentation/Limits.md).

## Templates

A template is a list of fields. A **label field** is found by the words in front of its value; a **pattern field** (an escape hatch for text with no
stable label) is found by a regular expression with a named group `value`.

```json
{
  "schemaVersion": 1,
  "fields": [
    { "name": "InvoiceNumber", "kind": "Label", "labels": ["Invoice No", "Invoice Number", "Invoice #"], "type": "Code" },
    { "name": "Total", "kind": "Label", "labels": ["Total", "Amount Due"], "type": "Amount", "decimalStyle": "CommaDecimal" },
    { "name": "DueDate", "kind": "Label", "labels": ["Due Date"], "position": "NextLine", "type": "Date", "dateFormats": ["dd/MM/yyyy", "yyyy-MM-dd"] }
  ]
}
```

- **Labels** are alternatives (`Invoice No|Invoice Number` in the builder methods). The value is on the same line (`SameLine`, the default), on the
  next line (`NextLine`) or under the label (`Below`): see [Labels](Documentation/Labels.md).
- **Occurrence** when a label appears more than once: `RequireUnique` (default, never guesses between two values), `First` or `Last`: see
  [Repeated labels](Documentation/Results.md#repeated-labels-occurrence).
- **Type** decides what a valid value is: `Text`, `Code`, `Integer`, `Decimal`, `Amount`, `Date`, `Email`, `Iban`, `Percentage`: see
  [Types](Documentation/Types.md).
- **Decimal style** (a drop-down) for numbers: `DotDecimal` (1,234.56, the default) or `CommaDecimal` (1.234,56). One style per field, never guessed.
- **Date formats** for `Date` fields: `yyyy-MM-dd` when none are given. Never the machine culture.
- A **table** reads fixed-width rows under a header line: see [Tables](Documentation/Tables.md).

The rules and limits of each setting are at the methods: see [Template](Documentation/Template.md).

## Methods

All 17 methods and their signatures. On any failure a method sets every output to its failure value (null strings, 0 counts and line
numbers and row numbers, `False` flags) and returns a message naming the operation; success has no message.

### Template

Examples and limits: [Template](Documentation/Template.md)

| Method | Signature | Description |
|---|---|---|
| `ClearTemplate` | `bool ClearTemplate(out string message)` | Removes every field and table and restores the default limits. Also clears any results. |
| `AddLabelFieldSimple` | `bool AddLabelFieldSimple(string name, string labels, FieldType type, out string message)` | Adds a required field whose value follows one of its labels on the same line. Labels are alternatives separated by \|, for example Invoice No\|Invoice Number. The type decides what a valid value is; numbers use DotDecimal (1,234.56) and dates yyyy-MM-dd. |
| `AddLabelField` | `bool AddLabelField(string name, string labels, ValuePosition position, FieldType type, DecimalStyle decimalStyle, string dateFormats, bool required, Occurrence occurrence, out string message)` | Adds a field with every option: where the value sits relative to the label, how numbers are written (DecimalStyle, used by Integer, Decimal, Amount and Percentage fields), the date formats for a Date field (separated by \|; empty for yyyy-MM-dd, and empty for every other type), whether it is required, and what to do when the label appears more than once. |
| `AddPatternField` | `bool AddPatternField(string name, string pattern, FieldType type, DecimalStyle decimalStyle, string dateFormats, out string message)` | Adds a required field found by a regular expression with a named group called value, for text that has no stable label (an escape hatch; label fields need no pattern). DecimalStyle and date formats work as in AddLabelField. The match times out rather than hanging the robot. |
| `AddTableColumn` | `bool AddTableColumn(string table, string header, FieldType type, DecimalStyle decimalStyle, string dateFormats, out string message)` | Adds a column to a table (rows under a header line), creating the table when the name is new. The header text is found on the header line like a label and names the column for GetRowValue; the type, decimal style and date formats read each cell as they read a field. |
| `LoadTemplateJson` | `bool LoadTemplateJson(string templateJson, out string message)` | Replaces the whole template from JSON. An invalid template is rejected whole and the previous one stays in force. |
| `GetTemplateJson` | `bool GetTemplateJson(out string templateJson, out string message)` | Returns the current template, including limits, as canonical JSON that LoadTemplateJson accepts. |
| `ValidateTemplateJson` | `bool ValidateTemplateJson(string templateJson, out int errorCount, out string reportJson, out string message)` | Checks a JSON template without loading it. Returns True when the check ran; errorCount is 0 for a valid template and reportJson lists every problem with its path. |
| `ConfigureLimits` | `bool ConfigureLimits(int maximumTextCharacters, out string message)` | Sets the longest text ExtractFromText accepts, in characters (default 1,000,000; maximum 10,000,000). Longer text fails whole. |

### Run

Examples and limits: [Results](Documentation/Results.md#extractfromtext)

| Method | Signature | Description |
|---|---|---|
| `ExtractFromText` | `bool ExtractFromText(string text, out int foundCount, out int missingRequiredCount, out string message)` | Extracts every field and table of the template from the text. True means the extraction ran, even when fields were not found; foundCount and missingRequiredCount summarize the fields, GetField reads each field and TryReadNextRow each table row. |

### Results

Examples and limits: [Results](Documentation/Results.md)

| Method | Signature | Description |
|---|---|---|
| `GetField` | `bool GetField(string name, out bool found, out string value, out string raw, out string reason, out int lineNumber, out string message)` | Reads one field of the last extraction: found, the normalized value, the text as it appeared, a reason code when it was not found or not valid, and the 1-based line number (0 when none). |
| `GetResultJson` | `bool GetResultJson(out string resultJson, out string message)` | Returns every field and table of the last extraction as JSON, with values, text as found, reasons and line numbers. |
| `ResetFieldCursor` | `bool ResetFieldCursor(out string message)` | Restarts TryReadNextField from the first field. |
| `TryReadNextField` | `bool TryReadNextField(out bool hasItem, out string name, out string value, out string raw, out string reason, out int lineNumber, out string message)` | Reads the next field of the last extraction, in template order. hasItem is False when there are no more; reason is null when the field was found and valid. |
| `TryReadNextRow` | `bool TryReadNextRow(string table, out bool hasItem, out int rowNumber, out string rowJson, out string message)` | Reads the next row of a table from the last extraction. hasItem is False when there are no more rows (or the table's header was not found). rowNumber is 1-based within the table; rowJson holds every cell; GetRowValue then reads one cell of this row. |
| `GetRowValue` | `bool GetRowValue(string column, out bool found, out string value, out string raw, out string reason, out string message)` | Reads one cell (by column header, ignoring case) of the row TryReadNextRow read last: found, the normalized value, the text as it appeared, and a reason (MissingValue or InvalidValue) when it was not found. |
| `ClearResults` | `bool ClearResults(out string message)` | Discards the last extraction's results. Succeeds even when there are none. |

## Notes & Caveats

These notes are about text from outside, and about the whole component. The limits of one method are at that method.

- **The sender controls the whole text, also the labels.** The component checks the form of a value, not whether it is true. Before a payment, compare
  the IBAN with your supplier record and the amount with the order (see [Labels](Documentation/Labels.md#text-from-outside)).
- **A value that a character in it or next to it could change is `InvalidValue`**: `100¹`, `2½`, `100l`, `100·50`, `100|200`, `éric@example.com`, or a
  single border `100|`. A pair of borders `|100|` gives `100` (see [Types](Documentation/Types.md#characters-that-can-change-a-value)).
- **A damaged number, date or IBAN stops a `RequireUnique` field**, also when another label has a valid value (see
  [Results](Documentation/Results.md#repeated-labels-occurrence)).
- A table can end before its last row, without a reason. `firstUnreadLine` in the result JSON is a hint that rows are missing (see [Tables](Documentation/Tables.md#how-a-table-is-found)).
- `raw` and `Text` values can hold formulas for Excel and invisible characters (see [Results](Documentation/Results.md)).
- **`true` does not mean that a value was found.** `ExtractFromText` returns `True` also when it finds nothing: read `missingRequiredCount`, and the
  `reason` of each field (see [Reason codes](Documentation/Results.md#reason-codes)).
- **Results belong to one text and one template.** Every accepted template change, `ClearResults` and every extraction attempt (even one that fails)
  discards the previous results and cursor; a refused change and the read methods keep them. Before an extraction, every reader fails with a message
  saying to run `ExtractFromText` first (see [What discards results](Documentation/Results.md#what-discards-results)).
- **Use one instance per automation flow.** While an extraction runs, a call from another thread to the same component waits until it ends.
- **Methods with their own limits.** Read them before you use the method:
  - Template: [`ClearTemplate`](Documentation/Template.md#cleartemplate), [`AddLabelFieldSimple`](Documentation/Template.md#addlabelfieldsimple-addlabelfield), [`AddLabelField`](Documentation/Template.md#addlabelfieldsimple-addlabelfield), [`AddPatternField`](Documentation/Template.md#addpatternfield), [`AddTableColumn`](Documentation/Template.md#addtablecolumn), [`LoadTemplateJson`](Documentation/Template.md#loadtemplatejson), [`ValidateTemplateJson`](Documentation/Template.md#validatetemplatejson), [`ConfigureLimits`](Documentation/Template.md#configurelimits)
  - Run: [`ExtractFromText`](Documentation/Results.md#extractfromtext)
  - Results: [`GetField`](Documentation/Results.md#getfield), [`GetResultJson`](Documentation/Results.md#getresultjson), [`ResetFieldCursor`](Documentation/Results.md#resetfieldcursor-tryreadnextfield), [`TryReadNextField`](Documentation/Results.md#resetfieldcursor-tryreadnextfield), [`TryReadNextRow`](Documentation/Results.md#tryreadnextrow-getrowvalue), [`GetRowValue`](Documentation/Results.md#tryreadnextrow-getrowvalue)
