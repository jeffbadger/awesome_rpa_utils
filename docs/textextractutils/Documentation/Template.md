# Template

[Find a method](../../../CrossReference.md#textextractutils-template) · [Exact signatures](../README.md#template) · [All pages](README.md)

Say which fields and tables to look for, and how long the text may be.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and nothing changed: the template and the results of the last extraction stay.
- **A call that changes the template discards the results of the last extraction.** Only `GetTemplateJson` and `ValidateTemplateJson` keep them. See [What discards results](Results.md#what-discards-results).
- `name` is your name for the field. You read the value with it later.
- `type` decides what a valid value is, and what it looks like when you read it. See [Types](Types.md).
- `decimalStyle` says how numbers are written: `DotDecimal` (`1,234.56`) or `CommaDecimal` (`1.234,56`).

**On this page:** [ClearTemplate](#cleartemplate) · [AddLabelFieldSimple, AddLabelField](#addlabelfieldsimple-addlabelfield) · [AddPatternField](#addpatternfield) · [AddTableColumn](#addtablecolumn) · [LoadTemplateJson](#loadtemplatejson) · [GetTemplateJson](#gettemplatejson) · [ValidateTemplateJson](#validatetemplatejson) · [ConfigureLimits](#configurelimits)

## ClearTemplate

Removes every field and table, and goes back to the default limits.

**In:** nothing

**Out:** nothing besides `message`

**Example.** One component reads invoices first, and then reminders with other fields.

```csharp
extract.ClearTemplate(out string message);
extract.AddLabelFieldSimple("ReminderNumber", "Reminder No", FieldType.Code, out message);
```

**Limits**

- It discards the results of the last extraction.
- It also puts the longest text (`ConfigureLimits`) back to 1,000,000 characters. Set it again when you need more.

## AddLabelFieldSimple, AddLabelField

Adds a field that is found by the words in front of its value.

**In:** name, labels (alternatives with `|` between them), type. `AddLabelField` also: position (`SameLine`, `NextLine` or `Below`), decimalStyle, dateFormats (with `|` between them, or empty), required, occurrence (`RequireUnique`, `First` or `Last`)

**Out:** nothing besides `message`

**Example.** The invoice number is on the same line as its label. The total is written as `1.234,50`, and the due date is on the line below its label.

```csharp
extract.AddLabelFieldSimple("InvoiceNumber", "Invoice No|Invoice Number", FieldType.Code, out string message);
extract.AddLabelField("Total", "Amount Due|Total", ValuePosition.SameLine, FieldType.Amount, DecimalStyle.CommaDecimal, "", true, Occurrence.RequireUnique, out message);
extract.AddLabelField("Due", "Due Date", ValuePosition.NextLine, FieldType.Date, DecimalStyle.DotDecimal, "dd/MM/yyyy|yyyy-MM-dd", true, Occurrence.RequireUnique, out message);
```

**Limits**

- **The sender of the text can write your labels too.** `First` and `Last` take that occurrence, whoever wrote it. `RequireUnique` reports two different valid values as `AmbiguousValue`, but it ignores an occurrence without a value of the type. See [Text from outside](Labels.md#text-from-outside).
- `AddLabelFieldSimple`: the value is on the same line, the field is required, and the occurrence is `RequireUnique`. Numbers are `DotDecimal` (`1,234.56`) and dates are `yyyy-MM-dd`. Use `AddLabelField` for a text with another style: an amount of `1.234` is read here as just over one.
- `AddLabelField`: a field has one decimal style, and it is never guessed: `1,234` means a thousand and more in one style and just over one in the other. Text that mixes both styles needs two templates, or two fields with different labels.
- `AddLabelField`: the decimal style is only for `Integer`, `Decimal`, `Amount` and `Percentage`. For the other types it is ignored.
- `AddLabelField`: date formats are only for `Date`. Leave them empty for every other type, or the field is refused. When they are empty for a `Date`, it is `yyyy-MM-dd`. At most 10 formats, made of `yyyy`, `MM` and `dd` (each once), the separators `-` `/` `.` `,` and space, and quoted text. The machine's culture is never used.
- A field has at most 20 labels. Each has a letter or digit, no line break or tab, and at most 128 characters. The same label twice, ignoring case, is refused.
- Labels are whole words, and casing does not matter. A label with four or more letters and digits is also found with a small OCR mistake in it: see [OCR slips](Labels.md#ocr-slips).
- A name has 1 to 128 characters and is unique over all fields and tables, ignoring case. A template has at most 200 fields.
- A template that becomes longer than 256,000 characters, as `GetTemplateJson` writes it, is refused. So anything accepted can be saved and loaded again.
- It discards the results of the last extraction.

## AddPatternField

Adds a field that is found by a regular expression, for text that has no stable label.

**In:** name, pattern (a .NET regular expression with a group named `value`), type, decimalStyle, dateFormats (with `|` between them, or empty)

**Out:** nothing besides `message`

**Example.** A reference such as `ABC-123` is somewhere in a sentence.

```csharp
extract.AddPatternField("Ref", @"Ref\s*[:#]?\s*(?<value>[A-Z]{3}-\d+)", FieldType.Code, DecimalStyle.DotDecimal, "", out string message);
```

**Limits**

- **Your pattern decides where the value ends.** `(?<value>\d+)` still reads `100` from `100l`, which can be 1001. Capture the whole text (`Total: (?<value>.+)`) to let the type see it. A raised character, a fraction, a single `|` and a dot at half height next to the value are seen also when the pattern stops in front of them: then the field is `InvalidValue`. A `|` that your pattern itself matches is a delimiter. See [Characters that can change a value](Types.md#characters-that-can-change-a-value).
- **The time is limited, so a slow pattern cannot hang the robot.** Each match attempt stops after 100 ms, all matches of one field after 1 s, and all pattern fields of one extraction together after 10 s. The field is then `PatternTimeout`, and so are the pattern fields that are left after the 10 s. Label fields and tables are still read.
- More than 10,000 matches is `TooManyMatches`. A `First` field stops at its first match.
- The pattern must compile, have a group named `value`, and have at most 1,024 characters. Otherwise the field is refused.
- It runs on the original text without options. Write them in the pattern: `(?i)` to ignore casing, `(?m)` for `^` and `$` at each line. Lines of Windows text end in `\r\n`, so with `(?m)` write `\r?$`.
- A match with an empty `value` group does not count.
- The field is required and `RequireUnique`. For `First`, `Last` or optional, set `occurrence` or `required` in a JSON template (`LoadTemplateJson`).
- A field has one decimal style, and it is never guessed. For types other than `Integer`, `Decimal`, `Amount` and `Percentage` it is ignored.
- Date formats are only for `Date`, at most 10. Leave them empty for every other type, or the field is refused. When they are empty for a `Date`, it is `yyyy-MM-dd`. The machine's culture is never used.
- A name has 1 to 128 characters and is unique over all fields and tables, ignoring case. A template has at most 200 fields.
- A template that becomes longer than 256,000 characters, as `GetTemplateJson` writes it, is refused.
- It discards the results of the last extraction.

## AddTableColumn

Adds a column to a table: rows under a header line. A new table name makes a new table.

**In:** table, header (the text above the column), type, decimalStyle, dateFormats (with `|` between them, or empty)

**Out:** nothing besides `message`

**Example.** Read the item, the quantity and the amount of each invoice line.

```csharp
extract.AddTableColumn("Lines", "Item", FieldType.Code, DecimalStyle.DotDecimal, "", out string message);
extract.AddTableColumn("Lines", "Qty", FieldType.Integer, DecimalStyle.DotDecimal, "", out message);
extract.AddTableColumn("Lines", "Amount", FieldType.Amount, DecimalStyle.DotDecimal, "", out message);
```

**Limits**

- **A table can end before its last row, without a reason:** at a blank line, or at a line with one of your field labels in it. See [How a table is found](Tables.md#how-a-table-is-found).
- The headers of all columns must be on one line. If one is not there, the table is not found (`MissingLabel`) and has no rows.
- The cells of a row need two or more spaces between them. One space keeps `Red widget` together.
- At most 20 tables in a template, 50 columns in a table, and 10,000 rows. A table with more rows gives no rows at all, with the reason `TooManyRows` in the result JSON.
- A header is one label: a letter or digit, no line break or tab, no `|`, and at most 128 characters. It is unique in its table, ignoring case and spacing.
- A table name has 1 to 128 characters and is unique over all fields and tables, ignoring case. Write it exactly the same for each column of the table.
- A column has one decimal style, and it is never guessed. For types other than `Integer`, `Decimal`, `Amount` and `Percentage` it is ignored.
- Date formats are only for `Date`, at most 10. Leave them empty for every other type, or the column is refused. When they are empty for a `Date`, it is `yyyy-MM-dd`. The machine's culture is never used.
- A template that becomes longer than 256,000 characters, as `GetTemplateJson` writes it, is refused.
- It discards the results of the last extraction.

## LoadTemplateJson

Replaces the whole template with one from JSON.

**In:** templateJson. See [Templates](../README.md#templates) for an example

**Out:** nothing besides `message`

**Example.** The template is in a file, so that you can change it without a new version of the automation.

```csharp
string templateJson = File.ReadAllText(templatePath);
if (!extract.LoadTemplateJson(templateJson, out string message))
{
    // stop: message names the first problem, and the template from before is still in use
}
```

**Limits**

- With any problem, the whole JSON is refused, and the template from before stays in use with its results. `message` names the first problem. `ValidateTemplateJson` lists them.
- Unknown or repeated properties, wrong types and enum values as numbers are errors. So are comments, trailing commas and a missing `schemaVersion`.
- A field has one decimal style, and it is never guessed. Unlike in the `Add...` methods, `decimalStyle` is refused for types other than `Integer`, `Decimal`, `Amount` and `Percentage`. `dateFormats` is refused for types other than `Date`.
- **It replaces the longest text too.** Without `limits` in the JSON, it is 1,000,000 characters again, also after `ConfigureLimits`.
- A template without fields and tables is accepted, but then `ExtractFromText` fails.
- The JSON has at most 256,000 characters, also in the form that `GetTemplateJson` writes, and at most 64 levels. The limits for names, labels, patterns, fields and tables are those of the `Add...` methods: see [Limits](Limits.md).
- It discards the results of the last extraction.

## GetTemplateJson

Gives the current template as JSON, to save it and load it again with `LoadTemplateJson`. Every option is in it, also the ones that you did not set, and the longest text too.

**In:** nothing

**Out:** templateJson

**Example.** Build the template once with method calls, and save it in a file.

```csharp
if (extract.GetTemplateJson(out string templateJson, out string message))
{
    File.WriteAllText(templatePath, templateJson);
}
```

## ValidateTemplateJson

Checks a JSON template without loading it. Your template and results stay as they are.

**In:** templateJson

**Out:** errorCount; reportJson, with the path, a code and an explanation of each problem

**Example.** Check a template that somebody changed, before the robot uses it.

```csharp
bool ran = extract.ValidateTemplateJson(templateJson, out int errorCount, out string reportJson, out string message);
if (!ran || errorCount > 0)
{
    // do not use it: message says why the check did not run, reportJson lists the problems
}
```

**Limits**

- **`true` means only that the check ran.** The template is valid when the result is `true` and `errorCount` is 0.
- **`errorCount` is also 0 when the check did not run**, such as for a text of more than 256,000 characters. So test the result too.
- `reportJson` has at most the first 100 problems. `errorCount` counts all that were found, and `truncated` is then `true`.
- Text that is not JSON gives one problem. The others show when that one is repaired.
- A template without fields and tables is valid, but then `ExtractFromText` fails.

## ConfigureLimits

Sets the longest text that `ExtractFromText` accepts.

**In:** maximumTextCharacters

**Out:** nothing besides `message`

**Example.** A monthly report has about 3 million characters.

```csharp
extract.ConfigureLimits(5000000, out string message);
```

**Limits**

- From 1 to 10,000,000 characters. It is 1,000,000 when you do not set it.
- **A longer text is refused whole**, and not cut off: `ExtractFromText` then returns `false` and leaves no results.
- A text and a template at the maximums take seconds, and some texts of 10,000,000 characters can need about 1.5 GB of memory (calculated, not measured). See [Measured cost](Limits.md#measured-cost).
- `ClearTemplate` sets it back, and `LoadTemplateJson` replaces it.
- It discards the results of the last extraction.
