# BrowserInterruptAutomation

A Pega Robot Studio-ready component (`BrowserInterruptUtils`) that watches for known
popups **inside a web browser** on its own background threads and dismisses them while
the automation is busy. An automation's steps run one at a time on a single thread and
cannot be interrupted, so a browser popup that appears during a long wait (a JavaScript
`confirm()` box, a "Leave site?" prompt, a cookie banner, a session-timeout overlay)
would otherwise stall the run until someone clicked it.

[InterruptUtils](../interruptutils/README.md) does this for ordinary Windows dialogs,
but it works on window handles and cannot see or click anything a browser draws itself.
This component uses **Windows UI Automation** (the same substrate as
[UIAutomationUtils](../uiautomationutils/README.md)) to reach two kinds of browser popup:

| Scope | What it is | Rule methods |
|---|---|---|
| `NativeDialog` | A popup in a window of its own, such as the `beforeunload` question ("Leave site?") of Edge and Chrome. It has no standard Windows buttons, so `InterruptUtils` and [DialogUtils](../dialogutils/README.md) cannot read or click it. | `AddNativeDialog...` |
| `PageOverlay` | A JavaScript `alert`, `confirm` or `prompt`, or an in-page overlay, such as a styled dialog or a cookie-consent banner. It has no window at all, only elements inside the browser window. | `AddPageOverlay...` |

You describe each popup once with a rule (by name, message text, role, owning process,
plus the element to click), call `Start`, and carry on. The component notices new
dialogs through a UI Automation event and page changes through a Windows event, clicks the named element on a
worker thread, and records what happened in a log you can query and in events.

- Target framework: `net8.0-windows` and `net10.0-windows`
- Namespace: `BrowserInterruptAutomation`
- Assembly: `BrowserInterruptAutomation`

> **Status: partly verified against real browsers.** The decision logic is covered by automated tests against a fake
> browser. The main behavior was also measured in Edge 159, Chrome 159 and Firefox 162 with local test pages. It was not
> measured on real web sites or in Robot Studio; see [Notes & Caveats](#notes--caveats).

See the [Documentation](Documentation/README.md) folder for worked scenarios.

This component carries its own small UI Automation and instance-guard code instead of
referencing InterruptUtils or
UIAutomationUtils: every component in this
repo is fully standalone, with no project references between them.

## Security: what a rule can press

Read this before you write a rule that presses something.

- **The page decides what matches.** Names, roles, messages and automation IDs come from the page. Any page, advertisement
  or iframe can show a popup with the text that your rule looks for, and the rule then presses its button.
- **A rule works on each site, until you limit it.** Without a list of sites it works in every tab and window of the browser that `processName`
  names. `SetRuleSites` limits it: a popup of another site, or of an iframe of another site, is then left alone. See
  [Limit a rule to a site](Documentation/Rules.md#limit-a-rule-to-a-site).
- **Write a narrow rule:** set the role and a whole phrase that only this popup has, keep `exactTargetElementName` at `true`, choose the
  harmless button (`Close`, `Cancel`), limit it to your sites with `SetRuleSites`, and have the rule on only
  while you need it. More in [Rules](Documentation/Rules.md#write-a-narrow-rule).
- **The popup and the button are read again directly before the click.** If one of them changed and does not match the rule
  any more, nothing is pressed. This makes the gap small. It does not close it: a page can change after that read, or keep
  the name of a button and change what the button does.
- **The browser's own prompts are refused** where they can be recognized: permissions, downloads, passwords, cards, extensions,
  sign-in, passkeys, payment, sharing the screen, choosing a device, and a site that opens another program. The rule raises one `PopupDismissFailed`; a watch-only rule still reports the prompt. This is a list
  of known prompts of Edge, Chrome and Firefox, not a guarantee. Do not write a rule that matches such a prompt.
- **Checkboxes and switches**, also by their label, are changed only by a rule with their whole name or their automation ID, and once for each popup.
- **"Dismissed" means: the popup is gone** 400 ms after the click. It does not prove what the page did, or that the click was the reason.
- **The log and the events hold text of the page**, which can be personal data. Each text is cut at 1,000 characters. The JSON does not
  escape `<` and `&`: do not put it into an HTML page without encoding it.
- **A page can use much processor time** in your automation by changing all the time (about a third of one core in a test). The watch goes on.
- **A browser is known by its file name only.** Any program with the name `chrome.exe` counts as Chrome.
- **Another program in the same Windows session can stop the watch.** You then get an `InterruptError`.

## Constructors

| Constructor | Description |
|---|---|
| `BrowserInterruptUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `BrowserInterruptUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Types

### `BrowserPopupEventArgs`
Raised with `PopupDetected`, `PopupDismissed` and `PopupDismissFailed`:
`RuleName`, `Scope` (`NativeDialog` or `PageOverlay`), `Name`, `MessageText`, `Role`,
`ProcessName`, `ProcessId`, `TargetInvoked` (the element that was invoked or closed; `null`
for a watch-only rule or a failure), `Attempts`, `TimestampUtc`, and `Detail` (why a
dismissal failed; otherwise empty).

### `BrowserInterruptErrorEventArgs`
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
| `PopupDismissed` | `EventHandler<BrowserPopupEventArgs>` | A popup was dismissed by a rule. |
| `PopupDismissFailed` | `EventHandler<BrowserPopupEventArgs>` | A popup matched a rule but could not be dismissed; `Detail` says why. |
| `PopupDetected` | `EventHandler<BrowserPopupEventArgs>` | A popup matching a watch-only rule appeared (it is not touched). |
| `InterruptError` | `EventHandler<BrowserInterruptErrorEventArgs>` | The handler has a problem, such as a rule that stopped itself for dismissing too many popups, or a watch that another program stopped. |

## Methods

All 23 methods return `bool` (success) and, except `IsRunning`, have a trailing
`out string message` that is `null` on success and explains why on failure. None of them
throws.

### Rules

Examples and limits: [Rules](Documentation/Rules.md)

Every rule must name the process it applies to in `processName` (`chrome`, `msedge` or
`firefox`, with or without `.exe`; an empty one is refused): nothing here can tell a browser from
any other application, so a rule without a process would apply to every window on the desktop.
Beyond that, every rule must say enough to be specific, and a process name alone never is. A **native
dialog** rule needs at least one of `nameContains`, `messageContains` and `roleContains`
(a process-only rule would match every window of the browser, including the main window);
a native **close** rule needs `nameContains` or `messageContains`. A **page overlay** rule
needs at least one of `roleContains`, `nameContains` and `automationIdContains` (every
element on the page belongs to the browser process, so a process-only or message-only rule
would match them all). Text is matched by case-insensitive substring (literally: no wildcards or
regular expressions); every criterion you set must match. `messageContains` looks only at the
[first non-empty text element](Documentation/Rules.md#how-messagecontains-reads-the-message) inside the popup. A rule with
only `nameContains` can also match the popup's own button, because the button is a
candidate too: add `roleContains` (for example `dialog`). Rules are tried in
the order added and the first match wins.

The rule methods are named for the scope they apply to. There is deliberately **no close
rule for a page overlay**: an overlay has no window to close, so it is dismissed only by
invoking one of its own elements.

| Method | Signature | Description |
|---|---|---|
| `AddNativeDialogDismissRuleByName` | `bool AddNativeDialogDismissRuleByName(string ruleName, string nameContains, string messageContains, string processName, string targetElementName, out string message, bool exactTargetElementName = true, string roleContains = null)` | Adds a rule that dismisses a matching native dialog by invoking the named descendant element. Returns True if added; never throws. |
| `AddNativeDialogDismissRuleByAutomationId` | `bool AddNativeDialogDismissRuleByAutomationId(string ruleName, string nameContains, string messageContains, string processName, string targetAutomationId, out string message, string roleContains = null)` | Adds a rule that dismisses a matching native dialog by invoking the descendant element with the given automation ID. Returns True if added; never throws. |
| `AddNativeDialogCloseRule` | `bool AddNativeDialogCloseRule(string ruleName, string nameContains, string messageContains, string processName, out string message, string roleContains = null)` | Adds a rule that dismisses a matching native dialog by closing its window. Returns True if added; never throws. |
| `AddNativeDialogWatchOnlyRule` | `bool AddNativeDialogWatchOnlyRule(string ruleName, string nameContains, string messageContains, string processName, out string message, string roleContains = null)` | Adds a rule that only reports a matching native dialog and never touches it. Returns True if added; never throws. |
| `AddPageOverlayDismissRuleByName` | `bool AddPageOverlayDismissRuleByName(string ruleName, string nameContains, string messageContains, string processName, string targetElementName, out string message, bool exactTargetElementName = true, string roleContains = null, string automationIdContains = null)` | Adds a rule that dismisses a matching in-page overlay by invoking the named descendant element. Returns True if added; never throws. |
| `AddPageOverlayDismissRuleByAutomationId` | `bool AddPageOverlayDismissRuleByAutomationId(string ruleName, string nameContains, string messageContains, string processName, string targetAutomationId, out string message, string roleContains = null, string automationIdContains = null)` | Adds a rule that dismisses a matching in-page overlay by invoking the descendant element with the given automation ID. Returns True if added; never throws. |
| `AddPageOverlayWatchOnlyRule` | `bool AddPageOverlayWatchOnlyRule(string ruleName, string nameContains, string messageContains, string processName, out string message, string roleContains = null, string automationIdContains = null)` | Adds a rule that only reports a matching in-page overlay and never touches it. Returns True if added; never throws. |
| `RemoveRule` | `bool RemoveRule(string ruleName, out string message)` | Removes a rule. No new dismissal starts once it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. Returns True if it existed; never throws. |
| `ClearRules` | `bool ClearRules(out string message)` | Removes every rule. No new dismissal starts once it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. Returns True on success; never throws. |
| `SetRuleEnabled` | `bool SetRuleEnabled(string ruleName, bool enabled, out string message)` | Turns a rule off or on. Turning off starts no new dismissal, but one already issued may still take effect; it waits for a call under way, so a hung browser can delay it. Turning on also clears a runaway stop. Returns True on success; never throws. |
| `SetRuleSites` | `bool SetRuleSites(string ruleName, string sites, out string message)` | Limits a rule to named sites, for example shop.example, *.shop.example or http://intranet.example, with commas between them. Empty removes the limit. Without http:// an entry is only for https pages. Waits for a call under way, so a hung browser can delay it. Returns True on success; never throws. |
| `ListRulesJson` | `bool ListRulesJson(out string rulesJson, out string message)` | Lists the rules with their state and dismissal counts as JSON. Returns True on success; never throws. |

### Lifecycle

Examples and limits: [Lifecycle](Documentation/Lifecycle.md)

| Method | Signature | Description |
|---|---|---|
| `Start` | `bool Start(out string message, int sweepIntervalMs = 1000, int overlaySweepIntervalMs = 2000, int maxAttempts = 3, int maxDismissalsPerMinute = 20, int maxOverlayNodes = 5000, int maxOverlayDepth = 50)` | Starts watching for browser popups in the background and dismissing those that match a rule. Stops any other instance still watching (one that has this guard), in this process or another, and waits a few seconds for it. Returns True on success; never throws. |
| `Stop` | `bool Stop(out string message)` | Stops watching for browser popups. No new UI Automation invoke or close call starts once it returns; it waits for a call under way, so a hung browser can delay it. An action already issued may still take effect, and a dismissal result or discovery pass may raise events after it returns. Rules and the log are kept. Returns True on success, including when not running; never throws. |
| `IsRunning` | `bool IsRunning()` | Returns True while watching for browser popups is running. Never throws. |
| `Pause` | `bool Pause(out string message)` | Stops the handler touching popups until Resume, without stopping the watch. No new dismissal starts once it returns, but one already issued may still take effect. Waits for a call under way, so a hung browser can delay it. Returns True on success; never throws. |
| `Resume` | `bool Resume(out string message)` | Lets the handler dismiss popups again after Pause. Returns True on success; never throws. |

### Results

Examples and limits: [Results](Documentation/Results.md)

| Method | Signature | Description |
|---|---|---|
| `GetDismissalCount` | `bool GetDismissalCount(string ruleName, out int count, out string message)` | How many popups a rule has dismissed. Returns True on success; never throws. |
| `GetTotalDismissals` | `bool GetTotalDismissals(out int total, out string message)` | How many popups all rules have dismissed together. Returns True on success; never throws. |
| `HasUnresolvedPopup` | `bool HasUnresolvedPopup(out bool hasUnresolvedPopup, out string message)` | Whether a popup matched by a dismiss rule is still open (being retried, or given up on). Returns True on success; never throws. |
| `GetLastEventJson` | `bool GetLastEventJson(out string eventJson, out string message)` | The most recent log entry as JSON ({} if none). Returns True on success; never throws. |
| `GetLogJson` | `bool GetLogJson(int maxEntries, out string logJson, out string message)` | The most recent log entries as a JSON array, oldest first (the log keeps the last 500). Returns True on success; never throws. |
| `ClearLog` | `bool ClearLog(out string message)` | Empties the log. Counts are kept. Returns True on success; never throws. |

## Notes & Caveats

These notes are about the whole component. The limits of one member are at that member.

- **Partly verified on real browsers.** Dialogs, prompts, iframes and windows were measured in Edge 159, Chrome 159 and Firefox 162,
  with local test pages. What was not measured: real web sites, other browsers and older versions, the `Leave site?` question in
  Firefox (it was only seen, never dismissed in a test), a browser that hangs, a locked screen, a run of many hours, and Robot Studio.
- **JS `alert`/`confirm`/`prompt` are not windows of their own in Edge, Chrome and Firefox** (measured). A `NativeDialog`
  rule never sees them: use a `PageOverlay` rule with `roleContains: "dialog"`. The `beforeunload` question is a window in Edge and Chrome.
- **Headless browsers are not supported.** A headless browser has no window and no UI
  Automation tree, so there is nothing to watch. This is the most likely answer to "why
  does nothing happen".
- **Attended sessions only.** UI Automation events are not delivered while the screen is
  locked or on a secure desktop (a UAC prompt, the lock screen), so this suits an
  attended session or an unattended one with an active desktop.
- **UI Automation must see the browser.** Chrome, Edge and Firefox expose UI Automation;
  a browser or embedded web view that does not is out of reach and no rule will ever
  match it. There is no per-browser special-casing beyond the required `processName` (for
  example `chrome`, `msedge`, `firefox`).
- **Nothing runs on the automation's thread.** A hook thread receives the events
  and does almost nothing (a class check and a hand-off); a separate worker thread does the
  reading, invoking and event-raising. `Start` returns as soon as the hooks are installed,
  not after any popup has been handled.
- **Popups owned by the automation's own process are never touched.** For a popup from
  another process that a step is deliberately driving, use `Pause`/`Resume` or
  `SetRuleEnabled`.
- **A rule is a decision.** Clicking OK or Cancel on a `confirm()` changes what the page
  does next (for example whether it leaves a form with unsaved data). Write a rule only for
  a popup you have decided how to answer.
- **Events are unproven in Robot Studio.** Read `GetDismissalCount`, `HasUnresolvedPopup`
  and `GetLogJson` from a later step to learn what happened rather than depending on an
  event.
- **Clean-up.** Disposing the component (or `Stop`) removes the UI Automation handlers and
  ends both threads. It is safe to dispose while running.
- **One watcher at a time.** `Start` stops any other `BrowserInterruptUtils` instance that
  is still running and has this guard, in this process or another in the same session, so an
  old instance that was never stopped cannot keep dismissing popups. It does not interfere
  with an `InterruptUtils` watcher: the two use separate guards and can run side by side.
  See [Only one instance watches at a time](Documentation/Lifecycle.md#only-one-instance-watches-at-a-time).
- **Members with their own limits.** Read them before you use the member:
  - Events: [`PopupDismissed`](Documentation/Events.md#popupdismissed), [`PopupDismissFailed`](Documentation/Events.md#popupdismissfailed), [`PopupDetected`](Documentation/Events.md#popupdetected), [`InterruptError`](Documentation/Events.md#interrupterror)
  - Rules: [`AddNativeDialogDismissRuleByName`](Documentation/Rules.md#addnativedialogdismissrulebyname), [`AddNativeDialogDismissRuleByAutomationId`](Documentation/Rules.md#addnativedialogdismissrulebyautomationid), [`AddNativeDialogCloseRule`](Documentation/Rules.md#addnativedialogcloserule), [`AddNativeDialogWatchOnlyRule`](Documentation/Rules.md#addnativedialogwatchonlyrule), [`AddPageOverlayDismissRuleByName`](Documentation/Rules.md#addpageoverlaydismissrulebyname), [`AddPageOverlayDismissRuleByAutomationId`](Documentation/Rules.md#addpageoverlaydismissrulebyautomationid), [`AddPageOverlayWatchOnlyRule`](Documentation/Rules.md#addpageoverlaywatchonlyrule), [`RemoveRule`](Documentation/Rules.md#removerule), [`ClearRules`](Documentation/Rules.md#clearrules), [`SetRuleEnabled`](Documentation/Rules.md#setruleenabled), [`SetRuleSites`](Documentation/Rules.md#setrulesites)
  - Lifecycle: [`Start`](Documentation/Lifecycle.md#start), [`Stop`](Documentation/Lifecycle.md#stop), [`IsRunning`](Documentation/Lifecycle.md#isrunning), [`Pause`](Documentation/Lifecycle.md#pause)
  - Results: [`GetDismissalCount`](Documentation/Results.md#getdismissalcount), [`GetTotalDismissals`](Documentation/Results.md#gettotaldismissals), [`HasUnresolvedPopup`](Documentation/Results.md#hasunresolvedpopup), [`GetLastEventJson`](Documentation/Results.md#getlasteventjson), [`GetLogJson`](Documentation/Results.md#getlogjson)

## See also

- [InterruptUtils](../interruptutils/README.md) for ordinary Windows dialogs (message
  boxes and other native windows), which this component cannot replace and does not need to
  duplicate.
- [DialogUtils](../dialogutils/README.md) for filling in and clicking standard Win32
  dialogs by window handle.
- [UIAutomationUtils](../uiautomationutils/README.md) for interrogating a browser's UI
  Automation tree to find the names and roles a rule needs, and for driving page elements
  from a step.
