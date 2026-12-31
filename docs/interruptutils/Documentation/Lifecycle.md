# Lifecycle

[Find a method](../../../CrossReference.md#interruptutils-lifecycle) · [Exact signatures](../README.md#lifecycle) · [All pages](README.md)

Start and stop the watch, and pause it around a step that drives a dialog itself.

**For every method on this page**

- `Start`, `Stop`, `Pause` and `Resume` return `true` or `false`. When it is `false`, `message` says why. `IsRunning` has no `message`: its
  result is the answer.
- Rules, counts and the log are kept when the watch stops.
- **A click already issued can still take effect** after `Pause`, [`SetRuleEnabled`](Rules.md#setruleenabled),
  [`RemoveRule`](Rules.md#removerule) and [`ClearRules`](Rules.md#clearrules) return. No new click starts.

**On this page:** [Start](#start) · [Stop](#stop) · [IsRunning](#isrunning) · [Pause](#pause) · [Resume](#resume) · [When a popup is looked at](#when-a-popup-is-looked-at) · [Only one instance watches at a time](#only-one-instance-watches-at-a-time) · [A popup that keeps coming back](#a-popup-that-keeps-coming-back) · [How many windows are watched](#how-many-windows-are-watched) · [Clean-up of the component](#clean-up-of-the-component)

## Start

Starts watching. From then on, popups that match a rule are dismissed on background threads, and the automation carries on.

**In:** [sweepIntervalMs = 1000] [maxAttempts = 3] [maxDismissalsPerMinute = 20]

| Setting | Default | Meaning |
|---|---|---|
| `sweepIntervalMs` | 1000 | How often (0-60000 ms) to scan every visible window as a safety net. It finds popups that were already open at `Start`, popups whose application raises no standard window events, and windows the event hook cannot see. `0` relies on events alone. |
| `maxAttempts` | 3 | How many times (1-10) to try to dismiss one popup before reporting `PopupDismissFailed`. A click that got no answer is never repeated: see [Rules](Rules.md#when-a-click-gets-no-answer). |
| `maxDismissalsPerMinute` | 20 | How many popups (1-1000) one rule may dismiss in a minute before it stops itself. |

**Out:** nothing besides the result and `message`

**Example.** The automation starts the handler before its long steps, and stops it at the end.

```csharp
interrupt.AddDismissRuleByText("keep-session", "Session Timeout", "", "ClaimsApp", "Yes", out _);

if (!interrupt.Start(out string message))
{
    Logger.Error($"Interrupt handler did not start: {message}");
}

// ... the automation carries on, including long waits ...

interrupt.Stop(out _);
```

The same with all settings, here with their default values:

```csharp
interrupt.Start(out _, sweepIntervalMs: 1000, maxAttempts: 3, maxDismissalsPerMinute: 20);
```

**Limits**

- **It stops any other `InterruptUtils` that is still running**, in this process or another one in the same Windows session. An older build
  without the guard cannot be found or stopped, and keeps running until its process is closed. See
  [Only one instance watches at a time](#only-one-instance-watches-at-a-time).
- It returns as soon as the window-event hooks are installed (normally a few milliseconds), not after any popup has been handled. It waits at
  most 5 seconds for the system to install them, and before that up to about 5 seconds for another instance to stop.
- It returns `false` if it is already running, a setting is out of range, window events are unavailable in this session, a previous
  run is still shutting down, another instance would not stop, or the component is disposed.
- **Attended sessions only.** Window events are not delivered while the screen is locked or on a secure desktop (a UAC prompt, the lock
  screen). So it suits an attended session, or an unattended one with an active desktop.
- With `sweepIntervalMs: 0` there is no periodic scan. Popups that were already open at `Start`, and popups of applications that raise no
  standard window events, are then not found. See [When a popup is looked at](#when-a-popup-is-looked-at).
- A rule that dismissed `maxDismissalsPerMinute` popups in the last minute stops itself. `Stop` and `Start` do not turn it on again. See
  [A popup that keeps coming back](#a-popup-that-keeps-coming-back).
- At most 2,000 windows are watched at the same time, and 1,000 of one process. See [How many windows are watched](#how-many-windows-are-watched).
- It does not end a [`Pause`](#pause). Only `Resume` does.

## Stop

Stops watching: it removes the window-event hooks and ends both threads. Rules, counts and the log are kept, so `Start` can go on later. It also
succeeds when the watch was not running.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The long step is done. The log is still there after the stop.

```csharp
interrupt.Stop(out _);
interrupt.GetLogJson(20, out string json, out _);
```

**Limits**

- If the worker is in the middle of a click on a very slow application, it finishes that click, starts no other, and then ends. `Stop` waits
  for it at most a few seconds, so that click can still take effect after `Stop` returns. A `Start` in that moment returns `false` and says that the
  previous run is still shutting down.
- Do not call it from an event handler: see [Events](Events.md).

## IsRunning

Returns `true` while the handler is watching.

**In:** nothing

**Out:** returns `true` while watching, **no message**

**Example.** Before a long step that depends on the watch, the automation looks if it still runs.

```csharp
if (!interrupt.IsRunning())
    interrupt.Start(out _);
```

**Limits**

- **It can be `false` although you did not call `Stop`.** Another instance, or any program in the same Windows session, can stop the watch. Look
  at it before a long step that depends on the watch. See [Only one instance watches at a time](#only-one-instance-watches-at-a-time).
- It is also `true` while the handler is [paused](#pause).
- Do not call `Start` again and again without a limit when it is `false`: two programs that each start again stop each other forever.

## Pause

Stops the handler from touching popups until `Resume`, without stopping the watch. Use it around a step that drives a dialog itself.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** A rule that matches a popup you *want* to handle in a step would take it from you. Say
the automation clicks Save in another application and then drives the Save As dialog with
[DialogUtils](../../dialogutils/README.md), while a broad rule for that application's "Save" dialogs is active:

```csharp
interrupt.Pause(out _);
try
{
    dialog.WaitForDialog("Save As", 10000, 100, out IntPtr hDialog, exactMatch: true);
    dialog.SubmitFileDialog(hDialog, @"C:\Reports\claims.csv", out _);
}
finally
{
    interrupt.Resume(out _);
}
```

To exclude one kind of popup for a longer stretch instead, switch just that rule off with
[`SetRuleEnabled`](Rules.md#setruleenabled).

Popups owned by the automation's own process are never touched, so a dialog your own
process shows needs neither.

**Limits**

- **A click already issued can still take effect after this returns.** The method waits for a dismissal that is under way, and no new one
  starts. That can take a few seconds against a slow application. But a click that got no answer within 2 seconds can still work later.
- While paused, popups are noticed but not touched, and watch-only rules report nothing. A popup that opens and closes during the pause is
  not reported at all.
- It stays paused until `Resume`, also over `Stop` and `Start`. So put `Resume` in a `finally`.

## Resume

Lets the handler dismiss popups again after `Pause`. Any popup that appeared meanwhile and is *still open* is then dealt with, so a genuine
interruption that arrived during the step is not lost.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The step that drives its own dialog is done.

```csharp
interrupt.Resume(out _);
```

## When a popup is looked at

**A window announces itself before its controls exist.** So a popup is looked at again at about 0, 150, 400, 1000 and 2000 ms after it is first
seen, until a rule matches, it is dismissed, or it goes away.

**A periodic scan backs up the events.** Every `sweepIntervalMs` (default 1 s) the worker also checks every visible top-level window. That finds:

- popups that were already open when you called `Start`,
- popups whose applications do not raise standard window events. Electron and Java applications may not raise them,
- windows in the automation's own process, which the event hook cannot see. They are never touched.

Pass `0` to rely on events alone.

## Only one instance watches at a time

Starting an instance stops any other `InterruptUtils` that is still running, whether it is
in the same process or another one in the same Windows session (a named mutex says who is
watching; a named event asks the holder to stop). So a host that creates a new component for
each run, or never stops or disposes the old one, cannot leave an earlier instance dismissing
popups in the background. `Start` waits up to about five seconds for the other instance to stop,
and returns `false` with a message if it has not by then. The instance that was stopped keeps its
rules, counts and log, and `IsRunning` on it returns `false`; starting it again stops the newer
one. A `Start` that is refused for any other reason stops nothing. If the process that was
watching ends without stopping, the next `Start` simply takes over.

**The instance that was stopped tells you**: it raises `InterruptError` and writes an `Error` entry in the log. Any program in the same Windows
session can ask for such a stop, or hold the guard so that `Start` returns `false`. So look at `IsRunning` before a long step that
depends on the watch. A handler of `InterruptError` may call `Start`, but not without a limit: two programs that each start again stop
each other forever.

This works between builds that include this guard. An older build has no guard, cannot be found or
asked to stop, and keeps running until its process is closed. Because `Start` can wait up to about five
seconds for another instance to stop before it installs the window-event hooks (which can take up to five
seconds themselves), a `Start` that has to displace another instance can take noticeably longer than
usual.

If the system will not let the component create the named mutex and event (for example another
account or a higher-privilege process created them first), `Start` goes ahead without the guard. It says so with an
`InterruptError` and an `Error` entry in the log: another instance can then be watching too.

## A popup that keeps coming back

If a rule's popup reappears every time it is dismissed - the application is complaining
about something the click does not fix - the handler would click it forever. Instead a
rule that has dismissed `maxDismissalsPerMinute` popups within a minute **stops itself**:
it raises `InterruptError` and is listed as `"stopped": true` by `ListRulesJson`. Its
popup is then left open, so the problem is visible instead of hidden.

While stopped, the rule still claims its popup, so a later rule does not act on it, and the popup stays counted by
[`HasUnresolvedPopup`](Results.md#hasunresolvedpopup).

Sort out why it recurs, then `SetRuleEnabled(rule, true, ...)` turns the rule back on.

## How many windows are watched

At most 2,000 windows are watched at the same time, and at most 1,000 of one process, so a program with very many windows does not hide the popups of
others. When a limit is reached, one `InterruptError` names it. A new popup beyond the limit is not seen until some
windows are closed; the periodic scan then finds it. Two or more programs together can still fill the table.

## Clean-up of the component

Disposing the component stops the
watch. It is safe to dispose while running: the hook is removed and both threads end.
If the worker is in the middle of a click on a very slow application, it finishes that
click, starts no other, and then ends.
