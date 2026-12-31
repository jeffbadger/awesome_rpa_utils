# Drag & Drop

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#drag--drop) · [All pages](README.md)

Drag with the left button.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- **`true` means that Windows accepted the input, not that the program got it.** See [Clicks](Clicks.md).
- When the start or the end is on no monitor, the result is `false` with a message: no button or key is pressed and the cursor does not move. The path between the two points can cross a gap between monitors.
- To drag "as far right as possible", first call [`ClampToScreenX` or `ClampToScreenY`](ButtonStateAndScreenInfo.md#clamptoscreenx-clamptoscreeny) for the end point:

  ```csharp
  mouse.DragAndDrop(220, 300, mouse.ClampToScreenX(99999), 300, out _);
  ```

**On this page:** [DragAndDrop](#draganddrop) · [RubberBandSelect](#rubberbandselect) · [DragAndHold](#dragandhold)

## DragAndDrop

Drags with the left button from start to end (30 steps of 10 ms, unless you set them).

**In:** startX, startY, endX, endY [steps, stepDelayMilliseconds]

**Example.** Reordering a task in a Kanban-style desktop app by dragging its
card from the "To Do" column into the "In Progress" column.

```csharp
mouse.DragAndDrop(startX: 220, startY: 300, endX: 620, endY: 300, out _);
```

**Example with the optional inputs.** The same Kanban app runs inside a remote desktop session with
noticeable input lag; the default 30-step drag drops frames and the card snaps
back. Slowing the drag down with more steps and a longer per-step delay fixes it.

```csharp
mouse.DragAndDrop(
    startX: 220, startY: 300,
    endX: 620, endY: 300,
    steps: 80,
    stepDelayMilliseconds: 25,
    out _); // slower glide for a laggy RDP session
```

**Limits**

- `steps` must be 1 to 100,000, also when `stepDelayMilliseconds` is 0.
- `stepDelayMilliseconds` must be 0 or more. The whole move, `steps * stepDelayMilliseconds`, can be at most 60 seconds.
- With other values the result is `false` with a message. This is checked first, so the cursor does not move and no button is pressed.

## RubberBandSelect

Drags a selection box while modifier keys are held down, for example Ctrl to add to a selection.

**In:** startX, startY, endX, endY, modifiers [steps, stepDelayMilliseconds]

**Example.** In a file-manager grid, the automation has already rubber-band
selected the first batch of files. It now needs to add a second, non-adjacent
group of files to that selection by holding Ctrl while drawing a second
selection rectangle.

```csharp
mouse.DragAndDrop(50, 50, 300, 200, out _);                                  // first selection
mouse.RubberBandSelect(400, 250, 650, 400, ModifierKeys.Control, out _);     // add a second group
```

**Example with the optional inputs.** The same Ctrl-drag selection needs to run more slowly over a
laggy remote desktop session, as in the second example of `DragAndDrop`.

```csharp
mouse.RubberBandSelect(400, 250, 650, 400, ModifierKeys.Control, steps: 80, stepDelayMilliseconds: 25, out _);
```

**Limits**

- `steps` must be 1 to 100,000, also when `stepDelayMilliseconds` is 0.
- `stepDelayMilliseconds` must be 0 or more. The whole move, `steps * stepDelayMilliseconds`, can be at most 60 seconds.
- With other values, or with unknown `modifiers` values, the result is `false` with a message. This is checked first, so the cursor does not move and no key or button is pressed.
- At the end it tries to release Control, Shift and Alt. If that fails, the result is `false` and `message` says so: a key can still be down.

## DragAndHold

Drags from start to end and holds there before it releases, for targets that open on hover.

**In:** startX, startY, endX, endY, holdMilliseconds

**Example.** Moving a file into a collapsed folder in a tree view: the
target folder only expands to reveal its contents after the dragged item has
hovered over it for about a second. The automation drags to the folder and
holds there before releasing, giving the tree view time to auto-expand.

```csharp
mouse.DragAndHold(startX: 120, startY: 300, endX: 60, endY: 180, holdMilliseconds: 1200, out _);
```

**Limits**

- `holdMilliseconds` must be 0 to 60,000 (60 seconds). With another value the result is `false` with a message, and nothing is dragged.

## Checking why a drag failed

```csharp
if (!mouse.DragAndDrop(220, 300, 620, 300, out string message))
{
    Logger.Warn($"Drag failed: {message}");
}
```
