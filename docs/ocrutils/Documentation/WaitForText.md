# Wait for Text

[Find a method](../../../CrossReference.md#ocrutils-wait-for-text-polling) · [Exact signatures](../README.md#wait-for-text-polling) · [All pages](README.md)

Wait until a text is on the screen, and go on as soon as it is there.

**For every method on this page**

- `true` means that the text appeared in time. The methods never throw.
- **`false` with an empty `message` means that the time ran out.** With text in `message`, the wait stopped early because
  something failed.

**On this page:** [WaitForTextToAppearSimple, WaitForTextToAppear](#waitfortexttoappearsimple-waitfortexttoappear)

## WaitForTextToAppearSimple, WaitForTextToAppear

- `WaitForTextToAppearSimple`: Reads a region of the screen again and again, until it contains the text or the time runs out.
- `WaitForTextToAppear`: Does the same, and also says in `timedOut` if the time ran out, for designers that cannot easily test
  `message` for `null`.

**In:** left, top, width, height, expectedText, timeoutMs, pollIntervalMs

**Out:** timedOut (only `WaitForTextToAppear`)

| Result | `timedOut` | `message` | Meaning |
|---|---|---|---|
| `true` | `false` | *(empty)* | The text appeared. |
| `false` | `true` | *(empty)* | The time ran out. |
| `false` | `false` | *text* | The wait stopped early, and `message` says why. |

**Example.** The automation waits at most 10 seconds for a confirmation, and looks 2 times each second.

```csharp
bool appeared = ocr.WaitForTextToAppearSimple(
    left: 400, top: 300, width: 600, height: 100,
    expectedText: "Submitted successfully",
    timeoutMs: 10000, pollIntervalMs: 500,
    out string message);

if (!appeared)
{
    if (message != null)
        Logger.Error($"OCR poll aborted: {message}");
    else
        Logger.Warn("Confirmation message never appeared within 10s.");
}
```

The same wait with `timedOut`, without a test of `message`:

```csharp
bool appeared = ocr.WaitForTextToAppear(
    left: 400, top: 300, width: 600, height: 100,
    expectedText: "Submitted successfully",
    timeoutMs: 10000, pollIntervalMs: 500,
    out bool timedOut, out string message);

if (!appeared)
{
    if (timedOut)
        Logger.Warn("Confirmation message never appeared within 10s.");
    else
        Logger.Error($"OCR poll aborted: {message}");
}
```

**Limits**

- `WaitForTextToAppearSimple`: **`false` with an empty `message` means that the time ran out.** With text in `message`, the wait
  failed.
- `WaitForTextToAppear`: **`timedOut` says if the time ran out.** `false` with `timedOut` = `false` means that the wait failed.
- **A computer that locks ends the wait at once:** the result is `false` with the message `The screen is locked.`, and
  `timedOut` is `false`. The wait does not go on after the unlock: start it again. This is best effort: see
  [A locked computer](PlainText.md#a-locked-computer).
- The wait can take longer than `timeoutMs`: at most one `pollIntervalMs` more, and the time to read the region once. There is no
  time limit for reading: see [Size limits](PlainText.md#size-limits).
- A `timeoutMs` below 0 and an empty `expectedText` give `false` with text in `message`. A `pollIntervalMs` below 1 counts as 1.
- Upper and lower case are the same, and a part of a word is enough: `OK` is also found in `BOOK`.
- **Any window or web page in the region can show the same text.** Use a region that is as small as possible.
- A region can have at most 50 megapixels, and each side has a limit too. A region that is too large ends the wait with text in
  `message`. See [Size limits](PlainText.md#size-limits).
- `width` and `height` must be more than 0. Otherwise the result is `false` with text in `message`.
- A region that is completely outside the screen gives `false` with text in `message`. Of a region that is partly outside, the
  part outside is read as black.
- On a screen with scaling, a process that is not DPI-aware can read the wrong place. When a text that you can see is not found,
  check [`MouseUtils.IsProcessDpiAware`](../../mouseutils/Documentation/DpiAndPhysicalCoordinates.md#isprocessdpiaware).
- You cannot choose the language: there is no `languageTag`. Windows uses the languages of the user's profile. When no OCR
  language pack is installed for them, the wait stops with text in `message`.
