# Actions

[Find a method](../../../CrossReference.md#sessionutils-actions) · [Exact signatures](../README.md#actions) · [All pages](README.md)

Locking the workstation, and disconnecting a session.

> [!WARNING]
> **`true` from both methods means that Windows accepted the request, not
> that it happened.** Windows locks the screen a moment later, and a session
> takes a moment to disconnect. Poll or wait afterwards.

**For every method on this page**

- The result is `true` or `false`, and `message` says why when a call fails.
- Every method here is a deliberate, explicitly-named action - none of them
  trigger ambiently as a side effect of a query method.

**On this page:** [LockWorkstation](#lockworkstation) · [DisconnectSession, DisconnectCurrentSession](#disconnectsession-disconnectcurrentsession)

## LockWorkstation

Locks the workstation, from the calling process's own interactive session.

**In:** nothing

**Out:** message

**Example.** The final step of a run on an attended machine: lock the
screen, and make sure the screen is locked before it ends.

```csharp
if (session.LockWorkstation(out string message))
{
    // Windows accepted the request. This ends the CALLING session's own
    // desktop interaction - any later step in this same automation run that
    // needs the desktop will fail until someone unlocks it again. Only call
    // this as a deliberate final step, or from a session you don't need back
    // right away.
}
bool locked = false;
for (int i = 0; i < 40 && !locked; i++)
{
    locked = session.IsWorkstationLocked(out bool querySucceeded, out string lockMessage);
    if (!locked) Thread.Sleep(250);
}
// Still false after 10 seconds: treat the screen as open.
```

**Limits**

- **`true` means that Windows accepted the request, not that the screen is
  locked yet.** Windows locks the screen a moment after the call. If the
  screen must be locked before you go on, ask until it is, as in the example,
  or wait with [IsWorkstationLocked](DesktopAndLock.md#isworkstationlocked-isworkstationlockedsimple).
- It only works from the calling process's own interactive session - it
  cannot lock a different session, and it fails outright from a non-interactive
  service session (there is no desktop to lock).
- Once the screen is locked, the desktop interaction of this session has
  ended for the rest of the run: later steps that need the desktop fail until
  somebody unlocks it again.

## DisconnectSession, DisconnectCurrentSession

- `DisconnectSession`: Disconnects a session by its ID - not a logoff - and
  never Session 0.
- `DisconnectCurrentSession`: Disconnects the calling process's own session,
  after reading it itself.

**In:** sessionId (only `DisconnectSession`)

**Out:** message

**Example.** The ID of a session can belong to another person after a
restart, so the automation reads the user again directly before the call, and
disconnects only the person it means.

```csharp
// Disconnect the calling process's own session - not logoff:
session.DisconnectCurrentSession(out string message);

// sessionId comes from EnumerateSessionsJson; expectedUser and expectedDomain are the person you mean.
if (session.GetSessionUser(sessionId, out string userName, out string domainName, out string userMessage)
    && string.Equals(userName, expectedUser, StringComparison.OrdinalIgnoreCase)
    && string.Equals(domainName, expectedDomain, StringComparison.OrdinalIgnoreCase))
{
    session.DisconnectSession(sessionId, out string disconnectMessage);
}
```

A very short time stays between the check and the call. This component cannot
close it, so keep the two steps directly after each other.

**Limits**

- `DisconnectSession`: **Before you disconnect another session, read its user
  again.** After a restart, the session IDs start again from the beginning.
  An ID from a file or a queue can then belong to somebody else. In a test on
  Windows 11, the ID of an ended session was not used again before a restart,
  but do not rely on that: see [GetSessionUser](State.md#getcurrentsessionuser-getsessionuser).
- **`true` means that Windows accepted the request, not that the session
  is disconnected.** The method does not wait until the session is
  disconnected. Use [WaitForSessionConnectState](Wait.md#waitforsessionconnectstate-waitforsessionconnectstatesimple)
  for that.
- `DisconnectSession`: Session 0 (the Windows services) is refused, with a
  message. `0` is also what a failed lookup leaves in `sessionId`, so an ID
  of 0 is never disconnected.
- `DisconnectCurrentSession`: fails in Session 0 (a Windows service), because
  there is no interactive session to disconnect.
- `DisconnectSession`: Disconnecting a session other than your own typically
  requires administrator rights (or `SeTcbPrivilege`) and will fail with an
  access-denied message otherwise, also for an administrator whose program
  was not started "as administrator". Disconnecting your own session needs no
  special privilege.
- This disconnects the session only - it does not log the user off, and
  there is no destructive counterpart in this component.
