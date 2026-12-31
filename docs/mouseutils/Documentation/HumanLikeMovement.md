# Human-like Movement

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#human-like-movement) · [All pages](README.md)

Move the cursor along a random curve that starts and ends slowly (a Bezier curve). `SmoothMoveTo`
moves in a straight line.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. In C#, `message` comes before the optional `durationMs`. The examples skip it with `out _`.
- **`true` means that Windows accepted the input, not that the program got it.** See [Clicks](Clicks.md).
- `BezierClickAt`, `BezierDoubleClickAt` and `BezierDragAndDrop` (start and end) return `false` with a message when a point is on no monitor. No input is sent and the cursor does not move.

**On this page:** [MoveMouseBezier](#movemousebezier) · [BezierClickAt](#bezierclickat) · [BezierDoubleClickAt](#bezierdoubleclickat) · [BezierDragAndDrop](#bezierdraganddrop)

## MoveMouseBezier

Moves the cursor to the point along a random curve, like a person does.

**In:** x, y [durationMs = 500]

**Example.** An automated QA smoke test drives a web app that has bot-detection
middleware flagging perfectly straight, constant-velocity cursor paths as
non-human traffic and throttling the session. Switching those moves to the
Bezier mover — which varies its curve, timing, and jitter on every call —
lets the test suite run without tripping the detector.

```csharp
mouse.MoveMouseBezier(x: 850, y: 420, out _); // default 500 ms, natural curve
mouse.LeftClick(out _);
```

**Example with the optional input.** A product demo video needs the cursor to glide unhurriedly and
naturally across the screen to a call-to-action button, rather than snapping
there instantly, so the automation uses a longer duration for a slower, more
deliberate-looking move.

```csharp
mouse.MoveMouseBezier(x: ctaButtonX, y: ctaButtonY, out _, durationMs: 1200);
mouse.LeftClick(out _);
```

**Limits**

- The curve, the timing and the small random movements are different on each call. But the end is always exactly the point that you give, so a click after it lands where you want.
- `durationMs` must be 1 to 60,000 (60 seconds). With another value the result is `false` with a message, and the cursor does not move.
- A point that is on no monitor still returns `true`. Windows moves the cursor to the nearest screen edge.

## BezierClickAt

Moves along a random curve to the point, then clicks.

**In:** x, y, button [durationMs = 500]

**Example.** The same bot-detection-sensitive web app from above needs a
one-line replacement for `ClickAt` throughout an existing script, so every
click glides in on a natural curve instead of jumping straight there.

```csharp
mouse.BezierClickAt(x: 850, y: 420, MouseButton.Left, out _);
```

**Limits**

- `durationMs` must be 1 to 60,000 (60 seconds). With another value the result is `false` with a message, and nothing is clicked.

## BezierDoubleClickAt

Moves along a random curve to the point, then double-clicks.

**In:** x, y, button [durationMs = 500]

**Example.** Opening a file in a desktop grid during a recorded product demo,
where the double-click itself — not just the approach — should look like a
person did it, rather than an instantaneous double-click at the destination.

```csharp
mouse.BezierDoubleClickAt(x: 340, y: 512, MouseButton.Left, out _, durationMs: 800);
```

**Limits**

- `durationMs` must be 1 to 60,000 (60 seconds). With another value the result is `false` with a message, and nothing is clicked.

## BezierDragAndDrop

Drags with the left button along a random curve.

**In:** startX, startY, endX, endY [durationMs = 500]

**Example.** A QA smoke test needs to drag a card between Kanban columns in
the same bot-detection-sensitive app, where a perfectly straight drag path
(as produced by the plain `DragAndDrop`) is one of the signals the anti-bot
middleware flags.

```csharp
mouse.BezierDragAndDrop(startX: 220, startY: 300, endX: 620, endY: 300, out _, durationMs: 700);
```

**Limits**

- `durationMs` must be 1 to 60,000 (60 seconds). With another value the result is `false` with a message. This is checked first, so the cursor does not move and no button is pressed at the start point.
