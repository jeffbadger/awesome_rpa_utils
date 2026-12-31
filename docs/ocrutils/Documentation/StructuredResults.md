# Structured Results

[Find a method](../../../CrossReference.md#ocrutils-structured-results) · [Exact signatures](../README.md#structured-results) · [All pages](README.md)

Read the text of a part of the screen with the place of each line and word, or find where a text is.

> [!WARNING]
> **A match can be in the wrong window.** Any window or web page in the region can show the same text. Check the window before
> you click, as the example of [FindTextLocationAsRectangle, FindTextLocation](#findtextlocationasrectangle-findtextlocation) does.

**For every method on this page**

- The result is `true` or `false`, and the methods never throw. When a method failed, such as for a bad width or height or a
  missing OCR language pack, the result is `false` and `message` says why. **For the two find methods, `false` with an empty
  `message` means "not found".**
- All places are in screen coordinates: `left` and `top` of the region are already added.
- **The result can contain all visible text in the region, including names, account numbers and messages.** Read only the
  smallest region you need. Do not log the recognized text or the JSON.

**On this page:** [GetStructuredTextFromRegion, GetStructuredTextFromRegionAsJson](#getstructuredtextfromregion-getstructuredtextfromregionasjson) · [FindTextLocationAsRectangle, FindTextLocation](#findtextlocationasrectangle-findtextlocation)

## GetStructuredTextFromRegion, GetStructuredTextFromRegionAsJson

- `GetStructuredTextFromRegion`: Reads a region of the screen, and gives its lines and words with their places as an `OcrResult`.
- `GetStructuredTextFromRegionAsJson`: Gives the same as a JSON text, for designers that cannot use an `OcrResult`.

**In:** left, top, width, height [languageTag = null]

**Out:** result, or json

**Example.** The automation looks where each line of a list is. The JSON has the same lines, words and places.

```csharp
if (ocr.GetStructuredTextFromRegion(100, 200, 400, 80, out OcrResult result, out _))
{
    foreach (OcrLine line in result.Lines)
    {
        Console.WriteLine(line.Bounds);
    }
}
```

```csharp
if (ocr.GetStructuredTextFromRegionAsJson(100, 200, 400, 80, out string json, out _))
{
    using var document = System.Text.Json.JsonDocument.Parse(json);
    int count = document.RootElement.GetProperty("lines").GetArrayLength();
    Logger.Info($"Lines found: {count}");
}
```

The JSON looks like this, but all on one line:

```json
{
  "text": "Total 25",
  "lines": [
    {
      "text": "Total 25",
      "bounds": { "left": 110, "top": 210, "width": 90, "height": 14 },
      "words": [
        { "text": "Total", "bounds": { "left": 110, "top": 210, "width": 52, "height": 14 } },
        { "text": "25", "bounds": { "left": 176, "top": 210, "width": 24, "height": 14 } }
      ]
    }
  ]
}
```

**Limits**

- **The result and the JSON can contain names, account numbers and messages.** Read only the smallest region you need, and do
  not log them.
- While the screen is locked, the result is `false` with the message `The screen is locked.`. This is best effort: see
  [A locked computer](PlainText.md#a-locked-computer).
- A region can have at most 50 megapixels, and each side has a limit too: see [Size limits](PlainText.md#size-limits).
- `width` and `height` must be more than 0. Otherwise the result is `false`.
- A region that is completely outside the screen gives `false`. Of a region that is partly outside, the part outside is
  read as black: the result is `true`, with only the text that is on the screen.
- On a screen with scaling, a process that is not DPI-aware can read the wrong place. When the text looks shifted or cut
  off, check [`MouseUtils.IsProcessDpiAware`](../../mouseutils/Documentation/DpiAndPhysicalCoordinates.md#isprocessdpiaware).
- The OCR language pack of `languageTag` must be installed. Without `languageTag`, Windows uses the languages of the user's
  profile. If the pack is missing, or if the tag is not valid (such as `en_US` with an underscore), the result is `false`,
  and `message` says so. See [Language](Language.md).
- They read only the screen. There is no method that gives the places of the words in a picture file.

## FindTextLocationAsRectangle, FindTextLocation

- `FindTextLocationAsRectangle`: Finds a text in a region of the screen, and gives its place as a `Rectangle`.
- `FindTextLocation`: Gives the same place as four numbers, for designers that cannot use a `Rectangle`.

**In:** searchText, left, top, width, height

**Out:** location, or foundLeft, foundTop, foundWidth, foundHeight

| Result | `message` | Meaning |
|---|---|---|
| `true` | *(empty)* | The text was found. |
| `false` | *(empty)* | The text was not found. The place is empty: all numbers are 0. |
| `false` | *text* | The search failed, and `message` says why. The place is empty here too. |

**Example.** The automation clicks the button "Submit" of the window "Order Entry". It searches only when that window is in
front, and `SafeClickAt` clicks only when that window is at the point.

```csharp
IntPtr form = windowUtils.FindWindowByTitle("Order Entry", exactMatch: true);
if (form == IntPtr.Zero || windowUtils.GetForegroundWindow() != form)
{
    Logger.Warn("Order Entry is not in front.");
    return;
}

if (ocr.FindTextLocationAsRectangle("Submit", 100, 200, 400, 80, out System.Drawing.Rectangle location, out string message))
{
    int centerX = location.X + location.Width / 2;
    int centerY = location.Y + location.Height / 2;
    if (!mouse.SafeClickAt(centerX, centerY, MouseButton.Left, form, out string clickMessage))
        Logger.Warn($"The click was refused or not confirmed: {clickMessage}");
}
else if (message != null)
{
    Logger.Warn($"OCR search failed: {message}");
}
else
{
    Logger.Warn("There is no Submit in the region.");
}
```

The same search with four numbers. `form` is the window that was checked above:

```csharp
if (ocr.FindTextLocation("Submit", 100, 200, 400, 80, out int left, out int top, out int width, out int height, out string message))
{
    mouse.SafeClickAt(left + width / 2, top + height / 2, MouseButton.Left, form, out _);
}
```

Read the limits of [`SafeClickAt`](../../mouseutils/Documentation/WindowRelativeTargeting.md#safeclickat) too: its `false` does not
always mean "not clicked".

**Limits**

- **The first match wins, in reading order from top to bottom, and it can be in another window.** Any window or web page can
  show the same text above the button that you mean, and a click then goes there. Search only in the part of the screen where
  the button must be, as small as possible, and check that the right window is in front before you click.
- **`false` with an empty `message` means "not found".** With text in `message`, the search failed.
- An empty `searchText` gives `false` with text in `message`, so it is not "not found".
- The search ignores upper and lower case, and looks at one line at a time. A phrase that goes on in the next line is not found.
- The place covers only the words of the match. For `OK` in the line `Cancel   OK`, the middle of the place is on `OK`.
- A match inside a longer word gives that whole word: `OK` also matches in `BOOK`.
- When the words cannot be told apart, the place is the whole line. Its middle can then be on another text.
- While the screen is locked, the result is `false` with the message `The screen is locked.`. This is best effort: see
  [A locked computer](PlainText.md#a-locked-computer).
- A region can have at most 50 megapixels, and each side has a limit too: see [Size limits](PlainText.md#size-limits).
- `width` and `height` must be more than 0. Otherwise the result is `false` with text in `message`.
- A region that is completely outside the screen gives `false` with text in `message`. Of a region that is partly outside, the
  part outside is read as black.
- On a screen with scaling, a process that is not DPI-aware can search in the wrong place. When a place looks shifted, check
  [`MouseUtils.IsProcessDpiAware`](../../mouseutils/Documentation/DpiAndPhysicalCoordinates.md#isprocessdpiaware).
- You cannot choose the language: there is no `languageTag`. Windows uses the languages of the user's profile. When no OCR
  language pack is installed for them, the result is `false` with text in `message`.
- They search only on the screen, not in a picture file.
