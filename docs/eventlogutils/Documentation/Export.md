# Export

[Find a method](../../../CrossReference.md#eventlogutils-export) · [Exact signatures](../README.md#export) · [All pages](README.md)

Save entries of a log in an `.evtx` file, and read such a file.

**For both methods on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The methods never throw.
- An empty `xpath` means all entries. A structured XML query (`<QueryList>`) is refused.

**On this page:** [ExportFilteredLog](#exportfilteredlog) · [QueryExportedLog](#queryexportedlog) · [A path that names a pipe](#a-path-that-names-a-pipe)

## ExportFilteredLog

Saves the entries that match an XPath filter in a new `.evtx` file.

**In:** logName, xpath, exportFilePath

**Out:** nothing else

**Example.** The automation saves the critical entries and errors of a log before Windows writes over them.

```csharp
bool exported = evtLog.ExportFilteredLog(
    "Application",
    "*[System[(Level=1 or Level=2)]]",   // Critical or Error
    @"C:\Evidence\app-errors-2026-08-31.evtx",
    out string message);
```

**Limits**

- **The file must not exist yet, and its folder must exist.** An existing file is never replaced. A missing folder is named in `message`.
- **The file holds the entries as they are, with personal data and secrets.** An export of the Security log, and often of other logs, has
  user names, computer names, paths and command lines. Everyone who can read the folder can read it. Choose a protected folder, and
  delete the file when you do not need it.
- **A path on another computer** (`\\server\share\...`) makes Windows sign in there with the account of the automation. Do not take such a
  path from data that you do not trust.
- **A path that names a pipe** gives `false`. See [A path that names a pipe](#a-path-that-names-a-pipe).
- **A structured XML query (`<QueryList>`) is refused**, because Windows lets it name its own log or file. So it can read another one than
  the `logName` that you give. The filter must be XPath.
- An empty `xpath` exports all entries.
- **The Security log** needs administrator rights, or an account in the group "Event Log Readers". Otherwise the result is `false`, and
  `message` says so.

## QueryExportedLog

Reads the entries of an exported `.evtx` file that match an XPath filter, as a JSON array, **the oldest first**.

**In:** evtxFilePath, xpath, maxCount

**Out:** json. When nothing matches, the result is `true` and `json` is `[]`. [What the JSON holds](Query.md#what-the-json-holds) names the
fields.

**Example.** The automation reads the first 100 entries of an exported file.

```csharp
evtLog.QueryExportedLog(@"C:\Evidence\app-errors-2026-08-31.evtx", "*", 100,
    out string json, out string message);

// A missing or corrupt .evtx file returns False with a non-null message,
// distinct from a live log's "log not found" case. So does a JSON result
// of more than 50 million characters: lower maxCount or narrow the filter.
```

**Limits**

- **It gives the oldest entries first**, and the methods that read a live log give the newest first. So `maxCount` = 100 gives the
  oldest 100 entries that match. For newer ones, use a filter on `TimeCreated`.
- **`true` with text in `message` means that entries are missing in the JSON**, because they could not be read. See
  [Entries that cannot be read or checked](Query.md#entries-that-cannot-be-read-or-checked).
- **`Message` is made with the programs that are installed on this computer.** For a file from another computer it can be empty or differ
  from the original text.
- **A JSON result has at most 50 million characters.** A longer one gives `false`, a message and no JSON. `maxCount` must be more than 0
  and has no upper limit, so use a small number, such as 100.
- **The JSON can hold personal data and secrets**, as they are in the file. See [What the JSON holds](Query.md#what-the-json-holds), also
  for the level text of an audit entry.
- **A source name does not prove who wrote an entry.** See [What a source name proves](Query.md#what-a-source-name-proves).
- **A path on another computer** (`\\server\share\...`) makes Windows sign in there with the account of the automation. Do not take such a
  path from data that you do not trust.
- **A path that names a pipe** gives `false`. See [A path that names a pipe](#a-path-that-names-a-pipe).
- **A structured XML query (`<QueryList>`) is refused**, because Windows lets it name its own log or file. So it can read another one than
  the `evtxFilePath` that you give. The filter must be XPath.
- An empty `xpath` reads all entries.

## A path that names a pipe

A path can name a pipe of another program, such as `\\.\pipe\name` or
`\\server\pipe\name`, and Windows can connect to that program as soon as
something asks for the file. `ExportFilteredLog` and `QueryExportedLog` return
`false` for it.
