# OcrAutomation

A Pega Robot Studio-ready component (`OcrUtils`) that recognizes text from a
screen region or an image file using Windows' built-in OCR engine
(`Windows.Media.Ocr`), returning either plain text or structured
(per-line/per-word positioned) results.

- Target frameworks: `net8.0-windows10.0.19041.0` and `net10.0-windows10.0.19041.0`
  (versioned Windows TFMs, required to consume the WinRT `Windows.Media.Ocr` API — the
  other components in this repo use the unversioned ones)
- Namespace: `OcrAutomation`
- Assembly: `OcrAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method.

Designed to be used alongside [ScreenCaptureUtils](../screencaptureutils/README.md)
(`ScreenCaptureAutomation`) for visual verification and
[MouseUtils](../mouseutils/README.md) (`MouseAutomation`) for
clicking on text `FindTextLocationAsRectangle` locates — this component does its own
internal screen capture, though, so it has no project reference to either.

## Types

`OcrResult`, `OcrLine`, and `OcrWord` are plain result classes (not enums):

| Type | Members |
|---|---|
| `OcrResult` | `string Text` (full recognized text), `List<OcrLine> Lines` |
| `OcrLine` | `string Text`, `Rectangle Bounds` (union of its words' bounds), `List<OcrWord> Words` |
| `OcrWord` | `string Text`, `Rectangle Bounds` |

## Constructors

| Constructor | Description |
|---|---|
| `OcrUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `OcrUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

## Methods

### Region/Image to Plain Text

Examples and limits: [Plain Text](Documentation/PlainText.md)

| Method | Signature | Description |
|---|---|---|
| `GetTextFromRegion` | `bool GetTextFromRegion(int left, int top, int width, int height, out string text, out string message, string languageTag = null)` | Captures a screen region and returns its recognized text. Returns True on success; never throws. |
| `GetTextFromImageFile` | `bool GetTextFromImageFile(string filePath, out string text, out string message, string languageTag = null)` | Loads an image file and returns its recognized text. Returns True on success; never throws. |

### Structured Results

Examples and limits: [Structured Results](Documentation/StructuredResults.md)

| Method | Signature | Description |
|---|---|---|
| `GetStructuredTextFromRegion` | `bool GetStructuredTextFromRegion(int left, int top, int width, int height, out OcrResult result, out string message, string languageTag = null)` | Captures a screen region and returns its recognized text as lines/words with screen-space bounding rectangles. Returns True on success; never throws. |
| `GetStructuredTextFromRegionAsJson` | `bool GetStructuredTextFromRegionAsJson(int left, int top, int width, int height, out string json, out string message, string languageTag = null)` | Same, serialized to a JSON string, for designers that cannot construct an `OcrResult` proxy. Returns True on success; never throws. |
| `FindTextLocationAsRectangle` | `bool FindTextLocationAsRectangle(string searchText, int left, int top, int width, int height, out Rectangle location, out string message)` | Searches a region for matching text and returns its screen-space bounding rectangle. Returns True if found; `location` is `Rectangle.Empty` both when not found and on a real failure — check `message` to tell them apart. Never throws. |
| `FindTextLocation` | `bool FindTextLocation(string searchText, int left, int top, int width, int height, out int foundLeft, out int foundTop, out int foundWidth, out int foundHeight, out string message)` | Same, as scalar left/top/width/height outputs for designers without a `Rectangle` proxy. |

### Language

Examples and limits: [Language](Documentation/Language.md)

| Method | Signature | Description |
|---|---|---|
| `GetAvailableLanguages` | `List<string> GetAvailableLanguages()` | Gets the BCP-47 language tags of every OCR language pack currently installed. Never throws; returns an empty list if the language list cannot be queried. |
| `TryGetAvailableLanguages` | `bool TryGetAvailableLanguages(out List<string> tags, out string message)` | Gets the BCP-47 language tags of every OCR language pack currently installed. Returns True on success; never throws. |
| `GetAvailableLanguagesDelimited` | `bool GetAvailableLanguagesDelimited(out string tags, out string message, string delimiter = ",")` | Same, as a single delimited string (default comma-separated) for designers without a `List<string>` proxy. Returns True on success; never throws. |

### Wait-for-Text Polling

Examples and limits: [Wait for Text](Documentation/WaitForText.md)

| Method | Signature | Description |
|---|---|---|
| `WaitForTextToAppearSimple` | `bool WaitForTextToAppearSimple(int left, int top, int width, int height, string expectedText, int timeoutMs, int pollIntervalMs, out string message)` | Polls a screen region until it contains matching text, or the timeout elapses. `message` is only set if a real failure (bad dimensions, missing language pack, negative timeout) aborted the poll early. Never throws. |
| `WaitForTextToAppear` | `bool WaitForTextToAppear(int left, int top, int width, int height, string expectedText, int timeoutMs, int pollIntervalMs, out bool timedOut, out string message)` | Same, plus a `timedOut` output so the automation can branch on timeout vs. execution failure without a null-message test. Never throws. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **The result can contain all visible text in the region, including names, account numbers and messages.**
  Read only the smallest region you need. Do not log the recognized text or the JSON.
- **Use a trusted file path.** A path on another computer (`\\server\share\a.png`) can make Windows
  sign in there with the account of the automation just to check whether the file exists.
  Do not take a path from data that you do not trust. More at [`GetTextFromImageFile`](Documentation/PlainText.md#gettextfromimagefile).
- **No method throws.** Every method except `GetAvailableLanguages` returns `bool` with an
  `out string message`: bad dimensions, a missing image file, a malformed language tag, and a
  missing OCR language pack all give `false`, with a human-readable reason in `message`.
  `GetAvailableLanguages` has no `message`, and returns an empty list if the language list can't be queried.
- **`false` is not always an error.** For `FindTextLocationAsRectangle` and `FindTextLocation`,
  `false` with an empty `message` means "not found". For `WaitForTextToAppearSimple`, it means that
  the time ran out. With text in `message`, the method failed. `WaitForTextToAppear` says in
  `timedOut` which of the two it was.
- **Recognition accuracy depends on an installed OCR language pack** for the requested
  language (or the user's profile languages, if none is specified) — install one via
  Windows Settings > Time & Language > Language & region. A missing pack is reported via
  `message` naming the missing language, rather than silently returning empty results.
- **Accuracy also depends on legibility**: very small text, low-contrast text, and
  unusual fonts recognize less reliably than typical UI text at 100% DPI scaling.
- **This component captures the screen itself** (not a dependency on ScreenCaptureUtils),
  so its OCR-region and ScreenCaptureUtils' capture-region calls do not share any deduplication —
  each capture that only needs OCR text still works standalone.
- **This component blocks synchronously on WinRT async calls** (`.AsTask().GetAwaiter().GetResult()`)
  rather than exposing an async API, matching the fully-synchronous style of every other component
  in this repo. `OcrEngine`/`BitmapDecoder`/`SoftwareBitmap` are documented as agile (free-threaded)
  WinRT types with no UI-thread/dispatcher affinity, so blocking here should not deadlock against a
  UI/dispatcher thread. This was not tested on a UI thread.
- **Tests.** `OcrUtils.Tests` (in this folder) covers the never-throw paths, the limits, the
  file types, the locked screen and real text from files and from the screen. It runs on
  Windows only.
- **Methods with their own limits.** Read them before you use the method:
  - Region/Image to Plain Text: [`GetTextFromRegion`](Documentation/PlainText.md#gettextfromregion), [`GetTextFromImageFile`](Documentation/PlainText.md#gettextfromimagefile)
  - Structured Results: [`GetStructuredTextFromRegion`](Documentation/StructuredResults.md#getstructuredtextfromregion-getstructuredtextfromregionasjson), [`GetStructuredTextFromRegionAsJson`](Documentation/StructuredResults.md#getstructuredtextfromregion-getstructuredtextfromregionasjson), [`FindTextLocationAsRectangle`](Documentation/StructuredResults.md#findtextlocationasrectangle-findtextlocation), [`FindTextLocation`](Documentation/StructuredResults.md#findtextlocationasrectangle-findtextlocation)
  - Language: [`GetAvailableLanguages`](Documentation/Language.md#getavailablelanguages), [`GetAvailableLanguagesDelimited`](Documentation/Language.md#getavailablelanguagesdelimited)
  - Wait-for-Text Polling: [`WaitForTextToAppearSimple`](Documentation/WaitForText.md#waitfortexttoappearsimple-waitfortexttoappear), [`WaitForTextToAppear`](Documentation/WaitForText.md#waitfortexttoappearsimple-waitfortexttoappear)
