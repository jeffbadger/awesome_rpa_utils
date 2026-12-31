# Verification & Comparison

[Find a method](../../../CrossReference.md#screencaptureutils-verification--comparison) · [Exact signatures](../README.md#verification--comparison) · [All pages](README.md)

Check that the screen really changed, and tell "still working" from "already done". These methods are like
[Verification & Synchronization](../../mouseutils/Documentation/VerificationAndSynchronization.md) of MouseUtils, but they look at a
whole region and not at one pixel.

**For every method on this page**

- All coordinates are **absolute screen pixels**.
- **`false` from the two waits and the two comparisons can be a normal answer:** "no change in time" or "too different". If
  `message` has text, it is an error. If it is empty (`null`), it is the normal answer. `WaitForRegionToChange` and
  `CompareRegionToBaseline` also tell you this with a `true` or `false` output, so that you do not have to test `message`.
- `false` from `GetRegionHash` always means that it failed, and `message` says why.
- `width` and `height` must both be more than 0. A region that is fully outside all monitors gives `false` with a message. Of a region
  that is partly outside, the part outside counts as black.
- **A locked computer:** the hash, the wait and the comparison return `false` with "The screen is locked.". A lock during a wait ends
  it at once, with `timedOut` `false`. A comparison has `comparisonCompleted` `false`. The check is best effort: in the moment of
  locking, the lock screen can still count as a change.

**On this page:** [GetRegionHash](#getregionhash) · [WaitForRegionToChangeSimple](#waitforregiontochangesimple) · [WaitForRegionToChange](#waitforregiontochange) · [CompareRegionToBaselineSimple](#compareregiontobaselinesimple) · [CompareRegionToBaseline](#compareregiontobaseline)

## GetRegionHash

Makes a short code of 16 characters for how a region looks, for a cheap "did this change?".

**In:** left, top, width, height

**Out:** hash

**Example.** A long automation logs the code of a status panel at each step. The log then shows roughly when the panel changed,
without a screenshot of each step.

```csharp
screenCapture.GetRegionHash(800, 40, 200, 30, out string hash, out _);
Logger.Info($"Status panel hash: {hash}");
```

**Limits**

- **The same hash never proves that nothing changed.** Use [`CompareRegionToBaseline`](#compareregiontobaseline) for that: it
  compares each pixel.
- **A small change in a large region can be lost.** The region is made 8x8 fields small before the hash is made. So one line of text
  that changes in a full panel can leave the hash as it was. Keep the region tight: only the text or the light that must change, not the
  panel around it.
- **Plain colors look the same.** The hash keeps only which fields are brighter than the average, so every region in one plain color has
  the same hash. A status light that goes from green to red keeps its hash. [`WaitForRegionToChange`](#waitforregiontochange) does see
  that change. To check it later, use `CompareRegionToBaseline`.
- While Windows is locked, the result is `false`.

## WaitForRegionToChangeSimple

Waits until a region looks different from the moment of the call, or the time is over.

**In:** left, top, width, height, timeoutMs, pollIntervalMs

**Out:** only the result and `message`. `false` without a message: no change in time. `false` with a message: an error.

**Example.** After a form is submitted, the label "Processing..." changes when the server answers. The automation watches only that
label, and does not wait a fixed time with `Thread.Sleep`.

```csharp
submitButton.Click();
bool changed = screenCapture.WaitForRegionToChangeSimple(
    400, 300, 150, 20, 30000, 250, out string message);

if (!changed)
{
    if (message != null)
        throw new InvalidOperationException("Poll aborted: " + message);
    throw new TimeoutException("Status label did not change within 30 seconds.");
}
```

**Limits**

- **`false` has two meanings.** Without a message, nothing changed in time. With a message, a real error ended the wait early. To
  get this as an output, use [`WaitForRegionToChange`](#waitforregiontochange).
- **What counts as a change.** The region is made 8x8 fields small. The wait ends when the
  [hash](#getregionhash) of the region changes, or when the red, green or blue of one field changes by more than 32 (of 255). So a
  light that goes from green to red ends the wait, and so does an animation or a color fade in the region.
- **A small change in a large region can be lost.** Keep the region tight around what must change, or use
  [`CompareRegionToBaseline`](#compareregiontobaseline) when precision matters more than speed.
- A negative `timeoutMs` gives `false` with a message. A `pollIntervalMs` below 1 counts as 1.
- The wait can take longer than `timeoutMs`: by one `pollIntervalMs` and the time of one capture.
- A lock of the computer ends the wait with `false` and a message.

## WaitForRegionToChange

The same wait as `WaitForRegionToChangeSimple`, with an output that tells if the time was over.

**In:** left, top, width, height, timeoutMs, pollIntervalMs

**Out:** timedOut, `true` only when nothing changed in time

**Example.** The automation makes a choice between "no change" and "an error", without a test of `message`.

```csharp
bool changed = screenCapture.WaitForRegionToChange(
    400, 300, 150, 20, 30000, 250, out bool timedOut, out string message);

if (!changed)
{
    if (timedOut)
        Logger.Warn("Status label never changed. The server may be stuck.");
    else
        Logger.Error("Poll aborted: " + message);
}
```

**Limits**

- **`timedOut` is `false` after an error too.** Then the result is also `false`, and `message` has the reason.
- **What counts as a change.** The region is made 8x8 fields small. The wait ends when the
  [hash](#getregionhash) of the region changes, or when the red, green or blue of one field changes by more than 32 (of 255). So a
  light that goes from green to red ends the wait, and so does an animation or a color fade in the region.
- **A small change in a large region can be lost.** Keep the region tight around what must change, or use
  [`CompareRegionToBaseline`](#compareregiontobaseline) when precision matters more than speed.
- A negative `timeoutMs` gives `false` with a message. A `pollIntervalMs` below 1 counts as 1.
- The wait can take longer than `timeoutMs`: by one `pollIntervalMs` and the time of one capture.
- A lock of the computer ends the wait at once: the result and `timedOut` are both `false`.

## CompareRegionToBaselineSimple

Compares a region with a saved picture (the baseline), pixel by pixel, and tells if the difference is small enough.

**In:** left, top, width, height, baselineImagePath, tolerancePercent, the largest part of the pixels that can be different, from 0
to 100

**Out:** actualDifferencePercent, the part of the pixels that is different. `false` without a message: too different. `false` with a
message: an error.

**Example.** The automation checks that the header of a report still looks as it did when a person checked it. An update of the
program can change the layout, the font or the colors without an error.

```csharp
bool matches = screenCapture.CompareRegionToBaselineSimple(
    0, 0, 800, 60, @"C:\baselines\report_header.png",
    2.0, out double actualDifferencePercent, out string message);

if (!matches)
{
    if (message != null)
        Logger.Error("Comparison could not run: " + message);
    else
        Logger.Warn($"Header differs from baseline by {actualDifferencePercent:F1}% (tolerance 2.0%).");
}
```

**Example.** Make the baseline once, in a run that you know is good, with exactly the same coordinates as the comparison.

```csharp
screenCapture.CaptureRegionToFile(0, 0, 800, 60, @"C:\baselines\report_header.png", out _);
```

**Limits**

- **`false` has two meanings.** Without a message, the region is too different. With a message, a real error prevented the
  comparison, and `actualDifferencePercent` is 0: that does not mean "no difference". To get this as an output, use
  [`CompareRegionToBaseline`](#compareregiontobaseline).
- **The baseline must have exactly the size `width` x `height`.** It is not stretched or cut to fit: the result is `false` with a
  message. Make a new baseline when the region has another size for a good reason.
- **It is not an exact comparison, byte for byte.** A small difference in the red, green or blue of a pixel does not count, because
  Windows does not draw text and edges in exactly the same way each time.
- A baseline over 100 MB or 150 megapixels is refused. A path that
  [names a pipe](CoreCapture.md#a-path-that-names-a-pipe) is refused too.
- A `tolerancePercent` below 0 or above 100 gives `false` with a message.
- While Windows is locked, the comparison does not run: `false` with a message.

## CompareRegionToBaseline

The same comparison as `CompareRegionToBaselineSimple`, with an output that tells if the comparison really ran.

**In:** left, top, width, height, baselineImagePath, tolerancePercent, the largest part of the pixels that can be different, from 0
to 100

**Out:** actualDifferencePercent, the part of the pixels that is different; comparisonCompleted, `true` when the comparison ran

**Example.** The automation tells "it ran, and the region is too different" from "it could not run", such as when the baseline is
missing after a new installation.

```csharp
bool matches = screenCapture.CompareRegionToBaseline(
    0, 0, 800, 60, @"C:\baselines\report_header.png", 2.0,
    out double actualDifferencePercent, out bool comparisonCompleted, out string message);

if (!comparisonCompleted)
    throw new InvalidOperationException("Baseline comparison could not run: " + message);
if (!matches)
    Logger.Warn($"Header differs from baseline by {actualDifferencePercent:F1}%.");
```

**Limits**

- **Look at `comparisonCompleted` before you use `actualDifferencePercent`.** After an error it is 0, and that does not mean "no
  difference".
- **The baseline must have exactly the size `width` x `height`.** It is not stretched or cut to fit: `comparisonCompleted` is `false`.
  Make a new baseline when the region has another size for a good reason.
- **It is not an exact comparison, byte for byte.** A small difference in the red, green or blue of a pixel does not count, because
  Windows does not draw text and edges in exactly the same way each time.
- A baseline over 100 MB or 150 megapixels is refused. A path that
  [names a pipe](CoreCapture.md#a-path-that-names-a-pipe) is refused too.
- A `tolerancePercent` below 0 or above 100 gives `false` with a message.
- While Windows is locked, the comparison does not run: the result and `comparisonCompleted` are both `false`.
