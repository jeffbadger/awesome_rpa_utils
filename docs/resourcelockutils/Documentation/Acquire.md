# Acquire

[Find a method](../../../CrossReference.md#resourcelockutils-acquire) · [Exact signatures](../README.md#acquire) · [All pages](README.md)

Take a lock, or one of the slots of a pool. `Try...` tries once; the other two methods wait.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, and nothing was taken.
- **A lock that is taken is a normal result:** the method returns `true`, and `acquired` is `false`.
- Keep the `token`. [`RenewLock` and `ReleaseLock`](Hold.md) need it, and they work from any thread.
- `scope` says who shares the lock: `LockScope.Process` for this Robot Runtime, `LockScope.Machine` for every robot on the machine. For `Machine`, first set up the lock folder: see [ServerBots](ServerBots.md).
- What you can give for `resource`, `holder`, `leaseSeconds`, `waitMilliseconds` and `capacity`: see [Inputs](../README.md#inputs).

**On this page:** [TryAcquireLock](#tryacquirelock) · [AcquireLock](#acquirelock) · [TryAcquireSlot](#tryacquireslot) · [AcquireSlot](#acquireslot)

## TryAcquireLock

Takes a lock on a resource now if it is free, without waiting.

**In:** scope, resource, holder, leaseSeconds

**Out:** acquired, `false` when another holder has the lock; token, for `RenewLock` and `ReleaseLock`; currentHolder, who has the lock when `acquired` is `false`

**Example.** Only one robot may use a shared workbook. When another robot has it, this robot does other work first.

```csharp
locks.TryAcquireLock(LockScope.Process, "Workbook-Q3", "Robot 1", 300, out bool acquired, out string token, out string currentHolder, out string message);
if (acquired)
{
    // use the workbook
    locks.ReleaseLock(LockScope.Process, "Workbook-Q3", token, out bool released, out message);
}
```

**Limits**

- **The lease ends after `leaseSeconds`**, also while your work still runs, and then another holder can take the lock. Choose a lease longer than the work usually takes, and call [`RenewLock`](Hold.md#renewlock) during long work. In the `Machine` scope, a holder whose process has ended frees its lock at once.
- **Use a resource name for one purpose.** While the name is held as a slot pool, this method returns `false`. When two robots start the two uses at the same instant in the `Machine` scope, this is not always caught, so give each use its own name.
- One component holds at most 1,000 locks and slots at a time. After that the method returns `false` until some are released.
- `Machine` scope: a lease file that this robot's account may not read, or that a program with the right to write holds open without sharing it, counts as held until it is 24 hours old (the longest lease). It is never taken over early. `currentHolder` is then `(an unreadable lease)`. Give every robot account read access to the folder: [`ValidateLockFolder`](SetupAndOperations.md#validatelockfolder) reports such files.

## AcquireLock

Waits up to `waitMilliseconds` for a lock on a resource, and takes it as soon as it is free.

**In:** scope, resource, holder, leaseSeconds, waitMilliseconds

**Out:** acquired, `false` when the wait ended first; token, for `RenewLock` and `ReleaseLock`; currentHolder, who has the lock when `acquired` is `false`

**Example.** The robot waits for a login at most one minute.

```csharp
locks.AcquireLock(LockScope.Machine, "SAP-User-BATCH01", "Robot 1", 300, 60000, out bool acquired, out string token, out string currentHolder, out string message);
// acquired false after one minute: currentHolder names who still has the login
```

**Limits**

- **The call blocks its thread while it waits.** Run it on an asynchronous link, so that the wait does not block the user interface.
- **The lease ends after `leaseSeconds`**, also while your work still runs, and then another holder can take the lock. Choose a lease longer than the work usually takes, and call [`RenewLock`](Hold.md#renewlock) during long work. In the `Machine` scope, a holder whose process has ended frees its lock at once.
- When the wait ends, one last attempt is made, so a resource that is free at that moment is taken. `waitMilliseconds` 0 tries exactly once.
- In the `Process` scope, a release wakes the waiting call at once. In the `Machine` scope, the call checks the lock files with growing pauses (50 ms up to 1 s), so it can notice a release about a second later.
- **There is no queue.** When several automations wait, the one that checks first after a release gets the lock.
- **Use a resource name for one purpose.** While the name is held as a slot pool, this method returns `false` at once and does not wait. When two robots start the two uses at the same instant in the `Machine` scope, this is not always caught, so give each use its own name.
- One component holds at most 1,000 locks and slots at a time. After that the method returns `false` until some are released.
- `Machine` scope: a lease file that this robot's account may not read, or that a program with the right to write holds open without sharing it, counts as held until it is 24 hours old (the longest lease). It is never taken over early. `currentHolder` is then `(an unreadable lease)`. Give every robot account read access to the folder: [`ValidateLockFolder`](SetupAndOperations.md#validatelockfolder) reports such files.

## TryAcquireSlot

Takes one of `capacity` slots on a resource now if one is free, without waiting.

**In:** scope, resource, capacity, holder, leaseSeconds

**Out:** acquired, `false` when all slots are taken; token, for `RenewLock` and `ReleaseLock`; holderCount, how many slots are taken

**Example.** An application has three licenses for all robots on the machine. For a whole pool that fills up, see [Slots](Slots.md).

```csharp
locks.TryAcquireSlot(LockScope.Machine, "CAD-License", 3, "Robot 1", 600, out bool acquired, out string token, out int holderCount, out string message);
// acquired false and holderCount 3: all three licenses are in use
```

**Limits**

- **The lease ends after `leaseSeconds`**, also while your work still runs, and then another holder can take the slot. Choose a lease longer than the work usually takes, and call [`RenewLock`](Hold.md#renewlock) during long work. In the `Machine` scope, a holder whose process has ended frees its slot at once.
- **Every caller must give the same `capacity`, and use the name only for this pool.** While the name is held with another capacity or as a lock, this method returns `false`. When two robots start the two uses at the same instant in the `Machine` scope, this is not always caught, so give each use its own name.
- One component holds at most 1,000 locks and slots at a time. After that the method returns `false` until some are released.
- `Machine` scope: a lease file that this robot's account may not read, or that a program with the right to write holds open without sharing it, counts as held until it is 24 hours old (the longest lease). It is never taken over early, and until then this robot gets no other slot of the pool either. Give every robot account read access to the folder: [`ValidateLockFolder`](SetupAndOperations.md#validatelockfolder) reports such files.

## AcquireSlot

Waits up to `waitMilliseconds` for one of `capacity` slots on a resource, and takes it as soon as one is free.

**In:** scope, resource, capacity, holder, leaseSeconds, waitMilliseconds

**Out:** acquired, `false` when the wait ended first; token, for `RenewLock` and `ReleaseLock`; holderCount, how many slots are taken

**Example.** A portal allows five sessions. The robot waits at most two minutes for one of them.

```csharp
locks.AcquireSlot(LockScope.Machine, "Portal-Sessions", 5, "Robot 1", 600, 120000, out bool acquired, out string token, out int holderCount, out string message);
```

**Limits**

- **The call blocks its thread while it waits.** Run it on an asynchronous link, so that the wait does not block the user interface.
- **The lease ends after `leaseSeconds`**, also while your work still runs, and then another holder can take the slot. Choose a lease longer than the work usually takes, and call [`RenewLock`](Hold.md#renewlock) during long work. In the `Machine` scope, a holder whose process has ended frees its slot at once.
- When the wait ends, one last attempt is made, so a slot that is free at that moment is taken. `waitMilliseconds` 0 tries exactly once.
- In the `Process` scope, a release wakes the waiting call at once. In the `Machine` scope, the call checks the lock files with growing pauses (50 ms up to 1 s), so it can notice a release about a second later.
- **There is no queue.** When several automations wait, the one that checks first after a release gets the slot.
- **Every caller must give the same `capacity`, and use the name only for this pool.** While the name is held with another capacity or as a lock, this method returns `false` at once and does not wait. When two robots start the two uses at the same instant in the `Machine` scope, this is not always caught, so give each use its own name.
- One component holds at most 1,000 locks and slots at a time. After that the method returns `false` until some are released.
- `Machine` scope: a lease file that this robot's account may not read, or that a program with the right to write holds open without sharing it, counts as held until it is 24 hours old (the longest lease). It is never taken over early, and until then this robot gets no other slot of the pool either. Give every robot account read access to the folder: [`ValidateLockFolder`](SetupAndOperations.md#validatelockfolder) reports such files.
