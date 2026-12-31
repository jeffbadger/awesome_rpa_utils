# Inspect

[Find a method](../../../CrossReference.md#resourcelockutils-inspect) · [Exact signatures](../README.md#inspect) · [All pages](README.md)

See which locks are held and by whom. These methods change nothing.

**For both methods on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- The answer is true for one moment only. To use a resource, take the lock with a method of [Acquire](Acquire.md): do not decide it from these methods.
- Tokens never appear.

**On this page:** [GetLockStatus](#getlockstatus) · [GetLocksJson](#getlocksjson)

## GetLockStatus

Reports whether a resource is held, by whom, and in how many seconds the first lease ends.

**In:** scope, resource

**Out:** held; holders, with `|` between the holders of slots; expiresInSeconds, until the first lease ends; holderCount

**Example.** An operator wants to know who has the login.

```csharp
locks.GetLockStatus(LockScope.Machine, "SAP-User-BATCH01", out bool held, out string holders, out int expiresInSeconds, out int holderCount, out string message);
if (held) Console.WriteLine(holders + " has it for at most " + expiresInSeconds + " seconds, unless it renews");
```

**Limits**

- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), the method returns `false` with a message that says so. It is then not known if the lock is held. Call again when the drive is back. One exception: when a link in the path leads to the missing drive, the folder counts as gone, and the answer is that nothing is held.
- `Machine` scope: a lease that this account cannot read shows as `(an unreadable lease)` in `holders`. When no lease can be read, `expiresInSeconds` is 1, and that is not the real time.

## GetLocksJson

Returns every held lock and slot in the scope as JSON.

**In:** scope

**Out:** locksJson, with the resource, the holder and the lease end; for the `Machine` scope also the machine, session and process of the holder

**Example.** A dashboard shows all locks of the server. For the JSON, see [Good to know](ServerBots.md#good-to-know).

```csharp
locks.GetLocksJson(LockScope.Machine, out string locksJson, out string message);
```

**Limits**

- While the drive of the lock folder is missing (a pulled USB drive, a removed drive mapping), the method returns `false` with a message that says so. It is then not known which locks are held. Call again when the drive is back. One exception: when a link in the path leads to the missing drive, the folder counts as gone, and the answer is that nothing is held.
- `Machine` scope: resource names are in lower case, as they are stored. A lease that this account cannot read has the holder `(an unreadable lease)`, and its other values are `null`.
