# Press / Hold / Combo

[Find a method](../../../CrossReference.md#keyboardutils) · [Exact signatures](../README.md#core-pressholdcombo) · [All pages](README.md)

Press a key, hold it down, or press several keys together.

> [!WARNING]
> **`true` means that Windows accepted the input, not that the window reacted.** A program that runs with higher rights than the automation (as administrator) ignores the keys, and Windows does not report that. When it matters, check the result in the program.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. There is no other output. Most examples skip `message` with `out _`.
- A key is a number from 1 to 254. A key that is not in `VirtualKey` works too, such as `(VirtualKey)0xBA` (the `;` key on a US keyboard). For another number, also 0, the result is `false` and nothing is sent.

**On this page:** [KeyDown, KeyUp](#keydown-keyup) · [PressKey](#presskey) · [PressKeyWithModifiers](#presskeywithmodifiers) · [PressKeyCombo](#presskeycombo) · [HoldKey](#holdkey)

## KeyDown, KeyUp

- `KeyDown`: Presses a key and keeps it down. Always pair it with `KeyUp`.
- `KeyUp`: Releases a key that `KeyDown` pressed.

**In:** key

**Example.** Hold Shift down while other steps run.

```csharp
keyboard.KeyDown(VirtualKey.Shift, out _);
try
{
    // ... click-drag a selection while Shift is held, via MouseUtils ...
}
finally
{
    keyboard.KeyUp(VirtualKey.Shift, out _);
}
```

**Limits**

- `KeyDown`: **You must release the key yourself, also when a later step fails.** In a Robot Studio diagram (no `try`/`finally`), wire a failure connection from every step between `KeyDown` and its matching `KeyUp` to a cleanup `KeyUp` step. Without it, a later step that fails leaves the key held down until the component is disposed.
- `KeyDown`: Use `PressKey` or `HoldKey` when the automation does not need to hold the key across other steps. They release the key themselves.
- `KeyDown`: `Dispose` releases the keys that this component left down, the last one first. Do not count on it in place of a `KeyUp`:
  - it can come much later, when the automation ends
  - it tries one time and cannot report a failure, so on a locked desktop the key can stay down
  - it does not run when the process is stopped by force
  - when Alt or the Windows key is released alone, a menu or Start can open

## PressKey

Presses a key and releases it about 20 ms later.

**In:** key

**Example.** Press Enter.

```csharp
keyboard.PressKey(VirtualKey.Enter, out _);
```

**Limits**

- When the key went down, the method always tries to release it, also when the wait between down and up fails. If the release fails, the result is `false`, and the key can still be down.

## PressKeyWithModifiers

Presses a key while Control, Shift, Alt or the Windows key is held down.

**In:** key, modifiers

**Example.** Select all, then delete.

```csharp
keyboard.PressKeyWithModifiers(VirtualKey.A, ModifierKeys.Control, out _);
keyboard.PressKey(VirtualKey.Delete, out _);
```

**Limits**

- All keys go down and up in one `SendInput` batch, so that real input of the user cannot get between them.
- If the batch fails partway, the method tries to release the key and each modifier. This is best effort: if it also fails, `message` says so, and a key can still be down.

## PressKeyCombo

Presses all keys down in order, then releases them in reverse order.

**In:** keys

**Example.** Press Ctrl+Shift+Esc to open Task Manager. `message` comes **before** the keys, because in C# a list of
any length (`params`) must be the last parameter.

```csharp
keyboard.PressKeyCombo(out _, VirtualKey.Control, VirtualKey.Shift, VirtualKey.Escape);
```

**Limits**

- **The number of keys has no limit.** If the keys come from data, check them first.
- With no keys, or with one wrong key number, the result is `false` and nothing is sent.
- All keys go down and up in one `SendInput` batch, so that real input of the user cannot get between them.
- If the batch fails partway, the method tries to release every key of the call. This is best effort: if it also fails, `message` says so, and a key can still be down.

## HoldKey

Holds a key down for the given time, then releases it.

**In:** key, holdMilliseconds

**Example.** Hold Tab down for 2 seconds, for example to show the "cycle windows" overlay of a program.

```csharp
keyboard.HoldKey(VirtualKey.Tab, 2000, out _);
```

**Limits**

- **The time has no upper limit**, and the method returns only when the time is over. If the time comes from data, check it first.
- A negative `holdMilliseconds` counts as 0: the key is pressed and released at once, and that is no error.
- When the key went down, the method always tries to release it, also when the wait fails. If the release fails, the result is `false`, and the key can still be down.

## Checking why a press failed

```csharp
if (!keyboard.PressKey(VirtualKey.Enter, out string message))
{
    Console.WriteLine($"Key press failed: {message}");
}
```
