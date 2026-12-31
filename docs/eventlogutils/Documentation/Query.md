# Query

[Find a method](../../../CrossReference.md#eventlogutils-query) · [Exact signatures](../README.md#query) · [All pages](README.md)

Find, count and read the entries of a log of this computer. To read an exported file, see [Export](Export.md#queryexportedlog).

> [!WARNING]
> **`true` with text in `message` means that some entries could not be read or checked.** They are not in the result. Look at `message`
> also after `true`.

**For every method on this page**

- The result is `true` or `false`. When there was an error, it is `false` and `message` says what. The methods never throw.
- Results start with the newest entry.
- The **Security** log needs administrator rights, or an account in the group "Event Log Readers".

**On this page:** [TryGetMostRecentEntry](#trygetmostrecententry) · [CountMatchingEntries](#countmatchingentries) · [QueryByXPath](#querybyxpath) · [QueryRecentEntriesJson](#queryrecententriesjson) · [DumpRecentEntriesJson](#dumprecententriesjson) · [How the filters work](#how-the-filters-work) · [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked) · [What a source name proves](#what-a-source-name-proves) · [What the JSON holds](#what-the-json-holds)

## TryGetMostRecentEntry

Finds the newest entry that matches the filters.

**In:** logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601. See [How the filters work](#how-the-filters-work).

**Out:** timeCreatedIso8601 (in UTC), eventId, level, source, entryMessage

| Result | `message` | Meaning |
|---|---|---|
| `true` | *(empty)* | This is the newest entry that matches. |
| `true` | *text* | An entry was found, but newer entries could not be read or checked. |
| `false` | *(empty)* | No match. This is a normal result, not an error. |
| `false` | *text* | The answer is not known: the search failed, or nothing was found and some entries could not be read or checked. |

**Example.** The automation checks if an application logged an error in the last 10 minutes.

```csharp
bool found = evtLog.TryGetMostRecentEntry(
    logName: "Application",
    sourceFilter: "MyApp",
    levelFilter: "Error,Critical",
    eventIdFilter: 0,               // any event id
    messageContains: null,
    sinceIso8601: DateTime.UtcNow.AddMinutes(-10).ToString("o"),
    out string timeCreated, out int eventId, out string level,
    out string source, out string entryMessage, out string message);

if (found)
{
    // A matching error/critical entry from MyApp in the last 10 minutes.
}
else if (message == null)
{
    // No match - a normal outcome, not a failure.
}
else
{
    // The query itself failed (bad log name, access denied), or some entries
    // could not be read or checked, so the answer is not known - check `message`.
}
```

**Limits**

- **`false` without a `message` means that there is no match. `false` with a `message` means that the answer is not known.**
- **`true` with text in `message`:** newer entries could not be read, or had no description for `messageContains`. So this is possibly
  not the newest match. See [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **A source name does not prove who wrote an entry.** Do not let this method with a `sourceFilter` be the only check before an important
  step, such as a payment or a deletion. See [What a source name proves](#what-a-source-name-proves).
- The filters are strict, and a wrong value gives `false`. A time without a zone is local time. See
  [How the filters work](#how-the-filters-work).
- **`level` of an audit entry is `SuccessAudit` or `FailureAudit`**, the same as the filter name, also in the Security log. For other
  entries it is the text of Windows, such as `Information`, and not the filter name `Informational`.
- `entryMessage` is empty when the entry has no readable description.
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## CountMatchingEntries

Counts the entries that match the filters.

**In:** logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601. See [How the filters work](#how-the-filters-work).

**Out:** count. When nothing matches, the result is `true` and `count` is 0.

**Example.** The automation reacts when the same error happened 3 times or more today.

```csharp
if (!evtLog.CountMatchingEntries("Application", "MyApp", "Error", 5001, null,
        DateTime.UtcNow.Date.ToString("o"), out int count, out string message))
{
    Logger.Error($"Could not count: {message}");
}
else if (count >= 3)
{
    // Escalate.
}
```

**Limits**

- **`true` with text in `message` means that `count` can be too low:** some entries could not be read, or had no readable description for
  `messageContains`. They are not in `count`. See [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **It reads every match**, and keeps none in memory. A very large log, such as Security, can have hundreds of thousands of entries. Use
  narrow filters to save time, most of all `sinceIso8601`.
- **A source name does not prove who wrote an entry.** Do not let the count be the only check before an important step, such as a payment
  or a deletion. See [What a source name proves](#what-a-source-name-proves).
- The filters are strict, and a wrong value gives `false`. A time without a zone is local time. See
  [How the filters work](#how-the-filters-work).
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## QueryByXPath

Reads the entries that match an XPath filter, as a JSON array, newest first. Use it for what the other methods cannot filter on.

**In:** logName, xpath, maxCount

**Out:** json. When nothing matches, the result is `true` and `json` is `[]`.

**Example.** The automation looks for a value in the data of an entry: the event 1000 with the `UserId` 12345.

```csharp
// The scalar filters of the other methods cover source/level/event id/time range/message
// substring - anything else (e.g. matching a specific EventData field by
// name) needs a raw XPath query against the log's XML schema.
evtLog.QueryByXPath("Application",
    "*[System[(EventID=1000)] and EventData[Data[@Name='UserId']='12345']]",
    25, out string json, out string message);
```

**Limits**

- **A structured XML query (`<QueryList>...`) is refused**, because Windows lets it name its own log or file. So it can read another one
  than the `logName` that you give. The text must be an XPath filter.
- **Do not build the text from data that you do not trust.**
- **It cannot filter on the message text**, because that is not part of the XML of an entry. It can filter on fields such as `EventID`,
  `Provider`, `TimeCreated` and `Level`, and on the fields of `EventData`. For the message text, use `messageContains` of
  [`QueryRecentEntriesJson`](#queryrecententriesjson).
- An empty `xpath` is refused. For all entries, use `*` or [`DumpRecentEntriesJson`](#dumprecententriesjson).
- **`true` with text in `message` means that entries are missing in the JSON**, because they could not be read. See
  [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **A JSON result has at most 50 million characters.** A longer one gives `false`, a message and no JSON. `maxCount` must be more than 0
  and has no upper limit, so use a small number, such as 100.
- **The JSON can hold personal data and secrets**, as they are in the log. See [What the JSON holds](#what-the-json-holds), also for the
  level text of an audit entry.
- **A source name does not prove who wrote an entry**, also not with `Provider` in the filter. See
  [What a source name proves](#what-a-source-name-proves).
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## QueryRecentEntriesJson

Reads the entries that match the filters, as a JSON array, newest first. This is the main method to read more than one entry.

**In:** logName, sourceFilter, levelFilter, eventIdFilter, messageContains, sinceIso8601, maxCount. See
[How the filters work](#how-the-filters-work).

**Out:** json. When nothing matches, the result is `true` and `json` is `[]`.

**Example.** The automation reads the last 50 errors and warnings about a connection that timed out.

```csharp
evtLog.QueryRecentEntriesJson("Application", null, "Error,Warning", 0,
    "connection timed out", null, 50, out string json, out string message);

// json is a JSON array of {TimeCreatedIso8601, RecordId, EventId, Level,
// LevelDisplayName, ProviderName, LogName, MachineName, Message,
// TaskDisplayName} objects, newest first.
```

**Limits**

- **`true` with text in `message` means that entries can be missing in the JSON:** they could not be read, or had no readable description
  for `messageContains`. See [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **A JSON result has at most 50 million characters.** A longer one gives `false`, a message and no JSON. `maxCount` must be more than 0
  and has no upper limit, so use a small number, such as 100.
- **The JSON can hold personal data and secrets**, as they are in the log. See [What the JSON holds](#what-the-json-holds), also for the
  level text of an audit entry.
- **A source name does not prove who wrote an entry.** Do not let this method with a `sourceFilter` be the only check before an important
  step, such as a payment or a deletion. See [What a source name proves](#what-a-source-name-proves).
- The filters are strict, and a wrong value gives `false`. A time without a zone is local time. See
  [How the filters work](#how-the-filters-work).
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## DumpRecentEntriesJson

Reads the last entries of a log without a filter, as a JSON array, newest first.

**In:** logName, count

**Out:** json. When the log is empty, the result is `true` and `json` is `[]`.

**Example.** The automation saves the last 100 entries of the System log with its error report.

```csharp
evtLog.DumpRecentEntriesJson("System", 100, out string json, out string message);
```

**Limits**

- **`true` with text in `message` means that entries are missing in the JSON**, because they could not be read. See
  [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **A JSON result has at most 50 million characters.** A longer one gives `false`, a message and no JSON. `count` must be more than 0 and
  has no upper limit, so use a small number, such as 100.
- **The JSON can hold personal data and secrets**, as they are in the log. See [What the JSON holds](#what-the-json-holds), also for the
  level text of an audit entry.
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## How the filters work

`TryGetMostRecentEntry`, `CountMatchingEntries`, `QueryRecentEntriesJson`, `WaitForEntry` and `WaitForEntrySimple` have the same filters. The
wait methods have no `sinceIso8601`. An entry must match all filters that you give. A filter with a wrong value gives `false`, and
`message` says what is wrong.

| Input | What it takes | Any |
|---|---|---|
| `sourceFilter` | One or more source names with commas between them. One of them must match. A name with a single quote (`'`) is refused | empty |
| `levelFilter` | One or more names of `EventLogLevel` with commas between them, such as `Error,Critical`. **Numbers are refused.** Upper and lower case are the same | empty |
| `eventIdFilter` | One number from 0 to 65535. Another number is refused | 0 |
| `messageContains` | A part of the message text. Upper and lower case are the same | empty |
| `sinceIso8601` | The start time, only as ISO-8601 (see below) | empty |

- **A filter with only commas is refused.** Leave it empty for "any".
- **The time in `sinceIso8601`:** `yyyy-MM-dd`, or with `T`, hours and minutes, and optionally seconds, a fraction and a zone. Such as
  `2026-12-27`, `2026-12-27T10:00` or `2026-12-27T10:00:00.123+05:30`. The `T` is needed. Other forms, such as `03/04/2026`, are refused.
- **A time without a zone is local time.** Add `Z` or an offset, or use `DateTime.UtcNow...ToString("o")`.
- **`messageContains` is checked after each entry is read**, because the message text is not part of the XML of an entry that Windows can
  search. So Windows reads each entry that matches the other filters, and narrow filters save time.
- **An entry without a readable description never matches `messageContains`.** See
  [Entries that cannot be read or checked](#entries-that-cannot-be-read-or-checked).
- **`SuccessAudit` and `FailureAudit`** are not levels in Windows. They are found by the keywords of the entry (`Keywords`, with
  `band(Keywords, ...)` in the XPath filter), and the other names by its `Level`. Remember this when you write your own `xpath`.

## Entries that cannot be read or checked

- **An entry that cannot be read is left out**, and `message` says how many, such as "2 entries could not be read and are left out of the
  result". Nobody knows if they match.
- **An entry without a readable description never matches `messageContains`**, and `message` says how many such entries there were. This
  happens when the program that wrote an entry is not installed on this computer. Filter on source and event id to get fewer of them.
- **A method that found or counted something still returns `true`**, so look at `message` also with `true`. `QueryByXPath`,
  `QueryRecentEntriesJson` and `DumpRecentEntriesJson` also return `true` with this message when they found nothing.
- **`TryGetMostRecentEntry` returns `false` with this message when it found nothing**, because the answer is not known.

## What a source name proves

A source is only a name in the entry, and another program can write with the same name. So `sourceFilter: "MyApp"` finds entries with that
source name, and does not prove that MyApp wrote them.

Do not let such an entry be the only check before an important step, such as a payment or a deletion. Check the result itself too, for
example the file or the record that the program made.

## What the JSON holds

`QueryByXPath`, `QueryRecentEntriesJson`, `DumpRecentEntriesJson` and [`QueryExportedLog`](Export.md#queryexportedlog) give the same JSON: an
array with `TimeCreatedIso8601`, `RecordId`, `EventId`, `Level`, `LevelDisplayName`, `ProviderName`, `LogName`, `MachineName`, `Message` and
`TaskDisplayName` for each entry.

- **Entries can hold personal data and secrets**, such as user names, paths and command lines. The JSON holds them as they are. Think
  before you log it or send it.
- **The size:** at most 50 million characters. One entry can hold about 32,000 characters. When the result is too long, lower `maxCount`
  (`count` for `DumpRecentEntriesJson`) or narrow the filter.
- **`TimeCreatedIso8601` is in UTC.**
- **`Level` is a number**, in the order of `EventLogLevel`: 0 `LogAlways`, 1 `Critical`, 2 `Error`, 3 `Warning`, 4 `Informational`,
  5 `Verbose`, 6 `SuccessAudit`, 7 `FailureAudit`.
- **`LevelDisplayName` of an audit entry is `SuccessAudit` or `FailureAudit`**, also in the Security log, and not the text of Windows, such
  as `Information`. For other entries it is the text of Windows.
- `Message` is empty (`null`) when the entry has no readable description.
