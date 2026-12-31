# Results and counts

What a run does, what its results and counts mean, and how to read them. Each method has an example and its limits on [Run](Run.md) and
[Results](Results.md).

## How a run works

`ReconcileJson` parses both datasets, and `ReconcileDataTables` reads two DataTables instead (see [DataTables](DataTables.md)). Then rows are matched by key:

- Rows are grouped by their normalized key (structured, so `["a","bc"]` never collides with `["ab","c"]`). Matching is indexed, so cost grows with
  the row count, not rows x rows.
- One key on both sides, one row each: the pair is compared with every [rule](ComparisonRules.md). All other rows get one of the kinds in the next section.
- The run counts are checked against the [accounting equations](#counts) before results are published; a failed check fails the run.
- A run replaces the previous results atomically. A failed run leaves none, and changing the setup discards them
  ([Which calls discard results](Configuration.md#which-calls-discard-results)).
- `maximumResults` and `maximumDifferenceDetails` are enforced while building, so an oversized run fails instead of truncating.

## Result kinds

Each input row lands in exactly one result. Results come in left-row order, then the remaining right rows, with IDs
`r000001`, `r000002`, ... (an ID is a reference within one run, not a permanent identity).

| Kind | Meaning | Exception? |
|---|---|---|
| `Matched` | One row each side under the same key; every comparison equal. | No |
| `Different` | A pair with at least one unequal comparison and none invalid. | Yes |
| `InvalidComparison` | A pair with at least one comparison that could not be made. This outranks `Different`. | Yes |
| `OnlyLeft` / `OnlyRight` | A valid key present on one side only. | Yes |
| `DuplicateKey` | More than one row on either side for the same key: one result listing every member. Nothing is guessed or zipped, and a unique row on the other side belongs to the group. | Yes |
| `InvalidRecord` | A row that is not an object, or whose key is missing, null, empty or of a wrong type. | Yes |

## Counts

`GetSummary` returns the headline counts. `GetSummaryJson` returns all of them:

`leftRowCount`, `rightRowCount`, `matchedPairCount`, `differentPairCount`, `invalidPairCount`, `onlyLeftCount`,
`onlyRightCount`, `invalidLeftRowCount`, `invalidRightRowCount`, `ambiguousKeyCount`, `ambiguousLeftRowCount`,
`ambiguousRightRowCount`, `resultCount`, `exceptionCount`, `differenceCount`, `allMatched`, `bothInputsEmpty`.

The run checks these equations before it publishes anything (a failure fails the run):

- left rows = matched + different + invalid pairs + onlyLeft + invalid left rows + ambiguous left rows
- right rows = the same pairs + onlyRight + invalid right rows + ambiguous right rows
- results = pairs + onlyLeft + onlyRight + invalid rows + ambiguous keys
- exceptions = results - matched pairs

`allMatched` is true when there are no exceptions. Two empty inputs also give `allMatched` true: see the next section.

## Before you trust a zero

`exceptionCount = 0` means "no exception was found". It does not say that anything was compared. Before a robot releases a payment or closes a case, let it
check these in this order:

1. **The return value is `True`.** When a run fails (a broken or too large file, a limit, no keys), `exceptionCount` is `-1` and there are no results. So test
   the return value first, and do not test only `exceptionCount > 0`: that is also false for `-1`.
2. **There was something to compare.** `bothInputsEmpty` in `GetSummaryJson` is false, and `leftRowCount` and `rightRowCount` from `GetSummary` are what you
   expect. Two empty inputs (`[]`, or tables without rows) complete with `exceptionCount` 0.
3. **The definition compares what matters.** A pair matches when each comparison agrees, so a definition with keys and no comparisons matches on the key alone:
   an amount of 1 against 999 is then `Matched`. A field without a comparison is never looked at.
4. **Only then: `exceptionCount` is 0.**

```text
if ReconcileJson(...) is False             -> stop, log message
GetSummary(...)                            -> leftRowCount, rightRowCount, matchedPairCount
if a row count is 0 or not as expected     -> stop, ask a person
if exceptionCount = 0                      -> everything that was compared matched
```

## The two cursors

```text
ReconcileJson(...)                         -> exceptionCount
GetSummary / GetSummaryJson                -> counts (any time after a run)
loop: TryReadNextException(...)            -> hasItem, resultId, kind, keyJson, leftRowIndex, rightRowIndex, reason, differenceCount
  inner loop: TryReadNextDifference(...)   -> hasItem, ruleName, reasonCode, leftValueJson, rightValueJson, explanation
GetResultJson(resultId)                    -> everything about one result, including every member of a duplicate group
ExportResultsJson(runLabel)                -> one deterministic report: definition, summary and every result
```

- Only exceptions are read (everything except `Matched`), in result order. `reason` is the stable reason code (null when there is none).
- `TryReadNextDifference` reads the differences of the exception read most recently; reading the next exception
  restarts it. An exception with no field differences (a lone record, an invalid row, a duplicate group) has
  `differenceCount` 0 and an immediately exhausted inner cursor.
- A row index is the row's position in its input (zero-based), or `-1` when that side has no row or several (a duplicate group; see `GetResultJson`).
- A missing field value is a null string; a JSON null is the text `null`.
- An exhausted cursor returns `True` with `hasItem` `False` and sentinel outputs, and stays exhausted until
  `ResetResultCursor` or a new successful run.

## What GetResultJson returns

`GetResultJson("r000004")` returns everything about one result: kind, key, reason, explanation, every member with its
side, row and original key parts, and every kept difference with values as found, interpreted values and delta (a Money difference also carries `leftCurrency` and `rightCurrency`, as found). Use it
for duplicate groups, which the scalar cursor cannot fully describe. A bad or unknown ID is a failure that leaves the
results and cursors alone.

**It has the same output limit as the report** (16,000,000 characters unless you change it with `ConfigureOutputLimit`, 64,000,000 at most). A duplicate group
lists every row with its original key, so one key repeated in very many rows can pass the limit. The call then returns `False` with a message that names
`ConfigureOutputLimit`, nothing is cut off, and the results and cursors stay. Raise the limit and call again. A result of more than 64,000,000 characters cannot
be read in full: `TryReadNextException` still gives its kind and key, and with the key you can find the rows in the source.

## Values from someone else

Keys and values come back exactly as they were in the input. When one dataset comes from outside, treat them as text that the sender chose:

- **HTML and e-mail:** `keyJson`, `leftValueJson`, `rightValueJson` and the texts of `GetResultJson` and `ExportResultsJson` can hold `<`, `>` and `&` as they are.
  Use `WebUtility.HtmlEncode` before inserting these strings into HTML text or a quoted plain attribute such as `title`. Encoding alone cannot make a link URL, an event handler or a script safe. Keep these strings out of executable contexts.
- **Excel and CSV:** a value that starts with `=`, `+`, `-` or `@` can run as a formula when it is written to a worksheet or opened from a CSV file. Write it as
  text: format the cell as text, or put an apostrophe (`'`) in front.

## Exporting everything

`ExportResultsJson(runLabel)` returns the definition, the summary and every result as one deterministic report; see [Export](Export.md).

## When there are no results

Before a completed run, after a failed run, after any accepted setup change (all but `ConfigureOutputLimit`), and after `ClearResults`, every reader
returns `False` with a "no results" message. `ClearResults` always succeeds.
