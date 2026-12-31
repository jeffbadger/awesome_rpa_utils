# Properties

[Find a method](../../../CrossReference.md#screencaptureutils) · [Exact types](../README.md#properties) · [All pages](README.md)

Choose if the pictures that you copy can get into the clipboard history of Windows.

## ExcludeCapturesFromClipboardHistory

Keeps the pictures of the `...ToClipboard` methods out of the Windows clipboard history (Win+V) and the cloud clipboard. It is
`true` when you do not set it, because a screenshot often shows personal data.

**Example.** A user must find the picture of a toolbar in Win+V later. It is a small region without personal data, so the
automation switches the protection off for this one copy.

```csharp
screenCapture.ExcludeCapturesFromClipboardHistory = false;
screenCapture.CaptureRegionToClipboard(0, 0, 1920, 80, out string message);
screenCapture.ExcludeCapturesFromClipboardHistory = true;
```

Pasting works the same either way.

**Limits**

- **With `false`, Windows can keep the picture in Win+V and send it to the cloud clipboard.** Do not use it for a picture that shows
  personal data.
- **It is a request.** Windows obeys it, but another clipboard program can ignore it and keep a copy.
- **It does not hide the picture on the clipboard.** Every program can still read the clipboard until it is replaced.
- It works for pictures that you copy after you set it. It changes nothing for a picture that was copied before.
