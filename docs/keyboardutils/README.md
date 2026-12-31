# KeyboardAutomation

A Pega Robot Studio-ready component (`KeyboardUtils`) that injects keyboard
input — key presses, holds, combos, and typed text — using the Windows
`SendInput` API, plus a clipboard-paste fallback and keyboard/modifier state
queries via `GetAsyncKeyState`.

- Target frameworks: `net8.0-windows`, `net10.0-windows`
- Namespace: `KeyboardAutomation`
- Assembly: `KeyboardAutomation`

See the [Documentation](Documentation/README.md) folder for real-world usage
examples of every method.

Designed to be used alongside MouseUtils
(`MouseAutomation`): this component owns keyboard/text input, MouseUtils owns
cursor/click input. Input injection requires an interactive, unlocked
desktop; it is blocked on the lock screen / secure desktop. A target that runs
with higher rights (as administrator) ignores the input, and **Windows does not
report that**: the methods still return `true` (see [Notes & Caveats](#notes--caveats)).

To find a method by what it does, start at the [cross-reference](../../CrossReference.md#keyboardutils).

**Signatures:** [Core Press/Hold/Combo](#core-pressholdcombo) · [Text Typing](#text-typing) · [Clipboard-Paste Fallback](#clipboard-paste-fallback) · [State Query & Modifiers](#state-query--modifiers)

## Enums

### `VirtualKey`
A keyboard key identified by its Windows virtual-key code: letters (`A`-`Z`),
digits (`D0`-`D9`), function keys (`F1`-`F24`), navigation keys (`Left`,
`Right`, `Up`, `Down`, `Home`, `End`, `PageUp`, `PageDown`), editing keys
(`Enter`, `Tab`, `Space`, `Back`, `Delete`, `Insert`, `Escape`),
modifier keys (`Control`, `Shift`, `Alt`, and side-specific `LControl`/
`RControl`/`LShift`/`RShift`/`LAlt`/`RAlt`), `LWin`/`RWin`, numpad keys
(`Numpad0`-`Numpad9`, `Multiply`, `Add`, `Subtract`, `Decimal`, `Divide`,
`Separator`), and lock keys (`CapsLock`, `NumLock`, `ScrollLock`).

### `ModifierKeys` (Flags)
Modifier keys combinable in `PressKeyWithModifiers` and reported by
`GetActiveModifiers`: `None`, `Control`, `Shift`, `Alt`, `Win`.

## Constructors

| Constructor | Description |
|---|---|
| `KeyboardUtils()` | Empty constructor required so Pega Robot Studio can create the component. |
| `KeyboardUtils(IContainer container)` | Standard designer constructor; attaches the component to a container. |

`Dispose` releases the keys that this component pressed and that are still down (see Notes & Caveats).

## Methods

### Core Press/Hold/Combo

Examples and limits: [Press / Hold / Combo](Documentation/PressHoldCombo.md)

| Method | Signature | Description |
|---|---|---|
| `KeyDown` | `bool KeyDown(VirtualKey key, out string message)` | Presses and holds a key. Pair with `KeyUp`, including on failure branches. `Dispose` releases a key that stays down. Returns True if Windows accepted the input; never throws. |
| `KeyUp` | `bool KeyUp(VirtualKey key, out string message)` | Releases a key previously pressed with `KeyDown`. Returns True if Windows accepted the input; never throws. |
| `PressKey` | `bool PressKey(VirtualKey key, out string message)` | Presses and releases a key (~20 ms between down and up). Returns True if Windows accepted the input; never throws. |
| `PressKeyWithModifiers` | `bool PressKeyWithModifiers(VirtualKey key, ModifierKeys modifiers, out string message)` | Presses a key while holding modifier keys, injected as one atomic batch. Returns True if Windows accepted the input; never throws. |
| `PressKeyCombo` | `bool PressKeyCombo(out string message, params VirtualKey[] keys)` | Presses all keys down in order, then releases in reverse order, as one atomic batch (e.g. Ctrl+Shift+Esc). Returns True if Windows accepted the input; never throws. |
| `HoldKey` | `bool HoldKey(VirtualKey key, int holdMilliseconds, out string message)` | Holds a key down for the given duration, then releases it. Returns True if Windows accepted the input; never throws. |

### Text Typing

Examples and limits: [Text Typing](Documentation/TextTyping.md)

| Method | Signature | Description |
|---|---|---|
| `TypeText` | `bool TypeText(string text, out string message)` | Types a string via `KEYEVENTF_UNICODE` (default ~10 ms/character). Refuses a NUL and half a surrogate pair. Returns True if Windows accepted the input; never throws. |
| `TypeText` | `bool TypeText(string text, int delayMilliseconds, out string message)` | Types a string with a custom per-character delay; handles surrogate pairs for non-BMP characters (e.g. emoji). Refuses a NUL and half a surrogate pair. Returns True if Windows accepted the input; never throws. |
| `TypeTextToWindow` | `bool TypeTextToWindow(string text, long windowHandle, out string message, int delayMilliseconds = 10)` | Types a string only while the given window is in front: it looks before each character, and stops when another window comes to the front, or when Alt, Ctrl or the Windows key is held down. Refuses control characters (line breaks, tabs). **Use this for passwords.** Returns True if Windows accepted every character; never throws. |

### Clipboard-Paste Fallback

Examples and limits: [Clipboard-Paste Fallback](Documentation/ClipboardPaste.md)

| Method | Signature | Description |
|---|---|---|
| `PasteText` | `bool PasteText(string text, out string message, int postPasteDelayMilliseconds = 50)` | Saves the current clipboard text, sets the clipboard to `text`, sends Ctrl+V, waits `postPasteDelayMilliseconds`, then puts the original text back. **Destroys non-text clipboard content (images, files) permanently**; the clipboard is then empty. Refuses a NUL and half a surrogate pair. Returns True if Windows accepted the input; never throws. To keep every format, use [`ClipboardUtils.PasteText`](../clipboardutils/README.md). |

### State Query & Modifiers

Examples and limits: [State Query & Modifiers](Documentation/StateQuery.md)

| Method | Signature | Description |
|---|---|---|
| `IsKeyDown` | `bool IsKeyDown(VirtualKey key)` | Returns `true` while the given key is currently held down. |
| `IsModifierDown` | `bool IsModifierDown(ModifierKeys modifier)` | Returns `true` if every modifier flag set in the argument is currently held down. |
| `GetActiveModifiers` | `ModifierKeys GetActiveModifiers()` | Returns the combination of Ctrl/Shift/Alt/Win currently held, as flags. |
| `IsCapsLockOn` | `bool IsCapsLockOn()` | Returns `true` while Caps Lock is on (its toggle state, not whether the key is being pressed). |
| `IsNumLockOn` | `bool IsNumLockOn()` | Returns `true` while Num Lock is on. With it off, the numeric keypad acts as navigation keys. |
| `IsScrollLockOn` | `bool IsScrollLockOn()` | Returns `true` while Scroll Lock is on (in Excel, arrow keys then scroll the view instead of moving the selection). |
| `GetKeyboardLayout` | `bool GetKeyboardLayout(out string layoutName, out string layoutId, out string languageTag, out string message, IntPtr hWnd = default)` | Gets the keyboard layout the foreground window (or the window given by `hWnd`) is using: a name such as `US`, a layout ID such as `00000409`, and a language tag such as `en-US`. Never throws. |

## Notes & Caveats

These notes are about the whole component. The limits of one method are at that method.

- **Every input-injecting method returns `bool` with an `out string message`** rather than
  throwing — `SendInput`/clipboard failures (locked desktop, UAC/secure desktop) and invalid
  arguments (e.g. a null `text`) are both reported this way, with `message` set to a human-readable reason whenever the method
  returns `false`. The state queries `IsKeyDown`, `IsModifierDown`, `GetActiveModifiers` and the
  three lock-key queries are plain `bool`/enum returns with no `message` parameter. They never
  throw: when the state cannot be read, they return `false` or `None`, the same as for "not down"
  or "off". `GetKeyboardLayout` follows the `bool` + `message` pattern.
- **`true` means that Windows accepted the input**, not that the window reacted. A target that
  runs with higher rights than the automation (as administrator) ignores the keys, and Windows
  does not report that. When it matters, read the field back.
- **Which method for passwords?** `TypeTextToWindow`. It does not use the clipboard, which every
  program in the session can read, and it stops when another window comes to the front. `TypeText`
  sends the rest of the text to that other window and returns `true`. `TypeTextToWindow` makes the
  risk smaller but does not remove it: see [its limits](Documentation/TextTyping.md#typetexttowindow).
- **`Dispose` releases the keys that this component left down**, the last one first: after a
  `KeyDown` with no `KeyUp`, or after a release that failed. It tries one time and cannot report
  a failure, so on a locked desktop a key can still stay down. When Alt or the Windows key is
  released alone, a menu or Start can open. A process that is stopped by force releases nothing.
- **Key numbers** from 1 to 254 work, also for a key that is not in `VirtualKey` (such as `0xBA`).
  Another number, also 0, gives `false`, and nothing is sent. `HoldKey` has no limit for the time and
  `PressKeyCombo` has none for the number of keys: check them when they come from data.
- **Methods with their own limits.** Read them before you use the method:
  - Core Press/Hold/Combo: [`KeyDown`](Documentation/PressHoldCombo.md#keydown-keyup), [`PressKey`](Documentation/PressHoldCombo.md#presskey), [`PressKeyWithModifiers`](Documentation/PressHoldCombo.md#presskeywithmodifiers), [`PressKeyCombo`](Documentation/PressHoldCombo.md#presskeycombo), [`HoldKey`](Documentation/PressHoldCombo.md#holdkey)
  - Text Typing: [`TypeText`](Documentation/TextTyping.md#typetext), [`TypeTextToWindow`](Documentation/TextTyping.md#typetexttowindow)
  - Clipboard-Paste Fallback: [`PasteText`](Documentation/ClipboardPaste.md#pastetext)
  - State Query & Modifiers: [`IsKeyDown`](Documentation/StateQuery.md#iskeydown), [`IsModifierDown`](Documentation/StateQuery.md#ismodifierdown), [`GetActiveModifiers`](Documentation/StateQuery.md#getactivemodifiers), [`IsCapsLockOn`](Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon), [`IsNumLockOn`](Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon), [`IsScrollLockOn`](Documentation/StateQuery.md#iscapslockon-isnumlockon-isscrolllockon), [`GetKeyboardLayout`](Documentation/StateQuery.md#getkeyboardlayout)
