# Uptime

[Find a method](../../../CrossReference.md#sessionutils-uptime) · [Exact signatures](../README.md#uptime) · [All pages](README.md)

How long the session has been logged on, and how long the machine has been
running.

**For every method on this page**

- The result is `true` or `false`, and `message` says why when a call fails.
- The two methods read two different clocks: see
  [Two unrelated clocks](#two-unrelated-clocks) below.

**On this page:** [GetCurrentSessionUptime](#getcurrentsessionuptime) · [GetSystemUptime](#getsystemuptime)

## GetCurrentSessionUptime

Gets how long the calling process's own session has been logged on, in
milliseconds.

**In:** nothing

**Out:** milliseconds

**Example.** The automation logs how long its session has been up, alongside
other health metrics.

```csharp
if (session.GetCurrentSessionUptime(out long milliseconds, out string message))
{
    TimeSpan uptime = TimeSpan.FromMilliseconds(milliseconds);
    // e.g. log "session up for 2h 14m" alongside other automation health metrics
}
```

**Limits**

- It returns `false` when Windows has no logon time for the session:
  `message` says so.
- **The result is 0 when the clock was set back** before the logon time, for
  example by a clock adjustment or a virtual-machine snapshot: the method
  never reports a negative duration.
- Use `milliseconds` only when the result is `true`: a failed call leaves
  it at 0, which can look like "logged on just now".

## GetSystemUptime

Gets how long the machine has been running since it last booted, in
milliseconds.

**In:** nothing

**Out:** milliseconds

**Example.** A machine that has not booted for a month goes back to its
owner for a scheduled reboot.

```csharp
if (session.GetSystemUptime(out long milliseconds, out string message))
{
    if (TimeSpan.FromMilliseconds(milliseconds) > TimeSpan.FromDays(30))
    {
        // Flag the machine for a scheduled reboot before the next run.
    }
}
```

**Limits**

- The count is machine-wide, not session-scoped, and it does not wrap.
- Use `milliseconds` only when the result is `true`: a failed call leaves
  it at 0, which can look like "just booted".

## Two unrelated clocks

Do not use one to infer the other. A machine reboot ends every session on it,
so a session can never outlive one - but its client can disconnect and
reconnect over RDP any number of times without resetting its logon time,
while a freshly logged-on session on a machine that has been running for
weeks will report a much smaller uptime than the machine's own. Neither value
can be derived from the other.
