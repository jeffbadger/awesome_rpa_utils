# Clipboard-Paste Fallback

[Find a method](../../../CrossReference.md#keyboardutils) · [Exact signatures](../README.md#clipboard-paste-fallback) · [All pages](README.md)

> **⚠ Destructive:** `PasteText` permanently destroys any non-text clipboard content
> (an image, files) — see [its limits](#pastetext). Snapshot it yourself first if the
> automation might run while the clipboard holds something other than text.
>
> **To keep every clipboard format,** use [`ClipboardUtils.PasteText`](../../clipboardutils/README.md)
> instead: it saves everything on the clipboard, pastes, and restores it all, byte for byte.

**For the method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. There is no other output. It never throws, also when it cannot put the old clipboard back.
- **`true` means that Windows accepted Ctrl+V and the clipboard was put back, not that the text arrived.** A program that runs with higher rights than the automation (as administrator) ignores the keys, and Windows does not report that. When it matters, read the field back.

## PasteText

Puts the text on the clipboard, sends Ctrl+V, waits, then puts the old clipboard text back.

**In:** text [postPasteDelayMilliseconds = 50]

**Example.** Paste into a field that mangles synthetic keystrokes, such as an IME-backed field or a program that reads
raw input instead of standard keyboard messages.

```csharp
if (!keyboard.PasteText("some-value-that-typed-badly", out string message))
{
    Console.WriteLine($"Paste failed: {message}");
}
```

**Example.** Give a slow target 250 ms to fetch the clipboard before the old text is put back.

```csharp
if (!keyboard.PasteText("some-value", out string message, 250))
{
    Console.WriteLine($"Paste failed: {message}");
}
```

**Limits**

- **Images, files and all other content that is not text are destroyed** when the paste text is set, and cannot be put back: the clipboard is then empty. If you rely on such content, save it before the call, or use [`ClipboardUtils.PasteText`](../../clipboardutils/README.md), which keeps every format.
- **Not for passwords:** use [`TypeTextToWindow`](TextTyping.md#typetexttowindow). The pasted text is on the system clipboard until the old text is put back, and every program in the session can read it there. It is marked so that Windows' clipboard history (Win+V) and cloud sync, and well-behaved clipboard monitors, do not record it. Ctrl+V goes to whatever window is in front.
- **`true` can mean that nothing arrived.** The method does not look if a key is held down. While Alt or the Windows key is down, nothing is pasted, and the result is still `true`. In a WPF box, nothing is pasted while Shift is down either. What arrives differs from program to program: see [Keys that are held down](TextTyping.md#keys-that-are-held-down).
- **A slow target can get the old text.** The target reads the clipboard at its own pace. The method waits `postPasteDelayMilliseconds` (default 50) after Ctrl+V, then puts the old text back. If the target reads the clipboard later than that, it gets the *old* text: give a longer time for such targets. With 0 or less there is no wait.
- **What comes back:** a clipboard that was empty is empty again. One that held text (Unicode or ANSI) has that text again, as plain text. If the text was marked to stay out of the clipboard history (as password managers do), it gets its markers back. If they cannot be put back, the text is not put back either, and the result is `false`.
- **A newer copy wins.** If another program copies something during the paste, that newer content stays on the clipboard, and the result is `false`. The text may have arrived all the same, or the target pasted the newer content: check the field before you paste again.
- **When the old text cannot be put back**, the result is `false`, also when the text arrived. The pasted text can then still be on the clipboard: `message` says so.
- **Text on the clipboard that cannot be read** (for example, its program does not answer): nothing is pasted, the clipboard is not touched, and the result is `false`.
- **A text with a NUL or half a surrogate pair** (a part of an emoji) is refused with `false`, before the clipboard is opened. Nothing is pasted. The window would get another text: clipboard text ends at its first NUL.
- Line breaks, tabs and other control characters are pasted as they are.
- When another program has the clipboard open, the method tries again every 25 ms, for up to about 250 ms. So a clipboard manager that holds it for a moment usually does not cause a failure.
- It needs no STA thread: it calls the clipboard functions of Windows directly, not `System.Windows.Forms.Clipboard`.
