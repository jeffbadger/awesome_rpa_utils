# Run

[Find a method](../../../CrossReference.md#reconciliationutils-run) · [Exact signatures](../README.md#run) · [All pages](README.md)

Compare two datasets with the current [definition](Definition.md): two JSON texts or two DataTables.

> **An `exceptionCount` of 0 does not prove that anything was compared.** It is also 0 when both inputs are empty, and a definition without comparisons matches
> on the key alone. When the run failed, `exceptionCount` is **-1**. Before a robot releases a payment or closes a case, do the checks in
> [Before you trust a zero](ResultsAndCounts.md#before-you-trust-a-zero).

**For both methods**

- `true` means that the run is complete, also when records do not match. `false` means that it failed, and `message` says why.
- **Test the result first, and then `exceptionCount`.** A test of only `exceptionCount > 0` misses a failed run, because -1 is not more than 0.
- What happens in a run, step by step: [How a run works](ResultsAndCounts.md#how-a-run-works).
- To read what was found, go to [Results](Results.md).

**On this page:** [ReconcileJson](#reconcilejson) · [ReconcileDataTables](#reconciledatatables)

## ReconcileJson

Compares two JSON arrays of objects, and counts the exceptions.

**In:** leftJson, rightJson, each one an array such as `[{"invoice":"INV-1","amount":10}]`

**Out:** exceptionCount: how many results are not a match, or -1 when the run failed

**Example.** Release the payments only when the run is complete, there were rows on both sides, and nothing is different.

```csharp
if (!recon.ReconcileJson(erpJson, bankJson, out int exceptionCount, out string message))
{
    return;                       // the run failed: exceptionCount is -1, and message says why
}
recon.GetSummary(out int leftRows, out int rightRows, out int matchedPairs, out _, out message);
bool everythingMatched = leftRows > 0 && rightRows > 0 && exceptionCount == 0;
```

**Limits**

- **When the run failed, `exceptionCount` is -1 and there are no results**, also not those of the run before. Test the result of the method first.
- **0 does not prove that anything was compared.** Two empty arrays give 0. A definition without comparisons matches on the key alone, and a field without a comparison is never looked at. See [Before you trust a zero](ResultsAndCounts.md#before-you-trust-a-zero).
- The definition must have at least one key.
- Each input must be a JSON array. A null, empty or blank text fails: use `[]` for no rows. A repeated property name anywhere, a comment or a trailing comma makes the run fail.
- A row that is not an object, or that has no usable key, does not stop the run. It becomes an `InvalidRecord`.
- An input has at most 50,000 rows and 8,000,000 characters unless you change this with `ConfigureLimits`, 64 levels, and 256 characters in one number. **A run over a limit fails whole**, also for the number of results and differences. Nothing is cut off.
- Text that is not valid makes the run fail, or only one value unusable: see [Text that is not valid](Configuration.md#text-that-is-not-valid).
- `message` names the side, and a position or a limit. It never has your data.
- While a run works, every other call on the same component waits, `Dispose` too. For a file from outside, keep the limits near what you expect: see [The worst cases](Limits.md#the-worst-cases).

## ReconcileDataTables

Compares two DataTables, for example from Excel, CSV or a database, and counts the exceptions.

**In:** leftTable, rightTable

**Out:** exceptionCount: how many results are not a match, or -1 when the run failed

**Example.** Compare the rows of two worksheets that are already in DataTables.

```csharp
recon.ClearDefinition(out string message);
recon.AddKeyMappingSimple("Invoice", "/Invoice", "/InvoiceId", out message);
recon.AddDecimalComparisonSimple("Amount", "/Amount", "/Paid", out message);

if (recon.ReconcileDataTables(erpTable, bankTable, out int exceptionCount, out message))
{
    recon.GetSummary(out int leftRows, out int rightRows, out int matchedPairs, out _, out message);
    // leftRows and rightRows must be what you expect before you trust an exceptionCount of 0
}
```

**Limits**

- **When the run failed, `exceptionCount` is -1 and there are no results**, also not those of the run before. Test the result of the method first.
- **0 does not prove that anything was compared.** Two tables without rows give 0. A definition without comparisons matches on the key alone, and a column without a comparison is never looked at. See [Before you trust a zero](ResultsAndCounts.md#before-you-trust-a-zero).
- The definition must have at least one key.
- A pointer names one column, such as `/Amount`, with the same casing. For a column `Ref/No`, write `/Ref~1No`. A deeper pointer such as `/a/b` makes the run fail.
- **A column that is not there does not make the run fail.** For a key, every row of that table becomes an `InvalidRecord`. For a comparison, every pair becomes an `InvalidComparison` with `MissingField`.
- A `DateTime`, `Guid` or other special cell cannot be compared: put dates in a text column. A `double` or `float` column can lose digits, so two different numbers can become equal: use `decimal` or text for amounts and long numbers. See [How values are read](DataTables.md#how-values-are-read).
- **Do not change a table while the run reads it.** The run can then fail, or report a value that was never in a cell. The component itself never changes a table.
- The limits are those of `ConfigureLimits` and `ConfigureTableLimits`. **A run over a limit fails whole.** Nothing is cut off.
- Rows that are marked as deleted are skipped.
- `message` names the side, and the column, the row or a limit. It never has your data.
- While a run works, every other call on the same component waits, `Dispose` too.
