# Actions

## Move a completed file into place

```csharp
fw.AtomicMoveFile(
    sourcePath: @"C:\Processing\report.tmp",
    destinationPath: @"C:\Output\report.pdf",
    overwrite: false,
    out string message);
```

Remember: this is only truly atomic when `sourcePath` and `destinationPath`
are on the same volume - a cross-volume move falls back to a non-atomic
copy-then-delete.

## Replace an existing file, keeping a backup

```csharp
// Requires destinationPath to already exist, unlike AtomicMoveFile.
// Windows-only behavior - throws PlatformNotSupportedException (reported
// as a failure, never an unhandled throw) on non-Windows.
fw.ReplaceFile(
    sourcePath: @"C:\Staging\prices-new.csv",
    destinationPath: @"C:\Live\prices.csv",
    backupPath: @"C:\Live\prices.csv.bak",
    out string message);
```

## Claim a work file for exclusive processing

The pattern for multiple robot instances pulling from the same inbox
without double-processing a file:

```csharp
bool claimed = fw.ClaimFile(
    sourcePath: @"C:\Inbox\order-4821.xml",
    inProgressDirectoryPath: @"C:\InProgress",
    out string claimedPath,
    out string message);

if (!claimed)
{
    // Either a real failure, or - just as likely - another robot instance
    // already claimed this exact file a moment earlier. Move on to the
    // next candidate rather than retrying this one.
    return;
}

// claimedPath now points at the file's new location under InProgress -
// process it there, then AtomicMoveFile it to a Done/Failed directory
// when finished.
```

`ClaimFile` never overwrites or auto-renames on a destination collision -
that collision is the whole point, since it's what makes two robot
instances racing for the same file safe.

The file appears in `C:\InProgress` only when its copy is complete, so a
robot that watches that folder never sees a half-written file.

One failure is different: `claimed` is `false` but `claimedPath` is set.
The copy is complete, but the original could not be deleted (such as a
read-only file). `ClaimFile` then keeps the `order-4821.xml.claiming`
lock file, so no other robot claims the original again. Process the copy,
then delete the original and the lock file (or raise it to an operator).

### After a crash

A robot that crashed during a claim leaves `order-4821.xml.claiming` in the
inbox. The next `ClaimFile` call takes this lock over by itself when nothing
was published. If it does not, its message names the lock file. To find the
locks that are left:

```csharp
// .claiming files are hidden from all other patterns.
fw.GetDirectoryListingJson(@"C:\Inbox", "*.claiming", false, out string json, out string message);
```

For a lock that contains `copied`, look in the in-progress folder first. If the
copy is there, delete the original and then the lock file. If it is not, delete
only the lock file.
