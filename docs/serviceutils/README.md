# ServiceAutomation

A Pega Robot Studio-ready component (`ServiceUtils`) that queries, starts,
stops, restarts, pauses/resumes, and configures the startup type of Windows
services. Like every component in this suite, it honors the never-throws
contract: invalid input and runtime failures return `False` with a
descriptive message instead of throwing.

- Target framework: `net8.0-windows` / `net10.0-windows`
- Namespace: `ServiceAutomation`
- Assembly: `ServiceAutomation`

See the [Documentation](Documentation/README.md) folder for an example of
every method, with its limits. To find a method by what it does, start at the
[cross-reference](../../CrossReference.md#serviceutils).

**Dependency note:** this component uses a NuGet package
(`System.ServiceProcess.ServiceController`), as do `ArchiveUtils`,
`EventLogUtils`, and `JsonUtils`. `ServiceController` is Microsoft's official
managed wrapper around the Service Control Manager and is simpler than the raw
Win32 alternative for most of what this component does — except changing a
service's startup type, which is why `SetStartType` uses direct P/Invoke (see
[Notes & Caveats](#notes--caveats)).

## Types

### `ServiceStartType`
A Windows service startup type, unifying `System.ServiceProcess.ServiceStartMode`
with the separate delayed-auto-start flag that mode doesn't expose:
`Boot`, `System`, `Automatic`, `AutomaticDelayedStart`, `Manual`, `Disabled`.

### `ServiceStatus`
A repository-owned mirror of `System.ServiceProcess.ServiceControllerStatus`,
so Pega Robot Studio does not need a reference to the `System.ServiceProcess`
assembly to select or consume a status: `Stopped`, `StartPending`,
`StopPending`, `Running`, `ContinuePending`, `PausePending`, `Paused`.

## Constructors

| Constructor | Description |
|---|---|
| `ServiceUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `ServiceUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Query

Examples and limits: [Query](Documentation/Query.md)

| Method | Signature | Description |
|---|---|---|
| `IsServiceInstalledSimple` | `bool IsServiceInstalledSimple(string serviceName, out string message)` | Returns True if a service with the given name is installed. Never throws. |
| `IsServiceInstalled` | `bool IsServiceInstalled(string serviceName, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output so the automation doesn't need to interpret `message` to tell a genuine "not installed" answer apart from an invalid name or SCM failure. |
| `IsRunningSimple` | `bool IsRunningSimple(string serviceName, out string message)` | Returns True if a service with the given name is installed and currently running. False with a null message means installed-but-stopped; False with a message means the check failed (invalid name or missing service). |
| `IsRunning` | `bool IsRunning(string serviceName, out bool querySucceeded, out string message)` | Same, plus a `querySucceeded` output equivalent to `message == null`, for designers who'd rather branch on a Boolean. |
| `TryGetStatusAsServiceControllerStatus` | `bool TryGetStatusAsServiceControllerStatus(string serviceName, out ServiceControllerStatus status, out string message)` | Gets a service's current status as `ServiceControllerStatus`. Returns False with a message on failure. |
| `TryGetStatus` | `bool TryGetStatus(string serviceName, out ServiceStatus status, out string message)` | Same, as the repository-owned `ServiceStatus` enum instead of `ServiceControllerStatus`, so Pega does not need the `System.ServiceProcess` assembly. A status that the component does not know returns False with a message (also for `IsRunning`), not `Stopped`. |
| `TryGetStartType` | `bool TryGetStartType(string serviceName, out ServiceStartType startType, out string message)` | Gets a service's configured startup type. Returns False with a message on failure. |
| `ListServiceNames` | `List<string> ListServiceNames()` | Gets the service names of every installed service, without drivers. Empty list on failure too: see [Notes & Caveats](#notes--caveats) and [its limits](Documentation/Query.md#listservicenames). |
| `ListServiceNamesDelimited` | `string ListServiceNamesDelimited(string delimiter = ",")` | Same, joined into a single delimited string, for designers without a `List<string>` proxy. |
| `FindServiceNamesByDisplayName` | `List<string> FindServiceNamesByDisplayName(string displayName, bool exactMatch = true)` | Finds the service name(s) of installed services matching a display name. Null/empty filter or failed enumeration returns an empty list. |
| `TryFindFirstServiceNameByDisplayName` | `bool TryFindFirstServiceNameByDisplayName(string displayName, out string serviceName, out string message, bool exactMatch = true)` | Returns the service name as a scalar string when exactly one service matches. False with a message on no match, and on several matches (the message names them). |
| `FindServiceNamesByDisplayNameDelimited` | `string FindServiceNamesByDisplayNameDelimited(string displayName, bool exactMatch = true, string delimiter = ",")` | Same as `FindServiceNamesByDisplayName`, joined into a single delimited string. |
| `TryListServiceNamesDelimited` | `bool TryListServiceNamesDelimited(out string serviceNames, out string message, bool includeDrivers = false, string delimiter = ",")` | Same as `ListServiceNamesDelimited`, but returns False with a message when the query fails, and can include drivers. True with an empty text means "nothing found". |
| `TryFindServiceNamesByDisplayNameDelimited` | `bool TryFindServiceNamesByDisplayNameDelimited(string displayName, out string serviceNames, out string message, bool exactMatch = true, bool includeDrivers = false, string delimiter = ",")` | Same for `FindServiceNamesByDisplayNameDelimited`. A null or empty display name returns False. |

The case of a display name is ignored, for an exact match too. A service name can
contain a comma, so use the delimiter `"/"` when you split the text: no service
name can contain it. The `Try...` methods return False when a found name contains
the delimiter; `ListServiceNamesDelimited` and `FindServiceNamesByDisplayNameDelimited`
join without checking.

### Control

Examples and limits: [Control](Documentation/Control.md)

| Method | Signature | Description |
|---|---|---|
| `StartServiceSimple` | `bool StartServiceSimple(string serviceName, int timeoutMs, out string message)` | Starts a service and waits for it to reach Running. Idempotent: an already-running service returns True with an "already running" note. False (not an exception) on failure or timeout. |
| `StartService` | `bool StartService(string serviceName, int timeoutMs, out bool wasAlreadyRunning, out string message)` | Same, but reports the already-running case via `wasAlreadyRunning` instead of an informational `message` - `message` stays `null` on every success path. |
| `StopServiceSimple` | `bool StopServiceSimple(string serviceName, int timeoutMs, out string message)` | Stops a service, and first the services that depend on it, and waits for it to reach Stopped. `message` names the dependent services that were stopped too. Idempotent: an already-stopped service returns True with an "already stopped" note. False (not an exception) on failure or timeout. |
| `StopService` | `bool StopService(string serviceName, int timeoutMs, out bool wasAlreadyStopped, out string message)` | Same, but reports the already-stopped case via `wasAlreadyStopped` instead of an informational `message`. `message` still names dependent services. |
| `RestartServiceSimple` | `bool RestartServiceSimple(string serviceName, int timeoutMs, out string message)` | Stops then starts a service, and the active services that depend on it (named in `message`), skipping the start phase if the stop phase fails. Each phase gets its own timeoutMs budget. |
| `RestartService` | `bool RestartService(string serviceName, int timeoutMs, out bool wasAlreadyStopped, out string message)` | Same, plus a `wasAlreadyStopped` output that reports whether the stop phase found the service already stopped. `message` still names dependent services. |
| `PauseServiceSimple` | `bool PauseServiceSimple(string serviceName, out string message)` | Pauses a running service. Idempotent. Does not wait for Paused - pair with `WaitForServiceStatus`. |
| `PauseService` | `bool PauseService(string serviceName, out bool wasAlreadyPaused, out string message)` | Same, but reports the already-paused case via `wasAlreadyPaused` instead of an informational `message`. |
| `ResumeServiceSimple` | `bool ResumeServiceSimple(string serviceName, out string message)` | Resumes a paused service. Idempotent. Does not wait for Running - pair with `WaitForServiceStatus`. |
| `ResumeService` | `bool ResumeService(string serviceName, out bool wasAlreadyRunning, out string message)` | Same, but reports the already-running case via `wasAlreadyRunning` instead of an informational `message`. |
| `WaitForServiceStatus` | `bool WaitForServiceStatus(string serviceName, ServiceControllerStatus expectedStatus, int timeoutMs, out string message)` | Polls for a service to reach the given status until it does, or the timeout elapses. |
| `WaitForServiceStatus` | `bool WaitForServiceStatus(string serviceName, ServiceStatus expectedStatus, int timeoutMs, out string message)` | Same, taking the expected status as the repository-owned `ServiceStatus` enum instead of `ServiceControllerStatus`. |

### Configuration

Examples and limits: [Configuration](Documentation/Configuration.md)

| Method | Signature | Description |
|---|---|---|
| `SetStartType` | `bool SetStartType(string serviceName, ServiceStartType startType, out string message)` | Sets a service's startup type, including delayed-auto-start. Refuses drivers, and `Boot` and `System`. False with a message on failure. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **Never throws.** Invalid input (null/empty name, negative `timeoutMs`,
  undefined `ServiceStartType`) and runtime failures (missing service,
  non-elevated runtime, request the service rejects) return `False` with a
  descriptive message. A missing service reads as "No Windows service named
  'X' is installed." rather than `ServiceController`'s generic wrapper text.
  (The four list/find methods without `message` return an empty result on
  failure too.)
- **Stop and restart include the dependent services.** Windows stops a
  service only when the services that depend on it are stopped, so
  `StopService`, `RestartService`, and their `Simple` forms stop active
  dependent services first (including indirect ones) and name them in
  `message` even on `True`. A restart starts them again. See
  [Dependent services](Documentation/Control.md#dependent-services) for the
  full rules on timeouts, refused stops, and partial failures.
- **Service name, not display name.** Every `serviceName` parameter takes only
  the service name (`Spooler`), not the display name (`Print Spooler`). A
  display name gives "No Windows service named ...". To start from a display
  name, call `TryFindFirstServiceNameByDisplayName` first. A name with `/`,
  `\` or a NUL character is refused.
- **Checking for protection software.** An empty result of
  `ListServiceNames` or a `Find...` method also means "the query failed", and
  drivers are never in these lists. A caller without the right to list the
  services, such as a remote logon, gets an empty list. For one service, use
  `IsServiceInstalled` or `IsRunning`, and trust a `False` only when
  `querySucceeded` is `True`. For a list, `TryListServiceNamesDelimited` and
  `TryFindServiceNamesByDisplayNameDelimited` return `False` when the query
  fails, and include drivers with `includeDrivers`.
- **Names in `message` are cleaned.** Control characters, line separators and
  right-to-left marks of a name become spaces, and a very long name is cut.
  The outputs, such as `serviceName`, keep the real name.
- **`SetStartType` can harm the computer.** It refuses drivers, because a
  wrong start type there can leave Windows unable to start. It does change
  every other service. With `Disabled`, a service that Windows or your
  protection software needs does not start any more, and neither does a
  service that depends on it.
- **Idempotent control methods and `timeoutMs` 0.** Starting an already-running
  service, stopping an already-stopped one, pausing an already-paused one, and
  resuming an already-running one all return `True`. A `timeoutMs` of 0 means
  "don't wait" (success only if the service is already in the target state); a
  negative timeout returns `False` with a message.
- **Two conventions for "already in that state".** `StartServiceSimple`,
  `StopServiceSimple`, `PauseServiceSimple`, and `ResumeServiceSimple` report
  it as a non-null `message` even on `True`. `StartService`, `StopService`,
  `RestartService`, `PauseService`, and `ResumeService` keep `message` `null`
  for it and report it through a `wasAlready...` output instead (`StopService`
  and `RestartService` still name stopped dependent services in `message`, and
  `RestartServiceSimple` never puts an "already stopped" note in `message`).
  See [Already in that state](Documentation/Control.md#already-in-that-state).
- **Naming convention: `Simple` and `As<Type>` suffixes.** Where two overloads
  would share an identical non-`out` parameter list (which Pega Robot Studio
  cannot distinguish), the overload with the extra disambiguating output keeps
  the plain name, and its sibling gets a `Simple` suffix (missing a
  disambiguating Boolean output) or an `As<Type>` suffix (returning a
  different type).
- **`SetStartType` uses Windows directly.** `ServiceController` has no method
  to change a service's startup type, so `SetStartType` is the only method
  here implemented with direct `advapi32.dll` P/Invoke
  (`ChangeServiceConfig`/`ChangeServiceConfig2`).
- **Names, not live `ServiceController` objects.** Enumeration methods return
  service name strings rather than live `IDisposable` `ServiceController`
  instances; every method opens and disposes its own `ServiceController`
  internally.
- **Starting/stopping/reconfiguring most services requires administrator
  rights.** A non-elevated caller gets `False` + a message ("Access is
  denied") from the underlying Win32 call. Combine with
  `CommandLineUtils.RunElevated` (a separate component) if you need to
  elevate just for this - there's no built-in elevation here.
- **Guard tests.** `ServiceUtils.Tests` (in this folder) covers the
  null/empty-name, negative-timeout, undefined-enum, and enum-to-Win32
  mapping guards, the messages, and the stop/restart sequence, and runs on
  Linux too. Tests with real services are opt-in and make their own test
  services.
- **Methods with their own limits.** Read them before you use the method:
  - Query: [`IsServiceInstalledSimple`](Documentation/Query.md#isserviceinstalledsimple), [`IsServiceInstalled`](Documentation/Query.md#isserviceinstalled), [`IsRunningSimple`](Documentation/Query.md#isrunningsimple), [`IsRunning`](Documentation/Query.md#isrunning), [`TryGetStatusAsServiceControllerStatus`](Documentation/Query.md#trygetstatusasservicecontrollerstatus), [`TryGetStatus`](Documentation/Query.md#trygetstatus), [`TryGetStartType`](Documentation/Query.md#trygetstarttype), [`ListServiceNames`](Documentation/Query.md#listservicenames), [`ListServiceNamesDelimited`](Documentation/Query.md#listservicenamesdelimited), [`FindServiceNamesByDisplayName`](Documentation/Query.md#findservicenamesbydisplayname), [`TryFindFirstServiceNameByDisplayName`](Documentation/Query.md#tryfindfirstservicenamebydisplayname), [`FindServiceNamesByDisplayNameDelimited`](Documentation/Query.md#findservicenamesbydisplaynamedelimited), [`TryListServiceNamesDelimited`](Documentation/Query.md#trylistservicenamesdelimited), [`TryFindServiceNamesByDisplayNameDelimited`](Documentation/Query.md#tryfindservicenamesbydisplaynamedelimited)
  - Control: [`StartServiceSimple`](Documentation/Control.md#startservicesimple), [`StartService`](Documentation/Control.md#startservice), [`StopServiceSimple`](Documentation/Control.md#stopservicesimple), [`StopService`](Documentation/Control.md#stopservice), [`RestartServiceSimple`](Documentation/Control.md#restartservicesimple), [`RestartService`](Documentation/Control.md#restartservice), [`PauseServiceSimple`](Documentation/Control.md#pauseservicesimple), [`PauseService`](Documentation/Control.md#pauseservice), [`ResumeServiceSimple`](Documentation/Control.md#resumeservicesimple), [`ResumeService`](Documentation/Control.md#resumeservice), [`WaitForServiceStatus`](Documentation/Control.md#waitforservicestatus)
  - Configuration: [`SetStartType`](Documentation/Configuration.md#setstarttype)
