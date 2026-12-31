# Wait

[Find a method](../../../CrossReference.md#filewatchutils-wait--existence--change) · [Exact signatures](../README.md#wait--existence--change) · [All pages](README.md)

Wait until a file appears, goes away, changes, is complete or is free, or check if it is locked now.

> [!WARNING]
> **"Not locked" and "stable" do not prove that a file is complete.** Both checks are for a well-behaved writer. See
> [A safe way to hand over a file](#a-safe-way-to-hand-over-a-file).

**For every wait on this page**

- `true` means that it happened in time. The methods never throw.
- **`false` means that the time is over, or that an error ended the wait.** After a time-out, `timedOut` is `true` and `message` is empty. After an
  error, `timedOut` is `false` and `message` says why. The `Simple` forms have no `timedOut`: there, only `message` tells the difference.
- A negative `timeoutMs` is refused. With `timeoutMs` = 0 the method looks one time.
- A `pollIntervalMs` below 1 counts as 1. The method can return about one `pollIntervalMs` after the time is over.
- **There is a gap between the wait and your next step.** Another program can change, move or delete the file in it. Only
  [`ClaimFile`](Actions.md#claimfile) is made to close that gap.

**For every method on this page:** on Windows, a path that a normal Windows path cannot say, such as `job.csv.`, is refused at once
(`timedOut` is `false`). See [Names that a normal Windows path cannot say](Actions.md#names-that-a-normal-windows-path-cannot-say). A
[path that names a pipe](Actions.md#a-path-that-names-a-pipe) is refused too.

**On this page:** [WaitForFileToExist, WaitForFileToExistSimple](#waitforfiletoexist-waitforfiletoexistsimple) · [WaitForFileToBeDeleted, WaitForFileToBeDeletedSimple](#waitforfiletobedeleted-waitforfiletobedeletedsimple) · [WaitForFileToChange, WaitForFileToChangeSimple](#waitforfiletochange-waitforfiletochangesimple) · [WaitForFileStable, WaitForFileStableSimple](#waitforfilestable-waitforfilestablesimple) · [IsFileLockedSimple, IsFileLocked](#isfilelockedsimple-isfilelocked) · [WaitForFileUnlocked, WaitForFileUnlockedSimple](#waitforfileunlocked-waitforfileunlockedsimple) · [WaitForFileMatchingPattern, WaitForFileMatchingPatternSimple](#waitforfilematchingpattern-waitforfilematchingpatternsimple) · [A safe way to hand over a file](#a-safe-way-to-hand-over-a-file)

## WaitForFileToExist, WaitForFileToExistSimple

- `WaitForFileToExist`: Looks again and again until a file is at the path, or the time is over.
- `WaitForFileToExistSimple`: Does the same, without `timedOut`.

**In:** path, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForFileToExist`)

**Example.** The automation waits one minute for an export, and treats "too late" and "error" differently.

```csharp
bool found = fw.WaitForFileToExist(exportPath, 60000, 250, out bool timedOut, out string message);
if (!found)
{
    if (timedOut)
        Logger.Info("No export within a minute.");
    else
        Logger.Error("The wait failed: " + message);
    return;
}
```

When both mean the same for you, use `WaitForFileToExistSimple`. See the example of
[`WaitForFileStableSimple`](#waitforfilestable-waitforfilestablesimple).

**Limits**

- `WaitForFileToExist`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileToExistSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error, `message`
  has text.
- **"It exists" does not mean "it is complete".** The other program can still be writing. Use [`WaitForFileStable`](#waitforfilestable-waitforfilestablesimple)
  after it.
- **There is a gap** between this wait and the moment that you open the file. Another program can change, move or delete it in between.
- Only a file counts, not a folder.
- A negative `timeoutMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## WaitForFileToBeDeleted, WaitForFileToBeDeletedSimple

- `WaitForFileToBeDeleted`: Looks again and again until there is no file at the path, or the time is over.
- `WaitForFileToBeDeletedSimple`: Does the same, without `timedOut`.

**In:** path, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForFileToBeDeleted`)

**Example.** Another process deletes a lock file when it is ready. The automation waits for that.

```csharp
bool gone = fw.WaitForFileToBeDeleted(@"C:\Shared\processing.lock", 30000, 250, out bool timedOut, out string message);
if (!gone && timedOut)
{
    // The other process is still busy after 30 seconds.
}
```

When only the result matters:

```csharp
bool ready = fw.WaitForFileToBeDeletedSimple(@"C:\Shared\processing.lock", 30000, 250, out string message);
```

**Limits**

- `WaitForFileToBeDeleted`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileToBeDeletedSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error,
  `message` has text.
- **`true` means that no file is seen there.** So it is also `true`, at once, when the file was never there, when the path is a folder, and when the
  robot cannot reach the folder or may not read it.
- A path that names a pipe gives `false`, also here.
- A negative `timeoutMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## WaitForFileToChange, WaitForFileToChangeSimple

- `WaitForFileToChange`: Notes the size and the last-write time of a file at the call, and waits until one of them is different.
- `WaitForFileToChangeSimple`: Does the same, without `timedOut`.

**In:** path, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForFileToChange`)

**Example.** The automation waits until another process adds a line to its log file.

```csharp
// The file must already exist - WaitForFileToChange snapshots its current
// state and waits for a difference, it does not wait for creation too.
bool changed = fw.WaitForFileToChange(logPath, 10000, 200, out bool timedOut, out string message);
```

When only the result matters:

```csharp
if (!fw.WaitForFileToChangeSimple(logPath, 10000, 200, out string message))
{
    // An empty message: no change within 10 seconds. A text: an error.
}
```

**Limits**

- `WaitForFileToChange`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileToChangeSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error, `message`
  has text.
- **The file must already exist.** Otherwise the result is `false` at once. Call `WaitForFileToExist` first if it is possibly not there yet.
- **A deleted file counts as changed.** `true` does not mean that the file is still there.
- Only the size and the last-write time are compared, and only with the moment of the call. An earlier change does not count.
- A negative `timeoutMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## WaitForFileStable, WaitForFileStableSimple

- `WaitForFileStable`: Waits until the size and the last-write time of a file did not change for `stableDurationMs` without a break. It prevents that
  the robot opens an export before the application has finished writing it.
- `WaitForFileStableSimple`: Does the same, without `timedOut`.

**In:** path, stableDurationMs, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForFileStable`)

**Example.** The automation waits until an export appears, and then until it is written. This pair is the main use of the component.

```csharp
if (!fw.WaitForFileToExistSimple(exportPath, timeoutMs: 60000, pollIntervalMs: 250, out string message))
{
    // Either a real failure, or nothing showed up within a minute.
    return;
}

// The file exists, but the writing application may still be mid-write.
// Require 1.5 seconds of no size/last-write-time change before treating it
// as done.
if (!fw.WaitForFileStableSimple(exportPath, stableDurationMs: 1500, timeoutMs: 30000, pollIntervalMs: 250, out string stableMessage))
{
    // Still changing after 30 seconds, or a real failure - check stableMessage.
    return;
}

// Safe to open exportPath now, if the application writes without long pauses.
```

To know if the file was still changing:

```csharp
bool stable = fw.WaitForFileStable(exportPath, 1500, 30000, 250, out bool timedOut, out string message);
if (!stable && timedOut)
{
    // Still changing after 30 seconds: wait again, or tell an operator.
}
```

**Limits**

- `WaitForFileStable`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileStableSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error, `message`
  has text.
- **A writer that pauses for longer than `stableDurationMs` looks stable,** and so does a writer that sets the last-write time. The check is for a
  well-behaved writer, and it is not a proof. See [A safe way to hand over a file](#a-safe-way-to-hand-over-a-file).
- **The file must already exist.** Otherwise the result is `false` at once, and `message` tells you to call `WaitForFileToExist` first. It does not
  wait for the file to appear.
- A file that is deleted during the wait is an error, not a time-out.
- Give `timeoutMs` a larger value than `stableDurationMs`. Otherwise the time is over first, also for a file that does not change.
- **There is a gap** between this wait and your next step. Another program can start to write again in it.
- A negative `timeoutMs` or `stableDurationMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## IsFileLockedSimple, IsFileLocked

- `IsFileLockedSimple`: Tells if a file is locked now, so that it cannot be opened for reading by one program alone. It does not wait.
- `IsFileLocked`: Does the same, and tells with `querySucceeded` if the check worked.

**In:** path

**Out:** querySucceeded (only `IsFileLocked`)

| Result | `querySucceeded` | `message` | Meaning |
|---|---|---|---|
| `true` | `true` | *(empty)* | The file is locked. |
| `false` | `true` | *text* | The file is not locked, and `message` says that. |
| `false` | `false` | *text* | The check itself failed, and `message` says why: access denied, the file or the folder is gone, the path is too long, or the path is refused. The file is not reported as locked. |

**Example.** The automation opens a report only when the check worked and the file is free.

```csharp
bool locked = fw.IsFileLocked(reportPath, out bool querySucceeded, out string message);
if (!querySucceeded)
{
    Logger.Error("Could not check the file: " + message);
    return;
}
if (locked)
{
    // Another program has it open: try again later.
    return;
}
```

When you only need to know that it is locked:

```csharp
bool locked = fw.IsFileLockedSimple(path, out string message);
```

**Limits**

- **`true` means "locked", and not "it worked".**
- `IsFileLocked`: **After `false`, only `querySucceeded` tells "not locked" (`true`) from "could not check" (`false`).** `message` has text for
  both.
- `IsFileLockedSimple`: **`false` can mean "not locked" or "could not check",** and `message` has text for both. Use `IsFileLocked` when you must
  know.
- **"Not locked" does not mean "complete".** A writer that shares access (`FileShare.ReadWrite`) reads as not locked the whole time that it writes.
  Use [`WaitForFileStable`](#waitforfilestable-waitforfilestablesimple) to find out if the writer is ready, and see
  [A safe way to hand over a file](#a-safe-way-to-hand-over-a-file).
- **There is a gap** between the check and your next step. Another program can lock the file in it.
- The check opens the file for a moment, for itself alone. Another program that opens it at that moment can get an error.
- An input or output error that is not in the table counts as locked.

## WaitForFileUnlocked, WaitForFileUnlockedSimple

- `WaitForFileUnlocked`: Does the check of `IsFileLocked` again and again until the file is not locked, or the time is over.
- `WaitForFileUnlockedSimple`: Does the same, without `timedOut`.

**In:** path, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForFileUnlocked`)

**Example.** A person has the report open. The automation waits until they close it.

```csharp
bool free = fw.WaitForFileUnlocked(reportPath, 15000, 250, out bool timedOut, out string message);
if (!free && timedOut)
{
    // Still open after 15 seconds: ask the person to close the report.
}
```

When only the result matters:

```csharp
// Note: this only detects an exclusive lock being released - it does not
// by itself guarantee the writer is done writing. Prefer WaitForFileStable
// when you specifically need "the writer finished," since some writers
// hold a shared (non-exclusive) handle open the entire time they write.
bool free = fw.WaitForFileUnlockedSimple(reportPath, 15000, 250, out string message);
```

**Limits**

- `WaitForFileUnlocked`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileUnlockedSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error,
  `message` has text.
- **"Not locked" does not mean "complete".** A writer that shares access (`FileShare.ReadWrite`) reads as not locked the whole time that it writes.
  Do not use this wait alone to find out if a file is complete: use [`WaitForFileStable`](#waitforfilestable-waitforfilestablesimple), and see
  [A safe way to hand over a file](#a-safe-way-to-hand-over-a-file).
- **There is a gap** between this wait and your next step. Another program can lock the file again in it.
- The file must exist. When the check itself fails, such as for a missing file or no access, the wait ends at once with `false`.
- Each check opens the file for a moment, for itself alone. Another program that opens it at that moment can get an error.
- A negative `timeoutMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## WaitForFileMatchingPattern, WaitForFileMatchingPatternSimple

- `WaitForFileMatchingPattern`: Looks in a folder again and again until it has a file that matches a pattern, or the time is over.
- `WaitForFileMatchingPatternSimple`: Does the same, without `timedOut`.

**In:** directoryPath, searchPattern, includeSubdirectories, timeoutMs, pollIntervalMs

**Out:** matchedFilePath, timedOut (only `WaitForFileMatchingPattern`)

**Example.** The automation waits one minute for the next invoice file.

```csharp
bool found = fw.WaitForFileMatchingPattern(
    directoryPath: @"C:\Inbox",
    searchPattern: "invoice-*.csv",
    includeSubdirectories: false,
    timeoutMs: 60000,
    pollIntervalMs: 500,
    out string matchedFilePath,
    out bool timedOut,
    out string message);
```

When a time-out and an error mean the same for you:

```csharp
if (fw.WaitForFileMatchingPatternSimple(@"C:\Inbox", "invoice-*.csv", false, 60000, 500, out string matchedFilePath, out string message))
{
    // matchedFilePath is the first match. It can still be incomplete.
}
```

**Limits**

- `WaitForFileMatchingPattern`: **`false` also when the time is over:** then `timedOut` is `true`. `false` with `timedOut` = `false` is an error.
- `WaitForFileMatchingPatternSimple`: **`false` also when the time is over,** and it has no `timedOut`: then `message` is empty. After an error,
  `message` has text.
- **`matchedFilePath` is untrusted text.** Whoever can write to the folder chooses the name. It is exact, so that other calls can use it: clean it
  before you write it to a log or put it in a command.
- **There is a gap** between this wait and the moment that you read the match, and the file is possibly not complete yet. With several robots on one
  folder, use [`ClaimFile`](Actions.md#claimfile).
- **On Windows the match can be a name that the other methods refuse,** such as `job.csv.`, or a file in a subfolder such as `sub.`
  (`C:\drop\sub.\job.csv`). The wait can return the same name again: skip it, or stop and tell an operator. Use its `\\?\` form to act on it. See
  [Names that a normal Windows path cannot say](Actions.md#names-that-a-normal-windows-path-cannot-say).
- **Links to folders are not entered.** With `includeSubdirectories` = `true`, a subfolder that is a symbolic link or a junction is skipped, so a loop
  of links made by a producer cannot make the search run without end. A linked folder in the folder part of the pattern (`a` in `a\*.csv`) is not
  entered either, also with `includeSubdirectories` = `false`: pass the linked folder as `directoryPath`. Linked files are matched.
- **A subfolder that cannot be read, or that is deleted during the search, is skipped without a message.** A missing or unreadable top folder is an
  error.
- **`.claiming` files are hidden.** The lock and temporary files of `ClaimFile` are not matched, unless the pattern itself ends in `.claiming`.
- The search stops at the first match, and does not list the whole tree each time. A search of subfolders stops when the time is over. With
  `timeoutMs` = 0 it still does one full search.
- `searchPattern` is required. It is not the same mechanism as the `filter` of [`WatchForChange`](Watch.md#watchforchange-watchforchangesimple): in
  special cases, the two can match different files.
- A negative `timeoutMs` is refused, and a `pollIntervalMs` below 1 counts as 1.

## A safe way to hand over a file

A producer can get past the lock check and the stability check:

- A writer that shares access reads as not locked, also in the middle of its work.
- A writer that pauses for longer than `stableDurationMs`, or that sets the last-write time, looks stable.

Both checks are for a well-behaved writer. **The safe way:** the producer writes to another name, and renames the file when it is complete. If you
can change the producer, do that. Then `WaitForFileToExist` alone is enough.
