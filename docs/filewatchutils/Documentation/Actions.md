# Actions

[Find a method](../../../CrossReference.md#filewatchutils-actions) · [Exact signatures](../README.md#actions) · [All pages](README.md)

Move or replace a complete file, or claim a work file so that no other robot takes it.

**For every method on this page**

- `true` means that it was done. The methods never throw.
- On Windows, a path that a normal Windows path cannot say is refused, also as the destination or the backup. See
  [Names that a normal Windows path cannot say](#names-that-a-normal-windows-path-cannot-say). A
  [path that names a pipe](#a-path-that-names-a-pipe) is refused too.
- **Only `ClaimFile` is safe when several robots work on the same files.**

**On this page:** [AtomicMoveFile](#atomicmovefile) · [ReplaceFile](#replacefile) · [ClaimFile](#claimfile) · [How a claim works](#how-a-claim-works) · [After a crash](#after-a-crash) · [Names that a normal Windows path cannot say](#names-that-a-normal-windows-path-cannot-say) · [A path that names a pipe](#a-path-that-names-a-pipe)

## AtomicMoveFile

Moves a file to a new path, and replaces an existing file there if you want.

**In:** sourcePath, destinationPath, overwrite

**Out:** –

**Example.** The automation moves a complete report to the folder that other programs read.

```csharp
bool moved = fw.AtomicMoveFile(
    sourcePath: @"C:\Processing\report.tmp",
    destinationPath: @"C:\Output\report.pdf",
    overwrite: false,
    out string message);
```

**Limits**

- **It is one step only when both paths are on the same volume.** To another volume, the file is copied and then deleted. Another program can then see
  a half-written file.
- With `overwrite` = `false`, it fails when the destination exists.
- **Do not use it to claim work.** Another robot can take the file in the gap between your check and this call. Use [`ClaimFile`](#claimfile).

## ReplaceFile

Replaces the content of an existing file with another file, and keeps a backup of the old one if you want.

**In:** sourcePath, destinationPath, backupPath. An empty `backupPath` means: no backup.

**Out:** –

**Example.** The automation puts a new price list in place, and keeps the old one.

```csharp
// Requires destinationPath to already exist, unlike AtomicMoveFile.
bool replaced = fw.ReplaceFile(
    sourcePath: @"C:\Staging\prices-new.csv",
    destinationPath: @"C:\Live\prices.csv",
    backupPath: @"C:\Live\prices.csv.bak",
    out string message);
```

**Limits**

- **The destination must already exist,** and both files must be on the same volume. `AtomicMoveFile` does not need this: you cannot use one in place of
  the other.
- **It works only on Windows.** On other systems .NET gives a `PlatformNotSupportedException`, and the method returns `false` with a message.

## ClaimFile

Takes a work file for this robot alone: copies it to an in-progress folder, and then deletes the original.

**In:** sourcePath, inProgressDirectoryPath

**Out:** claimedPath

| Result | `claimedPath` | Meaning |
|---|---|---|
| `true` | *set* | The file is yours. Work with `claimedPath`. |
| `false` | *(empty)* | Not claimed: another robot has it, or an error. `message` says why. |
| `false` | *set* | **The copy is complete, but the original is still there.** See the limits. |

**Example.** Several robots take files from one inbox, and no file is processed twice.

```csharp
bool claimed = fw.ClaimFile(
    sourcePath: @"C:\Inbox\order-4821.xml",
    inProgressDirectoryPath: @"C:\InProgress",
    out string claimedPath,
    out string message);

if (!claimed && string.IsNullOrEmpty(claimedPath))
{
    // Either a real failure, or - just as likely - another robot instance
    // already claimed this exact file a moment earlier. Move on to the
    // next candidate rather than retrying this one.
    return;
}

if (!claimed)
{
    // The copy is complete, but the original could not be deleted. Its lock
    // file is kept, so no other robot claims it again. Process the copy, then
    // delete the original and then the lock file, or tell an operator.
    Logger.Error(message);
}

// claimedPath now points at the file's new location under InProgress -
// process it there, then AtomicMoveFile it to a Done/Failed directory
// when finished.
```

**Limits**

- **`false` with `claimedPath` set means that you have the file, but the original is still there.** The copy is complete, but the original could not be
  deleted, such as a read-only file on Windows. The lock file (`order-4821.xml.claiming`) stays, so that no other robot claims the same work again. `message`
  names it. Process the copy, then delete the original, and then the lock file.
- **`false` without `claimedPath` is often no error:** another robot was a moment earlier. Go on with the next file, and do not try the same one again.
- **In a rare case the result is not known:** `message` then starts with "Could not tell whether", `claimedPath` is empty, and the lock file stays.
  Compare the two files as `message` says.
- **It never overwrites a file and never chooses another name.** When the in-progress folder already has a file with that name, it fails.
- **The copy appears complete or not at all,** so a robot that watches the in-progress folder never sees a half-written file.
- **It fails when another program has the source open** for writing, or without delete sharing, and also when the robot has no right to delete it. Nothing
  is copied then, and the source stays claimable. On Windows no other program can write, rename, replace or delete the source during the claim, so a new file with the same name cannot be deleted by
  mistake. This needs a file system that enforces share modes (NTFS, ReFS, SMB).
- **Links are refused.** A source that is a symbolic link or a junction is not claimed, and neither is a name that ends in `.claiming`. A hard link
  cannot be told apart from a file.
- **After a crash, a lock file can stay.** The next claim takes it over only when that is safe. All other locks block the file until an operator deletes
  them. See [After a crash](#after-a-crash).
- **`claimedPath` is untrusted text.** Whoever can write to the inbox chooses the name. It is exact, so that other calls can use it: clean it before
  you write it to a log or put it in a command.
- On Windows, a source such as `job.csv.` is refused. Give both paths with the prefix `\\?\`. See
  [Names that a normal Windows path cannot say](#names-that-a-normal-windows-path-cannot-say).
- It copies the bytes, also on one volume. A large file takes longer than a rename.
- The in-progress folder must already exist.

## How a claim works

**It locks the source, not the destination.** The lock is a file with the name of the source and `.claiming` after it. It is made with
`FileMode.CreateNew`, so only one caller can make it, and this comes before anything is done at the destination. The reason: two callers can claim the same
source into two *different* in-progress folders, and then they have two different destination paths. A check of only the destination (an earlier version
did that) cannot see this race. Both callers could report success, and the work would be done twice. The lock on the source prevents it, wherever each caller
puts the result.

**It publishes a complete copy or nothing.** It copies to a hidden name (`<guid>.claiming`) in the in-progress folder. Then it gives the copy its final
name in one step of the operating system that never overwrites. It does not use `File.Move` with `overwrite: false`: in a race of two callers, that was
measured to report success to both, and one file was lost. The price: a claim copies the bytes, so a large file takes longer than with a rename of the
source.

**The `.claiming` files are hidden** from the searches and the watches of this component, unless the pattern or the filter itself ends in `.claiming`.

## After a crash

A robot that crashed during a claim leaves a lock file such as `order-4821.xml.claiming` in the inbox. The next `ClaimFile` call takes this lock over by
itself, but only when all of this is true:

- the last write of the lock file is at least 1 minute old,
- no process has it open (a live claim always has),
- its content is `claiming`, which means that nothing was published.

All other locks block the source until an operator deletes them. When such a lock is at least 1 minute old, `message` names the lock file.

| Content of the lock file | Meaning | What to do |
|---|---|---|
| `claiming` | The claim ended before it published. | Nothing: the next claim takes it over. |
| `copied` | The claimed copy is possibly complete. | Look for the copy in the in-progress folder. If it is there, delete the original and then the lock file. If not, delete only the lock file. |
| empty or other | Made by an older version or by another program. | The same as for `copied`. |

A crash during the copy also leaves the hidden `<guid>.claiming` file in the in-progress folder. It can be deleted when no claim is running.

To find all of these files, search with the pattern `*.claiming` in the inbox and in the in-progress folder:

```csharp
// .claiming files are hidden from all other patterns.
fw.GetDirectoryListingJson(@"C:\Inbox", "*.claiming", false, out string json, out string message);
```

## Names that a normal Windows path cannot say

Windows only. A program can make a file named `job.csv.`, `job.csv ` or `NUL`, or a folder named `sub.`, through a `\\?\` path. Windows removes a dot or a
space at the end of a name, and a dot at the end of a folder name, and reads a name such as `NUL` as a device. So the normal path `C:\Inbox\job.csv.` means
another file: `C:\Inbox\job.csv`.

- **The searches and the pattern wait return such names as they are.** `GetDirectoryListingJson` lists such a file with its own size and dates.
- **Every method that takes a path returns `false` for them, with a message, and does nothing:**
  - the waits, at once: `timedOut` is `false`
  - the lock check: `querySucceeded` is `false`
  - `AtomicMoveFile` and `ReplaceFile`, also for the destination and the backup
  - the hash and metadata methods, and `ClaimFile`
  - the folder of the pattern wait, the watches and the listing, also the folder part of a pattern, such as `sub.\*.csv`
- **A space or a dot that someone typed at the end of a path is refused too,** such as `C:\out\report.csv ` from a spreadsheet cell. Trim such a value
  before you pass it.
- **The pattern wait can return the same name again.** The robot must skip it, or stop and tell an operator.
- **A search with `includeSubdirectories` = `true` reads a subfolder `sub.` or `sub ` as itself:** each file is found once, under its own folder. A file in
  it has a path such as `C:\drop\sub.\job.csv`, which the methods refuse. Use its `\\?\` form to act on it.

**To use such a file,** give its full path with the prefix `\\?\` (`\\?\UNC\server\share\...` for a network share). For a claim, give both paths in this
way. `claimedPath` then also has the prefix:

```csharp
fw.ClaimFile(@"\\?\C:\Inbox\job.csv.", @"\\?\C:\InProgress", out string claimedPath, out string message);
```

**To rename or delete it,** use the same prefix in a command prompt: `ren "\\?\C:\Inbox\job.csv." job-dot.csv` or `del "\\?\C:\Inbox\job.csv."`.

## A path that names a pipe

A path can name a pipe of another program, such as `\\.\pipe\name` or
`\\server\pipe\name`, and Windows can connect to that program as soon as
something asks for the file. Each method with a file or folder path returns
`False` for it, also with the prefix `\\?\`. This also holds for
`WaitForFileToBeDeleted`.
