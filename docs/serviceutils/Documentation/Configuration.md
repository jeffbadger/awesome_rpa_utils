# Configuration

[Find a method](../../../CrossReference.md#serviceutils-configuration) · [Exact signatures](../README.md#configuration) · [All pages](README.md)

Change a Windows service's configured startup type.

**For every method on this page**

- `serviceName` takes only the service name (`Spooler`), not the display name (`Print Spooler`). A display name gives `"No Windows service named ..."`; use [`TryFindFirstServiceNameByDisplayName`](Query.md#tryfindfirstservicenamebydisplayname) first. A name containing `/`, `\` or a NUL character is refused.
- Returns `true` or `false` with a `message`, and never throws.

**On this page:** [SetStartType](#setstarttype) · [Drivers are refused](#drivers-are-refused)

## SetStartType

Sets a service's configured startup type, including `AutomaticDelayedStart`.

**In:** `serviceName`, `startType`

**Out:** nothing besides `true`/`false` and `message`

**Example.** Set a service to start automatically on boot, or with delayed auto-start so it does not compete with other services at boot.

```csharp
if (!svc.SetStartType("MyBackgroundAgent", ServiceStartType.Automatic, out string msg))
{
    // Not elevated, no such service, a driver, or the SCM refused - msg says which.
}

svc.SetStartType("MyBackgroundAgent", ServiceStartType.AutomaticDelayedStart, out msg);
```

**Warning:** a disabled service does not start any more, and neither does a
service that depends on it. Do not disable a service that Windows or your
protection software needs. Note the old value from [`TryGetStartType`](Query.md#trygetstarttype) first.

```csharp
svc.SetStartType("SomeUnwantedService", ServiceStartType.Disabled, out string msg);
```

**Limits**

- **`SetStartType` can harm the computer.** It refuses drivers, because a wrong start type there can leave Windows unable to start (see [Drivers are refused](#drivers-are-refused)). It does change every other service. With `Disabled`, a service that Windows or your protection software needs does not start any more, and neither does a service that depends on it. Note the old value from [`TryGetStartType`](Query.md#trygetstarttype) first.
- Refuses `ServiceStartType.Boot` and `ServiceStartType.System`, which are only for drivers, and refuses driver services.
- Changing the startup type and the delayed-auto-start flag takes two Windows calls (`ChangeServiceConfig` and `ChangeServiceConfig2`). If Windows accepts only a part of the change, the old startup type is put back, and `message` says whether that worked.
- Reconfiguring most services requires administrator rights. A non-elevated caller gets `false` with an `"Access is denied"` message — there is no built-in elevation (pair with `CommandLineUtils.RunElevated` if needed).

## Drivers are refused

`SetStartType` does not change drivers, and it refuses `Boot` and `System`, which
are only for drivers. A wrong start type of a driver can leave Windows unable to
start.
