# Hold

[Find a method](../../../CrossReference.md#resourcelockutils-hold) · [Exact signatures](../README.md#hold) · [All pages](README.md)

Keep a lock or a slot longer, or give it back. Both methods work from any thread that has the token.

> [!WARNING]
> **`false` from these methods does not mean that the lock is lost.** It means that the call could not be done, and the lease may still be held. Only `true` with `renewed` or `released` = `false` means that the lease is lost.

**For both methods on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- Give the same `scope` and `resource` as in the acquire call, and the `token` exactly as you got it.

**On this page:** [RenewLock](#renewlock) · [ReleaseLock](#releaselock)

## RenewLock

Extends a held lock or slot to `leaseSeconds` from now.

**In:** scope, resource, token, leaseSeconds

**Out:** renewed, `false` when the lease was already lost; expiresInSeconds, how long the lease now lasts

**Example.** The robot renews its lock between two steps of long work.

```csharp
locks.TryAcquireLock(LockScope.Machine, "SAP-User-BATCH01", "Robot 1", 300, out bool acquired, out string token, out string currentHolder, out string message);
// step 1
bool ok = locks.RenewLock(LockScope.Machine, "SAP-User-BATCH01", token, 300, out bool renewed, out int expiresInSeconds, out message);
if (ok && !renewed)
{
    // the lock is lost: stop using the login
}
else if (!ok)
{
    // not known: call RenewLock again before the lease ends
}
```

**Limits**

- **`true` with `renewed` = `false` means that the lease was already lost:** it expired, it was released or forced, or another holder took it over. Stop using the resource, because another holder may already have it.
- **`false` does not say that the lease is lost.** In the `Machine` scope this happens while another program, such as a scan, has the lease file open. The component still knows the lease, so call again before the lease ends. Stop using the resource when the lease ends without a renewal.
- A program that can only read the lease file stops the renewal in the same way, but the lock is free when its lease ends. Another robot can then get it while this one still runs. See [Who can write to the folder](ServerBots.md#who-can-write-to-the-folder).
- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), the method returns `false` with a message that says so. The component still knows its leases, so call again when the drive is back. A lease still ends at its time. One exception: when a link in the path leads to the missing drive, the folder counts as gone and the lease as lost.
- It works in the folder that the lease was taken in, even after [`ConfigureLockFolder`](SetupAndOperations.md#configurelockfolder) changed the folder.
- With the token of another resource, `renewed` is `false` too. That is a mistake in the call: the lease of that token goes on.

## ReleaseLock

Releases a lock or slot, so that the next holder can take it.

**In:** scope, resource, token

**Out:** released, `false` when the lease was already lost

**Example.** The lock was taken in one event, and an asynchronous link releases it. Robot Studio has no `finally`, so release the lock also on the Catch path: see [QuickStart](QuickStart.md#wiring-it-in-robot-studio).

```csharp
locks.TryAcquireLock(LockScope.Process, "Workbook-Q3", "Robot 1", 120, out bool acquired, out string token, out string currentHolder, out string message);
// later, on another thread
bool ok = locks.ReleaseLock(LockScope.Process, "Workbook-Q3", token, out bool released, out message);
// ok true, released true: the workbook is free
```

**Limits**

- **`true` with `released` = `false` means that the lease was already lost:** it expired, it was released or forced, or another holder took it over. Your work may have overlapped with the work of another holder, so check that item.
- **`false` does not say that the lease is lost, and the lock may still be held.** In the `Machine` scope this happens while another program, such as a scan, has the lease file open. The component still knows the lease, so call again. Disposing the component also releases it, if the file is free by then.
- A program that can only read the lease file stops the release in the same way, but the lock is free when its lease ends. See [Who can write to the folder](ServerBots.md#who-can-write-to-the-folder).
- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), the method returns `false` with a message that says so. The component still knows its leases, so call again when the drive is back. A lease still ends at its time. One exception: when a link in the path leads to the missing drive, the folder counts as gone and the lease as lost.
- It works in the folder that the lease was taken in, even after [`ConfigureLockFolder`](SetupAndOperations.md#configurelockfolder) changed the folder.
- With the token of another resource, `released` is `false` too. That is a mistake in the call: the lease of that token goes on.
