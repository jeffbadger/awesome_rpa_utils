# Cursor Highlight

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#cursor-highlight) · [All pages](README.md)

Draw a flashing ring around the cursor for demos and recordings, or to show an operator where to look.

## FlashCursorHighlight

Flashes a ring around the cursor, for demos and recordings.

**In:** [radius = 30] [flashes = 3] [flashMs = 200] [ringWidth = 3] [colorRef = 0x0000FF]

The result is `true` or `false`. When it is `false`, `message` says why. In C#, `message` comes before
the optional inputs. The examples skip it with `out _`.

**Example.** During a live training demo, the presenter wants viewers to
notice exactly where the automation is about to click before it happens, since
a plain cursor move is easy to miss on a projector.

```csharp
mouse.MoveTo(targetX, targetY, out _);
mouse.FlashCursorHighlight(out _); // default: 3 red flashes, 30px radius
mouse.LeftClick(out _);
```

**Example with the optional inputs.** A QA recording needs a larger, longer-lasting, green highlight so
reviewers watching the recorded video at a distance can clearly see each click
target across a series of five form fields.

```csharp
foreach (var field in formFields)
{
    mouse.MoveTo(field.X, field.Y, out _);
    mouse.FlashCursorHighlight(out _, radius: 45, flashes: 2, flashMs: 350, ringWidth: 4, colorRef: 0x00FF00);
    mouse.LeftClick(out _);
}
```

**Limits**

- It does not draw over programs that use the full screen exclusively (DirectX).
- The ring erases itself exactly (XOR drawing). But when a window draws itself again while the ring is visible, parts of the ring can stay on the screen.
- All flashes together, `(2 * flashes - 1) * flashMs`, can take at most 60 seconds. With a longer time the result is `false` with a message, and no ring is drawn. Each flash waits once while the ring is visible, and once more before the next flash.
