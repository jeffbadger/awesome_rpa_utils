# Identity

[Find a method](../../../CrossReference.md#sessionutils-identity) · [Exact signatures](../README.md#identity) · [All pages](README.md)

Who this process is in Windows: its session ID, on the console or over Remote
Desktop, its kind, and Session 0.

> [!WARNING]
> **`GetCurrentSessionId` and `GetActiveConsoleSessionId` answer two different
> questions.** The session the calling process is actually in is not always the
> session attached to the physical console: for a bot running over RDP
> `GetActiveConsoleSessionId` is a different session entirely,
> and conflating the two gives the wrong answer.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says what it
  was: a "no", or a failed lookup or check. The limits of each method say
  which of the two it was.
- An answer says how Windows saw this process at that one moment. It can
  change right after the call.

**On this page:** [GetCurrentSessionId, GetActiveConsoleSessionId](#getcurrentsessionid-getactiveconsolesessionid) · [IsCurrentSessionOnConsole](#iscurrentsessiononconsole) · [GetCurrentSessionKind](#getcurrentsessionkind) · [IsRunningAsServiceSession](#isrunningasservicesession)

## GetCurrentSessionId, GetActiveConsoleSessionId

- `GetCurrentSessionId`: Gets the ID of the session that the calling process
  actually runs in.
- `GetActiveConsoleSessionId`: Gets the ID of the session that is attached to
  the machine's physical console right now.

**In:** nothing

**Out:** sessionId

**Example.** Before a bot acts on what it sees, it finds out where it is: a
bot over RDP is not in the console session, so the two IDs are not the same.

```csharp
session.GetCurrentSessionId(out int currentSessionId, out string currentMessage);       // the session this process is in
session.GetActiveConsoleSessionId(out int consoleSessionId, out string consoleMessage); // the session on the physical console
bool couldAskBoth = currentMessage == null && consoleMessage == null;
bool botIsOnConsole = couldAskBoth && currentSessionId == consoleSessionId;
```

**Limits**

- `GetCurrentSessionId`, `GetActiveConsoleSessionId`: **these answer two
  different questions.** The first reads the session from the process ID; the
  second is the separate method for the console question.
  `GetCurrentSessionId` is not a way to read the console session:
  for a bot over RDP it answers a different question.
- A failed lookup leaves `sessionId` 0, and 0 is a valid session ID. Use
  `sessionId` only when the result is `true`.
- `GetActiveConsoleSessionId`: returns `false` when no session is attached to
  the physical console at that moment. That is a normal case, not an error:
  nobody is signed in on the console.

## IsCurrentSessionOnConsole

Tells if the calling process runs in the session that is attached to the
physical console.

**In:** nothing

**Out:** message

**Example.** The automation refuses to lock or unlock the screen when it is
not on the console, because the console is somebody else's session then.

```csharp
bool onConsole = session.IsCurrentSessionOnConsole(out string message);
// `false` with a message for any RDP session, also the active one.
```

**Limits**

- **`false` has a `message` both for "not on the console" and for a failed
  check.** It compares the two session IDs, so it also returns `false` when
  one of the two lookups failed. [The two ID methods above](#getcurrentsessionid-getactiveconsolesessionid) tell them apart.

## GetCurrentSessionKind

Gets the kind of the calling process's session: `Console`, `Rdp`, `Service`
(Session 0), `Other` or `Unknown`.

**In:** nothing

**Out:** kind

**Example.** The bot behaves differently on a desktop that can disconnect
under it (RDP), on Session 0 with no desktop at all, and on the console.

```csharp
if (session.GetCurrentSessionKind(out SessionKind kind, out string message))
{
    switch (kind)
    {
        case SessionKind.Console:
            // Physical console logon.
            break;
        case SessionKind.Unknown:
            // Disconnected with protocol 0, whether console or Remote Desktop.
            // Find disconnected sessions by connect state alone.
            break;
        case SessionKind.Rdp:
            // Remote Desktop - a disconnect (see State.md) can interrupt UI automation.
            break;
        case SessionKind.Service:
            // Session 0 - see IsRunningAsServiceSession below.
            break;
    }
}
```

**Limits**

- **`true` with `Unknown` does not say which protocol the session had: it can
  be a disconnected console or Remote Desktop session.** Windows reports
  protocol 0 for both. Find disconnected sessions by connect state alone: see
  [The kind of a disconnected session](State.md#the-kind-of-a-disconnected-session)
  on [State](State.md).
- Use `kind` only when the result is `true`: after a failure it is `Console`,
  the value 0.
- Session 0 is always `Service`.

## IsRunningAsServiceSession

Tells if the calling process runs in Session 0, the isolated session of the
Windows services, which has no interactive desktop at all.

**In:** nothing

**Out:** message

**Example.** The single most common unattended-automation failure this
component targets: a bot running as a plain Windows service - fail fast
instead of a confusing UI-automation timeout.

```csharp
if (session.IsRunningAsServiceSession(out string message))
{
    // This automation cannot interact with any desktop at all - fail fast
    // with a clear diagnosis instead of a confusing UI-automation timeout.
    throw new InvalidOperationException("Cannot run desktop automation from a Windows service (Session 0).");
}
```

**Limits**

- **`false` has a `message` both for "not Session 0" and for a failed
  check.** The method reads the session ID first; when that lookup fails, it
  cannot answer.
