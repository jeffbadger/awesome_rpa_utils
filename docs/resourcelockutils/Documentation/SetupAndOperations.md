# Setup and operations

[Find a method](../../../CrossReference.md#resourcelockutils-setup-and-operations) · [Exact signatures](../README.md#setup-and-operations) · [All pages](README.md)

Choose and check the lock folder of the `Machine` scope, and free a lock whose holder is gone.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- For the setup of a server, step by step, see [ServerBots](ServerBots.md#setting-up-the-lock-folder-once-per-server).

**On this page:** [ForceReleaseLock](#forcereleaselock) · [ConfigureLockFolder](#configurelockfolder) · [ValidateLockFolder](#validatelockfolder)

## ForceReleaseLock

Releases a resource whatever holds it, for an operator who knows that the holder is gone.

**In:** scope, resource, confirmForceRelease

**Out:** releasedCount, how many holders lost their lease

**Example.** A robot hangs. The operator has stopped its work, and does not want to wait until the lease ends.

```csharp
locks.ForceReleaseLock(LockScope.Machine, "SAP-User-BATCH01", true, out int releasedCount, out string message);
```

**Limits**

- **It does not stop the holder.** If the holder still works, two robots can use the resource at the same time. The first one learns it only at its next `RenewLock` or `ReleaseLock`. Use it only when you know that the holder is gone.
- `confirmForceRelease` must be `true`. Otherwise the method returns `false` and releases nothing.
- For a slot pool, all holders lose their slots, not only one.
- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), the method returns `false` with a message that says so. Call again when the drive is back. One exception: when a link in the path leads to the missing drive, the folder counts as gone, and `releasedCount` is 0.
- It cannot free a lock that [`ValidateLockFolder`](#validatelockfolder) counts in `atHighestNumber`. An administrator must delete those files: see [Who can write to the folder](ServerBots.md#who-can-write-to-the-folder).

## ConfigureLockFolder

Sets the folder that holds the `Machine` scope locks for this component.

**In:** folderPath, an absolute local path, or empty for the default (`ProgramData\AwesomeRpaUtils\Locks`)

**Out:** nothing besides the result and `message`

**Example.** Each robot does this when its automation starts.

```csharp
locks.ConfigureLockFolder(@"D:\RobotLocks", out string message);
```

**Limits**

- **The rights of the lock folder protect the locks.** An account that can create files in it can free or block a lock with a forged lease file. The default folder lets every user of the machine create files: use it only where you trust all of them. Otherwise use a folder that only the robot accounts can write to: see [Who can write to the folder](ServerBots.md#who-can-write-to-the-folder).
- **Every robot that shares locks must use the same folder.** Robots with different folders do not see each other's locks, and two of them can use one resource.
- The setting is for this component only, and it is not saved. Another component uses the default folder until you call this method on it too.
- Network paths are not supported. A path has at most 200 characters.
- It checks only the text of the path, not the folder. Use [`ValidateLockFolder`](#validatelockfolder) for that. A missing folder is created when a lock is taken.
- Locks that you hold already stay in the old folder. `RenewLock` and `ReleaseLock` still work there, but the other methods look only in the new folder.

## ValidateLockFolder

Checks if this robot can use the lock folder of the `Machine` scope, and reports what is not safe.

**In:** nothing

**Out:** usable, `true` when locks can be taken; reportJson, the result of each step and a warning for each problem

**Example.** When you set up a server, run this once under each robot account.

```csharp
locks.ConfigureLockFolder(@"D:\RobotLocks", out string message);
locks.ValidateLockFolder(out bool usable, out string reportJson, out message);
// read the "warnings" in reportJson, also when usable is true
```

It creates the folder if needed. On a probe file that locks ignore, it tries every step that the `Machine` scope needs: list the folder, create a file, read it back, rewrite it in place, delete it. `usable` is `true` when every step except the delete works.

`reportJson` has:

- the result of each step, and a warning in plain language for each problem
- the number of lease files, how many this account cannot read, how many another program holds open, and how many are damaged (not a valid lease, and too old to be still being written)
- how many locks and slots are blocked by a forged file with the highest number
- if this account can clean up old files of other robots: `yes`, `no` or `untested`
- the owner of the folder, the broad groups (such as Users) that can write to it, a link in its path, and the drive

For an example of the report and the meaning of its fields, see [ServerBots](ServerBots.md#setting-up-the-lock-folder-once-per-server).

**Limits**

- **`usable` = `true` does not mean that the locks are safe.** The rights of the folder protect the locks: an account that can create files in it can free or block a lock. The report gives a warning when a broad group can write to the folder or only read the lease files, for the owner, for a link in the path and for the drive. These warnings do not change `usable`.
- Run it under each robot account: the result is only about the account that runs it. An account without the right to list the folder gets no lock.
- To test the cleanup, it deletes at most one old lease file, one that any robot may delete already.
- Damaged files are reported, and never moved or deleted. They are superseded automatically, and an administrator may remove them.
