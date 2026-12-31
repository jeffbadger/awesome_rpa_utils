# Events

[Find an event](../../../CrossReference.md#interruptutils-events) · [Exact types](../README.md#events) · [All pages](README.md)

Hear at once what the handler did with a popup, or that it has a problem.

> [!WARNING]
> **Events are raised on a worker thread, not the automation's thread** (one [`InterruptError`](#interrupterror) comes on another background thread), and they are unproven in Robot Studio. Events are only useful if your automation surface can subscribe to them. When in doubt, read the same information from a later step: see [Results](Results.md).

**For every event on this page**

- Keep a handler short and thread-safe. On the worker thread, a slow handler delays the next popup.
- Do not touch anything that must stay on the automation's thread from inside a handler.
- Do not call `Stop` or dispose the component from a handler.
- An exception in one subscriber is contained: the other subscribers and the watch carry on.
- **Text comes from other programs**, and can hold personal data. Do not trust it as an instruction or a file name. See
  [What the text and "dismissed" mean](#what-the-text-and-dismissed-mean).
- **A click already issued can still take effect** after `Pause`, `SetRuleEnabled`, `RemoveRule` and `ClearRules` return. So
  `PopupDismissed` or `PopupDismissFailed` for that click can also come after them.

**On this page:** [PopupDismissed](#popupdismissed) · [PopupDismissFailed](#popupdismissfailed) · [PopupDetected](#popupdetected) · [InterruptError](#interrupterror) · [The data of the popup events](#the-data-of-the-popup-events) · [What the text and "dismissed" mean](#what-the-text-and-dismissed-mean)

## PopupDismissed

A popup was dismissed by a rule. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

**Example.** The automation logs each popup that was answered.

```csharp
interrupt.PopupDismissed += (s, e) => Log($"{e.RuleName}: clicked '{e.ButtonClicked}' on '{e.Title}' of {e.ProcessName}");
```

**Limits**

- **It means that the popup is gone**, within 300 ms after a click, or within about 10 seconds after a click that got no answer. It does not
  prove what the program did, or that the click was the reason: the user can have closed it at that moment.
- After a click that got no answer within 2 seconds, it comes only when the popup closes within 10 seconds. The click
  [is not repeated](Rules.md#when-a-click-gets-no-answer).
- It is raised on a worker thread. A slow handler delays the next popup.

## PopupDismissFailed

A popup matched a rule but could not be dismissed. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

`Detail` says why: no native buttons, no button matching the rule, still open after N attempts and why, or a click that got no answer.

**Example.** The automation logs the reason, so that somebody can correct the rule.

```csharp
interrupt.PopupDismissFailed += (s, e) => Log($"{e.RuleName} failed on '{e.Title}' after {e.Attempts} attempts: {e.Detail}");
```

**Limits**

- When clicks do not close the popup, it comes after `maxAttempts` tries. When no button matches the rule, it comes about 2 seconds after the popup
  was first seen.
- A disabled button is not pressed, so a popup whose button never enables ends here, and not as a silent success.
- After a click that got no answer within 2 seconds, it comes when the popup is still open 10 seconds later. **That click can still have
  worked**, for example by opening a second question, so it [is not repeated](Rules.md#when-a-click-gets-no-answer).
- The handler has given up on this popup. `SetRuleEnabled(rule, true, ...)` makes it try again, but not after a click that got no answer.
- It is raised on a worker thread. A slow handler delays the next popup.

## PopupDetected

A popup matching a *watch-only* rule appeared. It is not touched. Raised on a worker thread, not the automation's thread.

**Data:** RuleName, Title, MessageText, ProcessName, ProcessId, ButtonClicked, Attempts, TimestampUtc, Detail. See
[The data of the popup events](#the-data-of-the-popup-events).

**Example.** The automation logs each window that a watch-only rule sees.

```csharp
interrupt.PopupDetected += (s, e) => Log($"saw '{e.Title}' of {e.ProcessName}: {e.MessageText}");
```

**Limits**

- Only for rules of [`AddWatchOnlyRule`](Rules.md#addwatchonlyrule). A popup that a dismiss rule matches raises one of the other two events.
- It comes once for a popup, also when the popup stays open for a long time.
- It does not come while the handler is [paused](Lifecycle.md#pause). For a popup that is still open after `Resume`, it comes then.
- It is raised on a worker thread. A slow handler delays the next popup.

## InterruptError

The handler has a problem. Raised on a worker thread, not the automation's thread. For a watch that another program stopped, that is a different
background thread than for the other events.

**Data:** RuleName, Message, TimestampUtc. `RuleName` is empty when the problem is not about one rule.

It comes for:

- a rule that [stopped itself](Lifecycle.md#a-popup-that-keeps-coming-back) because it dismissed too many popups,
- a watch that [another program stopped](Lifecycle.md#only-one-instance-watches-at-a-time),
- a watch that runs without the instance guard,
- a popup that a rule matches and that stays [disabled](Rules.md#what-is-checked-before-a-click) for 10 seconds,
- [too many windows](Lifecycle.md#how-many-windows-are-watched): 2,000 in all, or 1,000 of one process,
- an unexpected failure in the window events or in the handling of a popup.

**Example.** The automation logs each problem of the handler.

```csharp
interrupt.InterruptError += (s, e) => Log($"interrupt handler: {e.RuleName} {e.Message}");
```

**Limits**

- **After some of these problems, popups stay open.** A rule that stopped itself does nothing until `SetRuleEnabled(rule, true, ...)`. A watch that
  another program stopped does nothing until `Start`.
- A handler may call `Start` after a watch was stopped by another program, but not without a limit. Read
  [Only one instance watches at a time](Lifecycle.md#only-one-instance-watches-at-a-time) first: two programs can stop each other forever.
- The error for a watch that another program stopped comes on another background thread, because the worker has ended by then. That is also not the
  automation's thread.
- A popup that is disabled waits for its own second dialog and is not touched. It is dealt with when it is enabled again. The error comes once for it, after
  10 seconds.
- All other errors are raised on the worker thread. A slow handler delays the next popup.

## The data of the popup events

`PopupDismissed`, `PopupDismissFailed` and `PopupDetected` carry an `InterruptPopupEventArgs`:

| Property | Meaning |
|---|---|
| `RuleName` | The rule that matched. |
| `Title` | The popup's title. |
| `MessageText` | The popup's message, or empty if it has none or it could not be read. |
| `ProcessName`, `ProcessId` | The application that owns the popup. |
| `ButtonClicked` | The button that was clicked (`(close)` for a close rule); empty for a watch or a failure. |
| `Attempts` | How many dismissals were attempted (0 for a watch-only detection). |
| `TimestampUtc` | When it happened. |
| `Detail` | Why a dismissal failed; otherwise empty. |

`InterruptError` carries an `InterruptErrorEventArgs` (`RuleName`, `Message`, `TimestampUtc`).

## What the text and "dismissed" mean

- **"Dismissed" means: the popup is gone.** It is reported when the popup closed within 300 ms after a click, or within about 10 seconds after a click
  that got no answer. It does not prove what the program did, or that the click was the reason: the user can have closed it at that moment.
- **Text comes from other programs**, and can hold personal data. Do not trust it as an instruction or a file name.
- **A text longer than 1,000 characters is cut** and ends in `... (cut)`: title, message, button and detail. Rules look at the text before it is cut.
- **The JSON of the [log](Results.md#getlogjson) does not escape `<`, `>` and `&`.** It is correct JSON, but encode it before you put it into an HTML page.
