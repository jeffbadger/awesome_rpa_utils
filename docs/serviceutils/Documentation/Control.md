# Control

[Find a method](../../../CrossReference.md#serviceutils-control) · [Exact signatures](../README.md#control) · [All pages](README.md)

Start, stop, restart, pause, resume, and wait for Windows services.

**For every method on this page**

- Every `serviceName` input takes only the service name (`Spooler`), not the display name (`Print Spooler`). A display name gives `"No Windows service named ..."`; use [`TryFindFirstServiceNameByDisplayName`](Query.md#tryfindfirstservicenamebydisplayname) first. A name containing `/`, `\` or a NUL character is refused.
- Every method returns `true` or `false` with a `message`, and never throws.
- Starting, stopping, restarting, pausing, and resuming most services require administrator rights. A non-elevated caller gets `false` with an `"Access is denied"` message — there is no built-in elevation (pair with `CommandLineUtils.RunElevated` if needed).

**On this page:** [StartServiceSimple](#startservicesimple) · [StartService](#startservice) · [StopServiceSimple](#stopservicesimple) · [StopService](#stopservice) · [RestartServiceSimple](#restartservicesimple) · [RestartService](#restartservice) · [PauseServiceSimple](#pauseservicesimple) · [PauseService](#pauseservice) · [ResumeServiceSimple](#resumeservicesimple) · [ResumeService](#resumeservice) · [WaitForServiceStatus](#waitforservicestatus) · [Dependent services](#dependent-services) · [Already in that state](#already-in-that-state)

## StartServiceSimple

Starts a service and waits for it to reach `Running`.

**In:** `serviceName`, `timeoutMs`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Start a service with a 15-second budget, or retry safely on an already-running service without a guard.

```csharp
bool started = svc.StartServiceSimple("MyBackgroundAgent", timeoutMs: 15000, out string msg);
if (!started)
{
    // Still starting after 15 seconds (or the start failed - msg says which).
}
```

**Limits**

- **`true` with text in `message` means the service was already running** (idempotent: retrying on a running service is not an error). Use [`StartService`](#startservice) if your automation treats any non-null `message` as failure; see [Already in that state](#already-in-that-state).
- A `timeoutMs` of 0 means "don't wait" (success only if the service is already running); a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception.
- Requires administrator rights for most services; there is no built-in elevation.

## StartService

Starts a service and waits for it to reach `Running`, reporting via `wasAlreadyRunning` whether it was already running so `message` stays `null` on success.

**In:** `serviceName`, `timeoutMs`

**Out:** `wasAlreadyRunning` (plus `true`/`false` and `message`)

**Example.** Start a service while keeping `message` `null` on every success path.

```csharp
if (svc.StartService("MyBackgroundAgent", timeoutMs: 5000, out bool wasAlreadyRunning, out string msg))
{
    if (wasAlreadyRunning)
        Logger.Info("MyBackgroundAgent was already running.");
}
else
{
    Logger.Error($"Failed to start MyBackgroundAgent: {msg}");
}
```

**Limits**

- `wasAlreadyRunning` is `true` only for a service that was already `Running`. For one that was still starting (`StartPending`), the method waits for it and `wasAlreadyRunning` is `false`. See [Already in that state](#already-in-that-state).
- A `timeoutMs` of 0 means "don't wait" (success only if the service is already running); a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception.
- Requires administrator rights for most services; there is no built-in elevation.

## StopServiceSimple

Stops active dependent services first, then the service, and waits for it to reach `Stopped`.

**In:** `serviceName`, `timeoutMs`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Stop a service and log any dependent services that were stopped with it.

```csharp
bool stopped = svc.StopServiceSimple("MyDatabase", timeoutMs: 30000, out string msg);
if (stopped && msg != null)
    Logger.Info(msg);   // already stopped, or the names of dependent services that were stopped
else if (!stopped)
    Logger.Error(msg);
```

**Limits**

- **`true` with text in `message` means the service was already stopped, or dependent services were stopped too** (their names are in `message`). Use [`StopService`](#stopservice) to separate "already stopped" into `wasAlreadyStopped` — `message` still names stopped dependent services there. See [Already in that state](#already-in-that-state).
- **Stops dependent services first (including indirect ones).** `timeoutMs` is for all of them together; nothing is stopped if a dependent service cannot be stopped or if `timeoutMs` is 0 while one is active; if a stop fails later, the services that already stopped stay stopped and `message` names them. See [Dependent services](#dependent-services).
- A `timeoutMs` of 0 means "don't wait" (success only if the service is already stopped); a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception. A service program that does not answer Windows can hold a call up to 30 seconds longer.
- Requires administrator rights for most services; there is no built-in elevation.

## StopService

Stops active dependent services first, then the service, and reports via `wasAlreadyStopped` whether the service was already stopped.

**In:** `serviceName`, `timeoutMs`

**Out:** `wasAlreadyStopped` (plus `true`/`false` and `message`)

**Example.** Stop a service and distinguish an already-stopped service from one stopped with dependent services.

```csharp
if (svc.StopService("MyDatabase", timeoutMs: 30000, out bool wasAlreadyStopped, out string msg))
{
    if (wasAlreadyStopped)
        Logger.Info("MyDatabase was already stopped.");
    else if (msg != null)
        Logger.Info(msg); // names of dependent services that were stopped too
}
else
{
    Logger.Error($"Failed to stop MyDatabase: {msg}");
}
```

**Limits**

- **`true` with text in `message` gives the names of the dependent services that were stopped too.** Check the return value, not `message == null`, to tell success from failure. See [Already in that state](#already-in-that-state).
- `wasAlreadyStopped` is `true` only for a service that was already `Stopped`. For one that was still stopping (`StopPending`), the method waits for it and `wasAlreadyStopped` is `false`.
- **Stops dependent services first (including indirect ones).** `timeoutMs` is for all of them together; nothing is stopped if a dependent service cannot be stopped or if `timeoutMs` is 0 while one is active; if a stop fails later, the services that already stopped stay stopped and `message` names them. See [Dependent services](#dependent-services).
- A `timeoutMs` of 0 means "don't wait" (success only if the service is already stopped); a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception. A service program that does not answer Windows can hold a call up to 30 seconds longer.
- Requires administrator rights for most services; there is no built-in elevation.

## RestartServiceSimple

Stops then starts a service and the active services that depend on it, skipping the start phase if the stop phase fails.

**In:** `serviceName`, `timeoutMs`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Restart a stuck service before continuing an automation.

```csharp
// Safe to call regardless of current state: an already-stopped service skips
// its stop phase, an already-running one stops and starts back up. If the stop
// phase fails, the start phase is skipped and msg says why.
if (!svc.RestartServiceSimple("MyBackgroundAgent", timeoutMs: 20000, out string msg))
{
    // Restart failed - msg gives the reason, the state of the service,
    // and any dependent services that are not running.
}
```

**Limits**

- **`true` with text in `message` gives the names of the dependent services that were stopped and started again.** `RestartServiceSimple` does **not** report an already-stopped service in `message`; use [`RestartService`](#restartservice) if you need `wasAlreadyStopped`.
- **`false` also when the service itself was restarted, but a dependent service is not running.** `message` gives the state of the service and names the dependent services that are not running.
- **Skips the start phase when the stop phase fails.** Starting a service that never stopped would fail, so the stop failure is reported and the start is not attempted.
- **Stops active dependent services first (including indirect ones) and starts them again.** A dependent service that was stopped before stays stopped. Nothing is stopped if a dependent service cannot be stopped, is paused, or if `timeoutMs` is 0 while one is active. If the service itself never stopped, the stopped dependent services are started again. See [Dependent services](#dependent-services).
- Each phase (stop, then start) gets its own `timeoutMs` budget, shared across the service and its dependent services. A `timeoutMs` of 0 means "don't wait"; a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception. A service program that does not answer Windows can hold a call up to 30 seconds longer.
- Requires administrator rights for most services; there is no built-in elevation.

## RestartService

Stops then starts a service and the active services that depend on it, and reports via `wasAlreadyStopped` whether the stop phase found it already stopped.

**In:** `serviceName`, `timeoutMs`

**Out:** `wasAlreadyStopped` (plus `true`/`false` and `message`)

**Example.** Restart a database service that other services depend on, and log which dependent services were restarted with it.

```csharp
bool restarted = svc.RestartService("MyDatabase", timeoutMs: 60000, out bool wasAlreadyStopped, out string msg);
if (restarted && msg != null)
    Logger.Info(msg);  // These dependent services were stopped and started again: 'MyReports', 'MyBackgroundAgent'.
else if (!restarted)
    Logger.Error(msg); // the reason, the state of MyDatabase, and the dependent services that are not running
```

**Limits**

- **`true` with text in `message` gives the names of the dependent services that were stopped and started again.** Check the return value, not `message == null`, to tell success from failure. See [Already in that state](#already-in-that-state).
- **`false` also when the service itself was restarted, but a dependent service is not running.** `message` gives the state of the service and names the dependent services that are not running.
- `wasAlreadyStopped` is `true` only when the stop phase found the service already `Stopped` (not `StopPending`). `RestartService` can give `wasAlreadyStopped` `true` and return `false`, because the start phase failed afterwards.
- **Skips the start phase when the stop phase fails.** Starting a service that never stopped would fail, so the stop failure is reported and the start is not attempted.
- **Stops active dependent services first (including indirect ones) and starts them again.** A dependent service that was stopped before stays stopped. Nothing is stopped if a dependent service cannot be stopped, is paused, or if `timeoutMs` is 0 while one is active. If the service itself never stopped, the stopped dependent services are started again. See [Dependent services](#dependent-services).
- Each phase (stop, then start) gets its own `timeoutMs` budget, shared across the service and its dependent services. A `timeoutMs` of 0 means "don't wait"; a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception. A service program that does not answer Windows can hold a call up to 30 seconds longer.
- Requires administrator rights for most services; there is no built-in elevation.

## PauseServiceSimple

Requests that Windows pause a running service, without waiting for it to reach `Paused`.

**In:** `serviceName`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Pause a service and wait for it to reach `Paused`.

```csharp
if (svc.PauseServiceSimple("MyBackgroundAgent", out string msg))
{
    svc.WaitForServiceStatus("MyBackgroundAgent", ServiceStatus.Paused, timeoutMs: 10000, out msg);
}
```

**Limits**

- **`true` means that Windows accepted the request; it does not wait for `Paused`.** Pair with [`WaitForServiceStatus`](#waitforservicestatus) when the next step needs the service paused.
- **`true` with text in `message` means the service was already paused** (idempotent). Use [`PauseService`](#pauseservice) if your automation treats any non-null `message` as failure; see [Already in that state](#already-in-that-state).
- Requires administrator rights for most services (no built-in elevation), and the service must support pause and continue.

## PauseService

Requests that Windows pause a running service, reporting via `wasAlreadyPaused` whether it was already paused so `message` stays `null` on success.

**In:** `serviceName`

**Out:** `wasAlreadyPaused` (plus `true`/`false` and `message`)

**Example.** Pause a service while keeping `message` `null` on success, then wait for `Paused`.

```csharp
if (svc.PauseService("MyBackgroundAgent", out bool wasAlreadyPaused, out string msg))
{
    if (!wasAlreadyPaused)
        svc.WaitForServiceStatus("MyBackgroundAgent", ServiceStatus.Paused, timeoutMs: 10000, out msg);
}
else
{
    Logger.Error($"Failed to pause MyBackgroundAgent: {msg}");
}
```

**Limits**

- **`true` means that Windows accepted the request; it does not wait for `Paused`.** Pair with [`WaitForServiceStatus`](#waitforservicestatus) when the next step needs the service paused.
- Requires administrator rights for most services (no built-in elevation), and the service must support pause and continue.

## ResumeServiceSimple

Requests that Windows resume a paused service, without waiting for it to reach `Running`.

**In:** `serviceName`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Resume a paused service and wait for it to reach `Running`.

```csharp
svc.ResumeServiceSimple("MyBackgroundAgent", out string msg);
svc.WaitForServiceStatus("MyBackgroundAgent", ServiceStatus.Running, timeoutMs: 10000, out msg);
```

**Limits**

- **`true` means that Windows accepted the request; it does not wait for `Running`.** Pair with [`WaitForServiceStatus`](#waitforservicestatus) when the next step needs the service running.
- **`true` with text in `message` means the service was already running** (idempotent). Use [`ResumeService`](#resumeservice) if your automation treats any non-null `message` as failure; see [Already in that state](#already-in-that-state).
- Requires administrator rights for most services (no built-in elevation), and the service must support pause and continue.

## ResumeService

Requests that Windows resume a paused service, reporting via `wasAlreadyRunning` whether it was already running so `message` stays `null` on success.

**In:** `serviceName`

**Out:** `wasAlreadyRunning` (plus `true`/`false` and `message`)

**Example.** Resume a paused service while keeping `message` `null` on success, then wait for `Running`.

```csharp
if (svc.ResumeService("MyBackgroundAgent", out bool wasAlreadyRunning, out string msg))
{
    if (!wasAlreadyRunning)
        svc.WaitForServiceStatus("MyBackgroundAgent", ServiceStatus.Running, timeoutMs: 10000, out msg);
}
else
{
    Logger.Error($"Failed to resume MyBackgroundAgent: {msg}");
}
```

**Limits**

- **`true` means that Windows accepted the request; it does not wait for `Running`.** Pair with [`WaitForServiceStatus`](#waitforservicestatus) when the next step needs the service running.
- Requires administrator rights for most services (no built-in elevation), and the service must support pause and continue.

## WaitForServiceStatus

Waits for a service to reach `expectedStatus`, or until `timeoutMs` elapses. Both `ServiceStatus` and `ServiceControllerStatus` overloads are available.

**In:** `serviceName`, `expectedStatus` (`ServiceStatus` or `ServiceControllerStatus`), `timeoutMs`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Wait for a resumed service using `ServiceStatus` (no `System.ServiceProcess` reference needed) or `ServiceControllerStatus`.

```csharp
// Repository-owned enum, for Pega deployments without System.ServiceProcess:
svc.WaitForServiceStatus("MyBackgroundAgent", ServiceStatus.Running, timeoutMs: 10000, out string msg);

// .NET callers that already reference System.ServiceProcess can pass ServiceControllerStatus:
svc.WaitForServiceStatus("MyBackgroundAgent", ServiceControllerStatus.Running, timeoutMs: 10000, out msg);
```

**Limits**

- A `timeoutMs` of 0 returns immediately (success only if the service is already in `expectedStatus`); a negative value returns `false` with a `message`. A time-out returns `false` with a `message`, not an exception.
- Has no `pollIntervalMs` parameter, unlike this suite's other `WaitFor*` methods: `ServiceController.WaitForStatus` blocks natively against the Service Control Manager rather than using a hand-rolled poll loop.
- The `ServiceControllerStatus` overload requires a reference to the `System.ServiceProcess` assembly; use the `ServiceStatus` overload in Pega Robot Studio to avoid that dependency.

## Dependent services

Windows stops a service only when the services that depend on it are stopped. So `StopService` and `RestartService` (and their `Simple` forms) stop those first, also the indirect ones.

- `message` names each one that the call stopped, also when the method returns `true`. A restart starts them again. A dependent service that was stopped before stays stopped.
- `timeoutMs` is for all of them together, for each phase of a restart. A service program that does not answer Windows can hold a call longer: Windows itself waits up to 30 seconds for an answer.
- Nothing is stopped if a dependent service cannot be stopped, if `timeoutMs` is 0 and one is active, or, for a restart, if one is paused.
- If a stop fails later, the services that already stopped stay stopped. `message` names them and gives the state of the service. After a stop that failed halfway, start the services that `message` names if you need them.
- If a restart fails, `message` gives the state of the service and names the dependent services that are not running. If the service itself never stopped, the dependent services are started again.

## Already in that state

Control methods are idempotent — starting an already-running service, stopping an already-stopped one, pausing an already-paused one, and resuming an already-running one all return `true` so retried automations do not fail. There are two conventions for reporting that case:

- **`Simple` overloads (`StartServiceSimple`, `StopServiceSimple`, `PauseServiceSimple`, `ResumeServiceSimple`)** report "already in that state" as a non-null informational `message` even on `true` (for example, `"Service 'X' is already running."`).
- **Full overloads (`StartService`, `StopService`, `RestartService`, `PauseService`, `ResumeService`)** keep `message` `null` for the "already in that state" case and report it through a dedicated Boolean output (`wasAlreadyRunning`, `wasAlreadyStopped`, `wasAlreadyPaused`). Use these when a project-wide convention treats any non-null `message` as failure — with one exception: `StopService` and `RestartService` still use `message` to name dependent services that they stopped, so check their return value rather than `message == null`.
- **`RestartServiceSimple` does not put an "already stopped" note in `message`.** Its `message` on `true` is `null` unless active dependent services were stopped and started again. Use `RestartService` if you need `wasAlreadyStopped`.
- `wasAlreadyRunning` and `wasAlreadyStopped` are `true` only for a service that was already `Running` or `Stopped`. For one that was still starting (`StartPending`) or stopping (`StopPending`), the method waits for it and the output is `false`. `RestartService` can give `wasAlreadyStopped` `true` and return `false`, because the start phase failed afterwards.
