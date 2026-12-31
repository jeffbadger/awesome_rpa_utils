# Wait methods

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#wait-methods) · [All pages](README.md)

Synchronous `WaitForX` calls that block until a matching event or timeout, plus non-blocking window checks and lookback.

> [!WARNING]
> **An event is a hint, not a proof.** Any program on the desktop can report an event for a window of another program, also a `WindowDestroyed` for a window that is still open. It can also copy a title, a class, or the file name of a program. Before the robot clicks or types, look at the window again, for example with [`IsWindow`](#iswindow-isdialog-ismenu) or [`IsDialog`](#iswindow-isdialog-ismenu). See [Notes & Caveats](../README.md#notes--caveats).

**For every `WaitForX` method on this page**

- Call `Initialize` and `Start`/`StartCategories` with the category the wait needs before calling `WaitForX`. If the engine is not running, a wait returns `false` immediately with a message.
- A wait always resolves to exactly one event — the first match, then it stops listening — so every `WaitForX` method returns a single `WinEventData` object directly; there is no separate JSON+handle overload or `...AsEventData` sibling. `WinEventData.Hwnd` is already an `IntPtr`, ready to pass to `WindowUtils`/`UIAutomationUtils`.
- A wait returns `false` on any failure — a timeout, a stopped engine, a malformed filter, or an uncompilable regex — with `message` explaining which (`eventData` is `null` either way; there is no separate `timedOut` output).
- A timeout's message starts with `"Timed out after <n> ms waiting for <event>."`. Check for that prefix, and not for the whole text, if an automation needs to branch on timeout specifically rather than treat every failure the same way. More text follows when the event was perhaps there: a title was too slow for the pattern, a program had no name (`Windows denied access to its name`), `Events can be missing` (Windows may have dropped events during the wait), or `The watch is more than 1 second behind`. Then look at the window itself, for example with `IsWindow`.
- A `timeoutMs` of 0 or negative is an immediate timeout (nothing keeps waiting).
- When Windows ends the watch with an error, a wait returns `false` at once with `"The watch ended: <reason>. Call Stop() and Start() to watch again."`
- **Do not use `WaitForX` for file or process waits** — these are UI-event waits; a process that never creates a window (or a file operation that never touches a window) will simply time out. Use `CommandLineUtils`/`ServiceUtils` for those.

**On this page:** [WaitForWindowCreated](#waitforwindowcreated) · [WaitForWindowDestroyed](#waitforwindowdestroyed) · [WaitForWindowShown](#waitforwindowshown) · [WaitForForegroundChanged](#waitforforegroundchanged) · [WaitForTitleChanged](#waitfortitlechanged) · [WaitForDialogAppeared](#waitfordialogappeared) · [WaitForStateChanged](#waitforstatechanged) · [WaitForMenuOpened](#waitformenuopened) · [IsWindow, IsDialog, IsMenu](#iswindow-isdialog-ismenu) · [WasWindowCreated](#waswindowcreated) · [CancelWaits](#cancelwaits)

## WaitForWindowCreated

Waits for a `WindowCreated` event matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Windows` category, wait up to 10 seconds for Notepad's window to be created, and activate it using its handle.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Windows, out _);

string filter = events.BuildFilterJson(process: "notepad");
if (events.WaitForWindowCreated(filter, 10000, out WinEventData created, out string message))
{
    window.ActivateWindow(created.Hwnd, out _); // ready to pass to WindowUtils directly
}
```

**Limits**

- Requires `WinEventCategory.Windows` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended (`"The watch ended: <reason>. Call Stop() and Start() to watch again."`).
- Only windows raise `WindowCreated` — the same Windows event for an object inside a window, such as an item of a list, is not reported.
- A program adds a dialog's buttons a moment after creating the window, so `hasButtonChildren: false` can match a dialog's `WindowCreated` event; for `hasButtonChildren: true`, wait for a later event such as `WaitForWindowShown`.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for WindowCreated."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Do not use for file or process waits. Verify the live window again before clicking or typing.

## WaitForWindowDestroyed

Waits for a `WindowDestroyed` event matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Windows` category and wait for a Notepad window to close.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Windows, out _);

string filter = events.BuildFilterJson(process: "notepad");
bool closed = events.WaitForWindowDestroyed(filter, 15000, out WinEventData destroyed, out string message);
```

**Limits**

- Requires `WinEventCategory.Windows` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- **Carries the last known identity:** Windows reports the end of a window after it happened, so the window is often gone already. The event then has the `ClassName`, `Title`, `ProcessId`, and `ProcessName` that the component saw last. It knows every top-level window that was open at `Start`, and every window that was still open when the component handled an event of it. For any other window these fields can be empty, and a filter on them does not match: a control inside a window that was open before `Start`, or a window that opened and closed again within a moment. `hasButtonChildren` (`true` or `false`) does not match a window that is gone.
- Only windows raise `WindowDestroyed` — the end of an object inside a window, such as an item of a list, does not count.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for WindowDestroyed."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Any program can report a `WindowDestroyed` for a window that is still open; check with `IsWindow` when it matters. Do not use for file or process waits.

## WaitForWindowShown

Waits for a `WindowShown` event matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Windows` category and wait for a dialog window of `myapp` that already has a button child to be shown.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Windows, out _);

string filter = events.BuildFilterJson(process: "myapp", hasButtonChildren: true);
if (events.WaitForWindowShown(filter, 10000, out WinEventData shown, out string message))
{
    Console.WriteLine("Shown: " + shown.Title);
}
```

**Limits**

- Requires `WinEventCategory.Windows` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- Only windows raise `WindowShown` — the same Windows event for an object inside a window, such as an item of a list, is not reported.
- Debounced by 150 ms by default across all waits together (`SetDebounce`), so rapid `SHOW` bursts on the same window coalesce to one.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for WindowShown."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Do not use for file or process waits. Verify the live window again before clicking or typing.

## WaitForForegroundChanged

Waits for a `ForegroundChanged` event matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Foreground` category and wait until `saplogon` becomes the foreground window.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Foreground, out _);

string filter = events.BuildFilterJson(process: "saplogon");
if (events.WaitForForegroundChanged(filter, 10000, out WinEventData fg, out string message))
{
    Console.WriteLine("Foreground window: " + fg.Title);
}
```

**Limits**

- Requires `WinEventCategory.Foreground` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- Matches `ForegroundChanged` (`EVENT_SYSTEM_FOREGROUND`), not `FocusChanged`.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for ForegroundChanged."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Do not use for file or process waits. Verify the live window again before clicking or typing.

## WaitForTitleChanged

Waits for a `TitleChanged` event matching the filter whose new title matches `titleRegex`.

**In:** `filterJson`, `titleRegex`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Titles` category and wait until a Notepad window's title starts with `"Report.txt"`.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Titles, out _);

string filter = events.BuildFilterJson(process: "notepad");
if (events.WaitForTitleChanged(filter, "^Report\\.txt", 10000, out WinEventData renamed, out string message))
{
    Console.WriteLine("New title: " + renamed.Title);
}
```

**Limits**

- Requires `WinEventCategory.Titles` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- `titleRegex` is case-insensitive (`null`/empty matches any title). An uncompilable `titleRegex` returns `false` with a message before waiting begins. Avoid lookarounds, backreferences, atomic groups, and very large repeat counts: a title that takes more than 250 ms does not match and delays all events for 250 ms ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)).
- Also reports title changes of objects inside a window (`OBJID_CLIENT`), not only top-level windows.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for TitleChanged."`, plus a note at the end if a title was too slow, a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Do not use for file or process waits. Verify the live window again before clicking or typing.

## WaitForDialogAppeared

Waits for a dialog event (`DialogAppeared`, `DialogClosed`, or a `#32770` window being created or shown) matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Dialogs` category, wait for a `"Save As"` dialog from Notepad, ignore `DialogClosed`, and confirm the live dialog before acting on it.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Dialogs, out _);

string filter = events.BuildFilterJson(process: "notepad", titleContains: "Save As");
if (events.WaitForDialogAppeared(filter, 10000, out WinEventData dialog, out string message) &&
    dialog.Category != "DialogClosed" &&
    events.IsDialog(filter, out IntPtr hwnd, out _) && hwnd == dialog.Hwnd)
{
    Console.WriteLine("Dialog appeared: " + dialog.Title);
}
```

**Limits**

- **Also returns when a dialog closes (`DialogClosed`).** Matches `DialogAppeared`, `DialogClosed`, and `#32770` windows raising `WindowCreated` or `WindowShown`. Check `eventData.Category` (for example `eventData.Category != "DialogClosed"`) before acting on the dialog.
- Requires `WinEventCategory.Dialogs` to be active (which covers both `SYSTEM_DIALOGSTART/END` and the `#32770` `CREATE`/`SHOW` heuristic). Returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for DialogAppeared."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live dialog with `IsDialog`.
- Do not use for file or process waits. Verify the live dialog again with `IsDialog` before clicking or typing.

## WaitForStateChanged

Waits for a `StateChanged` event matching the filter whose normalized state matches `stateRegex`.

**In:** `filterJson`, `stateRegex`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `States` category and wait until a window of `myapp` enters the `"Minimized"` state.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.States, out _);

string filter = events.BuildFilterJson(process: "myapp");
if (events.WaitForStateChanged(filter, "^Minimized", 10000, out WinEventData changed, out string message))
{
    Console.WriteLine("State: " + changed.State);
}
```

**Limits**

- Requires `WinEventCategory.States` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- Matches `StateChanged` only (not `ValueChanged`, which is delivered only to `States` subscriptions after [`SetDebounce`](Tuning.md#setdebounce) enables it). `eventData.State` is `"Visible"`, `"Hidden"`, or `"Minimized"`, optionally with `",Disabled"`. Also reports state changes of objects inside a window (`OBJID_CLIENT`).
- `stateRegex` is case-insensitive (`null`/empty matches any state). An uncompilable `stateRegex` returns `false` with a message before waiting begins. Avoid lookarounds, backreferences, atomic groups, and very large repeat counts: a pattern that takes more than 250 ms does not match and delays all events for 250 ms ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)).
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for StateChanged."`, plus a note at the end if a pattern was too slow, a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live window with `IsWindow`.
- Do not use for file or process waits.

## WaitForMenuOpened

Waits for a `MenuOpened` or `MenuPopupOpened` event matching the filter.

**In:** `filterJson`, `timeoutMs`

**Out:** `eventData`, `message` (`null` on success, a reason on `false`)

**Example.** Start the `Menus` category and wait for a menu or popup menu to open in Notepad.

```csharp
var events = new WinEventUtils();
events.Initialize(out _);
events.Start(WinEventCategory.Menus, out _);

string filter = events.BuildFilterJson(process: "notepad");
if (events.WaitForMenuOpened(filter, 5000, out WinEventData menu, out string message))
{
    Console.WriteLine("Menu opened: " + menu.Category);
}
```

**Limits**

- Requires `WinEventCategory.Menus` to be active; returns `false` with a message if the engine is not running, on a malformed filter, or if the watch ended.
- Matches both `MenuOpened` (`EVENT_SYSTEM_MENUSTART`) and `MenuPopupOpened` (`EVENT_SYSTEM_MENUPOPUPSTART`).
- Timeout (`timeoutMs <= 0` is immediate) returns `false` with a message starting with `"Timed out after <n> ms waiting for MenuOpened."`, plus a note at the end if a title was too slow ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), a program had no name ([Programs without a name](Filters.md#programs-without-a-name)), Windows may have dropped events, or the watch is more than 1 second behind — check the live menu with `IsMenu`.
- Do not use for file or process waits. Verify the live menu again with `IsMenu` before clicking or typing.

## IsWindow, IsDialog, IsMenu

- `IsWindow`: Non-blocking check for a matching live top-level window; returns its handle.
- `IsDialog`: Non-blocking check for a matching live `#32770` dialog window; returns its handle.
- `IsMenu`: Non-blocking check for a matching live `#32768` menu window; returns its handle.

**In:** `filterJson`

**Out:** `hwnd`, `message` (`null` on success or normal "nothing found"; set on failure or doubt)

**Example.** Check whether a Notepad window, a `#32770` dialog, or any menu window is already open without blocking.

```csharp
bool exists = events.IsWindow("{\"process\":\"notepad\"}", out IntPtr hwnd, out string message);
bool dialogExists = events.IsDialog("{\"class\":\"#32770\"}", out IntPtr dialogHwnd, out message);
bool menuExists = events.IsMenu(null, out IntPtr menuHwnd, out message);
```

**Limits**

- Does not require the event engine to be started (non-blocking enumeration of live top-level windows; requires Windows).
- **`false` with a `null` `message` means no matching window was found.** `false` with `message` set means either a real failure (malformed filter, Win32 failure) or that the answer is not sure because a title was too slow for `titleMatches` ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), Windows denied access to the name of a process that the filter asks for ([Programs without a name](Filters.md#programs-without-a-name)), or the search stopped after 5 seconds.
- Stops after 5 seconds when slow titles or button checks delay enumeration.
- Returns the first matching handle (`hwnd`). When checking an event handle before clicking, compare the returned handle against `eventData.Hwnd` and skip the click if they differ.
- `IsDialog`: Matches only live top-level windows with class `#32770`.
- `IsMenu`: Matches only live top-level windows with class `#32768`.

## WasWindowCreated

Non-blocking lookback over the list of recently created windows; reports whether a matching `WindowCreated` event was captured within the last `withinLastMs` milliseconds.

**In:** `filterJson`, `withinLastMs`

**Out:** `message` (`null` on success or normal "not found"; set on failure or doubt)

**Example.** Check whether Notepad opened a window in the last 5 seconds without waiting for a new event.

```csharp
bool wasCreated = events.WasWindowCreated("{\"process\":\"notepad\"}", 5000, out string message);
if (!wasCreated && message != null)
{
    // Operational failure or not sure (dropped events, slow title, unnamed process, or watch behind).
}
```

**Limits**

- Requires the engine to be initialized (`Initialize`/`Start`); returns `false` with a message if not started or on a malformed filter.
- **`false` with a `null` `message` means nothing was found** (and that all created windows of that time were kept, Windows did not drop events of that time, and the watch is not behind). **`false` with `message` set** means either a failure or that the answer is not sure: so many windows were created that older ones were pushed out, a title was too slow for `titleMatches` ([Patterns that a title can make slow](Filters.md#patterns-that-a-title-can-make-slow)), Windows denied access to the name of a program that `process` asks for ([Programs without a name](Filters.md#programs-without-a-name)), the search stopped after 5 seconds, Windows may have dropped events of that time, or the watch is more than 1 second behind. When not sure, look at the live window itself (for example with `IsWindow`), or ask again when the watch has caught up. For a program without a name, filter on the title or the class.
- Keeps its own list of created windows: the last 500 created windows of each process, and 5,000 in all, with at most 4 different titles/classes for one window (so another program with many events does not hide a window). There is no separate `out bool wasCreated`.

## CancelWaits

Releases all pending `WaitForX` calls immediately so each returns `false` and reports a timeout.

**In:** nothing

**Out:** `message` (`null` on success, a reason on `false`)

**Example.** Cancel any pending waits on shutdown or when another branch of an automation decides to stop waiting.

```csharp
events.CancelWaits(out string message);
```

**Limits**

- Each released wait returns `false` and reports a normal timeout message — there is no separate cancelled flag or distinct message.
- Does not affect background subscriptions or their queued events.
