# Window-Relative Targeting

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#window-relative-targeting) · [All pages](README.md)

Click with the real cursor at a point inside a window, not at a fixed point of the screen. And make
sure that the click does not land in the wrong window when the layout has changed.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`. Only `GetWindowAtPoint` is different: it has **no message**.
- **For a click, `true` means that Windows accepted the input, not that the program got it.** A program that runs as administrator can miss the click while the result is `true`. See [Clicks](Clicks.md).
- A click at a point that is on no monitor returns `false`: no click is sent and the cursor does not move.

**On this page:** [Where a window handle comes from](#where-a-window-handle-comes-from) · [GetWindowBoundsAsRectangle, GetWindowBounds](#getwindowboundsasrectangle-getwindowbounds) · [ClientPointToScreen](#clientpointtoscreen) · [ScreenPointToClient](#screenpointtoclient) · [ClickAtClientPoint](#clickatclientpoint) · [ClickAtRelativePosition](#clickatrelativeposition) · [GetWindowAtPoint](#getwindowatpoint) · [SafeClickAt](#safeclickat)

## Where a window handle comes from

Do not type the `hWnd` inputs on this page by hand. Get them from a step before in the same
automation, most often `WindowUtils.FindWindowByTitle`:

```csharp
IntPtr hWnd = windowUtils.FindWindowByTitle("Order Entry", exactMatch: true);
if (hWnd == IntPtr.Zero)
{
    Logger.Error("Order Entry window not found.");
    return;
}

mouse.GetWindowBounds(hWnd, out int left, out int top, out int width, out int height, out _);
mouse.ClickAtClientPoint(hWnd, clientX: width / 2, clientY: height - 20, MouseButton.Left, out _);
```

## GetWindowBoundsAsRectangle, GetWindowBounds

- `GetWindowBoundsAsRectangle`: Gets the screen-space bounding rectangle of a window.<br>
  **In:** hWnd<br>
  **Out:** bounds
- `GetWindowBounds`: Gets the position and size of a window on the screen, as four numbers, for designers that cannot
  use a `Rectangle`. The example above uses it.<br>
  **In:** hWnd<br>
  **Out:** left, top, width, height

**Example.** A flow needs to know how much room a resizable application
window currently occupies before computing a click target inside it, since
the operator (or a prior automation step) may have resized or moved it.

```csharp
mouse.GetWindowBoundsAsRectangle(appWindowHandle, out System.Drawing.Rectangle bounds, out _);
Logger.Info($"Target window is at {bounds.Location}, size {bounds.Size}");
```

## ClientPointToScreen

Converts a point in a window's client area to screen coordinates.

**In:** hWnd, clientX, clientY<br>
**Out:** screenX, screenY

**Example.** A UI Automation library reports a control's bounds in
client-relative coordinates, but `MouseUtils` needs absolute screen
coordinates to move the real cursor there.

```csharp
mouse.ClientPointToScreen(formHandle, clientX: 84, clientY: 212, out int screenX, out int screenY, out _);
mouse.ClickAt(screenX, screenY, MouseButton.Left, out _);
```

## ScreenPointToClient

Converts a screen coordinate to a point relative to a window's client area.

**In:** hWnd, screenX, screenY<br>
**Out:** clientX, clientY

**Example.** After clicking at a known screen coordinate, the automation
wants to record that click's position relative to the window for an audit
log entry that stays meaningful even if the window later moves.

```csharp
mouse.ScreenPointToClient(formHandle, screenX: 640, screenY: 480, out int clientX, out int clientY, out _);
AuditLog.Record($"Clicked at client offset ({clientX},{clientY}) within the Order form.");
```

## ClickAtClientPoint

Moves the real cursor to a point inside the window and clicks there. Works where background clicks
are ignored (WPF, Electron, Chromium).

**In:** hWnd, clientX, clientY, button

**Example.** The existing PostMessage-based `ClickWindowAtClientPoint` is
being ignored by a modern Electron-based application that reads raw input
instead of the classic Win32 message queue. Switching to a real cursor click
at the same client-relative coordinate makes the click register.

```csharp
mouse.ClickAtClientPoint(electronAppHandle, clientX: 300, clientY: 150, MouseButton.Left, out _);
```

**Limits**

- **It does not check which window is on top at the point.** Use [`SafeClickAt`](#safeclickat) when that matters.
- When the window is hidden or minimized, or is a control inside a minimized window, the result is `false` with a message and no click is sent. Restore the window first.
- When the point is on no monitor, for example because the window is partly off the screen, the result is also `false` and no click is sent.
- A point outside the client area is accepted when it is on a monitor. For example, a small negative `clientY` clicks the title bar.

## ClickAtRelativePosition

Clicks at a fraction of the window, such as 0.5 and 0.9, so that it still fits when the window has another size.

**In:** hWnd, xFraction, yFraction, button

**Example.** The same automation needs to run unmodified on both a
1920×1080 workstation and a 1366×768 laptop. Instead of hardcoding a pixel
coordinate for the "Next" button (which sits in different absolute positions
on each), the automation clicks at a fraction of the window's client area
that stays correct regardless of resolution.

```csharp
mouse.ClickAtRelativePosition(wizardWindowHandle, xFraction: 0.9, yFraction: 0.95, MouseButton.Left, out _); // bottom-right "Next" button
```

**Limits**

- `xFraction` and `yFraction` must be 0.0 to 1.0. `NaN` and infinity are refused too. `0.0` is the first pixel of the client area and `1.0` is the last one, so every fraction stays inside the window.
- When the window is hidden or minimized, is a control inside a minimized window, or has an empty client area, the result is `false` with a message and no click is sent.
- When the point is on no monitor, the result is also `false` and no click is sent.

## GetWindowAtPoint

Gets the handle of the window at the given screen point (`WindowFromPoint`).

**In:** x, y<br>
**Out:** returns the window handle, **no message**

**Example.** Before clicking a coordinate computed from a cached screen
layout, the automation double-checks which window is actually there now, to
catch the case where a dialog popped up and shifted everything underneath it.

```csharp
IntPtr actual = mouse.GetWindowAtPoint(640, 480);
if (actual != expectedFormHandle)
{
    Logger.Warn("Layout has changed since the click target was computed; re-scanning the screen.");
    return;
}
mouse.ClickAt(640, 480, MouseButton.Left, out _);
```

## SafeClickAt

Clicks only if the expected window is under the point.

**In:** x, y, button, expectedWindowHandle

**Example.** A high-stakes "Approve Payment" click must never land on the
wrong window if an unexpected dialog (like a Windows Update prompt) has
stolen focus and shifted the screen layout in the moment between computing
the click target and executing it. `SafeClickAt` refuses the click instead of
blindly clicking whatever is now under the cursor.

```csharp
if (!mouse.SafeClickAt(x: 900, y: 640, MouseButton.Left, expectedWindowHandle: approvalFormHandle, out string message))
{
    Logger.Error($"Approve Payment was refused or not confirmed: {message}");
}
```

What it does, in order:

1. It checks the window under the point. If it is wrong, the cursor does not move.
2. It moves the cursor and waits 30 ms.
3. It makes sure that the cursor is at the point, and checks the window again.
4. It sends the move and the button down as one atomic batch, so a mouse move by the
   operator cannot get between them.
5. After 20 ms it checks the window again, and always releases the button.

**Limits**

- **`false` does not always mean "not clicked".** If the window changes while the button is down, the button is released and the result is `false`. `message` says that the button down was already sent. The click possibly worked: a button that closes its window on button *down* gives this result. Check the program before you try again, because a retry can click twice.
- **A gap remains** between the last check and the click. It is usually much less than 1 ms, but it is longer on a busy machine: 12 to 34 ms was measured on a small virtual machine under load. A window that appears in that gap can get the button down. Then the result is `false`, and `message` says that the button down was already sent. Windows has no call that checks and clicks in one step.
- For an important action, also check the result in the program.
- `expectedWindowHandle` is the top-level window that you expect at the point. It does not have to be the exact control: a control inside that window is accepted too.
- Zero is refused as `expectedWindowHandle`. An empty desktop also gives zero, so a click on nothing would be allowed.
- It refuses the click, and presses no button, when the cursor is not at the point after the move. Reasons are: the operator moved the mouse, the cursor is confined to an area, or the monitors have different scales and the process is not DPI-aware.
- It also refuses the click when a popup, such as a tooltip or a menu, opens over the point while the cursor is there.
- It also refuses the click when the point is on no monitor.
