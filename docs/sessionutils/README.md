# SessionAutomation

A Pega Robot Studio-ready component (`SessionUtils`) that reports on and acts
on Windows session/workstation state on the local machine: session identity
and kind (console/RDP/service), session enumeration and connect state,
logged-on user, workstation lock state, input-desktop availability, idle
time, and deliberate lock/disconnect actions. Like every component in this
suite, it honors the never-throws contract: invalid input and runtime
failures return `False` with a descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `SessionAutomation`
- Assembly: `SessionAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method, and the limits of the methods that have them. To
find a method by what it does, start at the
[cross-reference](../../CrossReference.md#sessionutils).

**Not to be confused with `WinEventUtils`/`EventLogUtils`** - this component is
exclusively about Windows Terminal Services session state
(`WTSQuerySessionInformation`/`WTSEnumerateSessions`) and desktop/session
Win32 APIs, not window messages or the Event Log.

**Scope:** local machine only (no remote-server support), and does not
include any login, unlock, or credential-handling capability - that is
intentionally out of scope given its security implications.
[`WaitForWorkstationUnlocked`](#wait) only *observes* an externally-driven
unlock; it never performs one.

## Types

### `SessionConnectState`
A repository-owned mirror of the native `WTS_CONNECTSTATE_CLASS` enumeration
(same member order/values), so Pega does not need a reference to any Windows
Terminal Services assembly to select or read a connect state: `Active`,
`Connected`, `ConnectQuery`, `Shadow`, `Disconnected`, `Idle`, `Listen`,
`Reset`, `Down`, `Init`.

### `SessionKind`
How a session is connected: `Console`, `Rdp`, `Service` (Session 0 - an
isolated Windows service session with no interactive desktop), `Other`
(a protocol other than console/RDP, e.g. Citrix ICA - rare on stock Windows),
`Unknown` (Windows reports protocol 0 for both disconnected Remote Desktop and
disconnected console sessions, or the list could not determine the kind).
Find disconnected sessions by [connect state](Documentation/State.md#the-kind-of-a-disconnected-session) alone.

### `SessionInfoData`
The JSON shape produced by `EnumerateSessionsJson`: `SessionId`,
`WinStationName`, `ConnectState`, `ConnectStateName`, `UserName`, `DomainName`, `Kind`, `KindName`.
`ConnectState` and `Kind` remain numbers. `ConnectStateName` and `KindName` give their names as text. For unfamiliar states the unfiltered list keeps the number and shows both names as `Unknown`. See [State](Documentation/State.md).

## Constructors

| Constructor | Description |
|---|---|
| `SessionUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `SessionUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Identity

Examples and limits: [Identity](Documentation/Identity.md)

| Method | Signature | Description |
|---|---|---|
| `GetCurrentSessionId` | `bool GetCurrentSessionId(out int sessionId, out string message)` | The session ID the calling process is actually running in. |
| `GetActiveConsoleSessionId` | `bool GetActiveConsoleSessionId(out int sessionId, out string message)` | The session attached to the machine's physical console - a different question from the current session; a bot over RDP is not on the console. |
| `IsCurrentSessionOnConsole` | `bool IsCurrentSessionOnConsole(out string message)` | Returns True if the calling process's session is the console session. |
| `GetCurrentSessionKind` | `bool GetCurrentSessionKind(out SessionKind kind, out string message)` | Gets the calling process's session kind. Returns `true` with `Unknown` for disconnected nonzero sessions with protocol 0. Find disconnected sessions by connect state alone. |
| `IsRunningAsServiceSession` | `bool IsRunningAsServiceSession(out string message)` | Returns True if running in Session 0 - a dedicated check for the single most common unattended-automation failure mode this component targets. |

### State

Examples and limits: [State](Documentation/State.md)

| Method | Signature | Description |
|---|---|---|
| `GetSessionKind` | `bool GetSessionKind(int sessionId, out SessionKind kind, out string message)` | Gets the kind by session ID. Returns `false` if the session does not exist. Returns `true` with `Unknown` for disconnected nonzero sessions with protocol 0. Find disconnected sessions by connect state alone. |
| `GetCurrentSessionConnectState` | `bool GetCurrentSessionConnectState(out SessionConnectState state, out string message)` | Connect state of the calling process's own session. |
| `GetSessionConnectState` | `bool GetSessionConnectState(int sessionId, out SessionConnectState state, out string message)` | Connect state of an arbitrary session. |
| `IsCurrentSessionDisconnected` | `bool IsCurrentSessionDisconnected(out string message)` | Returns True if the calling process's own session is disconnected. |
| `IsSessionDisconnected` | `bool IsSessionDisconnected(int sessionId, out string message)` | Returns True if an arbitrary session is disconnected - the literal "detect an RDP disconnect" check. |
| `GetCurrentSessionUser` | `bool GetCurrentSessionUser(out string userName, out string domainName, out string message)` | Logged-on user/domain for the calling process's own session. |
| `GetSessionUser` | `bool GetSessionUser(int sessionId, out string userName, out string domainName, out string message)` | Logged-on user/domain for an arbitrary session. |
| `EnumerateSessionsJson` | `bool EnumerateSessionsJson(string connectStateFilter, out string json, out string message)` | Enumerates every session on the machine as a JSON array of `SessionInfoData`, optionally filtered by a comma-separated list of connect state names or defined numbers. Disconnected nonzero sessions with protocol 0 have kind `Unknown` (4). Find disconnected sessions by connect state alone. |

### Desktop

Examples and limits: [DesktopAndLock](Documentation/DesktopAndLock.md)

| Method | Signature | Description |
|---|---|---|
| `IsWorkstationLockedSimple` | `bool IsWorkstationLockedSimple(out string message)` | Returns True if the workstation is locked, via the authoritative session-flags check. False does not prove that it is unlocked. |
| `IsWorkstationLocked` | `bool IsWorkstationLocked(out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output. It is False when the check failed or when Windows does not know the lock state. Unlocked is only: False with `querySucceeded` True. |
| `IsSessionInteractiveSimple` | `bool IsSessionInteractiveSimple(out string message)` | Returns True if the calling process's window station is visible. |
| `IsSessionInteractive` | `bool IsSessionInteractive(out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output. |
| `IsInputDesktopAvailableSimple` | `bool IsInputDesktopAvailableSimple(out string message)` | Returns true only when the input desktop is `Default` and Windows confirms the workstation is unlocked. |
| `IsInputDesktopAvailable` | `bool IsInputDesktopAvailable(out bool querySucceeded, out string message)` | Same check. `querySucceeded` is false for an unknown lock state or a failed query. |

### IdleTime

Examples and limits: [IdleTime](Documentation/IdleTime.md)

| Method | Signature | Description |
|---|---|---|
| `GetIdleTimeMilliseconds` | `bool GetIdleTimeMilliseconds(out long idleMilliseconds, out string message)` | Milliseconds since the last local keyboard/mouse input to the calling process's own session. |

### Uptime

Examples and limits: [Uptime](Documentation/Uptime.md)

| Method | Signature | Description |
|---|---|---|
| `GetCurrentSessionUptime` | `bool GetCurrentSessionUptime(out long milliseconds, out string message)` | Milliseconds since the calling process's own session logged on. |
| `GetSystemUptime` | `bool GetSystemUptime(out long milliseconds, out string message)` | Milliseconds since the local machine last booted - machine-wide, not session-scoped. |

### Wait

Examples and limits: [Wait](Documentation/Wait.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForSessionConnectState` | `bool WaitForSessionConnectState(int sessionId, SessionConnectState expectedState, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until a session reaches the expected connect state, or the timeout elapses. |
| `WaitForSessionConnectStateSimple` | `bool WaitForSessionConnectStateSimple(int sessionId, SessionConnectState expectedState, int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |
| `WaitForInputDesktopAvailable` | `bool WaitForInputDesktopAvailable(int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Waits for `Default` and a confirmed unlock. Locked or unknown states keep the wait going. A query failure ends it immediately. |
| `WaitForInputDesktopAvailableSimple` | `bool WaitForInputDesktopAvailableSimple(int timeoutMs, int pollIntervalMs, out string message)` | Same wait without the `timedOut` output. |
| `WaitForWorkstationUnlocked` | `bool WaitForWorkstationUnlocked(int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Polls until the workstation is unlocked (by external action), or the timeout elapses. Never performs an unlock itself. An unknown lock state is never a success. |
| `WaitForWorkstationUnlockedSimple` | `bool WaitForWorkstationUnlockedSimple(int timeoutMs, int pollIntervalMs, out string message)` | Same, without the `timedOut` output. |

### Actions

Examples and limits: [Actions](Documentation/Actions.md)

| Method | Signature | Description |
|---|---|---|
| `LockWorkstation` | `bool LockWorkstation(out string message)` | Locks the workstation. Only works from the calling process's own interactive session; ends that session's desktop interaction for the rest of the automation run. True means that Windows accepted the request. |
| `DisconnectSession` | `bool DisconnectSession(int sessionId, out string message)` | Disconnects an arbitrary session (not logoff), but never session 0. Read its user again directly before the call. Disconnecting another session typically requires administrator rights. |
| `DisconnectCurrentSession` | `bool DisconnectCurrentSession(out string message)` | Disconnects the calling process's own session (not logoff). Fails in session 0 (a Windows service). |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at
that method, and the [Documentation](Documentation/README.md) pages have an
example for each method.

- **Never throws.** Invalid input (a negative session ID, a negative
  timeout, a non-positive poll interval, an unknown `connectStateFilter`
  token) and runtime failures (an inaccessible session, insufficient
  rights) return `False` with a descriptive message.
- **No login, unlock, or credential-handling capability anywhere in this
  component**, by deliberate, security-motivated design choice.
  `WaitForWorkstationUnlocked`/`WaitForWorkstationUnlockedSimple` only poll
  for an externally-driven unlock to happen (e.g. someone else unlocking the
  machine) - they never perform one.
- **Session 0 isolation is the central motivating failure mode.**
  `IsRunningAsServiceSession` gives it a dedicated, obvious check: a bot
  running as a plain Windows service has zero desktop access, full stop,
  regardless of anything else this component reports.
- **Choosing a desktop check**
  - `IsWorkstationLocked(Simple)` is the authoritative lock-state check, via
    `WTSQuerySessionInformation(WTSSessionInfoEx)`'s `SessionFlags`. It is
    not affected by a transient secure-desktop switch.
  - `IsInputDesktopAvailable(Simple)` checks for the `Default` input desktop
    and then checks the lock state. The Windows 11 lock screen clock can
    appear on `Default`. A secure UAC prompt makes the desktop unavailable
    even when the workstation is unlocked.
  - `IsSessionInteractive(Simple)` answers whether the session has a visible
    window station at all - false for a
    plain Windows service (Session 0), independent of lock/desktop state.
- **A `False` with one message does not prove the opposite.** The `Simple`
  checks, `IsSessionDisconnected`, `IsCurrentSessionDisconnected` and
  `IsCurrentSessionOnConsole` also return `False` when the check failed.
  Before you type, click or disconnect, use the method with
  `querySucceeded`, or read the state itself. Each affected method says in
  its limits which `message` values mean what.
- **An answer is about one moment.** The screen can lock directly after a
  check. Check directly before the step that needs the desktop, and check the
  result of that step.
- **Session IDs are used again**, at the latest after a restart: then the IDs
  start again from the beginning, and an old ID can belong to another person.
  Read the user with `GetSessionUser` directly before
  `DisconnectSession`. Session 0 is refused: `0` is also what a failed lookup
  leaves in `sessionId`.
- **The lock and disconnect methods are requests.** `True` means that
  Windows accepted them. Poll `IsWorkstationLocked`, or use
  `WaitForSessionConnectState`, to know that it happened.
- **Names of other people.** `EnumerateSessionsJson` and `GetSessionUser` give
  the user names and domains of everybody on the machine. Do not write them to
  logs or queues without a reason.
- **Elevation requirements.** `DisconnectSession` on a session other than
  your own typically requires administrator rights (or `SeTcbPrivilege`);
  disconnecting your own session does not. `LockWorkstation` only works from
  the calling, interactive session.
- **Naming convention: `Simple` suffix marks the less-disambiguated
  overload.** `IsWorkstationLocked(Simple)`, `IsSessionInteractive(Simple)`,
  and `IsInputDesktopAvailable(Simple)` are mandatory `Simple` splits (both
  overloads have zero Pega-visible input parameters, an exact
  signature-uniqueness collision).
- **Local machine only.** No `serverName`/remote-session parameters in this
  version, even though the underlying WTS APIs support remote servers
  natively.
- **Guard tests.** `SessionUtils.Tests` (in this folder) covers the
  guard-clause paths that return before any native call, plus the pure
  `TryToSessionConnectState`/`TryToSessionKind`/`TryParseConnectStates`
  mapping logic, window station visibility and failures, and the `WTSINFOEX` layout test (`SessionFlags` at offset 16). It runs on Linux too.
  `SecurityReviewTests` replaces the Windows calls, so it also runs on Linux: unknown lock states, short answers, failed lookups, clocks.
  `SessionUtilsDesktopTests` checks the lock state and the session facts on a real desktop (unlocked with `--desktop`; locked with `SESSION_TEST_LOCK=1`).
  No test disconnects a real session.
- **Methods with their own limits.** Read them before you use the method:
  - Identity: [`GetCurrentSessionId`](Documentation/Identity.md#getcurrentsessionid-getactiveconsolesessionid), [`GetActiveConsoleSessionId`](Documentation/Identity.md#getcurrentsessionid-getactiveconsolesessionid), [`IsCurrentSessionOnConsole`](Documentation/Identity.md#iscurrentsessiononconsole), [`GetCurrentSessionKind`](Documentation/Identity.md#getcurrentsessionkind), [`IsRunningAsServiceSession`](Documentation/Identity.md#isrunningasservicesession)
  - State: [`GetSessionKind`](Documentation/State.md#getsessionkind), [`GetCurrentSessionConnectState`](Documentation/State.md#getcurrentsessionconnectstate-getsessionconnectstate), [`GetSessionConnectState`](Documentation/State.md#getcurrentsessionconnectstate-getsessionconnectstate), [`IsCurrentSessionDisconnected`](Documentation/State.md#iscurrentsessiondisconnected-issessiondisconnected), [`IsSessionDisconnected`](Documentation/State.md#iscurrentsessiondisconnected-issessiondisconnected), [`GetCurrentSessionUser`](Documentation/State.md#getcurrentsessionuser-getsessionuser), [`GetSessionUser`](Documentation/State.md#getcurrentsessionuser-getsessionuser), [`EnumerateSessionsJson`](Documentation/State.md#enumeratesessionsjson)
  - Desktop: [`IsWorkstationLockedSimple`](Documentation/DesktopAndLock.md#isworkstationlocked-isworkstationlockedsimple), [`IsWorkstationLocked`](Documentation/DesktopAndLock.md#isworkstationlocked-isworkstationlockedsimple), [`IsSessionInteractiveSimple`](Documentation/DesktopAndLock.md#issessioninteractive-issessioninteractivesimple), [`IsSessionInteractive`](Documentation/DesktopAndLock.md#issessioninteractive-issessioninteractivesimple), [`IsInputDesktopAvailableSimple`](Documentation/DesktopAndLock.md#isinputdesktopavailable-isinputdesktopavailablesimple), [`IsInputDesktopAvailable`](Documentation/DesktopAndLock.md#isinputdesktopavailable-isinputdesktopavailablesimple)
  - IdleTime: [`GetIdleTimeMilliseconds`](Documentation/IdleTime.md#getidletimemilliseconds)
  - Uptime: [`GetCurrentSessionUptime`](Documentation/Uptime.md#getcurrentsessionuptime), [`GetSystemUptime`](Documentation/Uptime.md#getsystemuptime)
  - Wait: [`WaitForSessionConnectState`](Documentation/Wait.md#waitforsessionconnectstate-waitforsessionconnectstatesimple), [`WaitForSessionConnectStateSimple`](Documentation/Wait.md#waitforsessionconnectstate-waitforsessionconnectstatesimple), [`WaitForInputDesktopAvailable`](Documentation/Wait.md#waitforinputdesktopavailable-waitforinputdesktopavailablesimple), [`WaitForInputDesktopAvailableSimple`](Documentation/Wait.md#waitforinputdesktopavailable-waitforinputdesktopavailablesimple), [`WaitForWorkstationUnlocked`](Documentation/Wait.md#waitforworkstationunlocked-waitforworkstationunlockedsimple), [`WaitForWorkstationUnlockedSimple`](Documentation/Wait.md#waitforworkstationunlocked-waitforworkstationunlockedsimple)
  - Actions: [`LockWorkstation`](Documentation/Actions.md#lockworkstation), [`DisconnectSession`](Documentation/Actions.md#disconnectsession-disconnectcurrentsession), [`DisconnectCurrentSession`](Documentation/Actions.md#disconnectsession-disconnectcurrentsession)
