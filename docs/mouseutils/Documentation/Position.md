# Position

Reading and moving the cursor around the screen.

Every method here returns `bool` (success) with an `out string message` explaining
why on failure — none of them throw. The examples below discard `message` via
`out _` where the failure reason isn't needed.

## `GetX()` / `GetY()`

**Scenario:** An automation needs to log where the cursor was right before an
unexpected dialog appeared, to help diagnose a selector failure later.

```csharp
mouse.GetX(out int x, out _);
mouse.GetY(out int y, out _);
Logger.Warn($"Selector timed out; cursor was at ({x}, {y}) when it failed.");
```

## `GetPositionAsPoint()`

**Scenario:** Before clicking a draggable splitter in a legacy Win32 app, the
automation captures the current position so it can restore it if the drag fails.

```csharp
mouse.GetPositionAsPoint(out System.Drawing.Point before, out _);
if (!mouse.DragAndDrop(before.X, before.Y, before.X + 200, before.Y, out string message))
{
    mouse.MoveTo(before.X, before.Y, out _);
    Logger.Warn($"Drag failed, restored cursor: {message}");
}
```

A `bool GetPosition(out int x, out int y, out string message)` scalar overload is
also available for designers without a `Point` proxy — it reads both coordinates
from the same native call, unlike calling `GetX` then `GetY` as two separate steps.

## `MoveTo(int x, int y)`

**Scenario:** A screen-scrape step needs the cursor parked over a specific grid
cell so a tooltip appears, which the automation then reads via UI Automation.

```csharp
mouse.MoveTo(842, 317, out _); // Column "Balance", row 4 of the account grid
Thread.Sleep(300);             // give the tooltip time to render
```

Windows moves an off-screen point to the nearest screen edge, and `MoveTo` still returns
`true`. (This is also true for `SmoothMoveTo`.) The click, drag and scroll methods that
take coordinates return `false` for such a point instead.

## `MoveBy(int deltaX, int deltaY)`

**Scenario:** After clicking a button, the automation nudges the cursor away
from the button so a hover-triggered tooltip doesn't obscure the next screenshot
used for QA evidence capture.

```csharp
mouse.LeftClickAt(500, 400, out _);
mouse.MoveBy(0, 80, out _); // move down and off the button
```

If the new position does not fit in an `int`, `MoveBy` returns `false` with a message and
does not move the cursor.

## `SmoothMoveTo(int x, int y)`

**Scenario:** A legacy Citrix-published app only registers clicks on controls
that have first received a genuine `WM_MOUSEMOVE` sequence (a jump-move is
ignored). Smoothly gliding the cursor over first makes the subsequent click land.

```csharp
mouse.SmoothMoveTo(960, 540, out _); // 25 steps / 5 ms default, ~125 ms glide
mouse.LeftClick(out _);
```

## `SmoothMoveTo(int x, int y, int steps, int delayMilliseconds)`

**Scenario:** The same Citrix app is being recorded for a training video, so the
automation slows the glide down to make the mouse path clearly visible to viewers.

```csharp
mouse.SmoothMoveTo(960, 540, steps: 60, delayMilliseconds: 15, out _); // ~900 ms glide
mouse.LeftClick(out _);
```

`steps` must be at least 1 (and at most 100,000 on its own - see below),
`delayMilliseconds` zero or positive, and their product (the total glide
duration) is capped at 60 seconds - values outside these bounds return
`false` with a message rather than silently clamping to 1 (the previous
behavior for `steps`) or blocking for an excessive duration. The 100,000
cap on `steps` alone exists because `delayMilliseconds: 0` makes that
product zero regardless of how large `steps` is, so the product check alone
can't catch an oversized step count - even at zero delay, issuing millions
of move events still takes real, unbounded time.

## `JiggleMouse(int pixels = 1)`

**Scenario:** An unattended overnight batch job runs for six hours against a
VM whose group policy locks the screen after 10 minutes of no input. A
Robot Studio loop calls `JiggleMouse` every few minutes between processing
steps to keep the session alive without ever moving the cursor anywhere
visible or interrupting the app under automation.

```csharp
// Inside the automation's periodic "keep-alive" step:
mouse.JiggleMouse(out _); // 1px nudge and back
```

## Checking why a move failed

```csharp
if (!mouse.MoveTo(842, 317, out string message))
{
    Logger.Warn($"Cursor move failed: {message}");
}
```

