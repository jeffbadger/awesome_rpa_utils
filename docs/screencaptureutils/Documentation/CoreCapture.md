# Core Capture

[Find a method](../../../CrossReference.md#screencaptureutils-core-capture) · [Exact signatures](../README.md#core-capture) · [All pages](README.md)

Take a picture of the screen, a region or a window, as a file, on the clipboard, or in memory. This is the starting point
for every audit trail, visual check and annotated screenshot.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- All coordinates are **absolute screen pixels**, over all monitors, as in MouseUtils.
- Each target has three methods: `...ToFile` saves the picture, `...ToClipboard` copies it, and the one without an ending
  gives you the picture itself. Most automations need only the first two. For the third, see
  [Getting the image directly](#getting-the-image-directly).
- **A picture shows everything that is there**, also notifications and other programs. Capture only what you need.
- **While Windows is locked, only `CaptureWindow`, `CaptureWindowToFile` and `CaptureWindowToClipboard` make a picture.** The
  other captures return `false`. See [A locked computer](#a-locked-computer).

**On this page:** [CaptureAllScreens, CaptureAllScreensToFile, CaptureAllScreensToClipboard](#captureallscreens-captureallscreenstofile-captureallscreenstoclipboard) · [CaptureScreen, CaptureScreenToFile, CaptureScreenToClipboard](#capturescreen-capturescreentofile-capturescreentoclipboard) · [GetScreenCount](#getscreencount) · [CaptureRegion, CaptureRegionToFile, CaptureRegionToClipboard](#captureregion-captureregiontofile-captureregiontoclipboard) · [CaptureWindow, CaptureWindowToFile, CaptureWindowToClipboard](#capturewindow-capturewindowtofile-capturewindowtoclipboard) · [CaptureActiveWindow, CaptureActiveWindowToFile, CaptureActiveWindowToClipboard](#captureactivewindow-captureactivewindowtofile-captureactivewindowtoclipboard) · [CaptureAroundPoint, CaptureAroundPointToFile, CaptureAroundPointToClipboard](#capturearoundpoint-capturearoundpointtofile-capturearoundpointtoclipboard) · [CaptureStepEvidence](#capturestepevidence) · [Saving a picture to a file](#saving-a-picture-to-a-file) · [Copying to the clipboard](#copying-to-the-clipboard) · [Getting the image directly](#getting-the-image-directly) · [A locked computer](#a-locked-computer) · [A path that names a pipe](#a-path-that-names-a-pipe)

## CaptureAllScreens, CaptureAllScreensToFile, CaptureAllScreensToClipboard

- `CaptureAllScreens`: Captures all monitors as one picture in memory. You must dispose it.
- `CaptureAllScreensToFile`: Captures all monitors as one picture and saves it to a file.
- `CaptureAllScreensToClipboard`: Captures all monitors as one picture and copies it to the clipboard.

**In:** filePath (only `CaptureAllScreensToFile`)

**Out:** image (only `CaptureAllScreens`)

**Example.** At the start of a run, before anything has been clicked, the automation saves what the desktop looks like.

```csharp
screenCapture.CaptureAllScreensToFile(@"C:\evidence\run_start.png", out string message);
```

**Example.** A support ticket needs a screenshot pasted directly into its text, and not attached as a file.

```csharp
if (screenCapture.CaptureAllScreensToClipboard(out string message))
    Logger.Info("Screenshot copied to clipboard. Paste it into the ticket.");
else
    Logger.Warn("Could not copy to clipboard: " + message);
```

**Example.** The automation needs only the size of the whole desktop picture.

```csharp
if (screenCapture.CaptureAllScreens(out Bitmap image, out string message))
{
    using (image)
        Logger.Info($"The desktop is {image.Width}x{image.Height} pixels.");
}
```

**Limits**

- The picture shows everything that is on the screens, also notifications and other programs. For less, use
  `CaptureWindowToFile` or `CaptureRegionToFile`.
- While Windows is locked, the result is `false`. See [A locked computer](#a-locked-computer).
- `CaptureAllScreens`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureAllScreensToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureAllScreensToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file,
  in rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureAllScreensToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureAllScreensToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## CaptureScreen, CaptureScreenToFile, CaptureScreenToClipboard

- `CaptureScreen`: Captures one monitor as a picture in memory. You must dispose it.
- `CaptureScreenToFile`: Captures one monitor and saves the picture to a file.
- `CaptureScreenToClipboard`: Captures one monitor and copies the picture to the clipboard.

**In:** screenIndex, from 0 to the number of monitors minus 1; filePath (only `CaptureScreenToFile`)

**Out:** image (only `CaptureScreen`)

**Example.** A workstation runs one application on each monitor. The evidence of each monitor must be its own file, and not a
part that is cut out of a picture of all monitors.

```csharp
screenCapture.GetScreenCount(out int screenCount, out _);
for (int i = 0; i < screenCount; i++)
{
    screenCapture.CaptureScreenToFile(i, $@"C:\evidence\monitor_{i}.png", out string message);
}
```

**Example.** The automation was made on a computer with two monitors. It checks first if this session has the second one.

```csharp
int screenIndex = 1; // the second monitor in the list of Windows, supplied by the automation
screenCapture.GetScreenCount(out int screenCount, out _);
if (screenIndex >= screenCount)
{
    Logger.Warn($"Expected monitor {screenIndex}, but this session only has {screenCount}.");
    return;
}
screenCapture.CaptureScreenToFile(screenIndex, @"C:\evidence\target_monitor.png", out string message);
```

**Example.** One monitor on the clipboard, and one in memory to look at its size.

```csharp
if (!screenCapture.CaptureScreenToClipboard(0, out string message))
    Logger.Warn("Could not copy the monitor: " + message);

if (screenCapture.CaptureScreen(0, out Bitmap image, out message))
{
    using (image)
        Logger.Info($"Monitor 0 is {image.Width}x{image.Height} pixels.");
}
```

**Limits**

- **`screenIndex` is not a position from left to right.** It counts from 0 in the order in which Windows and .NET list the
  monitors, whatever that order is. So index 0 is not always the left monitor. The component does not tell you where a monitor
  is: to find "the leftmost one", you need another way.
- An index that does not exist gives `false`, and `message` explains it. Do not expect that each session has as many monitors as
  the computer where you made the automation: call [`GetScreenCount`](#getscreencount) first.
- The picture shows everything that is on the monitor, also notifications and other programs.
- While Windows is locked, the result is `false`. See [A locked computer](#a-locked-computer).
- `CaptureScreen`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureScreenToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureScreenToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file, in
  rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureScreenToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureScreenToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## GetScreenCount

Tells how many monitors this session has, so that you can check a `screenIndex` before you use it.

**In:** nothing

**Out:** count, at least 1

**Example.** The automation logs which numbers it can use as `screenIndex`.

```csharp
if (screenCapture.GetScreenCount(out int count, out string message))
    Logger.Info($"Valid screen indexes: 0 to {count - 1}");
```

**Limits**

- It gives only the number of monitors. It does not tell where each one is, and the index is not a position from left to right.

## CaptureRegion, CaptureRegionToFile, CaptureRegionToClipboard

- `CaptureRegion`: Captures a part of the screen as a picture in memory. You must dispose it.
- `CaptureRegionToFile`: Captures a part of the screen and saves the picture to a file.
- `CaptureRegionToClipboard`: Captures a part of the screen and copies the picture to the clipboard.

**In:** left, top, width, height; filePath (only `CaptureRegionToFile`)

**Out:** image (only `CaptureRegion`)

**Example.** A bug report needs only the toolbar of an application, not the whole desktop.

```csharp
screenCapture.CaptureRegionToFile(0, 0, 1920, 80, @"C:\evidence\toolbar.png", out string message);
```

**Example.** The same toolbar, to paste into a chat.

```csharp
if (!screenCapture.CaptureRegionToClipboard(0, 0, 1920, 80, out string message))
    Logger.Warn("Could not copy the toolbar: " + message);
```

An example of `CaptureRegion` is in [Getting the image directly](#getting-the-image-directly).

**Limits**

- `width` and `height` must both be more than 0. Otherwise the result is `false`.
- **A region that is fully outside all monitors gives `false`**, and not a black picture. That happens after a typing error in a
  coordinate, or when a monitor was disconnected after the automation was made. So read the result and `message`, and do not
  assume that the file is a real capture.
- **A region that is partly outside is allowed.** The part outside the screen is black, and on the clipboard it is light gray.
- The picture shows everything that is in the region, also notifications and other programs.
- While Windows is locked, the result is `false`. See [A locked computer](#a-locked-computer).
- `CaptureRegion`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureRegionToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureRegionToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file, in
  rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureRegionToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureRegionToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## CaptureWindow, CaptureWindowToFile, CaptureWindowToClipboard

- `CaptureWindow`: Captures one window as a picture in memory, also when other windows cover it. You must dispose it.
- `CaptureWindowToFile`: Captures one window, also when other windows cover it, and saves the picture to a file.
- `CaptureWindowToClipboard`: Captures one window, also when other windows cover it, and copies the picture to the clipboard.

**In:** hWnd, the handle of the window; filePath (only `CaptureWindowToFile`)

**Out:** image (only `CaptureWindow`)

**Example.** The automation saves one application window as evidence, also when another window is on top of it. This is the
most common capture in an RPA script. You do not type `hWnd` in: it comes from WindowUtils or DialogUtils.

```csharp
IntPtr hWnd = windowUtils.FindWindowByTitle("Order Entry", exactMatch: true);
if (hWnd == IntPtr.Zero)
{
    Logger.Error("Order Entry window not found.");
    return;
}

screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\order_entry.png", out string message);
```

**Example.** The window can be minimized. The automation restores it first, with WindowUtils.

```csharp
if (windowUtils.IsWindowMinimized(hWnd) &&
    !windowUtils.TrySetWindowState(hWnd, ShowWindowCommand.Restore, 2000, out string restoreMessage))
{
    Logger.Error("Could not restore the window: " + restoreMessage);
    return;
}

if (!screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\order_entry.png", out string message))
    Logger.Error("Evidence capture failed: " + message);
```

**Example.** The automation must not change the desktop, so it skips a minimized window.

```csharp
if (!screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\order_entry.png", out string message))
{
    if (message.Contains("minimized"))
        Logger.Warn("Skipped evidence capture: window was minimized.");
    else
        Logger.Error("Evidence capture failed: " + message);
}
```

**Example.** One window on the clipboard, and one in memory to look at its size.

```csharp
if (!screenCapture.CaptureWindowToClipboard(hWnd, out string message))
    Logger.Warn("Could not copy the window: " + message);

if (screenCapture.CaptureWindow(hWnd, out Bitmap image, out message))
{
    using (image)
        Logger.Info($"The window is {image.Width}x{image.Height} pixels.");
}
```

**Limits**

- **A minimized window gives `false`.** Windows (`PrintWindow`) can give an old or a black picture for it without an error, and that
  would pass as good evidence. Restore the window first with
  [`TrySetWindowState`](../../windowutils/Documentation/StateAndGeometry.md#trysetwindowstate) of WindowUtils and
  `ShowWindowCommand.Restore`. Do that only when the window is minimized: on a maximized window, it ends the maximized state.
- **`true` does not prove that the picture shows the content.** Windows that use the whole screen exclusively, or that protect
  their content, can still come out black. Most modern windows (DirectComposition, DirectX) are drawn correctly.
- **Look up the handle shortly before the capture.** After a window closes, Windows can give its handle to a new window, and the
  capture then shows that one.
- It also works while Windows is locked, because it shows the window itself. See [A locked computer](#a-locked-computer).
- `CaptureWindow`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureWindowToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureWindowToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file, in
  rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureWindowToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureWindowToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## CaptureActiveWindow, CaptureActiveWindowToFile, CaptureActiveWindowToClipboard

- `CaptureActiveWindow`: Captures the window that is active now, as a picture in memory. You must dispose it.
- `CaptureActiveWindowToFile`: Captures the window that is active now, and saves the picture to a file.
- `CaptureActiveWindowToClipboard`: Captures the window that is active now, and copies the picture to the clipboard.

**In:** filePath (only `CaptureActiveWindowToFile`)

**Out:** image (only `CaptureActiveWindow`)

**Example.** After an error, the automation saves what was on top at that moment. It needs no handle for that.

```csharp
try
{
    // ... robot steps ...
}
catch (Exception)
{
    screenCapture.CaptureActiveWindowToFile(@"C:\evidence\failure_context.png", out _);
    throw;
}
```

**Example.** The active window on the clipboard, and in memory to look at its size.

```csharp
if (!screenCapture.CaptureActiveWindowToClipboard(out string message))
    Logger.Warn("Could not copy the active window: " + message);

if (screenCapture.CaptureActiveWindow(out Bitmap image, out message))
{
    using (image)
        Logger.Info($"The active window is {image.Width}x{image.Height} pixels.");
}
```

**Limits**

- **The active window can change in the moment before the capture**, for example when a chat message or a sign-in window comes to
  the front. When it matters which window is in the picture, use `CaptureWindowToFile`.
- The result is `false` when no window is active, and when the active window is minimized: Windows can give an old or a black
  picture for a minimized window without an error. To restore a window, see
  [`CaptureWindow`](#capturewindow-capturewindowtofile-capturewindowtoclipboard).
- **`true` does not prove that the picture shows the content.** Windows that use the whole screen exclusively, or that protect
  their content, can still come out black.
- While Windows is locked, the result is `false`. See [A locked computer](#a-locked-computer).
- `CaptureActiveWindow`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureActiveWindowToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureActiveWindowToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file,
  in rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureActiveWindowToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureActiveWindowToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## CaptureAroundPoint, CaptureAroundPointToFile, CaptureAroundPointToClipboard

- `CaptureAroundPoint`: Captures a part of the screen with a point in its center, as a picture in memory. You must dispose it.
- `CaptureAroundPointToFile`: Captures a part of the screen with a point in its center, and saves the picture to a file.
- `CaptureAroundPointToClipboard`: Captures a part of the screen with a point in its center, and copies the picture to the
  clipboard.

**In:** x, y, the center; width, height; filePath (only `CaptureAroundPointToFile`)

**Out:** image (only `CaptureAroundPoint`)

**Example.** After a click, the automation saves a small picture of the place where it clicked. That is cheaper than a picture of
the whole window, when only the clicked control matters.

```csharp
mouse.LeftClickAt(saveButtonX, saveButtonY, out _);
mouse.GetX(out int x, out _);
mouse.GetY(out int y, out _);
screenCapture.CaptureAroundPointToFile(x, y, 200, 100, @"C:\evidence\click_target.png", out string message);
```

**Example.** The same place on the clipboard, and in memory to read the color in its center.

```csharp
if (!screenCapture.CaptureAroundPointToClipboard(x, y, 200, 100, out string message))
    Logger.Warn("Could not copy the picture: " + message);

if (screenCapture.CaptureAroundPoint(x, y, 200, 100, out Bitmap image, out message))
{
    using (image)
        Logger.Info($"Color at the point: 0x{image.GetPixel(100, 50).ToArgb():X8}");
}
```

**Limits**

- `width` and `height` must both be more than 0. Otherwise the result is `false`.
- **A region that is fully outside all monitors gives `false`**, and not a black picture.
- **A region that is partly outside is allowed**, such as around a point near the edge of the screen. The part outside is
  black, and on the clipboard it is light gray.
- The picture shows everything that is in the region, also notifications and other programs.
- While Windows is locked, the result is `false`. See [A locked computer](#a-locked-computer).
- `CaptureAroundPoint`: **You own the picture and must dispose it**, for example with `using`. Otherwise Windows graphics
  handles leak. See [Getting the image directly](#getting-the-image-directly).
- `CaptureAroundPointToFile`: **An existing file is replaced.** The extension decides the format, and an unknown one gives
  `false`. The file is written where the path says, so do not build the path from data that you do not trust. A path that
  names a pipe is refused.
- `CaptureAroundPointToFile`: **Read `message` when the result is `false`.** Usually nothing is saved. When it replaces a file,
  in rare cases the new picture is saved, or the old one is left under another name. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- `CaptureAroundPointToClipboard`: Waits at most 20 seconds for the clipboard, and then returns `false`. The picture is not
  copied later, but the clipboard can be empty then.
- `CaptureAroundPointToClipboard`: Every program can read the picture until the clipboard is replaced. It stays out of Win+V and
  the cloud clipboard, unless you change
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory). See
  [Copying to the clipboard](#copying-to-the-clipboard).

## CaptureStepEvidence

Captures all monitors to a PNG file whose name has a number, the name of the step and the time.

**In:** stepName, folderPath

**Out:** fullPath, the path of the file that was written

**Example.** This is the most common pattern for evidence: one screenshot for each step. A reviewer sorts the folder by name, and
sees the run in the right order.

```csharp
screenCapture.CaptureStepEvidence("LoggedIn", @"C:\evidence\run_20260917", out string path1, out _);
// ... do work ...
screenCapture.CaptureStepEvidence("OrderSubmitted", @"C:\evidence\run_20260917", out string path2, out _);
// Produces, e.g.: 001_LoggedIn_20260917_090512.png, 002_OrderSubmitted_20260917_090533.png
```

**Limits**

- **The picture shows all screens, with notifications and every other program that is open.** For less, use
  `CaptureWindowToFile` or `CaptureRegionToFile`.
- **The number belongs to the component instance.** It starts at `001` when the automation makes a new instance, and that is
  usually once for each run. When you use one instance for several runs, the numbers go on.
- **An existing file is never overwritten.** When the name is used, such as by a second robot that saves the same step in the same
  folder in the same second, the file gets `_2`, `_3` and so on before `.png`. After 1,000 names that are all used, the result is
  `false`. Use `fullPath`, and do not build the name yourself.
- In `stepName`, spaces and characters that a file name cannot have become `_`, and only the first 60 characters are used. The step
  name is safe: it cannot leave the folder.
- **The folder is not safe in that way.** It is created if it does not exist, and the file is written where the path says. Do not
  build it from data that you do not trust. A path that names a pipe is refused. See
  [Saving a picture to a file](#saving-a-picture-to-a-file).
- While Windows is locked, the result is `false`, and no picture is written. See [A locked computer](#a-locked-computer).

## Saving a picture to a file

This is for every `...ToFile` method. The rules for the path are also for the folder of `CaptureStepEvidence`.

**The extension decides the format:** `.png`, `.jpg`/`.jpeg`/`.jpe`/`.jfif`, `.bmp`/`.dib`, `.gif` or `.tif`/`.tiff`.

- A path without an extension is saved as PNG.
- Another extension, such as `.webp`, gives `false`, and nothing is written.
- What follows the last dot of the name is the extension: `report 1.2` has the extension `.2`.

**Files are written where the path says.**

- Missing folders are created.
- A relative path starts at the current folder of the host program.
- A `\\server\share` path connects to that server with the user's account.
- Do not build a path from data that you do not trust.
- A path that names a pipe is refused: see [A path that names a pipe](#a-path-that-names-a-pipe).

**An existing file is replaced.** The new picture goes to a temporary file first (`~....tmp` in the same folder), which then takes the
place of the old one.

- A save that fails leaves the old file as it was. Without the right to delete the old file, Windows refuses the last step. Then the
  method returns `false`.
- The new file keeps the access rules of the old one exactly, also when the file was moved in from another folder. If they cannot be put
  back, the method returns `false`, **the new picture is saved**, and the message says that you must check who can open the file.
- On a network share, Change access is enough if the server gives the new file exactly the same access rules as the old one. If not, the
  method returns `false`, and the file does not change. See [Network shares](AnnotationAndRedaction.md#network-shares).
- **The old picture gets the name `~....old.tmp` for a moment, and is then deleted.** In that moment there is no file with the real name.
  If another program makes one, it is not changed: the method returns `false`, and the message has the path of the new picture. If the old
  picture cannot be deleted, the method returns `false`, and the message has its path.
- If the host program is ended at that moment, the old picture stays in the folder, and the real name can be missing. See
  [Files that can be left](AnnotationAndRedaction.md#files-that-can-be-left).

All results of `false`, with what is in the folder then, are in
[When the result is `false`](AnnotationAndRedaction.md#when-the-result-is-false).

## Copying to the clipboard

This is for every `...ToClipboard` method.

- **You do not need an STA thread.** The copy runs on an internal thread, so it works the same for each apartment state of the
  calling thread. The clipboard of Windows Forms itself needs an STA thread.
- **The time limit is 20 seconds.** When the clipboard does not answer in that time, the method returns `false`. The picture is not
  copied later, and the clipboard can be empty then.
- **The clipboard gets a standard picture (`CF_DIB`)**, from which Windows makes the other picture formats. It cannot be
  transparent: a part of a region beside the screen is light gray.
- **The picture stays out of Win+V and the cloud clipboard**, unless you set
  [`ExcludeCapturesFromClipboardHistory`](Properties.md#excludecapturesfromclipboardhistory) to `false`. Every program can still read
  the clipboard until it is replaced.

## Getting the image directly

Each `...ToFile` and `...ToClipboard` method calls the method without an ending, uses the picture and disposes it. Call that
method yourself only when the automation needs the picture itself: `CaptureAllScreens`, `CaptureScreen`, `CaptureRegion`,
`CaptureWindow`, `CaptureActiveWindow` or `CaptureAroundPoint`.

**Unlike with every other method of this component, you then own the `Bitmap` and must dispose it.** Put it in a `using` block, or call
`image.Dispose()` when you are done. Otherwise Windows graphics (GDI) handles leak. When the result is `false`, there is no picture.

**Example.** The automation calculates something from a screenshot, such as an average brightness or its own color rule, which
`GetRegionHash` and `CompareRegionToBaseline` do not offer. It does not have to write a temporary file and read it back.

```csharp
if (!screenCapture.CaptureRegion(0, 0, 200, 50, out Bitmap region, out string message))
{
    Logger.Error("Capture failed: " + message);
    return;
}

using (region)
{
    // Inspect the pixels directly, e.g.:
    System.Drawing.Color topLeft = region.GetPixel(0, 0);
    Logger.Info($"Top-left pixel: 0x{topLeft.ToArgb():X8}");
}
```

## A locked computer

While Windows is locked, each screen, region, around-point, evidence and active-window capture returns `false` with
"The screen is locked.", and writes no picture. `CaptureWindow`, `CaptureWindowToFile` and `CaptureWindowToClipboard` still work,
because they show the window itself. The check is best effort: a picture taken in the moment of locking or unlocking can still show
the lock screen.

## A path that names a pipe

On Windows, a named pipe is not a file or a folder. A path can name a pipe of another program, such as `\\.\pipe\name` or
`\\server\pipe\name`, and already the question if it exists can connect to that program. Each method that saves, reads or
changes a picture file returns `false` for it, and so does `CaptureStepEvidence` for its folder.
