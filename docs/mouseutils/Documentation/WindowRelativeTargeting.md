# Window-Relative Targeting

Targeting real cursor clicks and coordinates relative to a specific window,
instead of fixed absolute screen coordinates — and guarding against clicking
the wrong place when the layout has shifted.

Every method here except `GetWindowAtPoint` returns `bool` (success) with an
`out string message` explaining why on failure — none of them throw. The
examples below discard `message` via `out _` where the failure reason isn't
needed.

## Producer → consumer: `WindowUtils.FindWindowByTitle` into a `MouseUtils` handle input

None of the `IntPtr hWnd` inputs on this page are meant to be typed in by hand —
they're meant to come from a window lookup earlier in the same automation, most
often `WindowUtils.FindWindowByTitle`:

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

## `GetWindowBoundsAsRectangle(IntPtr hWnd)`

**Scenario:** A flow needs to know how much room a resizable application
window currently occupies before computing a click target inside it, since
the operator (or a prior automation step) may have resized or moved it.

```csharp
mouse.GetWindowBoundsAsRectangle(appWindowHandle, out System.Drawing.Rectangle bounds, out _);
Logger.Info($"Target window is at {bounds.Location}, size {bounds.Size}");
```

A `bool GetWindowBounds(IntPtr hWnd, out int left, out int top, out int width, out int height, out string message)`
scalar overload is also available for designers without a `Rectangle` proxy — used
in the producer → consumer example above.

## `ClientPointToScreen(IntPtr hWnd, int clientX, int clientY, out int screenX, out int screenY)`

**Scenario:** A UI Automation library reports a control's bounds in
client-relative coordinates, but `MouseUtils` needs absolute screen
coordinates to move the real cursor there.

```csharp
mouse.ClientPointToScreen(formHandle, clientX: 84, clientY: 212, out int screenX, out int screenY, out _);
mouse.ClickAt(screenX, screenY, MouseButton.Left, out _);
```

## `ScreenPointToClient(IntPtr hWnd, int screenX, int screenY, out int clientX, out int clientY)`

**Scenario:** After clicking at a known screen coordinate, the automation
wants to record that click's position relative to the window for an audit
log entry that stays meaningful even if the window later moves.

```csharp
mouse.ScreenPointToClient(formHandle, screenX: 640, screenY: 480, out int clientX, out int clientY, out _);
AuditLog.Record($"Clicked at client offset ({clientX},{clientY}) within the Order form.");
```

## `ClickAtClientPoint(IntPtr hWnd, int clientX, int clientY, MouseButton button)`

**Scenario:** The existing PostMessage-based `ClickWindowAtClientPoint` is
being ignored by a modern Electron-based application that reads raw input
instead of the classic Win32 message queue. Switching to a real cursor click
at the same client-relative coordinate makes the click register.

```csharp
mouse.ClickAtClientPoint(electronAppHandle, clientX: 300, clientY: 150, MouseButton.Left, out _);
```

It returns `false`, with a message, and sends no click when:

- the window is hidden or minimized, or is a control inside a minimized window (restore
  the window first)
- the point is on no monitor, for example because the window is partly off the screen

A point outside the client area is accepted when it is on a monitor. For example, a
small negative `clientY` clicks the title bar. The method does not check which window is
on top at that point; use `SafeClickAt` when that matters.

## `ClickAtRelativePosition(IntPtr hWnd, double xFraction, double yFraction, MouseButton button)`

**Scenario:** The same automation needs to run unmodified on both a
1920×1080 workstation and a 1366×768 laptop. Instead of hardcoding a pixel
coordinate for the "Next" button (which sits in different absolute positions
on each), the automation clicks at a fraction of the window's client area
that stays correct regardless of resolution.

```csharp
mouse.ClickAtRelativePosition(wizardWindowHandle, xFraction: 0.9, yFraction: 0.95, MouseButton.Left, out _); // bottom-right "Next" button
```

`0.0` is the first pixel of the client area and `1.0` is the last one, so every fraction
stays inside the window. The method refuses a hidden or minimized window and an
off-screen point in the same way as `ClickAtClientPoint`, and also a window with an
empty client area.

## `GetWindowAtPoint(int x, int y)`

**Scenario:** Before clicking a coordinate computed from a cached screen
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

## `SafeClickAt(int x, int y, MouseButton button, IntPtr expectedWindowHandle)`

**Scenario:** A high-stakes "Approve Payment" click must never land on the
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

**A very short gap remains.** Another window can still appear between the check in
step 3 and the batch in step 4. Windows has no call that checks and clicks in one step.
For a high-stakes action, also confirm the result in the application.

**`false` does not always mean "not clicked".** If the window changes in step 5, the
button down was already sent, and the `message` says so. The click possibly worked: a
button that closes its window on button *down* gives this result. Check the application
before you retry, because a retry can click twice.

`SafeClickAt` also refuses the click, with no button press, when:

- the point is on no monitor
- the cursor is not at the point after the move, for example because the operator moved
  the mouse, a cursor clip is active, or the monitors have different scales and the
  process is not DPI-aware
- a popup (a tooltip or a menu) opens over the point when the cursor hovers there

For every real click on this page, `true` means that Windows accepted the input, not that
the target received it. An application that runs as administrator can miss the click while
the method returns `true` - see [Clicks](Clicks.md).
