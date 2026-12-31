# Position

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#position) · [All pages](README.md)

Read where the cursor is, and move it.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.

**On this page:** [GetX, GetY](#getx-gety) · [GetPositionAsPoint, GetPosition](#getpositionaspoint-getposition) · [MoveTo](#moveto) · [MoveBy](#moveby) · [SmoothMoveTo](#smoothmoveto) · [JiggleMouse](#jigglemouse)

## GetX, GetY

- `GetX`: Gets the current X coordinate of the cursor.<br>
  **In:** nothing<br>
  **Out:** x
- `GetY`: Gets the current Y coordinate of the cursor.<br>
  **In:** nothing<br>
  **Out:** y

**Example.** An automation needs to log where the cursor was right before an
unexpected dialog appeared, to help diagnose a selector failure later.

```csharp
mouse.GetX(out int x, out _);
mouse.GetY(out int y, out _);
Logger.Warn($"Selector timed out; cursor was at ({x}, {y}) when it failed.");
```

## GetPositionAsPoint, GetPosition

- `GetPositionAsPoint`: Gets the current cursor position as a `System.Drawing.Point`.<br>
  **In:** nothing<br>
  **Out:** position
- `GetPosition`: Gets the current cursor position as two numbers, for designers that cannot use a `Point`.
  It reads both numbers at the same moment. `GetX` and then `GetY` are two separate steps.<br>
  **In:** nothing<br>
  **Out:** x, y

**Example.** Before clicking a draggable splitter in a legacy Win32 app, the
automation captures the current position so it can restore it if the drag fails.

```csharp
mouse.GetPositionAsPoint(out System.Drawing.Point before, out _);
if (!mouse.DragAndDrop(before.X, before.Y, before.X + 200, before.Y, out string message))
{
    mouse.MoveTo(before.X, before.Y, out _);
    Logger.Warn($"Drag failed, restored cursor: {message}");
}
```

## MoveTo

Instantly moves the cursor to the given screen coordinates.

**In:** x, y

**Example.** A screen-scrape step needs the cursor parked over a specific grid
cell so a tooltip appears, which the automation then reads via UI Automation.

```csharp
mouse.MoveTo(842, 317, out _); // Column "Balance", row 4 of the account grid
Thread.Sleep(300);             // give the tooltip time to render
```

**Limits**

- **A point that is on no monitor still returns `true`.** Windows moves the cursor to the nearest screen edge. The click, drag and scroll methods that take coordinates return `false` for such a point.

## MoveBy

Moves the cursor by the given offsets relative to its current position.

**In:** deltaX, deltaY

**Example.** After clicking a button, the automation nudges the cursor away
from the button so a hover-triggered tooltip doesn't obscure the next screenshot
used for QA evidence capture.

```csharp
mouse.LeftClickAt(500, 400, out _);
mouse.MoveBy(0, 80, out _); // move down and off the button
```

**Limits**

- A new position that is on no monitor still returns `true`. Windows moves the cursor to the nearest screen edge.
- When the new position does not fit in an `int`, the result is `false` with a message, and the cursor does not move.

## SmoothMoveTo

Moves the cursor to the point in small steps (25 steps of 5 ms, unless you set them).

**In:** x, y [steps, delayMilliseconds]

**Example.** A legacy Citrix-published app only registers clicks on controls
that have first received a genuine `WM_MOUSEMOVE` sequence (a jump-move is
ignored). Smoothly gliding the cursor over first makes the subsequent click land.

```csharp
mouse.SmoothMoveTo(960, 540, out _); // 25 steps / 5 ms default, ~125 ms glide
mouse.LeftClick(out _);
```

**Example with the optional inputs.** The same Citrix app is being recorded for a training video, so the
automation slows the glide down to make the mouse path clearly visible to viewers.

```csharp
mouse.SmoothMoveTo(960, 540, steps: 60, delayMilliseconds: 15, out _); // ~900 ms glide
mouse.LeftClick(out _);
```

**Limits**

- `steps` must be 1 to 100,000. This is also true when `delayMilliseconds` is 0, because very many steps take a long time even without a delay.
- `delayMilliseconds` must be 0 or more. The whole move, `steps * delayMilliseconds`, can be at most 60 seconds.
- With other values the result is `false` with a message, and the cursor does not move.
- A point that is on no monitor still returns `true`. Windows moves the cursor to the nearest screen edge.

## JiggleMouse

Moves the cursor a little and back, so that the screensaver does not start.

**In:** [pixels = 1]

**Example.** An unattended overnight batch job runs for six hours against a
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
