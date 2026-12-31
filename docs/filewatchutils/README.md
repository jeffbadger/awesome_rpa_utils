# FileWatchAutomation

A Pega Robot Studio-ready component (`FileWatchUtils`) for coordinating with
files produced by other applications — a different problem than Pega's own
built-in file manipulation. Like every component in this suite, it honors
the never-throws contract: invalid input and runtime failures return
`False` with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `FileWatchAutomation`
- Assembly: `FileWatchAutomation`

See the [Documentation](Documentation/README.md) folder for an example of
every method and event, with its limits.

**Unlike most other components in this suite**, almost every operation here
is plain cross-platform BCL (`System.IO`, `System.Security.Cryptography`,
`FileSystemWatcher`). Only `ClaimFile` uses a few native file calls, with a
Windows version and a version for Linux and macOS. So its `.Tests` project
gets real functional coverage on Linux (real files, real locks, real
`FileSystemWatcher` events, real hashing), not just guard-clause coverage.
The Windows version of the `ClaimFile` calls is only tested on Windows.

## Types

### `FileChangeKind`
The kind of filesystem change `WatchForChange` detected: `Created`,
`Renamed`, `Changed`, `Deleted`. A single-value output counterpart to the
combinable `changeKindsFilter` CSV input those methods accept. Also used
by `FileWatchChangeEventArgs.Kind` (see [Events](#events)).

### `FileMetadata`
The JSON shape produced by `GetFileMetadataJson`/`GetDirectoryListingJson`:
`FullPath`, `Name`, `Extension`, `SizeBytes`, `IsDirectory`,
`CreatedUtcIso8601`, `LastWriteUtcIso8601`.

### `FileWatchChangeEventArgs`, `FileWatchRenamedEventArgs`, `FileWatchErrorEventArgs`
Event-args types for [Events](#events)'s `Created`/`Changed`/`Deleted`,
`Renamed`, and `WatchError` respectively - plain scalar properties
(`FullPath`, `Kind`, `OldFullPath`, `Message`) rather than the BCL's
`System.IO.FileSystemEventArgs`/`RenamedEventArgs`.

## Constants

| Constant | Value | Description |
|---|---|---|
| `MaxListingResults` | `100000` | The largest number of files that `GetDirectoryListingJson` lists, and of subfolders that it searches. |

## Constructors

| Constructor | Description |
|---|---|
| `FileWatchUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `FileWatchUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Wait — Existence & Change

Examples and limits: [Wait](Documentation/Wait.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForFileToExist` | `bool WaitForFileToExist(string path, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until a file appears, or the timeout elapses. |
| `WaitForFileToExistSimple` | `bool WaitForFileToExistSimple(string path, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |
| `WaitForFileToBeDeleted` | `bool WaitForFileToBeDeleted(string path, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until a file is deleted, or the timeout elapses. |
| `WaitForFileToBeDeletedSimple` | `bool WaitForFileToBeDeletedSimple(string path, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |
| `WaitForFileToChange` | `bool WaitForFileToChange(string path, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Snapshots size/last-write time at call time, polls until either differs (deletion counts as a change too). The file must already exist. |
| `WaitForFileToChangeSimple` | `bool WaitForFileToChangeSimple(string path, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |

### Wait — Stability (flagship)

Examples and limits: [Wait](Documentation/Wait.md#waitforfilestable-waitforfilestablesimple)

| Method | Signature | Description |
|---|---|---|
| `WaitForFileStable` | `bool WaitForFileStable(string path, int stableDurationMs, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until a file's size and last-write time are unchanged for a *continuous* `stableDurationMs` window, or the timeout elapses. Prevents "the robot opened the export before the application finished writing it" failures. The file must already exist - see `WaitForFileToExist` first if it may not have been created yet. |
| `WaitForFileStableSimple` | `bool WaitForFileStableSimple(string path, int stableDurationMs, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |

### Wait — Lock

Examples and limits: [Wait](Documentation/Wait.md#isfilelockedsimple-isfilelocked)

| Method | Signature | Description |
|---|---|---|
| `IsFileLockedSimple` | `bool IsFileLockedSimple(string path, out string message)` | Returns True if the file cannot currently be opened for exclusive read access. |
| `IsFileLocked` | `bool IsFileLocked(string path, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output. |
| `WaitForFileUnlocked` | `bool WaitForFileUnlocked(string path, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until a file is no longer locked, or the timeout elapses. |
| `WaitForFileUnlockedSimple` | `bool WaitForFileUnlockedSimple(string path, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |

### Wait — Directory Pattern

Examples and limits: [Wait](Documentation/Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple)

| Method | Signature | Description |
|---|---|---|
| `WaitForFileMatchingPattern` | `bool WaitForFileMatchingPattern(string directoryPath, string searchPattern, bool includeSubdirectories, int timeoutMs, int pollIntervalMs, out string matchedFilePath, out bool timedOut, out string message)` | Polls a directory until it contains a file matching a pattern, or the timeout elapses. |
| `WaitForFileMatchingPatternSimple` | `bool WaitForFileMatchingPatternSimple(string directoryPath, string searchPattern, bool includeSubdirectories, int timeoutMs, int pollIntervalMs, out string matchedFilePath, out string message)` | Same, without the `timedOut` output. |

### Watch

Examples and limits: [Watch](Documentation/Watch.md)

| Method | Signature | Description |
|---|---|---|
| `WatchForChange` | `bool WatchForChange(string directoryPath, string filter, string changeKindsFilter, bool includeSubdirectories, int timeoutMs, out string changedPath, out FileChangeKind detectedKind, out bool timedOut, out string message)` | Blocks until a matching created/renamed/changed/deleted event occurs, via the OS's native change-notification API rather than polling. The directory must already exist. |
| `WatchForChangeSimple` | `bool WatchForChangeSimple(string directoryPath, string filter, string changeKindsFilter, bool includeSubdirectories, int timeoutMs, out string changedPath, out FileChangeKind detectedKind, out string message)` | Same, without the `timedOut` output. |

### Watch - Background (non-blocking)

Examples and limits: [Watch](Documentation/Watch.md#startwatching)

Starts a watch that runs in the background instead of blocking the calling
thread, and reports changes via events instead of an output parameter.
Subscribe to whichever of `Created`/`Changed`/`Deleted`/`Renamed` the
automation cares about; an event with no subscriber simply never fires, so
there's no separate "which kinds" filter parameter here (contrast
`WatchForChange`'s `changeKindsFilter`).

| Method | Signature | Description |
|---|---|---|
| `StartWatching` | `bool StartWatching(string directoryPath, string filter, bool includeSubdirectories, out string message)` | Starts watching a directory in the background, without blocking. Fails if a watch is already running (call `StopWatching` first), or the directory is invalid. |
| `StopWatching` | `bool StopWatching(out string message)` | Stops and disposes the background watcher. Fails if no watch is currently running. |
| `IsWatching` | `bool IsWatching()` | Reports whether a background watch is currently running. A plain Boolean query with no failure mode - no `out string message`, matching `WindowUtils.IsWindowVisible`'s shape. |

### Actions

Examples and limits: [Actions](Documentation/Actions.md)

| Method | Signature | Description |
|---|---|---|
| `AtomicMoveFile` | `bool AtomicMoveFile(string sourcePath, string destinationPath, bool overwrite, out string message)` | Moves a file, optionally overwriting an existing destination. Atomic only when source and destination share a volume. |
| `ReplaceFile` | `bool ReplaceFile(string sourcePath, string destinationPath, string backupPath, out string message)` | Replaces an existing destination's contents, optionally keeping a backup. Requires the destination to already exist. Windows-only behavior. |
| `ClaimFile` | `bool ClaimFile(string sourcePath, string inProgressDirectoryPath, out string claimedPath, out string message)` | Claims a work file by copying it into an in-progress directory under a source-scoped exclusive lock, then deleting the source. A collision with another claimant of the same source, or with an unrelated file already at the destination name, is reported distinctly - the one method here safe under real multi-robot concurrency. Refuses a source that is a link, and takes over the lock of a crashed claim when nothing was published. |

### Hash

Examples and limits: [Hash](Documentation/Hash.md)

| Method | Signature | Description |
|---|---|---|
| `ComputeFileHashSha256` | `bool ComputeFileHashSha256(string path, out string hashHex, out string message)` | Computes a file's SHA-256 hash as a lowercase hex string. |
| `ComputeFileHash` | `bool ComputeFileHash(string path, string algorithmName, out string hashHex, out string message)` | Same, using a named algorithm (`SHA256`, `SHA1`, `MD5`, `SHA384`, `SHA512`) - a power-user escape hatch for legacy-system interop. MD5 and SHA1 are for compatibility only, not for security decisions. |
| `AreFilesIdenticalByHash` | `bool AreFilesIdenticalByHash(string pathA, string pathB, out bool identical, out string message)` | Compares two files by their SHA-256 hashes - the direct "detect duplicate/unchanged inputs" convenience. `True` means that the check worked; `identical` has the answer. |

### Metadata

Examples and limits: [Metadata](Documentation/Metadata.md)

| Method | Signature | Description |
|---|---|---|
| `TryGetFileMetadata` | `bool TryGetFileMetadata(string path, out long sizeBytes, out string lastWriteUtcIso8601, out string createdUtcIso8601, out string message)` | Gets a file's size and timestamps as scalar outputs. |
| `GetFileMetadataJson` | `bool GetFileMetadataJson(string path, out string json, out string message)` | Gets a file or directory's metadata as a JSON object (includes `IsDirectory`/`Extension`). |
| `GetDirectoryListingJson` | `bool GetDirectoryListingJson(string directoryPath, string searchPattern, bool includeSubdirectories, out string json, out string message)` | Lists files in a directory matching a pattern as a JSON array of metadata. Pairs naturally with `WaitForFileMatchingPattern`. At most 100,000 files: more returns `False` with the first 100,000. |

## Events

Examples and limits: [Events](Documentation/Events.md)

Raised on a **background thread**, not on the thread that called
`StartWatching`, and only while a background watch started by it is
running. Subscribe to whichever of `Created`/`Changed`/`Deleted`/`Renamed`
the automation cares about; an event with no subscriber simply never
fires, so there's no separate "which kinds" filter to configure (contrast
`WatchForChange`'s `changeKindsFilter` parameter).

| Event | Type | Description |
|---|---|---|
| `Created` | `EventHandler<FileWatchChangeEventArgs>` | Raised when a file/directory is created. |
| `Changed` | `EventHandler<FileWatchChangeEventArgs>` | Raised on a content/attribute/timestamp change. |
| `Deleted` | `EventHandler<FileWatchChangeEventArgs>` | Raised when a file/directory is deleted. |
| `Renamed` | `EventHandler<FileWatchRenamedEventArgs>` | Raised on a rename. Carries both the new and old path. |
| `WatchError` | `EventHandler<FileWatchErrorEventArgs>` | Raised if the underlying watcher itself fails (e.g. an internal notification-buffer overflow); the watch has already stopped by the time this fires. Never raised for a subscriber's own handler exception - see [Events](Documentation/Events.md). |

`FileWatchChangeEventArgs` (`FullPath`, `Kind`), `FileWatchRenamedEventArgs`
(`FullPath`, `OldFullPath`), and `FileWatchErrorEventArgs` (`Message`) are
repository-owned, scalar-property types - the same reasoning that produced
the `FileChangeKind` enum instead of exposing `System.IO.WatcherChangeTypes`
directly.

## Changes for existing automations

No method signature changed, but these results did:

- A nonrecursive pattern such as `a\*.csv` finds nothing when `a` is a link or
  a junction. Pass the linked folder as `directoryPath`.
- A recursive search skips a subfolder that it cannot read. It failed before.
- On Windows, a recursive search gives a subfolder such as `sub.` or `sub `
  its own files. Before, it listed the files of `sub` again under that name.
- `GetDirectoryListingJson` returns `False` for more than 100,000 files, with
  the first 100,000 in `json`.
- `.claiming` files do not appear in searches and watches, unless the pattern
  or filter ends in `.claiming`.
- `ClaimFile` refuses a source that is a link, and a name that ends in
  `.claiming`.
- On Windows, every method that takes a path refuses a name such as
  `job.csv.` or `NUL` without the prefix `\\?\`, also a space or a dot typed
  at the end of a path. Before, Windows removed it and the method acted on
  another file. See
  [Names that a normal Windows path cannot say](Documentation/Actions.md#names-that-a-normal-windows-path-cannot-say).
- On Windows, `ClaimFile` fails before it copies when another program has the
  source open without delete sharing, or when the robot cannot delete it. The
  source stays claimable. Before, it copied the file, returned `False` with
  `claimedPath` set and kept the lock.
- `ClaimFile` takes over the lock of a crashed claim by itself when nothing
  was published. The lock of an older version is empty, and still needs an
  operator.
- Control characters in `message` outputs are written as `\uXXXX`.

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **A named pipe is not a file or a folder.** On Windows, a path can name a
  pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`,
  and already the question if it exists can connect to that program. Each
  method with a file or folder path returns `False` for it, also with the
  prefix `\\?\`. This also holds for `WaitForFileToBeDeleted`.
- **Never throws.** Invalid input (null/empty path, a negative timeout) and
  runtime failures (a missing file/directory, an access-denied condition, a
  malformed argument) return `False` with a descriptive message. Timeouts
  are likewise `False` returns, with an empty message - a slow-arriving or
  slow-writing file is a normal, checkable outcome. Only `IsWatching` has no
  message, because nothing in it can fail.
- **`True` and `False` are not always "it worked" and "it failed".**
  `IsFileLocked` returns `True` for a locked file, `AreFilesIdenticalByHash`
  gives its answer in `identical`, and `ClaimFile` and
  `GetDirectoryListingJson` can return `False` with a result that you need.
  See the limits of these methods.
- **TOCTOU is pervasive here, more than in any other component in this
  suite.** `IsFileLocked`→act, `WaitForFileToExist`→open, and
  `WaitForFileMatchingPattern`→read the match all have a gap where another
  process can intervene between the check and whatever you do next.
  `ClaimFile` is the one method actually designed to close that gap - every
  other method here observes state and then hopes it still holds.
- **"Not locked" and "stable" do not prove that a file is complete.** A
  producer can get past both checks. The safe handshake is a producer that
  writes to another name and renames the file when it is complete. See
  [A safe way to hand over a file](Documentation/Wait.md#a-safe-way-to-hand-over-a-file).
- **Names that a normal Windows path cannot say (Windows only).** A name such
  as `job.csv.` or `NUL`, also a space or a dot typed at the end of a path,
  means another file for Windows. The searches return such names as they are,
  and every method that takes a path returns `False` for them and does
  nothing. Use the prefix `\\?\`. See
  [Names that a normal Windows path cannot say](Documentation/Actions.md#names-that-a-normal-windows-path-cannot-say).
- **File names are untrusted text.** Whoever can write to a folder chooses
  the names in it. In every `message` output (and in `WatchError`), control
  characters, line separators and text-direction characters are written as
  `\uXXXX`. The outputs that are paths (`claimedPath`, `matchedFilePath`,
  `changedPath`, and `FullPath`/`OldFullPath` of the events) are exact, so
  that other calls can use them: clean them before you write them to a log
  or put them in a command. The JSON outputs are escaped as JSON.
- **Events come on a background thread-pool thread, not the thread that
  called `StartWatching`.** An error in a handler is caught and logged, and
  never stops the host process or the other subscribers. See
  [Events](Documentation/Events.md).
- **`GetDirectoryListingJson`/`WaitForFileMatchingPattern` have no default
  for `includeSubdirectories`** - always explicit, matching this suite's
  preference for explicit boundary-crossing parameters.
- **Naming convention: `Simple` suffix marks the less-disambiguated
  overload.** Where two overloads would otherwise share an identical
  Pega-visible (non-`out`) parameter list, the overload with the extra
  disambiguating output keeps the plain name, and its sibling gets a
  `Simple` suffix.
- **Guard tests.** `FileWatchUtils.Tests` (in this folder) covers not just
  guard clauses but real functional behavior: temp-directory files, file
  locks, `FileSystemWatcher` events, concurrent `ClaimFile` races, and
  hashing. It runs on Linux too.
- **Members with their own limits.** Read them before you use the member:
  - Events: [`Created`](Documentation/Events.md#created), [`Changed`](Documentation/Events.md#changed), [`Deleted`](Documentation/Events.md#deleted), [`Renamed`](Documentation/Events.md#renamed), [`WatchError`](Documentation/Events.md#watcherror)
  - Wait — Existence & Change: [`WaitForFileToExist`](Documentation/Wait.md#waitforfiletoexist-waitforfiletoexistsimple), [`WaitForFileToExistSimple`](Documentation/Wait.md#waitforfiletoexist-waitforfiletoexistsimple), [`WaitForFileToBeDeleted`](Documentation/Wait.md#waitforfiletobedeleted-waitforfiletobedeletedsimple), [`WaitForFileToBeDeletedSimple`](Documentation/Wait.md#waitforfiletobedeleted-waitforfiletobedeletedsimple), [`WaitForFileToChange`](Documentation/Wait.md#waitforfiletochange-waitforfiletochangesimple), [`WaitForFileToChangeSimple`](Documentation/Wait.md#waitforfiletochange-waitforfiletochangesimple)
  - Wait — Stability: [`WaitForFileStable`](Documentation/Wait.md#waitforfilestable-waitforfilestablesimple), [`WaitForFileStableSimple`](Documentation/Wait.md#waitforfilestable-waitforfilestablesimple)
  - Wait — Lock: [`IsFileLockedSimple`](Documentation/Wait.md#isfilelockedsimple-isfilelocked), [`IsFileLocked`](Documentation/Wait.md#isfilelockedsimple-isfilelocked), [`WaitForFileUnlocked`](Documentation/Wait.md#waitforfileunlocked-waitforfileunlockedsimple), [`WaitForFileUnlockedSimple`](Documentation/Wait.md#waitforfileunlocked-waitforfileunlockedsimple)
  - Wait — Directory Pattern: [`WaitForFileMatchingPattern`](Documentation/Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple), [`WaitForFileMatchingPatternSimple`](Documentation/Wait.md#waitforfilematchingpattern-waitforfilematchingpatternsimple)
  - Watch: [`WatchForChange`](Documentation/Watch.md#watchforchange-watchforchangesimple), [`WatchForChangeSimple`](Documentation/Watch.md#watchforchange-watchforchangesimple)
  - Watch - Background: [`StartWatching`](Documentation/Watch.md#startwatching), [`StopWatching`](Documentation/Watch.md#stopwatching)
  - Actions: [`AtomicMoveFile`](Documentation/Actions.md#atomicmovefile), [`ReplaceFile`](Documentation/Actions.md#replacefile), [`ClaimFile`](Documentation/Actions.md#claimfile)
  - Hash: [`ComputeFileHash`](Documentation/Hash.md#computefilehash), [`AreFilesIdenticalByHash`](Documentation/Hash.md#arefilesidenticalbyhash)
  - Metadata: [`GetDirectoryListingJson`](Documentation/Metadata.md#getdirectorylistingjson)
