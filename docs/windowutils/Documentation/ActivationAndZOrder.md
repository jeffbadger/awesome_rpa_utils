# Activation & Z-Order

[Find a method](../../../CrossReference.md#windowutils-activation--z-order) · [Exact signatures](../README.md#activation--z-order) · [All pages](README.md)

Bring a window to the front, keep it on top, and wait for a window to appear, to become active or to close.

**For every method on this page**

- The result is `true` or `false`. `ActivateWindow`, `SetAlwaysOnTop` and `WaitForWindow` also have a `message`. The other methods have **no message**.
- **A zero handle is never a success.** Zero is what a search returns when it found nothing.
- The methods that wait check again after each `pollIntervalMs`. A value below 1 counts as 1. The last pause is shorter, so that it ends with `timeoutMs`, but the last check can still take time.

**On this page:** [ActivateWindow](#activatewindow) · [SetAlwaysOnTop](#setalwaysontop) · [WaitForWindowSimple](#waitforwindowsimple) · [WaitForWindow](#waitforwindow) · [WaitForWindowToClose](#waitforwindowtoclose) · [WaitForWindowActive](#waitforwindowactive) · [Check which program the window belongs to](#check-which-program-the-window-belongs-to)

## ActivateWindow

Brings a window to the front and gives it the input focus.

**In:** hWnd

**Out:** only the result and `message`. `true` means that Windows accepted the request.

**Example.** The automation brings a window to the front before it types.

```csharp
if (!window.ActivateWindow(hWnd, out string message))
{
    Logger.Error($"Could not activate window: {message}");
}
else if (!window.WaitForWindowActive(hWnd, timeoutMs: 2000, pollIntervalMs: 50))
{
    Logger.Error("Another window is still in front.");
}
else
{
    // The window is in front: now type or click.
}
```

**Limits**

- **`true` does not prove that the window is in front.** Windows has rules that protect the active window, and with them the call can succeed although another window stays in front. This is on purpose, for security. Check with [`WaitForWindowActive`](#waitforwindowactive): without that check, the keys go to whatever window is active.
- The same rules can also make the call fail, when the robot runs in the background. Then the result is `false`, and `message` says so.
- A zero handle and the handle of a closed window give `false`.

## SetAlwaysOnTop

Keeps a window on top of all others, or ends that.

**In:** hWnd, alwaysOnTop: `true` to keep it on top, `false` to end that

**Out:** only the result and `message`. `true` means that Windows made the change.

**Example.** The automation keeps a window visible during a few steps.

```csharp
window.SetAlwaysOnTop(hWnd, alwaysOnTop: true, out _);
// ... later ...
window.SetAlwaysOnTop(hWnd, alwaysOnTop: false, out _);
```

**Limits**

- **The window stays on top of the windows of all programs**, also after the automation ended, until you change it back or the window closes.
- **The other program runs as administrator, and the robot does not:** when Windows denies the access (error 5), the result is `false`, and `message` has the reason of Windows and says that the other program possibly runs as administrator.
- **A program that does not answer:** the call waits at most about 5 seconds, and then returns `false`. When the message says that the change can still happen later, the window can change when its program answers again. Until then, another change of the same window is refused at once.

## WaitForWindowSimple

Waits until a window with the given text in its title appears. Upper and lower case do not matter. [`WaitForWindow`](#waitforwindow) also tells you why it returned `false`.

**In:** title, timeoutMs, pollIntervalMs

**Out:** hWnd, the handle, or zero with `false`. Returns `true` when the window was found, and `false` when the time is over or `title` is empty. **No message.**

**Example.** The automation starts a program and waits for its window.

```csharp
System.Diagnostics.Process.Start("notepad.exe");
if (window.WaitForWindowSimple("Notepad", timeoutMs: 5000, pollIntervalMs: 100, out IntPtr hWnd))
{
    window.ActivateWindow(hWnd, out _);
    bool active = window.WaitForWindowActive(hWnd, timeoutMs: 2000, pollIntervalMs: 50);
    // Type only if active is true.
}
```

**Limits**

- **`false` has two meanings:** the time is over, or `title` is empty and the method did not wait. Use [`WaitForWindow`](#waitforwindow) to tell them apart.
- **The first match wins, and any program can show a window with this title.** Nothing tells you that there is a second match. Before you type into the window, [check which program it belongs to](#check-which-program-the-window-belongs-to).
- It also finds hidden windows. Check the result with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible) when a hidden window can have the same title.
- A `pollIntervalMs` below 1 counts as 1. The last pause ends with `timeoutMs`, but the last check can still take time.
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## WaitForWindow

Waits until a window with the given text in its title appears, and tells you why when it returns `false`. Upper and lower case do not matter.

**In:** title, timeoutMs, pollIntervalMs

**Out:** hWnd, the handle, or zero with `false`

**Example.** The automation waits for a window, and handles both reasons for `false`.

```csharp
if (!window.WaitForWindow("Notepad", timeoutMs: 5000, pollIntervalMs: 100, out IntPtr hWnd, out string message))
{
    if (message != null)
        Logger.Error($"Bad WaitForWindow call: {message}");
    else
        Logger.Warn("Notepad window never appeared within 5s.");
}
```

**Limits**

- **`false` with an empty `message` means that the time is over.** `false` with text means that `title` is empty, and that the method did not wait.
- **The first match wins, and any program can show a window with this title.** Nothing tells you that there is a second match. Before you type into the window, [check which program it belongs to](#check-which-program-the-window-belongs-to).
- It also finds hidden windows. Check the result with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible) when a hidden window can have the same title.
- A `pollIntervalMs` below 1 counts as 1. The last pause ends with `timeoutMs`, but the last check can still take time.
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## WaitForWindowToClose

Waits until a window is closed. It also tells you that a handle that you still have is no longer valid.

**In:** hWnd, timeoutMs, pollIntervalMs

**Out:** returns `true` when the window is closed, also when it was closed already, and `false` when the time is over. **No message.**

**Example.** The automation closes a window and goes on when it is gone.

```csharp
if (window.CloseWindow(hWnd, out string message)
    && window.WaitForWindowToClose(hWnd, timeoutMs: 5000, pollIntervalMs: 100))
{
    // The window is gone.
}
```

**Limits**

- **Zero, `-1` and `0xFFFF` give `false` at once**, so a search that found nothing does not look like a window that closed.
- Windows uses the number of a closed window again for a new window. The method cannot see that an old handle now means another window.
- A `pollIntervalMs` below 1 counts as 1. The last pause ends with `timeoutMs`, but the last check can still take time.

## WaitForWindowActive

Waits until the given window is the active window.

**In:** hWnd, timeoutMs, pollIntervalMs

**Out:** returns `true` when the window is active, and `false` when the time is over. **No message.**

**Example.** The automation types only when the window is really in front.

```csharp
window.ActivateWindow(hWnd, out _);
if (!window.WaitForWindowActive(hWnd, timeoutMs: 2000, pollIntervalMs: 50))
{
    Logger.Error("Another window is still in front.");
    return;
}
```

**Limits**

- **A zero handle gives `false` at once.** Windows also says "zero" while no window is active, and that is not a window to type into.
- A `pollIntervalMs` below 1 counts as 1. The last pause ends with `timeoutMs`, but the last check can still take time.

## Check which program the window belongs to

A title does not prove which program shows the window: any program can use the
same title, and the search returns the first match. Compare the process ID
before you type a password or other data into the window:

```csharp
var process = System.Diagnostics.Process.Start("claims.exe");
if (window.WaitForWindow("Claims - Sign in", timeoutMs: 10000, pollIntervalMs: 100, out IntPtr hWnd, out _)
    && window.TryGetWindowProcessId(hWnd, out int processId, out _)
    && processId == process.Id)
{
    // This window belongs to the program that was started.
}
else
{
    Logger.Error("The sign-in window did not appear, or it belongs to another program.");
}
```

When another program shows the same title, this example stops with the error. To
find the right window among several, use `FindWindowsByProcessId`. Some programs
show their window from a second process: then the two IDs differ although nothing
is wrong, so compare with the process that really owns the window.
