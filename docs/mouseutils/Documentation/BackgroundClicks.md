# Background Clicks (PostMessage)

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#background-clicks-postmessage) · [All pages](README.md)

Send a click directly to a window. The real cursor does not move, the window does not get the focus,
and other windows can even cover it.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.

**On this page:** [ClickWindow](#clickwindow) · [ClickWindowAtPoint](#clickwindowatpoint) · [ClickWindowAtClientPoint](#clickwindowatclientpoint) · [DoubleClickWindowAtClientPoint](#doubleclickwindowatclientpoint)

## ClickWindow

Posts a click to the center of a window handle without moving the cursor or stealing focus.

**In:** hWnd, button

**Example.** A monitoring bot needs to click a "Refresh" button in a
background diagnostics window every five minutes, without ever
disturbing whatever the operator is actively working on in the foreground.

```csharp
IntPtr diagnosticsWindow = FindWindowByTitle("Diagnostics Console");
mouse.ClickWindow(diagnosticsWindow, MouseButton.Left, out _); // clicks its center point
```

**Limits**

- **Windows blocks the click on a program that runs as administrator** when your automation does not. Then the result is `false` with a message.
- Browsers, DirectX games and other programs that read raw input often ignore these clicks. Use [`ClickAtClientPoint`](WindowRelativeTargeting.md#clickatclientpoint) for them.
- Give the handle of the control itself, not of the top-level window.
- Restore a minimized window first. Its center is calculated from the place that Windows gives a minimized window, so the click goes to a wrong point.

## ClickWindowAtPoint

Posts a click to a window at the given screen coordinates (converted to client coords).

**In:** hWnd, screenX, screenY, button

**Example.** The automation already knows a button's location in screen
coordinates (from a prior `GetWindowRect`-based selector), but the target
window is currently obscured behind other windows, so a real cursor click
isn't reliable.

```csharp
mouse.ClickWindowAtPoint(hWnd, screenX: 1200, screenY: 640, MouseButton.Left, out _);
```

**Limits**

- **Windows blocks the click on a program that runs as administrator** when your automation does not. Then the result is `false` with a message.
- Browsers, DirectX games and other programs that read raw input often ignore these clicks. Use [`ClickAtClientPoint`](WindowRelativeTargeting.md#clickatclientpoint) for them.
- Give the handle of the control itself, not of the top-level window.

## ClickWindowAtClientPoint

Posts a click to a window at client-area coordinates (Spy++ style). Supports all buttons.

**In:** hWnd, clientX, clientY, button

**Example.** A Spy++-style selector tool has already reported the target
button's client-area (window-relative) coordinates, which is the most stable
way to target a control that a background service manages, since it works
regardless of where the window currently sits on screen.

```csharp
mouse.ClickWindowAtClientPoint(hWnd, clientX: 84, clientY: 212, MouseButton.Left, out _);
```

**Limits**

- **Windows blocks the click on a program that runs as administrator** when your automation does not. Then the result is `false` with a message.
- Browsers, DirectX games and other programs that read raw input often ignore these clicks. Use [`ClickAtClientPoint`](WindowRelativeTargeting.md#clickatclientpoint) for them.
- Give the handle of the control itself, not of the top-level window.

## DoubleClickWindowAtClientPoint

Posts a double-click sequence (DOWN/UP/DBLCLK/UP) to a window at client coordinates.

**In:** hWnd, clientX, clientY

**Example.** Opening a file entry inside a background file-manager window
(one the automation is not allowed to bring to the foreground because doing so
would interrupt the operator's current task) by posting a full double-click
message sequence to it directly.

```csharp
mouse.DoubleClickWindowAtClientPoint(fileManagerHandle, clientX: 120, clientY: 340, out _);
```

**Limits**

- **Windows blocks the click on a program that runs as administrator** when your automation does not. Then the result is `false` with a message.
- Browsers, DirectX games and other programs that read raw input often ignore these clicks. For them, double-click with the real cursor: [`DoubleClickAt`](Clicks.md#doubleclickat).
- Give the handle of the control itself, not of the top-level window.

## Checking why a background click failed

```csharp
if (!mouse.ClickWindow(diagnosticsWindow, MouseButton.Left, out string message))
{
    Logger.Warn($"Background click failed: {message}");
}
```
