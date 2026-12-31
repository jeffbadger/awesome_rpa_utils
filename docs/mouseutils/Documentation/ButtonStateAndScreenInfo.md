# Button State & Screen Info

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#button-state--screen-info) · [All pages](README.md)

Ask if a mouse button is down, read or set the double-click time, and get the size of the screen.

**For every method on this page**

- There is **no message**: you get the value directly. Only `SetDoubleClickTimeMs` is different. Its result is `true` or `false`, and `message` says why it is `false`.

**On this page:** [IsLeftButtonDown, IsRightButtonDown, IsMiddleButtonDown](#isleftbuttondown-isrightbuttondown-ismiddlebuttondown) · [GetDoubleClickTimeMs](#getdoubleclicktimems) · [SetDoubleClickTimeMs](#setdoubleclicktimems) · [GetScreenWidth, GetScreenHeight](#getscreenwidth-getscreenheight) · [GetVirtualScreenBounds](#getvirtualscreenbounds) · [IsPointOnScreen](#ispointonscreen) · [ClampToScreenX, ClampToScreenY](#clamptoscreenx-clamptoscreeny)

## IsLeftButtonDown, IsRightButtonDown, IsMiddleButtonDown

- `IsLeftButtonDown`: Returns `true` while the left mouse button is held down.
- `IsRightButtonDown`: Returns `true` while the right mouse button is held down.
- `IsMiddleButtonDown`: Returns `true` while the middle mouse button is held down.

**In:** nothing<br>
**Out:** returns `true` when down, **no message**

**Example.** An attended-automation script waits for the operator to finish a
manual drag (left button held down) before it resumes its own mouse actions,
to avoid fighting with the human for control of the cursor.

```csharp
while (mouse.IsLeftButtonDown())
{
    Thread.Sleep(50); // wait for the operator to release the button
}
mouse.LeftClickAt(400, 300, out _);
```

## GetDoubleClickTimeMs

Gets the system double-click time in milliseconds.

**In:** nothing<br>
**Out:** returns milliseconds, **no message**

**Example.** Before temporarily widening the system double-click time (see
below), the automation records the operator's current setting so it can be
restored exactly afterward.

```csharp
int originalMs = mouse.GetDoubleClickTimeMs();
```

## SetDoubleClickTimeMs

Sets the system double-click time in milliseconds (0 restores the 500 ms default; max 5000).

**In:** milliseconds

**Example.** An operator has tightened their double-click speed for accessibility
reasons, which makes `DoubleClickAt`'s two synthetic clicks land too far apart to
register as a double-click in the target app. The automation widens the window
for the duration of its run, then restores the original value.

```csharp
int originalMs = mouse.GetDoubleClickTimeMs();
mouse.SetDoubleClickTimeMs(800, out _); // widen so synthetic double-clicks register
try
{
    mouse.DoubleClickAt(500, 400, MouseButton.Left, out _);
}
finally
{
    mouse.SetDoubleClickTimeMs(originalMs, out _);
}
```

## GetScreenWidth, GetScreenHeight

- `GetScreenWidth`: Gets the width of the primary screen in pixels.
- `GetScreenHeight`: Gets the height of the primary screen in pixels.

**In:** nothing<br>
**Out:** returns pixels, **no message**

**Example.** Centering a floating status window the automation displays,
based on the primary monitor's resolution.

```csharp
int centerX = mouse.GetScreenWidth() / 2;
int centerY = mouse.GetScreenHeight() / 2;
ShowStatusWindow(centerX, centerY);
```

## GetVirtualScreenBounds

Gets the bounding rectangle of the whole virtual screen (all monitors).

**In:** nothing<br>
**Out:** left, top, width, height, **no message**

**Example.** A three-monitor workstation has a secondary display to the left
of the primary, so it uses negative X coordinates. Before computing a click
target relative to "the leftmost edge of the whole desktop," the automation
reads the real virtual-screen bounds instead of assuming (0,0).

```csharp
mouse.GetVirtualScreenBounds(out int left, out int top, out int width, out int height);
int farLeftEdge = left; // e.g. -1920 on this workstation, not 0
mouse.MoveTo(farLeftEdge + 10, top + 10, out _);
```

## IsPointOnScreen

Returns `true` if the coordinates lie inside the virtual screen bounds.

**In:** x, y<br>
**Out:** returns `true` when on screen, **no message**

**Example.** A computed click target came from OCR text-recognition math that
occasionally produces a slightly out-of-bounds coordinate; the automation
validates it before clicking to stop early with its own clear error.
(`ClickAt` also refuses a point that is on no monitor, with `false` and a message.)

```csharp
int targetX = 2450, targetY = 300;
if (!mouse.IsPointOnScreen(targetX, targetY))
    throw new InvalidOperationException($"OCR target ({targetX},{targetY}) is off-screen.");

mouse.ClickAt(targetX, targetY, MouseButton.Left, out _);
```

**Limits**

- **`true` does not always mean that a monitor shows the point.** It uses one box around all monitors. With monitors of different sizes or a staggered layout, that box has areas that no monitor covers.
- A click, drag or scroll in such an area returns `false`. So also check the result of the click.

## ClampToScreenX, ClampToScreenY

- `ClampToScreenX`: Clamps an X coordinate into the virtual screen's horizontal range.<br>
  **In:** x<br>
  **Out:** returns the new X, **no message**
- `ClampToScreenY`: Clamps a Y coordinate into the virtual screen's vertical range.<br>
  **In:** y<br>
  **Out:** returns the new Y, **no message**

**Example.** A relative-offset click (e.g., "20px right of this icon") could
push the target slightly past the screen edge on a small monitor. `ClickAt`
returns `false` for such a point; clamping it first keeps a harmless
off-by-a-few-pixels case working.

```csharp
int safeX = mouse.ClampToScreenX(iconX + 20);
int safeY = mouse.ClampToScreenY(iconY);
mouse.ClickAt(safeX, safeY, MouseButton.Left, out _);
```

**Limits**

- **The new point can still be on no monitor.** These methods use one box around all monitors. With monitors of different sizes or a staggered layout, that box has areas that no monitor covers, and a click there returns `false`.
