# WinEventAutomation

A Pega Robot Studio-ready component (`WinEventUtils`) that watches Windows UI events
via the `SetWinEventHook` API and delivers them the moment they happen — no
polling. It exposes **two consumption models over one engine**:

1. **Wait model** — synchronous `WaitForX(...)` calls that block until a matching
   event or timeout (fits the style of the existing utils).
2. **Subscribe model** — start a background watcher; events land in a
   per-subscription queue the robot polls with `GetNextEvent`. Enables
   session-wide monitors (e.g. a "guardian" that watches for unexpected dialogs
   all run long).

- Target frameworks: `net8.0-windows` and `net10.0-windows`
- Namespace: `WinEventAutomation`
- Assembly: `WinEventAutomation`

Designed to be used alongside the other components in this library: eventUtils
produces *triggers* (a dialog appeared, a window was created), and the other
utils act on them — `screencaptureutils` to capture, `dialogutils` to dismiss,
`keyboardutils`/`mouseutils` to drive input.

See the [Documentation](Documentation/README.md) folder for examples and limits
of every method, and [Worked examples](Documentation/WorkedExamples.md) for
end-to-end wait, guardian, and black-box exception patterns.

To find a method by what it does, start at the [cross-reference](../../CrossReference.md#wineventutils).

**Signatures:** [Lifecycle](#lifecycle) · [Filters](#filters) · [Wait methods](#wait-methods) · [Subscribe methods](#subscribe-methods) · [Tuning / ops](#tuning--ops)

## Types

### `WinEventCategory`
A family of WinEvents to watch: `Windows`, `Foreground`, `Dialogs`, `Titles`,
`States`, `Menus`, `WindowOps`, `Session`. `Start`/`Subscribe` each take a
single value directly; `StartCategories`/`SubscribeCategories` take one
Boolean per value.

| Category | WinEvents | Event names |
|---|---|---|
| `Windows` | `EVENT_OBJECT_CREATE/DESTROY/SHOW/HIDE` | `WindowCreated`, `WindowDestroyed`, `WindowShown`, `WindowHidden` |
| `Foreground` | `EVENT_SYSTEM_FOREGROUND`, `EVENT_OBJECT_FOCUS` | `ForegroundChanged`, `FocusChanged` |
| `Dialogs` | `EVENT_SYSTEM_DIALOGSTART/END` + heuristic: `CREATE`/`SHOW` with class `#32770` | `DialogAppeared`, `DialogClosed` |
| `Titles` | `EVENT_OBJECT_NAMECHANGE` | `TitleChanged` |
| `States` | `EVENT_OBJECT_STATECHANGE` (`VALUECHANGE` requires `SetDebounce`, even at 0 ms) | `StateChanged`, `ValueChanged` |
| `Menus` | `EVENT_SYSTEM_MENUSTART/END`, `MENUPOPUPSTART/END` | `MenuOpened`, `MenuClosed`, `MenuPopupOpened`, `MenuPopupClosed` |
| `WindowOps` | `EVENT_SYSTEM_MINIMIZESTART/END`, `MOVESIZE`, `MOVESIZEEND` | `WindowMinimized`, `WindowRestored`, `WindowMoved`, `WindowMoveEnded` |
| `Session` | `EVENT_SYSTEM_SWITCHSTART` | `SessionSwitched` |

### `WinEventName`
A specific WinEvent name (as reported in `WinEventData.Category`), for
designer-selectable input to `SetDebounce`'s enum overload instead of a
free-form string: `WindowCreated`, `WindowDestroyed`, `WindowShown`,
`WindowHidden`, `ForegroundChanged`, `FocusChanged`, `DialogAppeared`,
`DialogClosed`, `TitleChanged`, `StateChanged`, `ValueChanged`, `MenuOpened`,
`MenuClosed`, `MenuPopupOpened`, `MenuPopupClosed`, `WindowMinimized`,
`WindowRestored`, `WindowMoved`, `WindowMoveEnded`, `SessionSwitched`.

### `WinEventOverflowPolicy`
What a subscription's queue does when full, for `SetQueueLimits`'s enum
overload: `DropOldest`, `DropNewest`, `Block` (behaves exactly like
`DropNewest` - documented under [Tuning / ops](#tuning--ops)).

### `WinEventFilterField`
Which single field to match on, for `BuildFilterJson`'s designer-selectable
enum overload instead of remembering which of its seven named parameters to
fill in: `Process`, `ProcessesCsv`, `ClassName`, `TitleContains`,
`TitleMatches` (documented under [Filters](#filters)).

## `WinEventData`

The event data produced on success by `WaitForX`/`GetNextEvent` (via their
`out WinEventData eventData` parameter), and each element of the array
`GetNextEvents` produces, is a flattened, Pega-mappable snapshot of a single
WinEvent. `WinEventData` objects are per-consumer copies — subscriptions and
waiters each receive their own clone, so mutating one delivered event cannot
affect another consumer. Treat the object as read-only anyway: all properties
are plain strings/numbers/handles and have an `internal` setter, so external
code cannot mutate a delivered event even by choice. `WinEventData.Hwnd` is an
`IntPtr` so it preserves the native handle width (32-bit on x86, 64-bit on x64)
and can be passed directly to WindowUtils/UIAutomationUtils without
reconstructing it.

| Property | Type | Description |
|---|---|---|
| `EventId` | `string` | Unique id for this event (GUID, no dashes). |
| `Category` | `string` | Event name, e.g. `"WindowCreated"`, `"DialogAppeared"` — one of the `WinEventName` values, or `"Unknown"` for a WinEvent with no mapped category (still recorded, e.g. in the recent-events ring). |
| `Timestamp` | `long` | `DateTime.UtcNow` ticks at capture time. Use this, not arrival order, to correlate events across processes — see [Notes & Caveats](#notes--caveats). |
| `Hwnd` | `IntPtr` | Window handle (`IntPtr.Zero` if none). Preserves the native handle width (32-bit on x86, 64-bit on x64) and can be passed directly to WindowUtils/UIAutomationUtils methods without reconstructing it. |
| `ProcessName` | `string` | Process image name (e.g. `"notepad"`), or null if unknown. |
| `ProcessId` | `uint` | Owning process id. |
| `ClassName` | `string` | Window class name (e.g. `"#32770"` for a dialog), or null. |
| `Title` | `string` | The first 1,000 characters of the window title at capture time, or null. A `WindowDestroyed` event has the last title that the component saw: see [WaitForWindowDestroyed](Documentation/WaitMethods.md#waitforwindowdestroyed). |
| `State` | `string` | Normalized state for state-change events, e.g. `"Visible"`, `"Minimized"`. Null for every other event category. |

| Method | Signature | Description |
|---|---|---|
| `Clone` | `WinEventData Clone()` | Returns a shallow copy with the same property values. Subscriptions and waiters each receive their own clone, so mutating one delivered event cannot affect another consumer. |
| `ToJson` | `string ToJson()` | Serializes this event to a compact JSON object — the same shape `GetNextEventsJson`/`DumpRecentEvents` produce. Never throws; returns `"{}"` on a serialization failure. |

## 30-second overview

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Windows, out _);

// Wait model: block until notepad's window appears.
bool ok = events.WaitForWindowCreated("{\"process\":\"notepad\"}", 10000, out WinEventData created, out _);
if (ok)
    Console.WriteLine("notepad appeared: " + created.ToJson());
```

`Start` installs **one** WinEvent hook covering the whole SYSTEM+OBJECT range on a
dedicated background thread with its own message pump. The callback enriches each
event (class, title, pid, process name) with a hard ~30 ms budget and fans it out
to matching subscriptions and waiters. `EVENT_OBJECT_LOCATIONCHANGE` is never
subscribed — see [Notes & Caveats](#notes--caveats). For longer end-to-end
flows (Wait + click OK, Guardian loop, and Black-box exception dump), see
[Worked examples](Documentation/WorkedExamples.md).

## Methods

### Lifecycle

Start the hook thread, activate event categories, and stop watching. Examples and limits: [Lifecycle](Documentation/Lifecycle.md)

| Method | Signature | Description |
|---|---|---|
| `Initialize` | `bool Initialize(out string message)` | Starts the background hook thread (idempotent). Returns True on success; `message` is null on success, a reason otherwise. Never throws. |
| `Start` | `bool Start(WinEventCategory category, out string message)` | Activates a single category and installs the hook — the common case for a simple wait. Fails if categories are already active (call `Stop` first), or if Windows refuses the hook; `Start` can then be called again. Returns True when the hook is installed; `message` is null on success, a reason otherwise. Never throws. |
| `StartCategories` | `bool StartCategories(bool? windows, bool? foreground, bool? dialogs, bool? titles, bool? states, bool? menus, bool? windowOps, bool? session, out string message)` | Same as `Start`, but with one Boolean checkbox per category instead of a comma-separated, typo-prone string. Every flag is nullable — an unwired port on the Pega design surface is treated the same as an explicit `False`. Fails if categories are already active, if every flag is `false`/unset, or if Windows refuses the hook. Never throws. |
| `Stop` | `bool Stop(out string message)` | Unhooks; queues are preserved so they can still be drained. Returns False with a message when the component was never initialized. Never throws. |

`Dispose()` (inherited from `Component`) performs full teardown — unhooks, stops the thread, and clears subscriptions and waiters. Safe to call multiple times; the instance is final afterwards — a later `Initialize()` returns False, so create a new instance. See [Dispose at the end](Documentation/Lifecycle.md#dispose-at-the-end).

### Filters

Build filter JSON strings from scalar parameters without hand-authoring JSON. Examples, filter rules and limits: [Filters](Documentation/Filters.md)

| Method | Signature | Description |
|---|---|---|
| `BuildFilterJson` | `string BuildFilterJson(WinEventFilterField field, string value, bool? hasButtonChildren = null)` | Same as the full overload, but takes a single designer-selectable `WinEventFilterField` instead of naming all seven parameters — the common case of filtering on exactly one field. |
| `BuildFilterJson` | `string BuildFilterJson(string process = null, string processesCsv = null, string className = null, string titleContains = null, string titleMatches = null, bool? hasButtonChildren = null, bool? excludeSelf = null)` | Builds a compact filter JSON string from scalar parameters for `Subscribe`/`WaitForX`/`WasWindowCreated`; omitted parameters are left out of the JSON. Never throws. |

### Wait methods

Wait synchronously for one matching event, check live windows without blocking, or look back at recently created windows. Examples and limits: [WaitMethods](Documentation/WaitMethods.md) · [Worked examples](Documentation/WorkedExamples.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForWindowCreated` | `bool WaitForWindowCreated(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `WindowCreated`. |
| `WaitForWindowDestroyed` | `bool WaitForWindowDestroyed(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `WindowDestroyed`. |
| `WaitForWindowShown` | `bool WaitForWindowShown(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `WindowShown`. |
| `WaitForForegroundChanged` | `bool WaitForForegroundChanged(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `ForegroundChanged`. |
| `WaitForTitleChanged` | `bool WaitForTitleChanged(string filterJson, string titleRegex, int timeoutMs, out WinEventData eventData, out string message)` | Matches `TitleChanged` + title regex. |
| `WaitForDialogAppeared` | `bool WaitForDialogAppeared(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `DialogAppeared`/`DialogClosed` + `#32770` heuristic. |
| `WaitForStateChanged` | `bool WaitForStateChanged(string filterJson, string stateRegex, int timeoutMs, out WinEventData eventData, out string message)` | Matches `StateChanged` + state regex. |
| `WaitForMenuOpened` | `bool WaitForMenuOpened(string filterJson, int timeoutMs, out WinEventData eventData, out string message)` | Matches `MenuOpened`/`MenuPopupOpened`. |
| `IsWindow` | `bool IsWindow(string filterJson, out IntPtr hwnd, out string message)` | Non-blocking check for a matching live top-level window and returns its handle. |
| `IsDialog` | `bool IsDialog(string filterJson, out IntPtr hwnd, out string message)` | Non-blocking check for a matching live `#32770` dialog and returns its handle. |
| `IsMenu` | `bool IsMenu(string filterJson, out IntPtr hwnd, out string message)` | Non-blocking check for a matching live `#32768` menu window and returns its handle. |
| `WasWindowCreated` | `bool WasWindowCreated(string filterJson, int withinLastMs, out string message)` | Non-blocking lookback over the list of created windows (the last 500 of each process, 5,000 in all). Returns True if found, False if not found (normal, `message` null), on failure, or when the answer is not sure because events of that time were dropped, a title was too slow or a program has no name (`message` set). |
| `CancelWaits` | `bool CancelWaits(out string message)` | Releases all pending waits (each reports a timeout). |

### Subscribe methods

Collect matching events in background per-subscription queues and drain or inspect them on demand. Examples and limits: [Subscribe](Documentation/Subscribe.md) · [Worked examples](Documentation/WorkedExamples.md)

| Method | Signature | Description |
|---|---|---|
| `Subscribe` | `bool Subscribe(WinEventCategory category, string filterJson, string subscriptionId, out string message)` | Registers a subscription for a single category — the common case. Returns True on success; `message` is null on success, a reason otherwise (malformed filter JSON, duplicate id). Never throws. |
| `SubscribeCategories` | `bool SubscribeCategories(bool? windows, bool? foreground, bool? dialogs, bool? titles, bool? states, bool? menus, bool? windowOps, bool? session, string filterJson, string subscriptionId, out string message)` | Same as `Subscribe`, but with one Boolean checkbox per category instead of a comma-separated, typo-prone string. Every flag is nullable — an unwired port is treated the same as an explicit `False`. Returns False if every flag is `false`/unset. Never throws. |
| `Unsubscribe` | `bool Unsubscribe(string subscriptionId, out string message)` | Removes a subscription and drops its queue; a blocked `GetNextEvent` is woken and returns False with a message. Returns True if it existed; `message` is null on success, a reason otherwise. |
| `GetNextEvent` | `bool GetNextEvent(string subscriptionId, int timeoutMs, out WinEventData eventData, out string message)` | Blocks up to `timeoutMs` for the next queued event — always exactly one, so it returns `WinEventData` directly. Returns True when an event was dequeued; False on a normal timeout with an empty queue (`message` null) or a real failure such as an unknown subscription (`message` set). |
| `GetNextEvents` | `bool GetNextEvents(string subscriptionId, int maxCount, int drainMs, out WinEventData[] events, out string message)` | Drains up to `maxCount` events into `events`, for at most `drainMs` milliseconds. With `drainMs` 0 it takes the events that are in the queue and does not wait. Returns True on success; `message` is null on success, a reason otherwise. |
| `GetNextEventsJson` | `bool GetNextEventsJson(string subscriptionId, int maxCount, int drainMs, out string json, out string message)` | Same, as a JSON array (the same shape `DumpRecentEvents` produces), for designers without an `WinEventData[]` proxy. |
| `HasEvents` | `bool HasEvents(string subscriptionId, out int count, out string message)` | Reports queued-event count. Returns True when the subscription exists; `message` is null on success, a reason otherwise (unknown subscription). |
| `GetMissedEvents` | `bool GetMissedEvents(string subscriptionId, out int droppedCount, out int patternTimeoutCount, out bool eventsMayBeMissing, out string message)` | Reports how many events the subscription missed since it was made. `droppedCount`: lost because the queue was full or its limit was lowered. `patternTimeoutCount`: not compared, because the title was too slow for `titleMatches`. The counts only go up. `eventsMayBeMissing`: True when Windows can have dropped events since the subscription was made, or while the watch is more than 1 second behind (see [Notes & Caveats](#notes--caveats)). Returns True when the subscription exists, also when nothing was missed. `message` is a reason when it returns False. With True it is null, or it says how many events could not be compared because [the program has no name](Documentation/Filters.md#programs-without-a-name). |
| `ClearQueue` | `bool ClearQueue(string subscriptionId, out string message)` | Drops all queued events. Returns True when the subscription exists; `message` is null on success, a reason otherwise. |

### Tuning / ops

Tune debounce windows, bound subscription queues, and dump recent diagnostic events. Examples and limits: [Tuning](Documentation/Tuning.md)

| Method | Signature | Description |
|---|---|---|
| `SetDebounce` | `bool SetDebounce(string eventName, int debounceMs, out string message)` | Dedupes per (hwnd, event-name) for each subscription, and once for all waits together. An event that did not match the filter does not count as the first one. Defaults: 150 ms for `WindowShown`/`WindowHidden`, 0 otherwise. `ValueChanged` is off by default. Call `SetDebounce("ValueChanged", 0, out _)` to enable it without debounce for all `States` subscriptions on this component. It stays on across `Stop` and cannot be turned off again. Save dialogs fire 4-6 SHOWs in ~200 ms; debounce coalesces them to 1. Returns True on success; `message` is null on success, a reason otherwise. |
| `SetDebounce` | `bool SetDebounce(WinEventName eventName, int debounceMs, out string message)` | Same, taking the repository-owned `WinEventName` enum instead of a free-form, typo-prone string. |
| `SetQueueLimits` | `bool SetQueueLimits(int maxEvents, string overflowPolicy, out string message)` | Per-subscription queue bound + policy: `"DropOldest"` (default), `"DropNewest"`, `"Block"`. `"Block"` is accepted for compatibility but behaves exactly like `"DropNewest"` — the hook thread must never block, so a full queue always drops the arriving event. A lower limit immediately drops excess events under the new policy, oldest for `DropOldest` and newest for `DropNewest` or `Block`. `GetMissedEvents` counts each loss. Each queued event can have a title of 1,000 characters, so a very high limit can use much memory. Returns True on success; `message` is null on success, a reason otherwise (invalid arguments). |
| `SetQueueLimits` | `bool SetQueueLimits(int maxEvents, WinEventOverflowPolicy overflowPolicy, out string message)` | Same, taking the repository-owned `WinEventOverflowPolicy` enum (`DropOldest`, `DropNewest`, `Block`) instead of a free-form string. |
| `DumpRecentEvents` | `bool DumpRecentEvents(int count, out string json, out string message)` | Last N events as a JSON array in `json` (ring buffer, max 500). Even after `Stop`, the result includes window titles from all programs regardless of subscriptions. Titles may contain customer names. Remove them before logging. Returns True on success; `message` is null on success, a reason otherwise. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **Public methods never throw; every method except `BuildFilterJson` returns `bool` with an `out string message`** (`null` on success). `BuildFilterJson` returns filter JSON text directly and has **no message** parameter (on invalid input it returns JSON that every other method refuses with a message). Abnormal results (hook install failure, malformed filter JSON, invalid regex, categories already active, unknown subscription) are reported through `out string message`. Where a method's real answer is itself a yes/no (found a match? dequeued an event?), that answer **is** the return value rather than a separate output — `WaitForX`, `IsWindow`, `IsDialog`, `IsMenu`, `WasWindowCreated`, and `GetNextEvent` fold a timeout/not-found/empty-queue result into `False` plus `message`, rather than an extra `out bool timedOut`/`wasCreated`/`hasEvent`. For `IsWindow`, `IsDialog`, `IsMenu`, `WasWindowCreated`, and `GetNextEvent`, `message` is `null` for that normal negative ("nothing found" / empty queue) and set for a real operational failure or doubt (engine not started, unknown subscription, malformed input, slow title, unnamed process, or dropped events) — check `message` when an automation needs to tell the two `False` cases apart. For `WaitForX`, a timeout always sets `message` starting with `"Timed out after <n> ms waiting for <event>."`. A failed hook makes `Start`/`StartCategories` return `False`, with the Win32 error in `message`.
- **An event is a hint, not a proof.** Any program on the desktop can report an event for a window of another program, also a `WindowDestroyed` for a window that is still open. It can also copy a title, a class or the file name of a program. Before the robot clicks or types, look at the window again, for example with `IsWindow`.
- **Only windows raise `WindowCreated`, `WindowDestroyed`, `WindowShown` and `WindowHidden`** — the same Windows events for an object inside a window, such as an item of a list, are not reported. Focus, title, state and value events of such objects are.
- **`EVENT_OBJECT_LOCATIONCHANGE` is never subscribed** in any category mask — it fires constantly (every move/resize of every window) and would flood the pump.
- **The callback does near-zero work** — no UIA, OCR, file IO, or blocking calls. If the pump stalls, all system event delivery stalls.
- **`Dispose()` is deterministic** — it unhooks and stops the pump thread even if the robot re-initializes the component mid-run. A leaked hook would otherwise show up later as "events silently stopped".
- **No guarantee of events from Electron/Java apps.** Electron and Java (Swing/AWT) render into a single top-level window and often do not raise the standard WinEvents for their internal UI. Prefer `uiautomationutils` for those.
- **Ordering across processes is not guaranteed.** WinEvents from different processes can arrive out of order; use `WinEventData.Timestamp` (UTC ticks) for any ordering decisions.
- **Attended vs unattended.** WinEvent delivery requires an interactive desktop session. On a locked screen or secure desktop, events are not delivered. This component is for attended automations and unattended sessions with an active interactive desktop.
- **Programs of another Windows account have no `ProcessName`.** A robot without administrator rights gets the event, the title, the class and the process ID, but the name is empty, and a filter on `process` never matches. The same is true when an administrator typed the password of another account to start the program. An elevated program of the robot's own account works as any other. A message says why; see [Programs without a name](Documentation/Filters.md#programs-without-a-name).
- **Windows itself drops events when the watch falls behind.** It keeps at most 10,000 waiting events for the watch, and drops the newer ones above that. That needs a slow filter (`hasButtonChildren` on windows with thousands of children, or a slow pattern), or two or more programs that report many thousands of events each second. Windows gives no count, but the component sees from the times of the events that at least 9,000 waited. From then on the robot learns that **events can be missing**, not how many:
  - `GetMissedEvents` gives `eventsMayBeMissing` True for each subscription that existed then. It stays True. To start again, unsubscribe and subscribe again.
  - `WasWindowCreated` returns `false` with a message for that time, and not with `null`.
  - A wait that times out says it at the end of its message.

  While the watch is more than 1 second behind, they say so too, because an event can still wait. That goes away when the watch has caught up. `Stop` in such a moment counts as a loss: the subscriptions do not get the events that still wait. **When the robot is not sure, look at the window itself, for example with `IsWindow`.** The number 10,000 was measured on Windows 11. If a computer has a lower limit, a loss below 9,000 events shows only as "behind".
- **`WINEVENT_SKIPOWNPROCESS`** is set, so events from the robot's own process are not delivered. Use `excludeSelf` in a filter only when you need to exclude a *different* process that happens to be the engine host.
- **Methods with their own limits.** Read them before you use the method:
  - Lifecycle: [`Initialize`](Documentation/Lifecycle.md#initialize), [`Start`](Documentation/Lifecycle.md#start-startcategories), [`StartCategories`](Documentation/Lifecycle.md#start-startcategories), [`Stop`](Documentation/Lifecycle.md#stop)
  - Filters: [`BuildFilterJson`](Documentation/Filters.md#buildfilterjson)
  - Wait methods: [`WaitForWindowCreated`](Documentation/WaitMethods.md#waitforwindowcreated), [`WaitForWindowDestroyed`](Documentation/WaitMethods.md#waitforwindowdestroyed), [`WaitForWindowShown`](Documentation/WaitMethods.md#waitforwindowshown), [`WaitForForegroundChanged`](Documentation/WaitMethods.md#waitforforegroundchanged), [`WaitForTitleChanged`](Documentation/WaitMethods.md#waitfortitlechanged), [`WaitForDialogAppeared`](Documentation/WaitMethods.md#waitfordialogappeared), [`WaitForStateChanged`](Documentation/WaitMethods.md#waitforstatechanged), [`WaitForMenuOpened`](Documentation/WaitMethods.md#waitformenuopened), [`IsWindow`](Documentation/WaitMethods.md#iswindow-isdialog-ismenu), [`IsDialog`](Documentation/WaitMethods.md#iswindow-isdialog-ismenu), [`IsMenu`](Documentation/WaitMethods.md#iswindow-isdialog-ismenu), [`WasWindowCreated`](Documentation/WaitMethods.md#waswindowcreated), [`CancelWaits`](Documentation/WaitMethods.md#cancelwaits)
  - Subscribe methods: [`Subscribe`](Documentation/Subscribe.md#subscribe-subscribecategories), [`SubscribeCategories`](Documentation/Subscribe.md#subscribe-subscribecategories), [`Unsubscribe`](Documentation/Subscribe.md#unsubscribe), [`GetNextEvent`](Documentation/Subscribe.md#getnextevent), [`GetNextEvents`](Documentation/Subscribe.md#getnextevents-getnexteventsjson), [`GetNextEventsJson`](Documentation/Subscribe.md#getnextevents-getnexteventsjson), [`GetMissedEvents`](Documentation/Subscribe.md#getmissedevents), [`ClearQueue`](Documentation/Subscribe.md#clearqueue)
  - Tuning / ops: [`SetDebounce`](Documentation/Tuning.md#setdebounce), [`SetQueueLimits`](Documentation/Tuning.md#setqueuelimits), [`DumpRecentEvents`](Documentation/Tuning.md#dumprecentevents)
