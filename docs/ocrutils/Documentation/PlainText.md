# Plain Text

[Find a method](../../../CrossReference.md#ocrutils-regionimage-to-plain-text) · [Exact signatures](../README.md#regionimage-to-plain-text) · [All pages](README.md)

Read the text of a part of the screen, or of a picture file, as one text.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why, also for a bad width or height, a missing image
  file or a missing OCR language pack. The methods never throw. Some examples skip `message` with `out _`.
- **The result can contain all visible text in the region or the picture, including names, account numbers and messages.**
  Read only the smallest region you need. Do not log the recognized text.
- `true` with an empty text means that no text was recognized.

**On this page:** [GetTextFromRegion](#gettextfromregion) · [GetTextFromImageFile](#gettextfromimagefile) · [Size limits](#size-limits) · [A locked computer](#a-locked-computer)

## GetTextFromRegion

Reads the text in a region of the screen.

**In:** left, top, width, height [languageTag = null]

**Out:** text

**Example.** The automation reads the status line of a program. The second call reads the same region in French.

```csharp
ocr.GetTextFromRegion(left: 100, top: 200, width: 400, height: 80, out string text, out _);
ocr.GetTextFromRegion(100, 200, 400, 80, out string frenchText, out _, languageTag: "fr-FR");
```

**Limits**

- **The text can contain names, account numbers and messages.** Read only the smallest region you need, and do not log the
  text.
- While the screen is locked, the result is `false` with the message `The screen is locked.`. This is best effort: see
  [A locked computer](#a-locked-computer).
- A region can have at most 50 megapixels, and each side has a limit too: see [Size limits](#size-limits).
- `width` and `height` must be more than 0. Otherwise the result is `false`.
- A region that is completely outside the screen gives `false`. Of a region that is partly outside, the part outside is
  read as black: the result is `true`, with only the text that is on the screen.
- On a screen with scaling, a process that is not DPI-aware can read the wrong place. When the text looks shifted or cut
  off, check [`MouseUtils.IsProcessDpiAware`](../../mouseutils/Documentation/DpiAndPhysicalCoordinates.md#isprocessdpiaware).
- The OCR language pack of `languageTag` must be installed. Without `languageTag`, Windows uses the languages of the user's
  profile. If the pack is missing, or if the tag is not valid (such as `en_US` with an underscore), the result is `false`,
  and `message` says so. See [Language](Language.md).

## GetTextFromImageFile

Reads the text in a picture file. It also works on a locked computer.

**In:** filePath [languageTag = null]

**Out:** text

**Example.** The automation reads the text of a screenshot that it saved before.

```csharp
if (!ocr.GetTextFromImageFile(@"C:\evidence\001_ConfirmationScreen.png", out string text, out string message))
{
    Logger.Warn($"OCR failed: {message}");
}
```

The method reads the file into memory first and does not keep it open, so the file is not locked during the recognition.

**Limits**

- **Use a trusted file path.** A path on another computer (`\\server\share\a.png`) can make Windows sign in there with the
  account of the automation just to check whether the file exists. Do not take a path from data that you do not trust.
- **A named pipe is not a file.** A path can name a pipe of another program, such as `\\.\pipe\name` or
  `\\server\pipe\name`, and Windows can connect to that program as soon as something asks for the file. The result is
  `false` for such a path.
- **Check the source file.** A damaged or cut-off PNG, JPEG or GIF can return `true` with only part of the text or no text at
  all.
- **The text can contain names, account numbers and messages.** Do not log it.
- The file must be a PNG, JPEG, BMP, GIF or TIFF. Its content counts, not its name. Other types, such as WMF and EMF, are
  refused.
- Of a file with several pages or frames, only the first one is read, and nothing says that there are more.
- **Transparent pictures.** OcrUtils puts dark content on white and light content on black. It chooses one background for the
  whole picture, so it can miss some text if you mix dark and light letters.
- You get only the text, not the places of the words. No method gives positions for a picture file.
- A file can have at most 100 MB and a picture at most 50 megapixels, and each side has a limit too: see
  [Size limits](#size-limits).
- A file that does not exist gives `false`.
- The OCR language pack of `languageTag` must be installed. Without `languageTag`, Windows uses the languages of the user's
  profile. If the pack is missing, or if the tag is not valid (such as `en_US` with an underscore), the result is `false`,
  and `message` says so. See [Language](Language.md).

## Size limits

These limits are for every method that reads a region or a file, also on the other pages.

| What | Limit |
|---|---|
| Size of a file | 100 MB |
| Pixels of a picture or a region | 50 megapixels. An A4 page at 600 dpi has about 35 megapixels, so it fits |
| Width and height | The largest size that the OCR of Windows takes: 10,000 pixels on Windows 11 |

Above a limit, the method returns `false`, and `message` has the limit. For a picture or a region that is too large, it also has
the size. Nothing is made smaller.

**There is no time limit for the recognition.** A dense page just below the limit took 3 seconds and about 910 MB of memory.

## A locked computer

While the screen is locked, each method that reads a region returns `false` with the message `The screen is locked.`. It does
not return the text of the lock screen. A lock during a [wait](WaitForText.md) ends the wait.

This is best effort: when Windows cannot say if the screen is locked, the region is read as usual.
[`GetTextFromImageFile`](#gettextfromimagefile) also works on a locked computer.
