# Wait

[Find a method](../../../CrossReference.md#sessionutils-wait) · [Exact signatures](../README.md#wait) · [All pages](README.md)

Polling for a session, desktop or lock state to change.

> [!WARNING]
> **`false` from a wait method is also the result when the time is over.**
> The `timedOut` output tells the two apart - the `Simple` forms do not have
> it, and `message` has text in both cases.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, the wait failed or the
  time is over, and `message` says what happened.
- **`timeoutMs` 0 checks one time, immediately.** A negative `timeoutMs`, or
  a `pollIntervalMs` of 0 or less, returns `false` with a message.
- The wait keeps the calling thread until it ends. Pega Robot Studio
  automations run steps on one thread, so no other step can stop a wait that
  is running.
- Every `WaitFor...` method also has a `Simple` form without the `timedOut`
  output.

**On this page:** [WaitForSessionConnectState, WaitForSessionConnectStateSimple](#waitforsessionconnectstate-waitforsessionconnectstatesimple) · [WaitForInputDesktopAvailable, WaitForInputDesktopAvailableSimple](#waitforinputdesktopavailable-waitforinputdesktopavailablesimple) · [WaitForWorkstationUnlocked, WaitForWorkstationUnlockedSimple](#waitforworkstationunlocked-waitforworkstationunlockedsimple)

## WaitForSessionConnectState, WaitForSessionConnectStateSimple

- `WaitForSessionConnectState`: Polls until a session has the wanted connect
  state, and reports whether the time was over.
- `WaitForSessionConnectStateSimple`: The same wait, without `timedOut`.

**In:** sessionId, expectedState, timeoutMs, pollIntervalMs

**Out:** timedOut (`WaitForSessionConnectState`)

**Example.** After a disconnect request
([Actions](Actions.md#disconnectsession-disconnectcurrentsession)), the
automation asks Windows until the session is really disconnected, up to
30 seconds.

```csharp
bool reached = session.WaitForSessionConnectState(
    sessionId, SessionConnectState.Disconnected, timeoutMs: 30000, pollIntervalMs: 500,
    out bool timedOut, out string message);
if (!reached)
{
    // `false` also when the time is over: `timedOut` is true then.
    // A timeout message has the last observed state; a failed lookup has
    // the Windows error instead.
    bool endedByTimeout = timedOut;
}

// The Simple form has the same wait, without the timedOut output:
bool reachedSimple = session.WaitForSessionConnectStateSimple(
    sessionId, SessionConnectState.Disconnected, 30000, 500, out string simpleMessage);
```

**Limits**

- **`false` is also the result when the time is over**: `timedOut` is `true`
  then, and `message` names the last observed connect state. The `Simple`
  form does not have `timedOut`: read `message` to tell failed and timed-out
  apart.
- A failed lookup of the connect state ends the wait at once, with
  `timedOut` = `false`: the wait cannot read a session it cannot ask about. A
  session with that ID not existing is such a failure.

## WaitForInputDesktopAvailable, WaitForInputDesktopAvailableSimple

- `WaitForInputDesktopAvailable`: Waits until the `Default` input desktop is
  available and the workstation is unlocked, and reports whether the time was
  over.
- `WaitForInputDesktopAvailableSimple`: The same wait, without `timedOut`.

**In:** timeoutMs, pollIntervalMs

**Out:** timedOut (`WaitForInputDesktopAvailable`)

**Example.** Useful after a UAC prompt that you expect to close shortly,
or after somebody locked the screen and is due to unlock it.

```csharp
bool available = session.WaitForInputDesktopAvailable(
    timeoutMs: 60000, pollIntervalMs: 1000, out bool timedOut, out string message);

// The Simple form has the same wait, without the timedOut output:
bool availableSimple = session.WaitForInputDesktopAvailableSimple(
    60000, 1000, out string simpleMessage);
```

**Limits**

- Both forms wait for the
  [`Default` input desktop](DesktopAndLock.md#isinputdesktopavailable-isinputdesktopavailablesimple)
  and confirmation that the workstation is unlocked. A different desktop, a
  locked workstation or an unknown lock state keeps the wait going.
  When Windows does not let the automation open the input desktop, for
  whatever reason, that counts as "not available", and the wait goes on until
  the timeout.
- A failed desktop-name or lock query ends the wait immediately with
  `timedOut` = `false`.
- **`false` is also the result when the time is over**: `timedOut` is `true`
  then, and the message includes the last check. The `Simple` form does not
  have `timedOut`.

## WaitForWorkstationUnlocked, WaitForWorkstationUnlockedSimple

- `WaitForWorkstationUnlocked`: Waits until the workstation is unlocked by
  somebody else, and reports whether the time was over.
- `WaitForWorkstationUnlockedSimple`: The same wait, without `timedOut`.

**In:** timeoutMs, pollIntervalMs

**Out:** timedOut (`WaitForWorkstationUnlocked`)

**Example.** The bot waits for a colleague to unlock the machine; it never
unlocks anything itself, by design.

```csharp
bool unlocked = session.WaitForWorkstationUnlocked(
    timeoutMs: 120000, pollIntervalMs: 2000, out bool timedOut, out string message);
if (!unlocked)
{
    // Not unlocked, as far as Windows can tell - someone needs to unlock it
    // manually before this automation can proceed with desktop interaction.
    if (timedOut)
    {
        // The time is over. If the lock state was still unknown, message says so.
    }
}

// The Simple form has the same wait, without the timedOut output:
bool unlockedSimple = session.WaitForWorkstationUnlockedSimple(
    120000, 2000, out string simpleMessage);
```

**Limits**

- This only *observes* an externally-driven unlock (someone else unlocking
  the machine, or a scheduled unlock policy) - it never performs an unlock
  itself, by design.
- **While Windows does not know the lock state, the wait goes on.** It
  returns `true` only when Windows said "not locked". If the state is still
  unknown at the timeout, `timedOut` is `true` and `message` says so:
  the timeout message includes the last check for an unknown state.
- For session 0 (the Windows services), Windows 11 gave "unknown" or an error
  when it was measured, never "locked" or "not locked". There, the wait cannot
  succeed: check [IsRunningAsServiceSession](Identity.md#isrunningasservicesession) first.
- A check that fails ends the wait at once, with `timedOut` = `false`.
- **`false` is also the result when the time is over**: `timedOut` is `true`
  then, and there is text in `message`. The `Simple` form does not have
  `timedOut`.
