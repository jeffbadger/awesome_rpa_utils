# Events

[Find an event](../../../CrossReference.md#browserinterruptutils-events) · [Exact types](../README.md#events) · [All pages](README.md)

Hear at once what the handler did with a popup, or that it has a problem.

> [!WARNING]
> **Events are raised on a worker thread, not the automation's thread** (one [`InterruptError`](#interrupterror) comes on another background thread), and they are unproven in Robot Studio. Events are only useful if your automation surface can subscribe to them. When in doubt, read the same information from a later step: see [Results](Results.md).

**For every event on this page**

- Keep a handler short and thread-safe. A slow handler on the worker thread delays the next popup, and while it does not return, no popup is dismissed.
- Do not touch anything that must stay on the automation's thread from inside a handler.
- Do not call `Stop` or dispose the component from a handler.
- An exception in one subscriber is contained: the other subscribers and the watch carry on.
- **Text comes from the page**, and can hold personal data. Do not make decisions or commands from it. See
  [Text of the page in events and in the log](#text-of-the-page-in-events-and-in-the-log).
- **A click already issued may still take effect** after `Pause`, `SetRuleEnabled`, `SetRuleSites` and `Stop` return. So an event can also come after them.
- An event comes [once the handler's state is up to date](#events-arrive-once-the-handlers-state-is-up-to-date).

**On this page:** [PopupDismissed](#popupdismissed) · [PopupDismissFailed](#popupdismissfailed) · [PopupDetected](#popupdetected) · [InterruptError](#interrupterror) · [The data of the popup events](#the-data-of-the-popup-events) · [What "dismissed" means](#what-dismissed-means) · [Text of the page in events and in the log](#text-of-the-page-in-events-and-in-the-log) · [Events arrive once the handler's state is up to date](#events-arrive-once-the-handlers-state-is-up-to-date)

## PopupDismissed

A popup was dismissed by a rule: the click or close succeeded and, 400 ms later, the popup was gone. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

**Example.** The automation logs each popup that was answered.

```csharp
browserInterrupt.PopupDismissed += (s, e) => Log($"{e.RuleName}: pressed '{e.TargetInvoked}' on '{e.Name}' of {e.ProcessName}");
```

**Limits**

- **It means that the popup is gone**, not why. The page can have closed it itself, the tab or window can have been closed, and the site can have done
  something else than you expect.
- It does not come for a popup that goes away without a click of the handler, or when the rule is removed or the watch is stopped within the 400 ms. See
  [A dismissal is confirmed before it is counted](Lifecycle.md#a-dismissal-is-confirmed-before-it-is-counted).
- It is raised on a worker thread. A slow handler delays the next popup.

## PopupDismissFailed

A popup matched a rule but could not be dismissed. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

`Detail` says why:

- the element to press was not found, is disabled, or supports neither invoke nor toggle,
- the attempts ran out, also when the click succeeded but the popup stayed open,
- the popup or its button changed before the click,
- the rule names only a part of the name of a [checkbox or a switch](Rules.md#checkboxes-and-switches), or it was changed once already,
- the rule matched a window or a prompt that it [refuses](Rules.md#native-rules-refuse-main-window-like-windows): a window that looks like a main
  application window, a window that holds a web page, or one of [the browser's own prompts](Rules.md#the-browsers-own-prompts-are-refused) that it recognizes.

**Example.** The automation logs the reason, so that somebody can correct the rule.

```csharp
browserInterrupt.PopupDismissFailed += (s, e) => Log($"{e.RuleName} failed on '{e.Name}' after {e.Attempts} attempts: {e.Detail}");
```

**Limits**

- When clicks do not close the popup, it comes after `maxAttempts` tries. When no element matches the rule, it comes about 2 seconds after the popup
  was first seen. For a window or a prompt that the rule refuses, it comes at once, without a retry.
- **A click can have worked although this comes**: the popup can stay open after the page did something. "Failed" means that the popup is still there.
- The handler has given up on this popup. `SetRuleEnabled(rule, true, ...)` makes it try again.
- It is raised on a worker thread. A slow handler delays the next popup.

## PopupDetected

A popup matching a *watch-only* rule appeared. It is not touched. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Scope, Name, MessageText, Role, ProcessName, ProcessId, TargetInvoked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

**Example.** The automation logs each popup that a watch-only rule sees.

```csharp
browserInterrupt.PopupDetected += (s, e) => Log($"saw '{e.Name}' ({e.Role}) of {e.ProcessName}: {e.MessageText}");
```

**Limits**

- Only for the rules of [`AddNativeDialogWatchOnlyRule`](Rules.md#addnativedialogwatchonlyrule) and
  [`AddPageOverlayWatchOnlyRule`](Rules.md#addpageoverlaywatchonlyrule). A popup that a dismiss rule matches raises one of the other two events.
- It comes once for a popup, also when the popup stays open for a long time. After you switch the rule off and on, it can come again.
- It also comes while the handler is [paused](Lifecycle.md#pause).
- It is raised on a worker thread. A slow handler delays the next popup.

## InterruptError

The handler has a problem. Raised on a worker thread, not the automation's thread. For a watch that another program stopped, that is a different
background thread than for the other events.

**Data:** RuleName, Message, TimestampUtc. `RuleName` is empty when the problem is not about one rule.

It comes for:

- a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) because it dismissed too many popups,
- a watch that [another program stopped](Lifecycle.md#only-one-instance-watches-at-a-time),
- a watch that runs without the instance guard,
- a rule with a list of sites, when the [address of the page](Rules.md#limit-a-rule-to-a-site) cannot be read,
- [too many candidates](Lifecycle.md#how-page-overlays-are-found), usually because a rule is too broad,
- page-change signals that [Windows refuses](Lifecycle.md#when-a-page-changes),
- more events than the handler can keep: at most 4,096 waiting windows or page-change signals. The extra ones are dropped, and one error says so for that burst,
- an unexpected failure in the hooks or in the handling of a popup, such as a UI Automation call that throws.

**Example.** The automation logs each problem of the handler.

```csharp
browserInterrupt.InterruptError += (s, e) => Log($"browser interrupt handler: {e.RuleName} {e.Message}");
```

**Limits**

- **After some of these problems, popups stay open.** A rule that stopped itself does nothing until `SetRuleEnabled(rule, true, ...)`. A watch that
  another program stopped does nothing until `Start`.
- A handler may call `Start` after a watch was stopped by another program, but not without a limit. Read
  [Only one instance watches at a time](Lifecycle.md#only-one-instance-watches-at-a-time) first: two programs can stop each other forever.
- The error for a watch that another program stopped comes on another background thread, because the worker has ended by then. That is also not the
  automation's thread.
- The periodic scans (`sweepIntervalMs`, `overlaySweepIntervalMs`) are what recover a dropped event. With a scan interval of 0 it may be lost.
- After an unexpected failure the handler carries on with the other popups, and tries the affected one again after a short pause. Such errors are limited: about one
  for each popup in 30 seconds, and only a handful per pass, so a popup that fails all the time cannot flood the log.
- All other errors are raised on the worker thread. A slow handler delays the next popup.

## The data of the popup events

`PopupDismissed`, `PopupDismissFailed` and `PopupDetected` carry a `BrowserPopupEventArgs`:

| Property | Meaning |
|---|---|
| `RuleName` | The rule that matched. |
| `Scope` | `NativeDialog` or `PageOverlay`. |
| `Name` | The popup's UI Automation name. |
| `MessageText` | The popup's message (its first non-empty text element), or empty if it has none or it could not be read. |
| `Role` | The popup's UI Automation localized control type, such as `dialog`. |
| `ProcessName`, `ProcessId` | The browser process that owns the popup. For a popup on a web page: the process of the browser window it was found in. |
| `TargetInvoked` | The element that was invoked (`(close)` for a close rule); `null` for a watch or a failure. |
| `Attempts` | How many dismissals were attempted (0 for a watch-only detection). |
| `TimestampUtc` | When it happened. |
| `Detail` | Why a dismissal failed; otherwise empty. |

`InterruptError` carries a `BrowserInterruptErrorEventArgs` (`RuleName`, `Message`, `TimestampUtc`).

## What "dismissed" means

**"Dismissed" means that the popup is gone** 400 ms after the click. It does not say why: the page can have closed it itself, the
tab or window can have been closed, and the site can have done something else than you expect.

## Text of the page in events and in the log

`Name`, `MessageText`, `Role` and `TargetInvoked` are text of the page. The log keeps them for the last 500 entries.

- **It can be personal data**: a name, an account number, a message. Think of that before you write the log to a file, and call
  [`ClearLog`](Results.md#clearlog) when you do not need it any more.
- **A text longer than 1,000 characters is cut** and ends in `... (cut)`. Rules always look at the whole text.
- **The JSON is safe as JSON, not as HTML.** `<`, `>` and `&` stay as they are. Encode it before you put it into a web page or an HTML mail.
- **Do not make decisions or commands from this text.** The page wrote it.

## Events arrive once the handler's state is up to date

An event is raised after the handler has finished updating everything it reports: by the time
`PopupDismissed` reaches a subscriber, `GetDismissalCount`, `GetLogJson` and `HasUnresolvedPopup`
already reflect it.
