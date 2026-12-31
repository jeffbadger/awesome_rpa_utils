# InterruptAutomation

A Pega Robot Studio-ready component (`InterruptUtils`) that watches for known
popups on its own background threads and dismisses them while the automation is
busy. An automation's steps run one at a time on a single thread and cannot be
interrupted, so a popup that appears during a long wait (a session-timeout
warning, a licence nag, a "Save changes?" prompt) would otherwise stall the run
until someone clicked it. This is the one way to handle it.

You describe each popup once with a rule (by title, message text and/or owning
process, plus the button to click), call `Start`, and carry on. The component
notices new windows through window events, clicks the named button on a worker
thread, checks that the popup really went away, and records what happened in a
log you can query and in events.

- Target framework: `net8.0-windows` and `net10.0-windows`
- Namespace: `InterruptAutomation`
- Assembly: `InterruptAutomation`

See the [Documentation](Documentation/README.md) folder for worked scenarios.

This component carries its own small window-event hook and dialog-click code
instead of referencing WinEventUtils or
DialogUtils: every component in this repo is
fully standalone, with no project references between them.

## Security: what a rule can press

Read this before you write a rule that presses something.

- **The other program decides what matches.** Title, message and button texts come from the program that shows the popup. Any program in the
  session can show a popup with the text that your rule looks for, and the rule then presses its button.
- **Write a narrow rule:** set `processName`, use a whole phrase that only this popup has, keep `exactButtonText` at `true`, and have the rule on
  only while you need it. More in [Rules](Documentation/Rules.md#write-a-narrow-rule).
- **A process is known by its file name only.** Any program with the name `ClaimsApp.exe` counts as ClaimsApp.
- **The popup and the button are read again directly before the click.** If one of them does not match the rule any more, is disabled, or cannot be
  read, nothing is pressed. This makes the gap small. It does not close it: a program can change after that read.
- **A click that got no answer is never repeated.** The popup is watched for 10 more seconds, and then `PopupDismissFailed` comes.
- **Checkboxes and options** are switched only by a rule with their whole text or their ID, and once for each popup. Windows cannot tell most
  WinForms checkboxes from buttons: for these, a part of the text is still enough.
- **A close rule with `className: "*"` can close any window that it matches**, also the main window of a program or a browser.
- **"Dismissed" means: the popup is gone** after the click. It does not prove what the program did, or that the click was the reason.
- **The log and the events hold text of other programs**, which can be personal data. Each text is cut at 1,000 characters. The JSON does not
  escape `<` and `&`: do not put it into an HTML page without encoding it.
- **Another program in the same Windows session can stop the watch**, or make a rule stop itself by showing its popup again and again. You then
  get an `InterruptError`.

## Enums

### `InterruptButton`
A standard Windows dialog button, identified by its well-known control ID, for
`AddDismissRuleById`: `Ok` (1), `Cancel` (2), `Abort` (3), `Retry` (4),
`Ignore` (5), `Yes` (6), `No` (7).

## Constructors

| Constructor | Description |
|---|---|
| `InterruptUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `InterruptUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Types

### `InterruptPopupEventArgs`
Raised with `PopupDetected`, `PopupDismissed` and `PopupDismissFailed`:
`RuleName`, `Title`, `MessageText`, `ProcessName`, `ProcessId`, `ButtonClicked`
(`(close)` for a close rule), `Attempts`, `TimestampUtc`, and `Detail` (why a
dismissal failed; otherwise empty).

### `InterruptErrorEventArgs`
Raised with `InterruptError`: `RuleName`, `Message`, `TimestampUtc`.

## Events

Examples and limits: [Events](Documentation/Events.md)

All events are raised on a **worker thread, not the automation's thread**
(the `InterruptError` for a watch that another program stopped comes on another background thread).
Handlers must be quick and thread-safe; an exception thrown by one subscriber
is contained and never stops the others or the watch. See
[Results](#results) for reading the same information without an event.

| Event | Type | Description |
|---|---|---|
| `PopupDismissed` | `EventHandler<InterruptPopupEventArgs>` | A popup was dismissed by a rule. |
| `PopupDismissFailed` | `EventHandler<InterruptPopupEventArgs>` | A popup matched a rule but could not be dismissed; `Detail` says why. |
| `PopupDetected` | `EventHandler<InterruptPopupEventArgs>` | A popup matching a watch-only rule appeared (it is not touched). |
| `InterruptError` | `EventHandler<InterruptErrorEventArgs>` | The handler has a problem, such as a rule that stopped itself for dismissing too many popups, a watch that another program stopped, or a watch that runs without the instance guard. |

## Methods

Every method except `IsRunning` returns `bool` (success) with an `out string message`
explaining why on failure; `IsRunning` returns just the `bool`. None of them throws.

### Rules

Examples and limits: [Rules](Documentation/Rules.md)

At least one of `titleContains`, `messageContains` and `processName` is required
on every rule, so no rule can mean "click whatever dialog appears". Text is
matched by case-insensitive substring (literally: no wildcards or regular expressions); every
criterion you set must match. `messageContains` looks only at the
[first non-empty text control](Documentation/Rules.md#how-messagecontains-reads-the-message) in the popup. Reading it is a call into
the popup's application, so set `titleContains` or `processName` as well. Rules are tried in the order added and the first match wins.

| Method | Signature | Description |
|---|---|---|
| `AddDismissRuleByText` | `bool AddDismissRuleByText(string ruleName, string titleContains, string messageContains, string processName, string buttonText, out string message, bool exactButtonText = true, string className = null)` | Dismisses a matching popup by clicking the button with this text (ignoring case and the `&` access-key marker). |
| `AddDismissRuleById` | `bool AddDismissRuleById(string ruleName, string titleContains, string messageContains, string processName, InterruptButton button, out string message, string className = null)` | Dismisses a matching popup by clicking a standard button (OK, Cancel, Yes...) by control ID; independent of the language of the button text. |
| `AddCloseWindowRule` | `bool AddCloseWindowRule(string ruleName, string titleContains, string messageContains, string processName, out string message, string className = null)` | Dismisses a matching popup by closing its window, for a popup with no button to click. |
| `AddWatchOnlyRule` | `bool AddWatchOnlyRule(string ruleName, string titleContains, string messageContains, string processName, out string message, string className = null)` | Only reports a matching popup (event and log); never touches it. |
| `RemoveRule` | `bool RemoveRule(string ruleName, out string message)` | Removes a rule and its dismissal count. Returns once any dismissal already under way has finished; a click already issued can still take effect. |
| `ClearRules` | `bool ClearRules(out string message)` | Removes every rule and its dismissal count. The log is kept. Returns once any dismissal already under way has finished; a click already issued can still take effect. |
| `SetRuleEnabled` | `bool SetRuleEnabled(string ruleName, bool enabled, out string message)` | Turns a rule off or on without removing it. Turning it on also clears a runaway stop, makes it look again at popups already open, and retries popups it had given up on (not one whose click got no answer); turning it off returns once any dismissal already under way has finished, but a click already issued can still take effect. |
| `ListRulesJson` | `bool ListRulesJson(out string rulesJson, out string message)` | Lists the rules with their state, whether each has stopped itself, and its dismissal count, as JSON. |

### Lifecycle

Examples and limits: [Lifecycle](Documentation/Lifecycle.md)

| Method | Signature | Description |
|---|---|---|
| `Start` | `bool Start(out string message, int sweepIntervalMs = 1000, int maxAttempts = 3, int maxDismissalsPerMinute = 20)` | Starts watching on background threads; returns once the window-event hooks are installed (normally milliseconds). Stops any other instance still running that has this guard, in this process or another, and waits up to about 5 s for it first. |
| `Stop` | `bool Stop(out string message)` | Stops watching. Rules, counts and the log are kept. Succeeds when not running. |
| `IsRunning` | `bool IsRunning()` | Whether watching is running. |
| `Pause` | `bool Pause(out string message)` | Stops the handler touching popups until `Resume`, without stopping the watch. Returns once any dismissal already under way has finished; a click already issued can still take effect. |
| `Resume` | `bool Resume(out string message)` | Lets the handler dismiss popups again. Popups that appeared meanwhile and are still open are then dealt with. |

### Results

Examples and limits: [Results](Documentation/Results.md)

| Method | Signature | Description |
|---|---|---|
| `GetDismissalCount` | `bool GetDismissalCount(string ruleName, out int count, out string message)` | How many popups a rule has dismissed. |
| `GetTotalDismissals` | `bool GetTotalDismissals(out int total, out string message)` | How many popups all rules have dismissed together. |
| `HasUnresolvedPopup` | `bool HasUnresolvedPopup(out bool hasUnresolvedPopup, out string message)` | Whether a popup a dismiss rule matched is still open (being retried, or given up on). |
| `GetLastEventJson` | `bool GetLastEventJson(out string eventJson, out string message)` | The most recent log entry as JSON (`{}` if none). |
| `GetLogJson` | `bool GetLogJson(int maxEntries, out string logJson, out string message)` | The most recent log entries, oldest first, as a JSON array. The log keeps the last 500. |
| `ClearLog` | `bool ClearLog(out string message)` | Empties the log. Counts are kept. |

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **Nothing runs on the automation's thread.** A hook thread receives window
  events and does almost nothing (a class check and a hand-off), because a stalled
  event pump stalls every event delivered to it. A separate worker thread does the
  reading, clicking and event-raising. `Start` returns as soon as the hooks are installed (normally a few
  milliseconds), not after any popup has been handled.
- **Popups owned by the automation's own process are never touched.** A step that
  drives its own dialog is safe from the handler by default. For the other case - a
  popup from another application that a step is deliberately driving, for example with
  [DialogUtils](../dialogutils/README.md) - use `Pause`/`Resume` or `SetRuleEnabled`.
- **A rule is a decision.** Clicking Yes or No on a "Save changes?" popup changes what
  happens to your data. Write the rule for a popup you have decided how to answer;
  there is no "default button" guessing.
- **Browser popups.** A JavaScript `alert`/`confirm`/`prompt` dialog or an in-page overlay
  (such as a cookie banner) inside a browser cannot be clicked from window handles; use
  [BrowserInterruptUtils](../browserinterruptutils/README.md), which reaches them through UI Automation.
- **Attended sessions only.** Window events are not delivered while the screen is locked
  or on a secure desktop (a UAC prompt, the lock screen), so this suits an attended
  session or an unattended one with an active desktop. Electron and Java applications
  may not raise standard window events; the periodic scan helps for them.
- **Events are unproven in Robot Studio.** Read `GetDismissalCount`,
  `HasUnresolvedPopup` and `GetLogJson` from a later step to learn what happened rather
  than depending on an event.
- **Clean-up.** Disposing the component (or `Stop`) unhooks the window events and ends
  both threads. It is safe to dispose while running.
- **One watcher at a time.** `Start` stops any other instance that is still running and has this
  guard, in this process or another in the same session. An older build without the guard is not stopped. See
  [Only one instance watches at a time](Documentation/Lifecycle.md#only-one-instance-watches-at-a-time).
- **Members with their own limits.** Read them before you use the member:
  - Events: [`PopupDismissed`](Documentation/Events.md#popupdismissed), [`PopupDismissFailed`](Documentation/Events.md#popupdismissfailed), [`PopupDetected`](Documentation/Events.md#popupdetected), [`InterruptError`](Documentation/Events.md#interrupterror)
  - Rules: [`AddDismissRuleByText`](Documentation/Rules.md#adddismissrulebytext), [`AddDismissRuleById`](Documentation/Rules.md#adddismissrulebyid), [`AddCloseWindowRule`](Documentation/Rules.md#addclosewindowrule), [`AddWatchOnlyRule`](Documentation/Rules.md#addwatchonlyrule), [`RemoveRule`](Documentation/Rules.md#removerule), [`ClearRules`](Documentation/Rules.md#clearrules), [`SetRuleEnabled`](Documentation/Rules.md#setruleenabled)
  - Lifecycle: [`Start`](Documentation/Lifecycle.md#start), [`Stop`](Documentation/Lifecycle.md#stop), [`IsRunning`](Documentation/Lifecycle.md#isrunning), [`Pause`](Documentation/Lifecycle.md#pause)
  - Results: [`GetDismissalCount`](Documentation/Results.md#getdismissalcount), [`GetTotalDismissals`](Documentation/Results.md#gettotaldismissals), [`HasUnresolvedPopup`](Documentation/Results.md#hasunresolvedpopup), [`GetLastEventJson`](Documentation/Results.md#getlasteventjson), [`GetLogJson`](Documentation/Results.md#getlogjson)
