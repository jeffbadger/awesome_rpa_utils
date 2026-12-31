# Enumeration & Lookup

[Find a method](../../../CrossReference.md#windowutils-enumeration--lookup) · [Exact signatures](../README.md#enumeration--lookup) · [All pages](README.md)

Find a window by its title, class or process, or list all windows.

> [!WARNING]
> **A title does not prove which program a window belongs to.** Any program can show a window with the title that you expect, and a search returns the first match without telling you about a second one. Before you type a password or other data, [check which program the window belongs to](ActivationAndZOrder.md#check-which-program-the-window-belongs-to).

**For every method on this page**

- A search that finds nothing gives a zero handle (`IntPtr.Zero`) or an empty list. That is a normal result, not an error: check for it before you use the handle.
- `TryFindWindowByRegex` and `EnumerateWindowsJson` return `true` or `false` and have a `message`. The other methods have **no message**.
- Use a handle immediately, and do not keep it for later: see [Handle lifetime](#handle-lifetime-find-then-use-immediately).

**On this page:** [GetTopLevelWindows](#gettoplevelwindows) · [FindWindowByTitle](#findwindowbytitle) · [FindWindowByClass](#findwindowbyclass) · [FindWindowsByProcessId](#findwindowsbyprocessid) · [FindFirstWindowByProcessId](#findfirstwindowbyprocessid) · [GetForegroundWindow](#getforegroundwindow) · [TryFindWindowByRegex](#tryfindwindowbyregex) · [EnumerateWindowsJson](#enumeratewindowsjson) · [Handle lifetime: find, then use immediately](#handle-lifetime-find-then-use-immediately)

## GetTopLevelWindows

Gets the handles of all top-level windows that are open now.

**In:** nothing

**Out:** returns a list of handles, or an empty list. **No message.**

**Example.** The automation writes the title of every window to the console.

```csharp
foreach (var hWnd in window.GetTopLevelWindows())
{
    Console.WriteLine(window.GetWindowTitle(hWnd));
}
```

**Limits**

- **The list needs a Pega collection proxy and a loop**, which is more work on the design surface than one value. For one window, use `FindWindowByTitle`, `FindWindowByClass` or `FindFirstWindowByProcessId`. To see all windows without a proxy, use [`EnumerateWindowsJson`](#enumeratewindowsjson). Use the list only when the automation really needs every window.
- The list also has hidden windows, and windows that Windows does not show, such as some app windows. Filter with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible) when you want only visible ones.

## FindWindowByTitle

Finds the first top-level window with the given title.

**In:** title. `exactMatch` is optional: with `true` (the default) the whole title must be the same, also in upper and lower case. With `false` the title must contain the text, and upper and lower case do not matter.

**Out:** returns the handle, or zero when no window matches or `title` is empty. **No message.**

**Example.** The automation looks for a part of the title, and then for the exact title.

```csharp
IntPtr notepad = window.FindWindowByTitle("Notepad", exactMatch: false);
IntPtr exact = window.FindWindowByTitle("Untitled - Notepad");
```

**Limits**

- **The first match wins, and any program can show a window with this title.** Nothing tells you that there is a second match. Before you type into the window, [check which program it belongs to](ActivationAndZOrder.md#check-which-program-the-window-belongs-to).
- It also finds hidden windows. Check the result with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible) when a hidden window can have the same title.
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## FindWindowByClass

Finds the first top-level window of the given window class.

**In:** className. The whole class name must be the same, but upper and lower case do not matter. `FindWindowByTitle` with `exactMatch: true` is different: there they do matter.

**Out:** returns the handle, or zero when no window matches or `className` is empty. **No message.**

**Example.** The title of Notepad changes with the open file, but its class name does not.

```csharp
IntPtr notepad = window.FindWindowByClass("Notepad");
if (notepad == IntPtr.Zero)
{
    Logger.Info("Notepad is not open.");
}
```

**Limits**

- The first match wins, and nothing tells you that there is a second one. Several windows can have the same class, and a hidden one is found too.
- A class name that changes from run to run needs [`TryFindWindowByRegex`](#tryfindwindowbyregex).

## FindWindowsByProcessId

Finds all top-level windows of the process with the given ID. A process can have more than one.

**In:** processId

**Out:** returns a list of handles, or an empty list. **No message.**

**Example.** The automation asks every window of one program to close.

```csharp
foreach (var hWnd in window.FindWindowsByProcessId(process.Id))
{
    window.CloseWindow(hWnd, out _);
}
```

**Limits**

- **The list needs a Pega collection proxy and a loop**, which is more work on the design surface than one value. When the process has one window, use [`FindFirstWindowByProcessId`](#findfirstwindowbyprocessid). Use the list only when the automation really needs every window of the process.
- The list also has the hidden windows of the process.

## FindFirstWindowByProcessId

Finds the first top-level window of the process with the given ID. It needs no collection proxy and no loop.

**In:** processId

**Out:** returns the handle, or zero when the process has no window. **No message.**

**Example.** The automation starts a program and gets its window.

```csharp
var process = System.Diagnostics.Process.Start("claims.exe");
process.WaitForInputIdle(10000);                       // the window needs a moment
IntPtr hWnd = window.FindFirstWindowByProcessId(process.Id);
```

**Limits**

- When the process has more than one top-level window, you get the first one, and it can be a hidden one. Use [`FindWindowsByProcessId`](#findwindowsbyprocessid) when you need all of them.
- It does not wait: a program that just started possibly has no window yet, and then the result is zero.

## GetForegroundWindow

Gets the handle of the window that is active now.

**In:** nothing

**Out:** returns the handle, or zero when no window is active, for example while Windows changes from one window to another. **No message.**

**Example.** The automation remembers which window the user was working in.

```csharp
IntPtr active = window.GetForegroundWindow();
```

## TryFindWindowByRegex

Finds the first top-level window whose title or class name, or both, match a regular expression. Use it when the title or the class name changes from run to run.

**In:** titlePattern, classNamePattern. Leave one of them empty to not look at it. With both, a window must match both. `ignoreCase` is optional: with `true` (the default) upper and lower case do not matter.

**Out:** hWnd, the handle, or zero with `false`

**What the result and `message` tell you**

| Result | `message` | What it means |
|---|---|---|
| `true` | empty | The first window that matches was found |
| `true` | text | A window was found, but windows before it were skipped. One of them could be the one that you want |
| `false` | empty | Every window was compared, and none matches: the window is not there (yet) |
| `false` | text | The search could not run (no pattern, or an invalid one), or it did not compare every window |

**Example.** A claims viewer titles its window `Claim 4471 - Review`, and the number is
different every time, so an exact or substring match can't find it. A regular
expression can.

```csharp
if (window.TryFindWindowByRegex(@"^Claim \d+ - Review$", null, out IntPtr hWnd, out string message))
{
    // message is null, or says that windows were skipped before this one.
    window.ActivateWindow(hWnd, out _);
    bool active = window.WaitForWindowActive(hWnd, timeoutMs: 2000, pollIntervalMs: 50);
    // Type only if active is true.
}
else if (message != null)
{
    Logger.Error($"Could not search: {message}");   // no or an invalid pattern, or not every window was compared
}
else
{
    Logger.Info("The claim window isn't open yet.");  // searched fine, nothing matched
}
```

**Example.** WinForms makes class names such as `WindowsForms10.Window.8.app.0.141b42a_r14_ad1`.
The end is different on every run, so match the part that stays the same.

```csharp
window.TryFindWindowByRegex(
    titlePattern: "Payment Entry",
    classNamePattern: @"^WindowsForms10\.Window\.8\.app\.0\.",
    out IntPtr hWnd, out _);
```

**Limits**

- **`true` can come with text in `message`:** a window was found, but windows before it were skipped. **`false` with an empty `message` means not found**, and `false` with text means that the search could not run or did not compare every window.
- At least one of the two patterns is required.
- **A pattern matches anywhere in the text.** Add `^` and `$` to match the whole title or class name.
- The first match wins, from the topmost window down, and any program can show a window with this title. Before you type into the window, [check which program it belongs to](ActivationAndZOrder.md#check-which-program-the-window-belongs-to).
- It also finds hidden windows. If a hidden window could match before the one that you want, check the result with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible), or use [`EnumerateWindowsJson`](#enumeratewindowsjson).
- **A window whose title or class name takes longer than one second to match is skipped**, and the search goes on. The whole search stops after about 10 seconds, with `false` and a message.
- That happens with a badly written pattern (nested quantifiers like `(a+)+`), or when a program shows a very long title. A program can do that on purpose, and then a normal pattern is slow too. Start the pattern with `^` where you can: `^Invoice.*Notepad` is fast on a title on which `Invoice.*Notepad` takes more than a second.
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## EnumerateWindowsJson

Lists the top-level windows as one JSON text, the topmost first. It needs no collection proxy and no loop.

**In:** nothing is required. `visibleOnly` is optional: with `true` (the default) you get only visible windows, and with `false` also the hidden ones, typically hundreds. `processId` is optional: give it to get only the windows of one process. 0 (the default) means all processes.

**Out:** json, a JSON array with one object for each window. It is `[]` when no window fits.

**Example.** A step failed, and the automation logs what was on the screen.

```csharp
if (window.EnumerateWindowsJson(out string json, out string message))
{
    Logger.Info($"Windows at time of failure: {json}");
}
```

Each entry looks like this. `State` is `"Normal"`, `"Minimized"` or `"Maximized"`.

```json
{"Handle":197066,"Title":"Claim 4471 - Review","ClassName":"WindowsForms10.Window.8.app.0.141b42a_r14_ad1",
 "ProcessId":4321,"IsVisible":true,"IsEnabled":true,"State":"Normal",
 "Left":120,"Top":80,"Width":1024,"Height":768}
```

**Example.** Only the windows of a program that was just started.

```csharp
window.EnumerateWindowsJson(out string json, out _, visibleOnly: true, processId: process.Id);
```

`Handle` is a plain number that fits in 32 bits, so it converts back to an `IntPtr` for the other
methods. Pull single values out with `JsonUtils`, for example `TryGetIntValue` on a path like `$[0].Handle`.

**Limits**

- **A minimized window has a `Left` and `Top` of about -32000.** Check `State` before you use the coordinates.
- A `Title` longer than 500 characters is cut and ends with `...`. [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle) reads all of it.
- A title is text from another program. Line breaks in it are escaped in the JSON, but not in the result of `GetWindowTitle`.
- A window that closes while the list is made is left out.
- "Visible" is the mark that Windows keeps for a window. App windows on another virtual desktop count as visible too.
- A negative `processId` gives `false`.
- For a busy window of the automation's own process, `Title` can be an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## Handle lifetime: find, then use immediately

Every handle produced here is only valid until the window closes, and no
method holds one open. Wire a lookup/wait method's output directly into the
very next steps that consume it (geometry, state, activation, wait,
child-window methods) - the same way a Pega flow connects one step's output
port to the next step's input port - rather than storing a handle across a
long-running automation step or between separate runs. Windows uses the number of
a closed window again, so an old handle can mean a window of another program:

```csharp
IntPtr hWnd = window.FindWindowByTitle("Settings", exactMatch: false);
if (hWnd == IntPtr.Zero)
{
    Logger.Error("Settings window not found.");
    return;
}

// Use hWnd right away; don't cache it for a later step.
window.GetWindowBoundsAsRectangle(hWnd, out System.Drawing.Rectangle bounds, out _);
window.ActivateWindow(hWnd, out _);
bool active = window.WaitForWindowActive(hWnd, timeoutMs: 2000, pollIntervalMs: 50);
```
