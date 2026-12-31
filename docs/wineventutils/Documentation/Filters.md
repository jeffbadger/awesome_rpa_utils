# Filters

[Find a method](../../../CrossReference.md#wineventutils) · [Exact signatures](../README.md#filters) · [All pages](README.md)

Build compact JSON filters for `WaitForX`, `Subscribe`, `IsWindow`/`IsDialog`/`IsMenu`, and `WasWindowCreated`.

**For every filter**

- Every `WaitForX`, `Subscribe`, `IsWindow`/`IsDialog`/`IsMenu`, and `WasWindowCreated` call takes a filter as a JSON string. All fields are optional — an unset field is a wildcard (`null`, empty string, or `"{}"` matches all events).
- **Prefer `BuildFilterJson` over hand-authoring JSON yourself.** It is easy to typo a key name or forget to escape a quote, and a malformed filter fails at the call site with a message only when the robot runs.
- Invalid input is rejected, never silently ignored: malformed filter JSON, an unknown key, a value of the wrong type, a `processes` list without names, or an uncompilable `titleMatches` regex all make `Subscribe`, `WaitForX`, `IsWindow`/`IsDialog`/`IsMenu`, and `WasWindowCreated` return `false` with a message naming the problem. `Start`/`StartCategories`/`Subscribe`/`SubscribeCategories` all take `WinEventCategory` directly, so there is no category name to typo.

**On this page:** [BuildFilterJson](#buildfilterjson) · [Supported JSON keys](#supported-json-keys) · [Patterns that a title can make slow](#patterns-that-a-title-can-make-slow) · [Programs without a name](#programs-without-a-name) · [Fluent construction (.NET callers)](#fluent-construction-net-callers)

## BuildFilterJson

Builds a compact filter JSON string from scalar parameters (or a single `WinEventFilterField` enum value) so an automation does not have to hand-author or escape JSON; returns filter JSON directly with **no message** parameter.

**In:**
- Full overload: `[process = null]`, `[processesCsv = null]`, `[className = null]`, `[titleContains = null]`, `[titleMatches = null]`, `[hasButtonChildren = null]`, `[excludeSelf = null]`
- Single-field overload: `field`, `value`, `[hasButtonChildren = null]`

**Out:** returns the filter JSON string directly (**no message** output)

**Example.** Build filters with named parameters, a comma-separated process list, or the single-field `WinEventFilterField` enum overload.

```csharp
// Don't: hand-authored JSON — easy to typo a key or forget a quote/comma. The
// method then returns False with a message, and only when the robot runs.
events.Subscribe(WinEventCategory.Windows, "{\"process\":\"notepad\",\"class\":\"#32770\",\"titleContains\":\"Save\"}", "sub", out string message);

// Do: BuildFilterJson — same result, no JSON to author or escape.
string filterJson = events.BuildFilterJson(process: "notepad", className: "#32770", titleContains: "Save");
events.Subscribe(WinEventCategory.Windows, filterJson, "sub", out message);

// Only the fields you pass are included; the rest are wildcards.
string byProcess = events.BuildFilterJson(process: "notepad");
string byClassAndTitle = events.BuildFilterJson(className: "#32770", titleContains: "Save As");
string byProcessList = events.BuildFilterJson(processesCsv: "notepad, wordpad, calc");

// Only a window of myapp without a button, such as a splash screen:
string noButton = events.BuildFilterJson(process: "myapp", hasButtonChildren: false);

// Single-field enum overload — useful when the field itself is chosen at runtime
// (a designer dropdown or config value); produces identical JSON to titleContains: "Save As":
string viaEnum = events.BuildFilterJson(WinEventFilterField.TitleContains, "Save As");
events.Subscribe(WinEventCategory.Windows, viaEnum, "sub2", out message);

// Enum overload paired with the optional hasButtonChildren dialog heuristic:
string dialogFilter = events.BuildFilterJson(WinEventFilterField.Process, "myapp", hasButtonChildren: true);
```

**Limits**

- Returns text directly and has **no message** parameter. Never throws, returning `"{}"` (match-all) if every parameter is omitted or left blank.
- When the values give no filter (a `processesCsv` with only commas, or an unknown `WinEventFilterField`), it returns JSON that every method refuses with a message. It never falls back to a filter that matches every window.
- `process` and `processesCsv` are case-insensitive and ignore a trailing `.exe` (`notepad` and `notepad.exe` are the same). `processesCsv` is the scalar alternative to `WinEventFilter.AnyOfProcesses(params string[])`, which is not Pega-friendly. A program of another Windows account has no `ProcessName` for a robot without administrator rights, so a filter on `process` or `processes` does not match it — see [Programs without a name](#programs-without-a-name).
- `hasButtonChildren` has three values: `null` (not set: matches windows with and without a button), `true` (only a window that has a button now), and `false` (only a window that has no button now). A window that is gone matches neither `true` nor `false`. The same is true for a window with more than 1,000 children (at all levels), unless one of its direct children is a button: the component does not look at more, because each look delays other events. A program adds the buttons of a dialog a moment after it makes the window, so use `true` with an event that comes later such as `WindowShown`; with `false`, a dialog can match its `WindowCreated` event because it has no button yet.
- `titleMatches`: avoid lookarounds, backreferences, atomic groups, and very large repeat counts; a title that needs more than 250 ms does not match and delays all events for 250 ms — see [Patterns that a title can make slow](#patterns-that-a-title-can-make-slow).
- `excludeSelf`: `WINEVENT_SKIPOWNPROCESS` is already set on the hook, so events from the robot's own process are not delivered. Use `excludeSelf` only when you need to exclude a *different* process that happens to be the engine host. The single-field `WinEventFilterField` overload does not cover `excludeSelf` or multiple non-Boolean fields — use the full 7-parameter overload for those.

## Supported JSON keys

Supported JSON keys, for anyone parsing or hand-authoring filter JSON directly (for example from another system):

| Key | Type | Meaning |
|---|---|---|
| `process` | string | Single process name (case-insensitive; trailing `.exe` ignored). |
| `processes` | array of strings | Match any of the listed process names (case-insensitive; trailing `.exe` ignored). |
| `class` | string | Window class name (case-insensitive), e.g. `"#32770"` for a dialog. |
| `titleContains` | string | Window title must contain this substring (case-insensitive). |
| `titleMatches` | string | Regex matched against the window title (`IgnoreCase`, 250 ms match timeout). |
| `hasButtonChildren` | boolean | Require (`true`) or exclude (`false`) a Button child window. |
| `excludeSelf` | boolean | Skip events whose process id equals the engine host process. |

The keys are case-sensitive. A `null` value means "not set". An unknown key, a value of the wrong type, and a `processes` list without names are refused with a message.

`hasButtonChildren` values:

| Value | The filter matches |
|---|---|
| not set (`null`) | windows with and without a button |
| `true` | only a window that has a button now |
| `false` | only a window that has no button now |

Use the `WinEventFilterField` enum overload (`Process`, `ProcessesCsv`, `ClassName`, `TitleContains`, `TitleMatches`) when the *field to filter on* is itself a variable in the automation (a designer-selected dropdown or a value read from config), optionally paired with `hasButtonChildren` (rarely useful by itself because most windows have a button somewhere, but common alongside one other field). Use the full 7-parameter `BuildFilterJson` overload when multiple non-Boolean fields are known at design time, or for `excludeSelf`. Both overloads produce identical JSON for the same field and value.

## Patterns that a title can make slow

Another program chooses its window titles, and it can choose one that keeps a pattern busy. The component uses the .NET engine without backtracking, which stays fast with each title. That engine does not know lookarounds (`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`), backreferences (`\1`), atomic groups (`(?>...)`), and very large repeat counts. A pattern with one of these uses the normal engine, with a limit of 250 ms for each title. Avoid them in a `titleMatches`, `titleRegex`, or `stateRegex`. When a title is too slow:

- That title does not match. All other subscriptions, waits, and windows go on.
- A subscription counts it: see [`GetMissedEvents`](Subscribe.md#getmissedevents).
- A wait that times out says it at the end of its message.
- [`IsWindow`, `IsDialog`, `IsMenu`](WaitMethods.md#iswindow-isdialog-ismenu) and [`WasWindowCreated`](WaitMethods.md#waswindowcreated) return `false` with a message when nothing else matched. They stop after 5 seconds.
- So a `false` with a `null` `message` means that there is no such window. For `WasWindowCreated` it also means that Windows did not drop events of that time, and that the watch is not behind: see [Notes & Caveats](../README.md#notes--caveats).
- Each slow title delays all events for 250 ms.

## Programs without a name

Windows does not tell a robot without administrator rights the name of a program that runs under another Windows account: another user, or an administrator whose password was typed to start the program. `ProcessName` is then empty, and a filter on `process` or `processes` does not match. (An elevated program of the robot's own account works as any other.) When the class and `titleContains` match, or are not set, the component says why. It does not look at `titleMatches` and `hasButtonChildren` for such a window, because these can be slow:

- A wait that times out says it at the end of its message.
- [`IsWindow`, `IsDialog`, `IsMenu`](WaitMethods.md#iswindow-isdialog-ismenu) and [`WasWindowCreated`](WaitMethods.md#waswindowcreated) return `false` with a message when nothing else matched.
- [`GetMissedEvents`](Subscribe.md#getmissedevents) returns `true` with a message for that subscription. [`GetNextEvent`](Subscribe.md#getnextevent) does not say it: an empty queue has no message, as before.

One hidden window of Windows itself, with the class `Dwm`, is on each desktop. It has no name either, and is reported only when the filter names that class.

The message contains `Windows denied access to its name`. Filter on the title or the class for these programs.

## Fluent construction (.NET callers)

.NET code with a compile-time-known filter can skip JSON entirely:

```csharp
var filter = WinEventFilter.Create().Process("saplogon").Class("#32770").TitleContains("Save As");
```

This is not available from Pega Robot Studio, which can only wire scalar inputs — use `BuildFilterJson` there instead.

A fluent `TitleMatches("[Bad")` fails closed — the filter matches nothing rather than throwing at construction time.
