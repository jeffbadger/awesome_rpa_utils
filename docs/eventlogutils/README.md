# EventLogAutomation

A Pega Robot Studio-ready component (`EventLogUtils`) that reads, queries,
waits for, writes, and exports/imports Windows Event Log entries on the
local machine. Like every component in this suite, it honors the
never-throws contract: invalid input and runtime failures return `False`
with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `EventLogAutomation`
- Assembly: `EventLogAutomation`

See the [Documentation](Documentation/README.md) folder for an example of
every method, with its limits.

**Not to be confused with `WinEventUtils`** (`WinEventAutomation`) - that component
watches window messages/WinEvent hooks/global input events. This component
is exclusively about the Windows Event Log subsystem
(`System.Diagnostics.EventLog`/`EventLogReader`).

**Scope:** local machine only (no remote log support), and no
`DeleteEventSource` - source/log deletion is intentionally out of scope.

## Types

### `EventLogLevel`
A repository-owned severity/level, unifying the classic write-side
`System.Diagnostics.EventLogEntryType` with the modern read-side
`System.Diagnostics.Eventing.Reader.StandardEventLevel` and the
`SuccessAudit`/`FailureAudit` keywords neither expresses alone:
`LogAlways`, `Critical`, `Error`, `Warning`, `Informational`, `Verbose`,
`SuccessAudit`, `FailureAudit`. The two audit names are found by the
`Keywords` of an entry, not by its `Level`.

### `EventLogEntryData`
The JSON shape produced by every `*Json`/JSON-returning method: `TimeCreatedIso8601`,
`RecordId`, `EventId`, `Level`, `LevelDisplayName`, `ProviderName`, `LogName`,
`MachineName`, `Message`, `TaskDisplayName`. See
[What the JSON holds](Documentation/Query.md#what-the-json-holds).

## Constructors

| Constructor | Description |
|---|---|
| `EventLogUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `EventLogUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Discovery

Examples and limits: [Discovery](Documentation/Discovery.md)

| Method | Signature | Description |
|---|---|---|
| `ListLogNames` | `List<string> ListLogNames()` | Gets the names of every event log on the local machine. An empty list always means a failure; `TryListLogNames` says why. |
| `ListLogNamesDelimited` | `string ListLogNamesDelimited(string delimiter = ",")` | Same, joined into a single delimited string, for designers without a `List<string>` proxy. |
| `TryListLogNames` | `bool TryListLogNames(string delimiter, out string logNames, out string message)` | The names as one delimited string, or `False` with the reason. An empty delimiter gives a comma. |
| `DoesLogExistSimple` | `bool DoesLogExistSimple(string logName, out string message)` | Returns True if a log with the given name exists. |
| `DoesLogExist` | `bool DoesLogExist(string logName, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output: `True` when the search ran, so `False` with `querySucceeded` `True` is a real "no" (`message` says so too). `False` with `querySucceeded` `False` means the search did not run. |
| `DoesSourceExistSimple` | `bool DoesSourceExistSimple(string sourceName, out string message)` | Returns True if an event source with the given name is registered. |
| `DoesSourceExist` | `bool DoesSourceExist(string sourceName, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output: `True` when the search ran, so `False` with `querySucceeded` `True` is a real "no". Without administrator rights a missing source gives `querySucceeded` `False`, because the answer is not known. |
| `TryGetLogNameForSource` | `bool TryGetLogNameForSource(string sourceName, out string logName, out string message)` | Finds which log a registered source currently writes to. |
| `CreateEventSource` | `bool CreateEventSource(string sourceName, string logName, out bool alreadyExisted, out string message)` | Registers a new event source, creating the log if needed. Requires administrator rights. |
| `CreateEventSourceSimple` | `bool CreateEventSourceSimple(string sourceName, string logName, out string message)` | Same, without the `alreadyExisted` output. |

### Query

Examples and limits: [Query](Documentation/Query.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetMostRecentEntry` | `bool TryGetMostRecentEntry(string logName, string sourceFilter, string levelFilter, int eventIdFilter, string messageContains, string sinceIso8601, out string timeCreatedIso8601, out int eventId, out string level, out string source, out string entryMessage, out string message)` | Finds the single most recent entry matching the given filters. False + null message means no match; False + a message means the query failed, or entries could not be read. |
| `CountMatchingEntries` | `bool CountMatchingEntries(string logName, string sourceFilter, string levelFilter, int eventIdFilter, string messageContains, string sinceIso8601, out int count, out string message)` | Counts entries matching the given filters. |
| `QueryByXPath` | `bool QueryByXPath(string logName, string xpath, int maxCount, out string json, out string message)` | Queries a live log with a raw `EventLogQuery` XPath expression, for filters the scalar helpers can't express. Returns a JSON array, newest first. Refuses a structured XML query (`<QueryList>`). |
| `QueryRecentEntriesJson` | `bool QueryRecentEntriesJson(string logName, string sourceFilter, string levelFilter, int eventIdFilter, string messageContains, string sinceIso8601, int maxCount, out string json, out string message)` | The main bulk-read method - scalar filters, JSON array of matches, newest first. |
| `DumpRecentEntriesJson` | `bool DumpRecentEntriesJson(string logName, int count, out string json, out string message)` | Unfiltered "last N entries" convenience. Returns a JSON array, newest first. |

### Write

Examples and limits: [Write](Documentation/Write.md)

| Method | Signature | Description |
|---|---|---|
| `WriteEntry` | `bool WriteEntry(string sourceName, string message, EventLogLevel level, int eventId, out string errorMessage)` | Writes an entry via the given source. Does not create the source - call `CreateEventSource` first. |
| `WriteEntrySimple` | `bool WriteEntrySimple(string sourceName, string message, out string errorMessage)` | Same, defaulting to `Informational` level and event id 0. |

### Wait

Examples and limits: [Wait](Documentation/Wait.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForEntry` | `bool WaitForEntry(string logName, string sourceFilter, string levelFilter, int eventIdFilter, string messageContains, int timeoutMs, int pollIntervalMs, out bool timedOut, out string timeCreatedIso8601, out int eventId, out string entryMessage, out string message)` | Polls until a new entry matching the given filters appears, or the timeout elapses. Only entries created after the call started are eligible, also when the clock changes. |
| `WaitForEntrySimple` | `bool WaitForEntrySimple(string logName, string sourceFilter, string levelFilter, int eventIdFilter, string messageContains, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut`/entry outputs. |

### Export

Examples and limits: [Export](Documentation/Export.md)

| Method | Signature | Description |
|---|---|---|
| `ExportFilteredLog` | `bool ExportFilteredLog(string logName, string xpath, string exportFilePath, out string message)` | Exports entries matching an XPath filter from a live log to a new `.evtx` file. Refuses a structured XML query. |
| `QueryExportedLog` | `bool QueryExportedLog(string evtxFilePath, string xpath, int maxCount, out string json, out string message)` | Queries a previously exported `.evtx` file with a raw XPath filter. Returns a JSON array, **oldest first**: `maxCount` 100 gives the oldest 100. Refuses a structured XML query. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **Never throws.** Invalid input (null/empty log/source name, a negative
  timeout, an unknown filter value, an undefined `EventLogLevel`) and
  runtime failures (a missing log, insufficient rights, a malformed exported
  file) return `False` with a descriptive message. Only `ListLogNames` and
  `ListLogNamesDelimited` have no message: an empty result is a failure.
- **`True` and `False` are not always the whole answer.** `True` with a message means
  that some entries could not be read or checked, or that a written text was cut or changed.
  `False` can be a real "no", "no match" or a time-out, and not an error. See the limits of these methods.
- **A source name does not prove who wrote an entry.** A source is only a
  name in the entry, and another program can write with the same name. Do not let
  `WaitForEntry` or `TryGetMostRecentEntry` with a `sourceFilter` be the only
  check before an important step, such as a payment or a deletion. Check the
  result itself too, for example the file or the record that the program made.
- **Entries that cannot be read are reported.** `message` then says how many, also with
  `True`. The same is true for entries without a readable description, which never match
  `messageContains`. See
  [Entries that cannot be read or checked](Documentation/Query.md#entries-that-cannot-be-read-or-checked).
- **Filters are strict.** `levelFilter` takes only names, and `sinceIso8601` only ISO-8601.
  **A time without a zone is local time.** See
  [How the filters work](Documentation/Query.md#how-the-filters-work).
- **A structured XML query (`<QueryList>`) is refused** in every `xpath`
  parameter, because it can read another log or file than the one that you name.
- **Entries can hold personal data and secrets,** such as user names, paths and
  command lines. JSON results and exported files hold them as they are. See
  [What the JSON holds](Documentation/Query.md#what-the-json-holds) and
  [`ExportFilteredLog`](Documentation/Export.md#exportfilteredlog).
- **A named pipe is not a file or a folder.** On Windows, a path can name a
  pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`,
  and already the question if it exists can connect to that program.
  `ExportFilteredLog` and `QueryExportedLog` return `False` for it.
- **Elevation requirements.** `CreateEventSource`/`CreateEventSourceSimple`
  require administrator rights (a one-time, machine-wide registry
  registration). Reading the **Security** log, and sometimes writing/
  checking sources depending on registry ACLs, requires elevation or
  membership in the "Event Log Readers" group. The message then says so.
- **Newest first, with one exception.** `TryGetMostRecentEntry`, `QueryByXPath`,
  `QueryRecentEntriesJson`, `DumpRecentEntriesJson` and the wait methods start at the
  newest entry, so that a look for the latest entry in a large log does not scan
  forward from the oldest one. **`QueryExportedLog` gives the oldest entries first**,
  so its `maxCount` keeps the oldest ones.
- **Disposal.** Every query method opens and disposes its own
  `EventLogReader`/`EventLogQuery`/`EventRecord` instances internally, even
  when a filter or read error aborts partway through - callers never
  receive a live, disposable object.
- **Naming convention: a `Simple` suffix marks the method with fewer outputs.**
  The method with the extra output that tells results apart keeps the plain name.
- **Local machine only.** No `machineName`/remote-log parameters in this
  version.
- **Guard tests.** `EventLogUtils.Tests` (in this folder) covers the
  null/empty-argument, negative-timeout, undefined-enum, and filter-parsing/
  XPath-building guards, and the security limits on this page and the Documentation pages. Most of it runs on Linux too.
- **Methods with their own limits.** Read them before you use the method:
  - Discovery: [`ListLogNames`](Documentation/Discovery.md#listlognames-listlognamesdelimited), [`ListLogNamesDelimited`](Documentation/Discovery.md#listlognames-listlognamesdelimited), [`DoesLogExistSimple`](Documentation/Discovery.md#doeslogexistsimple-doeslogexist), [`DoesLogExist`](Documentation/Discovery.md#doeslogexistsimple-doeslogexist), [`DoesSourceExistSimple`](Documentation/Discovery.md#doessourceexistsimple-doessourceexist), [`DoesSourceExist`](Documentation/Discovery.md#doessourceexistsimple-doessourceexist), [`TryGetLogNameForSource`](Documentation/Discovery.md#trygetlognameforsource), [`CreateEventSource`](Documentation/Discovery.md#createeventsource-createeventsourcesimple), [`CreateEventSourceSimple`](Documentation/Discovery.md#createeventsource-createeventsourcesimple)
  - Query: [`TryGetMostRecentEntry`](Documentation/Query.md#trygetmostrecententry), [`CountMatchingEntries`](Documentation/Query.md#countmatchingentries), [`QueryByXPath`](Documentation/Query.md#querybyxpath), [`QueryRecentEntriesJson`](Documentation/Query.md#queryrecententriesjson), [`DumpRecentEntriesJson`](Documentation/Query.md#dumprecententriesjson)
  - Write: [`WriteEntry`](Documentation/Write.md#writeentry-writeentrysimple), [`WriteEntrySimple`](Documentation/Write.md#writeentry-writeentrysimple)
  - Wait: [`WaitForEntry`](Documentation/Wait.md#waitforentry-waitforentrysimple), [`WaitForEntrySimple`](Documentation/Wait.md#waitforentry-waitforentrysimple)
  - Export: [`ExportFilteredLog`](Documentation/Export.md#exportfilteredlog), [`QueryExportedLog`](Documentation/Export.md#queryexportedlog)
