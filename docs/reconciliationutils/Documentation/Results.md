# Results

[Find a method](../../../CrossReference.md#reconciliationutils-results) · [Exact signatures](../README.md#results) · [All pages](README.md)

Read what the last run found: the counts, each exception with its differences, or one report with everything.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **Without results, all methods but `ClearResults` return `false`.** There are none before the first complete run, after a run that failed, after a [change to the definition](Configuration.md#which-calls-discard-results), and after `ClearResults`.
- **Values come back as they were sent.** Encode them before you put them in HTML, and do not let a spreadsheet run them as a formula: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).
- What each kind of result means: [Result kinds](ResultsAndCounts.md#result-kinds).

**On this page:** [GetSummary](#getsummary) · [GetSummaryJson](#getsummaryjson) · [ResetResultCursor](#resetresultcursor) · [TryReadNextException](#tryreadnextexception) · [TryReadNextDifference](#tryreadnextdifference) · [GetResultJson](#getresultjson) · [ExportResultsJson](#exportresultsjson) · [ClearResults](#clearresults)

## GetSummary

Gives the main counts of the last run.

**In:** nothing

**Out:** leftRowCount, rightRowCount, matchedPairCount, exceptionCount

**Example.** Stop when a file had no rows, before you trust the outcome.

```csharp
bool ok = recon.GetSummary(out int leftRowCount, out int rightRowCount, out int matchedPairCount, out int exceptionCount, out string message);
if (!ok || leftRowCount == 0 || rightRowCount == 0)
{
    // do not go on: ask a person to look at the input
}
```

**Limits**

- **`exceptionCount` is -1 when there are no results to count**, and the other three counts are then 0. Test the result of the method first.
- An `exceptionCount` of 0 does not prove that anything was compared: look at the two row counts too. See [Before you trust a zero](ResultsAndCounts.md#before-you-trust-a-zero).
- Without results it returns `false`.

## GetSummaryJson

Gives all 17 counts and flags of the last run as JSON.

**In:** nothing

**Out:** summaryJson, with the names in [Counts](ResultsAndCounts.md#counts)

**Example.** Put the counts in the log of the automation.

```csharp
if (recon.GetSummaryJson(out string summaryJson, out string message))
{
    // {"leftRowCount":3,"rightRowCount":3,"matchedPairCount":1, ... ,"allMatched":false,"bothInputsEmpty":false}
}
```

**Limits**

- **`allMatched` is also `true` when both inputs are empty.** Then `bothInputsEmpty` is `true` too: look at both.
- Without results it returns `false`, and `summaryJson` is null.

## ResetResultCursor

Starts again at the first exception.

**In:** nothing

**Out:** nothing besides `message`

**Example.** Go through the exceptions a second time, now to write them to a worksheet.

```csharp
recon.ResetResultCursor(out string message);
recon.TryReadNextException(out bool hasItem, out string resultId, out string kind, out string keyJson,
    out int leftRowIndex, out int rightRowIndex, out string reason, out int differenceCount, out message);
```

**Limits**

- After it, `TryReadNextDifference` gives nothing until you read an exception again.
- Without results it returns `false`.

## TryReadNextException

Gives the next result that is not a match.

**In:** nothing

**Out:** hasItem, `false` when there are no more; resultId, such as `r000002`; kind, such as `Different` or `OnlyLeft`; keyJson, the key as a JSON array; leftRowIndex and rightRowIndex, counted from 0; reason, a fixed code or null; differenceCount

**Example.** Send each exception to the queue for its kind.

```csharp
while (recon.TryReadNextException(out bool hasItem, out string resultId, out string kind, out string keyJson,
           out int leftRowIndex, out int rightRowIndex, out string reason, out int differenceCount, out string message) && hasItem)
{
    switch (kind)
    {
        case "OnlyLeft": /* not paid yet */ break;
        case "Different": /* a person must look */ break;
        default: /* OnlyRight, DuplicateKey, InvalidComparison, InvalidRecord */ break;
    }
}
```

**Limits**

- **`true` does not mean that there was an exception.** At the end the result is `true` and `hasItem` is `false`, and it stays so until `ResetResultCursor` or a new run.
- Without results it returns `false`, and a loop such as the one above then ends too. That is not the same as "no exceptions".
- Matched pairs are never given. They are only in the counts, `GetResultJson` and `ExportResultsJson`.
- A row index is -1 when that side has no row, or several. For a duplicate key, `GetResultJson` gives all rows. In a DataTable, rows that are marked as deleted are not counted.
- `keyJson` is null for an `InvalidRecord`. `reason` is null for `OnlyLeft` and `OnlyRight`. When several fields have a problem, `reason` is about one of them: read all with `TryReadNextDifference`.
- `resultId` is only for this run. To find a record again later, use its key.
- **`keyJson` has the key as it was sent** (trimmed when the definition says so). Encode it before you put it in HTML, and write it as text in a spreadsheet: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).

## TryReadNextDifference

Gives the next field that is different, or that could not be compared, of the exception that you read last.

**In:** nothing

**Out:** hasItem, `false` when there are no more; ruleName, your name for the comparison; reasonCode, such as `DecimalMismatch`; leftValueJson and rightValueJson, the values as JSON; explanation, a sentence for a person

**Example.** Collect what is different in one exception, for the person who must correct it.

```csharp
recon.TryReadNextException(out bool found, out string resultId, out string kind, out string keyJson,
    out int leftRowIndex, out int rightRowIndex, out string reason, out int differenceCount, out string message);

while (recon.TryReadNextDifference(out bool hasItem, out string ruleName, out string reasonCode,
           out string leftValueJson, out string rightValueJson, out string explanation, out message) && hasItem)
{
    // Amount, DecimalMismatch, 100.00, 90.00, "The values differ by -10 (right minus left), which is more than the tolerance 0."
}
```

**Limits**

- **`true` does not mean that there was a difference.** At the end the result is `true` and `hasItem` is `false`.
- Read an exception first. The next exception starts its own differences.
- An exception without field differences has nothing to read: a record on one side only, a row without a usable key, or a duplicate key. Its `differenceCount` is 0.
- A missing field is a null text. A null in the input is the text `null`, an empty text is `""`, and a zero is `0`.
- **The two values are as they were sent.** Encode them before you put them in HTML, and write them as text in a spreadsheet: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).
- `explanation` never has a text value of your data, but it can have the difference between two numbers or dates. Think of this before you put it in a log.
- Without results it returns `false`.

## GetResultJson

Gives everything about one result, with all rows of a duplicate key.

**In:** resultId, from `TryReadNextException`

**Out:** resultJson, as in [What GetResultJson returns](ResultsAndCounts.md#what-getresultjson-returns)

**Example.** Find all rows of a duplicate key.

```csharp
if (recon.GetResultJson("r000004", out string resultJson, out string message))
{
    // "members" has the side and the row number of each row
}
```

**Limits**

- An unknown `resultId` gives `false`. The results and the place of both cursors stay.
- **A text over the output limit is refused, not cut off.** The limit is 16,000,000 characters unless you change it with `ConfigureOutputLimit`. The results stay, so raise the limit and ask again. A result of more than 64,000,000 characters cannot be read in full, but `TryReadNextException` still gives its kind and key.
- **The text has your data, as it was sent.** Encode the values before you put them in HTML, and write them as text in a spreadsheet: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).
- Without results it returns `false`.

## ExportResultsJson

Gives one JSON report of the last run: the definition, the counts and every result.

**In:** runLabel, your name for the report, or empty

**Out:** reportJson, as in [Exporting a report](Export.md)

**Example.** Keep a report of the run with the date in its name.

```csharp
if (recon.ExportResultsJson("invoices-2026-09-25", out string reportJson, out string message))
{
    // save reportJson where only the right people can read it
}
```

**Limits**

- **The report has your data, as it was sent.** Decide where you keep it. Encode the values before you put them in HTML, and write them as text in a spreadsheet: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).
- **A report over the output limit is refused, not cut off.** The limit is 16,000,000 characters unless you change it with `ConfigureOutputLimit`. A run with 50,000 different records can pass it. The results stay, so raise the limit and ask again.
- The report has no date, time or machine name, so that the same run always gives the same text. Put the date in `runLabel`.
- `runLabel` has at most 256 characters. A label that is not valid text is refused.
- Without results it returns `false`.

## ClearResults

Removes the results of the last run from memory. The definition stays.

**In:** nothing

**Out:** nothing besides `message`

**Example.** The report is saved, so the data does not have to stay in memory.

```csharp
recon.ClearResults(out string message);
```

It also returns `true` when there are no results.
