# IdleTime

[Find a method](../../../CrossReference.md#sessionutils-idletime) · [Exact signatures](../README.md#idletime) · [All pages](README.md)

Milliseconds since the last keyboard or mouse input.

**For every method on this page**

- The result is `true` or `false`, and `message` says why when a call fails.

**On this page:** [GetIdleTimeMilliseconds](#getidletimemilliseconds)

## GetIdleTimeMilliseconds

Gets how long since the last keyboard or mouse input in the calling process's
own session, in milliseconds.

**In:** nothing

**Out:** idleMilliseconds

**Example.** A bot on a shared machine closes out when nobody has used it
for a while; it reads the idle time before it sends its own first input.

```csharp
if (session.GetIdleTimeMilliseconds(out long idleMilliseconds, out string message))
{
    if (idleMilliseconds > 5 * 60 * 1000)
    {
        // No keyboard/mouse input for 5+ minutes. This is a hint that nobody
        // uses this session, not proof: a person can read the screen or watch
        // a long-running program without any input.
    }
}
```

**Limits**

- **It reflects only local input to the calling process's own session** -
  another session's idle time cannot be observed this way. There is no
  per-session variant of this method, unlike most of the rest of this
  component.
- **Input from a program counts too.** Keys and clicks that this automation
  sends start the idle time again from 0. So read the idle time before the
  automation sends its first input, not after it.
- A program can also send input with a time stamp of its own. A time stamp up
  to one day in the future gives an idle time of 0. So a long idle time is a
  hint, and not proof, that nobody uses the session.
- Use `idleMilliseconds` only when the result is `true`: a failed call leaves
  it at 0, which can look like "input just now".
