# Text Typing

[Find a method](../../../CrossReference.md#keyboardutils) · [Exact signatures](../README.md#text-typing) · [All pages](README.md)

Type a whole text, into the window in front or only into the window that you name.

> [!WARNING]
> **For passwords use [`TypeTextToWindow`](#typetexttowindow), not `TypeText`.** When another window comes to the front, `TypeText` types the rest of the text there and returns `true`.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, also for a null `text`, `message` says why. There is no other output, and the methods never throw.
- **`true` means that Windows accepted the input, not that the text arrived.** A program that runs with higher rights than the automation (as administrator) ignores the keys, and Windows does not report that. When it matters, read the field back.
- A text with a NUL or half a surrogate pair (a part of an emoji, for example after a cut in the middle) is refused with `false` before anything is typed: the window would get another text.

**On this page:** [TypeText](#typetext) · [TypeTextToWindow](#typetexttowindow) · [Control characters in the text](#control-characters-in-the-text) · [Keys that are held down](#keys-that-are-held-down)

## TypeText

Types a text into the window that is in front.

**In:** text [delayMilliseconds]

It sends characters, not keys, so Caps Lock and the keyboard layout do not change the text.

**Example.** Type at the default speed, about 10 ms for each character.

```csharp
keyboard.TypeText("user@example.com", out _);
```

**Example.** Type slowly, for a field that drops fast keystrokes.

```csharp
keyboard.TypeText("slow-field-value", 40, out _);
```

**Example.** Type a text with an emoji.

```csharp
keyboard.TypeText("Approved 👍", out _);
```

**Limits**

- **Not for passwords:** use [`TypeTextToWindow`](#typetexttowindow). `TypeText` does not look which window is in front. When another window comes to the front, the rest of the text goes there, and the result is `true`.
- **It does not look if a key is held down**, by the user or by an earlier `KeyDown`. Text that is typed while Alt is held down can press a button of the window, and the result is still `true`. What arrives differs from program to program: see [Keys that are held down](#keys-that-are-held-down).
- **It types control characters, except a NUL.** A carriage return in the text submits the line in a console window or Windows Terminal. Remove control characters from data before you type it into a console, or use `TypeTextToWindow`. They are sent as characters, not as the real keys: use `PressKey` when you want the key. See [Control characters in the text](#control-characters-in-the-text).
- **A text with a NUL or half a surrogate pair** is refused with `false`, and nothing is typed. The window would get another text.
- When typing fails halfway, the characters before it stay typed.
- With a `delayMilliseconds` of 0 or less there is no wait between the characters.
- A character outside the Basic Multilingual Plane (many emoji, some CJK extension characters) is sent as two code units (a surrogate pair), in the order high down, low down, low up, high up. Both are held before one is released, so that the target makes one character of them, and not two replacement characters.

## TypeTextToWindow

Types a text only while the window that you name is in front. **Use this for passwords.**

**In:** text, windowHandle [delayMilliseconds = 10]

**Example.** Type a password.

```csharp
// windowHandle: the handle of the window that must get the text, as a number.
if (!keyboard.TypeTextToWindow(password, windowHandle, out string message))
{
    // Part of the text may have been typed. The message never holds the text.
    Console.WriteLine($"Typing failed: {message}");
}
```

It does not use the clipboard. `PasteText` puts the text there, where every program in the session can read it.

**Limits**

- **It makes the risk smaller, but does not remove it.** When it matters, read the field back. What it **cannot** see:
  - which field of the window has the focus, also when that changes while typing
  - a change of window, or a key that goes down, in the instant between the check and the key: the other window can then get one character (measured in 7 of 60 changes of window, with a delay of 50 ms)
  - a window that runs with higher rights (as administrator) and ignores the keys: the result is still `true`
  - a held key that Windows does not report
  - programs that watch the keyboard, and remote sessions
- **It stops with `false` when another window comes to the front.** It looks before each character. The characters before it stay typed. `message` says if nothing was typed, or if part of the text may have been typed. It never holds the text.
- **It stops with `false` when Alt, Ctrl or the Windows key is held down**, by the user or by an earlier `KeyDown`: characters can then become shortcuts. AltGr counts as Ctrl and Alt. Shift does not stop it. It does not wait for the key and does not release it.
- **It refuses a text with a control character**, such as a line break or a tab, before it types anything. Use `PressKey` for Enter and Tab.
- **A text with a NUL or half a surrogate pair** is refused with `false`, and nothing is typed. The window would get another text.
- `windowHandle` may not be 0. When you give the handle of a control, the window that holds the control must be in front.
- With a `delayMilliseconds` of 0 or less there is no wait between the characters.

## Control characters in the text

`TypeTextToWindow` refuses them. `TypeText` types them, except a NUL. `PasteText` pastes them, except a NUL.
This section is about `TypeText`.

Text from data can hold control characters. They are sent as characters, not as the real keys, so
use `PressKey` when you want the key. This was measured for `ab` + the character + `cd`, on Windows 11 (build 26300),
on 2026-12-27, with Windows Forms and WPF of .NET Framework 4.8, Microsoft Edge 159 and Windows Terminal 1.25.

In windows:

| Character | Windows Forms, one-line box | Windows Forms, box with more lines | WPF, both boxes | Edge, one-line input | Edge, textarea |
|---|---|---|---|---|---|
| Carriage return (`\r`, also in `\r\n`) | Ignored | A new line | Ignored | Ignored; the form is not submitted | Ignored |
| Line feed (`\n`) | Ignored | A new line | Ignored | Ignored | Ignored |
| Tab | Ignored; the focus does not move | A tab | Ignored, also with `AcceptsTab` | A tab; the focus does not move | A tab |
| Backspace | Removes `b` | Removes `b` | Ignored | Ignored | Ignored |
| Escape | Ignored; Cancel is not pressed | Ignored | Ignored; Cancel is not pressed | Ignored | Ignored |
| Delete (U+007F) | A character that you cannot see | A character that you cannot see | Ignored | A character that you cannot see | A character that you cannot see |

In a console program that reads a line:

| Character | Classic console window | Windows Terminal |
|---|---|---|
| Carriage return (`\r`, also in `\r\n`) | **Submits the line**: `ab` runs, and `cd` is the next line | **Submits the line**: the same |
| Line feed (`\n`) | Ignored | Ignored |
| Tab | A tab | A tab |
| Backspace | Removes `b` | Removes `b` |
| Escape | An escape character in the line | **Removes `ab`** |
| Delete (U+007F) | **Removes `ab`** | **Removes `ab`** |

In the windows, the OK button of the Enter key was never pressed. Other browsers were not measured, and a newer
version of Edge or Windows Terminal, or another program, can do something else.
Remove control characters from data before you type it into a console, or use `TypeTextToWindow`.

## Keys that are held down

`TypeTextToWindow` stops with `false`. `TypeText` and `PasteText` do not look if a key is held down, by the user or by an earlier `KeyDown`. Measured
on the same machine and versions, for the text `aoz` and an OK button with the access key O. The method returned `true` each time.

In windows:

| Held down | Method | Windows Forms | WPF | Edge |
|---|---|---|---|---|
| Shift | `TypeText` | The text arrives | The text arrives | The text arrives |
| Shift | `PasteText` | The text arrives | **Nothing arrives** | The text arrives |
| Ctrl | `TypeText` | The text arrives | The text arrives | **Nothing arrives** |
| Ctrl | `PasteText` | The text arrives | The text arrives | The text arrives |
| Alt | `TypeText` | **Nothing arrives, and the `o` presses the OK button** | **Nothing arrives, and the `o` presses the OK button** | **Nothing arrives, and the `o` presses the OK button** |
| Alt | `PasteText` | **Nothing arrives** | **Nothing arrives** | **Nothing arrives** |
| Windows key | `TypeText` | The text arrives | The text arrives | The text arrives |
| Windows key | `PasteText` | **Nothing arrives**, and a Windows panel takes the focus | **Nothing arrives**, and a Windows panel takes the focus | **Nothing arrives**, and a Windows panel takes the focus |

In a console program in Windows Terminal (held keys were not measured in the classic console window):

| Held down | `TypeText` | `PasteText` |
|---|---|---|
| Shift, Ctrl | The text arrives | The text arrives |
| Alt | The text arrives | **Nothing arrives** |
| Windows key | The text arrives | **Nothing arrives**, and a Windows panel takes the focus |

Use `GetActiveModifiers` to check for held keys before you call one of these two. It is a best effort: `None` can also mean that
Windows cannot tell, and a key can go down after the check.

## Checking why typing failed

```csharp
if (!keyboard.TypeText("user@example.com", out string message))
{
    Console.WriteLine($"Typing failed: {message}");
}
```
