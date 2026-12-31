# State & Geometry

[Find a method](../../../CrossReference.md#windowutils-state--geometry) · [Exact signatures](../README.md#state--geometry) · [All pages](README.md)

Read and change the position, size and state of a window, read what it is, and close it.

**For every method on this page**

- A method with a `message` returns `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _` where the reason is not needed.
- A method with **no message** gives a "nothing" result for a handle that is not valid: `false`, an empty text or 0. Where there is a `Try...` method, it tells you the difference.
- **Moving, resizing and changing the state wait for the program of the window, for at most about 5 seconds** (`TrySetWindowState`: or `timeoutMs`, when that is longer). After that the method returns `false` with a message (`SetWindowState` has no result). When the message says that the change can still happen later, the window can move or change as soon as its program answers again. Until then, another change of the same window is refused at once.

**On this page:** [GetWindowBoundsAsRectangle, GetWindowBounds](#getwindowboundsasrectangle-getwindowbounds) · [SetWindowBounds, MoveWindow, ResizeWindow](#setwindowbounds-movewindow-resizewindow) · [GetWindowTitle, TryGetWindowTitle](#getwindowtitle-trygetwindowtitle) · [GetWindowClassName, TryGetWindowClassName](#getwindowclassname-trygetwindowclassname) · [GetWindowProcessId, TryGetWindowProcessId](#getwindowprocessid-trygetwindowprocessid) · [IsWindowVisible](#iswindowvisible) · [IsWindowResponding](#iswindowresponding) · [IsWindowEnabled, TryGetWindowEnabled](#iswindowenabled-trygetwindowenabled) · [TryGetWindowState, IsWindowMinimized, IsWindowMaximized](#trygetwindowstate-iswindowminimized-iswindowmaximized) · [SetWindowState](#setwindowstate) · [TrySetWindowState](#trysetwindowstate) · [CloseWindow](#closewindow)

## GetWindowBoundsAsRectangle, GetWindowBounds

- `GetWindowBoundsAsRectangle`: Gets the position and size of a window on the screen as a `System.Drawing.Rectangle`.
- `GetWindowBounds`: Gets the same as four numbers, for designers without a `Rectangle` proxy.

**In:** hWnd

**Out:** `GetWindowBoundsAsRectangle` gives bounds. `GetWindowBounds` gives left, top, width, height. With `false` they are all 0.

**Example.** The automation reads where a window is.

```csharp
window.GetWindowBoundsAsRectangle(hWnd, out System.Drawing.Rectangle bounds, out _);
window.GetWindowBounds(hWnd, out int left, out int top, out int width, out int height, out _);
```

**Limits**

- **A minimized window has a position of about -32000.** Check with [`TryGetWindowState`](#trygetwindowstate-iswindowminimized-iswindowmaximized) that the window is not minimized before you use the coordinates.

## SetWindowBounds, MoveWindow, ResizeWindow

- `SetWindowBounds`: Moves and resizes a window in one call.
- `MoveWindow`: Moves a window. Its size stays the same.
- `ResizeWindow`: Changes the size of a window. Its position stays the same.

**In:** hWnd, and then for `SetWindowBounds` left, top, width, height; for `MoveWindow` left, top; for `ResizeWindow` width, height. All in screen pixels.

**Out:** only the result and `message`. `true` means that Windows made the change.

**Example.** The automation puts a window in a known place, moves it, and changes its size.

```csharp
window.SetWindowBounds(hWnd, left: 0, top: 0, width: 1024, height: 768, out _);
window.MoveWindow(hWnd, left: 100, top: 100, out _);
window.ResizeWindow(hWnd, width: 800, height: 600, out _);
```

**Limits**

- **Restore a minimized window first.** For a minimized window the result is `false`, and the window does not change. Call [`TrySetWindowState`](#trysetwindowstate) with `ShowWindowCommand.Restore` before.
- **The other program runs as administrator, and the robot does not:** Windows denies the access (error 5). The result is `false`, and `message` has the reason of Windows and says that the other program possibly runs as administrator. The robot cannot restore such a window before a move either. Stop if it stays minimized: to repeat the restore and the move does not help.
- **A program that does not answer:** the call waits at most about 5 seconds, and then returns `false`. When the message says that the change can still happen later, the window can move or change its size when its program answers again. Until then, another change of the same window is refused at once.
- `SetWindowBounds`, `ResizeWindow`: a negative `width` or `height` gives `false`.

## GetWindowTitle, TryGetWindowTitle

- `GetWindowTitle`: Gets the title of a window.
- `TryGetWindowTitle`: The same, and it also tells you when the handle is not valid.

**In:** hWnd

**Out:** `GetWindowTitle` returns the title, or an empty text when the window has no title or the handle is not valid. **No message.** `TryGetWindowTitle` gives title, which can be empty with `true`.

**Example.** The automation reads a title. When an empty title and a closed window must not look the same, it uses `TryGetWindowTitle`.

```csharp
string quickTitle = window.GetWindowTitle(hWnd);

if (!window.TryGetWindowTitle(hWnd, out string title, out string message))
{
    Logger.Error($"Handle is no longer valid: {message}");
}
```

**Limits**

- `GetWindowTitle`: a handle that is not valid gives the same empty text as a window without a title. Use `TryGetWindowTitle` to tell them apart.
- **A title is text from another program.** It can have up to 65,535 characters, and line breaks. You get it unchanged, so a title in a log can look like several log lines. [`EnumerateWindowsJson`](EnumerationAndLookup.md#enumeratewindowsjson) escapes line breaks.
- **A title does not prove which program shows the window:** see [Check which program the window belongs to](ActivationAndZOrder.md#check-which-program-the-window-belongs-to).
- **A window of the automation's own process:** if its thread is another one and does not answer within about a second, you get the title that Windows stores. Text that the window makes itself can then be missing. A thread that answers and then stops can still delay the call.

## GetWindowClassName, TryGetWindowClassName

- `GetWindowClassName`: Gets the class name of a window. Windows uses it for the kind of a window, such as `Notepad` or `Button`.
- `TryGetWindowClassName`: The same, and it also tells you when the handle is not valid.

**In:** hWnd

**Out:** `GetWindowClassName` returns the class name, or an empty text when the handle is not valid. **No message.** `TryGetWindowClassName` gives className.

**Example.** The automation logs the class name, to use it later with `FindWindowByClass`.

```csharp
string quickName = window.GetWindowClassName(hWnd);

if (window.TryGetWindowClassName(hWnd, out string className, out string message))
{
    Logger.Info($"The class is {className}.");
}
else
{
    Logger.Error($"Handle is no longer valid: {message}");
}
```

## GetWindowProcessId, TryGetWindowProcessId

- `GetWindowProcessId`: Gets the ID of the process that a window belongs to.
- `TryGetWindowProcessId`: The same, and it also tells you when the handle is not valid.

**In:** hWnd

**Out:** `GetWindowProcessId` returns the process ID, or 0 when the handle is not valid. **No message.** `TryGetWindowProcessId` gives processId.

**Example.** The automation reads which process shows the window. To compare it with the program that you expect, see [Check which program the window belongs to](ActivationAndZOrder.md#check-which-program-the-window-belongs-to).

```csharp
int pid = window.GetWindowProcessId(hWnd);

if (!window.TryGetWindowProcessId(hWnd, out int processId, out string message))
{
    Logger.Error($"Handle is no longer valid: {message}");
}
```

## IsWindowVisible

Tells if a window is visible.

**In:** hWnd

**Out:** returns `true` when the window is visible, and `false` when it is hidden or the handle is not valid. **No message.**

**Example.** A search also finds hidden windows, so the automation checks the result.

```csharp
IntPtr hWnd = window.FindWindowByTitle("Payment Entry");
if (!window.IsWindowVisible(hWnd))
{
    Logger.Warn("The window was not found, or it is hidden.");
}
```

**Limits**

- "Visible" is the mark that Windows keeps for a window, not a promise that you can see it. App windows on another virtual desktop count as visible, and a minimized window can be visible too. For minimized, use [`TryGetWindowState`](#trygetwindowstate-iswindowminimized-iswindowmaximized).

## IsWindowResponding

Tells if the program of a window answers.

**In:** hWnd

**Out:** returns `true` when the window exists and answers, and `false` when it does not answer, when it is closed, or when the handle is zero. **No message.**

**Example.** The automation checks a window before it works with it.

```csharp
if (!window.IsWindowResponding(hWnd))
{
    // The window may have closed. Check before treating the program as hung.
    if (!window.TryGetWindowState(hWnd, out _, out string message))
        Logger.Warn(message);
}
```

**Limits**

- **`false` does not prove that the program hangs.** A closed window and a zero handle give `false` too. Check with [`TryGetWindowState`](#trygetwindowstate-iswindowminimized-iswindowmaximized), which returns `false` when the window does not exist.

## IsWindowEnabled, TryGetWindowEnabled

- `IsWindowEnabled`: Tells if a window accepts mouse and keyboard input. This is how you notice a modal dialog that blocks a window.
- `TryGetWindowEnabled`: The same, and it also tells you when the handle is not valid.

When an application opens a modal dialog, Windows disables the window that owns it. Clicks and keystrokes for a
disabled window are silently ignored until the dialog is closed, which looks like the automation "did nothing".

**In:** hWnd

**Out:** `IsWindowEnabled` returns `true` when the window accepts input, and `false` when it does not or the handle is not valid. **No message.** `TryGetWindowEnabled` gives enabled.

**Example.** The automation checks the main window before the next step.

```csharp
if (!window.IsWindowEnabled(mainWindow))
{
    // Something is blocking the main window - find and dismiss it first
    // (for example WaitForWindow for a known dialog title, then a dialog utility).
    Logger.Warn("Main window is not accepting input - a modal dialog is probably open.");
}
```

**Example.** The same, when a closed window must not look like a disabled one.

```csharp
if (!window.TryGetWindowEnabled(mainWindow, out bool enabled, out string message))
{
    Logger.Error($"Handle is no longer valid: {message}");
}
else if (!enabled)
{
    Logger.Warn("Main window is disabled.");
}
```

**Limits**

- **"Not enabled" means "does not accept input", and does not prove that a dialog is open.** An application can also disable a window for its own reasons, such as a busy state or a step in a wizard.
- It cannot say *which* dialog is open. Find it with [`WaitForWindow`](ActivationAndZOrder.md#waitforwindow) or [`FindWindowByTitle`](EnumerationAndLookup.md#findwindowbytitle), or with a dialog utility.
- `IsWindowEnabled`: a handle that is not valid gives `false` too. Use `TryGetWindowEnabled` when an old handle must not look like a disabled window.

## TryGetWindowState, IsWindowMinimized, IsWindowMaximized

- `TryGetWindowState`: Gets if a window is `Normal`, `Minimized` or `Maximized`. It also tells you when the handle is not valid.
- `IsWindowMinimized`: Tells if a window is minimized, for a quick choice in a Decision step.
- `IsWindowMaximized`: Tells if a window is maximized and not minimized, for a quick choice in a Decision step.

**In:** hWnd

**Out:** `TryGetWindowState` gives state. `IsWindowMinimized` and `IsWindowMaximized` return `true` or `false`, and `false` also when the handle is not valid. **No message** for these two.

**Example.** The automation restores a minimized window before it reads coordinates.

```csharp
if (!window.TryGetWindowState(hWnd, out var state, out var message)) return;
if (state == WindowDisplayState.Minimized)
{
    if (!window.TrySetWindowState(hWnd, ShowWindowCommand.Restore, 2000, out message)) return;
}
```

**Example.** The same question as a plain `true` or `false`.

```csharp
if (window.IsWindowMinimized(hWnd))
{
    Logger.Info("The window is minimized.");
}
else if (window.IsWindowMaximized(hWnd))
{
    Logger.Info("The window fills the screen.");
}
```

**Limits**

- **A window that was minimized from a maximized state is `Minimized` only**, never both.
- **The state does not say if the window is visible.** A hidden window still has its normal, minimized or maximized state. Use [`IsWindowVisible`](#iswindowvisible) for that.
- A minimized window has a position of about -32000 in [`GetWindowBounds`](#getwindowboundsasrectangle-getwindowbounds) and in [`EnumerateWindowsJson`](EnumerationAndLookup.md#enumeratewindowsjson). Check the state before you use coordinates.
- `IsWindowMinimized`, `IsWindowMaximized`: `false` can also mean that the handle is not valid. Use `TryGetWindowState` to tell that apart.

## SetWindowState

Shows, hides, minimizes, maximizes or restores a window, without a result. [`TrySetWindowState`](#trysetwindowstate) also tells you if it worked.

**In:** hWnd, command: `Hide`, `Normal`, `Maximized`, `Minimized` or `Restore`

**Out:** returns nothing. **No message.**

**Example.** The automation minimizes a window that is in the way. It does not matter if that fails.

```csharp
window.SetWindowState(hWnd, ShowWindowCommand.Minimized);
```

**Limits**

- **There is no result.** Windows reports only if the window was visible *before* the call, and not if the call worked. Use [`TrySetWindowState`](#trysetwindowstate) when the next step needs the new state. To check it yourself, use [`TryGetWindowState`](#trygetwindowstate-iswindowminimized-iswindowmaximized) and [`IsWindowVisible`](#iswindowvisible) with the table at `TrySetWindowState`.
- **The other program runs as administrator, and the robot does not:** the window stays unchanged, and the robot gets no error.
- **A program that does not answer:** the call waits at most about 5 seconds. The change can still happen later, when the program answers again. Until then, another change of the same window is refused at once.
- A handle that is not valid does nothing.

## TrySetWindowState

Shows, hides, minimizes, maximizes or restores a window, and waits until the window has that state, for at most `timeoutMs`.

**In:** hWnd, command: `Hide`, `Normal`, `Maximized`, `Minimized` or `Restore`, and timeoutMs, in milliseconds

**Out:** only the result and `message`. `true` means that the window is in the state, also when it already was.

**Example.** The next step needs a maximized window.

```csharp
if (!window.TrySetWindowState(hWnd, ShowWindowCommand.Maximized, 2000, out string message))
{
    Logger.Warn(message);
}
```

**When the result is `true`**

| Command | `true` when the window is |
|---|---|
| `Minimized` | Minimized. It can be hidden: some programs minimize to the tray |
| `Maximized` | Visible and `Maximized` |
| `Normal` | Visible and `Normal` |
| `Hide` | Not visible, and still open |
| `Restore` of a minimized window | Visible and not `Minimized`. It can be `Maximized` again |
| `Restore` of another window | Visible and `Normal` |

**When the result is `false`**, `message` has the reason:

- **The time is over.** The message has the wanted state and the state now, such as "The window did
  not become Minimized within 2000 ms. It is Normal and visible."
- **Windows refused it.** The same text, then the reason of Windows and "The other program possibly
  runs as administrator, and this one does not."
- **The program does not answer.** "... was not started" means that this call did nothing, so its change will
  not happen later. "The change can still happen later" means that it can.
- **The window is closed**, or the command is not in the list.

**Limits**

- **`true` means that the window is in the state, not that this call changed it.** It is also `true` when the window already was in that state. The state can change again directly after that.
- **The other program runs as administrator, and the robot does not:** the result is `false` with the reason, but only after all of `timeoutMs`.
- **A program that does not answer can take about 5 seconds, also with a shorter `timeoutMs`.** When the message says that the change can still happen later, the window can change when its program answers again. Until then, another change of the same window is refused at once.
- A child window in a hidden parent is never visible, so `Normal`, `Maximized` and `Restore` give `false` there.
- With a `timeoutMs` of 0 the state is checked once. When the window belongs to the thread that calls the method, the state is also checked only once.

## CloseWindow

Asks a window to close.

**In:** hWnd

**Out:** only the result and `message`. `true` means that the request was sent.

**Example.** The automation asks the window to close. To wait until it is gone, see [`WaitForWindowToClose`](ActivationAndZOrder.md#waitforwindowtoclose).

```csharp
if (!window.CloseWindow(hWnd, out string message))
{
    Logger.Warn($"Could not close window: {message}");
}
```

**Limits**

- **`true` means that the request was sent, not that the window closed.** Wait for that with [`WaitForWindowToClose`](ActivationAndZOrder.md#waitforwindowtoclose).
- **An application with unsaved changes can show a "Save changes?" question and stay open.** Handle that dialog in the automation if it can appear.
- A zero handle (a search that found nothing) and the handle of a closed window give `false`. It also refuses `0xFFFF` and `-1`, which Windows takes as "every window on the desktop".
- **The other program runs as administrator, and the robot does not:** when Windows denies the access (error 5), the result is `false`, and `message` has the reason of Windows and says that the other program possibly runs as administrator.
