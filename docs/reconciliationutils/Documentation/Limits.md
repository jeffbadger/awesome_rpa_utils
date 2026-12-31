# Limits

`ConfigureLimits(maximumRowsPerSide, maximumInputCharactersPerSide, maximumResults, maximumDifferenceDetails)` (or the
`limits` object of a definition) bounds what one run may consume. Every value must be at least 1 and at most its maximum.

| Limit | Default | Maximum | Applies to |
|---|---|---|---|
| `maximumRowsPerSide` | 50,000 | 250,000 | Rows in each input array. |
| `maximumInputCharactersPerSide` | 8,000,000 | 32,000,000 | Characters in each input JSON text. |
| `maximumResults` | 100,000 | 500,000 | Results a run may build (matched pairs count too). |
| `maximumDifferenceDetails` | 100,000 | 500,000 | Field difference details kept across the run. |

For `ReconcileDataTables` there are three more (columns, cells, characters in one value; see [DataTables](DataTables.md)), set with `ConfigureTableLimits`.

`ExportResultsJson` and `GetResultJson` have one more, the output limit for the text that they return (16,000,000 characters by default, 64,000,000 at most), set with
`ConfigureOutputLimit`; see [Export](Export.md).

Also fixed: JSON depth 64, 256 characters per number, a definition of at most 256,000 characters in its saved form (see [Configuration](Configuration.md)), and at most 100 findings in a validation report.

## What happens when a limit is hit

The run **fails whole**: `ReconcileJson` returns `False` with a message naming the limit, `exceptionCount` is `-1`, and no results remain (they
are cleared when a run starts). Nothing is truncated, because a silently partial reconciliation is worse than none.
Raise the limit, split the input, or reduce it before comparing.

Limits are checked while the run is built, so an oversized run stops early instead of exhausting memory. An
empty or whitespace-only input is not an empty dataset: use `[]`.

Everything is held in memory, so choose limits to fit the robot machine. The result count is at most one per key plus
one per invalid row, so `maximumResults` should be at least the total row count for a run that expects mostly
matches; the difference detail limit only matters when many rows differ in many fields.

## Measured cost

One run on a Linux development machine (Intel i9-14900KF, 32 logical cores, 64 GB, .NET 10.0.12 with the matching and maximum rows remeasured on 10.0.16, Release build, one
workload per process so the peak is meaningful). Rows have four to five short fields, about 60 to 100 characters each.
Times are the `ReconcileJson` call; reading every exception and difference (each read checked, and the count checked
against `exceptionCount`) took 1 to 78 ms more. "Heap at end of run" is the managed heap right after the call, so it
still includes garbage from parsing that has not been collected. "Held by results" is what remains after a full
collection, on top of the two input strings the caller still holds (the component keeps neither input). "Peak" is the
process peak working set including the test host.

| Workload (both sides) | Input characters (each side) | Exceptions | Time | Heap at end of run | Held by results | Peak process |
|---|---|---|---|---|---|---|
| 50,000 rows, all matching (text + decimal) | 4.9 M | 0 | 0.55 s | 127 MB | 42 MB | 223 MB |
| 50,000 rows, every row differs in two fields | 3.4 M | 50,000 | 0.61 s | 172 MB | 89 MB | 272 MB |
| 50,000 rows over 100 keys (100 duplicate groups) | 2.9 M | 100 | 0.16 s | 81 MB | 33 MB | 171 MB |
| 50,000 left keys and 50,000 different right keys | 2.8 M | 100,000 | 0.30 s | 113 MB | 63 MB | 221 MB |
| At the maximums: 250,000 rows, 500,000 differences | 15.5 M | 250,000 | 2.54 s | 735 MB | 408 MB | 914 MB |

The defaults comfortably fit a typical robot machine, and even the maximums stay under 1 GB for rows of this size.
Other data at the maximums costs more: see [The worst cases](#the-worst-cases). The
measurements are repeatable: set `RECON_MEASURE=1` and run the `MeasurementTests` one at a time (see the class remarks).
Timings on a Windows robot will differ; treat these as an order of magnitude, not a promise.

### DataTables and export

Same machine and method (each workload in its own process). The DataTable runs use five columns (`id`, `name`, `amount`, `status`, `note`), 50,000 rows
in each of two `DataTable`s, with the same definition as the JSON workloads (key on `id`; compare `name`, `amount` and `status`); loading the tables is not
included in the time. In the differing run every name differs and every amount differs by 9. The export is of the JSON "every row differs in two fields" workload.

| Workload | Time | Held by results | Peak process |
|---|---|---|---|
| `ReconcileDataTables`, 50,000 rows a side, all matching | 0.40 s | 22 MB | 220 MB |
| `ReconcileDataTables`, 50,000 rows a side, every row differs | 0.50 s | 60 MB | 268 MB |
| `ExportResultsJson` of 50,000 differing results (100,000 differences) | 0.10 s | (report: 43.8 M characters) | 535 MB |

**The default output limit (16,000,000 characters) is smaller than the report for a full-size run with many differences.** A differing
result with two field differences is about 875 characters, so the 50,000-row workload above produces a 43.8-million-character report and is refused under the
default with a message naming `ConfigureOutputLimit`. Raise it (for that workload, to at least 50,000,000; the maximum is 64,000,000) before exporting. A run
that is mostly matches is far smaller (a matched pair with a short key is about 230 characters). Exporting 43.8 M characters allocated about 270 MB in total.

### The worst cases

What a sender can cause with data that is made to be slow or large. Same method, on .NET 10.0.16. The first five rows need the **maximum** limits; the last one runs under the
defaults.

| Workload | Time of the run | Peak process |
|---|---|---|
| 250,000 equal rows a side, 128 comparisons (32 million comparisons) | 2.40 s | 568 MB |
| 31 M characters a side, 128 comparisons, 499,968 differences | 1.3 s | 749 MB |
| One row a side with more than 2 million properties, 128 Money comparisons on fields that are not there | 1.17 s | 561 MB |
| The same, with names that are written with JSON escapes | 1.27 s | 549 MB |
| One key of 115 Chinese characters in all 250,000 rows of both sides | 0.9 s | 657 MB |
| One row a side of 8 M characters with escaped names, 10 Money comparisons (default limits) | 0.41 s | 225 MB |

- **While a run works, every other call on the same component waits**, `Dispose` too. Keep the limits near what you expect when a file comes from outside.
- **Comparisons of a pair share the text of each field in memory.** With 128 comparisons of one field of 1 M characters per side, the process peaked at 135 MB.
  On Linux with maximum limits and 128 text comparisons of one field of 31,999,980 characters per side, the process peaked at 690 MiB on .NET 8 and 695 MiB on .NET 10 through reconciliation. Asking for the oversized result at the maximum output limit brought the peaks to 1,270 and 1,153 MiB respectively.
  Ten Money comparisons sharing a currency field of 7.9 M characters on one side peaked at 192 MB.
  `GetResultJson` and `ExportResultsJson` still write the value once for each difference, so the output can exceed the configured limit.
- **`GetResultJson` on the duplicate group above** is refused, because the text would be 369 M characters: the refusal took 0.2 s and 0.15 GB under the default output limit, and
  0.6 s and 0.6 GB under the maximum one.
