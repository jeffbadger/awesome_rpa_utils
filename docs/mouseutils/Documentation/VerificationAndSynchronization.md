# Verification & Synchronization

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#verification--synchronization) · [All pages](README.md)

Check that an action really did something, and wait until a program is ready. Most RPA scripts miss
these steps and guess with a fixed `Thread.Sleep`.

**For every method on this page**

- `GetPixelColor` and `GetCurrentCursorType`: the result is `true` or `false`. When it is `false`, `message` says why.
- The other four answer a question, so `false` can be a normal answer. **If `message` has text, it is an error.** If it is empty (`null`), the answer is "no" or "not in time".
- The examples skip `message` with `out _` when they do not need it.

**On this page:** [GetPixelColor](#getpixelcolor) · [WaitForPixelColor](#waitforpixelcolor) · [WaitForPixelChange](#waitforpixelchange) · [IsBusyCursorActive](#isbusycursoractive) · [GetCurrentCursorType](#getcurrentcursortype) · [WaitForIdleCursor](#waitforidlecursor)

## GetPixelColor

Reads the color of one screen pixel, as a 0x00BBGGRR number.

**In:** x, y<br>
**Out:** color

**Example.** After clicking a "Save" button, the automation wants a cheap way
to confirm the button's icon changed from gray (disabled) to blue (enabled)
before moving on, without a full OCR/image-recognition pipeline.

```csharp
mouse.GetPixelColor(x: 720, y: 60, out int color, out _);
Logger.Info($"Save button pixel color: 0x{color:X6}");
```

**Limits**

- Compare colors exactly: there is no "almost the same color". On a smooth edge or a color gradient, use a point a little to the side.

## WaitForPixelColor

Waits until a pixel has the expected color, or the time is over.

**In:** x, y, expectedColorRef, timeoutMs, pollIntervalMs<br>
**Out:** `false` = no match in time. If `message` has text, it is an error

**Example.** A status indicator dot turns from red to green once a
background import finishes. Instead of guessing how long the import takes,
the automation polls the indicator's pixel until it turns green.

```csharp
const int Green = 0x00FF00; // 0x00BBGGRR
bool finished = mouse.WaitForPixelColor(x: 950, y: 40, expectedColorRef: Green, timeoutMs: 30000, pollIntervalMs: 250, out string message);
if (!finished)
{
    if (message != null)
        throw new InvalidOperationException($"Pixel poll aborted: {message}");
    throw new TimeoutException("Import did not complete within 30 seconds.");
}
```

**Limits**

- **`false` has two meanings.** `message` is empty (`null`): the color did not come in time. `message` has text: an input was wrong, or Windows gave an error and the wait stopped early.
- Only exactly the same color is a match. On a smooth edge or a color gradient, use a point a little to the side.
- `timeoutMs` must be 0 to 1,800,000 (30 minutes). You cannot stop the wait from another step.

## WaitForPixelChange

Waits until a pixel gets another color, or the time is over.

**In:** x, y, timeoutMs, pollIntervalMs<br>
**Out:** `false` = no change in time. If `message` has text, it is an error

**Example.** Clicking a "Refresh" button should update a chart, but the
automation doesn't know or care what the chart's new color will look like —
it only needs to know *something* changed at a sample point inside the chart
before it proceeds to read the new data.

```csharp
mouse.LeftClickAt(refreshButtonX, refreshButtonY, out _);
bool changed = mouse.WaitForPixelChange(x: 500, y: 300, timeoutMs: 10000, pollIntervalMs: 200, out _);
if (!changed)
    Logger.Warn("Chart did not appear to redraw after refresh.");
```

**Limits**

- **`false` has two meanings.** `message` is empty (`null`): the color did not change in time. `message` has text: an input was wrong, or Windows gave an error and the wait stopped early.
- Each difference in color counts, also a very small one. On a smooth edge or a color gradient, use a point a little to the side.
- `timeoutMs` must be 0 to 1,800,000 (30 minutes). You cannot stop the wait from another step.

## IsBusyCursorActive

Tells if the cursor shows that Windows is busy (the `Wait` or `AppStarting` cursor).

**In:** nothing<br>
**Out:** `false` = not busy. If `message` has text, it is an error

**Example.** A diagnostic step logs whether the target application currently
appears to be processing (showing the hourglass), to help a support engineer
understand why a later step is timing out.

```csharp
if (mouse.IsBusyCursorActive(out _))
    Logger.Info("Application currently shows a busy cursor.");
```

**Limits**

- **"Not busy" is only a hint.** A program can be busy and not change the cursor, so this does not prove that it is ready.
- **`false` has two meanings.** `message` is empty (`null`): the cursor is not busy. `message` has text: the cursor could not be read.

## GetCurrentCursorType

Tells which cursor is on the screen: arrow, hand, busy, `Hidden`, or `Unknown`.

**In:** nothing<br>
**Out:** cursorType

**Example.** A legacy order-entry screen turns its labels into links only once
the record has loaded. Before clicking, the automation moves the pointer over
the "Customer" label and confirms the cursor became a hand - a cheap check that
the label really is clickable now, without OCR or a pixel guess.

```csharp
mouse.MoveTo(labelX, labelY, out _);
Thread.Sleep(150);   // let the cursor settle after the move

if (mouse.GetCurrentCursorType(out CurrentCursorType cursor, out string message))
{
    if (cursor == CurrentCursorType.Hand)
        mouse.LeftClick(out _);
    else
        Logger.Warn($"Label is not a link yet (cursor is {cursor}).");
}
else
{
    Logger.Error($"Could not read the cursor: {message}");
}
```

The same check works to confirm a text field is editable (`IBeam`), that a
drop target refuses a drop (`No`), or that a splitter can be dragged
(`SizeWestEast`/`SizeNorthSouth`). `IsBusyCursorActive` is the special case for
`Wait`/`AppStarting`.

**Limits**

- **A match is reliable. No match means "not sure"**, so keep another way to decide.
- `Unknown` means that a program drew or loaded its own cursor. Many browsers and games do this, also for cursors that look standard.
- `Hidden` means that no cursor is visible over the window that it is on. It also finds a cursor that the program itself hides. It does not find one that `HideCursor` hid from a thread other than the thread of the window under the pointer, because Windows counts hide and show for each thread (see [`HideCursor`](CursorAppearance.md#hidecursor-showcursor-iscursorvisible)).
- It tells the name of the slot, not of the picture. If `SetCursor`, `ReplaceSystemCursor` or a cursor scheme put a crosshair in the arrow slot, the result is `Arrow`.
- It is true only for the moment of the call. The cursor changes when the pointer moves over controls, so read it after the pointer has stopped.

## WaitForIdleCursor

Waits until the busy cursor is gone, or the time is over.

**In:** timeoutMs, pollIntervalMs<br>
**Out:** `false` = still busy. If `message` has text, it is an error

**Example.** After clicking "Generate Report" in a legacy Win32 application
that shows the hourglass cursor while it works and reverts to the normal
arrow when done, the automation waits for that cursor to clear instead of
sleeping for a guessed duration — reacting to fast reports quickly and still
tolerating slow ones up to the timeout.

```csharp
mouse.LeftClickAt(generateReportX, generateReportY, out _);
bool finishedInTime = mouse.WaitForIdleCursor(timeoutMs: 60000, pollIntervalMs: 500, out _);
if (!finishedInTime)
    throw new TimeoutException("Report generation did not finish within 60 seconds.");

mouse.ClickAt(exportButtonX, exportButtonY, MouseButton.Left, out _);
```

**Limits**

- **"Not busy" is only a hint.** A program can be busy and not change the cursor, so `true` does not prove that it is ready.
- **`false` has two meanings.** `message` is empty (`null`): the cursor was still busy when the time was over. `message` has text: an input was wrong, or Windows gave an error and the wait stopped early.
- `timeoutMs` must be 0 to 1,800,000 (30 minutes). You cannot stop the wait from another step.
