# State

[Find a method](../../../CrossReference.md#sessionutils-state) · [Exact signatures](../README.md#state) · [All pages](README.md)

Connect state, logged-on user, and enumerating every session of the machine.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says what it
  was: a "no", or a failed lookup or check. The limits of each method say
  which of the two it was.
- An answer is about the one moment of the query: a session can disconnect
  directly after the call.

**On this page:** [GetSessionKind](#getsessionkind) · [GetCurrentSessionConnectState, GetSessionConnectState](#getcurrentsessionconnectstate-getsessionconnectstate) · [IsCurrentSessionDisconnected, IsSessionDisconnected](#iscurrentsessiondisconnected-issessiondisconnected) · [GetCurrentSessionUser, GetSessionUser](#getcurrentsessionuser-getsessionuser) · [EnumerateSessionsJson](#enumeratesessionsjson)

## GetSessionKind

Gets the kind of a session by its ID: `Console`, `Rdp`, `Service` (Session 0),
`Other` or `Unknown`.

**In:** sessionId

**Out:** kind

**Example.** The automation walks the session list and treats each kind in
its own way; Session 0 has no desktop at all.

```csharp
if (session.GetSessionKind(sessionId, out SessionKind kind, out string message)
    && kind == SessionKind.Service)
{
    // Session 0: no interactive desktop, whatever the connect state says.
}
```

**Limits**

- **`true` with `Unknown` does not say which protocol the session had: it can
  be a disconnected console or Remote Desktop session.** Windows reports
  protocol 0 for both. Find disconnected sessions by connect state alone: see
  [The kind of a disconnected session](#the-kind-of-a-disconnected-session)
  below.
- It returns `false` when a session with that ID does not exist, or when a
  lookup failed: `message` says what.
- Use `kind` only when the result is `true`: after a failure it is `Console`,
  the value 0.
- Session 0 is always `Service`.

## The kind of a disconnected session

**Find disconnected sessions by connect state alone** (`Disconnected`, number `4`).
Windows 11 reports protocol 0 for both disconnected Remote Desktop and disconnected
console sessions. For either one, `GetSessionKind` and `GetCurrentSessionKind` return
`true` with `Unknown` and a null message. The list also shows `Unknown`.
Session 0 stays `Service`, and protocol 2 still means `Rdp`.

At the start of a disconnect, a session was `Console`, `Active` and not locked for
0.2 to 0.3 seconds. Do not act on one single answer about a session that can be
disconnected at any time.

## GetCurrentSessionConnectState, GetSessionConnectState

- `GetCurrentSessionConnectState`: Gets the connect state of the calling
  process's own session, such as `Active` or `Disconnected`.
- `GetSessionConnectState`: Gets the connect state of a session by its ID.

**In:** sessionId (only `GetSessionConnectState`)

**Out:** state

**Example.** The automation checks whether the RDP session of a robot is
still connected before it starts desktop steps.

```csharp
session.GetCurrentSessionConnectState(out SessionConnectState ownState, out string message);
if (session.GetSessionConnectState(sessionId, out SessionConnectState state, out string connectMessage)
    && state == SessionConnectState.Disconnected) { /* the RDP client is gone */ }
```

**Limits**

- Use `state` only when the result is `true`: after a failure it is `Active`,
  the value 0 - one of the values with a meaning. [EnumerateSessionsJson](#enumeratesessionsjson)
  and the `IsSessionDisconnected` methods below save you that check.
- `GetSessionConnectState`: returns `false` when a session with that ID does
  not exist, or when the query failed: `message` says what.

## IsCurrentSessionDisconnected, IsSessionDisconnected

- `IsCurrentSessionDisconnected`: Tells if the calling process's own session
  is disconnected - the state that a Remote Desktop disconnect leaves.
- `IsSessionDisconnected`: Tells if a session by ID is disconnected.

**In:** sessionId (only `IsSessionDisconnected`)

**Out:** message

**Example.** UI automation against a disconnected session sends input
nowhere: check before each desktop step.

```csharp
if (session.IsCurrentSessionDisconnected(out string message))
{
    // The RDP client disconnected but the session is still running - UI
    // automation against the visible desktop will not work in this state.
}
bool disconnected = session.IsSessionDisconnected(sessionId, out string disconnectMessage);
```

**Limits**

- **`false` has a `message` both for "not disconnected" and for a failed
  check.** Each reads the connect state first; when that fails, it cannot
  answer. To tell the two apart, read [the connect state](#getcurrentsessionconnectstate-getsessionconnectstate) yourself.

## GetCurrentSessionUser, GetSessionUser

- `GetCurrentSessionUser`: Gets the logged-on user and domain of the calling
  process's own session.
- `GetSessionUser`: Gets the logged-on user and domain of a session by its ID.

**In:** sessionId (only `GetSessionUser`)

**Out:** userName, domainName

**Example.** After the check in
[Actions](Actions.md#disconnectsession-disconnectcurrentsession), this is how
a bot proves that a session ID is still the person it means.

```csharp
if (session.GetCurrentSessionUser(out string userName, out string domainName, out string message))
{
    // userName/domainName are empty strings, not a failure, for a session
    // with no logged-on user (e.g. the Session 0 service session).
}
bool isTheSamePerson = session.GetSessionUser(sessionId, out string againUser, out string againDomain, out string userMessage)
    && string.Equals(againUser, expectedUser, StringComparison.OrdinalIgnoreCase)
    && string.Equals(againDomain, expectedDomain, StringComparison.OrdinalIgnoreCase);
```

**Limits**

- `GetSessionUser`: **the methods of this group give the user names and
  domains of other people on the machine.** Write them only where you need
  them: not to logs, queues or e-mails without a reason.
- Both clear `userName` and `domainName` to `null` on failure: use them only
  when the result is `true`. An empty text is a success and means that nobody
  is logged on (Session 0, for example). Missing, short or unterminated name
  data counts as a failure.

## EnumerateSessionsJson

Enumerates every session of the machine as a JSON array, optionally filtered
by connect state, with each session's ID, name, state, user and domain, and
its kind.

**In:** [connectStateFilter] - comma-separated connect state names or
defined numbers, such as `"Active,Disconnected"`; nothing for every session

**Out:** json

**Example.** The automation lists every disconnected session of a shared
host, to decide whether to reconnect or clean one up.

```csharp
// Every session, unfiltered:
session.EnumerateSessionsJson(connectStateFilter: null, out string allSessionsJson, out string message);

// Only active and disconnected sessions:
session.EnumerateSessionsJson("Active,Disconnected", out string filteredJson, out string filterMessage);
```

The filter takes names or defined numbers: `4` matches `Disconnected`. A
number that Windows does not know, such as `99` or `-1`, returns `false` with
a message.

Each entry in the returned JSON array has the shape:

```json
{
  "SessionId": 2,
  "WinStationName": "RDP-Tcp#0",
  "ConnectState": 0,
  "ConnectStateName": "Active",
  "UserName": "jdoe",
  "DomainName": "CONTOSO",
  "Kind": 1,
  "KindName": "Rdp"
}
```

`ConnectState` and `Kind` are numbers:

| Number | `ConnectStateName` | `KindName` |
|---|---|---|
| 0 | `Active` | `Console` |
| 1 | `Connected` | `Rdp` |
| 2 | `ConnectQuery` | `Service` |
| 3 | `Shadow` | `Other` |
| 4 | `Disconnected` | `Unknown` |
| 5 | `Idle` | |
| 6 | `Listen` | |
| 7 | `Reset` | |
| 8 | `Down` | |
| 9 | `Init` | |

Parse the array with Robot Studio's built-in JSON methods to loop over
sessions. Before you act on a session of the list, read its user again: see
[Actions](Actions.md#disconnectsession-disconnectcurrentsession).

**Limits**

- **The list has the user names and domains of everybody on the machine.**
  Do not write the whole list to a log, a queue or an e-mail. Keep only the
  entries and fields that you need. The same applies to
  [`GetSessionUser`](#getcurrentsessionuser-getsessionuser).
- **The list keeps entries even when some details are missing.** A failed
  kind lookup is `Unknown` (4). A name that Windows did not report is `null`;
  an empty text means that nobody is logged on. If only the domain lookup
  fails, the list keeps the user name.
- An unfamiliar state stays in the unfiltered list with its Windows number,
  `Kind` set to 4 and both name fields for state and kind set to `Unknown`. A
  state filter excludes it.
