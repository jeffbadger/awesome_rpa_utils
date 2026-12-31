# DesktopAndLock

[Find a method](../../../CrossReference.md#sessionutils-desktop) · [Exact signatures](../README.md#desktop) · [All pages](README.md)

Is the workstation locked, is the input desktop available, and is the session
interactive.

> [!WARNING]
> These three checks answer genuinely different questions. Read all three
> before picking one - they are not interchangeable, and a UAC prompt can make
> `IsWorkstationLocked` and `IsInputDesktopAvailable` disagree with each other
> at the same instant, correctly.

**For every method on this page**

- `false` does not always mean that the answer is "no": it can also mean that
  the check failed. The `querySucceeded` output - not on the `Simple` forms -
  tells them apart.
- An answer is about the one moment of the check.

**On this page:** [IsWorkstationLocked, IsWorkstationLockedSimple](#isworkstationlocked-isworkstationlockedsimple) · [IsSessionInteractive, IsSessionInteractiveSimple](#issessioninteractive-issessioninteractivesimple) · [IsInputDesktopAvailable, IsInputDesktopAvailableSimple](#isinputdesktopavailable-isinputdesktopavailablesimple) · [What querySucceeded tells you](#what-querysucceeded-tells-you) · [An answer is about one moment](#an-answer-is-about-one-moment)

## IsWorkstationLocked, IsWorkstationLockedSimple

- `IsWorkstationLockedSimple`: Tells if the workstation is locked, by the
  authoritative session-flags check.
- `IsWorkstationLocked`: The same check, and it also says whether Windows
  could answer it.

**In:** nothing

**Out:** querySucceeded (`IsWorkstationLocked`)

**Example.** The automation does not type into a locked screen: it waits out
a lock instead.

```csharp
if (session.IsWorkstationLockedSimple(out string message))
{
    // Locked - any UI automation attempted now will fail. Wait it out
    // (see Wait.md) or abort with a clear diagnosis.
}
bool locked = session.IsWorkstationLocked(out bool querySucceeded, out string lockMessage);
bool surelyUnlocked = querySucceeded && !locked;
```

The check is not affected by a transient secure-desktop switch (a UAC prompt,
Ctrl+Alt+Del). The outputs of `IsWorkstationLocked`:

| Lock state | Returns | `querySucceeded` |
|---|---|---|
| Locked | `true` | `true` |
| Not locked | `false` | `true` |
| Windows does not know | `false` | `false` |
| The check failed | `false` | `false` |

**Limits**

- **`false` does not prove that the workstation is unlocked.** The check can
 have failed, or Windows does not know the lock state (it says
 so for session 0, the session of the Windows services). Unlocked is only
 `false` with `querySucceeded` `true`. Before you type, click or disconnect,
 use `IsWorkstationLocked` instead of `IsWorkstationLockedSimple`, or wait
 with [WaitForWorkstationUnlocked](Wait.md#waitforworkstationunlocked-waitforworkstationunlockedsimple).
- A disconnected session counts as locked: Windows 11 said "locked" for a
  disconnected Remote Desktop session until it was connected again.

## IsSessionInteractive, IsSessionInteractiveSimple

- `IsSessionInteractiveSimple`: Tells if the calling session has a visible
  window station.
- `IsSessionInteractive`: The same check, and it also says whether Windows
  could answer it.

**In:** nothing

**Out:** querySucceeded (`IsSessionInteractive`)

**Example.** A bot that runs as a plain Windows service has no window
station: it checks before it attempts any UI automation.

```csharp
bool interactive = session.IsSessionInteractive(out bool querySucceeded, out string message);
session.IsSessionInteractiveSimple(out string simpleMessage); // the same check, without querySucceeded
if (!querySucceeded)
    Log("could not read the visibility of the window station: " + message);
else if (!interactive)
{
    // No visible window station - typically a Windows service in Session 0.
}
```

**Limits**

- **`false` with `querySucceeded` `true` is a real "no".** A session without
  a visible window station counts as "not interactive": a plain Windows
  service in Session 0, independent of lock/desktop state.
- `querySucceeded` is `false` only when the check itself failed, for example
  when Windows cannot report the visibility of the window station: then both
  outputs are `false`, and `message` explains the failure. See
  [What querySucceeded tells you](#what-querysucceeded-tells-you) below.

## IsInputDesktopAvailable, IsInputDesktopAvailableSimple

- `IsInputDesktopAvailableSimple`: Tells if the `Default` input desktop is
  open and the workstation is unlocked.
- `IsInputDesktopAvailable`: The same check, and it also says whether Windows
  could answer it.

**In:** nothing

**Out:** querySucceeded (`IsInputDesktopAvailable`)

**Example.** A UAC prompt that the automation itself expects to close
shortly: wait out the interval when the desktop is not usable.

```csharp
bool available = session.IsInputDesktopAvailable(out bool querySucceeded, out string message);
session.IsInputDesktopAvailableSimple(out string simpleMessage); // the same check, without querySucceeded
if (!querySucceeded)
    Log("could not read the lock state: " + message);
else if (!available)
    Log("desktop not usable now: " + message);
```

Both forms check the desktop first and ask Windows for the lock state only
on `Default`. Windows 11 can show the lock screen clock on `Default`. A
secure UAC prompt can make the desktop unavailable while the workstation
remains unlocked. The outputs of `IsInputDesktopAvailable`:

| Input desktop | Lock state | Returns | `querySucceeded` |
|---|---|---|---|
| Cannot open or different from `Default` | Skipped | false | true |
| Cannot read the name | Skipped | false | false |
| `Default` | Unlocked | true | true |
| `Default` | Locked | false | true |
| `Default` | Unknown | false | false |
| `Default` | Query failed | false | false |

**Limits**

- **`false` with `querySucceeded` `true` is a real "no".** The desktop could
  not be opened, or it is not `Default` (a lock screen or a secure-desktop
  prompt is likely showing), or the workstation is locked.
- `querySucceeded` is `false` when Windows does not know the lock state or
  when a query failed. For an unknown state, `message` includes the raw
  Windows value. If Windows always reports an unknown state, availability
  stays `false`.
- Windows Server and Citrix were not tested.

## What querySucceeded tells you

An inaccessible desktop is a known answer, so `querySucceeded` is true.
A failed query gives false. For both the desktop and lock checks, an
unknown lock state also gives false when the lock flag is read.

## An answer is about one moment

Windows can take a fraction of a second to report a lock.
As a UAC prompt starts, Windows can still report an unlocked `Default` desktop
until it switches to the secure desktop. Both availability methods can return true during that interval.
The screen can also lock or a UAC prompt can open directly after a check.
No check can prevent that. So:

- Check directly before the step that needs the desktop, not once at the start.
- After the step, check that it did what you wanted (the text is in the field,
  the window is open).
- Never let an automation type a password only because a check said "unlocked"
  some steps earlier.
