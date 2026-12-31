# Configuration

A **definition** has **keys** (which fields identify a record), **comparisons** (which fields to compare once two records share a key) and
**limits**. It lives in the component instance; every successful change discards existing results
(`ConfigureOutputLimit` is the exception: see [Which calls discard results](#which-calls-discard-results)).

Build it with methods, or load it as JSON. Each method has an example and its limits on [Definition](Definition.md).

## With methods

| Methods | Use |
|---|---|
| [`AddKeyMappingSimple`, `AddKeyMapping`](Definition.md#addkeymappingsimple-addkeymapping) | A key part, matched exactly or with trimming and/or case-insensitive matching. |
| [`AddTextComparisonSimple`, `AddTextComparison`](Definition.md#addtextcomparisonsimple-addtextcomparison) | Text, exact or with trim and case choices. |
| [`AddDecimalComparisonSimple`, `AddDecimalComparison`](Definition.md#adddecimalcomparisonsimple-adddecimalcomparison) | Decimals, exact or within an absolute tolerance such as `"0.01"`. |
| [`AddBooleanComparisonSimple`, `AddBooleanComparison`](Definition.md#addbooleancomparisonsimple-addbooleancomparison) | JSON `true`/`false` on both sides. |
| [`AddMoneyComparisonSimple`, `AddMoneyComparison`](Definition.md#addmoneycomparisonsimple-addmoneycomparison) | An amount gated on a currency per side, exact or within a tolerance. |
| [`AddCalendarDateComparisonSimple`, `AddCalendarDateComparison`](Definition.md#addcalendardatecomparisonsimple-addcalendardatecomparison) | Text dates in an explicit format per side, compared by day, exact or with a tolerance in days. |
| [`AddInstantComparisonSimple`, `AddInstantComparison`](Definition.md#addinstantcomparisonsimple-addinstantcomparison) | ISO instants with an explicit offset or `Z`, compared as UTC instants, exact or with a tolerance in seconds. |
| [`ConfigureLimits`](Definition.md#configurelimits) | The limits of a run; see [Limits](Limits.md). |
| [`ConfigureTableLimits`](Definition.md#configuretablelimits) | The extra limits for DataTables; see [DataTables](DataTables.md). |
| [`ConfigureOutputLimit`](Definition.md#configureoutputlimit) | The size limit of the exported report and of the text of one result; see [Export](Export.md). |
| [`ClearDefinition`](Definition.md#cleardefinition) | Back to the defaults; also clears results. |

**Simple** methods use the safe defaults: no trimming, case-sensitive, tolerance `0`, and a value required on both sides. The other method of a
pair has the choices, also the null policy. A tolerance of a decimal or an amount is non-negative decimal *text* such as `0` or `0.01`.

Add at least one key before running. A key may have several parts (add several key mappings); parts are
matched as an ordered tuple, so `("a","bc")` never collides with `("ab","c")`. Names must be unique across keys
and comparisons, ignoring case. `nullPolicy` is a drop-down: `RequireValue` or `AllowBothNull`.

A definition with keys and no comparisons is legal: it reports presence only (matched, only-left, only-right,
duplicates, invalid rows).

## With JSON

```json
{
  "schemaVersion": 1,
  "keys": [
    { "name": "Company", "leftPointer": "/company", "rightPointer": "/entity", "trim": true, "ignoreCase": true },
    { "name": "Invoice", "leftPointer": "/invoiceNumber", "rightPointer": "/invoiceId" }
  ],
  "comparisons": [
    { "name": "Amount", "kind": "Decimal", "leftPointer": "/amount", "rightPointer": "/paidAmount", "absoluteTolerance": "0.01" },
    { "name": "Status", "kind": "Text", "leftPointer": "/status", "rightPointer": "/status", "trim": true, "ignoreCase": true }
  ],
  "limits": { "maximumRowsPerSide": 50000, "maximumInputCharactersPerSide": 8000000, "maximumResults": 100000, "maximumDifferenceDetails": 100000 }
}
```

- `LoadDefinitionJson` replaces the whole definition (including limits; omitted options take their defaults). Any
  problem rejects it whole and the previous definition stays.
- `ValidateDefinitionJson` reports every problem (path, code, message; up to 100) without changing anything, so a
  definition kept in a Robot Studio asset or file can be checked before use. `errorCount` 0 means valid.
- `GetDefinitionJson` returns the canonical form with every option spelled out. A definition built with methods
  and the same one loaded from JSON produce identical text, so it can be saved and reloaded.
- **Size:** a definition may be at most 256,000 characters **as `GetDefinitionJson` writes it** (the canonical form spells every option out, so it is a little longer
  than compact input). This is checked whenever a definition changes, by the `Add...` methods and by `LoadDefinitionJson`/`ValidateDefinitionJson`, so anything
  the component accepts can always be saved and loaded again. A change that would exceed it is refused with `DefinitionTooLarge` and changes nothing; use shorter names
  and pointers or fewer rules. Non-ASCII text is written as it is (not as `\uXXXX` escapes), so a pointer in Chinese costs one character per character; ASCII is escaped as it always was (`<`, `>`, `&` and `'` stay `\uXXXX`), so the text is safe to embed in HTML or script. This is true for the definition only, **not for the results**, which hold `<`, `>` and `&` as they are: see [Values from someone else](ResultsAndCounts.md#values-from-someone-else).
- Unknown or repeated properties, wrong types and numeric enum values are errors.
- **Depth:** a definition is read with the same depth bound as input (64 levels; a real one is 3 deep), reported as `DepthLimit`.

In JSON the kinds are `Text`, `Decimal`, `Boolean`, `Money`, `CalendarDate` and `Instant`. Only the options that belong to a kind are allowed (anything else is
an error): `Boolean` has none beyond the common ones; `Money` requires `leftCurrencyPointer` and `rightCurrencyPointer` and takes
`absoluteTolerance` like `Decimal`:

```json
{ "name": "Total", "kind": "Money", "leftPointer": "/total", "rightPointer": "/paidAmount",
  "leftCurrencyPointer": "/currency", "rightCurrencyPointer": "/currencyCode", "absoluteTolerance": "0.01" }
```

`CalendarDate` takes `leftFormat` and `rightFormat` (default `yyyy-MM-dd`) and `toleranceDays` (default 0); `Instant` takes `toleranceSeconds`
(default 0). Formats and tolerances are checked when the definition is validated; see [ComparisonRules](ComparisonRules.md).

```json
{ "name": "Due", "kind": "CalendarDate", "leftPointer": "/due", "rightPointer": "/dueDate",
  "leftFormat": "dd/MM/yyyy", "rightFormat": "yyyy-MM-dd", "toleranceDays": 2 }
```

A definition using `Boolean`, `Money`, `CalendarDate` or `Instant` cannot be loaded by a component release that predates them (it reports an unknown kind).

In definition findings, `ValidateDefinitionJson` and `LoadDefinitionJson` replace the middle of names and unknown kinds
longer than 128 characters with `...`. They also shorten paths longer than 512 characters. The report sets `truncated`
only when it omits findings beyond the first 100. The error count includes every finding.

## Which calls discard results

Results belong to the definition that produced them, so a call that changes what a run would do discards them (and the cursors), and the readers then
fail until the next run. A call that is refused changes nothing and discards nothing.

- **Discards results:** `ClearDefinition`, `AddKeyMappingSimple`, `AddKeyMapping`, `AddTextComparisonSimple`, `AddTextComparison`, `AddDecimalComparisonSimple`, `AddDecimalComparison`, `AddBooleanComparisonSimple`, `AddBooleanComparison`, `AddMoneyComparisonSimple`, `AddMoneyComparison`, `AddCalendarDateComparisonSimple`, `AddCalendarDateComparison`, `AddInstantComparisonSimple`, `AddInstantComparison`, `LoadDefinitionJson`, `ConfigureLimits`, `ConfigureTableLimits`
- **Keeps results:** `ConfigureOutputLimit`, `ValidateDefinitionJson`, `GetDefinitionJson`, `ExportResultsJson`, `GetSummary`, `GetSummaryJson`, `ResetResultCursor`, `TryReadNextException`, `TryReadNextDifference`, `GetResultJson`

`ConfigureOutputLimit` keeps results because the output limit bounds only the texts of `ExportResultsJson` and `GetResultJson`: after a text is refused for size, raise the
limit and ask for it again without re-running. `ClearResults` discards results on purpose, and a failed or successful `ReconcileJson`/`ReconcileDataTables` replaces them. The output
limit and the table limits are instance settings, not part of the definition JSON: `ClearDefinition` restores both to their defaults, `LoadDefinitionJson` leaves both alone.

## Pointers

A pointer selects one field: a leading `/` then property names: `/company`, `/customer/id`. Use `~1` for `/` and
`~0` for `~` inside a name. Lookup is case-sensitive; a dot has no special meaning; arrays cannot be walked into.
Left and right pointers are independent, so differently named fields are fine. For a DataTable, a pointer is one column name (`/Amount`).

## Keys

With `ignoreCase`, characters are compared one by one without using the machine's culture. Some variants of a letter match,
including `µ` (micro sign) and `μ` (Greek mu), or `σ` and `ς` (sigma and final sigma). No character outside ASCII matches
an ASCII character. Leave `ignoreCase` off if these differences matter.

A key value is a JSON string or a JSON integer (used as its exact text: `123` and `"123"` are the same key; `7` and
`"007"` are not). A fraction, exponent, Boolean, object, array, missing, null or empty key makes that row an
**InvalidRecord**. Trimming removes Unicode white space; case-insensitive matching is ordinal (culture-independent).
Keys with several parts are matched as ordered tuples, never joined into one string.

## Text that is not valid

Text must be valid Unicode. An unpaired surrogate (a lone half of an emoji-style pair, as a raw character or as a JSON escape like `\uD800`) is refused, so a bad
string is never silently turned into a different one:

| Where it is | What happens |
|---|---|
| A name or pointer that you give to a method | The method returns `False` with `InvalidName` or `InvalidPointer`. |
| A date format that you give to a method | The method returns `False` with `InvalidFormat`. |
| A definition JSON document | An `InvalidText` finding. For an escape it has the path of the value, or of the object that holds the bad property name; for a raw character the path is `$`, the whole document. |
| Input JSON, as a raw character, or as an escape in a property name | The document is rejected, and the run fails. |
| Input JSON, as an escape in a value | Only that value is unsupported data: as a key it makes the row an **InvalidRecord**, and in a comparison it is `InvalidType` (as a currency, `InvalidCurrency`). |
| A text cell of a DataTable | Only that value is unsupported data, as above. |
| The label of a report | `ExportResultsJson` returns `False`. |
