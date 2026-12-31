# Lifecycle

[Find a method](../../../CrossReference.md#browserinterruptutils-lifecycle) · [Exact signatures](../README.md#lifecycle) · [All pages](README.md)

Start and stop the watch, and pause it around a step that drives a popup itself.

**For every method on this page**

- `Start`, `Stop`, `Pause` and `Resume` return `true` or `false`. When it is `false`, `message` says why. `IsRunning` has no `message`: its
  result is the answer.
- Rules, counts and the log are kept when the watch stops.
- **A click already issued may still take effect** after `Stop`, `Pause`, [`SetRuleEnabled`](Rules.md#setruleenabled),
  [`SetRuleSites`](Rules.md#setrulesites), [`RemoveRule`](Rules.md#removerule) and [`ClearRules`](Rules.md#clearrules) return. No new click starts.

**On this page:** [Start](#start) · [Stop](#stop) · [IsRunning](#isrunning) · [Pause](#pause) · [Resume](#resume) · [Pause can block on a hung browser](#pause-can-block-on-a-hung-browser) · [An already-issued dismissal may still take effect](#an-already-issued-dismissal-may-still-take-effect) · [When a popup is looked at](#when-a-popup-is-looked-at) · [How page overlays are found](#how-page-overlays-are-found) · [Very large pages](#very-large-pages) · [A dismissal is confirmed before it is counted](#a-dismissal-is-confirmed-before-it-is-counted) · [A popup that goes away on its own is forgotten](#a-popup-that-goes-away-on-its-own-is-forgotten) · [A popup that keeps coming back](#a-popup-that-keeps-coming-back) · [Only one instance watches at a time](#only-one-instance-watches-at-a-time) · [Clean-up of the component](#clean-up-of-the-component)

## Start

Starts watching. From then on, popups that match a rule are dismissed on background threads, and the automation carries on.

**In:** [sweepIntervalMs = 1000] [overlaySweepIntervalMs = 2000] [maxAttempts = 3] [maxDismissalsPerMinute = 20] [maxOverlayNodes = 5000] [maxOverlayDepth = 50]

| Setting | Default | Meaning |
|---|---|---|
| `sweepIntervalMs` | 1000 | How often (0-60000 ms) to scan the browser's top-level windows for native dialogs as a safety net. It finds dialogs that were already open at `Start` and ones the UI Automation event missed. `0` relies on events alone. Only visible windows of a process some enabled native rule names (or that a page-overlay rule wants to watch) are examined; a rule added later is applied to already-open windows on the next scan. |
| `overlaySweepIntervalMs` | 2000 | How often (0-60000 ms) to walk every watched browser window's page for overlays. `0` turns the periodic walk off (overlays are then found only at the start of the watch and when the browser signals a page change). A value above 0 is raised to 500 ms, because each walk makes the browser work. After a slow walk the next one comes later: see [Very large pages](#very-large-pages). |
| `maxAttempts` | 3 | How many times (1-10) to try to dismiss one popup before reporting `PopupDismissFailed`. |
| `maxDismissalsPerMinute` | 20 | How many popups (1-1000) one rule may dismiss in a minute before it stops itself. |
| `maxOverlayNodes` | 5000 | The most elements (1-100000) one overlay walk may look at. It does not limit what the browser must send: that is always the whole page. |
| `maxOverlayDepth` | 50 | The deepest (1-1000) level that one overlay walk may look at. UI Automation gives at most about 500 levels, so a higher value finds no more. |

**Out:** nothing besides the result and `message`

**Example.** The automation starts the handler before its long steps, and stops it at the end.

```csharp
browserInterrupt.AddPageOverlayDismissRuleByName(
    "confirm-ok", "intranet.example says", "", "chrome", "OK", out _, roleContains: "dialog");

if (!browserInterrupt.Start(out string message))
{
    Logger.Error($"Browser interrupt handler did not start: {message}");
}

// ... the automation carries on, including long waits ...

browserInterrupt.Stop(out _);
```

The same with all settings, here with their default values:

```csharp
browserInterrupt.Start(out _, sweepIntervalMs: 1000, overlaySweepIntervalMs: 2000,
    maxAttempts: 3, maxDismissalsPerMinute: 20, maxOverlayNodes: 5000, maxOverlayDepth: 50);
```

**Limits**

- **It stops any other `BrowserInterruptUtils` that is still running and has this guard**, in this process or another one in the same Windows session. It
  does not stop an `InterruptUtils`. See [Only one instance watches at a time](#only-one-instance-watches-at-a-time).
- **Headless browsers are not supported**: they have no window and no UI Automation tree, so there is nothing to watch. `Start` still returns `true`.
- **Attended sessions only.** UI Automation events are not delivered while the screen is locked or on a secure desktop (a UAC prompt, the lock
  screen). So it suits an attended session, or an unattended one with an active desktop.
- **UI Automation must see the browser.** In a browser or an embedded web view that does not expose it, no rule will ever match.
- It returns as soon as the hooks are installed (normally milliseconds), not after any popup has been handled. It waits at most 5 seconds for the hooks,
  and before that up to about 5 seconds for another instance to stop.
- It returns `false` if it is already running, a setting is out of range, UI Automation events could not be started in this session, a previous run
  is still shutting down, another instance would not stop, or the component is disposed.
- The first look at a fresh browser tab, or at a browser that was not asked for a while, can be slow. See [When a popup is looked at](#when-a-popup-is-looked-at).
- A page overlay beyond `maxOverlayNodes` or `maxOverlayDepth` is not found, and at most 2000 candidates are followed at once. See
  [How page overlays are found](#how-page-overlays-are-found).
- With `overlaySweepIntervalMs: 0`, a new dialog on a quiet page of Firefox, or in a page inside another program (WebView2), can be missed. See
  [When a page changes](#when-a-page-changes).
- On a very large page a popup can be found many seconds later, and a lower `maxOverlayNodes` does not make that faster. See [Very large pages](#very-large-pages).
- A rule that dismissed `maxDismissalsPerMinute` popups in the last minute stops itself. `Stop` and `Start` do not turn it on again. See
  [A popup that keeps coming back](#a-popup-that-keeps-coming-back).
- It does not end a [`Pause`](#pause). Only `Resume` does.

## Stop

Stops watching: it removes the event handlers and ends both threads. Rules, counts and the log are kept, so `Start` can go on later. It also
succeeds when the watch was not running.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The long step is done. The log is still there after the stop.

```csharp
browserInterrupt.Stop(out _);
browserInterrupt.GetLogJson(20, out string json, out _);
```

**Limits**

- **An action already issued may still take effect after this returns**, because UI Automation returns before the browser acts. No new click or close starts.
- **It can block on a hung browser.** A click that is under way must finish first, and that call has no timeout. See
  [Pause can block on a hung browser](#pause-can-block-on-a-hung-browser).
- A dismissal result, or a look at a page that was under way, may raise events after it returns.
- A popup that was closed less than 400 ms before `Stop` may not be counted. See
  [A dismissal is confirmed before it is counted](#a-dismissal-is-confirmed-before-it-is-counted).
- [`HasUnresolvedPopup`](Results.md#hasunresolvedpopup) is `false` from then on, also when a popup was still open.
- A `Start` directly after it can return `false` and say that the previous run is still shutting down.
- Do not call it from an event handler: see [Events](Events.md).

## IsRunning

Returns `true` while the handler is watching.

**In:** nothing

**Out:** returns `true` while watching, **no message**

**Example.** Before a long step that depends on the watch, the automation looks if it still runs.

```csharp
if (!browserInterrupt.IsRunning())
    browserInterrupt.Start(out _);
```

**Limits**

- **It can be `false` although you did not call `Stop`.** Another instance, or any program in the same Windows session, can stop the watch. Look
  at it before a long step that depends on the watch. See [Only one instance watches at a time](#only-one-instance-watches-at-a-time).
- It is also `true` while the handler is [paused](#pause), and when there is no browser that it can see.
- Do not call `Start` again and again without a limit when it is `false`: two programs that each start again stop each other forever.

## Pause

Stops the handler from touching popups until `Resume`, without stopping the watch. Use it around a step that drives a popup itself.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** A rule that matches a popup you *want* to handle in a step would take it from you. Say a step
opens a page that shows a `confirm()` you want to answer *Cancel* on yourself, while a broad rule that
answers OK is active:

```csharp
browserInterrupt.Pause(out _);
try
{
    // ... the step that drives the popup itself ...
}
finally
{
    browserInterrupt.Resume(out _);
}
```

To exclude one kind of popup for a longer stretch instead, switch just that rule off with
[`SetRuleEnabled`](Rules.md#setruleenabled). Popups owned by the automation's own process are never touched.

**Limits**

- **A click already issued may still take effect after this returns**, and can close the popup that you are about to drive. No new click starts. To be
  certain, pause before the popup appears. See
  [An already-issued dismissal may still take effect](#an-already-issued-dismissal-may-still-take-effect).
- **It can block on a hung browser.** It waits for a click that is under way, and that call has no timeout. See
  [Pause can block on a hung browser](#pause-can-block-on-a-hung-browser).
- While paused, popups are noticed but not touched. A popup that a dismiss rule matches during the pause is selected and counted
  ([`HasUnresolvedPopup`](Results.md#hasunresolvedpopup) is `true` for it), and only the click or close is held back. A watch-only rule still raises
  `PopupDetected`.
- It stays paused until `Resume`, also over `Stop` and `Start`. So put `Resume` in a `finally`.

## Resume

Lets the handler dismiss popups again after `Pause`. Any popup that a dismiss rule matched during the pause and that is *still open* is dealt with
promptly, so a genuine interruption that arrived during the step is not lost.

**In:** nothing

**Out:** nothing besides the result and `message`

**Example.** The step that drives its own popup is done.

```csharp
browserInterrupt.Resume(out _);
```

## Pause can block on a hung browser

`Pause` is a hard stop for *starting* clicks: it returns only once a click call the worker has
already begun has finished, and no further click call starts after it returns. `RemoveRule`,
`ClearRules`, `SetRuleSites`, `SetRuleEnabled(rule, false)` and `Stop` wait the same way. The UI Automation call being waited for has **no
timeout**. If the browser (or the popup's process) is frozen, a call into it can hang, and these
methods block for as long as it does; there is no way to abandon the wait. Normally the wait is as
long as one click and the last look at the popup and its button before it, which is short. For a rule with a list of sites, that last
look also reads the addresses of the pages around the button. Do not call them from a step that must never stall while a browser
that may be hung is the target.

## An already-issued dismissal may still take effect

`Pause` cannot recall a click that was already delivered. UI Automation returns before the browser
acts, and the handler confirms the result 400 ms (`VerifyDelayMs`) later. So a click issued just
before `Pause` may still close the popup you are about to drive, and its `PopupDismissed` or
`PopupDismissFailed` event may be raised after `Pause` returns. The confirmation only reads state, so
it keeps running while paused; if the popup is still open it schedules a retry, and that retry is
held back until `Resume`.

To be certain a popup is untouched, pause before it appears. Otherwise, after `Pause` check
`HasUnresolvedPopup`, or wait about 400 ms, and re-check that the popup is still there before driving
it. `HasUnresolvedPopup` is `true` for any popup a dismiss rule matched, including one that opened
after `Pause` and is waiting for `Resume`, so it does not by itself say whether a click was already
issued: the 400 ms wait covers that.

`SetRuleEnabled(rule, false)`, `SetRuleSites`, `RemoveRule`, `ClearRules` and `Stop` cannot recall such a click either. After `RemoveRule` and `ClearRules` its
result is not reported.

## When a popup is looked at

**A popup announces itself before its contents exist.** So a popup is looked at again at about 0, 150, 400, 1000 and 2000 ms after it is first
seen, until a rule matches, it is dismissed, or it goes away.

**Chromium builds its accessibility tree lazily.** The first UI Automation query against a fresh tab, or after the browser has not been asked for a
while, can be slow. So the first look may find a popup later than later ones do.

**Periodic scans back up the events**: `sweepIntervalMs` for windows and `overlaySweepIntervalMs` for pages.

### When a page changes

The signal for a page change is the Windows event `EVENT_OBJECT_REORDER` of the browser's process. It only says "look again". Measured in Edge and Chrome with the
periodic walk off: a new dialog, and one that was hidden and is shown, are found at once. Keep the periodic walk on in these cases:

- **Firefox.** On a page that is otherwise quiet, it gave no signal for a new dialog.
- **A page inside another program (WebView2).** The page can belong to another process than its window, and its signals can then be missed.

If Windows refuses the event, `InterruptError` says so once, and only the periodic walk finds overlays.

Page changes wake an overlay look at most once per 250 ms per browser window: the first change
wakes one immediately, and any changes inside that interval collapse into one more look when it
ends (a leading edge plus one trailing notification per burst). So even with
`overlaySweepIntervalMs = 0` (periodic sweep off) a burst of page changes always ends with a final
look. The periodic sweep remains the fallback for anything else. The 250 ms figure has not yet been tuned against real pages.

The signal does not come from UI Automation's `StructureChanged` event: on a page that changes all the time, with a second browser window such as the
translate bubble of Edge, that made the memory of the automation grow by about 100 MB each second, also after `Stop`.

## How page overlays are found

The component walks the browser window's UI Automation tree breadth-first. It looks at most at `maxOverlayNodes` elements, and goes at most
`maxOverlayDepth` levels deep. **A very large page can hide an overlay beyond that.** The walk runs only for browser windows whose process a page overlay
rule names.

Only elements that match at least one overlay rule, without its message, are followed. The handler follows at most 2000 candidates at once, of which at most
1800 are page elements and at most 600 are of one browser window. So a page cannot hide a real dialog, or a popup of another window, by filling the table. When a limit
is reached, one `InterruptError` says which. New popups beyond it are ignored until some go away; usually a rule is then too broad.

When a rule matches very many elements of a page, one look starts to follow them for at most about 2 s. The rest is for the next look.

The live element is searched only when it is needed, by its runtime ID: to follow a popup, and to press a button. What a walk found is held in a bounded
cache that drops entries not used for two generations (8192 entries or 60 s per generation). Every popup that the handler follows is also kept outside that cache until
it is no longer followed, so a page with more elements than the cache holds cannot make a live popup look closed.

## Very large pages

**On a very large page a popup can be found later.** After each walk, the next one of that window waits at least 5 times as long as the walk took, so that
the browser is not busy with it all the time. On most pages this changes nothing.

| Elements in the page | One walk took about |
|---|---|
| 925 | 28 ms |
| 21,000 | 0.5 s |
| 101,000 | 2.2 s |

(Measured with Edge 159.) With 101,000 elements, a new dialog can be found about 11 s later (dismissed 11 to 14 s after it was shown, in Edge, Chrome and Firefox).

- A page change in the pause is kept, also with `overlaySweepIntervalMs = 0`: one walk runs when the pause ends.
- Popups that were found already are pressed and checked without this pause.
- **A lower `maxOverlayNodes` does not make a walk faster.** A walk reads the whole page in one call, as a copy, and that call cannot stop at `maxOverlayNodes`.
- **The copy needs memory while it is read**, so a page with millions of elements can be too much for a 32-bit program. It keeps no memory afterwards. With live
  references, the UI Automation client of .NET kept about 200 bytes for each element of each walk.
- A browser that hangs can stall a call for the UI Automation timeout.

## A dismissal is confirmed before it is counted

A successful invoke or close only means UI Automation delivered the call; the browser may not have
acted on it. So the handler keeps the popup, still counted by `HasUnresolvedPopup`, and looks at it
again after 400 ms (`VerifyDelayMs`). If it has closed, `PopupDismissed` is raised and the dismissal is
counted. If it is still open, the call did nothing: no `PopupDismissed` is raised, one of `maxAttempts`
is spent, and the handler tries again (`Pause` during that wait holds the retry back). After
`maxAttempts` it raises `PopupDismissFailed` with a detail saying the action succeeded but the popup is
still open. Stopping the component within those 400 ms drops the confirmation, so a popup closed just
before `Stop` may not be counted. Removing the rule within them does the same: a dismissal whose rule is gone is neither counted nor reported.

## A popup that goes away on its own is forgotten

A popup matched by a watch-only rule, or one whose dismissal failed, is left open and is only looked
at again when a sweep finds it again. So that a banner that comes and goes by itself does not sit in
the handler's tracking table until it is full (see [How page overlays are found](#how-page-overlays-are-found)), the worker checks every 2000 ms
(`ReapIntervalMs`) whether each such page overlay - or parked native window, including a browser window
tracked only so its page can be watched - still exists and stops tracking the ones that do not (this
runs even when `sweepIntervalMs` is 0, which only turns native discovery off; a closed window is also un-watched;
at most 256 checks per pass; the rest wait for the next). Only a definite "gone" counts: not being
found by a bounded page walk is never taken as the popup having closed. A popup dropped this way raises
no event (`PopupDismissed` is only for a dismissal the handler performed and saw take effect), and it no
longer counts toward `HasUnresolvedPopup`.

## A popup that keeps coming back

If a rule's popup reappears every time it is dismissed - the page is complaining about something the
click does not fix - the handler would click it forever. Instead a rule that has dismissed
`maxDismissalsPerMinute` popups within a minute (confirmed closed, plus any it has just acted on and is still waiting 400 ms to
confirm, so a burst of simultaneous popups is cut off at the limit) **stops itself**: it raises `InterruptError` and is
listed as `"stopped": true` by `ListRulesJson`. Its popup is then left open, so the problem is visible
instead of hidden.

While stopped, the rule still claims its popup, so a later rule does not act on it, and the popup stays counted by
[`HasUnresolvedPopup`](Results.md#hasunresolvedpopup).

An action that is later found to have left the popup open stops counting (`maxAttempts` limits it instead), but the rule stays stopped once it has tripped.
Sort out why it recurs, then `SetRuleEnabled(rule, true, ...)` turns the rule back on.

A page can show its popup again and again on purpose, so that the rule stops for other sites too. `SetRuleSites` is the protection: a popup of a site that is
not in the list is no match, so it is not counted.

## Only one instance watches at a time

Starting an instance stops any other `BrowserInterruptUtils` that is still running, whether it is in
the same process or another one in the same Windows session (a named mutex says who is watching; a
named event asks the holder to stop). So a host that creates a new component for each run, or never
stops or disposes the old one, cannot leave an earlier instance dismissing popups in the background.
`Start` waits up to about five seconds for the other instance to stop and returns `false` with a message
if it has not by then. The instance that was stopped keeps its rules, counts and log, and `IsRunning` on
it returns `false`; starting it again stops the newer one. This works between instances that have this guard.

**The instance that was stopped tells you**: it raises `InterruptError` and writes an `Error` entry in the log. Any program in the same Windows
session can ask for such a stop, or hold the guard so that `Start` returns `false`. So look at `IsRunning` before a long step that
depends on the watch. A handler of `InterruptError` may call `Start`, but not without a limit: two programs that each start again stop
each other forever.

The guard is separate from `InterruptUtils`'s, so a browser watcher and a window watcher run side by
side. If the system will not let the component create the named mutex and event, `Start` goes ahead
without the guard. It says so with an `InterruptError` and an `Error` entry in the log: another instance can then be watching too.

## Clean-up of the component

Disposing the component stops the watch. It is safe to dispose while running: the UI Automation
handlers are removed and both threads end. If the worker is in the middle of a click on a very slow
browser, it finishes that click and then ends, and a `Start` in that moment reports that the previous
run is still shutting down.
