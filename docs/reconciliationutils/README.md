# ReconciliationAutomation

A Pega Robot Studio component (`ReconciliationUtils`) that reconciles two datasets by business key and explains every disagreement. Give it two
JSON arrays or two `DataTable`s (for example two Excel worksheets, or an ERP export and a bank statement), tell it which fields identify a record and
which fields to compare, and it reports which records match, differ, exist on one side only, are ambiguous, or could not be compared. Exceptions come out
through scalar ports, so an automation can route each one to review or correction, and the whole run can be exported as one deterministic report.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `ReconciliationAutomation`
- Assembly: `ReconciliationAutomation`
- Everything is in memory: nothing is written to disk and nothing leaves the machine. Messages never contain your data.

## What it does

- **Input:** two JSON arrays of objects (`ReconcileJson`) or two DataTables (`ReconcileDataTables`).
- **Keys:** one or several fields, matched as structured tuples (never joined into one string), with optional trimming and case-insensitive matching.
- **Rules:** text, exact decimals with a tolerance, Booleans, currency-gated money, calendar dates and time instants. Every rule is exact and independent of the machine's
  culture and time zone.
- **Results:** matched pairs, differences, records on one side only, duplicate keys, unusable rows and unusable comparisons, each with a stable reason code; counts that
  always add up; two scalar cursors (exceptions, then the field differences of each) and full detail per result.
- **Report:** `ExportResultsJson` returns the definition, the summary and every result as one deterministic JSON text.
- **Limits:** rows, characters, results, differences, DataTable columns and cells, and the size of the report and of one result text are all bounded, and a run over a limit fails whole instead of truncating.
- **Never throws:** every method returns `bool` plus a message.

## Quick look

```csharp
// erpJson and bankJson: the two datasets as JSON text, for example String variables holding arrays of objects.
var recon = new ReconciliationUtils();
recon.AddKeyMappingSimple("Invoice", "/invoice", "/invoiceId", out string message);
recon.AddDecimalComparisonSimple("Amount", "/amount", "/paid", out message);

if (recon.ReconcileJson(erpJson, bankJson, out int exceptionCount, out message))
{
    while (recon.TryReadNextException(out bool hasItem, out string id, out string kind, out string keyJson,
               out int leftRow, out int rightRow, out string reason, out int differenceCount, out message) && hasItem)
    {
        // kind: Different, OnlyLeft, OnlyRight, DuplicateKey, InvalidComparison or InvalidRecord
    }
}
```

**Before a robot acts on `exceptionCount = 0`** (releases a payment, closes a case), it must check that the return value is `True` and that there was something to
compare: see [Before you trust a zero](Documentation/ResultsAndCounts.md#before-you-trust-a-zero).

## Documentation

The [Documentation](Documentation/README.md) folder has the [QuickStart](Documentation/QuickStart.md), an example and the limits of each method, and these pages:

- [Configuration](Documentation/Configuration.md): keys, pointers and comparisons, and a definition as JSON.
- [ComparisonRules](Documentation/ComparisonRules.md): how each comparison decides equal, different or invalid.
- [ResultsAndCounts](Documentation/ResultsAndCounts.md): how a run works, what its results and counts mean, and how to read them.
- [DataTables](Documentation/DataTables.md) and [ExcelWorksheets](Documentation/ExcelWorksheets.md): how tables and worksheets are read.
- [Export](Documentation/Export.md) and [QueueHandoff](Documentation/QueueHandoff.md): a report of the run, and work items from the exceptions.
- [Limits](Documentation/Limits.md): every limit in numbers, and measured cost.

## Types

`ComparisonNullPolicy` is a drop-down: `RequireValue` (the default: a null on either
side is invalid) or `AllowBothNull` (two nulls are equal).

## Methods

All 31 methods and their signatures. On any failure a method sets every output to its failure value (null
strings, 0 counts, `False` flags, -1 row indices) and returns a message naming the
operation; success has no message. The one count that is not 0 is `exceptionCount`: it is **-1** on a failure, because 0 would read as "everything matched".

### Definition

Examples and limits: [Definition](Documentation/Definition.md)

| Method | Signature | Description |
|---|---|---|
| `ClearDefinition` | `bool ClearDefinition(out string message)` | Restores the default definition (no keys, no comparisons, default limits) and clears any results. |
| `AddKeyMappingSimple` | `bool AddKeyMappingSimple(string name, string leftPointer, string rightPointer, out string message)` | Adds a business-key part matched exactly (no trimming, case-sensitive). The pointers are restricted JSON Pointers such as /invoiceNumber. |
| `AddKeyMapping` | `bool AddKeyMapping(string name, string leftPointer, string rightPointer, bool trim, bool ignoreCase, out string message)` | Adds a business-key part with a choice of trimming and case-insensitive matching. The pointers are restricted JSON Pointers such as /invoiceNumber. |
| `AddTextComparisonSimple` | `bool AddTextComparisonSimple(string name, string leftPointer, string rightPointer, out string message)` | Adds an exact text comparison (no trimming, case-sensitive, a value is required on both sides). |
| `AddTextComparison` | `bool AddTextComparison(string name, string leftPointer, string rightPointer, bool trim, bool ignoreCase, ComparisonNullPolicy nullPolicy, out string message)` | Adds a text comparison with a choice of trimming, case-insensitive comparison and null policy. |
| `AddDecimalComparisonSimple` | `bool AddDecimalComparisonSimple(string name, string leftPointer, string rightPointer, out string message)` | Adds an exact decimal comparison (tolerance 0, a value is required on both sides). |
| `AddDecimalComparison` | `bool AddDecimalComparison(string name, string leftPointer, string rightPointer, string absoluteTolerance, ComparisonNullPolicy nullPolicy, out string message)` | Adds a decimal comparison with an absolute tolerance given as invariant decimal text (for example 0.01) and a null policy. |
| `AddBooleanComparisonSimple` | `bool AddBooleanComparisonSimple(string name, string leftPointer, string rightPointer, out string message)` | Adds a Boolean comparison: both sides must be JSON true or false (not yes, 0 or 1), and a value is required on both sides. |
| `AddBooleanComparison` | `bool AddBooleanComparison(string name, string leftPointer, string rightPointer, ComparisonNullPolicy nullPolicy, out string message)` | Adds a Boolean comparison (JSON true or false only) with a choice of null policy. |
| `AddMoneyComparisonSimple` | `bool AddMoneyComparisonSimple(string name, string leftPointer, string rightPointer, string leftCurrencyPointer, string rightCurrencyPointer, out string message)` | Adds an exact money comparison (tolerance 0, a value is required on both sides). Each side needs a three-letter currency; different currencies never compare amounts. |
| `AddMoneyComparison` | `bool AddMoneyComparison(string name, string leftPointer, string rightPointer, string leftCurrencyPointer, string rightCurrencyPointer, string absoluteTolerance, ComparisonNullPolicy nullPolicy, out string message)` | Adds a money comparison with an absolute tolerance (invariant decimal text) and a null policy. Each side needs a three-letter currency; different currencies are a CurrencyMismatch and the amounts are not compared. |
| `AddCalendarDateComparisonSimple` | `bool AddCalendarDateComparisonSimple(string name, string leftPointer, string rightPointer, string leftFormat, string rightFormat, out string message)` | Adds an exact calendar-date comparison: text values read with an explicit format per side (built from yyyy, MM, dd and separators, for example yyyy-MM-dd), compared by day with tolerance 0. A value is required on both sides. |
| `AddCalendarDateComparison` | `bool AddCalendarDateComparison(string name, string leftPointer, string rightPointer, string leftFormat, string rightFormat, int toleranceDays, ComparisonNullPolicy nullPolicy, out string message)` | Adds a calendar-date comparison with a tolerance in whole calendar days and a null policy. Dates are text read with an explicit format per side (yyyy, MM, dd and separators only); no time zone or culture is involved. |
| `AddInstantComparisonSimple` | `bool AddInstantComparisonSimple(string name, string leftPointer, string rightPointer, out string message)` | Adds an exact instant comparison: ISO text with an explicit offset or Z (for example 2026-09-26T14:30:00Z or 2026-09-26T10:30:00-04:00), compared as UTC instants with tolerance 0. A value is required on both sides. |
| `AddInstantComparison` | `bool AddInstantComparison(string name, string leftPointer, string rightPointer, int toleranceSeconds, ComparisonNullPolicy nullPolicy, out string message)` | Adds an instant comparison with a tolerance in whole seconds and a null policy. Values are ISO text with an explicit offset or Z and are compared as UTC instants; a value with no offset is invalid. |
| `LoadDefinitionJson` | `bool LoadDefinitionJson(string definitionJson, out string message)` | Replaces the whole definition from JSON. An invalid definition is rejected whole and the previous one stays in force. |
| `GetDefinitionJson` | `bool GetDefinitionJson(out string definitionJson, out string message)` | Returns the current definition, including limits, as canonical JSON. |
| `ValidateDefinitionJson` | `bool ValidateDefinitionJson(string definitionJson, out int errorCount, out string reportJson, out string message)` | Validates a JSON definition without loading it. Returns True when validation ran; errorCount is 0 for a valid definition and reportJson lists the findings. |
| `ConfigureLimits` | `bool ConfigureLimits(int maximumRowsPerSide, int maximumInputCharactersPerSide, int maximumResults, int maximumDifferenceDetails, out string message)` | Sets the resource limits: rows per side, input characters per side, result records and difference details. A run that exceeds a limit fails whole. |
| `ConfigureOutputLimit` | `bool ConfigureOutputLimit(int maximumOutputCharacters, out string message)` | Sets the most characters ExportResultsJson and GetResultJson may produce (default 16,000,000; maximum 64,000,000). Changing it does not discard results, so a text refused for size can be requested again after raising the limit. |
| `ConfigureTableLimits` | `bool ConfigureTableLimits(int maximumColumns, int maximumCells, int maximumValueCharacters, out string message)` | Sets the DataTable limits used by ReconcileDataTables: columns per table, cells (rows x columns) per table and characters in one text value. Defaults 100, 2,000,000 and 4,096. |

### Run

Examples and limits: [Run](Documentation/Run.md)

| Method | Signature | Description |
|---|---|---|
| `ReconcileJson` | `bool ReconcileJson(string leftJson, string rightJson, out int exceptionCount, out string message)` | Reconciles two JSON arrays of objects. True means the run completed, even with mismatches. Check that first: exceptionCount is -1 when the run failed. 0 means that no exception was found, which is also so when both inputs are empty, and a definition with no comparisons matches on the key alone. |
| `ReconcileDataTables` | `bool ReconcileDataTables(DataTable leftTable, DataTable rightTable, out int exceptionCount, out string message)` | Reconciles two DataTables (for example loaded from Excel, CSV or a database). A pointer names one column, such as /Amount. True means the run completed, even with mismatches. Check that first: exceptionCount is -1 when the run failed. 0 means that no exception was found, which is also so when both inputs are empty, and a definition with no comparisons matches on the key alone. The tables are read, never modified. |

### Results

Examples and limits: [Results](Documentation/Results.md)

| Method | Signature | Description |
|---|---|---|
| `GetSummary` | `bool GetSummary(out int leftRowCount, out int rightRowCount, out int matchedPairCount, out int exceptionCount, out string message)` | Returns the headline counts of the last completed run. exceptionCount is -1 when there are no results to count. |
| `GetSummaryJson` | `bool GetSummaryJson(out string summaryJson, out string message)` | Returns every count of the last completed run as JSON. |
| `ResetResultCursor` | `bool ResetResultCursor(out string message)` | Restarts exception and difference reading from the first exception. |
| `TryReadNextException` | `bool TryReadNextException(out bool hasItem, out string resultId, out string kind, out string keyJson, out int leftRowIndex, out int rightRowIndex, out string reason, out int differenceCount, out string message)` | Reads the next exception of the last run. hasItem is False when there are no more. kind is a stable code such as Different or OnlyLeft; a row index is -1 when absent or ambiguous. |
| `TryReadNextDifference` | `bool TryReadNextDifference(out bool hasItem, out string ruleName, out string reasonCode, out string leftValueJson, out string rightValueJson, out string explanation, out string message)` | Reads the next field difference of the exception most recently read. hasItem is False when there are no more. A missing value is null; a JSON null is the text null. |
| `GetResultJson` | `bool GetResultJson(string resultId, out string resultJson, out string message)` | Returns the full detail of one result, including every member of a duplicate-key group. Fails, leaving the results intact, if the text would exceed the output limit (ConfigureOutputLimit). |
| `ExportResultsJson` | `bool ExportResultsJson(string runLabel, out string reportJson, out string message)` | Exports the last completed run as one deterministic JSON report: schema version, your run label, the effective definition, the summary and every result. The same inputs, definition and label always give the same text. Fails, leaving the results intact, if the report would exceed the output limit (ConfigureOutputLimit). The report contains your data; handle it accordingly. |
| `ClearResults` | `bool ClearResults(out string message)` | Discards the last run's results. Succeeds even when there are none. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **`exceptionCount` is -1 when a run failed, and 0 does not prove that anything was compared.** Check first that the method returned `True`. 0 also comes from two
  empty inputs, and a definition with no comparisons matches on the key alone: see [Before you trust a zero](Documentation/ResultsAndCounts.md#before-you-trust-a-zero).
- **Values come back as they were sent.** Encode them before you put them in HTML, and do not let a spreadsheet run them as a formula:
  see [Values from someone else](Documentation/ResultsAndCounts.md#values-from-someone-else).
- **Messages never contain source values**; the values come only through the value outputs, `GetResultJson` and `ExportResultsJson`. The `explanation` of a
  difference never quotes a text value, but it can hold the difference between two numbers or dates.
- **A failed run leaves no results, and changing the setup discards them.** A run replaces the previous results atomically. Before a completed run (or after a
  failed run, a setup change or `ClearResults`) every reader returns `False` with a "no results" message. `ConfigureOutputLimit` is the one setup method that keeps the
  results: see [Which calls discard results](Documentation/Configuration.md#which-calls-discard-results).
- **Nothing is cut off.** A run over a limit fails whole. `GetResultJson` and `ExportResultsJson` refuse a text over the output limit
  (`ConfigureOutputLimit`); the results stay readable.
- **Simple methods use the safe defaults:** no trimming, case-sensitive, tolerance `0`, and a value required on both sides.
- **Missing, null, empty text and zero are never treated as the same thing.** A missing field is always invalid, even on both sides.
- **Use one instance per automation flow.** While a run works, every other call on the same component waits, `Dispose` too.
- **Methods with their own limits.** Read them before you use the method:
  - Definition: [`ClearDefinition`](Documentation/Definition.md#cleardefinition), [`AddKeyMappingSimple`](Documentation/Definition.md#addkeymappingsimple-addkeymapping), [`AddKeyMapping`](Documentation/Definition.md#addkeymappingsimple-addkeymapping), [`AddTextComparisonSimple`](Documentation/Definition.md#addtextcomparisonsimple-addtextcomparison), [`AddTextComparison`](Documentation/Definition.md#addtextcomparisonsimple-addtextcomparison), [`AddDecimalComparisonSimple`](Documentation/Definition.md#adddecimalcomparisonsimple-adddecimalcomparison), [`AddDecimalComparison`](Documentation/Definition.md#adddecimalcomparisonsimple-adddecimalcomparison), [`AddBooleanComparisonSimple`](Documentation/Definition.md#addbooleancomparisonsimple-addbooleancomparison), [`AddBooleanComparison`](Documentation/Definition.md#addbooleancomparisonsimple-addbooleancomparison), [`AddMoneyComparisonSimple`](Documentation/Definition.md#addmoneycomparisonsimple-addmoneycomparison), [`AddMoneyComparison`](Documentation/Definition.md#addmoneycomparisonsimple-addmoneycomparison), [`AddCalendarDateComparisonSimple`](Documentation/Definition.md#addcalendardatecomparisonsimple-addcalendardatecomparison), [`AddCalendarDateComparison`](Documentation/Definition.md#addcalendardatecomparisonsimple-addcalendardatecomparison), [`AddInstantComparisonSimple`](Documentation/Definition.md#addinstantcomparisonsimple-addinstantcomparison), [`AddInstantComparison`](Documentation/Definition.md#addinstantcomparisonsimple-addinstantcomparison), [`LoadDefinitionJson`](Documentation/Definition.md#loaddefinitionjson), [`GetDefinitionJson`](Documentation/Definition.md#getdefinitionjson), [`ValidateDefinitionJson`](Documentation/Definition.md#validatedefinitionjson), [`ConfigureLimits`](Documentation/Definition.md#configurelimits), [`ConfigureOutputLimit`](Documentation/Definition.md#configureoutputlimit), [`ConfigureTableLimits`](Documentation/Definition.md#configuretablelimits)
  - Run: [`ReconcileJson`](Documentation/Run.md#reconcilejson), [`ReconcileDataTables`](Documentation/Run.md#reconciledatatables)
  - Results: [`GetSummary`](Documentation/Results.md#getsummary), [`GetSummaryJson`](Documentation/Results.md#getsummaryjson), [`ResetResultCursor`](Documentation/Results.md#resetresultcursor), [`TryReadNextException`](Documentation/Results.md#tryreadnextexception), [`TryReadNextDifference`](Documentation/Results.md#tryreadnextdifference), [`GetResultJson`](Documentation/Results.md#getresultjson), [`ExportResultsJson`](Documentation/Results.md#exportresultsjson)
