# Query

[Find a method](../../../CrossReference.md#serviceutils-query) · [Exact signatures](../README.md#query) · [All pages](README.md)

Check whether a service is installed or running, read its status or startup type, and list or search installed services.

**For every method on this page**

- Every `serviceName` input takes only the service name (`Spooler`), not the display name (`Print Spooler`). A display name gives `"No Windows service named ..."`; use [`TryFindFirstServiceNameByDisplayName`](#tryfindfirstservicenamebydisplayname) first to look up the service name. A name containing `/`, `\` or a NUL character is refused.
- Every method never throws. Unless marked **no message**, it returns `true` or `false` with a `message`.
- Display-name matching ignores case for both exact (`exactMatch: true`) and substring (`exactMatch: false`) matches.
- Enumeration methods return service name strings, not live `ServiceController` objects; every method opens and disposes its own `ServiceController` instances internally.

**On this page:** [IsServiceInstalledSimple](#isserviceinstalledsimple) · [IsServiceInstalled](#isserviceinstalled) · [IsRunningSimple](#isrunningsimple) · [IsRunning](#isrunning) · [TryGetStatusAsServiceControllerStatus](#trygetstatusasservicecontrollerstatus) · [TryGetStatus](#trygetstatus) · [TryGetStartType](#trygetstarttype) · [ListServiceNames](#listservicenames) · [ListServiceNamesDelimited](#listservicenamesdelimited) · [FindServiceNamesByDisplayName](#findservicenamesbydisplayname) · [TryFindFirstServiceNameByDisplayName](#tryfindfirstservicenamebydisplayname) · [FindServiceNamesByDisplayNameDelimited](#findservicenamesbydisplaynamedelimited) · [TryListServiceNamesDelimited](#trylistservicenamesdelimited) · [TryFindServiceNamesByDisplayNameDelimited](#tryfindservicenamesbydisplaynamedelimited)

## IsServiceInstalledSimple

Returns `true` if a service with the given service name is installed.

**In:** `serviceName`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Check that a dependency service is installed and running before continuing.

```csharp
if (!svc.IsServiceInstalledSimple("MSSQLSERVER", out string msg))
{
    // Not installed (or msg says why the check failed) - handle the
    // missing-dependency case.
}
else if (!svc.IsRunningSimple("MSSQLSERVER", out msg))
{
    if (msg == null)
    {
        // Installed but stopped - start it, with a 60-second budget.
        svc.StartServiceSimple("MSSQLSERVER", timeoutMs: 60000, out msg);
    }
}
```

**Limits**

- **`false` has a `message` both when the service is not installed and when the query failed** (for example, an invalid name, access denied, or a Service Control Manager failure). Use [`IsServiceInstalled`](#isserviceinstalled) if you need to tell those apart without parsing `message`.

## IsServiceInstalled

Returns `true` if a service with the given service name is installed, and reports via `querySucceeded` whether the query itself completed.

**In:** `serviceName`

**Out:** `querySucceeded` (plus `true`/`false` and `message`)

**Example.** Tell a genuine "not installed" answer apart from an invalid name or a Service Control Manager failure without interpreting `message`.

```csharp
if (!svc.IsServiceInstalled("MSSQLSERVER", out bool querySucceeded, out string msg))
{
    if (!querySucceeded)
        Logger.Error($"Could not check whether MSSQLSERVER is installed: {msg}");
    // else: querySucceeded is true and installed is false - genuinely not installed.
}
```

**Limits**

- **`false` with `querySucceeded` `true` and no `message` means the service is genuinely not installed.** `false` with `querySucceeded` `false` and a `message` means the query failed (invalid name, access denied, or Service Control Manager failure).
- **Checking for protection software:** trust a `false` result only when `querySucceeded` is `true`.

## IsRunningSimple

Returns `true` if a service with the given service name is installed and currently running.

**In:** `serviceName`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Check whether a service is running without caring beforehand whether it is installed.

```csharp
// A null message means the service exists and the answer is trustworthy;
// a non-null message explains why the check failed (e.g. not installed).
if (!svc.IsRunningSimple("MyBackgroundAgent", out string msg) && msg == null)
{
    // Running the check confirmed it: installed, but stopped.
}
```

**Limits**

- **`false` without a `message` means the service is installed, but not running.**
- **A service that is not installed returns `false` with a `message`** (the same as an invalid name, a Service Control Manager failure, or a status value that this component does not know).
- Use [`IsRunning`](#isrunning) if you would rather branch on a Boolean (`querySucceeded`) than check `message == null`.

## IsRunning

Returns `true` if a service with the given service name is installed and currently running, and reports via `querySucceeded` whether the query itself completed.

**In:** `serviceName`

**Out:** `querySucceeded` (plus `true`/`false` and `message`)

**Example.** Check that protection software is installed and running.

```csharp
bool running = svc.IsRunning("WinDefend", out bool querySucceeded, out string msg);
if (!querySucceeded)
    Logger.Error($"Not known: {msg}");   // also when no such service is installed
else if (!running)
    Logger.Error("WinDefend is installed, but it does not run.");
```

**Limits**

- **`false` without a `message` (`querySucceeded` `true`) means the service is installed, but not running.** `querySucceeded` is equivalent to `message == null`.
- **A service that is not installed returns `false` with `querySucceeded` `false` and a `message`** (the same as an invalid name, a Service Control Manager failure, or a status value that this component does not know).
- **Checking for protection software:** trust a `false` result only when `querySucceeded` is `true`.

## TryGetStatusAsServiceControllerStatus

Gets a service's current status as `System.ServiceProcess.ServiceControllerStatus`.

**In:** `serviceName`

**Out:** `status` (plus `true`/`false` and `message`)

**Example.** Read a service's status in a .NET caller that already references `System.ServiceProcess`.

```csharp
if (svc.TryGetStatusAsServiceControllerStatus("MSSQLSERVER", out ServiceControllerStatus status, out string msg))
{
    bool isRunning = status == ServiceControllerStatus.Running;
}
```

**Limits**

- **After a failure, `status` is `ServiceControllerStatus.Stopped`**, which is only the default value and not an answer. Use `status` only when the method returns `true`.
- Requires a reference to the `System.ServiceProcess` assembly. In Pega Robot Studio, use [`TryGetStatus`](#trygetstatus) to avoid that dependency.

## TryGetStatus

Gets a service's current status as the repository-owned `ServiceStatus` enum.

**In:** `serviceName`

**Out:** `status` (plus `true`/`false` and `message`)

**Example.** Read a service's status without needing a reference to `System.ServiceProcess`.

```csharp
if (svc.TryGetStatus("MSSQLSERVER", out ServiceStatus status, out string msg))
{
    bool isPausedOrPending = status == ServiceStatus.Paused || status == ServiceStatus.PausePending;
}
```

**Limits**

- **After a failure, `status` is `ServiceStatus.Stopped`**, which is only the default value and not an answer. Use `status` only when the method returns `true`.
- If Windows reports a status that this component does not know, the method returns `false` with a `message` (and `status` is `Stopped`), not a valid status.

## TryGetStartType

Gets a service's configured startup type, including `AutomaticDelayedStart`.

**In:** `serviceName`

**Out:** `startType` (plus `true`/`false` and `message`)

**Example.** Check whether a service will start automatically after a reboot.

```csharp
if (svc.TryGetStartType("MyBackgroundAgent", out ServiceStartType startType, out string msg))
{
    bool willAutoStart = startType == ServiceStartType.Automatic || startType == ServiceStartType.AutomaticDelayedStart;
}
```

**Limits**

- **After a failure, `startType` is `ServiceStartType.Manual`**, which is only the default value and not an answer. Use `startType` only when the method returns `true`.
- If reading the delayed-auto-start flag fails for an automatic service, or if Windows reports an unrecognized start mode, the method returns `false` with a `message`.

## ListServiceNames

Gets the service names of all installed services, without drivers.

**In:** nothing

**Out:** returns a `List<string>` of service names, **no message**

**Example.** Collect the names of all installed non-driver services into a list.

```csharp
List<string> allServices = svc.ListServiceNames();
bool hasSpooler = allServices.Contains("Spooler");
```

**Limits**

- **Empty also when the query failed, and without drivers. Do not check for protection software with it.** A caller without the right to list services (such as a remote logon) gets an empty list with no error. For one service, use [`IsServiceInstalled`](#isserviceinstalled) or [`IsRunning`](#isrunning) and check `querySucceeded`; for a list with failure reporting and optional drivers, use [`TryListServiceNamesDelimited`](#trylistservicenamesdelimited).
- Returns service name strings, not live `ServiceController` objects.

## ListServiceNamesDelimited

Gets the service names of all installed services as a single delimited string, for designers without a `List<string>` proxy.

**In:** `[delimiter = ","]`

**Out:** returns the names as one `string`, **no message**

**Example.** Read all installed service names as one string separated by `"/"`.

```csharp
string allNames = svc.ListServiceNamesDelimited(delimiter: "/");
string[] names = allNames.Length == 0 ? Array.Empty<string>() : allNames.Split('/');
```

**Limits**

- **Empty also when the query failed, and without drivers. Do not check for protection software with it.** A caller without the right to list services (such as a remote logon) gets an empty string with no error. Use [`IsServiceInstalled`](#isserviceinstalled), [`IsRunning`](#isrunning), or [`TryListServiceNamesDelimited`](#trylistservicenamesdelimited) instead.
- **Joins names without checking whether any name contains `delimiter`**, so splitting the text can split a name in two. A service name can contain a comma, so use `"/"` (which no service name can contain), or use [`TryListServiceNamesDelimited`](#trylistservicenamesdelimited), which returns `false` if a name contains `delimiter`.
- A `null` `delimiter` falls back to `","`. Returns service name strings, not live `ServiceController` objects.

## FindServiceNamesByDisplayName

Finds the service names of installed services whose display name matches `displayName`.

**In:** `displayName`, `[exactMatch = true]`

**Out:** returns a `List<string>` of matching service names, **no message**

**Example.** Find all services whose display name contains `"SQL Server"`.

```csharp
List<string> matches = svc.FindServiceNamesByDisplayName("SQL Server", exactMatch: false);
```

**Limits**

- **Empty also when the query failed, and without drivers. Do not check for protection software with it.** A null or empty `displayName`, no match, or a caller without the right to list services (such as a remote logon) all return an empty list with no error. Use [`IsServiceInstalled`](#isserviceinstalled), [`IsRunning`](#isrunning), or [`TryFindServiceNamesByDisplayNameDelimited`](#tryfindservicenamesbydisplaynamedelimited) instead.
- Display-name matching ignores case for both exact and substring matches. Returns service name strings, not live `ServiceController` objects.

## TryFindFirstServiceNameByDisplayName

Finds the service name as a scalar string when exactly one installed service matches `displayName`.

**In:** `displayName`, `[exactMatch = true]`

**Out:** `serviceName` (plus `true`/`false` and `message`)

**Example.** Look up a service name from its display name, then start it.

```csharp
if (svc.TryFindFirstServiceNameByDisplayName("SQL Server (MSSQLSERVER)", out string serviceName, out string msg))
{
    svc.StartServiceSimple(serviceName, timeoutMs: 60000, out msg);
}
```

**Limits**

- **Drivers are not searched.** Use [`TryFindServiceNamesByDisplayNameDelimited`](#tryfindservicenamesbydisplaynamedelimited) with `includeDrivers: true` to include drivers.
- Returns `false` with a `message` when `displayName` is null or empty, when the query fails, when no service matches, or when more than one service matches (in which case `message` names up to 10 matching services so you can narrow the text).
- Display-name matching ignores case for both exact and substring matches.

## FindServiceNamesByDisplayNameDelimited

Finds the service names matching `displayName`, joined into a single delimited string.

**In:** `displayName`, `[exactMatch = true]`, `[delimiter = ","]`

**Out:** returns the matching names as one `string`, **no message**

**Example.** Find SQL Server service names as a single delimited string separated by `"/"`.

```csharp
string sqlNames = svc.FindServiceNamesByDisplayNameDelimited("SQL Server", exactMatch: false, delimiter: "/");
```

**Limits**

- **Empty also when the query failed, and without drivers. Do not check for protection software with it.** A null or empty `displayName`, no match, or a caller without the right to list services (such as a remote logon) all return an empty string with no error. Use [`IsServiceInstalled`](#isserviceinstalled), [`IsRunning`](#isrunning), or [`TryFindServiceNamesByDisplayNameDelimited`](#tryfindservicenamesbydisplaynamedelimited) instead.
- **Joins names without checking whether any name contains `delimiter`**, so splitting the text can split a name in two. A service name can contain a comma, so use `"/"` (which no service name can contain), or use [`TryFindServiceNamesByDisplayNameDelimited`](#tryfindservicenamesbydisplaynamedelimited), which returns `false` if a name contains `delimiter`.
- Display-name matching ignores case for both exact and substring matches. A `null` `delimiter` falls back to `","`.

## TryListServiceNamesDelimited

Gets the service names of all installed services as a delimited string, optionally including drivers, and returns `false` with a `message` if the query fails.

**In:** `[includeDrivers = false]`, `[delimiter = ","]`

**Out:** `serviceNames` (plus `true`/`false` and `message`)

**Example.** List all services and drivers, and detect if Windows refused the query.

```csharp
if (!svc.TryListServiceNamesDelimited(out string names, out string msg, includeDrivers: true, delimiter: "/"))
{
    Logger.Error($"Could not list services: {msg}");
}
else if (names.Length > 0)
{
    string[] all = names.Split('/'); // no service name contains "/"
}
```

**Limits**

- **`true` with an empty `serviceNames` means nothing was found** (the query succeeded). `false` with a `message` means the query failed or a found name contained `delimiter`.
- A service name can contain a comma, so use `delimiter: "/"` (which no service name can contain) when splitting the result. A `null` or empty `delimiter` falls back to `","`.
- Drivers are excluded unless `includeDrivers` is `true`. Returns service name strings, not live `ServiceController` objects.

## TryFindServiceNamesByDisplayNameDelimited

Finds installed services matching `displayName` as a delimited string, optionally including drivers, and returns `false` with a `message` if the query fails.

**In:** `displayName`, `[exactMatch = true]`, `[includeDrivers = false]`, `[delimiter = ","]`

**Out:** `serviceNames` (plus `true`/`false` and `message`)

**Example.** Search services and drivers for protection software by display name, and know when the query failed.

```csharp
if (!svc.TryFindServiceNamesByDisplayNameDelimited("Defender", out string names, out string msg,
        exactMatch: false, includeDrivers: true, delimiter: "/"))
    Logger.Error($"Could not check: {msg}");
else if (names.Length == 0)
    Logger.Error("No service or driver has Defender in its display name.");
else
{
    string[] found = names.Split('/'); // no service name contains "/"
}
```

**Limits**

- **`true` with an empty `serviceNames` means nothing matched** (the query succeeded). `false` with a `message` means `displayName` was null or empty, the query failed, or a matching name contained `delimiter`.
- A service name can contain a comma, so use `delimiter: "/"` (which no service name can contain) when splitting the result. A `null` or empty `delimiter` falls back to `","`.
- Display-name matching ignores case for both exact and substring matches. Drivers are excluded unless `includeDrivers` is `true`.
