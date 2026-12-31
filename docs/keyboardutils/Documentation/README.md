# KeyboardUtils Documentation

[Find a method](../../../CrossReference.md#keyboardutils) · [Exact signatures](../README.md)

Real-world usage examples for every method on the `KeyboardUtils` component, and the limits
of the methods that have them. The pages have the same groups as the [README](../README.md).

- [Press/Hold/Combo](PressHoldCombo.md) — single keys, modifier combos, and holds
- [Text Typing](TextTyping.md) — typing whole strings, and passwords; what control characters and held keys do
- [Clipboard-Paste](ClipboardPaste.md) — the Ctrl+V paste fallback
- [State Query](StateQuery.md) — polling key/modifier state, lock keys, and the keyboard layout

All examples assume a `KeyboardUtils` instance named `keyboard`, as it would
appear dropped onto a Pega Robot Studio automation's design surface (or
instantiated directly: `var keyboard = new KeyboardUtils();`).
