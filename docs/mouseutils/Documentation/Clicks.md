# Clicks

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#clicks) · [All pages](README.md)

Click, double-click, hold, and click with a modifier key.

> [!WARNING]
> **`true` means that Windows accepted the click, not that the program got it.** Windows can drop a click on a program that runs as administrator, and the result is still `true`. When it matters, check the result in the program, for example with [`WaitForPixelChange`](VerificationAndSynchronization.md#waitforpixelchange).

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- A point that is on no monitor returns `false`: no click is sent and the cursor does not move. To use such a point, first call [`ClampToScreenX` and `ClampToScreenY`](ButtonStateAndScreenInfo.md#clamptoscreenx-clamptoscreeny).

**On this page:** [Click](#click) · [ClickAt](#clickat) · [DoubleClick](#doubleclick) · [DoubleClickAt](#doubleclickat) · [LeftClick, RightClick, MiddleClick](#leftclick-rightclick-middleclick) · [LeftClickAt, RightClickAt, MiddleClickAt](#leftclickat-rightclickat-middleclickat) · [LeftDoubleClick, RightDoubleClick, MiddleDoubleClick](#leftdoubleclick-rightdoubleclick-middledoubleclick) · [LeftDoubleClickAt, RightDoubleClickAt, MiddleDoubleClickAt](#leftdoubleclickat-rightdoubleclickat-middledoubleclickat) · [MouseDown, MouseUp](#mousedown-mouseup) · [ClickAndHold](#clickandhold) · [ClickWithModifiers](#clickwithmodifiers) · [ClickAndRestore](#clickandrestore) · [ClickWithRetry](#clickwithretry) · [TripleClick](#tripleclick)

## Click

Clicks the given button at the current cursor position.

**In:** button

**Example.** The cursor has already been positioned over an "OK" button by a
prior step; the automation just needs to press it.

```csharp
mouse.MoveTo(600, 420, out _);
mouse.Click(MouseButton.Left, out _);
```

## ClickAt

Moves the cursor to the coordinates and clicks the given button.

**In:** x, y, button

**Example.** A claims-processing bot needs to click the "Submit" button at a
known fixed coordinate in a maximized legacy application window.

```csharp
mouse.ClickAt(1180, 860, MouseButton.Left, out _);
```

## DoubleClick

Double-clicks the given button at the current cursor position.

**In:** button

**Example.** After tabbing focus onto a file-list entry in a Windows Explorer
window, the automation double-clicks to open it without re-targeting coordinates.

```csharp
mouse.DoubleClick(MouseButton.Left, out _);
```

## DoubleClickAt

Moves the cursor to the coordinates and double-clicks the given button.

**In:** x, y, button

**Example.** Opening a specific row's detail view in a desktop grid application
by double-clicking its known screen position.

```csharp
mouse.DoubleClickAt(340, 512, MouseButton.Left, out _); // opens the selected invoice
```

## LeftClick, RightClick, MiddleClick

- `LeftClick`: Left-clicks at the current cursor position.
- `RightClick`: Right-clicks at the current cursor position.
- `MiddleClick`: Middle-clicks at the current cursor position.

**In:** nothing

**Example.** A bot right-clicks a system tray icon to open its context menu,
then left-clicks "Exit" once the menu appears; a middle-click closes a browser
tab in the app under test.

```csharp
mouse.RightClick(out _);          // open the tray icon's context menu
Thread.Sleep(200);
mouse.MoveTo(exitX, exitY, out _);
mouse.LeftClick(out _);           // choose "Exit"

mouse.MiddleClick(out _);         // close the current browser tab under the cursor
```

## LeftClickAt, RightClickAt, MiddleClickAt

- `LeftClickAt`: Left-clicks at the given screen coordinates.
- `RightClickAt`: Right-clicks at the given screen coordinates.
- `MiddleClickAt`: Middle-clicks at the given screen coordinates.

**In:** x, y

**Example.** Opening a right-click context menu on a specific spreadsheet cell
to choose "Copy", then left-clicking a fixed "Paste" toolbar button elsewhere,
then middle-clicking a browser tab at a known position to close it.

```csharp
mouse.RightClickAt(410, 260, out _); // context menu on cell B7
mouse.LeftClickAt(150, 40, out _);   // Paste button in the ribbon
mouse.MiddleClickAt(tabX, tabY, out _); // close that browser tab
```

## LeftDoubleClick, RightDoubleClick, MiddleDoubleClick

- `LeftDoubleClick`: Double left-clicks at the current cursor position.
- `RightDoubleClick`: Double right-clicks at the current cursor position.
- `MiddleDoubleClick`: Double middle-clicks at the current cursor position.

**In:** nothing

**Example.** After moving over a column border in a grid, double-clicking
auto-fits the column width; a right-double-click on a taskbar icon restores a
minimized legacy window in some shells.

```csharp
mouse.MoveTo(columnBorderX, headerY, out _);
mouse.LeftDoubleClick(out _); // auto-fit column width
```

## LeftDoubleClickAt, RightDoubleClickAt, MiddleDoubleClickAt

- `LeftDoubleClickAt`: Double left-clicks at the given screen coordinates.
- `RightDoubleClickAt`: Double right-clicks at the given screen coordinates.
- `MiddleDoubleClickAt`: Double middle-clicks at the given screen coordinates.

**In:** x, y

**Example.** Launching a desktop shortcut icon by double-clicking its known
position on a kiosk machine with a fixed, unchanging desktop layout.

```csharp
mouse.LeftDoubleClickAt(48, 96, out _); // "Order Entry" desktop icon
```

## MouseDown, MouseUp

- `MouseDown`: Presses the button and keeps it down. Always pair it with `MouseUp`.
- `MouseUp`: Releases the given mouse button.

**In:** button

**Example.** Implementing a custom drag gesture where the automation needs to
move the mouse in a non-linear path between the press and release (the built-in
`DragAndDrop` only supports a straight/eased path).

```csharp
mouse.MoveTo(startX, startY, out _);
mouse.MouseDown(MouseButton.Left, out _);
mouse.MoveTo(startX + 50, startY - 30, out _); // detour around an obstacle control
mouse.MoveTo(endX, endY, out _);
mouse.MouseUp(MouseButton.Left, out _);
```

**Limits**

- `MouseDown`: **You must release the button yourself.** Call `MouseUp`, best in a `Finally` block. This is the one method on this page that leaves something on between two calls.
- `MouseDown`: When the component is disposed, it tries to release a button that is still down. Do not rely on that.

## ClickAndHold

Holds the button down for the given time, then releases it.

**In:** button, holdMilliseconds

**Example.** A legacy terminal-emulator control only registers a click after
the button has been held for at least 500 ms (it debounces fast synthetic clicks).

```csharp
mouse.MoveTo(700, 300, out _);
mouse.ClickAndHold(MouseButton.Left, 500, out _);
```

**Limits**

- `holdMilliseconds` must be 0 to 60,000 (60 seconds). With another value the result is `false` with a message, and nothing is clicked.

## ClickWithModifiers

Clicks while Control, Shift or Alt is held down.

**In:** button, modifiers

**Example.** Multi-selecting three non-adjacent rows in a grid by Ctrl+clicking
each one, then Ctrl+Shift+clicking a fourth to extend the selection to a range.

```csharp
// Ctrl+click three rows. The rows have the same x and a different y.
mouse.MoveTo(100, 200, out _);
mouse.ClickWithModifiers(MouseButton.Left, ModifierKeys.Control, out _);

mouse.MoveTo(100, 320, out _);
mouse.ClickWithModifiers(MouseButton.Left, ModifierKeys.Control, out _);

mouse.MoveTo(100, 440, out _);
mouse.ClickWithModifiers(MouseButton.Left, ModifierKeys.Control, out _);

// Ctrl+Shift+click a fourth row: extend the selection to a range.
mouse.MoveTo(100, 560, out _);
mouse.ClickWithModifiers(MouseButton.Left, ModifierKeys.Control | ModifierKeys.Shift, out _);
```

**Limits**

- **Alt+Click can open the menu bar** in some classic Windows programs.
- The keys and the button go down as one batch, and up as a second one, so that real input of the user cannot get between them.
- If the second batch fails, it is sent once more. If that also fails, each key and the button are released one by one, as well as possible. The result still tells how the first try of that batch ended.
- Unknown `modifiers` values return `false` with a message.

## ClickAndRestore

Clicks at the point, then puts the cursor back where it was.

**In:** x, y, button

**Example.** In an attended session, a background bot needs to dismiss a
recurring "Save reminder" popup that appears at a fixed location, without
disturbing where the human operator's cursor currently is.

```csharp
// Operator is actively working elsewhere on screen; don't steal their pointer.
mouse.ClickAndRestore(x: 960, y: 40, MouseButton.Left, out _);
```

## ClickWithRetry

Clicks at the point, and tries again when that fails, up to `maxAttempts` times.

**In:** x, y, button, maxAttempts, retryDelayMilliseconds

**Example.** An unattended bot occasionally fails to click "Submit" because a
Windows Update notification balloon briefly grabs the secure desktop. Rather
than failing the whole case, the automation retries the click a few times with
a short delay before giving up for real.

```csharp
mouse.ClickWithRetry(x: 640, y: 480, MouseButton.Left, maxAttempts: 3, retryDelayMilliseconds: 500, out string message);
```

**Limits**

- `maxAttempts` must be 1 to 1,000. This is also true when `retryDelayMilliseconds` is 0, because very many clicks take a long time even without a delay.
- `retryDelayMilliseconds` must be 0 or more. All waits together, `(maxAttempts - 1) * retryDelayMilliseconds`, can be at most 60 seconds.
- It does not try again when the point is on no monitor.

## TripleClick

Clicks three times at the current cursor position, to select a line or paragraph.

**In:** button

**Example.** Replacing the entire contents of a multi-line memo field in a
legacy Win32 app before typing new text — triple-click selects the whole
line/paragraph the cursor sits on, which a single or double click won't do.

```csharp
mouse.MoveTo(notesFieldX, notesFieldY, out _);
mouse.TripleClick(MouseButton.Left, out _); // selects the whole line
SendKeys.SendWait("Reviewed and approved.");
```

## Checking why a click failed

```csharp
if (!mouse.ClickAt(1180, 860, MouseButton.Left, out string message))
{
    Logger.Warn($"Click failed: {message}");
}
```
