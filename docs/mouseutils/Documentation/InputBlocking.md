# Input Blocking (Attended Sessions)

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#input-blocking-attended-sessions) · [All pages](README.md)

Switch off the real keyboard and mouse of the operator for a short time, so that nothing gets
between the clicks of a critical sequence.

## BlockUserInput, UnblockUserInput

- `BlockUserInput`: Blocks the real keyboard and mouse for all programs until `UnblockUserInput`. Injected input still works.
  The result is `true` or `false`, and `message` says why it is `false`.<br>
  **In:** nothing
- `UnblockUserInput`: Gives the keyboard and mouse back. Safe to call when nothing is blocked.<br>
  **In:** nothing<br>
  **Out:** returns nothing, **no message**

**Example.** An attended bot is about to submit a financial transaction using
a sequence of five precisely-timed clicks. If the operator moves the mouse or
clicks anything mid-sequence, the transaction could be submitted twice or to
the wrong account. The automation locks out real input for the few seconds the
sequence takes, then always unlocks it.

```csharp
if (!mouse.BlockUserInput(out string message))
{
    Logger.Warn($"Could not block input, aborting transaction: {message}");
    return;
}
try
{
    mouse.ClickAt(300, 400, MouseButton.Left, out _);  // select account
    mouse.ClickAt(600, 400, MouseButton.Left, out _);  // select "Transfer"
    mouse.ClickAt(600, 460, MouseButton.Left, out _);  // confirm amount field
    mouse.ClickAt(600, 520, MouseButton.Left, out _);  // "Submit"
}
finally
{
    // Always unblock, even on failure — UnblockUserInput is safe to call
    // even when nothing is currently blocked.
    mouse.UnblockUserInput();
}
```

**Limits**

- `BlockUserInput`: **Always call `UnblockUserInput` afterwards**, in a `Finally` block as in the example.
- `BlockUserInput`, `UnblockUserInput`: **Call both on the same thread.** Only the thread that blocked the input can unblock it.
- `BlockUserInput`: The operator can always end the block with Ctrl+Alt+Del. Windows keeps this way out.
- `BlockUserInput`: It blocks real input, but not the input that this component sends.
- `BlockUserInput`: It needs an interactive desktop. It does not work on the lock screen or the secure desktop.
- `BlockUserInput`: When the component is disposed on that same thread, it also tries to unblock. Do not rely on this.
