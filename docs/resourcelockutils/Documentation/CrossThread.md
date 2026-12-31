# Releasing from another thread

Robot Studio's `Lock` component (`RequestLock`/`ReleaseLock`) can only be released by the thread that took it. Automations hop threads: an
asynchronous link, an adapter or web event, a `ParallelProcess` branch or a Catch path may run on another thread, and a release there fails and
leaves the lock held.

In `ResourceLockUtils` a lock belongs to its **token**, not to a thread:

- The acquire call returns `token`. Store it in a string variable or pass it on a data link.
- `RenewLock` and `ReleaseLock` need the token and work from **any thread** and any component instance in the same Robot Runtime.
- Without the token, a lock is released only by:
  - disposing the component instance that acquired it, which releases every lock and slot it still holds (for example when the Robot Runtime
    shuts down);
  - in the `Machine` scope, the holder's process ending (see [ServerBots](ServerBots.md));
  - `ForceReleaseLock`, an operator's tool;
  - the lease ending.

```text
Event A (adapter thread):   TryAcquireLock(Process, "Workbook-Q3", "Robot 1", 120) → store token in a variable
Event B (asynchronous link): ReleaseLock(Process, "Workbook-Q3", token)              → released True
```

## Renewing

A lease ends after `leaseSeconds` unless it is renewed. For long work, renew between steps:

- `RenewLock(scope, resource, token, leaseSeconds)` sets the lease to `leaseSeconds` from now and returns `renewed` True with
  `expiresInSeconds`.
- When a method itself returns `False`, the lease may still be held: call again before the lease ends. Only `True` with `renewed` or `released`
  False means that the lease is lost.
- What to do then, and when it happens: see the limits of [`RenewLock`](Hold.md#renewlock) and [`ReleaseLock`](Hold.md#releaselock).

## Waiting

- [`TryAcquireLock`](Acquire.md#tryacquirelock) tries once. [`AcquireLock`](Acquire.md#acquirelock) waits up to `waitMilliseconds` and takes the lock as soon as it is free. In the `Process` scope a
  release wakes the waiter at once; in the `Machine` scope the lock files are checked with growing pauses (50 ms up to 1 s), so after a long
  wait a release may take up to about a second to be noticed (see [Limits](Limits.md#measured-cost)).
- When the wait ends, one last attempt is made, so `waitMilliseconds` 0 is a single attempt, like `TryAcquireLock`.
- There is no queue: when several automations wait, whichever checks first after a release wins. For ordered work, use `LocalQueueUtils`.
- Disposing the component ends its own waits and releases every lock it still holds. In the `Process` scope a wait ends at once; in the
  `Machine` scope it ends at the next check of the lock files, after up to about a second.
