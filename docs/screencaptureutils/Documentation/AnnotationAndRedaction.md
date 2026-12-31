# Annotation & Redaction

[Find a method](../../../CrossReference.md#screencaptureutils-annotation--redaction) · [Exact signatures](../README.md#annotation--redaction) · [All pages](README.md)

Mark something in a saved screenshot for a reviewer, or cover for good what must not stay in an audit trail.

> [!WARNING]
> **After `false` from `RedactRegion`, do not send or keep the file.** Usually it is not redacted. Always read the result and `message`.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why.
- **The file itself is changed.** The methods load the picture, change it and overwrite the file. When you still need the original,
  make a copy first and use the path of the copy.
- **Coordinates are pixels of the picture, not of the screen.** (0, 0) is the top-left corner of the saved picture. All other methods of
  this component use absolute screen pixels. The methods here see only a file, and cannot know where on the screen it came from. See
  [Converting screen coordinates to image coordinates](#converting-screen-coordinates-to-image-coordinates).
- **There are three ways to give the color**, and the result is the same for the same color. Take the one that fits where the color
  comes from:
  - `colorRef`: one number, `0x00BBGGRR`, as in MouseUtils (for example `FlashCursorHighlight`). Red is `0x0000FF`.
  - `red`, `green`, `blue`: 0 to 255 each. A number outside that range becomes the nearest one, 0 or 255.
  - `color`: a `System.Drawing.Color`, such as `Color.Red` or any other named or system color.
- In C#, `message` comes before the optional inputs.

**On this page:** [DrawHighlightBox](#drawhighlightbox) · [DrawArrowToPoint](#drawarrowtopoint) · [RedactRegion](#redactregion) · [Converting screen coordinates to image coordinates](#converting-screen-coordinates-to-image-coordinates) · [What can be edited](#what-can-be-edited) · [When the result is `false`](#when-the-result-is-false) · [Network shares](#network-shares) · [Files that can be left](#files-that-can-be-left)

## DrawHighlightBox

Draws the lines of a box on a saved picture, and overwrites the file.

**In:** imagePath, left, top, right, bottom, then the color [lineWidth = 3]. The color is colorRef, **or** red, green, blue,
**or** color.

**Out:** only the result and `message`

**Example.** The screenshot of a bug report gets a red box around the field with the wrong value, so that the reviewer does not have to
guess which one it is.

```csharp
screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\order_form.png", out _);
screenCapture.DrawHighlightBox(@"C:\evidence\order_form.png",
    120, 240, 340, 270,
    System.Drawing.Color.Red, out string message, 4);
```

**Example.** The same box with the two other ways to give the color.

```csharp
screenCapture.DrawHighlightBox(@"C:\evidence\order_form.png", 120, 240, 340, 270, 0x0000FF, out string message);
screenCapture.DrawHighlightBox(@"C:\evidence\order_form.png", 120, 240, 340, 270, 255, 0, 0, out message);
```

**Limits**

- **The file is changed in place.** Make a copy first when you still need the original.
- **Screen coordinates mark the wrong place, usually without an error.** Every box that is inside the picture is a valid one. See
  [Converting screen coordinates to image coordinates](#converting-screen-coordinates-to-image-coordinates).
- **The result is `false`, and the file does not change, when no part of the lines is inside the picture.** A box around the whole
  picture is outside too.
- `right` must be more than `left`, and `bottom` more than `top`. Otherwise the result is `false`. A `lineWidth` below 1 counts as 1.
- **Some files are refused**, such as a link, a file with several pages, a file over 100 MB and a picture over 150 megapixels. A path
  that [names a pipe](CoreCapture.md#a-path-that-names-a-pipe) is refused too. A photo with an EXIF orientation is turned upright
  first, and the metadata and the color profile are not kept. See [What can be edited](#what-can-be-edited).
- **Read `message` when the result is `false`.** Usually the file did not change. In rare cases the new picture is saved, or the old
  one is left under another name: see [When the result is `false`](#when-the-result-is-false). For a file on a server, see
  [Network shares](#network-shares).

## DrawArrowToPoint

Draws an arrow on a saved picture that points at the given place, and overwrites the file.

**In:** imagePath, x, y, then the color [length = 40] [lineWidth = 3]. The color is colorRef, **or** red, green, blue, **or** color.

**Out:** only the result and `message`

**Example.** The automation points at one button. For a small target, a box would leave it open which pixel matters.

```csharp
screenCapture.DrawArrowToPoint(@"C:\evidence\toolbar.png",
    88, 22, System.Drawing.Color.Blue, out string message, 50);
```

**Example.** The same arrow with the two other ways to give the color.

```csharp
screenCapture.DrawArrowToPoint(@"C:\evidence\toolbar.png", 88, 22, 0xFF0000, out string message, length: 50);
screenCapture.DrawArrowToPoint(@"C:\evidence\toolbar.png", 88, 22, 0, 0, 255, out message, length: 50);
```

**Limits**

- **The file is changed in place.** Make a copy first when you still need the original.
- **Screen coordinates mark the wrong place, usually without an error.** Every point that is inside the picture is a valid one. See
  [Converting screen coordinates to image coordinates](#converting-screen-coordinates-to-image-coordinates).
- **The arrow always comes from the upper left, at 45 degrees**, and its tip is exactly on `(x, y)`. You cannot change the direction. Near
  the top-left corner of the picture, the shaft can run off the edge. Leave room around a target that is less than `length` pixels from
  the top or the left, or capture a larger region.
- **The result is `false`, and the file does not change, when no part of the arrow is inside the picture.**
- A `length` or `lineWidth` below 1 counts as 1.
- **Some files are refused**, such as a link, a file with several pages, a file over 100 MB and a picture over 150 megapixels. A path
  that [names a pipe](CoreCapture.md#a-path-that-names-a-pipe) is refused too. A photo with an EXIF orientation is turned upright
  first, and the metadata and the color profile are not kept. See [What can be edited](#what-can-be-edited).
- **Read `message` when the result is `false`.** Usually the file did not change. In rare cases the new picture is saved, or the old
  one is left under another name: see [When the result is `false`](#when-the-result-is-false). For a file on a server, see
  [Network shares](#network-shares).

## RedactRegion

Covers a part of a saved picture with one solid color, and overwrites the file. The pixels under it are gone from the file.

**In:** imagePath, left, top, width, height [colorRef = 0x000000], **or** the same five and red, green, blue, **or** the same five and
color. Without a color, it is black.

**Out:** only the result and `message`. `true`: at least a part of the region was inside the picture, and that part is filled and saved.

**Example.** A screenshot for a support ticket shows an account number that must not leave the building. The automation covers it before
the file is attached anywhere, and **always checks the result**.

```csharp
screenCapture.CaptureWindowToFile(hWnd, @"C:\evidence\account_page.png", out _);
if (!screenCapture.RedactRegion(@"C:\evidence\account_page.png", 200, 150, 180, 24, out string message))
{
    // Do not send or keep this file.
    Logger.Error(message);
}
```

**Example.** The original must be kept in a place that fewer people can open, so the automation redacts a *copy*.

```csharp
System.IO.File.Copy(@"C:\evidence\account_page.png", @"C:\evidence\account_page_redacted.png");
if (!screenCapture.RedactRegion(@"C:\evidence\account_page_redacted.png",
    200, 150, 180, 24, out string message))
{
    // Do not send or keep the copy.
    Logger.Error(message);
}
```

**Example.** Another color than black, in the three ways to give it. Each call does the same.

```csharp
bool byNumber = screenCapture.RedactRegion(path, 200, 150, 180, 24, out string message, 0x808080);
bool byParts = screenCapture.RedactRegion(path, 200, 150, 180, 24, 128, 128, 128, out message);
bool byColor = screenCapture.RedactRegion(path, 200, 150, 180, 24, System.Drawing.Color.Gray, out message);
```

**Why not a blur?** Blurred text and numbers can sometimes be partly read again. A solid color replaces the pixels in the file.

### What redaction does and does not remove

| Place | Removed? |
|---|---|
| The pixels of the region in this file | Yes |
| The thumbnail, EXIF data and comments in this file | Yes |
| Pixels next to the region, in a JPEG | They can keep faint traces of the old text. Take the region 16 pixels larger on each side, or use PNG |
| Copies made earlier, backups, file versions, shadow copies, synchronized folders | No |
| The thumbnail that Windows Explorer stored | No |
| Free disk space where the old file was | Only when Windows uses it again |
| Extra data streams of the file (NTFS) | No |
| The picture on the clipboard | No |

The safest way is not to capture the data: capture a smaller region or another window.

**Limits**

- **After `false`, do not send or keep the file, and read `message`.** Usually it starts with `The file is NOT redacted`. In rare cases it
  says that the redacted picture is saved, but something else went wrong, such as an old picture that is still in the folder. Or it is not
  known if the file is redacted. See [When the result is `false`](#when-the-result-is-false).
- **The file is changed in place.** The original is gone. Make a copy first when you must keep it.
- **`true` does not prove that the right place is covered.** Coordinates are pixels of the picture, and screen coordinates usually cover
  the wrong place without an error. See
  [Converting screen coordinates to image coordinates](#converting-screen-coordinates-to-image-coordinates). Look at a sample of the
  results.
- **When the region is partly outside the picture, only the part inside is filled, and the result is `true`.** When it is fully outside, the
  result is `false`, and nothing is written.
- **Other copies are not touched:** copies made earlier, backups, file versions, shadow copies, synchronized folders, the thumbnail that
  Windows Explorer stored, extra data streams of the file (NTFS), the picture on the clipboard, and free disk space until Windows uses it
  again. See [What redaction does and does not remove](#what-redaction-does-and-does-not-remove).
- **In a JPEG, pixels next to the region can keep faint traces of the old text.** Take the region 16 pixels larger on each side, or use PNG.
- **If the host program is ended during the save, the old picture, not redacted, can stay in the folder** as `~....old.tmp`. The component
  does not delete it later. See [Files that can be left](#files-that-can-be-left).
- `width` and `height` must both be more than 0. Otherwise the result is `false`, and the file is not redacted.
- **Some files are refused**, and are then not redacted: a link, a file with a second name (hard link), a file with several pages or
  frames, a vector picture, a PNG with an orientation, a locked or read-only file, a file over 100 MB, a picture over 150 megapixels, and a
  path that [names a pipe](CoreCapture.md#a-path-that-names-a-pipe). See [What can be edited](#what-can-be-edited).
- A photo with an EXIF orientation is turned upright first, so use the coordinates that a picture viewer shows.
- For a file on a server, see [Network shares](#network-shares).

## Converting screen coordinates to image coordinates

The methods on this page need the place in the picture. When you know the place on the screen, subtract the top-left corner of the
capture: `imageLeft = screenLeft - left` and `imageTop = screenTop - top`, and the same for `right` and `bottom`.

**Example.** The automation captured a region with `CaptureRegionToFile`, and now marks an area of the screen in that file.

```csharp
// The region that was captured:
const int captureLeft = 400, captureTop = 300, captureWidth = 300, captureHeight = 150;
screenCapture.CaptureRegionToFile(captureLeft, captureTop, captureWidth, captureHeight,
    @"C:\evidence\order_total.png", out _);

// Highlight the sub-rectangle at absolute screen (450, 330)-(600, 380) inside that file:
const int screenLeft = 450, screenTop = 330, screenRight = 600, screenBottom = 380;
screenCapture.DrawHighlightBox(
    @"C:\evidence\order_total.png",
    screenLeft - captureLeft, screenTop - captureTop,
    screenRight - captureLeft, screenBottom - captureTop,
    System.Drawing.Color.Red, out string message);
```

**Without the subtraction, the call works and marks or covers the wrong place**, because any rectangle inside the picture is a valid
one. The methods can notice it only when the region or the drawing is fully outside the picture. Then all three return `false`, and
the file does not change. A box around the whole picture is outside too: none of its lines is in the picture.

## What can be edited

One picture per file, with up to 150 megapixels and 100 MB. The methods return `false`, and
the file does not change, for:

- an animated GIF or a TIFF with more than one page (one set of coordinates cannot be right for each page);
- a link, or a file with a second name (hard link): the other name would keep the old picture;
- a vector picture (EMF, WMF);
- a locked or read-only file;
- a PNG with an orientation (see below);
- a path that [names a pipe](CoreCapture.md#a-path-that-names-a-pipe);
- a file whose extension is not `.png`, `.jpg`, `.jpeg`, `.jpe`, `.jfif`, `.bmp`, `.dib`, `.gif`, `.tif` or `.tiff`. A file without an extension is
  saved as PNG.

A photo can be stored turned, with a note (EXIF orientation) that tells viewers to turn it back. It is
turned upright first, so use the coordinates that a picture viewer shows.

A PNG can have such a note too, which is rare. Some viewers obey it and some do not, so the methods refuse the file. Save it
again without the note first. Some older programs write the orientation in a text block of the PNG: that is **not** seen, and the
picture is taken as it is stored.

The saved file has the pixels and the DPI of the old one, and nothing else: no EXIF data, comments, thumbnail or color
profile. It is written to a temporary file in the same folder, which then takes the place of the old
file. So a save that fails does not damage the old file, and its permissions stay the same.

### When the result is `false`

Usually the file did not change. For `RedactRegion`, the message then starts with `The file is NOT redacted`. **Always read the message, and do
not send or keep the file.** In these rare cases the new picture is saved, or it is not known:

| What happened | What is in the folder | The message has |
|---|---|---|
| The old picture could not be deleted, for example because a virus scanner holds it | The new picture, and **the old one** as `~....old.tmp` | The path of the old picture: delete it |
| Another program took the name of the file during the save | The new picture as `~....tmp`. The old one is deleted | The path of the new picture |
| The access rules of the old file could not be put back | The new picture. The old one is deleted | The path of the new picture: check who can open it |
| The connection to a network share was lost during the last step | Not known | The paths to look at. Each can be the old picture |

In the first three cases the message of `RedactRegion` starts with `The redacted picture is saved, but`. In the last one it starts with
`It is not known if the file is redacted`.

A file that another program makes with the same name during the save is never changed. A capture that is saved over an existing file works in
the same way.

For a moment during the save, there is no file with the name of the picture. A program that looks for it at that moment must try again.

### Network shares

This is for `RedactRegion`, `DrawHighlightBox`, `DrawArrowToPoint`, and a capture that is saved over an existing file.

| Your access to the share | Result |
|---|---|
| Full | Works. The new file gets exactly the access rules of the old one |
| Change | Works. The new file is made with the same access rules as the old one, and this is checked before the old one is replaced |
| Change, and the new file has other rules | `false`, and the file does not change |
| Full, and the old rules cannot be put back | `false`, and the new picture **is saved**. The message says that you must check who can open it |

The case with Change can happen when somebody changes the rules during the save, or when a server does not support them. The message says that the
new file does not get the same access rules. Try again, ask for Full access to the share, or work with a copy on a local disk.

The new file still follows the folder: when you remove a person from the folder later, that person cannot open the picture any more. The
owner of the new file is the user who runs the automation.

**A file that was moved in from another folder** can still have the access rules of that folder. A save does not change them, on a share and on a
local disk: people who could not open the picture before cannot open it after. People of the earlier folder keep their access too, so
check the access rules of such a file if they must not see it.

If the old rules cannot be put back after a save on a local disk or with Full access, the result is `false`, and the new picture is saved. The
message has the path, and says `Check who can open this file`. The file then no longer follows its folder.

This was tested with shares of Windows, on one computer. A NAS and Samba are not tested.

### Files that can be left

If the host program is ended during a save, or the connection is lost, one of these files can stay in the folder of the picture:

- `~....old.tmp`: **the old picture, not redacted.** If the picture itself is missing, this can be the only complete copy: give it its name
  back, and redact it again. In a very short moment the new picture has such a name too, so look at the picture before you delete it.
- `~....tmp`: the new picture, or a part of it.
- `*~RF*.TMP`: **the old picture, not redacted**, left by an earlier version of ScreenCaptureUtils, which used these names. Other
  programs use such names too.

The component does not delete them later, because another program can be saving at that moment. To find them, when no automation runs:

```powershell
Get-ChildItem C:\evidence -Recurse -Force -File | Where-Object Name -match '^~[0-9a-f]{32}(\.old)?\.tmp$|~RF.*\.TMP$'
```
