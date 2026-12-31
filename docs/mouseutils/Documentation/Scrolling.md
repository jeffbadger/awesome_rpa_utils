# Wheel & Scrolling

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#wheel--scrolling) · [All pages](README.md)

Turn the scroll wheel, up and down or left and right.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- **`true` means that Windows accepted the input, not that the program got it.** See [Clicks](Clicks.md).
- `notches` must be 0 or more. A negative number returns `false` with a message: it does not scroll the other way.
- A point that is on no monitor returns `false` with a message: nothing scrolls and the cursor does not move.

**On this page:** [Scroll](#scroll) · [ScrollUp, ScrollDown](#scrollup-scrolldown) · [ScrollHorizontal](#scrollhorizontal) · [ScrollRight, ScrollLeft](#scrollright-scrollleft) · [ScrollAt, ScrollHorizontalAt](#scrollat-scrollhorizontalat)

## Scroll

Scrolls vertically. Positive scrolls up, negative scrolls down. 120 = one notch.

**In:** wheelDelta

**Example.** Scrolling a chat transcript up by a precise, non-standard amount
to reveal a message that appeared two-thirds of a notch above the fold.

```csharp
mouse.Scroll(80, out _); // less than one full notch (120), fine-grained nudge up
```

## ScrollUp, ScrollDown

- `ScrollUp`: Scrolls up one notch, or the given number of notches.
- `ScrollDown`: Scrolls down one notch, or the given number of notches.

**In:** [notches]

**Example.** Paging through a long dropdown list one wheel notch at a time
until the target item becomes visible, checking after each notch.

```csharp
while (!IsOptionVisible("Ohio"))
{
    mouse.ScrollDown(out _);
    Thread.Sleep(100);
}
```

**Example with the optional input.** Jumping to roughly the middle of a long PDF viewer in one motion
instead of looping notch-by-notch, when the automation already knows how far to go.

```csharp
mouse.ScrollDown(25, out _); // jump ~25 notches down the document
```

## ScrollHorizontal

Scrolls horizontally. Positive scrolls right, negative scrolls left.

**In:** wheelDelta

**Example.** Nudging a wide Gantt chart sideways by a small amount to align a
task bar with a fixed click target, without a full horizontal wheel notch.

```csharp
mouse.ScrollHorizontal(-40, out _); // small nudge left
```

## ScrollRight, ScrollLeft

- `ScrollRight`: Scrolls right one notch, or the given number of notches.
- `ScrollLeft`: Scrolls left one notch, or the given number of notches.

**In:** [notches]

**Example.** Navigating a wide spreadsheet that extends past column Z by
scrolling right several notches to reach column AK, then back left to return
to column A before starting the next row.

```csharp
mouse.ScrollRight(10, out _); // move right to reach column AK
// ... read/write cells ...
mouse.ScrollLeft(10, out _);  // return to column A
```

## ScrollAt, ScrollHorizontalAt

- `ScrollAt`: Scrolls up or down at the point, then puts the cursor back.
- `ScrollHorizontalAt`: Scrolls left or right at the point, then puts the cursor back.

**In:** x, y, wheelDelta

**Example.** A dashboard has several independently-scrollable horizontal
carousels; the automation must scroll the *second* carousel specifically, which
requires the cursor to be over that control (wheel messages target whatever is
under the cursor) rather than wherever it happened to be left. `ScrollAt` does
the same for a panel that scrolls up and down.

```csharp
mouse.ScrollHorizontalAt(x: 700, y: 480, wheelDelta: 120, out _); // scroll the carousel under (700,480)
mouse.ScrollAt(x: 300, y: 500, wheelDelta: -240, out _);          // scroll a different panel down two notches
```

Both put the cursor back where it was, as [`ClickAndRestore`](Clicks.md#clickandrestore) does, so
the pointer of the operator effectively never moves.

## Checking why a scroll failed

```csharp
if (!mouse.ScrollDown(out string message))
{
    Logger.Warn($"Scroll failed: {message}");
}
```
