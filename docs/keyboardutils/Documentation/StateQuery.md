# State Query & Modifiers

[Find a method](../../../CrossReference.md#keyboardutils) · [Exact signatures](../README.md#state-query--modifiers) · [All pages](README.md)

Ask which keys are down, if a lock key is on, and which keyboard layout a window uses.

**For every method on this page**

- None of these methods throw.
- There is **no message**: you get the value directly. **`false` or `None` can also mean that the state could not be read**, for example on a locked desktop.
- Only `GetKeyboardLayout` is different. Its result is `true` or `false`, and `message` says why it is `false`.

**On this page:** [IsKeyDown](#iskeydown) · [IsModifierDown](#ismodifierdown) · [GetActiveModifiers](#getactivemodifiers) · [IsCapsLockOn, IsNumLockOn, IsScrollLockOn](#iscapslockon-isnumlockon-isscrolllockon) · [GetKeyboardLayout](#getkeyboardlayout)

## IsKeyDown

Returns `true` while the given key is held down.

**In:** key<br>
**Out:** returns `true` when down, **no message**

**Example.** Wait until the user releases Escape.

```csharp
while (keyboard.IsKeyDown(VirtualKey.Escape))
{
    System.Threading.Thread.Sleep(50);
}
```

**Limits**

- **`false` can also mean that the state could not be read**, such as on a locked desktop. Do not use it as proof that the key is not down.
- It tells only how the key is at that moment (`GetAsyncKeyState`).
- It does not tell real input of the user from input that this component sent.

## IsModifierDown

Returns `true` if every modifier key that you name is held down.

**In:** modifier<br>
**Out:** returns `true` when all are down, **no message**

**Example.** Do something else while the operator holds Ctrl.

```csharp
if (keyboard.IsModifierDown(ModifierKeys.Control))
{
    // e.g. skip a confirmation dialog when the operator is holding Ctrl
}
```

**Limits**

- **`false` can also mean that the state could not be read**, such as on a locked desktop. Do not use it as proof that the key is not down.
- `IsModifierDown(ModifierKeys.None)` returns `false`: no modifier is "held" when none is requested.
- It tells only how the keys are at that moment (`GetAsyncKeyState`).
- It does not tell real input of the user from input that this component sent.

## GetActiveModifiers

Returns which of Ctrl, Shift, Alt and the Windows key are held down, as flags.

**In:** nothing<br>
**Out:** returns the held modifier keys, **no message**

**Example.** Look if Shift is one of the held keys.

```csharp
ModifierKeys active = keyboard.GetActiveModifiers();
if ((active & ModifierKeys.Shift) != 0)
{
    // ...
}
```

**Limits**

- **`None` can also mean that the state could not be read**, such as on a locked desktop. Do not use it as proof that no key is down.
- It tells only how the keys are at that moment (`GetAsyncKeyState`). A key can go down directly after it.
- It does not tell real input of the user from input that this component sent.

## IsCapsLockOn, IsNumLockOn, IsScrollLockOn

- `IsCapsLockOn`: Returns `true` while Caps Lock is on.
- `IsNumLockOn`: Returns `true` while Num Lock is on.
- `IsScrollLockOn`: Returns `true` while Scroll Lock is on.

**In:** nothing<br>
**Out:** returns `true` when on, **no message**

Lock keys are a classic cause of an automation that types the wrong thing on one machine and not on another.
Check them before you type key by key or use shortcuts.

**Example.** Put the three lock keys in a known state before typing key by key.

```csharp
if (keyboard.IsCapsLockOn())
{
    keyboard.PressKey(VirtualKey.CapsLock, out _);     // off: letters keep their case
}
if (!keyboard.IsNumLockOn())
{
    keyboard.PressKey(VirtualKey.NumLock, out _);      // on: Numpad keys type digits
}
if (keyboard.IsScrollLockOn())
{
    keyboard.PressKey(VirtualKey.ScrollLock, out _);   // off: arrow keys move the selection in Excel
}
```

**Limits**

- **`false` can also mean that the state could not be read.**
- They tell if the lock is on or off, not if the key is being pressed at this moment. That is `IsKeyDown`.
- The state is for the whole system and includes key presses that an automation sent. So `PressKey(VirtualKey.CapsLock)` changes it, and the same for the other two keys.
- `IsCapsLockOn`: While Caps Lock is on, the case of each letter that you type with `PressKey` is inverted. `TypeText` sends characters directly and is not affected by Caps Lock, so prefer it for plain text.
- `IsNumLockOn`: While Num Lock is off, the `Numpad` keys are navigation keys (Home, End, arrows) and do not type digits.
- `IsNumLockOn`: If you press Num Lock because of a `false` that only means "could not be read", you can turn it off.
- `IsScrollLockOn`: While Scroll Lock is on, the arrow keys scroll the view in Excel and do not move the selection.

## GetKeyboardLayout

Gets the keyboard layout of the window in front, or of the window that you give.

**In:** [hWnd = default]<br>
**Out:** layoutName, layoutId, languageTag

A key press names a physical key, so the character that it types depends on the layout. The same key types different
characters on US and German layouts, and on US-International a quote is a dead key that combines with the next letter.

| Output | Example | Use it to |
|---|---|---|
| `layoutName` | `US`, `United Kingdom`, `United States-International` | Log something a person can read. Empty where Windows records no name. |
| `layoutId` | `00000409`, `00020409`, `00000407` | Compare reliably. This is what tells US from US-International. |
| `languageTag` | `en-US`, `de-DE` | Check the language only. US and US-International are both `en-US`. |

**Example.** Check the layout of the window in front, where typed input will go.

```csharp
if (keyboard.GetKeyboardLayout(out string layoutName, out string layoutId, out string languageTag, out string message))
{
    if (layoutId != "00000409")   // 00000409 = US
    {
        Logger.Warn($"Expected the US layout but the window is using {layoutName} ({languageTag}).");
    }
}
else
{
    Logger.Error($"Could not read the keyboard layout: {message}");
}
```

**Example.** Check a specific window. Give its handle, for example from `WindowUtils`, as `hWnd`.

```csharp
keyboard.GetKeyboardLayout(out _, out string layoutId, out _, out _, hWnd: notepadHandle);
```

**Limits**

- **The layout can differ from one window to the next**, and from the layout that Windows shows as the default of the machine. Windows keeps it for the thread of each window.
- **Compare `layoutId`, not the language.** US (`00000409`) and US-International (`00020409`) are both `en-US`.
- `layoutName` is the name that Windows records, and is empty where Windows has none. `layoutId` is empty when it cannot be found, and `languageTag` when the language is not known.
- The result is `false` when there is no window in front (for example on a locked workstation), or when `hWnd` is not a valid window.
- `layoutId` comes from the input locale identifier of the window. A layout substitution of one user in the registry (an old feature of Windows) is not applied.
- `TypeText` sends characters directly and is not affected by the layout, so prefer it for plain text.
