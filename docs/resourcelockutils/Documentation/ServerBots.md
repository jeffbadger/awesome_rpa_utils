# Server Bots: the Machine scope

With `LockScope.Machine`, every robot on the machine shares the lock, including Server Bots running as separate RDP sessions under their own
Windows accounts. Each lock is kept as small lease files in a **lock folder**.

The methods of this page, with their limits: [`ConfigureLockFolder`](SetupAndOperations.md#configurelockfolder),
[`ValidateLockFolder`](SetupAndOperations.md#validatelockfolder), [`GetLocksJson`](Inspect.md#getlocksjson).

## Setting up the lock folder (once per server)

1. **Make a folder that only the robot accounts can write to.** An administrator does this, for example for `D:\RobotLocks` and the group
   `CONTOSO\RPA-Robots`. Use a new, empty folder:

   ```text
   mkdir D:\RobotLocks
   icacls D:\RobotLocks /inheritance:r /grant:r *S-1-5-18:(OI)(CI)F *S-1-5-32-544:(OI)(CI)F "CONTOSO\RPA-Robots:(OI)(CI)M"
   ```

   `/inheritance:r` removes the rights that come from the folder above, such as those of all users. The two numbers are SYSTEM and
   Administrators, in every language of Windows. See [Who can write to the folder](#who-can-write-to-the-folder) for the reason.

   The default folder, `C:\ProgramData\AwesomeRpaUtils\Locks`, is created when first used and works without setup. Use it only where you trust
   every account of the machine: by default, each of them can create files there. On hardened servers ProgramData may not be writable by
   robot accounts, and by default one account cannot delete another's files there (each robot cleans up only its own old files).

   The minimum every robot account needs is to **list the folder, read its files, create files and write to the files it creates** (renewing and releasing a lock rewrite its file). No robot ever needs to delete or
   rename another robot's files; Modify only lets any robot clean up old ones.

   A robot account without the right to list the folder (for example one that is not in the robots' group) gets `False` with "cannot list the
   lock folder" from every `Machine`-scope call, and no lock. Run `ValidateLockFolder` under that account.
2. **Point every robot at it.** Call `ConfigureLockFolder("D:\RobotLocks")` when the automation starts. Every robot that shares a lock must use
   the same folder. Network paths are not supported.
3. **Check it under each robot account.** `ValidateLockFolder` tries every step the Machine scope needs on a probe file and reports:

```json
{
  "folder": "D:\\RobotLocks", "usable": true, "folderCreated": false,
  "canOpenFolder": true, "canList": true, "canCreate": true, "canReadOwn": true, "canRewriteOwn": true, "canDeleteOwn": true,
  "leaseFiles": 12, "unreadableByThisAccount": 0, "openInAnotherProgram": 0, "damaged": 0, "cleanupOfOtherRobotsFiles": "yes",
  "rightsChecked": true, "owner": "BUILTIN\\Administrators", "broadAccess": [], "linkInPath": false, "driveType": "Fixed", "fileSystem": "NTFS",
  "warnings": [], "atHighestNumber": 0
}
```

   `usable` True means locks can be taken. Each problem comes with a plain-language warning saying what to grant or change. A warning does
   not change `usable`: on the default folder, `usable` is True and a warning says that all users can create files there.

   - `broadAccess` lists the groups with accounts that are not robots (such as Users or Everyone) that can write to the folder, for example
     `{ "account": "BUILTIN\\Users", "rights": "create files, create folders" }`. It shows the entries of the access list, not the effective
     rights, and it does not judge other groups and single accounts: check those yourself. A broad group that can only read the lease files
     is not in this list: it gets a warning of its own.
   - `atHighestNumber` counts the locks and slots that nobody can take, because a lease file has the highest possible number. See
     [Who can write to the folder](#who-can-write-to-the-folder) for what to do.
   - `owner` is the owner of the folder. The owner can always change the rights. There is a warning when it is not an administrator, SYSTEM or
     the account that runs the check.
   - To test the right to clean up, the check deletes at most one old lease file of another robot, one that any robot may delete already.

## Who can write to the folder

**The rights of the folder protect the locks.** The component cannot tell a lease file of a robot from one that another program made.

- An account that can **create files or folders** in the lock folder can free a lock that a robot holds. Two robots then use the resource at the
  same time, and the first one learns it only at its next `RenewLock` or `ReleaseLock`. Such an account can also block a lock.
- An account that can only **read** the folder can see who holds what, and the tokens in the lease files. It cannot free a lock at once. It can keep
  a lease file open: the robot then cannot renew or release that lock (`RenewLock` and `ReleaseLock` return `False`), and the lock is **free when
  its lease ends**. A second robot can then get it while the first one still runs; the first one learns it from its failed `RenewLock`. (Tested on
  Windows 11, build 26300; older versions of Windows were not tested. A program that may **write** to the file holds the lock for up to 24 hours
  instead, also a released one: see the note below.) When `RenewLock` fails with a message, call it again before the lease ends, and stop using
  the resource when the lease ends without a renewal. `ValidateLockFolder` warns when a broad group can read the files. The command above gives
  no other account the right to read.
  - A token is of no use without the right to change the lease file: the component renews and releases a lock by changing that file with the
    rights of its own account.
- With **Modify**, the robot accounts can also change each other's lease files. Put only robots that trust each other in one group, and use
  one folder for each group.
- A forged or damaged file never makes the component change an existing file outside the folder. It stops counting 48 hours after it was
  written at the latest.
  - One exception: a file with the highest possible number (such as `sap.0.999999999999999999.lease`). An acquire then fails with a message,
    and `ValidateLockFolder` counts the lock in `atHighestNumber`. An administrator must delete the lease files of that resource, while no
    robot uses it. Then remove the right to create files from the accounts that are not robots.

## What happens when a robot crashes or hangs

- **The robot's process ends** (a crash, a killed runtime, a logged-off session): its locks are free **at once**, without waiting for the lease,
  also for robots under other Windows accounts: whether a process ID still exists can be checked across accounts.
  - Each lease file also records the holder's exact process start time, so a later process that reuses the same ID is not mistaken for the
    holder. Telling them apart needs the right to inspect that process; if the ID has already been reused by a process this account may not
    inspect (typically another account's), the lock is free when its lease ends instead.
- **The robot hangs** but its process is still running: its locks are free when the lease ends. Keep leases short and renew them during long
  work (see [CrossThread](CrossThread.md)).
- A running holder is never taken over early, whether or not this account may inspect its process.

## Good to know

- Lease times are wall-clock UTC, because several processes must agree on them. Do not move a server's clock while robots hold locks.
- Each lock or slot is a chain of small lease files, `<resource>.<slot>.<generation>.lease`, in the lock folder. A file records the holder, the
  lease end, and the holder's machine, session, process and process start time. Nothing ever deletes or renames another robot's current lease;
  deleting old ones is optional cleanup.
- A lease file this account cannot read counts as held for up to 24 hours (the longest lease), and is never taken over early. Give every robot account read access: `ValidateLockFolder` reports such files.
- A lease file that another program **with the right to write** holds open without sharing it counts as held in the same way. A program that can
  only read the file does not make it count as held, but it stops the renewal and release of its lock (see
  [Who can write to the folder](#who-can-write-to-the-folder)). Exclude the folder from backup and scan programs. `RenewLock` and `ReleaseLock` return `False` with a message meanwhile; the lease is not lost by that, so call again. Disposing the component also releases it, if the file is free by then.
- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), `RenewLock`, `ReleaseLock`, `GetLockStatus`,
  `GetLocksJson` and `ForceReleaseLock` return `False` with a message that says so. The component still knows its leases, so call again when
  the drive is back. A lease still ends at its time. A link in the path that leads to a missing drive still counts as a folder that is gone:
  the leases in it then count as lost.
- Old lease files are deleted once the file that replaced them is 5 minutes old, so a lock taken very often leaves up to one small file per
  acquisition from the last 5 minutes (about 300 files for a lock taken every second).
- `RenewLock` and `ReleaseLock` work in the folder a lock was taken in, even after `ConfigureLockFolder` changed the folder.
- `GetLocksJson(LockScope.Machine)` shows every held lock with its holder's machine, session and process, for dashboards and troubleshooting:

```json
{
  "scope": "Machine",
  "locks": [
    { "resource": "sap-user-batch01", "kind": "Lock", "capacity": 1,
      "holders": [ { "holder": "MyServer_3", "expiresInSeconds": 241, "machine": "MYSERVER", "sessionId": 4, "processId": 7312 } ] }
  ]
}
```

  Resource names are shown in lower case, as they are stored. Tokens never appear.
