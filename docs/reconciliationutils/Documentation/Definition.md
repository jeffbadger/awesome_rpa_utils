# Definition

[Find a method](../../../CrossReference.md#reconciliationutils-definition) · [Exact signatures](../README.md#definition) · [All pages](README.md)

Say which fields identify a record (keys), which fields to compare (comparisons), and how large a run may be (limits).

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and nothing changed: the definition and the results of the last run stay.
- **A call that changes the definition discards the results of the last run.** Three methods keep them: `GetDefinitionJson`, `ValidateDefinitionJson` and `ConfigureOutputLimit`. See [Which calls discard results](Configuration.md#which-calls-discard-results).
- `name` is your name for the key or the comparison. It comes back in the results.
- `leftPointer` and `rightPointer` select the field on each side, such as `/invoiceNumber`. See [Pointers](Configuration.md#pointers).
- `nullPolicy` is `RequireValue` (a null on either side is invalid) or `AllowBothNull` (two nulls are equal). See [Null policy](ComparisonRules.md#null-policy).
- A `...Simple` method uses the safe defaults: no trimming, case-sensitive, tolerance `0`, and a value is required on both sides.

**On this page:** [ClearDefinition](#cleardefinition) · [AddKeyMappingSimple, AddKeyMapping](#addkeymappingsimple-addkeymapping) · [AddTextComparisonSimple, AddTextComparison](#addtextcomparisonsimple-addtextcomparison) · [AddDecimalComparisonSimple, AddDecimalComparison](#adddecimalcomparisonsimple-adddecimalcomparison) · [AddBooleanComparisonSimple, AddBooleanComparison](#addbooleancomparisonsimple-addbooleancomparison) · [AddMoneyComparisonSimple, AddMoneyComparison](#addmoneycomparisonsimple-addmoneycomparison) · [AddCalendarDateComparisonSimple, AddCalendarDateComparison](#addcalendardatecomparisonsimple-addcalendardatecomparison) · [AddInstantComparisonSimple, AddInstantComparison](#addinstantcomparisonsimple-addinstantcomparison) · [LoadDefinitionJson](#loaddefinitionjson) · [GetDefinitionJson](#getdefinitionjson) · [ValidateDefinitionJson](#validatedefinitionjson) · [ConfigureLimits](#configurelimits) · [ConfigureOutputLimit](#configureoutputlimit) · [ConfigureTableLimits](#configuretablelimits)

## ClearDefinition

Goes back to the default definition: no keys, no comparisons and the default limits.

**In:** nothing

**Out:** nothing besides `message`

**Example.** One component reconciles invoices first, and then customers with other fields.

```csharp
recon.ClearDefinition(out string message);
recon.AddKeyMappingSimple("Customer", "/customerId", "/id", out message);
```

**Limits**

- It discards the results of the last run.
- It also puts the output limit (`ConfigureOutputLimit`) and the DataTable limits (`ConfigureTableLimits`) back to their defaults. Set them again when you need others.

## AddKeyMappingSimple, AddKeyMapping

Adds a field that identifies a record. Two records belong together when all their keys are the same.

**In:** name, leftPointer, rightPointer. `AddKeyMapping` also: trim, ignoreCase

**Out:** nothing besides `message`

**Example.** The company code has other casing and spaces in one system. The invoice number must be exactly the same.

```csharp
recon.AddKeyMapping("Company", "/company", "/entity", true, true, out string message);
recon.AddKeyMappingSimple("Invoice", "/invoiceNumber", "/invoiceId", out message);
```

**Limits**

- `AddKeyMappingSimple`: it does not trim, and it is case-sensitive. `"INV-1 "` and `"INV-1"` are then two different records.
- `AddKeyMapping`: with `ignoreCase`, some variants of a letter match too, such as `µ` (micro sign) and `μ` (Greek mu). Leave it off if these differences matter. See [Keys](Configuration.md#keys).
- `AddKeyMapping`: `trim` removes Unicode white space, not only spaces.
- **A row without a usable key is not matched.** It becomes an `InvalidRecord`, and the run goes on. A key is a JSON string or a JSON integer. A fraction, an exponent, a Boolean, an object or an array is not usable, and also not a missing, null or empty key. So a pointer with a typing mistake makes every row of that side an `InvalidRecord`.
- An integer is used as its exact text: `123` and `"123"` are the same key, but `7` and `"007"` are not.
- When a key is in more than one row of a side, those rows are one `DuplicateKey` result, and they are not compared.
- A definition has at most 16 keys. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddTextComparisonSimple, AddTextComparison

Compares a text field of the two records.

**In:** name, leftPointer, rightPointer. `AddTextComparison` also: trim, ignoreCase, nullPolicy

**Out:** nothing besides `message`

**Example.** The reference must be exactly the same. For the status, casing and spaces around it do not matter, and it may be empty (null) on both sides.

```csharp
recon.AddTextComparisonSimple("Reference", "/reference", "/ref", out string message);
recon.AddTextComparison("Status", "/status", "/status", true, true, ComparisonNullPolicy.AllowBothNull, out message);
```

**Limits**

- `AddTextComparisonSimple`: it does not trim, it is case-sensitive, and a null on either side is invalid (`NullNotAllowed`).
- `AddTextComparison`: with `ignoreCase`, some variants of a letter match too, such as `µ` (micro sign) and `μ` (Greek mu). Leave it off if these differences matter. See [Text](ComparisonRules.md#text).
- `AddTextComparison`: `trim` removes Unicode white space around the text. White space inside the text always counts.
- Both sides must be text. A number or a Boolean is `InvalidType`.
- A missing field is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`. A null and an empty text are never the same.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddDecimalComparisonSimple, AddDecimalComparison

Compares a number of the two records, exactly or with a tolerance.

**In:** name, leftPointer, rightPointer. `AddDecimalComparison` also: absoluteTolerance (text, such as `"0.01"`), nullPolicy

**Out:** nothing besides `message`

**Example.** The quantity must be the same. The amount may differ by one cent.

```csharp
recon.AddDecimalComparisonSimple("Quantity", "/quantity", "/qty", out string message);
recon.AddDecimalComparison("Amount", "/amount", "/paidAmount", "0.01", ComparisonNullPolicy.RequireValue, out message);
```

**Limits**

- `AddDecimalComparisonSimple`: the tolerance is `0`, and a null on either side is invalid (`NullNotAllowed`).
- `AddDecimalComparison`: `absoluteTolerance` is text: digits with an optional fraction, such as `"0"` or `"0.01"`. A sign, an exponent, a comma or another separator is refused, and also a number that a decimal cannot hold exactly. A difference that is equal to the tolerance still matches.
- Each side is a JSON number, or text such as `"-12.50"`. Text with an exponent, a thousands separator, a currency sign or a space is `InvalidDecimal`.
- Values are never rounded. More than 28 decimal places, more than about 29 significant digits, or a value beyond `79228162514264337593543950335` is `InvalidDecimal`.
- It does not look at a currency. For amounts in more than one currency, use `AddMoneyComparison`.
- A missing field is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`. A null and a zero are never the same.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddBooleanComparisonSimple, AddBooleanComparison

Compares a true/false field of the two records.

**In:** name, leftPointer, rightPointer. `AddBooleanComparison` also: nullPolicy

**Out:** nothing besides `message`

**Example.** Both systems must agree that the invoice is approved. The field for a hold may be null on both sides.

```csharp
recon.AddBooleanComparisonSimple("Approved", "/approved", "/isApproved", out string message);
recon.AddBooleanComparison("On hold", "/hold", "/hold", ComparisonNullPolicy.AllowBothNull, out message);
```

**Limits**

- `AddBooleanComparisonSimple`: a null on either side is invalid (`NullNotAllowed`).
- Both sides must be JSON `true` or `false`. Nothing is converted: `"true"`, `"yes"`, `1` and `0` are `InvalidType`.
- A missing field is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddMoneyComparisonSimple, AddMoneyComparison

Compares an amount and its currency. Amounts in different currencies are never compared.

**In:** name, leftPointer, rightPointer, leftCurrencyPointer, rightCurrencyPointer. `AddMoneyComparison` also: absoluteTolerance (text, such as `"0.01"`), nullPolicy

**Out:** nothing besides `message`

**Example.** The tax must be exactly the same. The total may differ by one cent, in the same currency.

```csharp
recon.AddMoneyComparisonSimple("Tax", "/tax", "/taxAmount", "/currency", "/currencyCode", out string message);
recon.AddMoneyComparison("Total", "/total", "/paidAmount", "/currency", "/currencyCode", "0.01", ComparisonNullPolicy.RequireValue, out message);
```

**Limits**

- `AddMoneyComparisonSimple`: the tolerance is `0`, and a null amount on either side is invalid (`NullNotAllowed`).
- `AddMoneyComparison`: `absoluteTolerance` is text: digits with an optional fraction, such as `"0"` or `"0.01"`. A sign, an exponent, a comma or another separator is refused, and also a number that a decimal cannot hold exactly. A difference that is equal to the tolerance still matches.
- **Different currencies are a `CurrencyMismatch`, and the amounts are not compared.** There is no delta, and no tolerance hides it.
- A currency is three letters, in any casing, and spaces around it do not matter. There is no list of real currencies: `XXX` is as valid as `USD`. A null currency is `InvalidCurrency`, also with `AllowBothNull`.
- An amount follows the rules of a decimal: text with an exponent, a separator, a currency sign or a space is `InvalidDecimal`, and a value is never rounded. See [Money](ComparisonRules.md#money).
- A missing amount or currency is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddCalendarDateComparisonSimple, AddCalendarDateComparison

Compares a date without a time. Each side has its own date format.

**In:** name, leftPointer, rightPointer, leftFormat, rightFormat. `AddCalendarDateComparison` also: toleranceDays, nullPolicy

**Out:** nothing besides `message`

**Example.** One system writes `29/02/2024`, the other one `2024-02-29`. The due date may differ by two days.

```csharp
recon.AddCalendarDateComparisonSimple("Invoice date", "/date", "/invoiceDate", "dd/MM/yyyy", "yyyy-MM-dd", out string message);
recon.AddCalendarDateComparison("Due", "/due", "/dueDate", "dd/MM/yyyy", "yyyy-MM-dd", 2, ComparisonNullPolicy.RequireValue, out message);
```

**Limits**

- `AddCalendarDateComparisonSimple`: the tolerance is 0 days, and a null on either side is invalid (`NullNotAllowed`). The two formats are still required.
- `AddCalendarDateComparison`: `toleranceDays` is 0 or more, in whole calendar days. Weekends and holidays count. A difference that is equal to the tolerance still matches.
- A format has `yyyy`, `MM` and `dd`, each exactly once, with the separators `- / . ,`, a space, and quoted text. A time, a month name, a year of two digits or a day of one digit is refused. See [Calendar dates](ComparisonRules.md#calendar-dates).
- **Both sides must be text.** A `DateTime` cell of a DataTable is `InvalidType`: put dates in a text column.
- The text must be exactly in the format, without spaces around it. Other text, empty text and a date that does not exist are `InvalidDate`.
- A missing field is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## AddInstantComparisonSimple, AddInstantComparison

Compares a moment in time: a date and a time with an offset or `Z`.

**In:** name, leftPointer, rightPointer. `AddInstantComparison` also: toleranceSeconds, nullPolicy

**Out:** nothing besides `message`

**Example.** `2026-09-26T14:30:00Z` and `2026-09-26T10:30:00-04:00` are the same moment. The time of posting may differ by one minute.

```csharp
recon.AddInstantComparisonSimple("Created", "/created", "/createdAt", out string message);
recon.AddInstantComparison("Posted", "/posted", "/postedAt", 60, ComparisonNullPolicy.RequireValue, out message);
```

**Limits**

- `AddInstantComparisonSimple`: the tolerance is 0 seconds, and a null on either side is invalid (`NullNotAllowed`).
- `AddInstantComparison`: `toleranceSeconds` is 0 or more, in whole seconds, and it is exact: a difference of 1.0000001 seconds is more than a tolerance of 1.
- **A value without an offset is `InvalidDate`**, such as `2024-03-01T12:00:00`. It is never read in the time zone of the machine.
- Only `yyyy-MM-ddTHH:mm:ss` is read, with an optional fraction of 1 to 7 digits, and then `Z` or an offset such as `+02:00`. `T` and `Z` are upper case. See [Instants](ComparisonRules.md#instants).
- **Both sides must be text.** A `DateTime` or `DateTimeOffset` cell of a DataTable is `InvalidType`: put the values in a text column.
- A missing field is always invalid (`MissingField`), even when both sides miss it and with `AllowBothNull`.
- A definition has at most 128 comparisons. A name has 1 to 128 characters and is unique over all keys and comparisons, ignoring case.
- A name or pointer that is not valid text is refused with `InvalidName` or `InvalidPointer`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- A definition that becomes longer than 256,000 characters is refused with `DefinitionTooLarge`: see [With JSON](Configuration.md#with-json).
- It discards the results of the last run.

## LoadDefinitionJson

Replaces the whole definition with one from JSON text.

**In:** definitionJson, as in [With JSON](Configuration.md#with-json)

**Out:** nothing besides `message`

**Example.** The definition is in a file, so that it can change without a change to the automation.

```csharp
if (!recon.LoadDefinitionJson(definitionJson, out string message))
{
    // message has the first problem and the number of other problems. The definition from before is still in use.
}
```

**Limits**

- **It replaces everything, also the four limits of `ConfigureLimits`.** What the JSON does not name gets its default. The output limit and the DataTable limits are not in the JSON, and stay as they are.
- **With any problem, the whole text is refused**, and the definition from before stays.
- An unknown or repeated property, a wrong type, a number in place of a name for `nullPolicy` or `kind`, and an option that does not belong to the kind are errors. Comments and trailing commas are errors too.
- `"schemaVersion": 1` is required.
- At most 256,000 characters, also as `GetDefinitionJson` writes it (`DefinitionTooLarge`), and at most 64 levels deep (`DepthLimit`).
- A definition without a key is accepted, but a run with it fails.
- Text that is not valid is refused with `InvalidText`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- `message` has only the first problem. `ValidateDefinitionJson` gives up to 100.
- It discards the results of the last run.

## GetDefinitionJson

Gives the current definition as JSON, with every option written out.

**In:** nothing

**Out:** definitionJson

**Example.** Build the definition with methods once, and save it for the next runs.

```csharp
if (recon.GetDefinitionJson(out string definitionJson, out string message))
{
    // save definitionJson, and load it later with LoadDefinitionJson
}
```

**Limits**

- The text has the four limits of `ConfigureLimits`, but not the output limit and not the DataTable limits. After you load it in another component, set those two again with `ConfigureOutputLimit` and `ConfigureTableLimits`.

## ValidateDefinitionJson

Checks a definition without loading it, and lists what is wrong.

**In:** definitionJson

**Out:** errorCount, 0 when the definition is valid; reportJson, with the `path`, the `code` and the `message` of each problem

**Example.** Check a definition that a person changed, before the automation uses it.

```csharp
bool ran = recon.ValidateDefinitionJson(definitionJson, out int errorCount, out string reportJson, out string message);
if (ran && errorCount == 0)
{
    recon.LoadDefinitionJson(definitionJson, out message);
}
```

**Limits**

- **`true` means only that the check ran, not that the definition is valid.** It is valid when the result is `true` and `errorCount` is 0. Test both: when the check could not run (no text, or more than 256,000 characters), the result is `false` and `errorCount` is 0 too.
- The report has at most 100 problems. `errorCount` counts all of them, and `truncated` in the report is then `true`.
- In the report, long names and unknown kinds (more than 128 characters) and long paths (more than 512) are shortened with `...`.
- A definition without a key has `errorCount` 0, but a run with it fails.
- A definition that is nested deeper than 64 levels has the one problem `DepthLimit`. Text that is not valid is `InvalidText`: see [Text that is not valid](Configuration.md#text-that-is-not-valid).

## ConfigureLimits

Sets how large the input and the results of a run may be.

**In:** maximumRowsPerSide, maximumInputCharactersPerSide, maximumResults, maximumDifferenceDetails

**Out:** nothing besides `message`

**Example.** The files have up to 120,000 rows, more than the default of 50,000.

```csharp
recon.ConfigureLimits(120000, 20000000, 240000, 200000, out string message);
```

**Limits**

- **A run over a limit fails whole.** Nothing is cut off, `exceptionCount` is -1, and there are no results.
- Each value is at least 1. The defaults are 50,000 rows, 8,000,000 characters, 100,000 results and 100,000 differences. The maximums are 250,000, 32,000,000, 500,000 and 500,000.
- Matched pairs count as results too, so set `maximumResults` to at least the number of rows of both sides together.
- Everything is in memory. For the time and the memory of large runs, see [Limits](Limits.md#measured-cost).
- These limits are in the definition JSON, so `LoadDefinitionJson` replaces them.
- It discards the results of the last run.

## ConfigureOutputLimit

Sets how long the text from `ExportResultsJson` and `GetResultJson` may be.

**In:** maximumOutputCharacters

**Out:** nothing besides `message`

**Example.** The report was refused because it is too long. Raise the limit and ask again, without a new run.

```csharp
recon.ConfigureOutputLimit(64000000, out string message);
recon.ExportResultsJson("invoices-2026-09-25", out string reportJson, out message);
```

**Limits**

- From 1 to 64,000,000 characters. The default is 16,000,000.
- **It keeps the results of the last run.** It is the only method that changes a setting and does this.
- It is not in the definition JSON. `ClearDefinition` puts back the default, and `LoadDefinitionJson` leaves it as it is.

## ConfigureTableLimits

Sets how large a DataTable may be for `ReconcileDataTables`.

**In:** maximumColumns, maximumCells (rows times columns), maximumValueCharacters (in one text value)

**Out:** nothing besides `message`

**Example.** A worksheet has long remarks of up to 20,000 characters.

```csharp
recon.ConfigureTableLimits(100, 2000000, 20000, out string message);
```

**Limits**

- **A run over a limit fails whole**, with `exceptionCount` -1 and no results.
- Each value is at least 1. The defaults are 100 columns, 2,000,000 cells and 4,096 characters. The maximums are 1,000, 10,000,000 and 1,000,000.
- The limits for rows and for all text together are from `ConfigureLimits`, and they apply to tables too.
- Columns that the definition does not use still count for the columns and the cells.
- It is not in the definition JSON. `ClearDefinition` puts back the defaults, and `LoadDefinitionJson` leaves it as it is.
- It discards the results of the last run.
