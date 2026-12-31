# Cursor Appearance / Visibility / Confinement

[Find a method](../../../CrossReference.md#mouseutils) · [Exact signatures](../README.md#cursor-appearance--visibility--confinement) · [All pages](README.md)

Change how the cursor looks, hide it, and keep it inside a part of the screen.

**For every method on this page**

- The result is `true` or `false`. When it is `false`, `message` says why. The examples skip `message` with `out _`.
- `HideCursor`, `ShowCursor` and `IsCursorVisible` are different: they have **no message**.

**On this page:** [SetCursor](#setcursor) · [ReplaceSystemCursor](#replacesystemcursor) · [SetCursorFromFile](#setcursorfromfile) · [ResetSystemCursors](#resetsystemcursors) · [HideCursor, ShowCursor, IsCursorVisible](#hidecursor-showcursor-iscursorvisible) · [ClipCursor](#clipcursor) · [ReleaseCursorClip](#releasecursorclip) · [GetCursorClipAsRectangle, GetCursorClip](#getcursorclipasrectangle-getcursorclip)

## SetCursor

Changes the normal arrow cursor to the given system cursor. Call `ResetSystemCursors` afterwards.
It does the same as `ReplaceSystemCursor` for the `Arrow` slot.

**In:** cursor

**Example.** A long-running batch automation shows a Wait cursor so anyone
glancing at the screen understands the machine is busy and shouldn't touch it.

```csharp
mouse.SetCursor(SystemCursorType.Wait, out _);
try
{
    RunLongBatchJob();
}
finally
{
    mouse.ResetSystemCursors(out _);
}
```

**Limits**

- **The change is for all programs**, and it stays for the whole Windows session until you call `ResetSystemCursors`. Always call it, best in a `Finally` block.
- When the component is disposed, it puts back each cursor that it changed. It uses the cursor from just before the change, which is not always the Windows default. Do not rely on this.
- It puts a cursor back only when that cursor is still the one that it set itself. This is checked at that moment only, so a change that another program makes just then can still be lost.
- If the cursor from before cannot be saved first (rare, for example when Windows has no graphics resources left), nothing changes and the result is `false`.

## ReplaceSystemCursor

Replaces a specific system cursor slot with another standard system cursor.

**In:** slotToReplace, newCursor

**Example.** During a guided data-entry demo, the automation swaps the I-beam
cursor for a crosshair to make text-field targeting more visible on the
recording, while leaving the normal arrow untouched.

```csharp
mouse.ReplaceSystemCursor(SystemCursorType.IBeam, SystemCursorType.Crosshair, out _);
try
{
    RecordDataEntryDemo();
}
finally
{
    mouse.ResetSystemCursors(out _);
}
```

**Limits**

- **The change is for all programs**, and it stays for the whole Windows session until you call `ResetSystemCursors`. Always call it, best in a `Finally` block.
- When the component is disposed, it puts back each cursor that it changed. It uses the cursor from just before the change, which is not always the Windows default. Do not rely on this.
- It puts a cursor back only when that cursor is still the one that it set itself. This is checked at that moment only, so a change that another program makes just then can still be lost.
- If the cursor from before cannot be saved first (rare, for example when Windows has no graphics resources left), nothing changes and the result is `false`.

## SetCursorFromFile

Loads a cursor from a `.cur`/`.ani` file into the given system cursor slot.

**In:** slotToReplace, filePath

**Example.** Branding an attended-automation session with the company's custom
animated cursor (`.ani`) in place of the default arrow, for the duration of the
automation's on-screen guidance.

```csharp
if (!mouse.SetCursorFromFile(SystemCursorType.Arrow, @"C:\Branding\CompanyCursor.ani", out string message))
{
    Logger.Warn($"Could not apply branded cursor: {message}");
}
try
{
    RunGuidedSession();
}
finally
{
    mouse.ResetSystemCursors(out _);
}
```

**Limits**

- **The change is for all programs**, and it stays for the whole Windows session until you call `ResetSystemCursors`. Always call it, best in a `Finally` block.
- When the component is disposed, it puts back each cursor that it changed. It uses the cursor from just before the change, which is not always the Windows default. Do not rely on this.
- It puts a cursor back only when that cursor is still the one that it set itself. This is checked at that moment only, so a change that another program makes just then can still be lost.
- If the cursor from before cannot be saved first (rare, for example when Windows has no graphics resources left), nothing changes and the result is `false`.
- **A named pipe is not a file or a folder.** A path can name a pipe of another program, such as `\\.\pipe\name` or `\\server\pipe\name`. Windows can connect to that program as soon as something asks if the file exists. For such a path the result is `false`.

## ResetSystemCursors

Restores all system cursors to the Windows defaults.

**In:** nothing

**Example.** Cleanup step that always runs at the end of an automation
(success or failure) to guarantee the operator gets their normal Windows
cursors back, even if an earlier step failed.

```csharp
try
{
    mouse.SetCursor(SystemCursorType.Wait, out _);
    RunAutomation();
}
finally
{
    mouse.ResetSystemCursors(out _);
}
```

## HideCursor, ShowCursor, IsCursorVisible

- `HideCursor`: Hides the cursor. Counterbalanced by `ShowCursor`.<br>
  **In:** nothing<br>
  **Out:** returns nothing, **no message**
- `ShowCursor`: Shows the cursor again after `HideCursor`.<br>
  **In:** nothing<br>
  **Out:** returns nothing, **no message**
- `IsCursorVisible`: Returns `false` if the cursor was hidden via this component's `HideCursor` method.<br>
  **In:** nothing<br>
  **Out:** returns `true` when visible, **no message**

**Example.** A kiosk application hides the mouse cursor entirely while an
idle-screen video plays, then restores it as soon as the attract-mode video
ends and the touchscreen becomes interactive again.

```csharp
mouse.HideCursor();
PlayAttractLoop();
if (!mouse.IsCursorVisible())
{
    mouse.ShowCursor();
}
```

**Limits**

- `HideCursor`, `ShowCursor`: **Call both on the same thread.** Windows counts hide and show for each thread, so `ShowCursor` on another thread does not bring the cursor back.
- `HideCursor`: When the component is disposed on that same thread, it shows the cursor again. On another thread it cannot. Do not rely on this: call `ShowCursor`.

## ClipCursor

Confines the cursor to the given screen rectangle until `ReleaseCursorClip` is called.

**In:** left, top, right, bottom

**Example.** During an unattended kiosk demo, the cursor must stay on the
primary display and never wander onto a secondary monitor that shows
back-office diagnostics.

```csharp
mouse.ClipCursor(left: 0, top: 0, right: 1920, bottom: 1080, out _);
try
{
    RunKioskDemo();
}
finally
{
    mouse.ReleaseCursorClip(out _);
}
```

**Limits**

- **Always call `ReleaseCursorClip` afterwards**, best in a `Finally` block. It puts back the area that was set just before `ClipCursor`.
- When the component is disposed, it also puts that area back, with the same check as [`ReleaseCursorClip`](#releasecursorclip). Do not rely on this.

## ReleaseCursorClip

Removes cursor confinement set by `ClipCursor`.

**In:** nothing

**Example.** Restoring free multi-monitor cursor movement once the kiosk demo
above finishes, so the operator regains normal control.

```csharp
mouse.ReleaseCursorClip(out _);
```

**Limits**

- **It does not always make the cursor free.** It puts back exactly what was there just before `ClipCursor`: no confinement, or an older area.
- If another program or another `ClipCursor` call set a new area in the meantime, that newer area stays.
- This is checked only at the moment of the call. A change that another program makes just then can still be overwritten.

## GetCursorClipAsRectangle, GetCursorClip

- `GetCursorClipAsRectangle`: Gets the rectangle the cursor is currently confined to (full virtual screen when unclipped).<br>
  **In:** nothing<br>
  **Out:** clip
- `GetCursorClip`: Gets the rectangle that the cursor is confined to, as four numbers, for designers that cannot use a `Rectangle`.<br>
  **In:** nothing<br>
  **Out:** left, top, width, height

**Example.** A diagnostic step logs the current clip rectangle before changing
it, so a support engineer can see whether a prior automation run left the
cursor confined by mistake.

```csharp
mouse.GetCursorClipAsRectangle(out System.Drawing.Rectangle clip, out _);
Logger.Info($"Cursor currently confined to {clip}");
```

## Checking why a cursor change failed

```csharp
if (!mouse.SetCursor(SystemCursorType.Wait, out string message))
{
    Logger.Warn($"Could not set cursor: {message}");
}
```
