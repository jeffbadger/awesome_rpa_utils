# ScreenCaptureAutomation

A Pega Robot Studio-ready component (`ScreenCaptureUtils`) that captures the
screen, a region, or a window to a file/clipboard, compares captures against a
saved baseline for visual verification, and annotates or redacts saved
screenshots for audit evidence.

Designed to be used alongside MouseUtils
(`MouseAutomation`), not to duplicate it: this component owns
pixels-to-image concerns, MouseUtils owns cursor/input concerns.

- Target frameworks: `net8.0-windows` and `net10.0-windows` (requires `UseWindowsForms` for
  `System.Drawing`/clipboard image support)
- Namespace: `ScreenCaptureAutomation`
- Assembly: `ScreenCaptureAutomation`

**Coordinates are not all in the same space** — Core Capture and Verification &
Comparison methods take **absolute screen pixels** (consistent with MouseUtils);
Annotation & Redaction methods take **image-local pixels** relative to the
saved file's own top-left corner, since they operate on a file already on
disk with no knowledge of where on screen it came from. See
[Notes & Caveats](#notes--caveats) for how to convert between the two.

See the [Documentation](Documentation/README.md) folder for examples and the limits of every method.
To find a method by what it does, start at the [cross-reference](../../CrossReference.md#screencaptureutils).

**Signatures:** [Properties](#properties) · [Core Capture](#core-capture) · [Verification & Comparison](#verification--comparison) · [Annotation & Redaction](#annotation--redaction)

## Constructors

| Constructor | Description |
|---|---|
| `ScreenCaptureUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `ScreenCaptureUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Properties

Example and limits: [Properties](Documentation/Properties.md)

| Property | Type | Description |
|---|---|---|
| `ExcludeCapturesFromClipboardHistory` | `bool` | Keeps the pictures of the `*ToClipboard` methods out of the Windows clipboard history (Win+V) and the cloud clipboard. Default `true`. |

## Methods

### Core Capture

Every capture target (screen, region, window, active window, around-point) has
the same three-method shape: a base method that returns an in-memory image,
a `*ToFile` method, and a `*ToClipboard` method. The base method is the real
implementation; `*ToFile`/`*ToClipboard` are thin wrappers that call it and
then save/copy the result, disposing the image internally. Call the base
method directly only when the automation needs the image itself (e.g. to run
its own pixel processing) — **the caller then owns the returned `Bitmap` and
must `Dispose()` it**, unlike every other method here, which manages its own
images internally.

Examples and limits: [Core Capture](Documentation/CoreCapture.md)

| Method | Signature | Description |
|---|---|---|
| `CaptureAllScreens` | `bool CaptureAllScreens(out Bitmap image, out string message)` | Captures the entire virtual screen (all monitors) to an in-memory image. Caller must `Dispose()` the returned image. Returns True on success; never throws. |
| `CaptureAllScreensToFile` | `bool CaptureAllScreensToFile(string filePath, out string message)` | Captures the entire virtual screen (all monitors) to an image file. Returns True on success; never throws. |
| `CaptureAllScreensToClipboard` | `bool CaptureAllScreensToClipboard(out string message)` | Captures the entire virtual screen and copies it to the clipboard as an image, on an internal thread, whatever the caller's apartment state is. Returns True on success; never throws. |
| `CaptureScreen` | `bool CaptureScreen(int screenIndex, out Bitmap image, out string message)` | Captures a single screen (monitor) by index to an in-memory image, for a multi-monitor session. Caller must `Dispose()` the returned image. Returns True on success; `false` if `screenIndex` is out of range. Never throws. |
| `CaptureScreenToFile` | `bool CaptureScreenToFile(int screenIndex, string filePath, out string message)` | Captures a single screen (monitor) by index to an image file. Returns True on success; `false` if `screenIndex` is out of range. Never throws. |
| `CaptureScreenToClipboard` | `bool CaptureScreenToClipboard(int screenIndex, out string message)` | Captures a single screen (monitor) by index and copies it to the clipboard as an image. Returns True on success; `false` if `screenIndex` is out of range. Never throws. |
| `GetScreenCount` | `bool GetScreenCount(out int count, out string message)` | Reports how many screens (monitors) this session sees, for validating `screenIndex` before calling the methods above. Returns True on success; never throws. |
| `CaptureRegion` | `bool CaptureRegion(int left, int top, int width, int height, out Bitmap image, out string message)` | Captures a specific screen region to an in-memory image. Caller must `Dispose()` the returned image. Returns True on success; never throws. |
| `CaptureRegionToFile` | `bool CaptureRegionToFile(int left, int top, int width, int height, string filePath, out string message)` | Captures a specific screen region to an image file. Returns True on success; never throws. |
| `CaptureRegionToClipboard` | `bool CaptureRegionToClipboard(int left, int top, int width, int height, out string message)` | Captures a specific screen region and copies it to the clipboard as an image. Returns True on success; never throws. |
| `CaptureWindow` | `bool CaptureWindow(IntPtr hWnd, out Bitmap image, out string message)` | Captures a window via `PrintWindow` to an in-memory image — works even if the window is covered by other windows. `hWnd` is meant to come from `WindowUtils`/`DialogUtils`, not to be typed in by hand — see the producer→consumer example below. Caller must `Dispose()` the returned image. Returns True on success; never throws. |
| `CaptureWindowToFile` | `bool CaptureWindowToFile(IntPtr hWnd, string filePath, out string message)` | Captures a window via `PrintWindow` to an image file. Returns True on success; never throws. |
| `CaptureWindowToClipboard` | `bool CaptureWindowToClipboard(IntPtr hWnd, out string message)` | Captures a window via `PrintWindow` and copies it to the clipboard as an image. Returns True on success; never throws. |
| `CaptureActiveWindow` | `bool CaptureActiveWindow(out Bitmap image, out string message)` | Captures the current foreground window to an in-memory image. Caller must `Dispose()` the returned image. Returns True on success; never throws. |
| `CaptureActiveWindowToFile` | `bool CaptureActiveWindowToFile(string filePath, out string message)` | Captures the current foreground window to an image file. Returns True on success; never throws. |
| `CaptureActiveWindowToClipboard` | `bool CaptureActiveWindowToClipboard(out string message)` | Captures the current foreground window and copies it to the clipboard as an image. Returns True on success; never throws. |
| `CaptureAroundPoint` | `bool CaptureAroundPoint(int x, int y, int width, int height, out Bitmap image, out string message)` | Captures a region centered on a point (e.g. `MouseUtils.GetX/GetY`) to an in-memory image. Caller must `Dispose()` the returned image. Returns True on success; never throws. |
| `CaptureAroundPointToFile` | `bool CaptureAroundPointToFile(int x, int y, int width, int height, string filePath, out string message)` | Captures a region centered on a point to an image file. Returns True on success; never throws. |
| `CaptureAroundPointToClipboard` | `bool CaptureAroundPointToClipboard(int x, int y, int width, int height, out string message)` | Captures a region centered on a point and copies it to the clipboard as an image. Returns True on success; never throws. |
| `CaptureStepEvidence` | `bool CaptureStepEvidence(string stepName, string folderPath, out string fullPath, out string message)` | Captures the screen to an auto-named, sequentially-numbered evidence file (`001_StepName_20260826_143201.png`). `fullPath` receives the file path written. Returns True on success; never throws. |

### Verification & Comparison

Examples and limits: [Verification & Comparison](Documentation/VerificationAndComparison.md)

| Method | Signature | Description |
|---|---|---|
| `GetRegionHash` | `bool GetRegionHash(int left, int top, int width, int height, out string hash, out string message)` | Computes a lightweight perceptual hash of a screen region, for cheap "did this change" checks. Returns True on success; never throws. |
| `WaitForRegionToChangeSimple` | `bool WaitForRegionToChangeSimple(int left, int top, int width, int height, int timeoutMs, int pollIntervalMs, out string message)` | Polls a screen region until its appearance changes, or the timeout elapses. `message` is only set if a real failure aborted the poll early. Never throws. |
| `WaitForRegionToChange` | `bool WaitForRegionToChange(int left, int top, int width, int height, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Same, plus a `timedOut` output so the automation can branch on timeout vs. execution failure without a null-message test. Never throws. |
| `CompareRegionToBaselineSimple` | `bool CompareRegionToBaselineSimple(int left, int top, int width, int height, string baselineImagePath, double tolerancePercent, out double actualDifferencePercent, out string message)` | Compares a screen region against a saved baseline image and reports whether the difference is within tolerance. `message` is only set if a real failure (missing baseline, size mismatch) prevented the comparison. Never throws. |
| `CompareRegionToBaseline` | `bool CompareRegionToBaseline(int left, int top, int width, int height, string baselineImagePath, double tolerancePercent, out double actualDifferencePercent, out bool comparisonCompleted, out string message)` | Same, plus a `comparisonCompleted` output so the automation can branch on out-of-tolerance vs. execution failure without a null-message test. Never throws. |

### Annotation & Redaction

All coordinates below are **image-local pixels** — (0, 0) is the saved file's
own top-left corner, not a point on screen. See
[Notes & Caveats](#notes--caveats) if you need to annotate the same spot a
screen/region capture just wrote.

Examples and limits: [Annotation & Redaction](Documentation/AnnotationAndRedaction.md)

| Method | Signature | Description |
|---|---|---|
| `DrawHighlightBox` | `bool DrawHighlightBox(string imagePath, int left, int top, int right, int bottom, int colorRef, out string message, int lineWidth = 3)` | Draws a rectangular highlight box onto a saved screenshot, overwriting it in place. Returns True on success; never throws. |
| `DrawHighlightBox` | `bool DrawHighlightBox(string imagePath, int left, int top, int right, int bottom, int red, int green, int blue, out string message, int lineWidth = 3)` | Same, as RGB color components (0-255 each) instead of a packed colorRef. |
| `DrawHighlightBox` | `bool DrawHighlightBox(string imagePath, int left, int top, int right, int bottom, Color color, out string message, int lineWidth = 3)` | Same, taking a `System.Drawing.Color` (e.g. `Color.Red`, or any named/system color). |
| `DrawArrowToPoint` | `bool DrawArrowToPoint(string imagePath, int x, int y, int colorRef, out string message, int length = 40, int lineWidth = 3)` | Draws an arrow pointing at the given coordinates onto a saved screenshot, overwriting it in place. Returns True on success; never throws. |
| `DrawArrowToPoint` | `bool DrawArrowToPoint(string imagePath, int x, int y, int red, int green, int blue, out string message, int length = 40, int lineWidth = 3)` | Same, as RGB color components (0-255 each) instead of a packed colorRef. |
| `DrawArrowToPoint` | `bool DrawArrowToPoint(string imagePath, int x, int y, Color color, out string message, int length = 40, int lineWidth = 3)` | Same, taking a `System.Drawing.Color`. |
| `RedactRegion` | `bool RedactRegion(string imagePath, int left, int top, int width, int height, out string message, int colorRef = 0x000000)` | Fills a rectangular region of a saved screenshot with a solid color (default black), permanently redacting it in place. Returns True on success; never throws. |
| `RedactRegion` | `bool RedactRegion(string imagePath, int left, int top, int width, int height, int red, int green, int blue, out string message)` | Same, as RGB color components (0-255 each) instead of a packed colorRef. |
| `RedactRegion` | `bool RedactRegion(string imagePath, int left, int top, int width, int height, Color color, out string message)` | Same, taking a `System.Drawing.Color`. |

## Producer → consumer: `WindowUtils`/`DialogUtils` into `CaptureWindowToFile`

`CaptureWindowToFile`'s `hWnd` isn't meant to be typed in by hand — it comes from a
window lookup earlier in the same automation, most often `WindowUtils.FindWindowByTitle`
or a `DialogUtils` find/wait method:

```csharp
IntPtr hWnd = windowUtils.FindWindowByTitle("Order Entry", exactMatch: true);
if (hWnd == IntPtr.Zero)
{
    Logger.Error("Order Entry window not found.");
    return;
}

screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\order_entry.png", out string message);
```

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method: see the list at the end.

- **A named pipe is not a file or a folder.** On Windows, a path can name a
  pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`,
  and already the question if it exists can connect to that program. Each
  method that saves, reads or changes a picture file returns `False` for it,
  and so does `CaptureStepEvidence` for its folder.
- **A locked computer gives no screen picture.** Screen, region, around-point, evidence, hash, wait, comparison and active-window
  methods return `false` with "The screen is locked.". `CaptureWindow` with a window handle still works, because it shows the window
  itself. The check is best effort: a picture taken in the moment of locking or unlocking can still show the lock screen.
- **Every method returns `bool` with an `out string message`** instead of throwing —
  bad dimensions, an invalid file path, a missing image file, and Win32 failures
  (`GetWindowRect`/`PrintWindow`) are all reported this way, with `message` set to a
  human-readable reason whenever the method returns `false`. Only the waits and the comparisons can also
  return `false` without a message, as a normal answer: `WaitForRegionToChange*` when nothing changed in
  time, and `CompareRegionToBaseline*` when the region is too different.
- **The base `Capture*` methods (`CaptureAllScreens`, `CaptureScreen`, `CaptureRegion`,
  `CaptureWindow`, `CaptureActiveWindow`, `CaptureAroundPoint`) hand ownership of the
  returned `Bitmap` to the caller** — unlike every `*ToFile`/`*ToClipboard` method,
  which captures, uses, and disposes its own image internally. Wrap the result in a
  `using` block (or call `image.Dispose()` when done) to avoid leaking GDI handles;
  only call these directly when the automation needs the image itself, e.g. custom
  pixel processing before deciding whether/where to save it.
- **Annotation coordinates are relative to the saved image, not the screen.**
  If you captured a region with `CaptureRegionToFile(left, top, width, height, ...)`
  and want to annotate the same absolute spot in the saved file, subtract the
  capture's own origin first: `imageLeft = screenLeft - left`, `imageTop = screenTop - top`
  (and likewise for `right`/`bottom`). Passing the original screen coordinates
  straight into `DrawHighlightBox`/`DrawArrowToPoint`/`RedactRegion` silently
  annotates the wrong spot instead of failing, since any in-bounds rectangle is
  a valid one. The methods can only notice it when the region or the drawing is fully outside the
  picture: then they return `false`.
- **A capture holds everything that is there**: a screen or region capture also shows notifications and other
  programs, and the active window can change in the moment before `CaptureActiveWindow*`. Windows can give the handle
  of a closed window to a new one, so look up `hWnd` shortly before `CaptureWindow`.
- **`RedactRegion` returns `true` only when it filled something.** Partly outside the picture: the part inside is
  filled. Fully outside: `false`, and nothing is written. After `false`, do not send or keep the file, and read the message. Usually it
  says that the file is NOT redacted. In rare cases it says that the redacted picture is saved, but something else went wrong, or that it
  is not known if the file is redacted: see
  [When the result is `false`](Documentation/AnnotationAndRedaction.md#when-the-result-is-false).
- **`RedactRegion` changes only the file that you give it.** It uses a solid opaque fill rather than a blur, deliberately:
  blurred text/numbers can sometimes be partially reconstructed. The saved file has no pixel of
  the region any more, and no thumbnail, EXIF data or comments of the old file. **Other copies are not touched**
  (backups, shadow copies, the thumbnail cache of Explorer, the clipboard, free disk space): see
  [What redaction does and does not remove](Documentation/AnnotationAndRedaction.md#what-redaction-does-and-does-not-remove).
- **Files are written where the path says.** Missing folders are created; a relative path starts at the current
  folder of the host program; a `\\server\share` path connects to that server with the user's account. Do not build a path
  from data that you do not trust. (The step name of `CaptureStepEvidence` is safe: it cannot leave the folder.)
- **The extension decides the format**, and an unknown extension gives `false`, also for the annotation methods. A path without an
  extension is saved as PNG. The list is in [Saving a picture to a file](Documentation/CoreCapture.md#saving-a-picture-to-a-file).
- **Every save goes to a temporary file first**, which then takes the place of the old one. A save that fails leaves the old file as it
  was. The new file keeps the access rules of the old one exactly. If they cannot be put back, the method returns `false`, the new picture
  is saved, and the message says that you must check who can open the file.
- **A network share with Change access is enough** to save over a file, if the server gives the new file exactly the same access rules
  as the old one. If not, the method returns `false` and the file does not change. Tested with Windows shares, not with a NAS or
  Samba. See [Network shares](Documentation/AnnotationAndRedaction.md#network-shares).
- **During a save, the old picture has the name `~....old.tmp` for a moment, and there is no file with the real name.** If the host program
  is ended at that moment, or the old picture cannot be deleted, it stays in the folder. See
  [Files that can be left](Documentation/AnnotationAndRedaction.md#files-that-can-be-left).
- **Members with their own limits.** Read them before you use the member:
  - Properties: [`ExcludeCapturesFromClipboardHistory`](Documentation/Properties.md#excludecapturesfromclipboardhistory)
  - Core Capture: [`CaptureAllScreens`](Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard), [`CaptureAllScreensToFile`](Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard), [`CaptureAllScreensToClipboard`](Documentation/CoreCapture.md#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard), [`CaptureScreen`](Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard), [`CaptureScreenToFile`](Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard), [`CaptureScreenToClipboard`](Documentation/CoreCapture.md#capturescreen-capturescreentofile-capturescreentoclipboard), [`GetScreenCount`](Documentation/CoreCapture.md#getscreencount), [`CaptureRegion`](Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard), [`CaptureRegionToFile`](Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard), [`CaptureRegionToClipboard`](Documentation/CoreCapture.md#captureregion-captureregiontofile-captureregiontoclipboard), [`CaptureWindow`](Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard), [`CaptureWindowToFile`](Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard), [`CaptureWindowToClipboard`](Documentation/CoreCapture.md#capturewindow-capturewindowtofile-capturewindowtoclipboard), [`CaptureActiveWindow`](Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard), [`CaptureActiveWindowToFile`](Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard), [`CaptureActiveWindowToClipboard`](Documentation/CoreCapture.md#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard), [`CaptureAroundPoint`](Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard), [`CaptureAroundPointToFile`](Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard), [`CaptureAroundPointToClipboard`](Documentation/CoreCapture.md#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard), [`CaptureStepEvidence`](Documentation/CoreCapture.md#capturestepevidence)
  - Verification & Comparison: [`GetRegionHash`](Documentation/VerificationAndComparison.md#getregionhash), [`WaitForRegionToChangeSimple`](Documentation/VerificationAndComparison.md#waitforregiontochangesimple), [`WaitForRegionToChange`](Documentation/VerificationAndComparison.md#waitforregiontochange), [`CompareRegionToBaselineSimple`](Documentation/VerificationAndComparison.md#compareregiontobaselinesimple), [`CompareRegionToBaseline`](Documentation/VerificationAndComparison.md#compareregiontobaseline)
  - Annotation & Redaction: [`DrawHighlightBox`](Documentation/AnnotationAndRedaction.md#drawhighlightbox), [`DrawArrowToPoint`](Documentation/AnnotationAndRedaction.md#drawarrowtopoint), [`RedactRegion`](Documentation/AnnotationAndRedaction.md#redactregion)
